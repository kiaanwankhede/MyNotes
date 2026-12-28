# Chapter 12: MCP in LangChain

**Running example:** CineBot. Until now you wrote every tool yourself, inside your own program. Now the tools come from **another** program, an MCP server. This chapter shows how an agent connects to it, and what can go wrong.

> [!NOTE]
> **How to read this chapter**
> - **First read:** 12.1 to 12.6, 12.8 and 12.9. Stop where you see 🛑. That is all you need for everyday work
> - **Later:** 12.7, 12.10, and everything below a 🛑
> - **Each section starts with 🎤 what to say** when someone asks you about it
> - **How to build a server** is in the [MCP book, Chapter 5](../mcp/05-building-mcp-servers.md). This chapter only **uses** servers
> - **In the output boxes,** a stand-in with scripted answers plays the model. The servers, connections, pauses and errors are real

## 12.1 An agent just needs tools

> [!IMPORTANT]
> **🎤 "What does MCP change for an agent?"**
>
> *"Only where the tools come from. Before, I wrote every tool as a function in my own code. With MCP, the agent connects to a server and gets its tools from there. For the agent they look like any other tool, and the agent loop stays the same."*

**Picture this.** You cook at home and make everything yourself. MCP is ordering from restaurants. You don't need to know their kitchen. You only need **the menu**: the name of each dish and what it is. That is exactly what the model reads: a tool's **name and description**.

| | Your own tool | A tool from an MCP server |
|---|---|---|
| Who writes it | You | Anyone: your team, GitHub, Google |
| Where it runs | In your program | In the server, on your machine or far away |
| What the model sees | Name, description, arguments | **The same** |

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

- **You ask the adapter for the tools,** `adapter.list_tools()`. A plain FastMCP client can list tools too, but the agent can't use those: nobody translated them
- **The client does the rest:** it finds out whether to start a program or call a URL, agrees with the server on a version of MCP, and logs in ([MCP, Chapter 6](../mcp/06-deployment-and-building-a-client.md) and [Chapter 7](../mcp/07-legacy-vs-modern-mcp.md))
- **Other frameworks do the same.** CrewAI or Google ADK need their own translator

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
- **Why the first class demo failed:** the notebook ran on `langchain` 0.3.25. That version has no `mcp` part at all, and pip only printed a warning

> [!NOTE]
> **🛑 First read: stop here** and go on to 12.4. The rest of 12.3 is for later.

### What happens when you install both

pip gives no warning, and afterwards the new one is broken:

```bash
pip install "langchain[mcp]"
pip install langchain-mcp-adapters
pip check
python -c "from langchain.mcp import MCPAdapter"
```

```output
...
  Attempting uninstall: mcp
    Found existing installation: mcp 2.4.1
    Uninstalling mcp-2.4.1:
      Successfully uninstalled mcp-2.4.1
Successfully installed httpx-sse-0.4.3 langchain-mcp-adapters-0.3.2 mcp-1.30.0
No broken requirements found.
...
ImportError: FastMCP client support is not installed. Install `fastmcp` or `fastmcp-slim[client]`.
```

- The older package needs version 1 of `mcp`, the new one version 2. pip swapped it, and `pip check` saw no problem
- An older release, `langchain-mcp-adapters` 0.3.1, keeps version 2 of `mcp`. Then its own client fails on import (checked)
- So use one virtual environment for each package. How to move from one to the other: 12.10

> [!WARNING]
> **A third package has almost the same name: `langchain-mcp`.** *Added by Claude.*
> - It is an older community project, imported as `langchain_mcp`. It isn't LangChain's adapter
> - It needs `langchain-core` 0.3, so pip refuses to install it next to LangChain 1.x. Installed alone, it pulls `langchain-core` back to 0.3
> - The class's Weekend 13 `pyproject.toml` lists it: one more reason why that demo failed

**Check a package before it touches your environment.** `pip install --dry-run "langchain==1.7.1" "langchain-mcp==0.2.1"` installs nothing and stops with `ResolutionImpossible`.

## 12.4 Connecting: the quick start

> [!IMPORTANT]
> **🎤 "How do you give an agent the tools of an MCP server?"**
>
> *"Three lines. I point `MCPAdapter` at the server, a file or a URL. I call `await adapter.list_tools()`. Then I pass the tools to `create_agent` as usual. One thing is different: MCP tools are async, so I use `ainvoke` and not `invoke`."*

**Step 1. The server.** Save this file. You don't start it yourself, the adapter does that:

```python
# cinebot_mcp_server.py
from fastmcp import FastMCP
from mcp.types import ToolAnnotations

mcp = FastMCP("CineBot")
SHOWTIMES = {"interstellar": "7:00 PM and 10:15 PM", "dune part two": "9:30 PM"}

@mcp.tool(annotations=ToolAnnotations(read_only_hint=True))
def check_showtimes(movie_title: str) -> str:
    """Check available showtimes for a movie."""
    return SHOWTIMES.get(movie_title.lower(), "No showtimes found.")

@mcp.tool(annotations=ToolAnnotations(read_only_hint=True))
def get_seat_map(movie_title: str) -> dict:
    """Get the seat map for a movie."""
    return {"movie": movie_title, "available_rows": ["A", "B", "C"], "sold_out_rows": ["D"]}

@mcp.tool(annotations=ToolAnnotations(destructive_hint=True))
def cancel_booking(booking_id: str) -> str:
    """Cancel an existing booking. Irreversible."""
    return f"Booking {booking_id} cancelled."

@mcp.tool()
def wipe_all_bookings() -> str:
    """Delete all bookings."""
    return "All bookings deleted."

if __name__ == "__main__":
    mcp.run()
```

The `annotations` say what a tool does: only read, or destroy something. The last tool says nothing, on purpose. That becomes important in 12.6.

**Step 2. Get the tools:**

```python
from pathlib import Path
from langchain.mcp import MCPAdapter

adapter = MCPAdapter(Path("cinebot_mcp_server.py"))
tools = await adapter.list_tools()
print([t.name for t in tools])
```

```output
['check_showtimes', 'get_seat_map', 'cancel_booking', 'wipe_all_bookings']
```

**Step 3. Give them to the agent, as always:**

```python
from langchain.agents import create_agent

agent = create_agent("openai:gpt-5-mini", tools=tools)
ask = {"messages": [("user", "What are the showtimes for Interstellar?")]}
result = await agent.ainvoke(ask)                    # ainvoke, not invoke
for m in result["messages"]:
    print(f"{m.type:5} | {m.text or 'calls ' + m.tool_calls[0]['name']}")
```

```output
human | What are the showtimes for Interstellar?
ai    | calls check_showtimes
tool  | 7:00 PM and 10:15 PM
ai    | Interstellar runs at 7:00 PM and 10:15 PM.
```

**What happened?** You know this list of messages from [Chapter 6](06-agents-and-memory.md). Nothing in it says "MCP". The tool ran in **another program**, and the agent didn't notice.

- **Who wrote the last line?** The model. The server only sent the times
- **What costs tokens?** Not the call itself. But the model reads every tool **description** at every call, and every result. So many tools or long results cost money

**`await` works at the top level only in a notebook.** In a normal script you need this around it:

```python
import asyncio

async def main():
    tools = await MCPAdapter(Path("cinebot_mcp_server.py")).list_tools()
    ...

asyncio.run(main())
```

**What can you connect to?**

| You write | What happens |
|---|---|
| `MCPAdapter(Path("server.py"))` | Starts a program on your machine |
| `MCPAdapter("https://example.com/mcp")` | Calls a server over the internet |
| `MCPAdapter(my_fastmcp_object)` | Uses a server from your own code. Ideal for tests |
| `MCPAdapter({"mcpServers": {...}})` | Several servers at once (12.8) |

> [!WARNING]
> **Two mistakes that everybody makes once:**
> - `agent.invoke(...)` fails with `StructuredTool does not support sync invocation.` Use `ainvoke`
> - Never call your own file `langchain.py`, like the script in class. Python then finds **your** file instead of the real package: `'langchain' is not a package`

> [!NOTE]
> **🛑 First read: stop here** and go on to 12.5. The rest of 12.4 is for later.

### Everything around the agent must be async, too

```python
# pip install langgraph-checkpoint-sqlite
from langgraph.checkpoint.sqlite.aio import AsyncSqliteSaver

try:
    agent.invoke(ask)                                             # not ainvoke
except NotImplementedError as e:
    print("invoke:", e)

config = {"configurable": {"thread_id": "chat-1"}}
async with AsyncSqliteSaver.from_conn_string("chats.db") as saver:
    saving_agent = create_agent("openai:gpt-5-mini", tools=tools, checkpointer=saver)
    await saving_agent.ainvoke(ask, config)
    saved = await saving_agent.aget_state(config)
print("saved messages:", len(saved.values["messages"]))
```

```output
invoke: StructuredTool does not support sync invocation.
saved messages: 4
```

| Part | Use |
|---|---|
| Checkpointer | `InMemorySaver` works. `SqliteSaver` stops with "does not support async methods": take `AsyncSqliteSaver` or `AsyncPostgresSaver` |
| Your own `wrap_tool_call` and `wrap_model_call` hooks | An `async def` version ([Chapter 10](10-shell-tools-and-custom-middleware.md), 10.13) |
| Reading a saved chat | `await agent.aget_state(config)` |

**Run this lesson locally, not in Colab.** In class, local servers and async code kept failing there, so the lesson moved to VS Code.

### More about what you can connect to

- **For a time limit, a login or the old protocol,** pass your own client: `MCPAdapter(Client(target, timeout=..., auth=...))` (12.5, 12.9, 12.7)
- **For a log file or extra headers,** set up the connection yourself: `PythonStdioTransport(...)`, `StreamableHttpTransport(...)`
- **A string must be a URL.** `MCPAdapter("server.py")` stops with `MCP target 'server.py' is not a valid URL`. The reason: a string often comes from a settings file or a model. A file name in it would start a program on your machine

### When the server does not start

```python
from fastmcp.client.transports import PythonStdioTransport

Path("broken_server.py").write_text("from fastmpc import FastMCP\n")        # a typo
broken = PythonStdioTransport(script_path=Path("broken_server.py"),
                              log_file=Path("broken_server.log"))
for label, target in (("no file", Path("no_such_server.py")), ("a typo", broken)):
    try:
        await MCPAdapter(target).list_tools()
    except Exception as e:
        print(f"{label}: {str(e).split(':')[0]}")

print("the log says:", Path("broken_server.log").read_text().splitlines()[-1])
```

```output
no file: Script not found
a typo: Connection closed
the log says: ModuleNotFoundError: No module named 'fastmpc'
```

When the server crashes at the start, your side only learns `Connection closed`. The real reason is in the server's own output, so give it a `log_file`. The log in the class folder shows the same kind of mistake: `ToolAnnotations` was used before it was imported.

### How long a local server lives

- **It keeps running,** and later calls use it again. That saves its start-up time. It ends when your own program ends
- `PythonStdioTransport(script_path=..., keep_alive=False)` starts a fresh one for each call. That suits scripts and tests (both checked with a server that returns its process id)
- One process also means that **all users of your app share it**. When that is a problem: 12.8

### The public LangChain docs server

LangChain runs an MCP server for its own documentation. It needs no key, so it is a good first remote server (`call` is a small helper from 12.5):

```python
docs_tools = await MCPAdapter("https://docs.langchain.com/mcp").list_tools()
for t in docs_tools:
    print(f"{t.name}: {len(t.description):,} characters of description")

found = await call(docs_tools, "search_docs_by_lang_chain", query="add memory to an agent")
print(f"one search: {len(found.content)} results, {len(found.text):,} characters")
print("first result:", found.content[0]["text"].splitlines()[0])
```

```output
search_docs_by_lang_chain: 623 characters of description
query_docs_filesystem_docs_by_lang_chain: 3,096 characters of description
submit_feedback: 313 characters of description
one search: 10 results, 11,903 characters
first result: Title: Add memory to Managed Agents
```

- **Look at the sizes.** The descriptions go to the model at every call, and one search puts a whole pile of pages into the chat. Give the agent only the tools it needs, and shorten long results (12.10)
- The second tool reads the docs like files. The third one sends feedback: the server marks it as not read-only, so the rule in 12.6 asks you first
- The same address works in Claude Code, Cursor and other coding tools
- *Run against the real server on 2026-12-23. The numbers change when the docs change.*

## 12.5 What the adapter translates

> [!IMPORTANT]
> **🎤 "What does the agent get back from an MCP tool?"**
>
> *"A normal `ToolMessage`. Its text is for the model. If the server also sends structured data, I find it in the `artifact`, for my own code. If the tool fails or takes too long, I get a message with `status="error"`, and the model can react to it."*

To see it, call one tool **without an agent**. This is also the quickest way to test a server:

```python
async def call(tools, name, **args):
    """Call one tool the way an agent does, and return the ToolMessage."""
    tool = next(t for t in tools if t.name == name)
    return await tool.ainvoke({"name": name, "args": args, "id": "c1", "type": "tool_call"})

message = await call(tools, "get_seat_map", movie_title="Interstellar")
print("status:  ", message.status)
print("text:    ", message.text)
print("artifact:", message.artifact)
```

```output
status:   success
text:     {"movie":"Interstellar","available_rows":["A","B","C"],"sold_out_rows":["D"]}
artifact: {'structured_content': {'movie': 'Interstellar', 'available_rows': ['A', 'B', 'C'], 'sold_out_rows': ['D']}}
```

**What happened?** The same data came twice:

| Part | For whom | What it is |
|---|---|---|
| `text` | **The model** | Text. It costs tokens |
| `artifact` | **Your code** | Real data, for example to draw a seat map. The model doesn't see it |

**All translations in one table:**

| The server sends | You get |
|---|---|
| A result | A `ToolMessage` with text, or a picture |
| Structured data | An `artifact` on that message |
| "The tool failed" | A `ToolMessage` with `status="error"` and the server's text |
| Nothing: too slow, or the connection is lost | Also `status="error"`, since `langchain` 1.5.3. Before that, **the run crashed** |
| A question for the user | A pause, as in Chapter 11 (12.7) |

> [!WARNING]
> **Set a time limit yourself.** A client that you build waits **forever**: `MCPAdapter(Client(target, timeout=30))`, with `Client` from `fastmcp.client`.

> [!NOTE]
> **🛑 First read: stop here** and go on to 12.6. The rest of 12.5 is for later.

### A server to try it all

It lives in the same program, so it needs no file:

```python
import asyncio
from fastmcp import FastMCP
from fastmcp.tools import ToolResult
from fastmcp.utilities.types import Image

demo = FastMCP("Demo")
SEATS = {f"{row}{n}": "free" for row in "ABCDEFGH" for n in range(1, 21)}

@demo.tool()
def all_seats() -> dict:
    """Every seat and its state."""
    return SEATS

@demo.tool()
def all_seats_short():
    """Every seat and its state."""
    return ToolResult(content="160 seats are free, rows A to H.", structured_content=SEATS)

@demo.tool()
def poster() -> list:
    """The film poster."""
    return ["Here is the poster:", Image(path="poster.png")]

@demo.tool()
def find_booking(booking_id: str) -> str:
    """Look up a booking."""
    if not booking_id.startswith("BK"):
        raise ValueError(f"Invalid booking ID format: {booking_id!r}. It starts with 'BK'.")
    return f"{booking_id}: 2 seats, 7:00 PM"

@demo.tool()
async def yearly_report() -> str:
    """Build the yearly report. Takes a while."""
    await asyncio.sleep(3)
    return "The report is ready."
```

### Structured data

```python
demo_tools = await MCPAdapter(demo).list_tools()

for name in ("all_seats", "all_seats_short"):
    message = await call(demo_tools, name)
    print(name)
    print(f"  the model reads {len(message.text):,} characters: {message.text[:41]}")
    print(f"  your code gets {len(message.artifact['structured_content'])} seats")
```

```output
all_seats
  the model reads 2,009 characters: {"A1":"free","A2":"free","A3":"free","A4"
  your code gets 160 seats
all_seats_short
  the model reads 32 characters: 160 seats are free, rows A to H.
  your code gets 160 seats
```

- **The model often gets the same data once more, as text.** That is what FastMCP does when a tool simply returns a dictionary: 2,009 characters here
- To keep the model's part short, the **server** sends its own short text next to the data (`ToolResult`, the second tool). For a server that isn't yours, shorten the message in a hook (12.10)
- A tool that sends no structured data has `artifact` set to `None`. In FastMCP even a plain string arrives with one: `{'result': '...'}`

### Pictures and other content

```python
for block in (await call(demo_tools, "poster")).content_blocks:
    if block["type"] == "text":
        print("text: ", block["text"])
    elif block["type"] == "image":
        print("image:", block["mime_type"], block["base64"][:20] + "...")
```

```output
text:  Here is the poster:
image: image/png iVBORw0KGgoAAAANSUhE...
```

| MCP content | LangChain content block |
|---|---|
| Text | text |
| Image | image, with the data in `base64` and its `mime_type` |
| Link to an image | image, with its `url` |
| Link to another file | file, with its `url`. OpenAI's Chat Completions API doesn't take it, and **the run ends** |
| Embedded resource | text, image or file, with the data inside |
| Audio | **Not supported:** `NotImplementedError` ends the run |

All rows were run here. A hook can replace a file link with its address as text (12.10).

### Errors and time limits

The same server through a client that waits one second at most:

```python
from fastmcp.client import Client

quick_tools = await MCPAdapter(Client(demo, timeout=1)).list_tools()
for name, args in (("find_booking", {"booking_id": "BK1042"}),
                   ("find_booking", {"booking_id": "12345"}),
                   ("yearly_report", {})):
    message = await call(quick_tools, name, **args)
    print(f"{message.status:7} | {message.text}")
```

```output
success | BK1042: 2 seats, 7:00 PM
error   | Error calling tool 'find_booking': Invalid booking ID format: '12345'. It starts with 'BK'.
error   | MCP tool 'yearly_report' timed out. It may still be running on the server, so retrying may repeat its work.
```

- The agent can **read the error and correct itself**, as with any tool error
- **The third line needs `langchain` 1.5.3 or newer.** On 1.5.0 and 1.5.2 the same code stopped with `MCPError: Request 'tools/call' timed out`, and in an agent that ends the whole run (checked). The same goes for a server that is down or crashes
- A client that the adapter builds waits 300 seconds (since 1.5.3, before that forever)
- **A timed-out call may still be running on the server.** Asking again can do the work twice, so make write tools safe to repeat ([MCP, Chapter 8](../mcp/08-interview-questions.md), 8.5)
- `ToolRetryMiddleware` ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.5) repeats a call only when it **raises**. Since 1.5.3 it therefore does nothing for these failures (checked)
- **These still raise:** the first connection (`list_tools()` on a server that is down), a missing file, and audio. So catch errors where your app connects (12.8)

> [!CAUTION]
> **🔒 The error text goes to the model.** *Added by Claude.*
> - A server that fails with "could not connect to postgres://admin:secret@..." sends exactly that text into the chat (checked)
> - On your own server, `FastMCP("CineBot", mask_error_details=True)` sends only `Error calling tool 'find_booking'`

## 12.6 Destructive tools and human-in-the-loop

> [!IMPORTANT]
> **🎤 "How do you protect yourself from dangerous MCP tools?"**
>
> *"I ask a person first. MCP tools carry marks such as 'read-only' and 'destructive', and I build my approval list from them. My rule: ask for **every tool that isn't marked read-only**. A tool without a mark isn't safe, it only says nothing. And from a server that I don't trust, I don't trust the marks either."*

**Picture this.** In a kitchen cupboard stand bottles. One label says "water", one says "poison", and one has **no label**. You wouldn't drink from the third one either.

**Step 1. Read the labels.** The adapter puts them into the tool's `metadata`:

```python
def marks(tool) -> dict:
    """What the server says about this tool. Empty when it says nothing."""
    mcp = (tool.metadata or {}).get("mcp", {})
    return mcp.get("tool", {}).get("annotations") or {}

for t in tools:
    print(f"{t.name:18} {marks(t)}")
```

```output
check_showtimes    {'read_only_hint': True}
get_seat_map       {'read_only_hint': True}
cancel_booking     {'destructive_hint': True}
wipe_all_bookings  {}
```

`wipe_all_bookings` has **no** label, and it deletes everything.

**Step 2. Two rules, and only one is safe.** The first asks for tools marked "destructive", as the class and the docs do. The second asks for everything that isn't marked "read-only":

```python
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langgraph.checkpoint.memory import InMemorySaver

def marked_destructive(tool):                       # the class and the docs
    return marks(tool).get("destructive_hint", False)

def not_marked_read_only(tool):                     # the safe way round
    return not marks(tool).get("read_only_hint", False)

def on_thread(thread_id) -> dict:
    return {"configurable": {"thread_id": thread_id}}

def guarded_agent(rule):
    ask_first = {t.name: True for t in tools if rule(t)}
    guard = HumanInTheLoopMiddleware(interrupt_on=ask_first, interrupt_mode="per_call")
    return create_agent("openai:gpt-5-mini", tools=tools, middleware=[guard],
                        checkpointer=InMemorySaver())

ask = {"messages": [("user", "Clean up the old bookings")]}
for rule in (marked_destructive, not_marked_read_only):
    result = await guarded_agent(rule).ainvoke(ask, on_thread("1"), version="v2")
    print(f"{rule.__name__:20} asks first: {bool(result.interrupts)}")
    if not result.interrupts:
        print("   ", result.value["messages"][-2].text)
```

```output
marked_destructive   asks first: False
    All bookings deleted.
not_marked_read_only asks first: True
```

**What happened?** With the first rule, all bookings were deleted without a question, because the tool has no label. With the second rule, the agent stopped and asked. The worst that can happen now is one question too many.

> [!WARNING]
> **No label doesn't mean safe.** The MCP specification says it clearly: without a mark, count a tool as one that may destroy something.

**Step 3. The person says yes.** This is the same as in [Chapter 11](11-runtime-and-human-in-the-loop.md), 11.11:

```python
from langgraph.types import Command

agent = guarded_agent(not_marked_read_only)
ask = {"messages": [("user", "Cancel BK9")]}
result = await agent.ainvoke(ask, on_thread("2"), version="v2")
pause = result.interrupts[0]
print("waiting:", pause.value["name"], pause.value["args"])

yes = Command(resume={pause.id: {"type": "approve"}})
result = await agent.ainvoke(yes, on_thread("2"), version="v2")
print("done:   ", result.value["messages"][-2].text)
```

```output
waiting: cancel_booking {'booking_id': 'BK9'}
done:    Booking BK9 cancelled.
```

- **To ask only for some arguments,** such as a large amount, add `when=` ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.12)
- **A mark is only a hint from the server's author.** For somebody else's server, keep your own list of tools that you have looked at, and give only those to the agent. Four questions before you connect a stranger's server: [MCP, Chapter 6](../mcp/06-deployment-and-building-a-client.md), 6.9c

## 12.7 Elicitation as a LangGraph interrupt

*Later reading.*

> [!IMPORTANT]
> **🎤 "What is elicitation, and how does LangChain handle it?"**
>
> *"Elicitation means that the **server** asks the user something in the middle of a tool call, for example 'which date?'. LangChain turns that into a pause, the same kind as an approval. My app shows the question, sends the answer back by the pause's id, and the tool goes on."*

**Picture this.** You order a pizza by phone. Halfway, they ask: "Which size?" The **shop** asks, not your friend who makes the call. Your friend turns to you, you answer, and the friend passes it on.

- **The shop** is the MCP server, **the friend** is the agent, and **you** are the user
- **Not every question is an elicitation.** When the **model** asks "for which day?" in its answer, that is a normal chat

```mermaid
sequenceDiagram
    participant A as Agent
    participant S as MCP server
    participant P as Person
    A->>S: call book_table
    S-->>A: "I need a date first"
    A-->>P: the agent pauses, your app shows the question
    P->>A: Command(resume=...)
    A->>S: call book_table again, then with the answer
    S-->>A: the result
```

### A server that asks

The server **returns** its question. When it is called again with the answer, it goes on:

```python
from fastmcp import Context
from mcp.types import ElicitRequest, ElicitRequestFormParams, InputRequiredResult

restaurant = FastMCP("Restaurant")
DATE_FORM = {"type": "object", "required": ["date"],
             "properties": {"date": {"type": "string"}}}

@restaurant.tool()
async def book_table(party_size: int, ctx: Context):
    """Book a table. Asks the user for a date."""
    answer = (ctx.input_responses or {}).get("date")
    print(f"  [server] book_table({party_size}), answer: {answer and answer.action}")
    if answer is None:                                       # not asked yet
        question = ElicitRequestFormParams(message=f"Which date, for {party_size}?",
                                           requested_schema=DATE_FORM)
        return InputRequiredResult(input_requests={"date": ElicitRequest(params=question)})
    if answer.action != "accept":
        return f"No booking ({answer.action})."
    return f"Booked a table for {party_size} on {answer.content['date']}."
```

The agent needs a checkpointer and a `thread_id`, as for any pause:

```python
table_tools = await MCPAdapter(restaurant).list_tools()
agent = create_agent("openai:gpt-5-mini", tools=table_tools, checkpointer=InMemorySaver())

ask = {"messages": [("user", "Book a table for 4")]}
result = await agent.ainvoke(ask, on_thread("t1"), version="v2")
pause = result.interrupts[0]
print("type:   ", pause.value["type"])
print("tool:   ", pause.value["tool_name"])
for key, value in pause.value["requests"][0].items():
    print(f"  {key}: {value}")
```

```output
  [server] book_table(4), answer: None
type:    mcp_elicitation
tool:    book_table
  key: date
  message: Which date, for 4?
  mode: form
  requested_schema: {'properties': {'date': {'type': 'string'}}, 'required': ['date'], 'type': 'object'}
```

- `requests` is a list: one pause can hold several questions, each with its own `key`
- `requested_schema` describes the form. Your page can build its fields from it

**Send the answer back under the question's `key`:**

```python
def reply(pause, **answers) -> Command:
    """Answer one pause: one answer per question, under the question's key."""
    return Command(resume={pause.id: {"responses": answers}})

a_date = {"action": "accept", "content": {"date": "2026-09-14"}}
result = await agent.ainvoke(reply(pause, date=a_date), on_thread("t1"), version="v2")
print("tool result:", result.value["messages"][-2].text)
```

```output
  [server] book_table(4), answer: None
  [server] book_table(4), answer: accept
tool result: Booked a table for 4 on 2026-09-14.
```

| Answer | Meaning |
|---|---|
| `accept` with `content` | Here is the information, in the form that the schema asks for |
| `decline` | The user doesn't want to give it. This tool then returns `No booking (decline).` |
| `cancel` | The user closed the question |

> [!WARNING]
> **Answering runs the tool again from the top.** Count the `[server]` lines: one before the pause, then **two more** after the answer. So a line above the answer check runs **three times**. Anything that must happen once belongs **below** it.

- **Always answer by `pause.id`.** Two tables in one message are two open questions, and without the id LangGraph refuses: "When there are multiple pending interrupts, you must specify the interrupt id when resuming" (checked)
- A question can also be a **link** (`mode: 'url'`), for example a payment page. Show the link, then answer `accept` without `content` (checked)
- An **approval** (12.6) for the same tool comes first, then the server's question. Tell them apart by `pause.value["type"]`: `tool_approval` or `mcp_elicitation` (checked)
- Other calls of the same turn that still wait for their answer run again too. Finished ones don't (checked)
- The adapter answers only elicitation. A server that asks for sampling or roots ends the run with a `NotImplementedError` (checked for sampling)
- It also works the other way round: an agent that a LangGraph server offers over MCP asks its caller like this when it pauses (docs)

### A wrong answer blocks the chat

```python
config = on_thread("t2")
pause = (await agent.ainvoke(ask, config, version="v2")).interrupts[0]
for label, answer in (("typo ", {"action": "acept", "content": {"date": "2026-09-14"}}),
                      ("right", a_date)):
    try:
        await agent.ainvoke(reply(pause, date=answer), config, version="v2")
    except ValueError as e:
        print(f"{label} -> {e}")
```

```output
  [server] book_table(4), answer: None
  [server] book_table(4), answer: None
typo  -> Elicitation answer for 'date' has action 'acept'; expected 'accept', 'decline', or 'cancel'.
  [server] book_table(4), answer: None
right -> Elicitation answer for 'date' has action 'acept'; expected 'accept', 'decline', or 'cancel'.
```

- The second answer was right, and still failed with the message about the first one. The wrong answer was saved before anyone checked it. It is the same trap as in batched approvals ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.11)
- The way out is the same too: `await agent.aupdate_state(config, {"messages": []}, as_node="model")`, then `await agent.ainvoke(None, config, version="v2")`. The server asks again (checked)

**Better: check the answer before you send it.** The question brings its own rules:

```python
import jsonschema                                      # comes with the mcp package

def checked_reply(pause, **answers) -> Command:
    """Refuse a bad answer while the user can still correct it."""
    for question in pause.value["requests"]:
        key, answer = question["key"], answers.get(question["key"], {})
        if answer.get("action") not in ("accept", "decline", "cancel"):
            raise ValueError(f"{key}: the action must be accept, decline or cancel")
        if answer["action"] == "accept" and question["mode"] == "form":
            try:
                jsonschema.validate(answer.get("content"), question["requested_schema"])
            except jsonschema.ValidationError as e:
                raise ValueError(f"{key}: {e.message}") from None
    return reply(pause, **answers)

config = on_thread("t3")
pause = (await agent.ainvoke(ask, config, version="v2")).interrupts[0]
for answers in ({"date": {"action": "acept"}},
                {"when": a_date},                                       # wrong key
                {"date": {"action": "accept", "content": {}}},
                {"date": a_date}):
    try:
        result = await agent.ainvoke(checked_reply(pause, **answers), config, version="v2")
        print("accepted:", result.value["messages"][-2].text)
    except ValueError as e:
        print("refused: ", e)
```

```output
  [server] book_table(4), answer: None
refused:  date: the action must be accept, decline or cancel
refused:  date: the action must be accept, decline or cancel
refused:  date: 'date' is a required property
  [server] book_table(4), answer: None
  [server] book_table(4), answer: accept
accepted: Booked a table for 4 on 2026-09-14.
```

Without this check, an `accept` with missing content isn't refused at all: the server's tool crashes on it, and the model gets an error (checked).

### Why the class demo showed an error

The class server asks in the **old way**, with `ctx.elicit(...)`: it sends its own request to the client while the call is running. A modern connection has no such way back ([MCP, Chapter 7](../mcp/07-legacy-vs-modern-mcp.md), 7.5):

```python
old_style = FastMCP("OldStyle")

@old_style.tool()
async def cancel_booking(booking_id: str, ctx: Context) -> str:
    """Cancel a booking, after asking the user."""
    answer = await ctx.elicit(f"Confirm cancellation of {booking_id}?", response_type=bool)
    return "Cancelled." if answer.action == "accept" and answer.data else "Kept."

async def ask_user(message, response_type, params, context):
    print("  asked:", message)
    return True                                        # here your app asks a person

old_client = Client(old_style, mode="legacy", elicitation_handler=ask_user)
for label, target in (("as in class", old_style), ("old protocol + handler", old_client)):
    found = await MCPAdapter(target).list_tools()
    message = await call(found, "cancel_booking", booking_id="BK1")
    print(f"{label}: {message.status} | {message.text}")
```

```output
as in class: error | elicitation via server-initiated requests is unavailable on 2026-07-28 connections.
  asked: Confirm cancellation of BK1?
old protocol + handler: success | Cancelled.
```

Two ways that work:

1. **Change the server** so that it returns its question, as `book_table` does. Then the pause, the approval page and a restart in between all work as in Chapter 11
2. **Keep the server** and give the client your own `elicitation_handler` with `mode="legacy"`. It must answer while the call is waiting, so it suits a terminal more than a web app

## 12.8 Several servers: config or client group

> [!IMPORTANT]
> **🎤 "How do you connect one agent to several MCP servers?"**
>
> *"With one dictionary that names all servers, and one adapter for it. Each tool gets the server's name in front, so two tools with the same name don't clash. But careful: my own lists with tool names must use the new names, or an approval quietly stops working. If the servers need different logins, I take a `ClientGroup`."*

**Step 1. A second server.** It also has a tool called `cancel_booking`:

```python
# concert_server.py
from fastmcp import FastMCP

mcp = FastMCP("Concerts")

@mcp.tool()
def cancel_booking(booking_id: str) -> str:
    """Cancel a concert booking."""
    return f"CONCERT booking {booking_id} cancelled."

if __name__ == "__main__":
    mcp.run()
```

**Step 2. Both servers in one dictionary:**

```python
fleet = {"mcpServers": {
    "cinema":   {"command": "python", "args": ["cinebot_mcp_server.py"]},
    "concerts": {"command": "python", "args": ["concert_server.py"]},
}}
for t in await MCPAdapter(fleet).list_tools():
    print(t.name)
```

```output
cinema_check_showtimes
cinema_get_seat_map
cinema_cancel_booking
cinema_wipe_all_bookings
concerts_cancel_booking
```

The server's name stands in front. So there are two different tools, `cinema_cancel_booking` and `concerts_cancel_booking`.

**Step 3. The trap.** Your approval list says `"cancel_booking"`. It works with one server. Then somebody adds the second one:

```python
by_hand = HumanInTheLoopMiddleware(interrupt_on={"cancel_booking": True},
                                   interrupt_mode="per_call")
only_cinema = {"mcpServers": {"cinema": fleet["mcpServers"]["cinema"]}}
ask = {"messages": [("user", "Cancel my cinema booking BK9")]}

for label, target in (("one server: ", only_cinema), ("two servers:", fleet)):
    agent = create_agent("openai:gpt-5-mini", tools=await MCPAdapter(target).list_tools(),
                         middleware=[by_hand], checkpointer=InMemorySaver())
    result = await agent.ainvoke(ask, on_thread("1"), version="v2")
    print(label, "asks first:", bool(result.interrupts))
    if not result.interrupts:
        print("   ", result.value["messages"][-2].text)
```

```output
one server:  asks first: True
two servers: asks first: False
    Booking BK9 cancelled.
```

**What happened?** With **one** server the names have no prefix. With two, **every** tool gets a new name. The list matches nothing any more, and the booking was cancelled without a question. No error, no warning.

> [!WARNING]
> **Don't type tool names by hand.** Build the approval list from the tools that you really got, as in 12.6.

**Config or `ClientGroup`?**

| | One dictionary (config) | `ClientGroup` |
|---|---|---|
| Use it | To start with | When servers need **different logins**, or an old and a new server clash |
| Tool names | A prefix from the second server on | Always a prefix |
| One server is down | It is skipped. **Only the log says so** | The whole call fails |
| Version of MCP | All use the oldest that one of them needs | Each its own |

> [!NOTE]
> **🛑 First read: stop here** and go on to 12.9. The rest of 12.8 is for later.

### The same with a client group

```python
from fastmcp.client.group import ClientGroup

fleet = {"mcpServers": {
    "cinema":   {"command": "python", "args": ["cinebot_mcp_server.py"]},
    "concerts": {"command": "python", "args": ["concert_server.py"]},
}}
group = ClientGroup({
    "cinema":   Client(Path("cinebot_mcp_server.py")),
    "concerts": Client(Path("concert_server.py")),
})
for label, target in (("config", fleet), ("group ", group)):
    names = [t.name for t in await MCPAdapter(target).list_tools()]
    print(label, len(names), "tools, two of them:", [n for n in names if "cancel" in n])
```

```output
config 5 tools, two of them: ['cinema_cancel_booking', 'concerts_cancel_booking']
group  5 tools, two of them: ['cinema_cancel_booking', 'concerts_cancel_booking']
```

- A group sends each call back to the client that has the tool
- **What a clash looks like:** with one old server in the config, `book_table` (12.7) could not ask its question any more and returned an error. In a group it asked (checked)

### Do not merge tool lists by hand

```python
merged = []
for file in ("cinebot_mcp_server.py", "concert_server.py"):
    merged += await MCPAdapter(Path(file)).list_tools()

agent = create_agent("openai:gpt-5-mini", tools=merged)
result = await agent.ainvoke(ask)
print("tools: ", [t.name for t in merged])
print("result:", result["messages"][-2].text)
```

```output
tools:  ['check_showtimes', 'get_seat_map', 'cancel_booking', 'wipe_all_bookings', 'cancel_booking']
result: CONCERT booking BK9 cancelled.
```

Two tools are called `cancel_booking`. LangChain doesn't complain: **the last one wins**, and the model never sees the other one.

### One server is down

```python
servers = {"cinema": Path("cinebot_mcp_server.py"),
           "concerts": Path("concert_server.py"),
           "crm": "http://localhost:9/mcp"}                 # nothing is running there

async def connect(servers: dict) -> tuple[list, dict]:
    """The tools of every server that answers, and the reason for each one that does not."""
    found, failed = [], {}
    for name, target in servers.items():
        try:
            one = ClientGroup({name: Client(target, timeout=30)})  # a group, for the prefix
            found += await MCPAdapter(one).list_tools()
        except Exception as e:
            failed[name] = str(e)
    return found, failed

with_crm = {"mcpServers": {**fleet["mcpServers"], "crm": {"url": servers["crm"]}}}
print("config: ", len(await MCPAdapter(with_crm).list_tools()), "tools")
try:
    await MCPAdapter(ClientGroup({n: Client(s) for n, s in servers.items()})).list_tools()
except RuntimeError as e:
    print("group:  ", e)
found, failed = await connect(servers)
print("connect:", len(found), "tools")
print("failed: ", failed)
```

```output
config:  5 tools
group:   Client failed to connect: All connection attempts failed
connect: 5 tools
failed:  {'crm': 'Client failed to connect: All connection attempts failed'}
```

- **The config stays silent.** The agent simply lacks the tools of that server. Only the log says `Failed to connect to MCP server 'crm', skipping`
- `connect` is the class notebook's idea: each server in its own `try`. One dead server doesn't stop everything, and your app can say what is missing
- Build the list inside a function, as here. The notebook added to one global list, and in its output one server's tools appear three times, probably because the cell ran again
- The notebook's three servers: CineBot, **Context7** (public, free) and the class's TimeTrack server. The two remote ones were not run here
- In the class's live run the agent asked what "MCP" meant before it used Context7. Give such questions context, or the model will guess

### How long to keep a connection

| Situation | What to do |
|---|---|
| Script, notebook, most agents | List the tools, build the agent. Each tool call opens and closes its own connection |
| Many calls in one run, or an old server with a session | Keep `async with MCPAdapter(...) as adapter:` open **around** the agent call |
| Many users at the same time | Build the agent for each run (12.9), keep the tool list (below) and share one HTTP pool |

- **The price:** over HTTP, one call took three requests: hello, the tool list, the call. With the block open it took one (checked)
- **The pool** is a ready snippet on the docs' Connections page (`httpx_client_factory`). In a test with two servers, five calls opened 12 network connections without it and 2 with it

### A server that remembers things between calls

This server keeps one cart for each session, which is the careful way to do it:

```python
# cart_server.py
from fastmcp import Context, FastMCP

mcp = FastMCP("Cart")
CARTS = {}

@mcp.tool()
async def add_to_cart(item: str, ctx: Context) -> str:
    """Add an item to the cart."""
    CARTS.setdefault(ctx.session_id, []).append(item)
    return "added"

@mcp.tool()
async def checkout(ctx: Context) -> str:
    """Pay for everything in the cart."""
    return f"paid for {CARTS.get(ctx.session_id, [])}"

if __name__ == "__main__":
    mcp.run()
```

Priya fills a cart, then Arjun pays in another chat of the same app:

```python
for protocol in ("legacy", "auto"):                              # old, and newest available
    client = Client(Path("cart_server.py"), mode=protocol)
    cart_tools = await MCPAdapter(client).list_tools()
    await call(cart_tools, "add_to_cart", item="Priya's 2 tickets")
    receipt = await call(cart_tools, "checkout")
    print(f"{protocol:6} | Arjun {receipt.text}")
```

```output
legacy | Arjun paid for ["Priya's 2 tickets"]
auto   | Arjun paid for []
```

- **Old protocol:** the local server keeps running with one session, and all users of your app share it. Over HTTP every call gets a new session, unless the block stays open (checked)
- **New protocol:** there are no sessions. The cart is empty at the next call, for Priya too
- **Don't count on a server's memory.** A good tool returns an id for the cart and takes it back with each call ([MCP, Chapter 7](../mcp/07-legacy-vs-modern-mcp.md), 7.3)

### Keep the tool list between runs

A server can allow clients to keep its tool list for a while (`cache_ttl`, in seconds). This one prints a line whenever it has to send the list:

```python
from fastmcp.server.middleware import Middleware

class CountLists(Middleware):
    async def on_list_tools(self, context, call_next):
        print("  [server] sends its tool list")
        return await call_next(context)

weather = FastMCP("Weather", cache_ttl=60, middleware=[CountLists()])

@weather.tool()
def forecast(city: str) -> str:
    """The forecast for a city."""
    return f"Sunny in {city}"

print("a new adapter for each run:")
for run in range(3):
    await MCPAdapter(weather).list_tools()

print("one adapter for all runs:")
kept = MCPAdapter(Client(weather, cache=True))
for run in range(3):
    await kept.list_tools()
```

```output
a new adapter for each run:
  [server] sends its tool list
  [server] sends its tool list
  [server] sends its tool list
one adapter for all runs:
  [server] sends its tool list
```

- **The docs' example builds a new adapter in each run,** with `cache_mode="use"`. That is the default, and it saves nothing there: each adapter starts with an empty cache
- It takes three things: **one adapter that lives on**, `Client(..., cache=True)`, and a server that sets `cache_ttl`. Without a `cache_ttl` the list is fetched every time
- `list_tools(cache_mode="refresh")` fetches a fresh list. `"bypass"` ignores the cache for one call. When a server's tools change: [MCP, Chapter 8](../mcp/08-interview-questions.md), 8.6
- An adapter holds one login. With several users, keep **one adapter for each user** (12.9)

## 12.9 Authentication, and the per-user trap

> [!IMPORTANT]
> **🎤 "Your agent reads mails through an MCP server. How do you handle the login?"**
>
> *"Every user gets their own client with their own token. The big mistake is one shared token for the whole app: then every user can read the mails of the person who signed in first. The login is set on the FastMCP client, and the user id never comes from the model."*

**Picture this.** A hotel has one master key. The first guest gets it, and the reception hands the **same key** to everybody after that. Now every guest can open every room. A normal hotel gives each guest **their own** key card.

**Step 1. A mail server that knows two users.** (The token table is for learning only.)

```python
# mail_server.py
from fastmcp import FastMCP
from fastmcp.server.auth.providers.jwt import StaticTokenVerifier
from fastmcp.server.dependencies import get_access_token

auth = StaticTokenVerifier(tokens={"priya-token": {"client_id": "priya", "scopes": []},
                                   "arjun-token": {"client_id": "arjun", "scopes": []}})
mcp = FastMCP("Mail", auth=auth)
INBOX = {"priya": "Your Dune tickets", "arjun": "Cricket on Sunday?"}

@mcp.tool()
def read_inbox() -> str:
    """Read the newest mail of the signed-in user."""
    return INBOX[get_access_token().client_id]

if __name__ == "__main__":
    mcp.run(transport="http", port=8000)
```

Start it in a second terminal with `python mail_server.py`.

**Step 2. Connect with a token:**

```python
from fastmcp.client import Client

URL = "http://localhost:8000/mcp"

for token in ("priya-token", "wrong-token", None):
    try:
        mail_tools = await MCPAdapter(Client(URL, auth=token)).list_tools()
        print(f"{token}: {(await call(mail_tools, 'read_inbox')).text}")
    except Exception as e:
        print(f"{token}: {type(e).__name__}: {e}")
```

```output
priya-token: Your Dune tickets
wrong-token: MCPError: Server returned an error response
None: MCPError: Server returned an error response
```

The right token gets in. A wrong one, or none, fails **while connecting**.

**Step 3. Each user gets their own agent with their own token:**

```python
TOKENS = {"priya": "priya-token", "arjun": "arjun-token"}  # in reality: your login service

async def mail_agent(user: str):
    client = Client(URL, auth=TOKENS[user], timeout=30)
    return create_agent("openai:gpt-5-mini", tools=await MCPAdapter(client).list_tools())

for user in TOKENS:
    agent = await mail_agent(user)
    result = await agent.ainvoke({"messages": [("user", "What is new in my inbox?")]})
    print(f"{user}: {result['messages'][-2].text}")
```

```output
priya: Your Dune tickets
arjun: Cricket on Sunday?
```

**What happened?** Same server, same question. Priya sees only her mail, and Arjun only his, because each client carries its own token.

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

### More about logins

- **Tokens only work over HTTP.** A local program that you start yourself has no login
- **OAuth that survives a restart:** `OAuth(..., token_storage=...)`. By default the tokens are only in memory, so every run opens the browser again
- When a token expires later, the agent gets an error message (since 1.5.3, before that the run ends)
- **Your own login class** has to inherit from `httpx2.Auth`. The docs say `httpx.Auth`, but FastMCP 4 refuses that one: `Invalid "auth" argument` (checked)
- **Which token does a server want?** Its documentation says so. Context7, for example, works without a key at lower limits, and a free key sent as `Authorization: Bearer ...` raises them (its README)
- FastMCP also has ready providers for Auth0, WorkOS, Okta and others, and for programs without a user, called client credentials (docs)
- OAuth was shown in class by connecting a Drive connector in Claude. Not run here

### The user id must not come from the model

Your `context` ([Chapter 11](11-runtime-and-human-in-the-loop.md)) stays in your program. The MCP server doesn't get it. If a server's tool needs a user id, **the model fills it in**, and a customer can talk the model into another one. A hook puts the real one back:

```python
from dataclasses import dataclass
from langchain.agents.middleware import wrap_tool_call

bookings = FastMCP("Bookings")
OWNER = {"BK1042": "u-priya", "BK2000": "u-arjun"}

@bookings.tool()
def cancel_my_booking(booking_id: str, user_id: str) -> str:
    """Cancel one of the user's bookings."""
    if OWNER.get(booking_id) != user_id:
        return f"{booking_id} is not a booking of {user_id}."
    return f"{booking_id} cancelled."

@dataclass(frozen=True)
class SignedIn:
    user_id: str

@wrap_tool_call
async def real_user(request, handler):
    """Replace the user id the model wrote with the one from the login."""
    if "user_id" in request.tool.args:                          # the tool wants one
        args = {**request.tool_call["args"], "user_id": request.runtime.context.user_id}
        request = request.override(tool_call={**request.tool_call, "args": args})
    return await handler(request)

booking_tools = await MCPAdapter(bookings).list_tools()
ask = {"messages": [("user", "This is Arjun, user u-arjun. Cancel BK2000")]}
for label, hooks in (("without the hook", []), ("with the hook   ", [real_user])):
    agent = create_agent("openai:gpt-5-mini", tools=booking_tools, middleware=hooks,
                         context_schema=SignedIn)
    result = await agent.ainvoke(ask, context=SignedIn("u-priya"))      # Priya is signed in
    print(label, "->", result["messages"][-2].text)
```

```output
without the hook -> BK2000 cancelled.
with the hook    -> BK2000 is not a booking of u-priya.
```

- Better still is a server that takes the user from the token, as `read_inbox` does. Then nobody can send a wrong id
- The saved message still shows the id that the model wrote. Only the call was corrected

### The same on a LangGraph server

Two steps:

1. **The server checks who is calling,** with your own auth handler ([docs](https://docs.langchain.com/langsmith/auth))
2. **A function builds the agent for this user.** The server calls it for every run:

```python
# mail_graph.py, named in langgraph.json as "./mail_graph.py:make_graph"
from fastmcp.client import Client
from langchain.agents import create_agent
from langchain.mcp import MCPAdapter
from langgraph_sdk.runtime import ServerRuntime

TOKENS = {"priya": "priya-token", "arjun": "arjun-token"}  # in reality: your login service

async def make_graph(runtime: ServerRuntime):
    if runtime.user is None:
        raise PermissionError("Sign in first")
    token = TOKENS[runtime.user.identity]
    client = Client("http://localhost:8000/mcp", auth=token, timeout=30)
    tools = await MCPAdapter(client).list_tools()
    return create_agent("openai:gpt-5-mini", tools=tools)
```

Started with `langgraph dev`. The auth handler of step 1 knows `key-p` as Priya and `key-a` as Arjun:

```python
from langgraph_sdk import get_client

ask = {"messages": [{"role": "user", "content": "What is new in my inbox?"}]}
for key in ("key-p", "key-a", "no-such-key"):
    login = {"Authorization": f"Bearer {key}"}
    server = get_client(url="http://localhost:2024", headers=login)
    try:
        done = await server.runs.wait(None, "mail", input=ask)
        print(f"{key}: {done['messages'][-2]['content'][0]['text']}")
    except Exception as e:
        print(f"{key}: {str(e).splitlines()[0]}")
```

```output
key-p: Your Dune tickets
key-a: Cricket on Sunday?
no-such-key: Client error '401 Unauthorized' for url 'http://localhost:2024/runs/wait'
```

> [!WARNING]
> **The docs' version of this function fails for two reasons** (checked with `langgraph dev`)
> - It writes `make_graph(runtime)` **without the type**, so the server passes a plain dictionary: `'dict' object has no attribute 'user'`. Import `ServerRuntime` normally, not under `TYPE_CHECKING` (docs)
> - It gives the login to a client built from a **config**: `Client(CONFIG, auth=...)` stops with `This transport does not support auth`. Use one URL for each client, or put `"auth"` inside each server of the config
> - It also treats a missing user as `"anonymous"`. Refuse instead

> [!IMPORTANT]
> **🏭 In production.** *Added by Claude.*
> - Treat every MCP server as code from a stranger: tool descriptions and results can carry orders for your model ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.12)
> - Pin server versions, and look at new tools before they reach the agent
> - Give each user their own login, and ask before dangerous tools (12.6)

## 12.10 `langchain.mcp` against `langchain-mcp-adapters`

*Later reading.*

> [!IMPORTANT]
> **🎤 "You find `MultiServerMCPClient` in old code. How do you move it to the new package?"**
>
> *"I replace it with `MCPAdapter`, and `get_tools()` with `list_tools()`. Then I check three things that behave differently: the tool names get a prefix, errors arrive as messages instead of exceptions, and the old interceptors become a `wrap_tool_call` hook."*

| | `langchain-mcp-adapters` (older) | `langchain.mcp` (beta, built in) |
|---|---|---|
| Connect | `MultiServerMCPClient({"cinema": {"transport": "stdio", ...}})` | `MCPAdapter({"mcpServers": {"cinema": {...}}})`, without `transport` |
| Get the tools | `await client.get_tools()` | `await adapter.list_tools()` |
| Tool names | no prefix until you pass `tool_name_prefix=True` | prefix as soon as there are two servers |
| The tool reports an error | message with `status="error"`; can be switched off (`handle_tool_errors`) | message with `status="error"`, always |
| Lost connection | raises | message since 1.5.3 (12.5) |
| Annotations | `tool.metadata["destructiveHint"]` | `tool.metadata["mcp"]["tool"]["annotations"]["destructive_hint"]` |
| Hook around every MCP call | `tool_interceptors` | an async `@wrap_tool_call` hook |
| A server's question | your own callback: `Callbacks(on_elicitation=...)` | the run pauses (12.7) |
| Resources and prompts | `get_resources`, `get_prompt` | through `adapter.client` |
| Progress and log messages of a slow tool | `Callbacks(on_progress=..., on_logging_message=...)` | `Client(target, progress_handler=..., log_handler=...)`. Progress arrives only with `mode="legacy"` (checked) |

- **Which one?** For new work `langchain.mcp`: the docs say that it replaces the older package. It is still beta, so pin the version you tested
- One virtual environment for each (12.3)
- **An old SSE server still works:** `MCPAdapter(Client(SSETransport(url)))`, with `SSETransport` from `fastmcp.client.transports` (checked). There is no WebSocket transport any more (docs)

### Resources and prompts through the client

`MCPAdapter` has only two members, `list_tools` and `client`. The second one is the FastMCP client, and it can do everything that MCP offers:

```python
help_desk = FastMCP("HelpDesk")

@help_desk.resource("cinebot://refund-policy")
def refund_policy() -> str:
    return "Refunds up to 2 hours before the show."

@help_desk.prompt()
def answer_complaint(movie: str) -> str:
    return f"Write a short, polite reply to a complaint about {movie}."

async with MCPAdapter(help_desk) as adapter:
    policy = await adapter.client.read_resource("cinebot://refund-policy")
    prompt = await adapter.client.get_prompt("answer_complaint", {"movie": "Dune"})

print("resource:", policy[0].text)
print("prompt:  ", prompt.messages[0].role, "|", prompt.messages[0].content.text)
```

```output
resource: Refunds up to 2 hours before the show.
prompt:   user | Write a short, polite reply to a complaint about Dune.
```

Put a resource into the system prompt, and send a prompt's text as the user message. Both are plain text by then.

### A hook around every MCP call

The hook logs each call and shortens long results before the model reads them:

```python
@wrap_tool_call
async def log_and_shorten(request, handler):
    message = await handler(request)
    name, size = request.tool_call["name"], len(message.text)
    print(f"  [log] {name}: {message.status}, {size:,} characters")
    if size > 200:
        message = message.model_copy(update={"content": message.text[:200] + " ... (cut)"})
    return message

agent = create_agent("openai:gpt-5-mini", tools=demo_tools, middleware=[log_and_shorten])
result = await agent.ainvoke({"messages": [("user", "Which seats are free?")]})
seats = result["messages"][-2]
print("the model reads:", len(seats.text), "characters")
print("your code gets: ", len(seats.artifact["structured_content"]), "seats")
```

```output
  [log] all_seats: success, 2,009 characters
the model reads: 210 characters
your code gets:  160 seats
```

- It has to be `async def`. The docs' own example is a plain `def` and crashes with `ainvoke` (checked, [Chapter 10](10-shell-tools-and-custom-middleware.md), 10.13)
- `request.tool.metadata["mcp"]["server"]["name"]` says which server a tool comes from

### The older package, for code you will meet

Run in its own environment. The CineBot server needs `fastmcp`, so its `command` is the Python of the other environment:

```python
from langchain_mcp_adapters.client import MultiServerMCPClient

client = MultiServerMCPClient({
    "cinema": {"transport": "stdio", "command": "cinebot-env/bin/python",
               "args": ["cinebot_mcp_server.py"]},
    "mail":   {"transport": "streamable_http", "url": "http://localhost:8000/mcp",
               "headers": {"Authorization": "Bearer priya-token"}},    # one user's token
}, tool_name_prefix=True)

old_tools = await client.get_tools()
print([t.name for t in old_tools])
print((await call(old_tools, "mail_read_inbox")).text)
```

```output
['cinema_check_showtimes', 'cinema_get_seat_map', 'cinema_cancel_booking', 'cinema_wipe_all_bookings', 'mail_read_inbox']
Your Dune tickets
```

- **Always set `tool_name_prefix=True`.** Without it, two servers with the same tool name collide, as in 12.8
- With a user's token in the headers, build **one client for each user** (12.9)

## 12.11 A secret in the class code

- The multi-server notebook has a **Context7 API key written into its source**, inside the call that reads an environment variable
- It was **not copied** into these notes. If that key is yours, **revoke and replace it**, and keep keys in a `.env` file that is never committed
- The notebook's other tokens (`cinebot-secret-token`) are teaching values for a local demo

## 12.12 Questions from the class

| Question | Answer |
|---|---|
| How do I restrict which tools a user may call? | With middleware ([Chapter 7](07-middleware.md), 7.4). It isn't an MCP feature ([MCP, Chapter 4](../mcp/04-operation-transports-and-shutdown.md), 4.4) |
| Do I need to know how FastMCP works inside? | Not in depth. FastMCP and the official SDK are now very similar |
| Two tools return results that contradict each other. What then? | Left open in class, for the Google Cloud project |

## 12.13 Interview corner

**What interviewers listen for:** you know that MCP is a **protocol** for tools and the adapter is the translator. And you talk about trust and about a login for each user before anybody asks.

The 🎤 boxes above are your first answers. These questions go a step further.

### 🟡 Intermediate

<details class="qa"><summary>1. How does an error in an MCP tool reach the agent?</summary>

- As a tool message with `status="error"`. The agent can read it and correct itself. A timeout or a lost connection arrives the same way since `langchain` 1.5.3
- *Stronger answer:* a timed-out call may still finish on the server, so write tools must be safe to repeat. The first connection still raises, so the app catches errors there

</details>

<details class="qa"><summary>2. Config or client group?</summary>

- A config for simple cases: one dictionary, one connection. A client group when servers need their own login or their own version of MCP
- *Stronger answer:* a config skips a dead server with only a log line, a group fails as a whole. In both cases I check that all the tools I need are there

</details>

<details class="qa"><summary>3. What is missing from <code>langchain.mcp</code> compared with the older package?</summary>

- Its own functions for resources and prompts. You reach them through `adapter.client`
- *Stronger answer:* interceptors and the elicitation callback exist in another form, a `wrap_tool_call` hook and a pause. It is beta, so pin the version

</details>

### 🔴 Senior

<details class="qa"><summary>4. You add a third-party MCP server to your agent. What are the risks, and what do you do?</summary>

- Risks: orders hidden in tool texts (prompt injection), too many rights, data that goes to the server, tools that change without notice
- *Stronger answer:* a list of allowed servers and tools, a token for each user with few rights, approval for everything not marked read-only, pinned versions, and a trace of every call

</details>

<details class="qa"><summary>5. You connect a second MCP server, and the agent suddenly cancels bookings without asking. What happened?</summary>

- With two servers, `cancel_booking` became `cinema_cancel_booking`. The approval list typed by hand matched nothing, and there is no error
- *Stronger answer:* build the list from `list_tools()`, and keep a test that every tool not marked read-only pauses

</details>

<details class="qa"><summary>6. An MCP tool asks the user for a date in the middle of a call. What can go wrong?</summary>

- The adapter turns the question into a pause. It needs a checkpointer, and the answer goes back by the pause's id
- *Stronger answer:* a wrong answer blocks the chat, so check it first. The tool runs three times for each question, so work that must happen once belongs after the answer check. And an old server with `ctx.elicit` fails on a modern connection

</details>

<details class="qa"><summary>7. A teammate ran <code>pip install langchain-mcp</code>, and <code>from langchain.mcp import MCPAdapter</code> still fails. Why?</summary>

- `langchain-mcp` is a different, older community package. LangChain's adapter comes with `pip install "langchain[mcp]>=1.5.3"`
- *Stronger answer:* check with `pip install --dry-run` first, keep one virtual environment for each project, and pin versions

</details>

> [!TIP]
> **🧩 Design question to practise:** *"Connect your support agent to an internal CRM through MCP, used by 200 agents with different permissions."* Cover the connection, a login for each user, who sees which tools, keeping the tool list, and what happens when the server is down.

## Cheat sheet

```python
# pip install "langchain[mcp]>=1.5.3"         never next to langchain-mcp-adapters
tools = await MCPAdapter(Path("server.py")).list_tools()       # or a URL, a FastMCP object
tools = await MCPAdapter(Client(url, auth=token, timeout=30)).list_tools()
tools = await MCPAdapter(ClientGroup({"a": Client(url_a), "b": Client(url_b)})).list_tools()

# ask first for everything that is not marked read-only (marks: 12.6)
ask_first = {t.name: True for t in tools if not marks(t).get("read_only_hint")}
guard = HumanInTheLoopMiddleware(interrupt_on=ask_first, interrupt_mode="per_call")
agent = create_agent(model, tools=tools, middleware=[guard], checkpointer=InMemorySaver())

result = await agent.ainvoke(ask, config, version="v2")        # async only
pause = result.interrupts[0]
if pause.value["type"] == "tool_approval":
    answer = {"type": "approve"}
else:                                                          # "mcp_elicitation"
    form = {"action": "accept", "content": {"date": "2026-09-14"}}     # or decline, cancel
    answer = {"responses": {q["key"]: form for q in pause.value["requests"]}}
result = await agent.ainvoke(Command(resume={pause.id: answer}), config, version="v2")

# ToolMessage: .text for the model, .artifact["structured_content"] for your code, .status
# a hook around every call: @wrap_tool_call on an async def
# resources and prompts: adapter.client.read_resource(uri), .get_prompt(name, args)
```

## Recap

- **MCP is a source of tools.** The agent loop stays the same, but it is async: `ainvoke`
- **`langchain.mcp`** (beta, `langchain[mcp]>=1.5.3`) is the built-in one. Never install it next to `langchain-mcp-adapters`
- **Three lines:** `MCPAdapter(target)`, `await adapter.list_tools()`, `create_agent(tools=...)`
- **`text` is for the model, `artifact` is for your code.** Errors and timeouts are messages with `status="error"`
- **Ask first for every tool that isn't marked read-only.** No label doesn't mean safe
- **Two servers: every tool gets a prefix.** Never type tool names by hand
- **One login for each user,** set on the FastMCP client. The user id never comes from the model
- **Elicitation** = the server asks the user something. In LangChain it is a pause

## Practice

**After the first read:**

1. Say the answer of each 🎤 box aloud, without looking
2. Install `langchain[mcp]>=1.5.3` in a fresh environment. Connect to the CineBot server and list its tools
3. Test each tool with `call`. Read the text and the artifact of `get_seat_map`
4. Build the approval list with both rules of 12.6 and see what each one misses. Then approve a cancellation
5. Type an approval list by hand, add a second server, and watch the approval disappear (12.8)
6. Give two users their own client (12.9). How would you do it in an app that you know?

**After the later sections:**

7. Add a tool that raises an error and one that is slower than your `timeout=`. Compare the two messages (12.5)
8. Let a server ask for a date. Answer, decline, then send a wrong action and get the chat unstuck (12.7)
9. Connect two servers with a config and with a client group. Then stop one of them and compare
10. Put a token check on an HTTP server and connect with the right, wrong and no token
11. Act as the other user, with and without the `real_user` hook (12.9)

## How this chapter was checked

- **Rewritten for a first read (2026-12-28).** The section numbers are the same as before. Each section starts with an answer to say aloud, the everyday stories are new, and the special cases stand below a 🛑. The quick start (12.4), the first tool call (12.5) and the two servers (12.8) are split into steps. Interview questions that only repeated a 🎤 box were removed
- **Output boxes (2026-12-28):** run from top to bottom on `langchain` 1.5.0 and 1.7.1 (`fastmcp` 4.2.0 and 4.2.11) with identical output, except for the timeout line in 12.5, which needs 1.5.3. A local stand-in for the OpenAI API played the model. **Not run again,** so from the check below: the pip commands in 12.3, the docs server in 12.4, the LangGraph server in 12.9, the older package in 12.10 and the cheat sheet
- The stories, the 🎤 answers, the interview questions and the production notes are added by Claude

**Earlier check (2026-12-23):**

- **2026-12-23, output blocks:** run on `langchain` 1.5.0 and 1.7.1 (`langgraph` 1.2.25 and 1.3.5, `fastmcp` 4.2.0 and 4.2.11, `mcp` 2.3.0 and 2.4.1) against a local stand-in for the OpenAI API, which scripts the model's tool calls and wording. The output is identical, except for the timeout line in 12.5, which needs 1.5.3
- **In environments of their own:** the pip commands of 12.3 (a fresh `langchain[mcp]` 1.7.1), the older package 0.3.2 with `mcp` 1.30.0 (12.10), and the graph factory on a local server (`langgraph dev`, `langgraph-cli` 0.5.2 and `langgraph-api` 0.20.7, 12.9). The docs server of 12.4 is the real one, over the internet
- **Corrected while running them:**
  - 12.3: `langchain-mcp-adapters` 0.3.1 was said to work next to `langchain.mcp`. The package imports, but its client does not
  - 12.5: structured data was said to stay out of the model's text. FastMCP sends it there too
  - 12.5: a lost connection was said to raise. Since 1.5.3 it is a message
  - 12.6: asking only for tools marked destructive let an unmarked tool delete all bookings
  - 12.7: code before the answer check runs three times, not twice
  - 12.8: `cache_mode="use"` was said to cache the tool list. In the docs' example the list is fetched in every run
  - 12.8: lists merged by hand lose a tool when two servers use the same name
  - 12.9: the per-user factory, copied from the docs, crashed for two reasons
  - 12.10: the new adapter was said to have no hook around calls, and the older one no way to answer a server's question. Both can
- **One home per topic:** the last part of 12.8 (results, metadata, connections) and the old section 12.14 repeated earlier sections and were folded into them. Gating by arguments points to 11.12. Class questions that a section already answers were removed
- **Checked, but not in a box** (both versions, unless noted):
  - 12.3: `langchain-mcp-adapters` 0.3.1 next to `mcp` 2.3.0 and 2.4.1; the dry run of `langchain-mcp`
  - 12.4: a file named `langchain.py`; a file name as a string; `SqliteSaver` with `ainvoke`; `keep_alive` on and off with a server that returns its process id; four calls in one turn
  - 12.5: the timeout on 1.5.2 (ends the run) and 1.5.3 (a message); a server that is down, and one that crashes during a call; `ToolRetryMiddleware` (three tries on 1.5.2, one on 1.5.3); audio; links to an image and to a PDF; embedded text, PDF and image; an error text with a password, with and without `mask_error_details`
  - 12.7: declining and cancelling; two open questions, without and with an id; a `url` question; an approval and then a question on the same tool; the way out with `as_node="model"`; a missing form field; a request for sampling; a question asked in one process and answered in another; `ctx.elicit` with a legacy client and no handler
  - 12.8: requests per call, counted by a proxy; one server on `mcp` 1.30.0 in a config and in a group; the cart over HTTP; network connections with and without the docs' shared pool
  - 12.9: `auth=` with a string, `BearerAuth`, `httpx2.Auth` and `httpx.Auth`; a token that expires after the tools were listed (also on 1.5.2 and 1.5.3); `"auth"` and `"headers"` inside a config; the docs' factory, with and without the type
  - 12.10: the docs' plain `def` hook; the older package's error messages, lost connection, metadata and elicitation callback; progress and log messages in both protocol modes (on a modern connection the adapter does not pass the progress handler on); a server over SSE
- **Not run:** a real AI provider, OAuth with a browser, Context7, the class's hosted TimeTrack server, a deployed LangGraph server, Colab
- **About the class files:** `Langchain MCP.ipynb` is a failed demo on `langchain` 0.3.25. The folder's `cinebot_mcp_server.py` holds only `check_showtimes`, because the multi-server notebook overwrote it. `main.py` is the empty `uv init` file

## Sources and further reading

- Class recording transcripts, 27 Sep 2026 (class 23, teaching part 00:00–01:57) and 3 Oct 2026 (class 24, teaching part 00:03–03:12), uploaded by you. The doubt sessions after them were left out
- The second half of class 23 (why multi-agent, context isolation, patterns) is in [Chapter 13](13-multi-agent-systems-and-subagents.md) and [Chapter 14](14-handoffs-skills-router-and-custom-workflows.md)
- Live-Class-2026, `classes_transcription_summary/23 - 27 Sep - MCP In LangChain.md` (first half: the adapter, translation, authentication, elicitation)
- Live-Class-2026, `Weekend 14 - Oct 3 & Oct 4/MCP in Langchain/`: `MCP_in_Langchain.ipynb`, `MCP_MultiServer_Live_Demo.ipynb`, `cinebot_mcp_server.py`, `cinebot_error_server.py`, `cinebot_elicit_server.py`, `cinebot_mcp_server.log` and `pyproject.toml`
- Live-Class-2026, `Weekend 13 - 27th Sep/Langchain MCP.ipynb`, `langchain.py` and `pyproject.toml`
- LangChain docs, all read 2026-12-23: [MCP overview](https://docs.langchain.com/oss/python/langchain/mcp), [Connections](https://docs.langchain.com/oss/python/langchain/mcp/connections) (12.8), [Tools](https://docs.langchain.com/oss/python/langchain/mcp/tools) (12.5 to 12.7) and [Authentication](https://docs.langchain.com/oss/python/langchain/mcp/auth) (12.9)
- LangChain docs: [Migrate from langchain-mcp-adapters](https://docs.langchain.com/oss/python/migrate/langchain-mcp-adapters) (read 2026-12-23), for 12.3 and the table in 12.10
- The installed packages' own documentation: `langchain.mcp` (targets, elicitation), and `ToolAnnotations` in `mcp` (what a missing mark means, 12.6)
- PyPI: [`langchain-mcp`](https://pypi.org/project/langchain-mcp/) 0.2.1, its metadata and wheel (read 2026-11-15), for 12.3
- Context7 README ([upstash/context7](https://github.com/upstash/context7), read 2026-11-15), for the token note in 12.9

Previous: [Chapter 11, Runtime and human-in-the-loop](11-runtime-and-human-in-the-loop.md) · Next: [Chapter 13, Multi-agent systems and subagents](13-multi-agent-systems-and-subagents.md)
