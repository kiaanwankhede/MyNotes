# Chapter 10: How does my own agent use MCP servers?

*You learn to change sides: until now you built servers, now you build the agent that uses them. First with plain Python, then with LangChain, then with ten servers and hundreds of tools.*

> [!NOTE]
> **How to read this chapter**
> - You need [3.1](03-one-tool-call.md) (what happens in a tool call), [4.6](04-good-tools.md) (errors) and the ideas from [Chapter 9](09-attacks.md)
> - If you have little time, read 10.2, 10.3 and 10.4. They come up most often in interviews
> - In my tests, no real model answers. A small stand-in gives answers that I prepared. So the outputs show what the *code* does, not how clever a model is

## 10.1 How do I call a server from Python?

> [!IMPORTANT]
> **🎤 "How does an agent use an MCP server? Explain it without a framework."**
>
> - My program opens an MCP client and asks the server for its tools.
> - It gives the names, descriptions and schemas to the model, together with the question.
> - The model doesn't call anything itself. It answers: 'please call this tool with these inputs'.
> - My program does the call, puts the result into the conversation and asks the model again. That repeats until the model answers with text.
> - Errors go back to the model as text, so that it can correct itself.
> - And I limit the rounds and the time, and I stop if the same call brings the same result again and again.

**The problem.** Claude, ChatGPT or an editor have the MCP client built in. You type an address, and it works. In your own agent, nobody has done that for you. Who asks for the tools? Who calls them? And who says "stop" if the model goes round in circles? **Your own code must do all three now, or a library such as LangChain.**

**An everyday example.** You have lost your glasses, and a friend helps you on the phone. The friend can't see your flat. They say: "Look in the kitchen." You go, look, and report: "Not there." They think and say: "Then look in the bathroom." You do the walking, the friend does the thinking. And at some point one of you must say: "We have looked in eight places. Buy new ones."

**Now the technical part.** The first half needs no model at all. This is a client that calls a tool of our shop:

```python
import asyncio
from fastmcp import Client

URL = "http://127.0.0.1:8000/mcp"

async def main():
    async with Client(URL) as client:
        tools = (
            await client.list_tools())
        print([t.name for t in tools])
        r = await client.call_tool(
            "order_status",
            {"order_id": "A17"})
        print(r.data)

asyncio.run(main())
```

```output
['order_status', 'search']
on its way
```

`async with` opens the connection and closes it at the end. `list_tools` is the message `tools/list` from Chapter 3, and `call_tool` is `tools/call`. For many programs this is enough. If your code already knows *which* tool it needs, for example in a nightly report, then you need no model. A fixed call is faster, cheaper and always the same.

### Now with a model

If the *model* should decide, you need a loop around it. This is the friend on the phone. Three things go to the model: the question, everything that has happened so far, and the tools. For the tools, you need three fields from MCP, and each provider wants them under almost the same names:

| In MCP | Anthropic | OpenAI and Google |
|---|---|---|
| `name` | `name` | `name` |
| `description` | `description` | `description` |
| `inputSchema` | `input_schema` | `parameters` |

So the translation is a few lines. (In Python, the field of the FastMCP client is called `input_schema`.) I hide it here in a function `ask_model`, because it looks different for each provider.

- It sends everything to your model and gives back a small object: `reply.text` is the answer, and `reply.calls` is the list of tool calls that the model wants.
- Each call has a `name`, the inputs in `args`, and an `id`.
- If the list is empty, the model is finished.

**First: one call that turns every error into text.**

```python
import json, logging
from collections import Counter

async def call(client, name, args):
    try:
        r = await client.call_tool(
            name, args, timeout=10,
            raise_on_error=False)
    except Exception:
        logging.exception(name)
        return (
            "Error: no answer. It may "
            "still have worked. Check "
            "before you repeat it.")
    text = "\n".join(
        b.text for b in r.content
        if b.type == "text")
    if r.is_error:
        return f"Error: {text}"
    return text
```

Two kinds of errors come in here, and you know them from [4.6](04-good-tools.md):

- **The tool says no.** For example "No order 17." By default, the client of FastMCP makes a Python error out of it, and your agent would stop. `raise_on_error=False` switches that off. The text goes to the model, and the model can try again
- **No answer comes at all.** The server is down, or it takes longer than ten seconds. That stays a Python error, so we catch it. `logging.exception` writes the true reason into your log, because it could also be a mistake in your own code. The model gets a careful sentence. Why so careful? If the time is over, the server may still have done the work. A model that reads only "no answer" may send the refund a second time ([4.7](04-good-tools.md))

**Second: the loop.** Read it as a conversation:

1. The model gets the question and the tools
2. If it answers without a call, that is the final answer, and we are finished
3. Otherwise we do each call and write the result into the conversation
4. Then we ask again, but not more than eight times

With a wrong order number at the start, it looks like this:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant M as Model
    participant P as Your program
    participant S as Server
    P->>M: question, tools
    M-->>P: call: 17
    P->>S: 17
    S-->>P: no order 17
    P->>M: this error
    M-->>P: call: A17
    P->>S: A17
    S-->>P: on its way
    P->>M: this result
    M-->>P: final answer
```

The model and the server never talk to each other. Your program carries every message.

```python
async def run(client, question,
              max_steps=8):
    tools = await client.list_tools()
    messages = [("user", question)]
    seen = Counter()
    for step in range(max_steps):
        reply = await ask_model(
            messages, tools)
        messages.append(
            ("assistant", reply))
        if not reply.calls:
            return reply.text
        for c in reply.calls:
            text = await call(
                client, c.name, c.args)
            messages.append(
                ("tool", c.id, text))
            same = json.dumps(
                [c.name, c.args, text],
                sort_keys=True)
            seen[same] += 1
            if seen[same] == 3:
                return "I am stuck."
    return "I couldn't finish this."
```

Three details.

- `c.id` is the number that the model gave to its call. It must stand next to the result, so that the model knows which answer belongs to which question.
- And `seen` counts how often the *same call* brought the *same result*. At the third time, the model doesn't get any further. (`json.dumps` only makes one text out of name, inputs and result, so that they can be counted.)
- And if the eighth round still contains calls, they *are* done, but the model never sees the results. So "I couldn't finish this" doesn't mean that nothing has happened. In a real agent, say what was already done.

(The loop does the calls one after the other. If the model wants three things at once and all of them only read, you can start them together. Calls that change something stay in order.)

One case is left. If the server goes down in the *middle* of the run, `call` catches the error, and the model can still answer. But the connection is broken, and Python raises the error once more when the `async with` ends. In my test, the finished answer was lost that way. So put the whole thing into one more function:

```python
async def answer(url, question):
    text = None
    try:
        async with Client(url) as c:
            text = await run(
                c, question)
    except Exception:
        logging.exception("MCP")
    return text or (
        "The server can't be "
        "reached at the moment.")
```

I played three cases. In the first, the stand-in for the model makes a typical mistake. It forgets the letter in the order number:

```output
question: Where is my order 17?
  call   order_status  17
  result Error: No order 17.
  call   order_status  A17
  result on its way
answer: It is on its way.
```

The error went back to the model, and the model could try again. In the second case, the model asks for the same thing over and over. In the third, it searches for a new word each time and never finds an end:

```output
question: Do you have lamps?
  call   search  lamp
  result lamp
  call   search  lamp
  result lamp
  call   search  lamp
  result lamp
answer: I am stuck.

question: Do you have lamps?
  (max_steps=3)
  call   search  lamp 1
  call   search  lamp 2
  call   search  lamp 3
answer: I couldn't finish this.
```

### When does it stop?

When the model is finished, or when one of your limits is reached. This is the most important question for your own loop. Without a limit, a confused agent works all night, and you pay for each round. Name these four limits:

1. **The model is finished.** It answers with text and without a call. That is the normal end
2. **A number of rounds.** Here eight. Then the user gets an honest sentence, not an empty page
3. **The same call with the same result.** Here three times. Why not already at the second time? Because a repetition can make sense: the server was busy for a moment, or the model cancels an order and then looks at the status again. If you wait for a long job, allow more
4. **A time limit for the whole run,** for example two minutes with `asyncio.timeout`. The ten seconds in `call` are only for one call. They don't end the run. When the time is over, you get a `TimeoutError`. Catch it and give the user an honest sentence, too

### Test it without a model

You have just seen a trick that you can use at work. My `ask_model` was a list of prepared answers. With such a stand-in, you test the loop in a second, without cost and with the same result each time: does it correct itself, does it stop, what happens if the server is silent? Whether a *real* model chooses well is a different question, and it comes in [11.2](11-company.md).

**How the example fits.** The friend is the model, you are the client, and the flat is the server. "Not there" is an error text that helps. "We have looked in eight places" is `max_steps`. And if the friend says "look in the kitchen" for the third time, you hang up.

**The limit.** The function `call` passes on only text. Pictures get lost, and a result of 200 pages goes to the model in full. This loop is good for understanding, and for a small job. A real agent also needs memory between chats, answers that appear word by word, a yes from the user in the middle, and a record of what happened. A framework helps with all that. That is the next section.

## 10.2 How do I use it with LangChain?

> [!IMPORTANT]
> **🎤 "How do you connect MCP tools to a LangChain agent?"**
>
> With the MCPAdapter from langchain.mcp.
>
> - I give it the address of the server, and it returns normal LangChain tools. I hand them to create_agent, and from there they behave like my own tools.
> - By default, each call opens its own connection, so the tools still work after the adapter is closed.
> - If the server has a login, I create the client with the token of this user. So I build the tools for each user and with a fresh token, never one agent for all.
> - And if a tool asks the user something, the agent stops with an interrupt, I show the question, and I continue with the answer.

**The problem.** You have a LangChain agent with two tools of your own, written with `@tool`. Now it should also use the tools of the shop server. LangChain wants LangChain tools. The server offers MCP tools. Somebody must translate between them.

**An everyday example.** You travel to another country with your laptop. The electricity is fine, but the plug doesn't fit into the wall. You need a small adapter. It doesn't change the electricity. It only changes the shape. And if the power fails, the adapter can't help.

**Now the technical part.** Since LangChain 1.4 the adapter is part of LangChain itself. You install it with `pip install "langchain[mcp]"`. It uses the FastMCP client from 10.1 inside.

```python
from langchain.agents import (
    create_agent)
from langchain.mcp import MCPAdapter

async def build_agent(model, target):
    async with MCPAdapter(
            target) as adapter:
        tools = (
            await adapter.list_tools())
    return create_agent(model, tools)
```

`target` can be a web address, `Path("shop_server.py")` for a local server, or a `Client` that you have prepared yourself. (The path as simple text is refused, so that a text can't start a program by accident.) These tools work only with `await`, so start the agent with `ainvoke` and not with `invoke`. Your own `@tool` functions simply go into the same list: `[my_tool, *tools]`.

If you import it, LangChain warns that this part is still in *beta*. So the details can change. If you find `MultiServerMCPClient` in an older project, that is the earlier, separate package `langchain-mcp-adapters`. LangChain has a page for the move.

### What arrives in the agent?

A message with the text for the model, and beside it the data for your program. I asked for a good and a bad order number. These are the messages that the adapter made out of the answers:

```output
order_status A17
  ToolMessage  status: success
  text:     on its way
  artifact: {'structured_content':
             {'result': 'on its way'}}

order_status X9
  ToolMessage  status: error
  text:     No order X9.
```

Two details are worth knowing. The **error** becomes a message for the model, and the agent goes on, as in our own loop. And the **structured result** from [4.4](04-good-tools.md) lies in `artifact`. The model doesn't see this part. *Your program* can use it, for example to draw a table on the page without reading the text of the model.

And if the server is slow, or it is switched off in the middle of a chat? Then the model gets an error text, and the agent goes on. I tried both:

```output
error  MCP tool 'slow' timed out. It may
       still be running on the server,
       so retrying may repeat its work.
error  MCP tool 'my_orders' failed with
       ConnectError. The server may be
       unavailable; retry or continue
       without it.
```

The first text is honest about a danger that you know from [4.7](04-good-tools.md): perhaps the refund *was* paid. (Take LangChain 1.6 or newer. Then you have these texts and everything else in this chapter.)

**Set the time limit yourself.** If you give the adapter only an address, it waits up to 300 seconds for each request. That is long for a chat. If you give it your own `Client`, it waits for an answer without any limit until you set one. So write `Client(url, timeout=20)`.

### One connection for each call

Look at `build_agent` again. The `async with` is finished *before* the agent runs. Isn't the connection closed then? Yes. But each tool opens a new one for its call and closes it afterwards. That is the default, and it is good: a chat can last an hour, and nobody holds a line open for that long.

It has a price. I counted the requests that arrived at the server for three calls:

```output
agent runs after the async with:   9
agent runs inside the async with:  3
```

- Outside, each call needs three requests: first `server/discover` (who are you?), then the call, then `tools/list`, because the client wants to check the result against the output schema, and the new connection doesn't know yet whether the tool has one. (Measured with a new server and one call after the other. An old server needs more. The recording in [3.2](03-one-tool-call.md) showed only one `tools/list`, because there the connection stayed open.)
- Inside, the connection stays open and is used again.

My advice: start with the default.

- It has a second advantage: if the server restarts in the middle of a chat, the next call simply opens a new connection.
- If one run makes many calls to the same server, you can put the run into the `async with`. But then you have the problem from 10.1: if the server goes down, the `async with` ends with an error, and you must save the answer before that.

### A login for each user

In [Chapter 8](08-login.md) your server learned to read a token. Now you are on the other side, and your agent must *send* one. You put it on the client:

```python
from fastmcp import Client

async def agent_for(model, token):
    client = Client(
        URL, auth=token, timeout=20)
    async with MCPAdapter(
            client) as adapter:
        tools = (
            await adapter.list_tools())
    return create_agent(model, tools)
```

I built one agent for Anna and one for Ben, and both called the tool `my_orders`, which has no inputs:

```output
agent of Anna  ["A17"]
agent of Ben   ["B20"]
```

The important sentence: **the tools carry the login.** Whoever uses these tools, uses them as Anna. So never build one agent at the start of your program and share it between all users. Otherwise Ben sees the orders of Anna, and your server can't notice it, because the token is real.

**Where does the token come from?** If your users log in to your app, your app gets a token for the MCP server in the way of [8.7](08-login.md): exchange it, never pass it on. If you write a tool for your own desk, `auth="oauth"` opens the login in the browser. By default it is kept only in memory, so the next start asks again. A nightly job uses client credentials ([8.8](08-login.md)).

**And when the token gets too old?** A token lives for an hour or so, sometimes only for minutes ([8.2](08-login.md)). A chat can last longer. `auth=token` is a fixed text, and nobody renews it. I built the tools, let the token run out, and called again:

```output
error  MCP tool 'my_orders' failed with
       JSON-RPC error -32603.
```

Nobody would guess the login from this text, not you and not the model.

- So build the client and the tools new for each *message* of the user, with a fresh token. With 1,000 users, that sounds like a lot of work, but only those who write at this moment need it.
- Loading costs only two small requests: `server/discover` and `tools/list`.
- (FastMCP can also keep the list in a cache. But a new client starts with an empty one. So you need a shared store with a separate part for each user, because two users can see different tools, and a server that allows it, [7.5](07-online.md). Start without.)

### One message from beginning to end

So for each message you build a new agent. But then where is the chat? It must not live in the agent. It lives in the **checkpointer**, a store for the state of all chats, and of that you have only *one* for the whole app:

```python
from langchain.agents import middleware
from langgraph.checkpoint import memory

SAVER = memory.InMemorySaver()

async def on_message(user, chat, data):
    token = await fresh_token(user)
    client = Client(
        URL, auth=token, timeout=20)
    async with MCPAdapter(
            client) as adapter:
        tools = (
            await adapter.list_tools())
    agent = create_agent(
        model, tools,
        checkpointer=SAVER,
        middleware=[
            middleware
            .ModelCallLimitMiddleware(
                run_limit=8)])
    where = {"configurable": {
        "thread_id": f"{user}/{chat}"}}
    async with asyncio.timeout(120):
        r = await agent.ainvoke(
            data, where)
    stops = r.get("__interrupt__")
    if stops:
        return stops[0].value
    return r["messages"][-1].text
```

Go through it from top to bottom:

- **New for each message:** token, client, tools, agent. `fresh_token` is your function that exchanges the login of the user ([8.7](08-login.md))
- **The same all the time:** `SAVER`. `InMemorySaver` forgets everything at a restart. A real app takes one with a database
- **`thread_id`** says which chat it is. I put the user into it, and the user comes from *your* login, not from the browser. So nobody can continue the chat of somebody else
- **The limits from 10.1:** `ModelCallLimitMiddleware` ends a run after eight rounds, and `asyncio.timeout` after two minutes. For the same call again and again, `create_agent` has no ready-made rule that I know of. But there is a `ToolCallLimitMiddleware` for the number of calls
- **The last lines:** either a tool has a question for the user, or the answer is finished

I tried it with two messages. The second agent was new, but it knew the first message:

```output
Anna:   Hi
answer: Hello Anna.
Anna:   Cancel A17
result: {'type': 'mcp_elicitation', …}
```

### When the server asks something back

The last line is a question. In [5.4](05-besides-tools.md) you built a tool that asks: "Cancel A17 for 120 euros?" In your own agent, *you* are the app. So you must show it. LangChain makes something out of it that you know from its human-in-the-loop: the run stops with an **interrupt**. The dictionary contains everything that you need for your page:

```output
{'type': 'mcp_elicitation',
 'tool_name': 'cancel_order',
 'requests': [{
   'key': 'confirm-120',
   'message':
     'Cancel A17 for 120 euros?',
   'mode': 'form',
   'requested_schema': {…}}]}
```

The whole way, from the question to the end:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 100, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant U as Anna
    participant G as Agent
    participant S as Server
    U->>G: cancel A17
    G->>S: call
    S-->>G: 120 euros: sure?
    G-->>U: sure?
    Note over G: stops and<br/>saves the state
    U->>G: yes
    G->>S: call again
    S-->>G: 120 euros: sure?
    G->>S: call + yes
    S-->>G: cancelled
    G-->>U: cancelled
```

Anna is asked only once. But the server sees three calls, and trap 1 below shows why that matters.

`key` is the name that the *tool* gave to its question. Under this name you send the answer back. `Command(resume=…)` is the way in which LangGraph continues a stopped run. It goes into the same function, in the place of a message:

```python
from langgraph.types import Command

key = stop["requests"][0]["key"]
answer = {"action": "accept",
          "content": {"sure": True}}
await on_message("anna", 1, Command(
    resume={"responses": {
        key: answer}}))
```

```output
tool result: A17 is cancelled.
```

If Anna says no, you send `{"action": "decline"}`, without any content. If she just closes the window, it is `"cancel"`. Our tool then answers "Not cancelled."

**Trap 1: the tool starts again from the beginning.** LangChain doesn't continue the old call.

- In my log, the tool ran three times, for a yes and also for a no: for the question, once more after the restart, and then with the answer. That fits the three emails in 5.4.
- So nothing may happen before the question.
- The restart also has a good side: the answer may come tomorrow, because the tool then makes a new state.

**Trap 2: an old yes meets a new question.** While Anna thinks, the price changes from 120 to 150 euros. The tool runs again and now asks `confirm-150`. But you only have an answer to `confirm-120`. In 5.4 you saw why the amount belongs into the name. This is what your program gets:

```output
ValueError: Resuming the MCP tool
  'cancel_order' needs an answer for
  every elicitation request, but these
  had none: confirm-150.
```

Nothing is cancelled. But the chat is stuck now: the old answer is stored, and a yes to `confirm-150` in the same way fails with the same error. This is the way out that worked in my test. Take the saved state and start again from there *without* an answer:

```python
state = await agent.aget_state(where)
r = await agent.ainvoke(
    None, state.config)
```

Now the agent asked "Cancel A17 for 150 euros?", and a yes to that worked. The simpler way: tell Anna that the price has changed, and begin a new chat.

**Trap 3: Anna doesn't click, she writes.** "Wait, what does it cost?" If you send this as a normal message into the same chat, the open question disappears without an error, and in the history there is a tool call without an answer. Some providers refuse such a history. So while a question is open, first answer it with `cancel`, and then send the new message.

**Trap 4: old servers.** If an old server asks with `ctx.elicit` ([7.6](07-online.md)), the agent doesn't stop. The model gets only an error text. For such a server you must give your `Client` a function of your own that answers, the `elicitation_handler`. Give it only to the client for this server, because with it, LangChain makes no interrupt any more. And never write one that simply says yes.

(And if the model wants two such calls at once, there are two entries in `__interrupt__`. Then LangGraph wants to know by the `id` of the interrupt which answer belongs to which question. My short code handles only one.)

### When the server doesn't ask

And if a foreign server *doesn't* ask before it deletes something? Then your agent asks. LangChain has a middleware for it:

```python
SAFE = {"order_status", "search"}
ask_first = {
    t.name: True for t in tools
    if t.name not in SAFE}

middleware.HumanInTheLoopMiddleware(
    interrupt_on=ask_first)
```

I turned the list around on purpose. It doesn't name the dangerous tools but the *safe* ones. If the server gets a new tool tomorrow, your agent asks first, because the tool isn't on the list. I let the stand-in call `delete_order`, and the run stopped before the call:

```output
action_requests:
  name: delete_order
  args: {'order_id': 'A17'}
allowed_decisions:
  approve, edit, reject, respond
```

You answer with `Command(resume={"decisions": [{"type": "reject"}]})`, and the tool doesn't run. The server also sends hints such as "only reads" ([4.9](04-good-tools.md)), and you find them in `tool.metadata`. But the server writes them itself, and a bad server can lie. So write your own list.

**How the example fits.** The adapter changes the shape: an MCP tool goes in, a LangChain tool comes out. The electricity is the work of the server. A power failure is a server that is down, and there you need the plan from 10.3.

**The limit.** The adapter covers tools and the questions of the server. If you want to use resources or prompts ([Chapter 5](05-besides-tools.md)), take the FastMCP client directly, with `read_resource` and `get_prompt`. And a description that sounds good inside one app can work badly in yours, next to other tools. How you measure that comes in Chapter 11.

## 10.3 I connected ten servers. What goes wrong?

> [!IMPORTANT]
> **🎤 "Your agent uses ten MCP servers. What problems do you expect?"**
>
> Mainly three, and then trust.
>
> - First, the same names: two servers both have a tool 'search', and the call can go to the wrong one. So each tool gets the name of its server in front.
> - Second, one server is down: then the agent should start without its tools, and I must see that in the log.
> - Third, different versions of MCP: if I put all servers into one shared connection, one old server pulls all of them down to the old version. So each server gets its own connection.
> - And with ten servers, ten strangers write into my prompt. So I connect only what this agent needs.

**The problem.** One server worked at once. So you connect the shop, the documents, the customer system, the calendar and six more. Now strange things happen. A search for a lamp finds page 3 of a document. On Monday morning the whole agent doesn't start. And a tool that asked before it cancelled now only gives an error.

**An everyday example.** You invite ten friends to dinner, and each brings something. Two bring potato salad, and nobody knows whose bowl is whose. One friend is ill and doesn't come. Do nine people go home hungry? And one friend eats no meat. You could cook without meat for *everybody*. Or you make one extra pot for this friend.

**Now the technical part.** Three problems: the same names, a server that is missing, and different versions.

### 1. The same names

The shop has a tool `search`, and the document server has one, too. I loaded both and put them into one list. This was in my list, and this is what the model got:

```output
my list:
  order_status, search, search
the model:
  order_status, search
```

One `search` was missing. I let the model call the other one for "x", and the answer was "page 3", from the documents. So LangChain keeps only the last tool with the same name. The search of the shop was gone, without an error and without a warning. (In your own loop from 10.1, nobody removes the double name. A provider may then refuse the list. I didn't test that.)

So each tool needs the name of its server in front: `shop_search` and `docs_search`. LangChain and FastMCP do that for you if you connect several servers *together*. There are two ways, and the difference matters below:

- **One config for all.** A dictionary in the form that you know from the config files of the apps ([2.3](02-first-server.md)): `{"mcpServers": {"shop": {"url": …}, "docs": {"url": …}}}`
- **A `ClientGroup`.** Each server gets its own `Client`, and the group puts the names in front

The prefix also helps the model: `shop_search` says more than `search`. Still, the descriptions must be clear. If two tools do nearly the same, the model will choose the wrong one now and then, prefix or not ([4.1](04-good-tools.md)).

### 2. A server is down

I switched off one of three servers and tried both ways:

```output
one config:   shop and docs work, crm is
              missing. A line in the log
ClientGroup:  Client failed to connect
              No tools at all
```

Neither is what you want.

- With the group, one dead server stops everything.
- With the config, the agent starts and tells nobody: Anna asks about her contract, and the model says "I have no tool for that", as if there had never been one.
- (There is a line in the log. But who reads it at that moment?)
- And if the server isn't off but only silent, the config waits, too: in the test, nothing was loaded after 25 seconds, when I stopped it.

### 3. Different versions

You know from [Chapter 3](03-one-tool-call.md) that there are old and new servers: with a handshake at the beginning, and without. One client can talk to both. But what if they share *one* connection? Then all of them speak the old way. I asked for the version each time:

```output
shop alone                 2026-07-28
old server alone           2025-11-25
both in one config         2025-11-25
```

So one old server pulls all others down. The page of LangChain says the same, and it says that in a `ClientGroup` each server keeps its own version. At first you notice nothing. But then I called the tool that asks before it cancels, in a config together with the old server:

```output
error  Tool 'cancel_order' returned an
       InputRequiredResult …, but the
       multi-round-trip result type only
       exists at MCP 2026-07-28; this
       connection negotiated
       '2025-11-25'. …
```

The tool was right, the server was right, and it had worked the day before. Only a *neighbour* was new in the list. You can search a long time for such a mistake.

### One solution for all three

Give each server its own connection, load them at the same time, and let each one fail alone. First the part for *one* server:

```python
import asyncio, logging
from fastmcp import Client
from fastmcp.client.group import (
    ClientGroup)
from langchain.mcp import MCPAdapter

async def load(name, client):
    group = ClientGroup({name: client})
    async with asyncio.timeout(5):
        async with MCPAdapter(
                group) as adapter:
            return (await adapter
                    .list_tools())
```

A group with only *one* server looks strange. I use it because it puts the name in front. `asyncio.timeout(5)` is for the worst kind of failure: a server that accepts the connection and then says nothing. It counts only for the loading. For the calls later, each client brings its own limit.

Now all servers together. `gather` starts all of them at once, so ten servers don't need ten times as long. With `return_exceptions=True` it doesn't stop at an error but puts it into the list of results:

```python
async def load_all(clients):
    results = await asyncio.gather(
        *[load(name, client) for name,
          client in clients.items()],
        return_exceptions=True)
    tools, missing = [], []
    for name, r in zip(
            clients, results):
        if isinstance(r, Exception):
            logging.error("%s: %r",
                          name, r)
            missing.append(name)
        else:
            tools += r
    return tools, missing
```

You give it prepared clients, not addresses. Here belongs what you learned in 10.2: the token of this user, a different one for each server ([8.7](08-login.md)), and a time limit for the calls.

```python
tools, missing = await load_all({
    "shop": Client(SHOP_URL,
        auth=shop_token, timeout=20),
    "crm": Client(CRM_URL,
        auth=crm_token, timeout=20),
    # and so on
})
```

I tried it with seven servers. One was switched off, one accepted the connection and said nothing, one was old, and one wanted a login:

```output
ERROR crm: RuntimeError('Client failed
  to connect: …')
ERROR hang: TimeoutError()

tools:   shop_order_status,
         shop_search, docs_search,
         old_stock,
         booking_cancel_order,
         my_my_orders, my_slow
missing: crm, hang
time:    5.0 seconds

booking_cancel_order asks:
  Cancel A17 for 120 euros?
```

Names in front, the dead ones left out, and the question works again although an old server is connected.

`missing` is for your app. Three things to do with it:

- **Tell the model and the user.** Add one sentence to the system prompt, for example `f"Not reachable now: {missing}"`. Then the agent can give an honest answer instead of a guess
- **Decide what is necessary.** An agent for contracts without the customer system is useless. Then it is better to stop with a clear message. Leaving out is for the servers that the agent can do without
- **Remember it for a while.** You load the tools for each message (10.2). If one server is silent, *every* message waits five seconds. So don't ask this server again for a minute. That is the circuit breaker from [6.3](06-real-server.md), this time in the agent

If a server fails *during* the chat, the error text from 10.2 helps the model. And `load` is also the right place for the fingerprint from [9.2](09-attacks.md): compare the tools with the approved list before the model sees them.

(`my_my_orders` looks like a mistake, but it is only my bad name for the server: `my`, with a tool `my_orders`. And `zip` puts each name next to its result, because `gather` keeps the order.)

**How the example fits.** The potato salads get a sticker with a name. If one friend is ill, the others still eat, but somebody says at the table that the dessert is missing. And the friend who eats no meat is the old server: it gets its own pot, instead of a meal without meat for all ten.

**The limit.** With ten servers you also have ten strangers that write texts into one prompt. Each one can influence the others ([9.2](09-attacks.md)). The best repair is often the simplest: does this agent really need all ten? Two agents with five servers each are easier to check, and one of them can live without access to private data.

### If an interviewer says "design it"

"Build an agent for customer service with a shop, a customer system and documents." With 10.1 to 10.4, you have six steps for the answer:

1. **Servers:** only these three. No email, no internet
2. **Login:** the token of the employee, a different one for each server, fresh for each message
3. **Connections:** one for each server. The documents may be missing, the customer system may not
4. **Tools:** six or eight visible ones, with the server name in front
5. **A yes from a person:** for everything that isn't on the safe list, such as a refund
6. **Limits:** eight rounds, two minutes, and a budget (Chapter 11)

## 10.4 How do I keep hundreds of tools out of the prompt?

> [!IMPORTANT]
> **🎤 "Your agent has access to 500 tools. How do you handle that?"**
>
> I don't put 500 descriptions into each request.
>
> - That costs tokens each time, and the model picks the wrong tool more often.
> - First I load only the servers and tools that this task needs.
> - If there are still too many, I use a tool search. The model sees one search tool and perhaps a few that it needs all the time. It searches, gets a handful of fitting tools with their full description, and calls one.
> - The big providers have such a search built in, and LangChain has one, too.
> - And I choose one that keeps the prompt cache, because a tool list that changes in the middle of a chat makes the next request expensive.

**The problem.** For each question, the model gets the complete list of tools: name, description, all inputs. The list goes along in *every* round of the loop, even if nobody needs it.

- Anthropic gives an example: five usual servers (GitHub, Slack, Sentry, Grafana, Splunk) can need about 55,000 tokens before the agent has done anything.
- And it isn't only the money. The same page says that the choice of the right tool gets worse from about 30 to 50 tools on.

**An everyday example.** You have a cookbook with 800 recipes, and you want to make pancakes. You don't read all 800 recipes first. You open the index at the back, look under P, find three entries, read one page, and cook.

**Now the technical part.** Three steps, from simple to clever. Name them in this order in an interview, too:

1. **Load less.** Only the servers and tools for this task
2. **Let the model search.** One search tool instead of hundreds of descriptions
3. **Let the model write code.** For long chains of calls

### 1. Load less

This is the cheapest step, and it is often enough. Choose the tools by their exact name:

```python
NEEDED = {"shop_order_status",
          "shop_search", "docs_search"}
tools = [t for t in tools
         if t.name in NEEDED]
```

Use the complete name, not the beginning: `calendar_get_event` would also match `calendar_get_events`. If your program knows the topic (the user is on the page "invoices"), it can choose a group. And for quite different topics, build different agents: one for invoices, one for holidays, each with ten tools.

**How many are too many?** There is no fixed number.

- If you want one to say: *up to about 20 is fine, from about 30 on I need a reason or a search.* OpenAI recommends fewer than 20 at the start of a turn, Google 10 to 20 at most.
- The guide of MCP looks at the size instead: change to a search when the descriptions fill more than about 1 to 5 percent of what the model can read at once.

### 2. Let the model search

The idea is the index of the cookbook. Your program loads all tools from the servers, as before, but keeps most of them to itself. The model sees a tool `tool_search` and the few tools that nearly every chat needs. In LangChain this is a **middleware**, a piece that sits around the calls to the model and can change what the model gets. (From LangChain 1.6 on, and still in beta.)

```python
from langchain.agents import middleware

ALWAYS = {"shop_search"}
hidden = [t for t in tools
          if t.name not in ALWAYS]

agent = create_agent(
    model, tools,
    middleware=[
        middleware.ToolSearchMiddleware(
            searchable_tools=hidden,
            loading="dispatch")])
```

Why do the tools appear twice? The agent gets *all* of them, because it must be able to run them. `searchable_tools` says which of them the model doesn't see at first. `loading` has to do with money, and I explain it below.

I built a server with 100 small tools: create, find, change, delete and export, for 20 things such as invoices, orders and reports. I hid all of them and left out `loading`. Then I measured how many characters the tool list has that goes to the model:

```output
without search   100 tools  33,610
with search:
  first round      1 tool      291
  after the search 6 tools   1,967
```

In between, the model called `tool_search` with "export report" and got the five best matches: `export_report` first, then the four other tools for reports. From the next round on it could call them like normal tools. (The answer of the search comes on top, here about 600 characters. And my tools are tiny. Real ones have longer descriptions, so there you save more.)

**How does the search find something?** By default with **BM25**. That is an old and good method that counts words: which words of the search appear in the name, in the description and in the names of the inputs, and how rare are they? It needs no model and costs nothing. Its weakness: it compares only the words themselves. I searched for a tool named `find_invoice`:

```output
find invoice    find_invoice first
bill            nothing
invoices        nothing
find the bill   find_asset and four
                more, all wrong
```

A good model may try another word, but you can't rely on it. So there is also the search by meaning, with embeddings, as you know it from RAG. Or a small, cheap model chooses.

That gives the good description from [4.1](04-good-tools.md) a second job. It must not only be understood but also be *found*. So write the words into it that people really use: "invoice (bill)". And test it: take 20 real questions, and look whether the right tool is among the results. That is the first part of a test that comes in Chapter 11.

**And the prompt cache?** A search can destroy its advantage.

- The providers save the beginning of a prompt and charge less if the next request begins in the same way. The tool list is part of this beginning.
- If a search adds tools to this list in the middle of a chat, the beginning changes, and the saving is lost.
- The guide of MCP warns that this can cost more than the descriptions that you saved.

The searches of the providers avoid that. They put the found tools at the *end* of the conversation.

- The LangChain middleware changes the list if you leave out `loading`, as in my measurement.
- With `loading="dispatch"` the list stays the same all the time: `tool_search`, `call_tool` and the tools that you always show.
- The search then returns the descriptions as text, and the model starts a found tool through `call_tool`.
- The question to the user from 10.2 still works: in my test, the middleware saw the real name `delete_order`, not `call_tool`.

**Who offers a search?** You have three places, and one of them is enough:

| Where | Good if |
|---|---|
| The provider of the model (Anthropic, OpenAI, and Google as a preview) | You use only this provider. LangChain can use the first two: `loading="native"` |
| Your agent (the middleware above) | You change models, or you want your own rules for the search |
| The server (FastMCP: `BM25SearchTransform`) | Your *own* server has hundreds of tools, and you don't know which app will connect |

The searches differ in one detail. At OpenAI and Google, the model still sees the name and a description of each single hidden function. Only the inputs are missing. If you let OpenAI hide a whole MCP server, the model sees only the name and description of the *server*.

With the search in the server, `list_tools` returns only `search_tools` and `call_tool`, for every client. But then each user of your server needs an additional round, even if they have only this one server.

**Hidden isn't forbidden.** A search only decides what the model *sees*. If it guesses a name, a hidden tool can still be called. I tried it, and it worked. The rights from [8.5](08-login.md) stay necessary.

### 3. Let the model write code

Sometimes the descriptions aren't the problem, but the *results*. "Look at all errors of the last hour and create a ticket for each kind." With normal tools, thousands of lines go through the model, only so that it can count them.

In **code mode** the model doesn't call the tools one after the other. It writes a small program that calls them. The program runs in a closed box (a *sandbox*), counts and sorts there, and only the last line returns to the model: "4 tickets from 3,200 errors."

It can save a lot. But you now run code that a model has written, perhaps after it has read a text from a stranger. So the box must not reach the internet or your files. Each call must go through your program, with the same rights and the same questions to the user as before. The guide of MCP describes that in detail. My advice: only if the first two steps aren't enough.

(One more word that you should have heard: a server can send a very long tool list in **pages**, and with each page a mark for the next one, the *cursor*. The client of FastMCP fetches all pages by itself. That doesn't make the prompt smaller.)

**How the example fits.** The cookbook is the list of all tools. The index is `tool_search`. The one page that you read is the full description of the tool that was found. And whoever writes a recipe should think about the word under which people will look for it.

**The limit.** A search costs one more round, and it can miss. If the right tool isn't among the first five, the model believes that it doesn't exist. So write into the system prompt: "If you find nothing, try other words, and then say so." (Anthropic already recommends a search from ten tools on. With ten or fifteen small ones, I would start without.)

## 10.5 Can the AI provider connect to MCP for me?

> [!IMPORTANT]
> **🎤 "Do you always need your own MCP client?"**
>
> No. Anthropic, OpenAI and Google can connect to a remote server themselves.
>
> - I put the address into the request, their side fetches the tools, calls them, and I get the final answer. That saves the client and the loop.
> - But the server must be reachable from the internet, or I need a tunnel from the provider.
> - And my code isn't in the middle any more. OpenAI still asks me for a yes before a call. But the result goes to the model without passing my code.
> - For a public server that only reads, that is convenient.
> - For internal servers, or if my code must check each call and each result, I use my own client.

**The problem.** You only want to ask the public documents of a product from your backend. For that you now need a client, a loop, error handling and limits. Isn't there a shorter way? **Yes. The provider of the model can call the server for you.**

**An everyday example.** You can shop for food yourself. Or you give a list to a delivery service. It is convenient: you don't have to go out, and you carry no bags. But somebody else chooses the tomatoes. The service knows what you eat. And it can fetch things only from shops, not from your own cellar.

**Now the technical part.** Until now, *your program* stood between the model and the server. With this way, the provider takes over your place:

```mermaid
flowchart TD
    A["Your program:<br/>question + address"] --> B["Provider of the model"]
    B --> C["MCP server"]
    C --> B
    B --> D["Your program:<br/>finished answer"]
```

*The middle part happens without you. One request from you can contain several tool calls.*

For Anthropic it looks like this. I shortened the example from the official page and put in the newest *beta header* that the page lists. That is a word with which you switch on a function that isn't final yet. (`client` is here the client for the *model*, not an MCP client.)

```python
response = client.beta.messages.create(
    model="…",
    max_tokens=1000,
    betas=["mcp-client-2026-11-21"],
    messages=[{
        "role": "user",
        "content": question}],
    mcp_servers=[{
        "type": "url",
        "url": "https://x.example/mcp",
        "name": "docs",
        "authorization_token": token}],
    tools=[{
        "type": "mcp_toolset",
        "mcp_server_name": "docs"}],
)
```

There are two parts. `mcp_servers` says where the server is and who you are. The `mcp_toolset` says which of its tools the model may use. There you can also switch off single tools, or load them only after a search (10.4).

(I have no keys for these APIs in my test environment. So this section is only read, not tested.)

The three providers have the same idea with different names. This is the state of the pages at the end of December 2026:

| | In the request | Login |
|---|---|---|
| **Anthropic**, Messages API (beta) | `mcp_servers` and `mcp_toolset` | you give a token |
| **OpenAI**, Responses API | a tool of type `mcp` | you give a token |
| **Google**, Interactions API | a tool of type `mcp_server` | you send a header |

With all three you can choose which tools the model may use.

A few differences are important in practice:

- **Approval.** OpenAI asks *you* by default before data goes to the server: the answer contains a request, and your program says yes or no. You can switch that off for a server that you trust. The page of Anthropic describes no such step. There you limit the tools beforehand
- **Only tools.** Anthropic says clearly that only tool calls work, no resources or prompts
- **The token is your job.** You get it and renew it. OpenAI doesn't store it, so you send it along each time
- **A server that changes** ([9.2](09-attacks.md)). At Anthropic you can *pin* the tool list: you send along the list that you have checked, and a changed description doesn't reach the model. That helps against the same danger as the fingerprint, but it isn't the same. A fingerprint *tells* you that something has changed. A pin doesn't, and the changed tool is still called

### When is it a good idea?

Above all when the server is on the internet, only reads, and you want to start quickly:

| Take the provider | Take your own client |
|---|---|
| The server is on the internet | The server is in your company network, or on the same computer |
| It only reads, or you trust it | Your code must check or change calls and results |
| You use one provider | You want to change the model |
| Small program, quick start | You need your own logs, limits and errors |

For servers behind a firewall, OpenAI and Anthropic offer a *tunnel*: a small program in your network opens the connection to the outside. Then the server needn't stand on the internet. (In the API of Anthropic, this is still a preview.) But the data still goes to the provider.

And think of the question from [9.7](09-attacks.md): what does the provider get?

- The tool results, and now also the token for your server.
- With your own client, the provider sees the tool results, because the model must read them. That is the same here. New is that the provider also gets the *token* for your server.
- And the rules for how long data is kept can be different for this function.
- Some companies have an agreement with the provider that nothing is stored ("zero data retention"). Anthropic says that this agreement doesn't cover the connector.
- OpenAI says that it does cover its MCP tool, but that the foreign server has its own rules.

**How the example fits.** The delivery service is the provider. The list is your request. The tomatoes are the tool calls that somebody else chooses. Your cellar is the internal server that the service can't reach.

**The limit.** You give away the place at which you could check something.

- In 10.1 there was one function in *your* code through which each call went. There you could log, count, stop or ask.
- Here this place lies at the provider. OpenAI still asks you before a call, but no result passes through your code.
- For a public search that doesn't matter.
- For a tool that pays money, I want this place in my own code.

## What to remember

- **The model never calls a tool itself.** It asks for a call. Your program does it and gives the result back
- **A loop needs an end:** a final text, a number of rounds, the same call with the same result, a time limit
- **Errors go back to the model as text.** And "no answer" doesn't mean "nothing happened"
- **LangChain:** `MCPAdapter` makes LangChain tools out of MCP tools. By default, each call opens its own connection
- **The tools carry the login.** Build them new for each message, with a fresh token of this user. The chat lives in *one* checkpointer for the whole app
- **Foreign tools need a yes,** except those on your own safe list
- **Several servers:** the name of the server in front, one connection each, and a dead one is left out and reported
- **One old server in a shared config** pulls all others down to the old version
- **Many tools:** first load less, then a tool search, then perhaps code mode. Take a search that keeps the prompt cache
- **Hidden isn't forbidden.** A search decides what the model sees, not what it may do
- **The provider can connect for you,** but then the calls don't go through your code any more

## Check yourself

<details class="qa">
<summary>1. A tool answers with an error. Should your agent stop?</summary>

No. The error text goes back to the model, which can correct its input or explain the problem to the user. The run ends when the model answers without a call, or at a limit: the number of rounds, the time, or the same call with the same result for the third time (10.1).

</details>

<details class="qa">
<summary>2. You build the agent once at the start of your web app and use it for all users. What is wrong?</summary>

The tools carry the login of the person for whom they were built. All users would work with the rights of this one person. Build the tools with the token of each user (10.2).

</details>

<details class="qa">
<summary>3. Since yesterday, a tool that asks the user gives only an error. Nobody has changed it. Where do you look?</summary>

Was another server added to the same config? If it is an old one, all servers in this config now talk the old version, and there the question doesn't work in this way. Give each server its own connection (10.3).

</details>

<details class="qa">
<summary>4. One of your ten servers is down. What should happen?</summary>

The agent starts with the other nine. The log says which one is missing, and you tell the model and the user, too. Only if the missing server is necessary for the task, the agent stops with a clear message (10.3).

</details>

<details class="qa">
<summary>5. What does a tool search save, and what does it cost?</summary>

It saves the descriptions of all tools in each request, and the model chooses among fewer. It costs one more round, and it can miss the right tool. If it changes the tool list in the middle of a chat, the prompt cache is lost. The searches of the providers and `dispatch` in LangChain avoid that (10.4).

</details>

<details class="qa">
<summary>6. The model searches for "bill", and your tool is called "find_invoice". Why doesn't the search find it?</summary>

A search by words compares words, and "bill" doesn't appear anywhere. Write it into the description, or use a search by meaning (10.4).

</details>

<details class="qa">
<summary>7. When would you not let the provider connect to your MCP server?</summary>

If the server is only in the company network and you don't want a tunnel, if your code must check or change calls and results, if you want to change the model, or if the token and the data must not go to the provider in this way (10.5).

</details>

## How this chapter was checked

- **Written on 31 December 2026** from the pages below, which I opened, and from my own tests with FastMCP 4.2.12, LangChain 1.7.1 and Python 3.13 on Linux
- **The model is a stand-in.** It gives answers that I prepared. So I didn't test whether a certain model chooses well
- **Tested in 10.1:** the client, the loop with all three cases, a call that takes too long, a server that goes down in the middle. The limit for the whole run is only described
- **Tested in 10.2** (some of it by a second checker with their own programs)**:** good and bad calls, a slow server, a server that is switched off, the number of requests, two users with different tokens, a token that runs out, the function `on_message` with two messages and a question, all three answers, the price that changes, and the yes before a foreign tool. The limit of two minutes didn't run out in my tests
- **Tested in 10.3:** the same names, a dead server in both ways, the versions, the error in the mixed config, the function `load_all` with seven servers
- **Tested in 10.4:** the numbers with 100 tools, the four searches, both settings of `loading`, also together with the yes of the user, a hidden tool that is called by its name, the search in the server, the pages
- **I shortened the outputs,** broke long lines, and wrote the labels in them myself
- **Only read:** the prompt cache and the searches of the providers in 10.4, everything about the APIs of the providers in 10.5, the numbers of Anthropic, OpenAI and Google in 10.4, code mode, the search by meaning
- **My advice, not a rule:** all numbers for rounds, seconds and repetitions, new tools for each message, when to leave out a server, the order of the three steps in 10.4, no search with ten or fifteen tools, and the table at the end of 10.5

### Sources

- MCP: [good practice for clients](https://modelcontextprotocol.io/docs/2026-07-28/develop/clients/client-best-practices) · [pages in lists](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/pagination)
- FastMCP: [client](https://gofastmcp.com/docs/clients/client) · [several servers](https://gofastmcp.com/docs/clients/client-groups) · [tool search in the server](https://gofastmcp.com/docs/servers/transforms/tool-search)
- LangChain: [MCP](https://docs.langchain.com/oss/python/langchain/mcp) · [tools](https://docs.langchain.com/oss/python/langchain/mcp/tools) · [connections](https://docs.langchain.com/oss/python/langchain/mcp/connections) · [login](https://docs.langchain.com/oss/python/langchain/mcp/auth) · [moving from the old package](https://docs.langchain.com/oss/python/migrate/langchain-mcp-adapters) · [middleware, tool search](https://docs.langchain.com/oss/python/langchain/middleware/built-in)
- Anthropic: [MCP connector](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector) · [tool search](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool) · [tools and the prompt cache](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-use-with-prompt-caching) · [tunnels](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/overview)
- OpenAI: [MCP servers](https://developers.openai.com/api/docs/guides/tools-connectors-mcp) · [tool search](https://developers.openai.com/api/docs/guides/tools-tool-search) · [functions](https://developers.openai.com/api/docs/guides/function-calling) · [tunnels](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels)
- Google: [functions and remote MCP](https://ai.google.dev/gemini-api/docs/function-calling) · [tool search](https://ai.google.dev/gemini-api/docs/tool-retrieval)
