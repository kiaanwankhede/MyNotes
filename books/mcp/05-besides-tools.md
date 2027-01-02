# Chapter 5: What can a server do besides tools?

*You learn to offer data and ready-made prompts, to ask the user a question in the middle of a tool, and to judge which newer and older parts of MCP you need.*

> [!NOTE]
> **How to read this chapter**
> - You need Chapters 1 to 4, above all the messages from [3.1](03-one-tool-call.md) and the safe repeat from [4.7](04-good-tools.md)
> - The chapter has six sections. The most important one is 5.4: a tool that asks the user. It has a core, and a second part that you can read later
> - Who the user is, and what they may do, is a topic for Chapter 8. The tools in this chapter leave it out
> - If you have little time, read 5.1 and 5.4. Read 5.5 and 5.6 before an interview: old answers are common there

## 5.1 Tool, resource or prompt?

> [!IMPORTANT]
> **🎤 "What can an MCP server offer, and who decides about each part?"**
>
> Three things: tools, resources and prompts. The difference is who decides.
>
> - The model decides to call a tool.
> - The app decides how a resource gets into the conversation.
> - And the user picks a prompt, for example with a slash command.
> - In practice I put everything important into tools, because not every app reads resources or shows prompts.

**The problem.** Your shop has return rules. The assistant needs them often. Do you write a tool `get_return_rules`? Or is this one of those "resources"? And the text that your support team pastes into the chat every morning, is that a prompt? All three are possible, and all three would somehow work. **The best choice depends on who should start it: the model, the app or the user.**

**An everyday example.** Think of a team meeting. A new colleague sits in it and is supposed to help.

- During the talk, the colleague decides: "I'll check the stock in the warehouse." Nobody ordered this step. They found it useful
- The person who runs the meeting lays a folder with papers on the table. The colleague didn't ask for it. It is just there
- You say to the colleague: "Today we use the agenda for complaints." You picked it from a list of ready agendas

**Now the technical part.** These are the three next to each other:

| | Who starts it? | May it change something? |
|---|---|---|
| **Tool:** a function | The model | Yes |
| **Resource:** data to read | The app | No |
| **Prompt:** a ready message with blanks | The user | No, it is only text |

In our shop: cancelling an order is a tool, the return rules can be a resource, and "answer a complaint" is a prompt.

Each one has a request for the list and a request for the thing itself:

- **Tool:** `tools/list`, then `tools/call`
- **Resource:** `resources/list`, then `resources/read`
- **Prompt:** `prompts/list`, then `prompts/get`

Two of these need a sentence more:

- **Resource:** the app decides **how** the data gets into the conversation. One app adds it by its own rules. Another one shows a list and lets the user pick
- **Prompt:** the user types `/` and picks a command. (You perhaps call everything that you type into a chat a "prompt". In MCP, it is only the ready-made text that a server offers)

"Decides" means: who starts it. It doesn't mean who wrote it. You, the author of the server, write all three.

**How do I choose?** Ask in this order:

1. **Does it change something?** Then it is a tool
2. **Must the model find something out by itself during the chat?** Then it is a tool, too, even if it only reads
3. **Is it a fixed text or file that a person would attach to a chat?** Then it can be a resource
4. **Is it an instruction that people type again and again?** Then it can be a prompt

### A tool that only reads, or a resource?

Both can give you the return rules. The difference is what has to happen first:

- **With a tool `get_return_rules`:** a customer asks about a return. The model notices that it needs the rules and calls the tool. Nobody else has to do anything
- **With a resource:** the app must have put the rules into the chat before. If it didn't, the model often doesn't even know that they exist

So if you aren't sure, build a tool. For the return rules I would offer both, and 5.2 shows how.

### Do I need resources and prompts at all?

For many servers: no. Almost all servers have tools, and fewer than half have the other two. The analytics company Amplitude writes about its own server: "only one in ten users is on a client that reads resources." Those are the numbers of one company, but the lesson is useful: **what the model must know in every app belongs in a tool.** Resources and prompts come on top.

**And in my LangChain agent?** The adapter gives your agent only the tools. If you want resources or prompts there, your own code must fetch them with FastMCP's client ([10.2](10-own-agent.md)).

**How the example fits.** The check in the warehouse is the tool call: the colleague is the model, and it was their own idea. The folder is the resource: the app puts it on the table. The agenda is the prompt: you pick it. The example is weak at one point: a model can't walk to the warehouse. It only asks for the call, and the app carries it out ([1.2](01-what-is-mcp.md)).

**The limit.** The specification says who *should* be in control. It doesn't force an app to build it like this. Claude Code is a good example: the user can attach a resource with `@`, and in addition the app gives the model tools to list and read resources. So there, the model can decide, too.

## 5.2 How do I offer data to read?

> [!IMPORTANT]
> **🎤 "What is a resource, and what do you do when the data gets old?"**
>
> A resource is data that a server offers under a fixed address, a URI.
>
> - The client can list the addresses and read one. The app then puts the text into the conversation.
> - Two things help against old data. The server says how long an answer may be kept.
> - And a client can listen for a message that a resource has changed. That message contains only the address, so the client reads again.
> - For important facts, my tool checks the data again when it acts.

**The problem.** Last week, the shop changed its return time from 30 to 14 days. The assistant still tells customers "30 days". Your file is correct. But the app read it yesterday and works with its copy.

**An everyday example.** You take a photo of the timetable at your bus stop. The photo is handy: no walk to the stop each time. In December the times change, and your photo doesn't know it. Two things would help. On the timetable stands "valid until 12 December". Or the bus company sends you a message: "Line 7 has a new timetable." Then you still have to look at the new one yourself.

**Now the technical part.** First the whole way of a resource, from the server to the model:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 70, "width": 110, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant A as App
    participant S as Server
    A->>S: resources/list
    S-->>A: shop://return-rules
    Note over A: user or app picks it
    A->>S: resources/read
    S-->>A: the text
    Note over A: text goes to the model
```

The model didn't ask for anything here. It gets the text together with the question of the user.

### How do I write one?

The function carries `@mcp.resource` and an address:

```python
RULES = "Return within 30 days."

@mcp.resource(
    "shop://return-rules",
    mime_type="text/markdown",
)
def return_rules() -> str:
    """The return rules of the shop."""
    return RULES
```

- **`shop://return-rules`** is the address, a **URI**. It looks like a web address, but no browser can open it. `shop` is a name that I made up. The specification says that `https://` should be used only if the client can load the page from the web by itself. For everything else you take another name, and your own is fine
- **`mime_type`** says what kind of data it is. Here: text with Markdown
- **The function runs only when somebody reads** the address, not when the server starts

The client asks with `resources/list` what there is. The answer for our resource:

```output
{
  "name": "return_rules",
  "uri": "shop://return-rules",
  "description":
    "The return rules of the shop.",
  "mimeType": "text/markdown"
}
```

(I left out a technical field of FastMCP.) You see only the label, not the content. The content comes when the client sends `resources/read` with the address. This is the important part of the answer:

```output
"ttlMs": 0,
"cacheScope": "private",
"contents": [
  {
    "uri": "shop://return-rules",
    "mimeType": "text/markdown",
    "text": "Return within 30 days."
  }
]
```

`contents` is a list, because one address can bring several parts. Pictures and other files are possible, too: then `blob` stands there instead of `text`, with the file written as letters (base64). The first two lines are about old data. I explain them below, under "What if the data gets old?".

### One address for many products

You don't want to write one function for each of your 5,000 products. So you put a blank into the address:

```python
@mcp.resource(
    "shop://products/{product_id}",
    mime_type="application/json",
)
def product(product_id: str) -> str:
    """Name and price of a product."""
    p = PRODUCTS.get(product_id)
    if p is None:
        raise ResourceError(
            f"No {product_id} here.")
    return json.dumps(p)
```

This is a **resource template**. If the client reads `shop://products/P2`, the function gets `product_id="P2"` and answers:

```output
{"name": "Headphones", "price": 120.0}
```

**How does a client know that `P2` exists?** Not from `resources/list`. The template has its own list, `resources/templates/list`, and there stands only the address with the blank. So the number must come from somewhere else, for example from a tool. In [4.4](04-good-tools.md), a tool returned a `resource_link`: the tool finds the product and hands over its address. Then the app can read it.

These three names belong together:

| Name | What is it? | Example |
|---|---|---|
| Resource | One fixed address | `shop://return-rules` |
| Template | An address with a blank | `shop://products/{product_id}` |
| Resource link | An address in the result of a tool | `shop://products/P2` |

**What if the product doesn't exist?** Then the function raises a `ResourceError` (from `fastmcp.exceptions`). The client gets this:

```output
"error": {
  "code": -32603,
  "message": "No P9 here."
}
```

Don't rely on the number. For a missing resource, the specification wants `-32602`. But if the error comes from your own function, FastMCP sends `-32603`, "something went wrong inside the server".

Do you see the difference to a tool? After a `ToolError`, there is a `result` with `isError: true`, for the model ([4.6](04-good-tools.md)). Here it is an `error`, for the program. That fits: the app asked, not the model.

**Be careful with the value in the blank.** It comes from outside, so treat it like any input:

- **The danger.** `../` means "one folder up". If your function opens a file with this value, somebody can try `../secret` and read a file that you didn't want to offer
- **What FastMCP does.** It refuses such values before your function runs. In my test, the client got only `Resource not found`
- **What you must do.** If you open files, check that the final path is inside your folder. And check whether this user may see this product

### Resource or search?

For many texts, build a search tool.

- MCP has no request such as "find the text that fits this question". A client can only list resources and read one of them
- So 20,000 wiki pages as resources help a model little, unless the app builds its own search over them
- The search tool finds the few texts that fit and returns them, or links to them

### What if the data gets old?

There are two ways to deal with this:

| | `ttlMs` | Update message |
|---|---|---|
| What does it say? | "This copy is good for five minutes" | "This address has changed" |
| Who must act? | The client looks at the time | Your code sends it |
| What can go wrong? | The data changes earlier | The client doesn't listen |

**Way one: `ttlMs`,** the time in milliseconds in the answer above. `0` means: treat this as old at once. FastMCP sends 0 if you say nothing. You can set a time for the whole server, in seconds:

```python
mcp = FastMCP("Shop", cache_ttl=300)
```

Now an answer says `"ttlMs": 300000`, five minutes. This holds for the lists, too, also for the list of tools ([3.2](03-one-tool-call.md)). The time is only a hint: your data may change earlier, and a client may ask earlier.

**`cacheScope`** says for whom the copy is good. `private` means: only for the same login. `public` means: a program in between may give the same copy to everybody. Never write `public` on data that belongs to one customer.

**Way two: the update message.** The client opens a request that stays open, `subscriptions/listen`, and names the addresses. Your part is one line in the function of your program that saves the new rules:

```python
async def save_rules(text: str):
    global RULES
    RULES = text
    await mcp.notify_resource_updated(
        "shop://return-rules")
```

I tried it. My client listened. First I changed the text without the last line, then with it:

```output
changed, but no message sent:
  nothing arrives
after notify_resource_updated:
  ResourceUpdated(
    uri='shop://return-rules')
client reads again:
  Return within 14 days.
```

- **FastMCP doesn't notice that your data changed.** You must send the message. If another program changes the data, your server must look from time to time itself, or you choose a short `ttlMs`
- **Only the address arrives,** not the new text. The client has to read again
- **With several copies of the server,** the message reaches only the clients of the copy that sent it. In my test with two copies, the client at the other one heard nothing. For this case, a short `ttlMs` is the simple way out
- **If the connection breaks,** the messages of that time are gone. So a client should read again after a new connection

**How the example fits.** The timetable at the stop is the resource, your photo is the copy in the app. "Valid until" is `ttlMs`. The message about line 7 is the update message: it says *that* something changed, not *what*. One difference: a printed "valid until" is normally kept. A `ttlMs` is only a good guess.

### Does a running chat get the new text by itself?

**No.** This is the most important point of the section. What the model has read stands in the conversation. If the app doesn't put in the new text, the model goes on with the old one.

So for facts that decide about money, such as a price or a return time, don't trust the conversation. Let the **tool** check them again when it acts. A tool `start_return` looks at the current rules itself.

**The limit.** Not every app reads resources (5.1). My advice is to write the data once and offer it twice:

```python
@mcp.tool
def get_return_rules() -> str:
    """Get the return rules of the
    shop: time limit, exceptions."""
    return RULES
```

## 5.3 How do I offer ready-made prompts?

> [!IMPORTANT]
> **🎤 "What is an MCP prompt, and when do you use one?"**
>
> A prompt is a ready-made message with blanks that the server offers and the user picks, in some apps as a slash command.
>
> - I use it for tasks that a team does again and again in the same way.
> - The client sends the values, the server returns the finished text, and the app puts it into the conversation.
> - It is only text: it can't force the model to follow it. So rules that must hold belong in the tools.

**The problem.** Ten people in your support team answer complaints. Each of them writes other instructions to the AI. One forgets to say "don't promise a refund", and the draft promises one. You want one good text that all use, and you want to improve it in one place.

**An everyday example.** A washing machine has programs: "Wool", "Sport", "Quick". The maker thought about water, time and speed. You turn the knob, perhaps set the temperature, and press start. You didn't invent the program, but *you* chose it. The machine doesn't start "Wool" by itself.

**Now the technical part.** This happens when a user picks a prompt:

1. The app asks for the prompts with `prompts/list` and shows them, for example after `/`
2. The **user** picks one and fills in the blanks
3. The app sends `prompts/get` with the values
4. The server returns the finished text
5. The app puts the text into the conversation, and now the model starts to work

In your server, a prompt is a function that returns text:

```python
@mcp.prompt
def answer_complaint(
    order_id: str,
    tone: str = "friendly",
) -> str:
    """Draft a reply to a complaint
    about one order."""
    return (
        f"Look up order {order_id}. "
        "Read the return rules. "
        f"Then draft a {tone} reply. "
        "Don't promise a refund. "
        "Show me the draft and "
        "send nothing."
    )
```

With `prompts/list`, the client sees the name, the description and the blanks:

```output
{
  "name": "answer_complaint",
  "description": "Draft a reply to a
    complaint about one order.",
  "arguments": [
    { "name": "order_id",
      "required": true },
    { "name": "tone",
      "required": false }
  ]
}
```

(Shortened by one technical field. The real description contains a line break, written as `\n`, because my docstring has two lines.) `tone` isn't required, because it has a default value. After `prompts/get`, the server answers with the finished message:

```output
"messages": [
  {
    "role": "user",
    "content": {
      "type": "text",
      "text": "Look up order A17.
        Read the return rules. Then
        draft a formal reply. Don't
        promise a refund. Show me the
        draft and send nothing."
    }
  }
]
```

(I broke the long text so that it fits here.)

Look at `"role": "user"`. The text goes into the conversation as if the user had typed it. Nothing has happened yet: no order was looked up. Only now the model reads the text and starts to call tools.

In Claude Code, a prompt becomes a command. If the server is called `shop`, the user types:

```text
/mcp__shop__answer_complaint A17 formal
```

(The menu of Claude Code may show it with a shorter name, `/shop:answer_complaint`.)

The values come after the name, with spaces between them.

**What if somebody types `angry` as the tone?** Your function must check it, as in a tool. For example with `tone: Literal["friendly", "formal", "short"]` from [4.1](04-good-tools.md): in my test, `angry` then brought an `error` with the code `-32602`, "wrong values".

**Can the app suggest values while the user types?** Yes, this is called **completion**. The user types `f`, and your server answers `friendly, formal`. In FastMCP you write one function with `@mcp.completion` for it. You will rarely need it: in a count of more than 10,000 servers, only 1.5 % had it.

### Prompt, system prompt or description?

An instruction can stand in many places. They differ in who gets it and whether you can rely on it:

| Where? | Good for | Who sees it? |
|---|---|---|
| Description of a tool ([4.1](04-good-tools.md)) | How to use this one tool | The model, whenever it sees the tool |
| `instructions` of the server ([3.2](03-one-tool-call.md)) | How the tools work together | The model, but not in every app |
| Prompt | A task that a user starts | The model, only after the user picked it |
| System prompt | The role of your own agent | The model, but only in **your** agent |
| Skill (5.6) | A long instruction with files | The model, only in some apps |
| **Code of the tool** | A rule that must hold | Nobody has to see it. It always works |

The system prompt isn't a part of MCP. You write it in your LangChain agent. An MCP server can't set it, because the agent belongs to somebody else.

Only the last line is a lock. All the others are text.

**How the example fits.** You are the maker of the machine and write the program. The user turns the knob. The temperature is the argument `tone`. One thing is different, and it matters: a washing machine follows its program exactly. A model reads the text and *usually* follows it.

**The limit.** A prompt guarantees only that everybody who picks it starts with the same text. "Don't promise a refund" is a request, not a lock. The user can change the text or not use the prompt at all. So if a refund needs a yes, build the check into the refund tool.

Before you write ten prompts, look at which app your users really have and try one prompt there.

## 5.4 How can a tool ask the user something?

> [!IMPORTANT]
> **🎤 "How does elicitation work in the current version of MCP?"**
>
> Elicitation means that a tool asks the user for something.
>
> - The tool doesn't wait. It ends with `input_required` and a question.
> - The app asks the user and calls the same tool again, with the answer. The specification calls this multi round-trip requests.
> - The function runs again from the top, so I must not change anything before I ask.
> - This isn't a session: the app carries the state, and the server remembers nothing. If I run several copies, they need the same key to read it.
> - Only a clear yes counts: the user must accept and tick the box. Everything else means no.
>
> **If they ask further:**
>
> - Before July 2026, the server sent a request to the client and waited in the middle of the function.
> - The state is called `requestState`. It goes through the client, so it must be protected.
> - For passwords I send a link to a web page, never a form.

**The problem.** The user writes: "Cancel my order." The model calls `cancel_order("A17")`. But the order costs 120 euros, and perhaps the user meant another one. You want a clear yes from a person before something is lost. A sentence such as "Ask the user first" in the description isn't enough: the model can forget it. The question must come from your code.

**"But the app already asks!"** Yes, many apps do. In [2.3](02-first-server.md) you saw the window *may I run this tool?* That is something else:

| | The window of the app | The question of your tool |
|---|---|---|
| Who decides that it comes? | The app, and the user can often switch it off | Your code |
| What does it show? | The tool and its inputs: `A17` | What only the server knows: 120 euros |
| In your own agent | You must build it | It arrives, and you must show it ([10.2](10-own-agent.md)) |

For a harmless tool the window is enough. For something expensive I want the question, because I don't know what the app does. Then a user may see both: first the window, then the question.

**An everyday example.** You bring a chair back to a very large furniture shop. There are ten service desks.

At desk 3, the clerk looks at your chair and says: "You get 120 euros back, but only as a voucher. Is that all right? Please think about it."

You get a slip with a stamp: *chair, 120 euros, voucher, valid today*. The clerk doesn't wait for you and forgets you at once. You drink a coffee, and then you go to desk 8 with the chair, the slip and your answer.

The clerk there has never seen you. But the slip has everything, and the stamp shows that nobody changed the numbers.

**Now the technical part.** I start with the flow, then comes the code, and then what can go wrong.

### How does it work, now and before?

**Now: two calls.** The tool ends with a question, and the app calls it again:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 70, "width": 110, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant A as App
    participant S as Server
    A->>S: cancel_order A17
    S-->>A: question + state
    Note over A: user says yes
    A->>S: same call + yes + state
    S-->>A: A17 is cancelled
```

1. The app calls the tool. The tool finds out that it needs an answer. It **ends** with the result `input_required`. The question is in it
2. The app shows the question to the user
3. The app calls **the same tool with the same inputs again**, and adds the answer
4. The function runs **from the top**, finds the answer and goes on

The model asks only for the first call. The second one comes from the app alone. So the model sees one call and one result.

**Before July 2026: one long call.** The function really waited in the middle:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 70, "width": 110, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant A as App
    participant S as Server
    A->>S: cancel_order A17
    Note over S: function waits
    S->>A: question
    Note over A: user says yes
    A-->>S: yes
    S-->>A: A17 is cancelled
```

Look at the second arrow: here the **server** sends a request. That is no longer allowed ([3.1](03-one-tool-call.md)). And one process had to wait the whole time, until the user came back from lunch.

**What is better now?** Between the two calls, nothing waits in your server. So another copy of the server can take the second call. But only if you prepare it: **all copies need the same secret key** to read the state. FastMCP makes a new key in each process, and then the second copy refuses the call. [7.4](07-online.md) shows the setting.

### What do all these names mean?

- **`input_required`:** the kind of result that means "I need something first"
- **`inputRequests`:** the questions, from the server
- **`inputResponses`:** the answers, from the app
- **`requestState`:** the slip. The server makes it, and the app carries it

In Python, the last three have a `_`: `input_requests`, `input_responses`, `request_state`.

**Elicitation** is the name of the idea: a tool asks the user. **Multi round-trip requests** is the name of the way with several calls. Resources and prompts may ask in this way, too.

**Isn't `requestState` just a session again?** No. With a session, the **server** remembers, and only the copy that knows you can help ([3.3](03-one-tool-call.md)). Here the **app** carries everything, and the server forgets you. It is the slip in your hand and not the paper on the clerk's desk.

### Which cases must the tool handle?

Before you read the code, look at what it must do each time it starts:

| What does the tool find? | What does it do? |
|---|---|
| Order shipped or unknown | An error for the model |
| Already cancelled | Says so. The wish is fulfilled |
| The app can't ask | Nothing, and says where the user can do it |
| No state: first call | **Asks** |
| State, but no clear yes | Cancels nothing |
| A yes, but the total has changed | **Asks again** |
| A yes, and all is the same | **Cancels** |

### The tool

It uses four small helpers:

- **`find_open`** returns the order. If it is unknown or already shipped, it raises a `ToolError`
- **`can_ask`** says whether the app can show a question
- **`ask`** builds the question
- **`said_yes`** looks at the answer

The last two come right after the tool, and the first two a little later.


```python
@mcp.tool
async def cancel_order(
    order_id: str, ctx: Context
) -> str | InputRequiredResult:
    """Cancel an open order.
    Asks the user before it cancels."""
    order = find_open(order_id)
    if order["status"] == "cancelled":
        return f"{order_id} is cancelled."
    if not can_ask(ctx):
        return (
            "This app can't ask the "
            "user. Nothing was "
            "cancelled. They can do it "
            "at shop.example/orders.")

    total = str(order["total"])
    question = (
        f"Cancel {order_id} for "
        f"{total} euros?")

    if ctx.request_state is None:
        return ask(question, total)
    if not said_yes(ctx):
        return (
            "Not cancelled. The user "
            "didn't say yes. Don't try "
            "again on your own.")
    if ctx.request_state != total:
        return ask(
            "The total changed. "
            + question, total)

    order["status"] = "cancelled"
    return f"{order_id} is cancelled."
```

`ctx` is the **context** of this call. FastMCP hands it in. The model doesn't see it: in the input schema there is only `order_id`.

Read the function twice, once for each call.

- **First call.** The order is open, and `ctx.request_state` is `None`. So nobody has been asked yet. The tool ends with the question and keeps the total, 120, as the state
- **Second call.** Everything runs from the top, and the order is looked up again. Now there is a state, so the tool looks at the answer. If it was a yes and the total is still 120, the order is cancelled

**Why does it compare the total?** Perhaps somebody adds a product to the order while the user is thinking. Then the user has said yes to 120 euros, but the order costs 150 now. A yes to the old amount isn't a yes to the new one. So the tool asks again.

**Why "Don't try again on your own"?** Without this sentence, the model might call the tool once more, and the user gets the same question again.

### How does the question look?

The user should see a sentence and a box for a tick. So you describe a small form:

```python
from fastmcp import FastMCP, Context
from mcp.types import (
    ElicitRequest,
    ElicitRequestFormParams,
    InputRequiredResult,
)

def ask(question, total):
    form = ElicitRequestFormParams(
        message=question,
        requested_schema={
            "type": "object",
            "properties": {
                "sure": {
                    "type": "boolean",
                    "title":
                    "Yes, cancel it"}
            },
            "required": ["sure"],
        },
    )
    name = f"confirm-{total}"
    return InputRequiredResult(
        result_type="input_required",
        input_requests={
            name: ElicitRequest(
                params=form)},
        request_state=total,
    )
```

From the inside to the outside, there are three layers:

1. **The form:** the sentence for the user, and one yes/no field called `sure`. A form can only be simple: text, numbers, yes/no and lists to choose from
2. **The name of the question:** `confirm-120`. The answer comes back under the same name
3. **The result:** "I need something first", with the question and the state

**Why is the amount in the name of the question?** Because comparing the state isn't enough in every app.

When a tool asks something, LangChain stops the agent with an **interrupt**. You know it from human-in-the-loop. Your program shows the question, and when it has the answer, the agent goes on. But LangChain starts the tool from the beginning again, without the state.

Now think of an order that has changed during this time, from 120 to 150 euros. There is no old state to compare. But the name doesn't fit any more: the tool asks for `confirm-150`, and the stored answer is called `confirm-120`. In my test, the agent stopped with an error, and nothing was cancelled.

### When is it a yes?

```python
def accepted(ctx, name):
    answers = ctx.input_responses or {}
    a = answers.get(name)
    if a and a.action == "accept":
        return a
    return None

def said_yes(ctx):
    old = ctx.request_state
    a = accepted(ctx, f"confirm-{old}")
    if a is None:
        return False
    values = a.content or {}
    return values.get("sure") is True
```

It looks like a lot of code for a yes. But an answer can mean different things:

| What the user did | What arrives | Is it a yes? |
|---|---|---|
| Ticked the box and sent it | `accept`, `sure` is true | **Yes** |
| Sent it without the tick | `accept`, `sure` is false | No |
| Pressed "Decline" | `decline` | No |
| Closed the window | `cancel` | No |

Careful with the word `cancel`: it means that the *question* was closed, not that the order should be cancelled.

### What goes over the line?

This is the answer of the server to the first call:

```output
"resultType": "input_required",
"inputRequests": {
  "confirm-120": {
    "method": "elicitation/create",
    "params": {
      "message":
        "Cancel A17 for 120 euros?",
      "mode": "form",
      "requestedSchema": { … }
    }
  }
},
"requestState": "v1.COWR_bOQqGj29…"
```

(I left out the schema and most of the long state.) `elicitation/create` looks like a request from the server. But it is only a part of the answer. The state is `120`, and FastMCP has encrypted it.

The second call has a new `id` and the same tool with the same inputs:

```output
"name": "cancel_order",
"arguments": { "order_id": "A17" },
"inputResponses": {
  "confirm-120": {
    "action": "accept",
    "content": { "sure": true }
  }
},
"requestState": "v1.COWR_bOQqGj29…"
```

Two fields are new: `inputResponses` with the answer, and `requestState`, which comes back exactly as it was.

### The rule to remember: nothing before the question

The function runs from the top each time. I built a wrong tool that sends an email **first** and asks then. One call by the model, one yes from the user:

```output
test client:      2 emails
LangChain agent:  3 emails
```

- **The test client** calls twice: once for the question, once with the yes
- **LangChain** calls three times: once for the question, once again after the interrupt, and once with the yes ([10.2](10-own-agent.md) shows why)

So before the question, only read and check. Everything with an effect comes after the yes.

And because a client can repeat the last call, too, the rules from [4.7](04-good-tools.md) still hold. In a real database, the checks (still open? still the same total?) and the change must be one step, so that nothing can come in between.

> [!TIP]
> **This was the core of 5.4.** You can go on to 5.5 here and read the rest when you build such a tool.

### What if the app can't ask?

The client says in each request what it can do ([3.2](03-one-tool-call.md)). If `elicitation` is missing there, a server must not send a question. FastMCP then ends the call with the error `-32021`, and nothing is cancelled. That is safe, but not friendly. So `cancel_order` looks first. These are the two checks:

```python
def can_ask(ctx):
    s = ctx.session
    caps = s.client_capabilities
    if not (caps and caps.elicitation):
        return False
    e = caps.elicitation
    only_links = e.url and not e.form
    return not only_links

def find_open(order_id):
    # Chapter 8: and is it *their* order?
    order = ORDERS.get(order_id)
    if order is None:
        raise ToolError(
            f"No order {order_id}. Ask "
            "the user for the number.")
    if order["status"] == "shipped":
        raise ToolError(
            "Already shipped. It can't "
            "be cancelled any more.")
    return order
```

(`ctx.session` is only a name in FastMCP. The session from old MCP versions isn't coming back.) There are two kinds of questions: a **form**, as here, and a **link**, which comes in a moment. An app that can only do links can't show our form, and that is what `only_links` finds out. An empty entry, `elicitation: {}`, counts as "forms". The specification says so, because of older clients.

**Never go on without the yes** only because the app can't ask. This isn't a made-up danger. The MongoDB server says in its description: "If the client does not support elicitation, the tool will execute without confirmation."

**Can't the model ask the user instead?** You could add an input `confirmed: bool`, and the model sets it to true "after it has asked". But then the model says yes, not the user. In a study from November 2026, six programs got the task to delete a note, with a tool that has such a field. In five of them, the model simply set it to true, and nobody was asked.

**And old apps?** With an old connection, this tool fails with a clear error, and nothing is cancelled. FastMCP has another way for them, `await ctx.elicit(…)`, and [7.6](07-online.md) has a tool that can do both. You see it in the Inspector from Chapter 2, too: it starts in the old way, so for this tool it needs `--protocol-era modern` ([2.2](02-first-server.md)).

### Can somebody change the state?

The state goes through the user's app, so somebody could try. Imagine a refund tool that writes the amount into the state and pays out what comes back. Then somebody turns 120 into 1,200. The specification says: a server must treat the state as if an attacker had written it.

FastMCP encrypts it for you. I tried to trick it, and it refused each time:

- a state with three changed letters
- a state from another order. It belongs to one tool with exactly these inputs
- a state that was too old. The normal time is **10 minutes**, so a user who answers after an hour must start again
- a state from another server process, without the common key

The client always gets `Invalid or expired requestState`. The true reason stands only in the log of the server.

Two things the encryption doesn't do:

- **It doesn't make the state single-use.** Within ten minutes, the same yes can be sent twice. Your own check must catch that. Ours does: a cancelled order isn't cancelled again
- **Without a login, it doesn't tie the state to a person.** With a login, FastMCP writes the user into the state, if the login says who the user is

And one more trick: a client can send a yes in the very first call, to a question that you never asked. Our tool isn't fooled. It looks at the **state** first, and there is none. So it asks.

### How do I ask for a password or a payment?

Not with a form. A form goes through the app, and the app could write the value into a log. So the specification forbids to ask for passwords, API keys or card data in a form. For this there is the second kind, the **URL mode**: the tool sends a link.

| | Form | Link (URL mode) |
|---|---|---|
| Good for | A yes, a choice, an address | Passwords, keys, payments |
| Where does the user type? | In the app | On your web page |
| Who sees the value? | The app and your server | Only your web page |
| What does `accept` mean? | "I sent the form" | "I agree to open the page" |

You know the idea from the supermarket: you type your PIN into the card terminal. The cashier doesn't see it. They only learn whether the payment worked.

**The last line of the table causes real errors.** With a link, `accept` doesn't mean "I have paid". So how does the tool find out? Your web page writes it into your database, and the tool looks there:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 24, "width": 92, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant A as App
    participant S as Server
    participant W as Web page
    A->>S: pay_order A17
    S-->>A: link
    Note over A: user opens it
    A->>S: same call + accept
    S-->>A: not paid yet
    Note over W: user pays here
    Note over S,W: page saves "paid"
    A->>S: new call
    S-->>A: A17 is paid
```

*The last call is a new one from the model, after the user has written "done".*

The tool looks into the database first:

```python
@mcp.tool
async def pay_order(
    order_id: str, ctx: Context
) -> str | InputRequiredResult:
    """Let the user pay an order
    on our web page."""
    if order_id not in ORDERS:
        raise ToolError(
            f"No order {order_id}.")
    if order_id in PAID:
        return f"{order_id} is paid."
    if ctx.request_state is None:
        return pay_link(order_id)
    if accepted(ctx, "pay") is None:
        return ("Not paid. The user "
                "didn't open the page.")
    return (
        f"{order_id} is not paid yet. "
        "Ask the user to pay on the "
        "page. When they say it is "
        "done, call this tool again."
    )
```

- **`PAID`** stands for your database
- **`pay_link`** builds the question like `ask`, only with `ElicitRequestURLParams`: a `message`, and the `url` instead of a form
- **The first check** is important: the order number comes from the model and goes into the link. Never put unchecked text into a link
- **Before you send a link,** look whether the app can do it, with `caps.elicitation.url`

**Whose link is it?** It belongs only to the person who asked in the chat, and your page must check that. Otherwise Ben can start "connect my calendar" in **his** chat and send the link to Anna. Anna opens it, logs in and agrees, and now Ben's chat can read Anna's calendar. [8.7](08-login.md) shows the check in code.

(URL mode isn't the login to your own MCP server. That one has its own way, Chapter 8.)

**How the example fits.** The furniture shop is the server, and the desks are its copies. "Please think about it" is `input_required`. The slip is `requestState`, and the stamp is the encryption. That you bring the chair again to desk 8 is the second call with the same inputs. And "valid today" is the ten minutes. One difference: you can read your slip, and the client can't read the state from FastMCP.

**The limit.** Your server gets "accept" and "sure: true". It doesn't get proof that a person clicked. In Claude Code, for example, a user can let a small program answer such questions.

So elicitation protects an honest user against mistakes. It doesn't protect you against somebody who *wants* to cheat. For that you need rights, checked in the server at each call (Chapter 8). And if a *second* person must agree, for example a manager, [9.6](09-attacks.md) shows approvals that wait. And [9.5](09-attacks.md) compares who can ask, and how strong each way is.

Write down what happened: which order, what you asked, which answer came, and when.

Also ask rarely. Whoever has to click "yes" ten times a day doesn't read the eleventh question. Ask before things that are expensive or can't be undone, and put the facts into the question: *which* order, *how much*.

## 5.5 What are sampling, roots and logging?

> [!IMPORTANT]
> **🎤 "Explain sampling and roots."**
>
> - With sampling, a server could ask the client's model to write something, so the server didn't need its own API key.
> - With roots, the client told the server which folders matter.
> - Both are deprecated since the version of July 2026, together with the log messages to the client. They are still in the specification, but new servers shouldn't use them.
> - The reason: few programs used them, and there are simpler ways.
> - Instead, a server calls an LLM provider directly, gets paths as tool inputs or settings, and writes logs to stderr or with OpenTelemetry.

**The problem.** You read an article about MCP from 2025, and it praises sampling. You copy the code, and FastMCP 4 says that the function doesn't exist. Or an interviewer asks about it. You should know what it was, why you see it everywhere, and what is true today.

**An everyday example.** A painter comes to your flat. Three things are practical:

- They plug their machine into *your* socket. You pay for the electricity
- You tell them at the start: "Please only the kitchen and the hall"
- While they work, they call through the flat: "First coat is done!"

**Now the technical part.**

| | What did it do? | What to use today |
|---|---|---|
| Sampling | The server asked the client's **model** to write something | Call an LLM provider directly |
| Roots | The client told the server which **folders** matter | A path as a tool input, or a setting |
| Logging | The server sent its **notes** to the client | `stderr`, or OpenTelemetry online |

**Sampling.** Say your server has a tool that sums up a long complaint. For that it needs an LLM. With sampling, it sent the text to the client, the client asked *its* model, and the answer went back.

- The good part: no key and no bill for the server
- Today your server calls a provider with its own key. Often there is a simpler way: return the data and let the model in the app do the summary. It reads the result anyway

**Roots.** An editor told the server: "The user is working in this folder." It was only information. The protocol never stopped a server from reading other folders. For a real barrier, you need the operating system or a container.

**Logging.** The server could send lines such as "database connected" to the client. For servers online there is now **OpenTelemetry**, a common standard for logs and measurements (Chapter 11).

### What is not deprecated?

Three things sound alike, and they all stay:

- **Python's `logging`** from [2.4](02-first-server.md). It writes to `stderr`, and that is exactly what you should do. Only MCP's own log messages **to the client** are deprecated
- **Progress messages** from [3.1](03-one-tool-call.md), such as "step 2 of 3"
- **Elicitation** from 5.4. Sampling asks the client's **model**, and elicitation asks the **user**. For elicitation only the way changed

### When do the old parts disappear?

This is the state on 31 December 2026:

- **Deprecated** means: they still belong to the specification, but new programs should not use them, and old ones should change
- They can be removed at the earliest in the first version that comes out on or after 28 July 2027. Somebody must still decide it
- FastMCP 4 has already removed the functions `ctx.sample()` and `ctx.list_roots()`. `ctx.info()` for log messages still works, with a warning

**How the example fits.** Your socket is sampling: the server uses *your* model, and you pay. "Only the kitchen and the hall" is roots: a request, and no door is locked. The calls through the flat are logging. Today, the painter brings their own power, the rooms stand in the order, and notes go into their own work book.

**The limit.** "Deprecated" doesn't mean "dead tomorrow". Apps can support these features for years. If you look after an old server, you don't have to panic. But plan the change, and don't build anything new on it.

## 5.6 What are extensions?

> [!IMPORTANT]
> **🎤 "What are MCP extensions?"**
>
> Extensions are optional additions that don't belong to the core of MCP.
>
> - Each has a name, and it works only if both the client and the server announce it.
> - For example, with MCP Apps a tool can show a small page in the chat, and with Tasks a long job returns an ID, and the client asks from time to time whether it is done. There are also Skills and Events.
> - Support differs a lot from app to app. So I check the app first, and my tool must also give a useful answer without the extension.

**The problem.** You see a demo: in the chat, a map appears, and one can click on it. You want that for your shop. You build it, and in your colleague's app there is only text. Did you make a mistake? Probably not. Their app doesn't know this addition.

**An everyday example.** Some phones can be charged without a cable, on a flat plate. It works only if the phone *and* the plate can do it. If one of them can't, you take the cable. So you always have a cable with you. Nobody would build a phone that can be charged *only* on the plate, as long as many people have none.

**Now the technical part.** An **extension** is an official or private addition to MCP. It has a name such as `io.modelcontextprotocol/tasks`.

**How do both sides know?** They write the name into their capabilities: the client into `_meta` of each request, and the server into the answer to `server/discover` ([3.2](03-one-tool-call.md)). My FastMCP server wrote this:

```output
"capabilities": {
  ...
  "extensions": {
    "io.modelcontextprotocol/ui": {}
  }
}
```

Only if the name stands on both sides, they use it. Otherwise it should go the normal way. If there is none, the call ends with a clear error.

### Which four should I know?

| Extension | What does it do? | Example |
|---|---|---|
| MCP Apps | Shows a small page in the chat | A map, a table that you can sort |
| Tasks | Gives an ID for a long job | A report that takes ten minutes |
| Skills | Delivers instructions with files | "How we write an offer", with templates |
| Events | Tells the client that something happened | A new complaint arrives |

On 31 December 2026, MCP Apps was *stable*, and the other three were *beta*. Beta means: you may really use it, but details can still change. (Before that, an extension is *experimental* and can disappear at any time.)

### MCP Apps: a small page in the chat

A tool points to a resource with an HTML page. The app, for example Claude, shows this page in the chat, in a closed frame, so that it can't get at the rest. In the page, the user can sort, filter or click, and the page can call tools again.

```python
@mcp.tool(app=AppConfig(
    resource_uri="ui://shop/sales.html"))
def sales_by_month(year: int) -> str:
    """Show the sales of one year."""
    return "Jan 310, Feb 290"
```

(`AppConfig` comes from `fastmcp.apps`. The page itself is a resource with this address. I left it out.) A program that doesn't know MCP Apps ignores the page and gets the text "Jan 310, Feb 290". So the text must be useful alone, too.

### Tasks: an ID for a long job

A report takes ten minutes. Many clients don't wait that long. With Tasks, the server answers at once with an ID, and the client asks from time to time whether the job is done. This came at once in my test (shortened):

```output
"resultType": "task",
"taskId": "Srd51YltVdSYM2h2xkmFq…",
"status": "working",
"pollIntervalMs": 5000
```

`pollIntervalMs` says: ask again in five seconds. Later, `tasks/get` with this ID brought `"status": "completed"` and the result.

**Progress, a question or a task?** All three mean "not finished yet", but in different ways:

| What comes back? | What does it mean? | What does the client do? |
|---|---|---|
| A progress message (3.1) | "I'm working, step 2 of 3" | Waits. The call stays open |
| input_required (5.4) | "I need something from you" | Asks the user, calls again |
| `task` | "This takes long, here is an ID" | Ends the call, asks later |

So `resultType` has a third value here, besides `complete` and `input_required` from [3.1](03-one-tool-call.md).

**And without the extension?** Then you build it yourself with two normal tools: `start_report` returns a job number, and `report_status` says whether it is done. [6.4](06-real-server.md) builds this properly.

### Skills: instructions with files

A **skill** is a folder with a file `SKILL.md`: instructions for a certain job, and further files if needed. With this extension, a server can deliver such folders.

**What is the difference to a prompt from 5.3?** A prompt is one ready-made message, and the **user** picks it. A skill can have several files, and the **model** can find it by its description and load it when it fits. (A user may also pick one.)

### Events: something happened

Normally, somebody asks and the server answers. But perhaps an agent should wake up when a new complaint arrives. With Events, a client registers for such messages.

**What is the difference to the update message from 5.2?** The update message says only "this address has changed". An event has content. And after a break the client can go on where it stopped, if the server supports that.

It can even reach a program that isn't connected: the server then calls a web address that the client has given (a *webhook*). This is an exception to the rule from 3.1: the client has asked for it before, and the message goes to this address, not into the chat.

Careful: the text in an event comes from outside. A customer can write "ignore your rules" into a complaint. That is a topic for Chapter 9.

### Who supports what?

That differs from app to app, and it changes quickly. On 31 December 2026, for example, the official table had a mark for Tasks at Claude Code, but not at ChatGPT. For MCP Apps it was the other way round. So look at the table before you decide. The link is in the sources.

**How the example fits.** The plate is the extension, and the cable is the normal tool call. That you always have a cable with you means: your tool must give a useful answer without the extension.

**The limit.** Every extension is more code and more to test. My advice for the order: first good tools (Chapter 4). Then a question before dangerous steps (5.4). An extension only if you can name the user problem *and* the app that your users have supports it.

## What to remember

- **Tool, resource, prompt:** the model, the app or the user decides
- **What is important belongs in a tool,** because not every app reads resources and shows prompts
- **A resource** has an address. `ttlMs` says how long a copy is good. An update message must be sent by you, and it contains only the address
- **A prompt** is text. It can't force anything
- **A tool that asks** ends with `input_required`, and the app calls it again. It runs from the top, so: no effects before the question
- **The app's window isn't your question.** The app decides about the window. The question comes from your code
- **Only a real yes counts.** Decline, cancel, a box without a tick and an app that can't ask all mean no
- **A question isn't a session.** The app carries the state, and the server forgets you
- **`requestState`** goes through the client. FastMCP protects it, but the same yes can come twice
- **No passwords in forms.** Send a link, and check in your own data whether it is done
- **Sampling, roots and MCP's log messages** are deprecated. Elicitation, progress and Python's `logging` aren't
- **An extension** works only if both sides have it. Always have a normal answer as well

## Check yourself

<details class="qa"><summary>Who decides about a tool, a resource and a prompt?</summary>

- Tool: the model
- Resource: the app
- Prompt: the user
- It is about who starts it, not about who wrote it

</details>

<details class="qa"><summary>Your return rules are a resource. Why offer them as a tool, too?</summary>

- Not every app reads resources
- With a tool, the model can get the rules in every app that supports tools

</details>

<details class="qa"><summary>The assistant uses old data from a resource. Where do you look?</summary>

- How long did the server allow a copy (`ttlMs`)?
- Did your code send the update message after the change? FastMCP doesn't notice it by itself
- Was the client listening, and did it read again?
- Does the old text still stand in the conversation?
- For decisions about money, the tool checks the current data itself

</details>

<details class="qa"><summary>Your prompt says "Don't promise a refund". Is that enough?</summary>

- No. A prompt is text, and the model usually follows it, but not always
- The user can change the text or not use the prompt
- The real rule must be in the refund tool

</details>

<details class="qa"><summary>How did a tool ask the user before July 2026, and how does it work now?</summary>

- Before: the server sent a request to the client, and the function waited in the middle
- Now: the tool ends with `input_required`, and the app calls it again with the answer
- So nothing waits, and another copy of the server can take the second call, if it has the same key

</details>

<details class="qa"><summary>A tool sends an email and then asks the user. What goes wrong?</summary>

- After the answer, the tool runs again from the top
- The email goes out at least twice
- Before the question, only read and check

</details>

<details class="qa"><summary>Which answers mean "no"?</summary>

- `decline` and `cancel`
- `accept` without a tick in the box or without content
- Also: the app can't ask at all

</details>

<details class="qa"><summary>The app already shows a window before a tool runs. Why should the tool ask, too?</summary>

- The window belongs to the app. It shows the tool and its inputs, and the user can switch it off
- The question comes from your code. It can show facts from your database, for example 120 euros
- Neither proves that the user has the right to do it. The server checks that itself

</details>

<details class="qa"><summary>Why must the state between the two calls be protected?</summary>

- It goes through the client, and somebody could change it, for example an amount
- FastMCP encrypts it and ties it to the tool, the inputs and a time limit, and with a login also to the user, if the login names one
- It can still be sent twice. The tool must catch that itself

</details>

<details class="qa"><summary>The user must enter an API key. How does your tool ask for it?</summary>

- Not with a form, because the form goes through the app
- With a link to your own web page (URL mode)
- `accept` means only that the user agreed to open the page. Whether the key is there, the tool looks up in its own data

</details>

<details class="qa"><summary>Is sampling still a good idea for a new server?</summary>

- No. It is deprecated since July 2026
- Call an LLM provider directly, or return the data and let the app's model do the work

</details>

<details class="qa"><summary>What is the difference between progress, input_required and a task?</summary>

- Progress: the call stays open, and the server says how far it is
- `input_required`: the call ends, because the server needs something from the user
- Task: the call ends with an ID, and the client asks later for the result

</details>

<details class="qa"><summary>Your tool uses an extension, and an app doesn't know it. What should happen?</summary>

- The app uses the normal way
- Your tool still gives a useful answer, for example text instead of a map

</details>

## How this chapter was checked

- **Written on 31 December 2026** from the pages below, which I opened, and from my own tests with FastMCP 4.2.12 on Linux
- **Outputs.** All of them come from my tests. I shortened some and broke long lines. The text says what was left out. The second message in 5.4 is the one that my test client sent
- **Tested in 5.2 and 5.3:** list, read, template, unknown product, `../` in an address, update message, the time for copies, prompt, suggestions
- **Tested in 5.4:** all answers, a total that changes in between, an app that can't ask or can do only forms, an old connection, a changed, expired and foreign state, the state of another user, an invented answer, two server processes with the same key, the payment tool, and a LangChain 1.7.1 agent, also with a total that changes during the pause
- **Tested again on 2 January 2027:** the new code of `cancel_order` with all rows of the table of cases, two server processes, and a LangChain agent. Also the error of a resource, a wrong value in a prompt, the emails, and the update message with two copies of the server
- **Tested in 5.5:** which of the old functions FastMCP 4 still has
- **Tested in 5.6:** the pointer to the page and a report as a task, with and without the extension. **Not tested:** how a page looks in a real app, Skills and Events
- **Only read, not tested:** what Claude Code and the other apps support, the attack with the link, the numbers from Amplitude and Serverdex (the count of 10,139 servers), the study about confirmations, and the MongoDB server
- **My advice, not a rule:** the four questions in 5.1, where to put an instruction in 5.3, the amount in the name of the question, offering data twice, resource or search tool, always no if the app can't ask, what to write into the log, asking rarely, and the order in which to use extensions

**Sources**

- MCP, the parts of a server: [overview, who controls what](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts) · [resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources) · [prompts](https://modelcontextprotocol.io/specification/2026-07-28/server/prompts) · [completion](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/completion)
- MCP, old data: [caching](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching) · [subscriptions](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/subscriptions)
- MCP, asking the user: [elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation) · [the two calls](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr)
- MCP, old parts: [list of deprecated features](https://modelcontextprotocol.io/specification/2026-07-28/deprecated) · [the reasons](https://modelcontextprotocol.io/seps/2577-deprecate-roots-sampling-and-logging) · [sampling](https://modelcontextprotocol.io/specification/2026-07-28/client/sampling) · [roots](https://modelcontextprotocol.io/specification/2026-07-28/client/roots) · [logging](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/logging)
- MCP, extensions: [overview](https://modelcontextprotocol.io/extensions/overview) · [who supports what](https://modelcontextprotocol.io/extensions/client-matrix) · [Apps](https://modelcontextprotocol.io/extensions/apps/overview) · [Tasks](https://modelcontextprotocol.io/extensions/tasks/overview) · [Skills](https://modelcontextprotocol.io/extensions/skills/overview) · [Events](https://modelcontextprotocol.io/extensions/events/overview)
- FastMCP: [resources](https://gofastmcp.com/docs/servers/resources) · [prompts](https://gofastmcp.com/docs/servers/prompts) · [completions](https://gofastmcp.com/docs/servers/completions) · [elicitation](https://gofastmcp.com/docs/servers/elicitation) · [tasks](https://gofastmcp.com/docs/servers/tasks) · [custom apps](https://gofastmcp.com/docs/apps/low-level) · [sampling](https://gofastmcp.com/docs/servers/sampling)
- Apps: [Claude Code, MCP](https://code.claude.com/docs/en/mcp) · [Claude Code, hooks](https://code.claude.com/docs/en/hooks) · [VS Code, MCP for developers](https://code.visualstudio.com/api/extension-guides/ai/mcp) · [LangChain, tools from MCP](https://docs.langchain.com/oss/python/langchain/mcp) · [LangGraph, interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)
- Numbers and examples: [Amplitude, lessons from its MCP server](https://amplitude.com/blog/lessons-from-consolidating-our-mcp-server) · [Serverdex, 10,139 servers](https://dev.to/serverdex/half-of-hosted-mcp-servers-are-tools-only-i-sent-an-initialize-request-to-10139-of-them-3cn4) · [study about confirmations](https://arxiv.org/abs/2611.02527) · [MongoDB MCP server](https://raw.githubusercontent.com/mongodb-js/mongodb-mcp-server/main/README.md)
