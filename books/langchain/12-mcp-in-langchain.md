# Chapter 12: MCP in LangChain

## 12.1 An agent just needs tools

- An agent has a **brain** (the model). It reads each tool's **name and description** and decides which to call
- For a long time those tools were functions written by hand
- **MCP changes where tools come from.** The agent connects to tools that others built and published
- Once connected, the agent uses an MCP server's tools **exactly like any other tool**. The agent loop does not change
- LangChain **uses** MCP servers. It does not create them: building one is in the [MCP book, Chapter 5](../mcp/05-building-mcp-servers.md)
- The only question: how does a LangChain agent, which speaks messages, tools and tool messages, connect to a server that speaks MCP?

## 12.2 The adapter: a translator on top of the FastMCP client

```mermaid
flowchart LR
    AG[LangChain agent] --> AD[MCPAdapter<br/>langchain.mcp]
    AD --> CL[FastMCP client]
    CL -->|stdio| S1[Local server<br/>script]
    CL -->|Streamable HTTP| S2[Remote server<br/>URL]
    CL -->|in memory| S3[In-process<br/>FastMCP]
```

- **The adapter** sits between the agent and any MCP server, local or remote
- It is built on the **FastMCP client** ([MCP, Chapter 6](../mcp/06-deployment-and-building-a-client.md)), which handles four jobs so LangChain does not:
  - **transport inference:** STDIO or HTTP
  - **protocol negotiation:** legacy or modern ([MCP, Chapter 7](../mcp/07-legacy-vs-modern-mcp.md)). It is the same handshake as for any other MCP client
  - **connection management**
  - **authentication**
- Class picture: **a universal translator.** Everything the server returns is re-expressed in LangChain's own words
- **`adapter.list_tools()` and not `client.list_tools()`.** A plain client returns tools too, but not as LangChain tools. The adapter's whole job is compatibility. Class analogy: a **decorator** around the MCP client
- **The same idea works for any framework.** A CrewAI, AutoGen or ADK adapter would be a translator from MCP into that framework's own vocabulary

## 12.3 Two packages, and why the class demo failed

| | `langchain.mcp` (this chapter) | `langchain-mcp-adapters` (older) |
|---|---|---|
| Install | `pip install "langchain[mcp]>=1.5.3"` | `pip install langchain-mcp-adapters` |
| Entry point | `MCPAdapter(target)`, then `await adapter.list_tools()` | `MultiServerMCPClient({...})`, then `await client.get_tools()` |
| Built on | FastMCP | the official `mcp` package |
| Status | **Beta:** the API may change. The import prints a `LangChainBetaWarning` | The docs say `langchain.mcp` replaces it |

- The extra exists since `langchain` 1.4.0. Take **1.5.3 or newer:** before that, one lost connection ends the whole run (12.5). It is beta, so pin the version you tested
- **Why the first class demo failed:** the notebook ran on `langchain` 0.3.25. That version has no `mcp` extra, and pip only printed a warning about it

**Never install both in one environment.** pip gives no warning, and afterwards the new one is broken:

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
- One virtual environment per package. How to move from one to the other: 12.10

> [!WARNING]
> **A third package with a confusingly close name: `langchain-mcp`**
> - It is an older community project, imported as `langchain_mcp`. It is not LangChain's adapter
> - It needs `langchain-core` 0.3, so pip refuses to install it next to LangChain 1.x. Installed on its own, it pulls `langchain-core` back to 0.3
> - The class's Weekend 13 `pyproject.toml` lists it: one more reason that demo failed
> - *Added by Claude.*

- **Check a package before it touches your environment.** `pip install --dry-run "langchain==1.7.1" "langchain-mcp==0.2.1"` installs nothing and stops with `ResolutionImpossible`

## 12.4 Connecting: the quick start

First the server. Write this file before you connect, because the adapter starts it for you:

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

- The annotations tell a client what a tool does. The last tool has none, on purpose: 12.6 shows why that matters

Then the agent:

```python
from pathlib import Path
from langchain.agents import create_agent
from langchain.mcp import MCPAdapter

async with MCPAdapter(Path("cinebot_mcp_server.py")) as adapter:
    tools = await adapter.list_tools()

print("tools:", [t.name for t in tools])
print("type: ", type(tools[0]).__name__)

def show(messages):
    for m in messages:
        print(f"{m.type:5} | {m.text or 'calls ' + m.tool_calls[0]['name']}")

agent = create_agent("openai:gpt-5-mini", tools=tools)
ask = {"messages": [("user", "What are the showtimes for Interstellar?")]}
result = await agent.ainvoke(ask)
show(result["messages"])
```

```output
tools: ['check_showtimes', 'get_seat_map', 'cancel_booking', 'wipe_all_bookings']
type:  StructuredTool
human | What are the showtimes for Interstellar?
ai    | calls check_showtimes
tool  | 7:00 PM and 10:15 PM
ai    | Interstellar runs at 7:00 PM and 10:15 PM.
```

- To the agent these are ordinary LangChain tools. It cannot see that they come from another program
- **The tools work after the block.** Each one holds the client: a call opens a connection, runs, and closes it again (more in 12.8)
- `list_tools()` opens the connection by itself, so there is a short form. The rest of the chapter uses it: `tools = await MCPAdapter(target).list_tools()`
- **Who writes the answer?** The server returned only the times. The sentence the user reads is the model's
- An MCP call costs no tokens by itself. But the model reads **every tool description and every result**, so many tools or long results cost tokens on every call
- `await` at the top level works in a notebook. A script needs `async def main()` and `asyncio.run(main())`, which in turn fails in a notebook: "cannot be called from a running event loop"
- **Never call your file `langchain.py`,** like the class's one-file script. Started from its own folder, Python finds it before the real package: `'langchain' is not a package`
- **Run this lesson locally, not in Colab.** Class reason: STDIO servers and async code kept failing there, so the lesson moved to VS Code

✅ *Output, here and in the whole chapter: run on `langchain` 1.5.0 and 1.7.1 (differences are named). A local stand-in plays the model, so its tool calls and wording are scripted. Servers, connections, pauses and errors are real.*

### MCP tools are async only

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

So use `ainvoke` or `astream`, and make everything around the agent async too:

| Part | Use |
|---|---|
| Checkpointer | `InMemorySaver` works. `SqliteSaver` stops with "does not support async methods": take `AsyncSqliteSaver` or `AsyncPostgresSaver` |
| Your own `wrap_tool_call` and `wrap_model_call` hooks | an `async def` version ([Chapter 10](10-shell-tools-and-custom-middleware.md), 10.13) |
| Reading a saved chat | `await agent.aget_state(config)` |

### What you can connect to

| `MCPAdapter(...)` | What happens |
|---|---|
| `Path("server.py")` | started as a local program, over STDIO |
| `"https://example.com/mcp"` | reached over Streamable HTTP |
| a `FastMCP` object from your own code | connected in memory: no file, no network. Ideal for tests |
| `{"mcpServers": {...}}` or a `ClientGroup` | several servers behind one adapter (12.8) |
| `Client(target, timeout=..., auth=...)` | your own FastMCP client, for a time limit (12.5), a login (12.9) or the old protocol (12.7) |
| `PythonStdioTransport(...)`, `StreamableHttpTransport(...)` | a transport you set up yourself, for a log file or extra headers |

- **A string has to be a URL.** `MCPAdapter("server.py")` stops with `MCP target 'server.py' is not a valid URL`
- The reason: a string often comes from a settings file or from a model. A file name in it would start a program on your machine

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

- When the server crashes at the start, your side only learns `Connection closed`. The real reason is in the server's own output, so give it a `log_file`
- The log in the class folder shows the same kind of mistake: `ToolAnnotations` was used before it was imported

### Call a tool without any agent

The quickest way to test a server. Pass a **tool call** instead of plain arguments, and you get the full `ToolMessage` back, as in an agent:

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

- `text` is what the model reads. `artifact` is the same data for your code (12.5)
- To click through a server instead, open it in an inspector ([MCP, Chapter 3](../mcp/03-lifecycle-json-rpc-and-capability-negotiation.md), 3.10)

### How long a local server lives

- By default the server **keeps running** after the block, and later calls use it again. That saves its start-up time. It ends when your own program ends
- `PythonStdioTransport(script_path=..., keep_alive=False)` stops it with the block and starts a fresh one for each later call. That suits one-off scripts and tests (both checked with a server that returns its process id)
- One process also means that **all users of your app share it**. When that is a problem: 12.8

### The public LangChain docs server

LangChain runs an MCP server for its own documentation. It needs no key, so it is a good first remote server:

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

- **Look at the sizes.** The descriptions go to the model on every call, and one search puts a whole pile of pages into the chat. Give the agent only the tools it needs, and shorten long results (12.10)
- The second tool reads the docs like files (`rg`, `head`, `cat`). The third one sends feedback: the server marks it as not read-only, so the rule in 12.6 asks you first
- The same address works in Claude Code, Cursor and other coding tools
- *Run against the real server on 2026-12-23. The numbers change when the docs change.*

## 12.5 What the adapter translates

| The MCP server sends | You get in LangChain |
|---|---|
| A tool result | A `ToolMessage` whose **content blocks** the model reads |
| Structured content | An **artifact** on that message, for your code. The model does not see the artifact |
| A tool that ran and reported a failure | A `ToolMessage` with `status="error"` and the server's text |
| Nothing: a timeout or a lost connection | Also `status="error"`, since `langchain` 1.5.3. Before that: an **exception that ends the run** |
| A question for the user | A LangGraph **interrupt** (12.7) |

One small server shows all of it. It lives in the same program, so it needs no file:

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

- **Content is what the model reads. The artifact is what your code can use.** Your code gets real data: a dictionary, no text to parse
- **The model often gets the same data once more, as text.** That is what FastMCP does when a tool simply returns a dictionary
- To keep the model's part short, the **server** sends its own short text next to the data (`ToolResult`, the second tool). For a server that is not yours, shorten the message in a hook (12.10)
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
| Link to another file | file, with its `url`. OpenAI's Chat Completions API does not take it, and **the run ends** |
| Embedded resource | text, image or file, with the data inside |
| Audio | **not supported:** `NotImplementedError` ends the run |

- All rows were run here. A hook can replace a file link with its address as text (12.10)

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

- The agent can **read the error and correct itself**, like any tool error in this course
- **The third line needs `langchain` 1.5.3 or newer.** On 1.5.0 and 1.5.2 the same code stopped with `MCPError: Request 'tools/call' timed out`, and in an agent that ends the whole run (checked)
- The same goes for a server that is down, or that crashes during the call
- **Set the time limit yourself.** A `Client(...)` you build waits without any limit until you pass `timeout=`. One the adapter builds waits 300 seconds (since 1.5.3, before that forever)
- **A timed-out call may still be running on the server.** Asking again can do the work twice, so make write tools safe to repeat ([MCP, Chapter 8](../mcp/08-interview-questions.md), 8.5)
- `ToolRetryMiddleware` ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.5) repeats a call only when it **raises**. Since 1.5.3 it therefore does nothing for these failures (checked)
- **These still raise:** the first connection (`list_tools()` on a server that is down), a missing file and audio. So catch errors where your app connects (12.8)

> [!CAUTION]
> **🔒 The error text goes to the model**
> - A server that fails with "could not connect to postgres://admin:secret@..." sends exactly that text into the chat (checked)
> - On your own server, `FastMCP("CineBot", mask_error_details=True)` sends only `Error calling tool 'find_booking'`
> - *Added by Claude.*

## 12.6 Destructive tools and human-in-the-loop

Tool **annotations** travel with each tool. The adapter puts them into the tool's `metadata`:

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

So you can build the approval list **from what the server declared**, instead of listing tool names by hand. The question is which rule to use:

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

- `wipe_all_bookings` has no annotation. The first rule reads that as harmless and lets it run
- **No mark does not mean safe.** The MCP specification says the opposite: without a mark, a tool counts as one that may destroy something
- So ask first for **every tool that is not marked read-only**. The worst case is one question too many

The rest is Chapter 11: a checkpointer, a `thread_id`, and an answer by the pause's id ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.11):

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

- To ask only for some **arguments**, such as a protected folder or a large amount, add `when=` ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.12)
- **An annotation is only a hint from the server's author.** The specification says never to trust it from a server you do not trust
- So for someone else's server, keep your own list of tools you have looked at, and pass only those to the agent
- Four questions to ask before you connect a stranger's server: [MCP, Chapter 6](../mcp/06-deployment-and-building-a-client.md), 6.9c
- A list typed by hand has its own trap: a second server renames the tools (12.8)

## 12.7 Elicitation as a LangGraph interrupt

- **Elicitation:** a server pauses a tool call to ask the user something ([MCP, Chapter 3](../mcp/03-lifecycle-json-rpc-and-capability-negotiation.md), 3.9)
- **The adapter's design:** it answers elicitation with a **LangGraph `interrupt()`**. The person already reviewing the agent's work answers, and the run **resumes**. It ties back to human-in-the-loop
- **Why it must be a LangGraph interrupt:** a LangChain agent stops only for **its own kind** of interrupt. Class analogy: telling a Hindi speaker "ruko". A generic interrupt might be caught, but the agent **keeps working**
- **Not every question is an elicitation.** When the model asks "for which day?" in its reply, that is ordinary chat. Elicitation is the **server** asking, in the middle of a tool call

```mermaid
sequenceDiagram
    participant A as Agent
    participant D as Adapter
    participant S as MCP server
    participant P as Person
    A->>D: call book_table
    D->>S: tools/call
    S-->>D: "I need a date first"
    D-->>A: interrupt(), the graph pauses
    A-->>P: your app shows the question
    P->>A: Command(resume=...)
    A->>D: call book_table again
    D->>S: tools/call
    S-->>D: "I need a date first"
    D->>S: tools/call, now with the answer
    S-->>D: the result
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

Send the answer back under the question's `key`:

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
| `accept` with `content` | here is the information, in the form the schema asks for |
| `decline` | the user does not want to give it. This tool then returns `No booking (decline).` |
| `cancel` | the user closed the question |

- **Always answer by `pause.id`.** Two tables in one message mean two open questions, and without the id LangGraph refuses: "When there are multiple pending interrupts, you must specify the interrupt id when resuming" (checked)
- A question can also be a **link** (`mode: 'url'`), for example a payment page. Show the link, then answer `accept` without `content` (checked)
- An **approval** (12.6) for the same tool comes first, then the server's question. Your page tells the two pauses apart by `pause.value["type"]`: `tool_approval` or `mcp_elicitation` (checked)
- The adapter answers only elicitation. A server that asks for sampling or roots ends the run with a `NotImplementedError` (checked for sampling)
- It also works the other way round: an agent that a LangGraph server offers over MCP asks its caller like this when it pauses (docs)

> [!WARNING]
> **Answering runs the tool again from the top**
> - Count the `[server]` lines: one run before the pause, then **two more** after the answer. The first of them asks again, the second one gets the answer
> - So a line above the answer check runs **three times** per question. Anything that must happen once belongs **below** it
> - Other calls of the same turn that are still waiting for their answer run again too. Finished ones do not (checked)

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

- Without this check, an `accept` with missing content is not refused at all: the server's tool crashes on it, and the model gets an error (checked)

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
2. **Keep the server** and give the client your own `elicitation_handler` with `mode="legacy"`. The handler has to answer while the call is waiting, so it suits a terminal more than a web app

## 12.8 Several servers: config or client group

| | MCP config dictionary | Client group |
|---|---|---|
| What it is | One **aggregate** connection across several servers | **Independent** connections, one per server |
| Protocol era | **Shared**: the fleet negotiates down to the oldest era any member needs | **Independent**: each member keeps its own era and auth |
| One server is down | it is skipped, and only the log says so | the whole call fails |
| Use when | Simple fleets | Servers that need different credentials or modes |

A second server, so there is something to combine. It also has a `cancel_booking`:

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

- Both ways put the server's name in front, so two tools with the same name do not collide
- A group **routes each call back to the client that advertised that tool**
- **Class rule of thumb:** start with an MCP config dictionary. Move to a client group when a legacy and a modern server clash in one fleet, or when servers need different credentials
- **What a clash looks like:** with one old server in the config, `book_table` (12.7) could not ask its question any more and returned an error. In a group it asked (checked)
- **Version handling stays out of the agent's way.** FastMCP negotiates per connection. As the class put it, the agent should only worry about getting tools

### A second server renames your tools

An approval list typed by hand, first with one server and then with two:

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

- With one server a config adds no prefix (a group always does). With the second one **every** tool gets a new name, the list matches nothing, and the booking is cancelled without a question. No error, no warning
- So build the list from the tools you got, as in 12.6. Prompts and tests that name a tool need the same care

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

- Two tools are called `cancel_booking`. LangChain does not complain: **the last one wins**, and the model never sees the other one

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
- `connect` is the class notebook's idea: each server in its own `try`. One dead server does not stop a demo in front of an audience, and your app can say what is missing
- Build the list inside a function, as here. The notebook added to one global list, and in its output one server's tools appear three times, probably because the cell ran again
- Its three servers: CineBot, **Context7** (public, free) and the class's TimeTrack server on a hosted URL. The two remote ones were not run here
- In the class's live run the agent asked what "MCP" meant before it used Context7. Give such questions context, or the model will guess

### How long to keep a connection

| Situation | Pattern |
|---|---|
| Script, notebook, most agents | list the tools, build the agent, leave the block. Each tool call opens and closes its own connection |
| Many calls in one run, or an old server with a session | keep `async with MCPAdapter(...)` open **around** the agent call: the tools reuse that connection |
| Many concurrent runs in a deployment | build the agent per run (12.9), keep the tool list (below) and share one HTTP pool |

- **The price:** over HTTP, one call with the block closed took three requests: hello, the tool list, the call. With the block open it took one (checked)
- **The pool** is a ready snippet on the docs' Connections page (`httpx_client_factory`). In a test with two servers, five calls opened 12 network connections without it and 2 with it

### A server that remembers things between calls

This server keeps one cart per session, which is the careful way to do it:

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
- Do not count on a server's memory. A good tool returns an id for the cart and takes it back with each call ([MCP, Chapter 7](../mcp/07-legacy-vs-modern-mcp.md), 7.3)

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
- An adapter holds one login. With several users, keep **one adapter per user** (12.9)

## 12.9 Authentication, and the per-user trap

**Auth is set on the FastMCP client, not on the adapter.** The adapter wraps whatever client you give it.

| Need | Pattern |
|---|---|
| Bearer token | `Client(url, auth=token)` |
| OAuth 2.1 (discovery, browser, token exchange) | `Client(url, auth="oauth")` |
| OAuth that survives restarts | `OAuth(..., token_storage=...)`. By default tokens sit in memory, so every run repeats the browser step |
| A different login per server | a client group, each member with its own `auth=`, or `"auth": token` inside each server of a config |
| Per-user auth in a deployment | see below |

A server that knows two users. The token table is for learning only ([MCP, Chapter 5](../mcp/05-building-mcp-servers.md), 5.10):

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

Start it in a second terminal with `python mail_server.py`. Then:

```python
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

- **Bearer tokens only apply over HTTP.** The check sits at a network boundary. A STDIO server has none
- A wrong or missing token raises **while connecting**. When a token expires later, the agent gets an error message (since 1.5.3, before that the run ends)
- **Your own login class** has to inherit from `httpx2.Auth`. The docs say `httpx.Auth`, but FastMCP 4 refuses that one: `Invalid "auth" argument` (checked)
- **Which token does a server want?** Its documentation says so. Context7, for example, works without a key at lower limits, and a free key sent as `Authorization: Bearer ...` raises them (its README)
- FastMCP also has ready providers for Auth0, WorkOS, Okta and others, and for programs without a user, called client credentials (docs)
- OAuth was shown in class by connecting a Drive connector in Claude: the browser opens, you authorise, tokens are exchanged. Not run here

### The per-user trap

```
❌ One shared credential: you authorise Gmail once, and everyone using the app can reach your Gmail
✅ Per-user credentials: each run reaches the MCP server as the user who started it
```

- **Class example:** if the deployed TimeTrack app let one person log in to an MCP server and then saved that token **application-wide**, every visitor would inherit that person's access
- Claude itself authorises **per user and per server** for this reason
- **Rule:** authorise at the user level. Never store one person's authorisation where everyone can use it

So each user gets their own client:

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

### The same on a LangGraph server

Two steps:

1. **Authenticate the caller at the server** with a custom auth handler ([docs](https://docs.langchain.com/langsmith/auth)), so the user identity is in the runtime
2. **Mint or exchange a credential for that user.** Inside the graph factory, build the MCP client with a **per-user token**

The factory for step 2. The server calls it for every run:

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
> **The docs' version of this factory fails for two reasons** (checked with `langgraph dev`)
> - It writes `make_graph(runtime)` **without the type**, so the server passes a plain dictionary: `'dict' object has no attribute 'user'`. Import `ServerRuntime` normally, not under `TYPE_CHECKING` (docs)
> - It gives the login to a client built from a **config**: `Client(CONFIG, auth=...)` stops with `This transport does not support auth`. Use one URL per client, or put `"auth"` inside each server of the config
> - It also treats a missing user as `"anonymous"`. Refuse instead

### The server does not see your `context`

- `context` ([Chapter 11](11-runtime-and-human-in-the-loop.md)) stays in your program. An MCP tool that needs the user id takes it as an ordinary argument, and then **the model fills it in**
- So a customer can talk the model into another id. A hook puts the real one back:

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
- The saved message still shows the id the model wrote. Only the call was corrected

> [!IMPORTANT]
> **🏭 In production**
> - Treat every MCP server as untrusted code: tool descriptions and results can carry prompt injection. Add guardrails ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md))
> - Use per-user credentials so the server acts with the caller's rights, not one shared admin key
> - Pin server versions and review new tools before they reach the agent; gate dangerous tools with approval (12.6)
> - *Added by Claude.*

## 12.10 `langchain.mcp` against `langchain-mcp-adapters`

Many tutorials use the older package. The table is also the way to move from one to the other:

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

- **Which one?** For new work `langchain.mcp`: the docs say it replaces the older package. It is still beta, so pin the version you tested
- One virtual environment for each (12.3)
- **An old SSE server still works:** `MCPAdapter(Client(SSETransport(url)))`, with `SSETransport` from `fastmcp.client.transports` (checked). There is no WebSocket transport any more (docs)

### Resources and prompts through the client

`MCPAdapter` has only two members, `list_tools` and `client`. The second one is the FastMCP client, and it can do everything MCP offers:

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

- Put a resource into the system prompt, and send a prompt's text as the user message. Both are plain text by then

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

- **Always set `tool_name_prefix=True`.** Without it two servers with the same tool name collide, as in 12.8
- With a user's token in the headers, build **one client per user** (12.9)

## 12.11 A secret in the class code

- The multi-server notebook has a **Context7 API key written into its source**, inside the call that reads an environment variable
- It was **not copied** into these notes. If that key is yours, **revoke and replace it**, and keep keys in a `.env` file that is never committed
- The notebook's other tokens (`cinebot-secret-token`) are teaching values for a local demo

## 12.12 Questions from the class

- **How do I restrict which tools a user may call?** It is ordinary engineering with middleware ([Chapter 7](07-middleware.md), 7.4), not an MCP feature ([MCP, Chapter 4](../mcp/04-operation-transports-and-shutdown.md), 4.4)
- **Do I need to know how FastMCP wraps the raw client?** Not in depth. FastMCP and the official SDK are now very similar
- **Interview question left for the project:** in an agentic loop, how do you handle two tools returning conflicting results? Class deferred it to the Google Cloud project

## 12.13 Interview corner

**What interviewers listen for:** you know MCP is a **protocol** for tools, the adapter turns MCP tools into LangChain tools, and you raise trust and per-user auth on your own.

### 🟢 Basic

<details class="qa"><summary>1. What does the LangChain MCP adapter do?</summary>

- It translates between MCP and LangChain. It discovers a server's tools and returns them as LangChain tools, and converts results, errors and elicitation into messages, statuses and interrupts
- *Stronger answer:* it sits on top of the FastMCP client, which does transport, protocol version, connection and auth

</details>

<details class="qa"><summary>2. Why <code>adapter.list_tools()</code> and not the client's?</summary>

- The adapter returns tools in LangChain's form. The client's tools are MCP objects

</details>

<details class="qa"><summary>3. Single server, config, or client group?</summary>

- One target for one server. A config dictionary for an aggregate with a shared protocol era. A client group when servers need their own auth or protocol mode
- *Stronger answer:* both put the server's name in front of each tool. A config skips a dead server with only a log line, a group fails as a whole

</details>

### 🟡 Intermediate

<details class="qa"><summary>4. How does an MCP tool error reach the agent?</summary>

- As a tool message with `status="error"`. The agent can read it and correct itself
- A timeout or a lost connection arrives the same way since `langchain` 1.5.3. Before that it raised and ended the run
- *Stronger answer:* a timed-out call may still finish on the server, so write tools must be safe to repeat. Connecting still raises, so the app catches errors there

</details>

<details class="qa"><summary>5. How do you guard destructive MCP tools?</summary>

- Build the human-in-the-loop `interrupt_on` map from the annotations after `list_tools()`, and ask for every tool that is **not marked read-only**
- *Stronger answer:* no mark does not mean safe, and a mark is only a hint. For a server you do not control, keep your own list of reviewed tools

</details>

<details class="qa"><summary>6. How does elicitation work in LangChain?</summary>

- The adapter turns the server's question into a LangGraph interrupt. A person answers and the run resumes
- *Stronger answer:* it needs a server that returns an input-required result. A legacy `ctx.elicit` server fails on a modern connection, unless the client runs in legacy mode with your own handler

</details>

### 🔴 Senior

<details class="qa"><summary>7. Why per-user credentials?</summary>

- A shared token lets every user of the app act as whoever authorised it
- *Stronger answer:* authenticate the caller at the server, then mint or exchange a token per user when building the client. Keep cached tool lists per user too

</details>

<details class="qa"><summary>8. What is missing from <code>langchain.mcp</code> compared with the older package?</summary>

- Its own functions for resources and prompts. You reach them through `adapter.client`
- Hooks and questions exist, only in another form: `@wrap_tool_call` for interceptors, an interrupt for the elicitation callback
- *Stronger answer:* it is beta, so pin the version, and never install both packages in one environment

</details>

<details class="qa"><summary>9. A third-party MCP server is added to your agent. What are the risks and controls?</summary>

- Risks: prompt injection in tool text, over-broad permissions, data leaving to the server, tools changing without notice
- *Stronger answer:* allow-list servers and tools, per-user scoped tokens, approval for everything not marked read-only, pinned versions, and tracing of every MCP call

</details>

<details class="qa"><summary>10. An MCP tool asks the user for a date mid-call. How does your LangChain agent handle it, and what can go wrong?</summary>

- The server returns its question (`InputRequiredResult`); the adapter turns it into a LangGraph interrupt. It needs a checkpointer
- The app shows `pause.value["requests"]`, then resumes with `Command(resume={pause.id: {"responses": {key: {"action": "accept", "content": {...}}}}})` on the same `thread_id`
- *Stronger answer:* a wrong answer blocks the chat, so check it first. And the tool runs three times per question, so side effects belong after the answer check

</details>

<details class="qa"><summary>11. A teammate ran <code>pip install langchain-mcp</code>, and <code>from langchain.mcp import MCPAdapter</code> still fails. Why?</summary>

- `langchain-mcp` on PyPI is a different, older community package (module `langchain_mcp`), not LangChain's adapter
- LangChain's adapter ships inside `langchain` itself: install the extra, `pip install "langchain[mcp]>=1.5.3"`
- *Stronger answer:* check with `pip install --dry-run` before changing an environment, keep one virtual environment per project, and pin versions

</details>

<details class="qa"><summary>12. You connect a second MCP server, and the agent suddenly cancels bookings without asking. What happened?</summary>

- One server in a config has no prefix. With two, `cancel_booking` became `cinema_cancel_booking`, and the approval list typed by hand matched nothing. There is no error
- *Stronger answer:* build the list from the tools after `list_tools()`, and keep a test that every tool not marked read-only pauses

</details>

> [!TIP]
> **🧩 Design question to practise:** *"Connect your support agent to an internal CRM through MCP, used by 200 agents with different permissions."* Cover transport, auth per user, tool gating, caching of tool lists, and failure handling.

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

- To an agent, MCP is a **source of tools**. The loop is unchanged, but it runs async only
- **`langchain.mcp`** (beta, take `langchain[mcp]>=1.5.3`) is the built-in adapter on FastMCP. **`langchain-mcp-adapters`** is the older package. Never both in one environment
- `MCPAdapter(target)`, then `await adapter.list_tools()`, then `create_agent(...)`. A bare string must be an http(s) URL
- Results become content blocks, and **structured content becomes an artifact** for your code. The model usually gets the same data as text
- Failures become messages with `status="error"`. Connecting still raises. Set `timeout=` on every client you build
- **Ask first for every tool that is not marked read-only.** A missing mark is not a promise
- Elicitation maps to a **LangGraph interrupt**. Check the answer before you send it, and expect the tool to run three times
- Several servers: **config** (shared era, skips a dead server) or **client group** (independent era and auth). Tool names get the server's name in front as soon as there are two
- Auth lives on the FastMCP client. **Per-user** credentials in any deployed app, and the user id never comes from the model

## Practice

1. Install `langchain[mcp]>=1.5.3` in a fresh environment. Connect to the CineBot server and list its tools
2. Test each tool with `call`. Read the text and the artifact of `get_seat_map`
3. Add a tool that raises an error and one that is slower than your `timeout=`. Compare the two messages
4. Build the approval list with both rules of 12.6 and see what each one misses. Then approve a cancellation
5. Let a server ask for a date. Answer, decline, then send a wrong action and get the chat unstuck
6. Connect two servers with a config and with a client group. Then stop one of them and compare
7. Type an approval list by hand, add a second server and watch the approval disappear
8. Put a token check on an HTTP server and connect with the right, wrong and no token
9. Give two users their own client. Then act as the other user, with and without the `real_user` hook
10. Sketch how you would give each user their own MCP credential in an app you know

## How this chapter was checked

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
- The interview questions, 🏭 and 🔒 boxes and the cheat sheet are Added by Claude: standard engineering practice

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
