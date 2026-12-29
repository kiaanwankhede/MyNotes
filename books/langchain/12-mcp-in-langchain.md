# Chapter 12: MCP in LangChain

**Running example:** CineBot. Until now you wrote every tool yourself, inside your own program. Now the tools come from **another** program, an MCP server. This chapter shows how an agent connects to it, and what can go wrong.

> [!NOTE]
> **How to read this chapter**
> - **What MCP is** and how to build a server is in the [MCP book](../mcp/02-your-first-server.md). This chapter only **uses** servers
> - **First read:** 12.1 to 12.6, 12.8 and 12.9. Stop where you see 🛑. That is all you need for everyday work
> - **Later:** 12.7, 12.10, and everything below a 🛑
> - **Each section starts with 🎤 what to say** when someone asks you about it
> - **In the output boxes,** a stand-in with scripted answers plays the model. The servers, connections, pauses and errors are real

## 12.1 An agent just needs tools

> [!IMPORTANT]
> **🎤 "What does MCP change for an agent?"**
>
> *"Only where the tools come from. Before, I wrote every tool as a function in my own code. With MCP, the agent connects to a server and gets its tools from there. For the agent they look like any other tool, and the agent loop stays the same."*

**Picture this.** You cook at home and make everything yourself. MCP is ordering from restaurants. You don't need to know their kitchen. You only need **the menu**: the name of each dish and what it is. That is exactly what the model reads: a tool's **name and description**.

One question is left. An agent speaks "LangChain", the server speaks "MCP". Who translates?

## 12.2 The adapter: a translator on top of the FastMCP client

> [!IMPORTANT]
> **🎤 "How does LangChain talk to an MCP server?"**
>
> *"Through an adapter, `MCPAdapter`. It connects to the server and turns the server's tools into LangChain tools, and the results into LangChain messages. Under it works the FastMCP client, which handles the connection and the login."*

**Picture this.** You are in a country whose language you don't speak. A **translator** stands next to you. You say everything in your language, and every answer comes back in your language.

```mermaid
flowchart LR
    AG[LangChain agent] --> AD[MCPAdapter<br/>the translator]
    AD --> CL[FastMCP client<br/>the connection]
    CL -->|a program on<br/>your machine| S1[Local server]
    CL -->|over the internet| S2[Remote server]
```

Other frameworks, such as CrewAI or Google ADK, need their own translator.

## 12.3 Two packages, and why the class demo failed

> [!IMPORTANT]
> **🎤 "Which package do you use for MCP in LangChain?"**
>
> *"`langchain.mcp`, which is built into LangChain: `pip install "langchain[mcp]"`. Many tutorials still use the older package `langchain-mcp-adapters`. I never install both in one environment, because they need different versions of the `mcp` package and break each other."*

| | **`langchain.mcp`** (use this) | `langchain-mcp-adapters` (older) |
|---|---|---|
| Install | `pip install "langchain[mcp]>=1.5.3"` | `pip install langchain-mcp-adapters` |
| You write | `MCPAdapter(target)`, then `await adapter.list_tools()` | `MultiServerMCPClient({...})`, then `await client.get_tools()` |
| Status | **Beta:** it may still change, so pin your version | The docs say `langchain.mcp` replaces it |

- **Take 1.5.3 or newer.** Before that, one lost connection ends the whole run (12.5)
- **If you install both,** pip gives no warning, and the new one stops working: `ImportError: FastMCP client support is not installed`. Use one virtual environment for each
- **Why the first class demo failed:** the notebook ran on `langchain` 0.3.25. That version has no `mcp` part at all
- **A third package, `langchain-mcp`,** is an older community project for LangChain 0.3. It isn't LangChain's adapter *(added by Claude)*

## 12.4 Connecting: the quick start

> [!IMPORTANT]
> **🎤 "How do you give an agent the tools of an MCP server?"**
>
> *"Three lines. I point `MCPAdapter` at the server, a file or a URL. I call `await adapter.list_tools()`. Then I pass the tools to `create_agent` as usual. One thing is different: MCP tools are async, so I use `ainvoke` and not `invoke`."*

**Step 1. The server.** You don't start it yourself, the adapter does that:

```python
# cinema_server.py
from fastmcp import FastMCP

mcp = FastMCP("CineBot")

@mcp.tool(annotations={"readOnlyHint": True})
def check_showtimes(movie: str) -> str:
    """Check the showtimes of a movie."""
    return "7:00 PM and 10:15 PM"

@mcp.tool(annotations={"destructiveHint": True})
def cancel_booking(booking_id: str) -> str:
    """Cancel a booking. Irreversible."""
    return f"{booking_id} cancelled."

@mcp.tool()
def wipe_all_bookings() -> str:
    """Delete all bookings."""
    return "All bookings deleted."

if __name__ == "__main__":
    mcp.run()
```

The `annotations` say what a tool does: only read, or destroy something. The last tool says nothing, on purpose. That becomes important in 12.6.

**Step 2. Get the tools, and give them to the agent as always:**

```python
from pathlib import Path
from langchain.agents import create_agent
from langchain.mcp import MCPAdapter

adapter = MCPAdapter(Path("cinema_server.py"))
tools = await adapter.list_tools()
print([t.name for t in tools])

agent = create_agent("openai:gpt-5-mini", tools=tools)
ask = {"messages": [("user", "Interstellar showtimes?")]}
result = await agent.ainvoke(ask)         # not invoke
for m in result["messages"]:
    print(m.type, "|", m.text or m.tool_calls[0]["name"])
```

```output
['check_showtimes', 'cancel_booking', 'wipe_all_bookings']
human | Interstellar showtimes?
ai | check_showtimes
tool | 7:00 PM and 10:15 PM
ai | Interstellar runs at 7:00 PM and 10:15 PM.
```

**What happened?** You know this list of messages from [Chapter 6](06-agents-and-memory.md). Nothing in it says "MCP". The tool ran in **another program**, and the agent didn't notice.

**What costs tokens?** Not the call itself. But the model reads every tool **description** at every call, and every result. So give the agent only the tools it needs.

**What can you connect to?**

| You write | What happens |
|---|---|
| `MCPAdapter(Path("server.py"))` | Starts a program on your machine |
| `MCPAdapter("https://example.com/mcp")` | Calls a server over the internet |
| `MCPAdapter(my_fastmcp_object)` | Uses a server from your own code. Ideal for tests |
| `MCPAdapter({"mcpServers": {...}})` | Several servers at once (12.8) |

> [!WARNING]
> **Mistakes that everybody makes once:**
> - `agent.invoke(...)` fails with `StructuredTool does not support sync invocation.` Use `ainvoke`
> - `await` at the top level works only in a notebook. In a script, put it into `async def main()` and start it with `asyncio.run(main())`
> - Never call your own file `langchain.py`, like the script in class. Python then finds **your** file instead of the real package

> [!NOTE]
> **🛑 First read: stop here** and go on to 12.5. The rest of 12.4 is for later.

### Good to know when you build it

- **Everything around the agent must be async, too:** `AsyncSqliteSaver` instead of `SqliteSaver`, `aget_state` instead of `get_state`, and an `async def` in your own wrap hooks ([Chapter 10](10-shell-tools-and-custom-middleware.md), 10.13)
- **The server crashes at the start?** Your side only learns `Connection closed`. The real reason is in the server's own output. The easiest way: run `python cinema_server.py` yourself and read the error
- **A local server keeps running** and is used again for later calls. One process also means that **all users of your app share it** (12.8)
- **A good first remote server** is LangChain's own documentation, `https://docs.langchain.com/mcp`. It needs no key
- **Run this lesson on your computer, not in Colab.** In class, local servers kept failing there

## 12.5 What the adapter translates

> [!IMPORTANT]
> **🎤 "What does the agent get back from an MCP tool?"**
>
> *"A normal `ToolMessage`. Its text is for the model. If the server also sends structured data, I find it in the `artifact`, for my own code. If the tool fails or takes too long, I get a message with `status="error"`, and the model can react to it."*

To see it, here is a small server in the same program, and one tool called **without an agent**. This is also the quickest way to test a server:

```python
from fastmcp import FastMCP

demo = FastMCP("Demo")

@demo.tool()
def seat_map(movie: str) -> dict:
    """The seat map of a movie."""
    return {"free": ["A1", "B4"], "sold_out": ["D1"]}

@demo.tool()
def find_booking(booking_id: str) -> str:
    """Look up a booking."""
    raise ValueError("A booking id starts with BK.")

async def call(tools, name, **args):
    """Call one tool the way an agent does."""
    tool = next(t for t in tools if t.name == name)
    return await tool.ainvoke({"name": name, "args": args,
                               "id": "1", "type": "tool_call"})

demo_tools = await MCPAdapter(demo).list_tools()
seats = await call(demo_tools, "seat_map", movie="Dune")
print("text:    ", seats.text)
print("artifact:", seats.artifact["structured_content"])

failed = await call(demo_tools, "find_booking", booking_id="12")
print(failed.status, "|", failed.text)
```

```output
text:     {"free":["A1","B4"],"sold_out":["D1"]}
artifact: {'free': ['A1', 'B4'], 'sold_out': ['D1']}
error | Error calling tool 'find_booking': A booking id starts with BK.
```

**What happened?** The same data came twice. The `text` is for **the model** and costs tokens. The `artifact` is for **your code**, for example to draw a seat map. The model doesn't see it.

**All translations in one table:**

| The server sends | You get |
|---|---|
| A result | A `ToolMessage` with text, or a picture |
| Structured data | An `artifact` on that message |
| "The tool failed" | A `ToolMessage` with `status="error"` and the server's text |
| Nothing: too slow, or the connection is lost | Also `status="error"`, since `langchain` 1.5.3. Before that, **the run crashed** |
| A question for the user | A pause, as in Chapter 11 (12.7) |

> [!WARNING]
> **Set a time limit yourself.** The adapter's own client gives up after 300 seconds (since 1.5.3). A client that you build has **no limit**, so give it one: `MCPAdapter(Client(target, timeout=30))`, with `Client` from `fastmcp.client`.

> [!NOTE]
> **🛑 First read: stop here** and go on to 12.6. The rest of 12.5 is for later.

### Good to know when you build it

- **A timed-out call may still be running on the server.** Asking again can do the work twice, so write tools must be safe to repeat ([MCP, Chapter 4](../mcp/04-good-tools.md), 4.6)
- **`ToolRetryMiddleware` doesn't help here.** It repeats a call only when it **raises**. Since 1.5.3 these failures are messages
- **Some things still raise:** the first connection to a server that is down, a missing file, and audio. So catch errors where your app connects
- **A big result fills the chat.** On your own server, return a short text next to the data ([MCP, Chapter 4](../mcp/04-good-tools.md), 4.10). For a server that isn't yours, shorten the message in a `wrap_tool_call` hook:

```python
from langchain.agents.middleware import wrap_tool_call

@wrap_tool_call
async def shorten(request, handler):      # async, or it fails
    message = await handler(request)
    short = message.text[:200]
    return message.model_copy(update={"content": short})
```

> [!CAUTION]
> **🔒 The error text goes to the model.** *Added by Claude.* A server that fails with "could not connect to postgres://admin:secret@..." sends exactly that text into the chat. On your own server, `FastMCP("CineBot", mask_error_details=True)` hides it.

## 12.6 Destructive tools and human-in-the-loop

> [!IMPORTANT]
> **🎤 "How do you protect yourself from dangerous MCP tools?"**
>
> *"I ask a person first. MCP tools carry marks such as 'read-only' and 'destructive', and I build my approval list from them. My rule: ask for **every tool that isn't marked read-only**. A tool without a mark isn't safe, it only says nothing. And from a server that I don't trust, I don't trust the marks either."*

**Picture this.** In a kitchen cupboard stand bottles. One label says "water", one says "poison", and one has **no label**. You wouldn't drink from the third one either.

**Step 1. Read the labels.** The adapter puts them into the tool's `metadata`:

```python
def marks(tool) -> dict:
    """What the server says about this tool."""
    info = tool.metadata["mcp"]["tool"]
    return info.get("annotations") or {}

for t in tools:
    print(t.name, marks(t))
```

```output
check_showtimes {'read_only_hint': True}
cancel_booking {'destructive_hint': True}
wipe_all_bookings {}
```

`wipe_all_bookings` has **no** label, and it deletes everything. The class and the docs ask only for tools marked "destructive". With that rule, all bookings were deleted without a question.

**Step 2. The safe way round: ask for everything that isn't marked "read-only".**

```python
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langgraph.checkpoint.memory import InMemorySaver

ask_first = {t.name: True for t in tools
             if not marks(t).get("read_only_hint")}
print("asks for:", list(ask_first))

guard = HumanInTheLoopMiddleware(interrupt_on=ask_first,
                                 interrupt_mode="per_call")
agent = create_agent("openai:gpt-5-mini", tools=tools,
                     middleware=[guard],
                     checkpointer=InMemorySaver())
chat = {"configurable": {"thread_id": "1"}}
ask = {"messages": [("user", "Clean up the old bookings")]}
result = await agent.ainvoke(ask, chat, version="v2")
print("waiting: ", result.interrupts[0].value["name"])
```

```output
asks for: ['cancel_booking', 'wipe_all_bookings']
waiting:  wipe_all_bookings
```

Now nothing is deleted before a person says yes. The worst that can happen is one question too many. How the person answers: [Chapter 11](11-runtime-and-human-in-the-loop.md), 11.11.

> [!WARNING]
> **No label doesn't mean safe.** The MCP specification says it clearly: without a mark, count a tool as one that may destroy something.

**A mark is only a hint from the server's author.** For somebody else's server, keep your own list of tools that you have looked at, and give only those to the agent. Four questions before you connect a stranger's server: [MCP, Chapter 9](../mcp/09-dangers-and-protection.md), 9.4.

## 12.7 Elicitation as a LangGraph interrupt

*Later reading.*

> [!IMPORTANT]
> **🎤 "What is elicitation, and how does LangChain handle it?"**
>
> *"Elicitation means that the **server** asks the user something in the middle of a tool call, for example 'which date?'. LangChain turns that into a pause, the same kind as an approval. My app shows the question, sends the answer back by the pause's id, and the tool goes on."*

**Picture this.** You order a pizza by phone. Halfway, they ask: "Which size?" The **shop** asks, not your friend who makes the call. Your friend turns to you, you answer, and the friend passes it on. The shop is the MCP server, the friend is the agent, and you are the user.

How a server asks: [MCP, Chapter 7](../mcp/07-a-real-server.md), 7.4. Here a restaurant's tool `book_table` wants to know the date:

```python
from langgraph.types import Command

tools_here = await MCPAdapter(restaurant).list_tools()
agent = create_agent("openai:gpt-5-mini", tools=tools_here,
                     checkpointer=InMemorySaver())
ask = {"messages": [("user", "Book a table for 4")]}
result = await agent.ainvoke(ask, chat, version="v2")
pause = result.interrupts[0]
question = pause.value["requests"][0]
print(pause.value["type"], "|", question["message"])

# the answer goes back under the question's key
date = {"action": "accept", "content": {"date": "14 Sep"}}
answer = {"responses": {question["key"]: date}}
result = await agent.ainvoke(
    Command(resume={pause.id: answer}), chat, version="v2")
print(result.value["messages"][-2].text)
```

```output
mcp_elicitation | Which date?
Table booked for 14 Sep.
```

- **`pause.value["type"]`** tells you what you have: `mcp_elicitation` is a question of the server, `tool_approval` is an approval
- **Three possible answers:** `accept` with the `content`, `decline` (the user doesn't want to say it) or `cancel` (the user closed the question)

> [!WARNING]
> **Two traps**
> - **The tool runs again from the top:** once before the pause, then **twice more** after the answer. Work that must happen only once belongs below the answer check in the server
> - **A wrong answer blocks the chat,** for example the typo `"acept"`. It is saved before anyone checks it. So check the action and the required fields before you send them. The way out is the same as in batched approvals ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.11)

**Why the class demo showed an error.** The class server asks in the **old way**, with `ctx.elicit(...)`. A modern connection doesn't allow that: `elicitation via server-initiated requests is unavailable`. Change the server so that it **returns** its question. If you can't change it, use `Client(server, mode="legacy", elicitation_handler=...)`.

## 12.8 Several servers: config or client group

> [!IMPORTANT]
> **🎤 "How do you connect one agent to several MCP servers?"**
>
> *"With one dictionary that names all servers, and one adapter for it. Each tool gets the server's name in front, so two tools with the same name don't clash. But careful: my own lists with tool names must use the new names, or an approval quietly stops working. If the servers need different logins, I take a `ClientGroup`."*

A second server, for concerts, also has a tool called `cancel_booking`. Both go into one dictionary:

```python
both = {"mcpServers": {
    "cinema":   {"command": "python",
                 "args": ["cinema_server.py"]},
    "concerts": {"command": "python",
                 "args": ["concert_server.py"]}}}
all_tools = await MCPAdapter(both).list_tools()
for t in all_tools:
    print(t.name)
```

```output
cinema_check_showtimes
cinema_cancel_booking
cinema_wipe_all_bookings
concerts_cancel_booking
```

The server's name stands in front, so nothing clashes.

**Now the trap.** Your approval list, typed by hand, says `"cancel_booking"`. With **one** server there is no prefix, and it works. Then somebody adds the second server:

```python
by_hand = HumanInTheLoopMiddleware(
    interrupt_on={"cancel_booking": True},
    interrupt_mode="per_call")
agent = create_agent("openai:gpt-5-mini", tools=all_tools,
                     middleware=[by_hand],
                     checkpointer=InMemorySaver())
ask = {"messages": [("user", "Cancel my cinema booking BK9")]}
result = await agent.ainvoke(ask, chat, version="v2")
print("asks first:", bool(result.interrupts))
print(result.value["messages"][-2].text)
```

```output
asks first: False
BK9 cancelled.
```

Now **every** tool has a new name. The list matches nothing any more, and the booking was cancelled without a question. No error, no warning.

> [!WARNING]
> **Don't type tool names by hand.** Build the approval list from the tools that you really got, as in 12.6.

**Config or `ClientGroup`?**

| | One dictionary (config) | `ClientGroup` |
|---|---|---|
| Use it | To start with | When servers need **different logins**, or an old and a new server clash |
| You write | `MCPAdapter({"mcpServers": {...}})` | `MCPAdapter(ClientGroup({"cinema": Client(...), ...}))` |
| Tool names | A prefix from the second server on | Always a prefix |
| One server is down | It is skipped. **Only the log says so** | The whole call fails |

> [!NOTE]
> **🛑 First read: stop here** and go on to 12.9. The rest of 12.8 is for later.

### Good to know when you build it

- **Never merge two tool lists by hand** (`list_a + list_b`). Two tools are then called `cancel_booking`, LangChain doesn't complain, and **the last one wins**
- **One dead server shouldn't stop everything, and it shouldn't be silent either.** Connect each server in its own `try`, and tell your app which ones are missing
- **Don't count on a server's memory.** With the old protocol, a local server kept one cart for all users of the app: Arjun paid for Priya's tickets (checked). With the new one, the cart is empty at the next call. A good tool returns an id and takes it back ([MCP, Chapter 5](../mcp/05-behind-the-scenes.md), 5.4)
- **Many calls in one run?** Keep `async with MCPAdapter(...) as adapter:` open around the agent call. Over HTTP, one call then took one request instead of three (checked)
- **Keep the tool list between runs:** one adapter that lives on, `Client(..., cache=True)`, and a server that allows it ([MCP, Chapter 5](../mcp/05-behind-the-scenes.md), 5.9)

## 12.9 Authentication, and the per-user trap

> [!IMPORTANT]
> **🎤 "Your agent reads mails through an MCP server. How do you handle the login?"**
>
> *"Every user gets their own client with their own token. The big mistake is one shared token for the whole app: then every user can read the mails of the person who signed in first. The login is set on the FastMCP client, and the user id never comes from the model."*

**Picture this.** A hotel has one master key. The first guest gets it, and the reception hands the **same key** to everybody after that. Now every guest can open every room. A normal hotel gives each guest **their own** key card.

A mail server is running at `localhost:8000`. It knows two tokens (how to build such a server: [MCP, Chapter 8](../mcp/08-login-and-rights.md), 8.3). **Each user gets their own agent with their own token:**

```python
from fastmcp.client import Client

URL = "http://localhost:8000/mcp"
TOKENS = {"priya": "priya-token",     # in reality: from your
          "arjun": "arjun-token"}     # login service

async def mail_agent(user):
    client = Client(URL, auth=TOKENS[user], timeout=30)
    mail_tools = await MCPAdapter(client).list_tools()
    return create_agent("openai:gpt-5-mini", tools=mail_tools)

ask = {"messages": [("user", "What is new in my inbox?")]}
for user in TOKENS:
    agent = await mail_agent(user)
    result = await agent.ainvoke(ask)
    print(user, "->", result["messages"][-2].text)
```

```output
priya -> Your Dune tickets
arjun -> Cricket on Sunday?
```

**What happened?** Same server, same question. Priya sees only her mail, and Arjun only his, because each client carries its own token. A wrong token, or none, fails **while connecting**.

> [!WARNING]
> **Never save one person's login for the whole app.** In the class example, one person logs in to the TimeTrack app, and the token is saved for everybody. Now every visitor acts as this person.

**Which login goes where:**

| You need | You write |
|---|---|
| A token or an API key | `Client(url, auth=token)` |
| "Sign in with Google" in the browser (OAuth) | `Client(url, auth="oauth")` |
| A different login for each server | A `ClientGroup`, each client with its own `auth=` |

> [!TIP]
> **First read done.** You can connect an agent to one or several servers, read what comes back, ask before dangerous tools, and give each user their own login. Go on to [Chapter 13](13-multi-agent-systems-and-subagents.md).

### The user id must not come from the model

Your `context` ([Chapter 11](11-runtime-and-human-in-the-loop.md)) stays in your program. The MCP server doesn't get it. If a server's tool needs a `user_id`, **the model fills it in**, and a customer can talk the model into another one. A hook puts the real one back:

```python
@wrap_tool_call
async def real_user(request, handler):
    call = request.tool_call
    if "user_id" in request.tool.args:     # the tool wants one
        me = request.runtime.context.user_id
        args = {**call["args"], "user_id": me}
        call = {**call, "args": args}
    return await handler(request.override(tool_call=call))
```

Priya was signed in, and the model asked for Arjun. Without the hook the server got `arjun`, with it `priya`. Better still is a server that takes the user from the token. Then nobody can send a wrong id.

### More about logins

- **OAuth forgets the login** when your program ends, so the browser opens again. `OAuth(..., token_storage=...)` keeps it
- **On a LangGraph server,** a function builds the agent for each user, like `mail_agent` above. Write the type: `make_graph(runtime: ServerRuntime)`. Without it, as in the docs' example, `runtime` is a plain dictionary and the function crashes (checked)
- **Your own login class** has to inherit from `httpx2.Auth`. The docs say `httpx.Auth`, but FastMCP 4 refuses that one (checked)

> [!IMPORTANT]
> **🏭 In production.** *Added by Claude.* Treat every MCP server as code from a stranger: tool descriptions and results can carry orders for your model ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.12). Pin server versions, and look at new tools before they reach the agent.

## 12.10 `langchain.mcp` against `langchain-mcp-adapters`

*Later reading.*

> [!IMPORTANT]
> **🎤 "You find `MultiServerMCPClient` in old code. How do you move it to the new package?"**
>
> *"I replace it with `MCPAdapter`, and `get_tools()` with `list_tools()`. Then I check three things that behave differently: the tool names get a prefix, errors arrive as messages instead of exceptions, and the old interceptors become a `wrap_tool_call` hook."*

| | `langchain-mcp-adapters` (older) | `langchain.mcp` (beta, built in) |
|---|---|---|
| Connect | `MultiServerMCPClient({"cinema": {"transport": "stdio", ...}})` | `MCPAdapter({"mcpServers": {"cinema": {...}}})`, without `transport` |
| Tool names | No prefix until you pass `tool_name_prefix=True` | A prefix as soon as there are two servers |
| Lost connection | Raises | A message since 1.5.3 (12.5) |
| Marks | `tool.metadata["destructiveHint"]` | `tool.metadata["mcp"]["tool"]["annotations"]` |
| Hook around every MCP call | `tool_interceptors` | An async `@wrap_tool_call` hook |
| A server's question | Your own callback | The run pauses (12.7) |
| Resources and prompts | `get_resources`, `get_prompt` | Through `adapter.client` |

**An old server that still speaks SSE** works too: `MCPAdapter(Client(SSETransport(url)))`.

**Resources and prompts:** `adapter.client` is the FastMCP client, and it can do everything that MCP offers:

```python
async with MCPAdapter(help_desk) as adapter:
    policy = await adapter.client.read_resource(
        "cinebot://refund-policy")
print(policy[0].text)        # put it into the system prompt
```

```output
Refunds up to 2 hours before the show.
```

## 12.11 A secret in the class code

- The multi-server notebook has a **Context7 API key written into its source**
- It was **not copied** into these notes. If that key is yours, **revoke and replace it**, and keep keys in a `.env` file that is never committed

## 12.12 Questions from the class

| Question | Answer |
|---|---|
| How do I restrict which tools a user may call? | With middleware ([Chapter 7](07-middleware.md), 7.4). Your own server can also check the rights itself ([MCP, Chapter 8](../mcp/08-login-and-rights.md), 8.4) |
| Do I need to know how FastMCP works inside? | Not in depth. FastMCP and the official SDK are now very similar |
| Two tools return results that contradict each other. What then? | Left open in class, for the Google Cloud project |

## 12.13 Interview corner

**What interviewers listen for:** you know that MCP is a **protocol** for tools and the adapter is the translator. And you talk about trust and about a login for each user before anybody asks. Questions about MCP itself: [MCP, Chapter 11](../mcp/11-practice.md).

The 🎤 boxes above are your first answers. These questions go a step further.

### 🟢 Basic

<details class="qa"><summary>1. Does the model know that a tool comes from an MCP server?</summary>

- No. It sees a name, a description and the arguments, like for any other tool
- *Stronger answer:* so everything I know about tools still counts: clear descriptions, few tools, short results

</details>

<details class="qa"><summary>2. Your agent with MCP tools fails with "does not support sync invocation". Why?</summary>

- MCP tools are async. I use `ainvoke` instead of `invoke`
- *Stronger answer:* the parts around it must be async, too: the checkpointer and my own wrap hooks

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. How does an error in an MCP tool reach the agent?</summary>

- As a tool message with `status="error"`. The agent can read it and correct itself. A timeout or a lost connection arrives the same way since `langchain` 1.5.3
- *Stronger answer:* a timed-out call may still finish on the server, so write tools must be safe to repeat. The first connection still raises, so the app catches errors there

</details>

<details class="qa"><summary>4. Config or client group?</summary>

- A config for simple cases: one dictionary, one connection. A client group when servers need their own login or their own version of MCP
- *Stronger answer:* a config skips a dead server with only a log line, a group fails as a whole. In both cases I check that all the tools I need are there

</details>

### 🔴 Senior

<details class="qa"><summary>5. You add a third-party MCP server to your agent. What are the risks, and what do you do?</summary>

- Risks: orders hidden in tool texts (prompt injection), too many rights, data that goes to the server, tools that change without notice
- *Stronger answer:* a list of allowed servers and tools, a token for each user with few rights, approval for everything not marked read-only, pinned versions, and a trace of every call

</details>

<details class="qa"><summary>6. You connect a second MCP server, and the agent suddenly cancels bookings without asking. What happened?</summary>

- With two servers, `cancel_booking` became `cinema_cancel_booking`. The approval list typed by hand matched nothing, and there is no error
- *Stronger answer:* build the list from `list_tools()`, and keep a test that every tool not marked read-only pauses

</details>

<details class="qa"><summary>7. An MCP tool asks the user for a date in the middle of a call. What can go wrong?</summary>

- The adapter turns the question into a pause. It needs a checkpointer, and the answer goes back by the pause's id
- *Stronger answer:* a wrong answer blocks the chat, so check it first. The tool runs three times for each question, so work that must happen once belongs after the answer check

</details>

> [!TIP]
> **🧩 Design question to practise:** *"Connect your support agent to an internal CRM through MCP, used by 200 agents with different permissions."* Cover the connection, a login for each user, who sees which tools, keeping the tool list, and what happens when the server is down.

## Cheat sheet

```python
# pip install "langchain[mcp]>=1.5.3"
MCPAdapter(Path("server.py"))                    # local
MCPAdapter(Client(url, auth=token, timeout=30))  # remote
MCPAdapter({"mcpServers": {...}})                # several

tools = await adapter.list_tools()

# ask first for everything that isn't marked read-only
ask_first = {t.name: True for t in tools
             if not marks(t).get("read_only_hint")}
guard = HumanInTheLoopMiddleware(interrupt_on=ask_first,
                                 interrupt_mode="per_call")
agent = create_agent(model, tools=tools, middleware=[guard],
                     checkpointer=InMemorySaver())
result = await agent.ainvoke(ask, chat, version="v2")
```

## Recap

- **MCP is a source of tools.** The agent loop stays the same, but it is async: `ainvoke`
- **Use `langchain.mcp`** (`langchain[mcp]>=1.5.3`), and never install it next to `langchain-mcp-adapters`
- **`text` is for the model, `artifact` is for your code.** Errors and timeouts are messages with `status="error"`
- **Ask first for every tool that isn't marked read-only.** No label doesn't mean safe
- **Two servers: every tool gets a prefix.** Never type tool names by hand
- **One login for each user,** set on the FastMCP client. The user id never comes from the model

## Practice

1. Say the answer of each 🎤 box aloud, without looking
2. Connect to the cinema server and list its tools. Test each one with `call`
3. Build the approval list with both rules of 12.6 and see what each one misses
4. Type an approval list by hand, add a second server, and watch the approval disappear (12.8)
5. Give two users their own client (12.9). How would you do it in an app that you know?

## How this chapter was checked

- **Shorter version (2026-12-29):** same topics and section numbers, shorter code. What the new MCP book explains is only linked here. All code was run on `langchain` 1.5.0 and 1.7.1 (`fastmcp` 4.2) with the same output. The model's answers are scripted, the servers are real
- **From earlier checks, not run again:** both packages in one environment and `langchain-mcp` (12.3), a file named `langchain.py` (12.4), timeouts and lost connections before and after 1.5.3 (12.5), the shared cart, requests per call and the tool cache (12.8), the LangGraph server and `httpx.Auth` (12.9), the older package (12.10)
- **Not run:** a real model, OAuth in a browser, Context7, the class's TimeTrack server
- **Different from the class or the docs:** asking only for tools marked destructive lets an unmarked tool through; the class's `ctx.elicit` fails on a modern connection; the docs' function for a LangGraph server misses the type
- The stories, the 🎤 answers and the interview questions are *added by Claude*

## Sources and further reading

- Live-Class-2026: class 23 (27 Sep, first half) and class 24 (3 Oct): the recording transcripts, the summary, `MCP_in_Langchain.ipynb`, `MCP_MultiServer_Live_Demo.ipynb`, `Langchain MCP.ipynb` and the server files
- LangChain docs: [MCP](https://docs.langchain.com/oss/python/langchain/mcp), [Connections](https://docs.langchain.com/oss/python/langchain/mcp/connections), [Tools](https://docs.langchain.com/oss/python/langchain/mcp/tools), [Authentication](https://docs.langchain.com/oss/python/langchain/mcp/auth), [Migrate from langchain-mcp-adapters](https://docs.langchain.com/oss/python/migrate/langchain-mcp-adapters)

Previous: [Chapter 11, Runtime and human-in-the-loop](11-runtime-and-human-in-the-loop.md) · Next: [Chapter 13, Multi-agent systems and subagents](13-multi-agent-systems-and-subagents.md)
