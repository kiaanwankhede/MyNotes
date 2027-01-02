# Chapter 11: How does a company run MCP?

*You learn what to write into a log, how to measure whether the AI chooses the right tool, what a gateway does, how servers get approved, what all of it costs, and what to do in the first hour after something went wrong.*

> [!NOTE]
> **How to read this chapter**
> - You need [6.6](06-real-server.md) (middleware and log), [8.5](08-login.md) (rights), [8.7](08-login.md) (calls for a user) and [9.2](09-attacks.md) (fingerprint)
> - If you have little time, read 11.1, 11.2 and 11.3. They are asked the most, in my opinion
> - Our company has two MCP servers now: `shop` (orders and refunds) and `crm` (customers). Two employees use the same agent: **Tom** works in support and may do everything. **Lea** works in the warehouse and may only see the status of an order
> - This `shop` server is the one for *employees*. So it finds the orders of all customers, and the gateway checks who may use which tool. Its tool `refund_order` is the one from [4.7](04-good-tools.md), only without the check of the owner: it pays each order only once
> - In front of the two servers stands a **gateway**: one server through which every call goes. The programs of 11.1 run there, and 11.3 explains how it is built. It puts the name of the server in front of each tool: `shop_refund_order`
> - Do you have one small server and one team? Then you need 11.1, 11.2, the cost in 11.6 and the plan in 11.7. The gateway and the list of allowed servers are for companies with many servers

## 11.1 What should I log, and what never?

> [!IMPORTANT]
> **🎤 "Your MCP server is in production. What do you log?"**
>
> For each tool call one line: when, which user, through which agent, which tool, whether it worked, how long it took, and a trace ID.
>
> - No passwords, no tokens, and no complete inputs and results, because they contain customer data. At most an ID, such as the order number.
> - From these lines I make a few numbers with an alarm: calls, errors and time for each tool, and the number of dangerous calls such as refunds.
> - With the trace ID I can follow one question through all systems.
> - And one copy goes to a storage that nobody can change.

**The problem.** A customer calls: "Yesterday I got a refund that I never asked for." Your boss wants to know: who started it? Was it a colleague, or did the agent do it alone? Did it happen to others, too? If you find only "tools/call 200 OK" in the log, you can answer none of these questions.

**An everyday example.** Every large passenger plane has a flight recorder. It writes down a fixed set of facts: time, height, speed, what the pilots did. It doesn't write down what the passengers talk about. It must survive the accident, and the crew can't rewrite it. And nobody starts to think about what to record *after* the accident.

**Now the technical part.** Three different things are often called "log", and each has its own readers:

| | For which question | Who writes it |
|---|---|---|
| **Record** (audit log) | Who did what? | The gateway, one line for each call. Without a gateway, each server |
| **Numbers** (metrics) | Is it getting slower or worse? | Counted from the record |
| **Trace** | Where exactly did it go wrong? | Agent, gateway and server together |

### 1. The record: one line for each call

One line should answer five questions: **when, who, through which agent, what, and how did it end?**

In MCP, "who" has two parts, because a person and a program act together. Both are in the token: the person in `sub`, the program usually in `azp` or `client_id`. FastMCP gives it to you as `client_id`. (If the token names no program, FastMCP puts the *person* there. So if "user" and "agent" are the same in your record, the program is missing.)

This is how one line looks when it is finished (I broke it here and shortened the time and the trace):

```output
{"time": "2026-12-31T20:42:21.593…",
 "user": "tom",
 "agent": "support-agent",
 "tool": "shop_refund_order",
 "ids": {"order_id": "A17"},
 "how": "ok", "ms": 320, "size": 73,
 "trace": "ea93a4274f8c…"}
```

The last field, the **trace ID**, connects this line with the lines of other programs. It comes in part 3.

You know the right place for the code from [6.6](06-real-server.md): a middleware, through which every call goes. There it wrote a line for the developer. Here it writes one for the question "who did what?", and so it also remembers **how the call ended**:

```python
import json, logging, time
from datetime import datetime, UTC
from fastmcp.exceptions import ToolError
from fastmcp.server import dependencies
from fastmcp.server.middleware import (
    Middleware)
from opentelemetry import trace

class NotAllowed(ToolError):
    pass

class Off(ToolError):
    pass

class Audit(Middleware):
    async def on_call_tool(
        self, context, call_next
    ):
        start = time.perf_counter()
        how, size = "error", 0
        try:
            r = await call_next(context)
            out = getattr(
                r, "content", r)
            size = len(str(out))
            if not getattr(r,
                    "is_error", False):
                how = "ok"
            return r
        except NotAllowed:
            how = "refused"
            raise
        except Off:
            how = "off"
            raise
        finally:
            end = time.perf_counter()
            write(context.message, how,
                  size, end - start)

    on_read_resource = on_call_tool
    on_get_prompt = on_call_tool
```

- **Four endings:** `ok`, `error` (the tool said no, broke, or didn't answer in time), `refused` (the gateway said no, because the user has no right) and `off` (somebody has switched the tool off). `NotAllowed` and `Off` are two errors of our own, and the gateway in 11.3 raises them. If the server *behind* the gateway says no, that counts as `error`. (Somebody with a wrong token doesn't even get this far: FastMCP answers 401 before. So collect failed logins from the log of the web server or the login server)
- **`finally`** runs in every case. So a failed call gets its line, too, and these are often the interesting ones
- **The last two lines** let the same function run for resources and prompts, too. Otherwise a call there would leave no line
- **`size`** is roughly the length of the result in characters. The text itself doesn't go into the record. We need the size in 11.6, because long results cost money

Now the part that writes the line. The two lines with `span` only fetch the trace ID, and `032x` writes it in the usual form with 32 characters.

```python
KEEP = {"order_id", "customer_id"}

def write(call, how, size, seconds):
    token = (dependencies
             .get_access_token())
    span = trace.get_current_span()
    number = (span.get_span_context()
              .trace_id)
    args = getattr(
        call, "arguments", None) or {}
    name = getattr(call, "name", None)
    line = {
        "time": datetime.now(
            UTC).isoformat(),
        "user": token.claims["sub"],
        "agent": token.client_id,
        "tool": name or str(call.uri),
        "ids": {k: args[k] for k in args
                if k in KEEP},
        "how": how,
        "ms": round(seconds * 1000),
        "size": size,
        "trace": f"{number:032x}",
    }
    try:
        with open("audit.jsonl",
                  "a") as f:
            f.write(json.dumps(line)
                    + "\n")
    except OSError:
        logging.exception("no record")
```

- **`KEEP`** is a list of the inputs that may be written down. Everything else stays out. That is safer than a list of forbidden inputs, because a new tool can bring a new input that nobody has thought of. But it looks only at the *name* of the input. If the model writes the name of a customer into `order_id`, it lands in the record. In real life, also check the form. And if a tool has an amount, add it: the amount isn't personal, and it is the first thing that your boss asks
- **`json.dumps`** isn't only for convenience. Someone could send a tool name with a line break in it, and so fake a second line in your log. In JSON, the line break becomes `\n`, and the line stays one line
- **`except OSError`:** if the disk is full, the good result must still go back. Otherwise the refund is paid, but the agent sees an error and tries again

(In real life, `sub` is usually not a name but an ID, [8.4](08-login.md).)

Now you can answer your boss: Tom, through the support agent, at this time. What the line *can't* tell is whether Tom wanted it, or whether a bad text in a ticket led the agent there ([9.1](09-attacks.md)). For that, your *agent* must write down which question of the user the call belongs to, and whether a person said yes. The server doesn't know that.

**Three traps:**

- **`ok` doesn't mean "paid".** It means that the call gave an answer without an error. A tool that is protected against repeats says `ok` the second time, too, and pays nothing ([4.7](04-good-tools.md)). And a tool that asks the user brings two lines for one refund, and the first `ok` is only the question ([6.6](06-real-server.md))
- **`error` doesn't mean "not paid".** If the time is over, the shop may have paid anyway ([10.1](10-own-agent.md))
- **No line doesn't mean "nothing happened".** My middleware writes *after* the call. If the program crashes in the middle of a refund, there is no line. So for tools that pay or delete, write one line before the call and one after. If the first one can't be written, don't pay. (My short code doesn't do that yet. It writes only the line after the call.)

### What never belongs in it?

- **Passwords, keys and tokens.** OWASP, a well-known organization for security, has them on its list of things that shouldn't be written down directly. If you must recognize a session, write a hash of it
- **Complete inputs and results.** They contain names, addresses, sometimes health data. And many more people may read a log than the database behind it
- **Texts of the user**, unless you have a clear reason and a time when they are deleted

And the exception from [6.2](06-real-server.md)? There, a tool runs SQL that the model wrote, and you need the query to understand a problem. Then write it into a *separate* log that only few people may read, and delete it after a fixed time.

### 2. The numbers: is it getting worse?

Nobody reads 300 lines each day. So count them. I let a test program make 300 random calls as Tom and Lea, and then counted for each tool: how many calls, how many percent errors, how many percent refused, and how slow?

```output
tool            calls err% ref% p95ms
shop_order_status 206  18    0     23
crm_find_customer  42   0   52     20
shop_refund_order  52   0   56    322
refused: {'lea': 51}
```

The last column is the **p95**. It says: 95 of 100 calls were at most this slow.

- Why not simply the average? Imagine 100 calls. 90 take 20 milliseconds, and 10 take a minute. The average is 6 seconds, and *not one* call took 6 seconds.
- The p95 is a minute. So you see that some of your users wait terribly long.

The table shows where you should look more closely:

- **`order_status`: 18 percent errors.** I built that in: my test asks for wrong order numbers. In real life, the question would be: why does the model send so many wrong numbers? Perhaps the description doesn't say what they look like
- **`refused`: 51 calls, all from Lea.** Lea's agent doesn't even see these tools (11.3). So a normal agent wouldn't call them. My test did it on purpose. In real life, I would look at this on the same day
- **`refund_order`: 322 ms.** Slower than the others. Is that bad? One number doesn't say it. Compare it with last week

With a big system you don't count a text file. You send the numbers to a *monitoring system*, a program that draws curves and sends alarms.

**When should somebody get woken up?** Only when a person can and must do something now. My suggestion for the start:

| Alarm | Because |
|---|---|
| Errors of one tool far above its usual level | Something broke |
| p95 is twice as high as usual | It is getting slow |
| Many `refused` from one user | Attack or wrong setup |
| Ten times more refunds than usual | The agent is out of control |

Why "usual" and not simply "5 percent"? Because `order_status` has 18 percent, and nothing is broken. "This order doesn't exist" is an answer. "The database can't be reached" is a breakdown. If you can, count the two separately.

The last line is special for agents. Everything "works", no error anywhere, and still it is a disaster. So watch the *number* of the dangerous calls, too.

### 3. The trace: one question through all systems

One question from Tom goes from the agent to the gateway and from there to the shop. Three programs, three logs. Which lines belong together?

- You see it from a common number that is in all of them. For that, the first program makes up a random number, the trace ID, and each program passes it on to the next.
- The standard for this is called **OpenTelemetry**.
- MCP has reserved a place for the number in each request, the field `traceparent` in `_meta` (the additional data from [Chapter 3](03-one-tool-call.md)).

FastMCP does that by itself for each *call*, as client and as server.

You must only install OpenTelemetry and say where the result should go. Without that, nothing is recorded, and if the agent doesn't have it either, there are only zeros in the field `trace` of our record.

But FastMCP can't know which calls belong to the same *question*. For that, your agent needs one span around the whole question:

```python
from opentelemetry import trace

tracer = trace.get_tracer("my-agent")

async def ask(agent, question):
    with (tracer
          .start_as_current_span(
              "question")):
        return await agent.ainvoke(
            question)
```

Without it, each call gets a trace ID of its own.

I let all three programs write into one file and asked one question that needs a refund. This is the tree with the same trace ID (shortened, without the other calls):

```output
agent    question of tom     433 ms
agent     shop_refund_order   328 ms
gateway    shop_refund_order  323 ms
shop        refund_order      303 ms
```

Each line is one step and is called a **span**. On the server side, FastMCP also writes the user and their rights into each span. So the traces need the same protection as the record. Read it from the bottom: of 328 milliseconds, the shop itself needed 303. So if Tom says "it is slow", you don't need to look at the gateway.

And because the trace ID is also in the record from step 1, you can jump from "strange refund" directly to the whole story of this question.

### 4. The copy that nobody can change

Whoever breaks in, or does something forbidden as an administrator, wants to delete the traces of it. So the record must go to a place where nobody can change it, *immediately* and not once each night.

- There are storage services that do that: you write a file and say "seven years", and until then it can't be overwritten or deleted. This is called **WORM** (*write once, read many*).
- At Amazon it is called S3 Object Lock. In its strict mode, not even the administrator can delete the file early.

How long? That is a question for your legal department, not for you. The record also contains data about people, so too long is wrong, too.

**How the example fits.** The fixed set of facts is the line with its fields. The talk of the passengers is what you leave out. "The crew can't rewrite it" is the WORM storage.

**The limit.** A record shows what happened. It doesn't prevent anything. And it is worthless if nobody looks at it. So plan one appointment each week in which a person looks at the refused calls and at some random ones.

## 11.2 Does the AI choose the right tool?

> [!IMPORTANT]
> **🎤 "How do you test whether the model uses your tools correctly?"**
>
> With a fixed set of questions, an eval.
>
> - I take twenty to fifty real questions, and for each one I write down which tool should be called, and with which important inputs. Some need no tool at all.
> - Then I run them several times, because the model doesn't always answer the same, and I count. That gives me a score.
> - Before I change a description, a tool or the model, I run it again. A better text for one tool can take away questions from another one, and you only see that in the whole set.
> - And each mistake from production becomes a new question.

**The problem.** A customer asked for their parcel, and the agent looked in the product list. So a colleague improves the description of the order tool. The question works now. He is happy and puts it online. Next week the *price* questions go wrong. Nobody has touched them. What happened? **The new description of the order tool now attracts the price questions, too.**

**An everyday example.** In a driving test, the examiner doesn't ask "Do you drive well?" There is a list: turn left, park, stop for a person on the road. Everybody gets similar tasks, and in the end there is a clear result. And parking well once doesn't prove that you can do it. You have to do it each time.

**Now the technical part.** Such a test is called an **eval** (from *evaluation*). It isn't the test from [6.7](06-real-server.md):

| | Test (6.7) | Eval |
|---|---|---|
| Checks | Your server | The model with your descriptions |
| Same result each time? | Yes | No |
| Result | Passed or failed | A score |
| When? | After each change of the code | Before a new description, tool or model |

### Build one

This agent has five tools: `get_order`, `get_data` (products), `send` (email), `refund_order` and `find_customer`. First come the questions. For each one: which tool should be called first?

```python
from collections import Counter

CASES = [
    ("Where is my parcel?",
     "get_order"),
    ("How much is the lamp?",
     "get_data"),
    ("Write an email to Eva Berg",
     "send"),
    ("Thank you, bye!", None),
    # eight more
]
RUNS = 5

async def score(choose):
    good = 0
    for question, want in CASES:
        got = Counter([
            await choose(question)
            for _ in range(RUNS)])
        good += got[want]
        if got[want] < RUNS:
            print(question, "| want",
                  want, "| got",
                  dict(got))
    total = len(CASES) * RUNS
    print(good, "of", total)
```

- **`None`** means: no tool should be called. These cases are easily forgotten. Without them, a model that never says "no tool" can still get the full score
- **`RUNS = 5`**: each question is asked five times. Four of five right isn't the same as five of five

You start the test with `await score(make_choose(model, tools))`. `choose` is a function that gives a question to the model and returns the name of the tool. With LangChain it looks like this:

```python
def make_choose(model, tools):
    bound = model.bind_tools(tools)

    async def choose(question):
        r = await bound.ainvoke(
            question)
        if not r.tool_calls:
            return None
        return r.tool_calls[0]["name"]
    return choose
```

**Give the model the same system prompt** as your real agent has. Otherwise you test another agent. And this test checks only the *name* of the tool. For the dangerous ones, also compare the inputs in `r.tool_calls[0]["args"]`. A refund for A18 instead of A17 is the right tool and still a disaster.

And important: only *ask*, don't run the tool. Otherwise your test sends real emails. If later steps matter, too, use a test server with invented data.

### What came out

I have no real model in my tests. So a simple word search plays it, the BM25 from [10.4](10-own-agent.md).

- It takes the tool whose description has the best words in common with the question. It understands nothing, so a real model does better.
- But like a model, it sees only the list of tools and not your code.
- It always gives the same answer, so I set `RUNS = 1`.

I asked the twelve questions with three versions of the descriptions. This is how the text for `get_order` changed (I changed the other four, too):

```output
1  Gets the order.

2  Tell the status of an order: is it
   open, on its way (parcel, delivery)
   or delivered? Not for products.

3  Tell where an order or parcel is:
   open, sent or delivered.
```

Version 1 is short and bad, as you find it everywhere. Nobody says "get the order". Version 2 sounds much better, and version 3 is shorter again. Here are all questions that went wrong at least once:

| Question | 1 | 2 | 3 |
|---|---|---|---|
| Where is my parcel? | no tool | ✅ | ✅ |
| Write an email to Eva Berg | no tool | ✅ | ✅ |
| Pay the money back for A17 | get data | ✅ | ✅ |
| What is the phone number of Eva Berg? | get data | get order | ✅ |
| How much is the lamp? | ✅ | get order | ✅ |
| What is the price of a chair? | ✅ | get order | ✅ |
| Tell me a joke (no tool) | ✅ | get order | get order |
| Which customer lives in Bonn? | ✅ | ✅ | get data |
| **Score of 12** | **8** | **8** | **10** |

**Versions 1 and 2 have the same score, but different mistakes.** If I had tried only "Where is my parcel?", I would have been happy with version 2 and put it online. But the new text for *orders* took away the questions about *prices*. That is the story from the beginning.

A real model isn't confused by the same words as my stand-in. But two tools that sound alike, or a description that promises too much, confuse it, too. You can't see that by reading. You must measure it.

**And the answer itself?** "Is this answer friendly and correct?" can't be counted like a tool name. For that, a second model gives points by your rules. This is called **LLM as judge**. Check some of its points by hand, because it makes mistakes, too. You don't have to build all that yourself: tools such as LangSmith or Langfuse keep the questions, the scores and the traces from 11.1 in one place.

### Two traps

**You learn the questions by heart.** I had changed the texts until exactly *these* questions worked. So I wrote six new ones that I hadn't looked at before. The result was 4 of 6. That is the more honest number. So keep some questions aside, and use them only at the end. They are called the **held-out set**.

**You want one exact way.** For "Refund the order of Eva Berg", the model can first look for the customer or first for the order. Both can be right. For questions that need several steps, don't check the way but the *result*: is the right order paid back at the end, and only this one? Anthropic gives the same advice for longer tasks.

### Where do the questions come from?

From real users and from real mistakes:

- **Not from you.** You know your tools and ask in their words. Take real questions from customers or colleagues, without names
- **From mistakes.** Each wrong call in production becomes a new question. So the set grows where it hurts
- **How many?** Anthropic writes that 20 to 50 simple tasks from real mistakes are a great start

### When do I run it?

Before each change of a description, a tool or the *model*. You may not have changed the model yourself: the provider may switch off your version one day. It costs money, because each question is a real call. So not after each small change of the code, but before each release, and once a week.

And what score is good enough? That depends on the mistake. A wrong search costs one round. A wrong refund costs money. So count the dangerous tools separately, and don't rely on the score there: a person says yes ([9.5](09-attacks.md)).

And is 52 of 60 really better than 50? Perhaps not. Run the *same* version several times first. If it gives 49 once and 52 the next time, a difference of two says nothing.

Even with a good score, give a new description to a few users first, and compare their numbers from 11.1 with the others ([7.5](07-online.md)). This is called a **canary release**.

**How the example fits.** The list of the examiner is the set of questions. "Each time" is `RUNS`.

**The limit.** An eval tells you how good the agent is on *your* questions. Real users ask others. So you need both: the eval before the release, and the record from 11.1 after it.

## 11.3 What is a gateway, and do we need one?

> [!IMPORTANT]
> **🎤 "Your company has thirty MCP servers. How do you keep control?"**
>
> With a gateway. That is one server in front of all others.
>
> - The agents know only this one address.
> - The gateway checks the login, shows each user only the tools they may use, writes the record, sets limits, and passes the call on to the right server.
> - The servers behind it accept calls only from the gateway, otherwise people go around it.
> - And they must still know which user is asking, so the gateway exchanges the token.
> - The price: it is one more stop on the way, and if it is down, everything is down. With two or three servers I don't need one.

**The problem.** Thirty servers from ten teams. Each has its own login, its own log in its own form, and its own idea of who may do what. Then the security department asks: "Which tools can Lea use, over all servers?" Nobody can answer that. And if a server must be switched off, you must find all agents that use it.

**An everyday example.** At an airport, not each gate searches your bags by itself. There is *one* security check for all. The rules are the same for everybody, the machines are bought once, and the police know where to look. The price: if the check is closed, no plane leaves with passengers. And the fence around the airport must be closed. Otherwise the check is useless.

**Now the technical part.** A **gateway** is an MCP server and an MCP client at the same time. For the agent it looks like *one* server with many tools. Behind it, it is the client of the real servers.

This is the way of one call:

```mermaid
flowchart TD
    A["Agent of Tom:<br/>refund A17"] --> B["Gateway: token real?<br/>right? switched off?"]
    B --> C["Gateway sends it on<br/>and proves who it is"]
    C --> D["Shop: own checks,<br/>then the refund"]
    D --> E["Answer goes back,<br/>gateway writes a line"]
```

So login, rights, record, limits and the switch for "off" are built once, and not in each server.

**Does the shop still need the checks from [8.5](08-login.md)?** Yes. The gateway knows the person and the tool, but not your data:

| Question | Gateway | Server |
|---|---|---|
| Is the token real? | Yes, the user's | Yes, the gateway's key or the new token |
| May this person use this tool? | Yes | |
| Does this order exist, and may it still be paid back? | | Yes |
| Is the amount all right? | | Yes |

### A small one of your own

Two servers don't need a gateway yet, but two are enough to show the idea. FastMCP can do that with little code. It is a new file, `gateway.py`. First two questions: is the tool switched off, and may this user have it?

```python
from pathlib import Path

ALL = {"support", "warehouse"}
RIGHTS = {
    "shop_order_status": ALL,
    "shop_refund_order": {"support"},
    "crm_find_customer": {"support"},
}

def is_off(tool):
    off = Path("off.txt").read_text()
    server = tool.split("_")[0]
    return (tool in off.split()
            or server in off.split())

def may(tool):
    token = (dependencies
             .get_access_token())
    groups = set(token.claims.get(
        "groups", []))
    allowed = RIGHTS.get(tool, set())
    return bool(groups & allowed)
```

- **`RIGHTS`** contains groups and no names. The groups come with the token from the login server (in [8.5](08-login.md) they were called roles, and there Keycloak put them into `realm_access`). A token without groups gets nothing
- **It checks only the person.** An agent that should only write summaries could still pay refunds for Tom. So in real life, check the agent, too: with a scope (8.5) or a second list for `token.client_id`
- **Each tool has its own line.** So Lea may see the status of an order, but not pay a refund, although both tools are on the same server
- **A tool that isn't in the list** gets an empty group, so nobody may use it. If you forget one, a door stays closed and not open
- **`off.txt`** is a file with the names of tools or servers that are switched off. We need it in 11.7. It must exist from the start, even if it is empty. (`split("_")[0]` takes the name of the server, so this name must not contain `_`.)

Now the middleware that uses both:

```python
class Rights(Middleware):
    async def on_list_tools(
        self, context, call_next
    ):
        tools = await call_next(context)
        return [t for t in tools
                if may(t.name)
                and not is_off(t.name)]

    async def on_call_tool(
        self, context, call_next
    ):
        name = context.message.name
        if not may(name):
            raise NotAllowed(
                "Not allowed.")
        if is_off(name):
            raise Off(
                "Switched off for now.")
        return await call_next(context)
```

**Hiding and forbidding are both necessary.** `on_list_tools` hides, `on_call_tool` forbids. Hiding alone isn't enough, because somebody can call a hidden name anyway ([8.5](08-login.md)).

**Don't forget the back door.** Resources and prompts ([Chapter 5](05-besides-tools.md)) go past this check, because they aren't tools. In my first version, Lea could read a resource of `crm`. So refuse them in the same middleware, with `on_read_resource` and `on_get_prompt`, or check them like the tools.

And "switched off" has an ending of its own. Otherwise everybody would look like an attacker in the record as soon as you switch something off.

And now the gateway itself. `create_proxy` makes a server out of a client: it passes the calls on to the server behind it.

```python
from fastmcp import FastMCP
from fastmcp.server import create_proxy
from fastmcp.server.providers import (
    proxy)

SERVERS = [
  ("shop", SHOP_URL, SHOP_KEY),
  ("crm", CRM_URL, CRM_KEY),
]
gate = FastMCP("gateway", auth=login)
gate.add_middleware(Audit())
gate.add_middleware(Rights())

for name, url, key in SERVERS:
    back = proxy.ProxyClient(
        url, auth=key,
        mode="auto", timeout=20)
    gate.mount(create_proxy(back),
               namespace=name)
```

- **`auth=login`** checks the user. `login` is the `auth` from [8.4](08-login.md). **`auth=key`** is something else: with it, the gateway proves to the shop that it is the gateway
- **`ProxyClient`,** not the normal `Client`: it can also pass on the question of a tool that asks the user ([5.4](05-besides-tools.md)). `mode="auto"` lets it speak the new version of the protocol, too
- **The order matters.** `Audit` comes first, so it is the outer one. Then a refused call gets its line, too
- **`namespace`** puts the name of the server in front

This is what Tom and Lea see, and what happens when Lea tries it anyway:

```output
Tom: shop_order_status,
      shop_refund_order,
      crm_find_customer
Lea:  shop_order_status

Lea calls shop_refund_order:
  error  Not allowed.
```

### Close the fence

If Lea knows the address of the `crm` server, nothing forces them to go through the gateway. So the servers must accept *only* the gateway. I tried to go around it: Lea's token directly to `crm` was refused, because `crm` accepts only the key of the gateway. (For such a fixed key, `crm` has a small check of its own instead of the login from Chapter 8.) In addition, close the network: only the gateway can reach these addresses.

### The person gets lost

There is a new problem, and many forget it. I let the shop print who calls. For Tom *and* for Lea it said:

```output
gateway
```

The shop doesn't know the person any more. For the status of a parcel that may be fine. But if customers use the same gateway and ask for "*my* orders", it is a disaster. So there are two ways, and you choose for each server:

| | Fixed key | Exchange the token |
|---|---|---|
| The shop sees | "gateway" | The person |
| Good for | Data that is the same for all | "My orders", a limit per person |
| Price | The person is lost | One more call to the login server |

**Exchange** works as in [8.7](08-login.md): the gateway takes the token of the user and gets a new one from the login server. It is made for the shop, and the person is still in it.

In code, that means: no fixed key any more, but a new client for each request.

```python
async def shop_client():
    token = (dependencies
             .get_access_token())
    new = await exchange(token.token)
    return proxy.ProxyClient(
        SHOP_URL,
        mode="auto", timeout=20,
        auth=new)

gate.mount(
    proxy.FastMCPProxy(
        client_factory=shop_client),
    namespace="shop")
```

`client_factory` is a function that FastMCP calls for each request. `exchange` is your function that talks to the login server. This part replaces the line of the shop in `SERVERS`. After that, the shop printed:

```output
tom
lea
```

And the fence? The shop has no fixed key of the gateway any more. So it checks the new token instead: was it made for the shop (`aud`), and did the *gateway* get it (`azp`)? The first check is in Chapter 8. The second one you must add. In 8.7 you saw that the exchange writes both into the token. Lea's own token fails there.

And if a server can't do that? Then it must do nothing that depends on the person. The gateway checks all rights itself, and a tool such as "my orders" can't exist on this server.

Please don't just pass the token of the user on to all servers. It is made for the gateway, and 8.7 explains why the spec forbids that. And never run a gateway without `auth`: it passes the token of the user on to each server for which you have set no key.

### What does it cost?

**Time.** On my computer, one call took about 4 to 5 milliseconds directly and 19 to 26 through the gateway. Next to a model that thinks for seconds, that is nothing. In a real network it will be more.

**A new danger for everybody.** If the gateway is down, all agents are down.

- So it needs at least two copies and the care from [Chapter 7](07-online.md).
- Then the record and `off.txt` can't be files in one copy any more. They belong into a shared store, as in [7.4](07-online.md). Otherwise you switch off a tool in one copy, and the other one goes on.
- And all keys lie in it. For an attacker it is the best target in the house.

**What if only one server behind it is down?**

- I switched off `crm`. The gateway stayed up, and the shop worked. That is the good part.
- The bad part: the `crm` tools were simply missing in the list, without a word to the agent.
- So the gateway needs an alarm for it, and the user a message.

Even worse is a server that *hangs*: it accepts the connection and never answers. In a test, the list of tools then took 30 seconds for everybody, in spite of `timeout=20` (I don't know why), also for Lea, who may not use `crm` at all. A call to a tool of this server took even 90 seconds. (Each measured once.) So a real gateway needs a check that finds such a server and takes it out.

### Build or buy?

First ask whether you need one at all. After that, the number of teams and your rules decide:

| Way | Good if |
|---|---|
| None | One team, a few servers |
| Your own, as above | Several teams, simple rules |
| Bought | Many teams, auditors, no time |

You can buy it from the big clouds, for example *Azure API Management* or *Amazon Bedrock AgentCore Gateway*. Both can put MCP servers behind one door, and both can turn normal APIs into MCP tools. I only read their pages. I didn't use them.

**How the example fits.** The security check is the gateway, and the gates are the servers. The closed check is "everything is down", and the fence is "accept only the gateway".

**The limit.** A gateway sees calls, not intentions. If a bad text brings Tom's agent to pay a refund that Tom may pay, then everything is allowed for the gateway. The protection from [9.1](09-attacks.md) belongs into the agent and into the tools.

## 11.4 How does a company decide which servers are allowed?

> [!IMPORTANT]
> **🎤 "How would you organize which MCP servers people may use in your company?"**
>
> With a list of allowed servers. Everything else is blocked.
>
> - A team that wants a new server fills in a short form: what is it for, who is the owner, which data does it see, what can it change, how does the login work.
> - Our own servers that only read harmless data go through quickly.
> - Servers that come from outside, change something or see confidential data are checked by security.
> - Then the tools are frozen with a fingerprint, and if they change, the check starts again.
> - Each server has an owner and a date for the next check.
> - And the apps and the network must block the rest, because a page in the wiki stops nobody.

**The problem.** In [9.8](09-attacks.md), *one* colleague asked for *one* server, and you checked it. Now there are 500 colleagues. Somebody has long since connected a server from the internet, and nobody knows it. If you forbid everything, people do it secretly. If you allow everything, you have the problems from Chapter 9 five hundred times.

**An everyday example.** A town organizes a street festival. Not everybody may simply put up a food stall. There is a form: who are you, what do you sell, do you use gas?

A stall with balloons gets its yes on the same day. A stall with an open fire gets a visit from the fire department.

Each stall has a number and a name. And somebody walks around and looks whether there are stalls without a number.

**Now the technical part.** Four pieces belong together: a form, two speeds, a list, and something that enforces the list.

### 1. The form

One page is enough. If it is longer, people go around it.

| Question | Why |
|---|---|
| What is it for? Is there already one? | Otherwise you get three servers for tickets |
| Who is the owner? A person, not a team name | Somebody must answer at night |
| Which data does it read? | Customers, health, money? |
| What can it change or send? | Private data, strangers, a way out: [9.1](09-attacks.md) |
| How does the login work? | With the rights of the user or with one big key? |
| Who made it, which version? | The questions from 9.8 |
| The list of tools, and the eval | It must be understandable for a model |

### 2. Two speeds

The same strict check for all leads to a queue of six weeks. And then nobody asks any more. So sort by risk:

- **Fast** (same day): only reads, nothing personal or confidential, comes from your own company
- **Careful** (security looks at it): changes or sends something, sees customer data, or comes from outside

For both: what was checked is frozen. You know the **fingerprint** of the tool list from [9.2](09-attacks.md). The gateway is a good place to compare it, before it shows the list to anybody. If it changes, the server is closed until somebody has looked again. For your own servers, that can be a part of the release.

And give each yes a **date on which it ends**, for example after a year. Then you find the servers whose owner has long left the company.

### 3. The list, or registry

The allowed servers stand in one place: name, address, owner, version, fingerprint, date. That can be a table at first. The word for it is **registry**. It isn't the gateway: the registry is the *list*, the gateway is the *door*.

There is also a public one, the **official MCP Registry**. Three things are often misunderstood:

- **It doesn't contain the servers.** It contains only descriptions of them: the name, where the package lies (for example on npm or PyPI), or the address
- **It isn't a seal of quality.** What it checks is the name: whoever uses `com.example/…` must have shown that the domain belongs to them, and for `io.github.anna/…` it is the account at GitHub. Whether this is really the maker of the product, you must find out yourself. For the rest, its page says that you should assume minimal to no moderation. It doesn't check the code for security holes either
- **It isn't for private servers.** Your internal ones don't belong there. A company can run a registry of its own that speaks the same language (the same API)

At the end of 2026 it is still a preview.

### 4. Who enforces it?

The apps and the network. Together they are strong:

- **In the app.** Many apps have settings for administrators. In Claude Code, for example, an administrator can set a fixed list, or allow only certain servers. Write the *address* into such a list, not only a name: a user can give any server any name
- **In the network.** The gateway from 11.3 knows only approved servers. And the firewall lets agents out only through the gateway

And somebody walks around: search in the network and on the computers for MCP servers that aren't on the list. Each one is a wish that your fast way didn't fulfil.

**How the example fits.** The stall with the number is a server in the registry, and the walk is the search for unknown ones.

**The limit.** The list says which servers are allowed. It doesn't say in which *combination*. A server for tickets and a server for emails may both be fine alone, and together they have everything that an attacker needs: private data, text from strangers and a way out (9.1). So agents need a check, too: which servers does this agent use *together*?

## 11.5 One large server or several small ones?

> [!IMPORTANT]
> **🎤 "Would you build one MCP server for the whole company, or many?"**
>
> Several, but not one for each tool.
>
> - I cut where people and rights change. One server for each team or area, for example shop, customers and finance.
> - Then each has one owner, its own release, and its own key that can do only what is needed there.
> - If some tools need a stronger key or belong to another team, for example refunds in finance, I separate them, too. Otherwise, tools that are used together stay together.
> - But each server has to be run, watched and updated, so I don't cut more than necessary.
> - If the users should see only one address, I put a gateway in front.

**The problem.** The first server had three tools. It worked so well that every team added something. Now it has sixty tools, four teams wait for each other at each release, and its key can do *everything*: read orders, pay salaries, delete customers.

**An everyday example.** A pocket knife with thirty tools is great on a hike. In a workshop nobody uses it. There you find a carpenter's box and an electrician's box. Each box belongs to somebody, and the electrician can take theirs along without the saw. But nobody makes a box of its own for each screwdriver.

**Now the technical part.** Ask four questions. If the answer is different for two groups of tools, cut there:

1. **Who maintains it?** Two teams in one server wait for each other
2. **Which key does it need?** A server with the key for salaries shouldn't also read tickets from strangers. If it is broken into, everything that its key can do is lost
3. **Who uses it?** If two groups have hardly any tools in common, two servers are clearer. If only one tool is for fewer people, a right is enough ([8.5](08-login.md))
4. **How bad is a crash?** The report that eats all the memory shouldn't take the orders down with it

For our shop: reading and changing orders stays together, because one team looks after both. Customers (`crm`) are a server of their own, because they need another key. And refunds move out as soon as a finance team takes care of them.

And what speaks *against* cutting? Each server is one more service: with updates, alarms, a login, an owner. And if two tools are always used together, such as "find order" and "refund order", keep them together.

**It isn't forever.** Start with one server in clean parts: `shop.py`, `crm.py`. FastMCP can put them together with `mount`, as the gateway above does. If one part gets its own team or its own key, you move it out. Behind a gateway, nothing changes for the agent if the names stay the same.

**How the example fits.** Each box is a server with an owner. "Without the saw" is the key that can do only what is necessary.

**The limit.** There is no correct number. You have questions, not a rule.

## 11.6 What does it cost, and how do we limit it?

> [!IMPORTANT]
> **🎤 "Your agent has become expensive. Where do you look first?"**
>
> First I measure where the tokens go: by agent, by user and by question.
>
> - Usually it is the input. In each round, the model gets everything again: the instructions, the descriptions of all tools, and all results so far. So each round costs more than the one before.
> - I look at three things: too many tools, results that are too long, and too many rounds.
> - Then I switch on the prompt cache, because most of the text is the same each time.
> - And I set limits: a number of rounds for each question and a budget for each user per day.
> - At the end I count the cost for each *solved* task, not for each question.

**The problem.** In the test, one question cost two cents. In the first month, the bill is ten times higher than planned. Nobody has done anything wrong. What did you forget? **That the agent sends the whole conversation again in each round, with all tool descriptions.**

**An everyday example.** Imagine that you write letters with somebody who forgets everything. So you put copies of *all* previous letters into each envelope. The first letter weighs little. The tenth is a parcel. And if you also put the thick company handbook into each envelope, you pay the postage for the handbook ten times.

**Now the technical part.** The model remembers nothing between two rounds. The agent sends everything again each time ([10.1](10-own-agent.md)). I calculated an example. These are my assumptions: 500 tokens of instructions and question, tool descriptions with 3,000 tokens, each result has 1,000 and each answer of the model 100. The agent makes five calls one after the other, so there are six rounds. Each round is 1,100 tokens longer than the last one:

```output
round 1   3,500
round 2   4,600
round 3   5,700
…
round 6   9,000
sum      37,500
```

Now I change one thing at a time:

| What changes? | Input tokens |
|---|---|
| The example above | 37,500 |
| Descriptions 30,000 instead of 3,000 | 199,500 |
| Results 10,000 instead of 1,000 | 172,500 |
| Ten calls instead of five | 99,000 |

Look at the second line: 27,000 more tokens of descriptions cost **162,000** more, because they go along in each of the six rounds. And the last one: twice as many calls cost more than two and a half times as much, because the later rounds are always the longest.

### First measure

Before you change anything, find out *which* questions are expensive. Write down for each question: agent, user, number of rounds, and the tokens that the model reports. And with `size` in the record from 11.1 you see which tool gives the longest results. Often it is one tool or one kind of question.

### What helps?

Three things: send less, use the prompt cache, and take a cheaper model where it is good enough.

**1. Send less.** Fewer tools (10.4), shorter results ([4.5](04-good-tools.md)), and tools that do one whole job instead of five small steps ([4.2](04-good-tools.md)). This helps twice, because the model also chooses better.

**2. The prompt cache.** The provider keeps the beginning of your request for a short time. If the next request begins in the same way, this part is much cheaper.

- At Anthropic, for most models, writing into the cache costs 1.25 times the normal price, and reading it a tenth. (For some newer ones it is even less.)
- The cache lasts five minutes, and each use starts the time again.
- With it, the first line of the table costs as much as **14,100** normal tokens instead of 37,500, and the second **61,350** instead of 199,500.
- (Calculated, not measured. The beginning must also have a minimum length, and each round must start within five minutes after the last one.)

But the beginning must stay *exactly* the same. If something changes, everything from this place on costs the full price again. So don't put the time into the first line, and don't change the tool list in the middle of a chat.

**3. A cheaper model** for simple questions. But only if the eval from 11.2 says that it is good enough.

### Set limits

- **For each question:** at most eight rounds (10.1)
- **For each user and day:** a budget in tokens. Otherwise one person with a script uses up everything
- **For the whole system:** a limit at the provider, and an alarm at half of it

The budget is a counter for each user and day. LangChain writes the number of tokens into each answer of the model (`usage_metadata`), if the provider sends it. Three things are easy to get wrong:

- **Add up the tokens of every *round*,** not only of the last answer. In the example above, that one has only 9,000 of the 37,500. But don't count an old answer twice when the chat goes on
- **You know the price only afterwards.** So the last question can go over the limit. If that is too much, check before each round
- **With several copies** of your app, the counter must lie in a shared store such as Redis ([7.4](07-online.md))

### And the servers?

Running them costs something, too, but in a different way:

- **The machines:** for small servers often little
- **The services behind them:** some charge for each call. An agent that searches in a loop calls more often than a person
- **The people:** updates, questions, checks, nights with an alarm. For a small server, that can be the largest part

So also ask what it *brings*. "The agent costs 40 cents for each ticket" sounds expensive, until you know what a ticket costs without it. Count the cost for each *solved* task, not for each question. A cheap agent that solves nothing is expensive.

**How the example fits.** The copies are the chat so far, the handbook is the tool list. The prompt cache is a post office that says: "I know these first 200 pages already. You must still put them in, but they cost only a tenth."

**The limit.** My numbers show how it grows, not your bill. Prices and rules of the cache are different for each provider and change often. Measure it: each answer of the model says how many tokens it used.

## 11.7 Something went wrong. What do we do in the first hour?

> [!IMPORTANT]
> **🎤 "An MCP server was attacked. What do you do first?"**
>
> I notice it from an alarm, for example far more refunds than usual. First I stop it, then I look for the reason.
>
> - I switch the tool or the whole server off at the gateway, for everybody, and tell the owner and security right away.
> - Then I take back its keys, because switching off doesn't help if somebody has copied the key.
> - I save the logs before anything is deleted.
> - Then I look in the record: which calls since when, which users, which data? And I compare that with the system behind it.
> - If personal data could be concerned, I also call the data protection officer early, because in the EU there can be a limit of 72 hours for telling the authority.
> - The repair and the question 'how did that happen?' come after that.

**The problem.** It is Thursday, 31 December, a quarter to nine in the evening (UTC, as in the record). The alarm from 11.1 rings: thirty refunds in ten minutes. Normal are three each day. The agent is still running.

**An everyday example.** A water pipe bursts in the kitchen. You don't look for the hole first. You run to the main tap and turn the water off. Then you save what lies on the floor. Then you ring the neighbors below. And only after that comes the plumber. Whoever has to *search* for the main tap at that moment has a big problem.

**Now the technical part.** Four steps in this order, and one thing that runs beside all of them: **tell people.**

| Step | Do | Tell |
|---|---|---|
| 1 | Switch it off | Owner, security, your boss: "I am looking" |
| 2 | Take back the keys | |
| 3 | Save the traces | |
| 4 | Find the affected calls | Data protection officer, as soon as it could be about personal data |
| Later | Repair, learn | Customers, when you know who is affected |

**1. Switch it off.** At the gateway, that is one word in the file `off.txt`, the name of a tool or of a whole server. I tried it while Tom was connected:

```output
before:
  shop_order_status,
  shop_refund_order, crm_find_customer
off.txt: shop_refund_order
  shop_order_status, crm_find_customer
  refund -> Switched off for now.
off.txt: shop
  crm_find_customer
```

It worked with the next call, without a restart. A call that is already *running* goes on, and such a refund is still paid. With several copies of the gateway, the switch must lie in a shared store (11.3).

Then send one short message to the owner of the server and to security: "Thirty refunds in ten minutes, refund tool switched off at 20:45, I am looking."

One tool or everything? Here only the refunds look strange, so switch off this tool. If you aren't sure, switch off more. An hour without an agent is cheaper than thirty more refunds.

**2. Take back the keys.** Switching off closes the *normal* way. Whoever has copied the key of the server goes directly to the shop system.

- So: make new keys, and block the old ones.
- If you already know that one login was misused, block it, too. Often you learn that only in step 4.
- And remember [8.4](08-login.md): a token that your server checks by itself stays valid until it runs out, even if the login is blocked. So the gateway also needs a list of blocked users, which it asks at each call. (Our small one doesn't have that yet.)

**3. Save the traces.** Copy the logs, note the version of the server and the fingerprint of its tools. Don't delete the machine and don't "quickly install it again". Otherwise nobody can find out what happened.

**4. Find the affected calls.** Now the record from 11.1 pays off. Which refunds were started since 20:00, and by whom?

I searched the record for the tool, the time, and for `ok` *and* `error`. (The story is invented. So these lines are from my 300 random calls, not from a real attack.)

```output
A10 ('20:34:28', 'tom', 'ok')
A12 ('20:34:23', 'tom', 'ok')
…
A26 ('20:34:26', 'tom', 'ok')
    ('20:34:28', 'tom', 'ok')
    ('20:34:28', 'tom', 'ok')
…
```

All of them are from Tom. Did Tom do it, or did somebody use their login, or did the agent run wild? Ask Tom, and look at the traces of these calls.

And A26 is there three times. Was it also *paid* three times? **The record can't say that.**

- Our tool is protected as in [4.7](04-good-tools.md), so it paid once and said `ok` three times. Without that protection, it could be three payments.
- And an `error` can hide a refund that was paid (11.1).

So take this list and compare it with the payments in the shop or at the bank, in both directions.

- A payment without a line is the worst sign: perhaps somebody has a copied key and goes around the gateway.

And one more question belongs here: why did nobody have to say yes? With the rule from [9.5](09-attacks.md), a person would have confirmed each refund, and there wouldn't be thirty.

**And all the time: tell people.** The owner, the security team, your boss. If personal data could be concerned, also the data protection officer, *immediately* and not only when you know everything.

- In the EU, Article 33 of the GDPR says: the company tells the authority without undue delay and, where feasible, within 72 hours after it has become aware, unless a risk for the people is unlikely.
- Whether that applies isn't your decision. But if you say something only on Monday morning, the 72 hours are over.

### Prepare it before

- **Practice step 1.** Switch off a server on a quiet morning, with an announcement. Does it work? Who is allowed to do it? Does the agent say something sensible to the user?
- **One page for each server:** owner, phone number, how to switch it off, where its keys are made, which data it sees. Most of it is already in the form from 11.4
- **Afterwards: learn.** What made it possible, and why did you notice it only then? Ask about the system and not about the guilty person. Otherwise nobody tells you anything next time. And the attack becomes a new test and a new question for the eval

**How the example fits.** The main tap is the gateway, and the neighbors are the people whose data is concerned.

**The limit.** That is a plan for the first hour, not for the whole thing. Large companies have a team for that, and its rules come before this list.

## What to remember

- **One line for each call:** when, who, which agent, which tool, how it ended, how long, trace ID. No tokens, no complete inputs. And `ok` doesn't prove that something was paid
- **Watch the number of dangerous calls,** not only the errors
- **An eval gives you a score.** A better text for one tool can make another one worse. Include questions that need no tool, and keep some aside
- **A gateway** builds login, rights, record and limits once. The servers behind it accept only the gateway. And take care that the person doesn't get lost
- **A list of allowed servers** with a short form, two speeds, an owner and an end date. And technology that enforces it
- **The official registry checks names,** not quality
- **Cut servers where the owner, the key or the users change**
- **Cost = the sum of all rounds,** and each round sends everything again. Fewer tools, shorter results, a prompt cache, a budget
- **First hour:** switch off, take back keys, save traces, find the calls, tell people

## Check yourself

<details class="qa">
<summary>1. You improve the description of one tool. The question that was wrong now works. Why isn't that enough?</summary>

The new text can take questions away from other tools. In the test, three mistakes disappeared and three new ones came, with the same score. So always run the whole set, also with questions that you didn't use for improving (11.2).

</details>

<details class="qa">
<summary>2. You put a gateway in front of a server that shows "my orders". Now everybody sees nothing or the wrong orders. Why?</summary>

The server sees only the gateway as the caller, not the person. The gateway must exchange the token of the user for one for this server, with the person in it. Without that, a tool such as "my orders" can't work there (11.3, 8.7).

</details>

<details class="qa">
<summary>3. Your agent makes ten calls instead of five. Why does the input cost more than twice as much?</summary>

Each round sends everything so far again. The later rounds are longer than the first ones. In my example it went from 37,500 to 99,000 tokens (11.6).

</details>

<details class="qa">
<summary>4. You have switched off the attacked server. Why aren't you finished?</summary>

The attacker may have copied the key and can go directly to the system behind it. So take back the keys, save the logs, find the affected calls and tell the responsible people (11.7).

</details>

## How this chapter was checked

- **Written on 31 December 2026** from the pages below, which I opened, and from my own tests with FastMCP 4.2.12 and Python 3.13 on Linux
- **Tested in 11.1:** the record with good, failed and refused calls, the numbers over 300 calls, one trace through three programs
- **Tested in 11.2:** the function `score` with three versions of the descriptions and six held-out questions. The "model" was a word search, not a real model. `make_choose` ran only with prepared answers. So the scores say nothing about a real model
- **Tested in 11.3 and 11.7** (some of it by a second checker with their own programs)**:** the gateway with two servers and two users, the way around it, a client for each person with prepared tokens, a server that is down or hangs, resources and prompts, a tool that asks the user, a disk that is full, switching off a tool and a server while a user is connected, a call that is already running, the times on one computer, the search in the record
- **Only calculated in 11.6:** the token table and the effect of the cache
- **The names:** in the tests, the two employees were called Anna and Ben. I changed only the names
- **I shortened the outputs,** broke long lines, and wrote the labels in them myself
- **Only read:** the storage that can't be changed, both products for gateways, the settings in Claude Code, the public registry, LangSmith and Langfuse, the numbers of Anthropic, the GDPR
- **My advice, not a rule:** the limits for alarms, the form and the two speeds, when to use a gateway, where to cut servers, the size of a budget, the order of the first hour. For questions of law, ask your legal department

### Sources

- MCP: [reserved fields such as `traceparent`](https://modelcontextprotocol.io/specification/2026-07-28/basic) · [the official registry](https://modelcontextprotocol.io/registry/about) · [its rules for moderation](https://modelcontextprotocol.io/registry/moderation-policy)
- FastMCP: [OpenTelemetry](https://gofastmcp.com/docs/servers/telemetry) · [middleware](https://gofastmcp.com/docs/servers/middleware) · [proxy](https://gofastmcp.com/docs/servers/providers/proxy) · [putting servers together](https://gofastmcp.com/docs/servers/composition)
- Logs: [OWASP, logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) · [Amazon, S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
- Evals: [Anthropic, evals for agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) · [Anthropic, writing tools](https://www.anthropic.com/engineering/writing-tools-for-agents) · [LangSmith](https://docs.langchain.com/langsmith/evaluation-concepts) · [Langfuse](https://langfuse.com/docs/evaluation/overview)
- Gateways: [Azure API Management](https://learn.microsoft.com/en-us/azure/api-management/mcp-server-overview) · [Amazon Bedrock AgentCore Gateway](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html)
- Allowed servers: [Claude Code](https://code.claude.com/docs/en/managed-mcp)
- Cost: [Anthropic, prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- Problems: [GDPR, Article 33](https://gdpr-info.eu/art-33-gdpr/)
