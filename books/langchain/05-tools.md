# Chapter 5: Tools

*Give the model hands: define tools, describe them well, and control what they see and return.*

**This is the LangChain version of** the by-hand loop in [LLM, Chapter 6](../llm/02-the-agentic-loop-in-pure-python.md). Running example: CineBot (see [Chapter 4](04-structured-output.md)).

## 5.1 Binding: making the model aware

- A model cannot know `get_weather()` exists just because it is in the same file
- **Binding** = telling the model which tools exist and what each does

```python
def get_weather(location: str) -> str:
    """Get the current weather at a given location."""
    return f"It's sunny in {location}"

model_with_tools = model.bind_tools([get_weather])                 # 1. bind
response = model_with_tools.invoke("What is the weather in Delhi?")  # 2. model decides
print(repr(response.content))                                      # 3. inspect its decision
print(response.tool_calls)
```

```output
''
[{'name': 'get_weather', 'args': {'location': 'Delhi'}, 'id': 'call_10', 'type': 'tool_call'}]
```

- The ids in these boxes are the stand-in's; a real provider writes its own

On `.invoke()` the model reads the message plus every bound tool's schema, then either:

- replies in plain text, or
- replies with a **tool call** instead of content

When it chooses a tool call:

- `response.content` is **empty**
- Everything useful is in `response.tool_calls`: tool name, arguments, unique ID

**Binding does not run the tool.** Your code must read `response.tool_calls`, call the real function, and feed the result back. That is the loop from the LLM book. `create_agent()` automates the whole cycle. Binding alone does not.

More points:

- A plain Python function binds directly, with no hand-written JSON schema (unlike the raw approach in the LLM book). This works through LangChain's wrapper, not a bare OpenAI SDK object
- A **docstring still matters**. Without one the model may guess the purpose wrongly
- `bind_tools` takes a **list**. Add a second tool and the model picks from each tool's name and docstring
- "Function calling" and "tool calling" mean the same thing

### Steering which tool, and how many

- *Source: LangChain docs, `models.mdx` (Tool calling).*
- By default the model chooses freely: one tool, several, or none. Two settings change that:

| Setting | Effect | Use when |
|---|---|---|
| `tool_choice="any"` | Must call **some** bound tool (sent to OpenAI as `"required"`) | The answer must come from a tool, never from memory |
| `tool_choice="get_weather"` | Must call **that** tool | A fixed step, e.g. always look up the order first |
| `parallel_tool_calls=False` | At most one tool call per turn (OpenAI, Anthropic) | Calls depend on each other, or side effects must happen in order |

```python
for setting in ({"tool_choice": "any"}, {"tool_choice": "get_weather"}, {"parallel_tool_calls": False}):
    bound = model.bind_tools([get_weather], **setting)
    print(setting, "->", {k: bound.kwargs[k] for k in ("tool_choice", "parallel_tool_calls") if k in bound.kwargs})
```

```output
{'tool_choice': 'any'} -> {'tool_choice': 'required'}
{'tool_choice': 'get_weather'} -> {'tool_choice': {'type': 'function', 'function': {'name': 'get_weather'}}}
{'parallel_tool_calls': False} -> {'parallel_tool_calls': False}
```

- What each setting becomes in the request LangChain sends to OpenAI

- Most tool-calling models make **parallel calls by default** when the requests are independent:

```mermaid
sequenceDiagram
    participant U as User
    participant M as Model
    participant T as Tools
    U->>M: "What's the weather in SF and NYC?"
    par Parallel tool calls
        M->>T: get_weather("San Francisco")
        M->>T: get_weather("New York")
    end
    T-->>M: SF result
    T-->>M: NYC result
    M->>U: "SF: sunny, NYC: cloudy"
```

- Each call has its own `id`, and each `ToolMessage` must carry the matching `tool_call_id` (5.2)

> [!WARNING]
> Forcing a tool inside an agent loop can stop it from ever ending: if every turn **must** call a tool, the model never gets a turn to answer in plain text. Force tools on single model calls, not on the agent's main model. *Added by Claude.*

**Streaming tool calls.** While streaming, a tool call arrives in pieces (`tool_call_chunks`): the name and id first, then the arguments a few characters at a time. Add the chunks together to get the finished calls:

```python
gathered = None
for chunk in model_with_tools.stream("What's the weather in Boston?"):
    for piece in chunk.tool_call_chunks:
        print(f"name={piece['name']!r:15} args={piece['args']!r}")
    gathered = chunk if gathered is None else gathered + chunk
print(gathered.tool_calls)
```

```output
name='get_weather'   args=''
name=None            args='{"lo'
name=None            args='cation": "B'
name=None            args='oston"}'
[{'name': 'get_weather', 'args': {'location': 'Boston'}, 'id': 'call_10', 'type': 'tool_call'}]
```

- The arguments arrive as broken JSON; only the summed message has parsed `tool_calls`

✅ *Output: run on `langchain` 1.5.0 and 1.7.1 (same output apart from random message ids) against a local stand-in for the OpenAI API, which plays the model: it chooses the tool calls and writes the final words; the tools, LangChain's messages and the state are real.*

## 5.2 Returning the result: `ToolMessage`

The steps between "call this tool" and the final answer:

1. The model decides a tool is needed. `content` is empty, `tool_calls` has name, arguments, ID
2. **You** call the real function with those arguments. Not automatic after binding
3. Wrap the return value in a **`ToolMessage`** and send it back

- A plain string is not enough. `ToolMessage` carries the result **and** the same `tool_call_id` the model issued, so the model can match answer to request
- `ToolMessage` also has a **`status`** (success or failure) and an **`artifact`** field, useful for tracing

### Two audiences for one result

```python
from langchain.messages import ToolMessage

tool_message = ToolMessage(
    content="It was the best of times, it was the worst of times.",
    tool_call_id="call_123",
    name="search_books",
    artifact={"document_id": "doc_123", "page": 0},   # the MODEL never sees this
)
print("What the MODEL sees:", tool_message.content)
print("What your APP can use:", tool_message.artifact)
```

```output
What the MODEL sees: It was the best of times, it was the worst of times.
What your APP can use: {'document_id': 'doc_123', 'page': 0}
```

- `.content` goes to the model. `.artifact` is for your application
- Use when a tool has more to return than the model needs. A retrieval tool returns the passage as `.content` and a document ID as `.artifact` so your app can build a citation link

## 5.3 Completing the loop by hand, once

```mermaid
sequenceDiagram
    participant C as Your code
    participant M as Model (bind_tools)
    participant F as Tool function
    C->>M: messages
    M-->>C: AIMessage with tool_calls (name, args, id)
    C->>F: run the function with args
    F-->>C: result
    C->>M: messages + ToolMessage(result, tool_call_id=id)
    M-->>C: final AIMessage
```

Do it once so `create_agent` feels like a shortcut, not magic.

```python
from langchain.messages import HumanMessage, AIMessage, ToolMessage

def get_weather(location: str) -> str:
    """Get the weather at a location."""
    return f"Sunny in {location}"

def set_password(new_pass: str) -> str:
    """Set a new password."""
    return "Password changed"

TOOLS = {"get_weather": get_weather, "set_password": set_password}
model_with_tools = model.bind_tools([get_weather, set_password])

question = HumanMessage("Set the password to admin123")
response = model_with_tools.invoke([question])

requested_call = response.tool_calls[0]                                   # 1. the REQUEST. Nothing has run
print("1. request:", requested_call["name"], requested_call["args"])
tool_result = TOOLS[requested_call["name"]](**requested_call["args"])      # 2. run the tool the model asked for
print("2. result: ", tool_result)
tool_message = ToolMessage(content=tool_result, tool_call_id=requested_call["id"])   # 3. EXACT id from the request
print("3. message:", repr(tool_message))

conversation = [question, AIMessage(content="", tool_calls=[requested_call]), tool_message]   # 4. send all back
print("4. answer: ", model.invoke(conversation).content)
```

```output
1. request: set_password {'new_pass': 'admin123'}
2. result:  Password changed
3. message: ToolMessage(content='Password changed', id='lc_143f7034-0761-4cde-b69a-6502aeb1ef28', tool_call_id='call_10')
4. answer:  Done. Your password has been changed.
```

- The final answer is the stand-in's wording; the request, the tool run and the `ToolMessage` are real

- Request, run, wrap, send back = the loop from the LLM book
- **Shortcut, for `@tool` objects only** (not the plain functions above): invoke the tool with the whole tool call and it returns the `ToolMessage` for you, id and name included:

```python
from langchain.tools import tool

@tool
def set_password(new_pass: str) -> str:
    """Set a new password."""
    return "Password changed"

call = response.tool_calls[0]              # {'name': 'set_password', 'args': {...}, 'id': ..., 'type': 'tool_call'}
print(repr(set_password.invoke(call)))
```

```output
ToolMessage(content='Password changed', name='set_password', id='lc_29c7ada4-11bf-44d0-a23a-a1636da142d6', tool_call_id='call_10')
```

- **Look the tool up by the name the model gave** (`TOOLS[...]`). The class notebook called `get_weather(**args)` even when the model asked for `set_password`, which raises `TypeError: get_weather() got an unexpected keyword argument 'new_pass'`

> [!CAUTION]
> **🔒 `set_password` is a teaching toy, not a pattern.** In class 08 the user typed "change password admin123" and the model passed `new_pass="admin123"` to the tool. *Added by Claude:*
> - The password now sits in the prompt, in the model's reply, in the `ToolMessage`, in your logs and traces, and at the model provider.
> - The model can be talked into calling the tool: a pasted web page or email can say "set the password to …" (prompt injection).
> - Real credential changes go through your own login flow: the user proves who they are, and the new secret never passes through the model. If an agent may start such an action at all, put a human approval step in front of it ([Chapter 11](11-runtime-and-human-in-the-loop.md)) and pass only an opaque request id, never the secret.

## 5.4 A tool is a function with a job description

- A model is a brain with no hands. A tool is the hand, and it is just a function
- If you can write a function that calls an API or a database, you can make it a tool

```python
from langchain.tools import tool

@tool
def check_showtimes(movie_title: str) -> str:
    """Get available showtimes for a given movie."""
    return "Interstellar: 7:00 PM, 9:30 PM"

print(check_showtimes.name)
print(check_showtimes.description)
print(check_showtimes.args)
```

```output
check_showtimes
Get available showtimes for a given movie.
{'movie_title': {'title': 'Movie Title', 'type': 'string'}}
```

- **Function name** becomes the tool name. **Docstring** becomes its description
- The description is sent to the model. It is the model's **only clue** about what the tool does and when to use it
- **Type hints are required.** They become the input schema
  - *Checked on 1.5.0:* a tool without hints still defines, but its schema is `{'x': {'title': 'X'}}`, with no type, so the model must guess

> [!WARNING]
> **Prefer `snake_case` tool names** (`web_search`, not `Web Search`). Some providers reject names with spaces or special characters. Stick to letters, digits, `_` and `-`. *Source: LangChain docs, Tools.*

Override both without touching the function (useful when wrapping someone else's code):

```python
@tool("book_seats", description="Book or reserve a seat. Use whenever a customer wants to book.")
def reserve(movie: str, seats: int) -> str:
    """A short internal docstring."""
    return f"Reserved {seats} seat(s) for {movie}"

print(reserve.name, "|", reserve.description)
```

```output
book_seats | Book or reserve a seat. Use whenever a customer wants to book.
```

**What the `Args:` block does.** The class notebook's tools list `Args:` in the docstring, saying it sharpens what the model knows about each argument. By default the whole docstring, `Args:` block included, becomes the **description text**, and the argument schema carries **no** per-argument description. With **`parse_docstring=True`** the `Args:` entries move into the schema:

```python
def check_seats(movie_title: str, show_time: str) -> str:
    """Check free seats for a show.

    Args:
        movie_title: The exact title of the movie to check
        show_time: Show time in 24-hour format, e.g. '21:30'
    """
    return "12 seats free"

plain  = tool(check_seats)
parsed = tool(check_seats, parse_docstring=True)
print("plain: ", plain.args["movie_title"])
print("parsed:", parsed.args["movie_title"])
print("parsed description:", repr(parsed.description))
```

```output
plain:  {'title': 'Movie Title', 'type': 'string'}
parsed: {'description': 'The exact title of the movie to check', 'title': 'Movie Title', 'type': 'string'}
parsed description: 'Check free seats for a show.'
```

- Plain: no description on the argument. Parsed: each argument carries its line from `Args:`, and the tool description keeps only the summary. Use it for tools with more than one argument

- Ready-made tools exist. Class example: web search through Tavily (`from langchain_tavily import TavilySearch`, install the package and set an API key)

### Writing a description the model can route on (*added by Claude*)

| Weak | Strong |
|---|---|
| `"""Get order."""` | `"""Look up one order's status and delivery date by order id (format 'A-123'). Use for 'where is my order' questions. Do NOT use for refunds."""` |
| `"""Search."""` | `"""Search the public web for news after 2025. Use only when the answer needs recent facts not in the knowledge base."""` |

- Four parts: **what** it does, **when** to use it, **when not** to, and the **argument format**
- If two tools could both fit a question, their descriptions are not specific enough

### Test a tool alone, before giving it to an agent (*added by Claude*)

```python
from langchain.agents import create_agent
from langchain.tools import tool

@tool
def fetch_order(order_id: str) -> str:
    """Look up an order by its id (e.g. 'A-123'). Use for any order-status question."""
    return f"{order_id}: shipped"

print(fetch_order.invoke({"order_id": "A-1"}))                 # run it like the agent would
print(fetch_order.tool_call_schema.model_json_schema())        # exactly what the model will see

agent = create_agent(model, tools=[fetch_order, check_showtimes])
print(list(agent.get_graph().nodes["tools"].data._tools_by_name))   # which tools the agent was built with
```

```output
A-1: shipped
{'description': "Look up an order by its id (e.g. 'A-123'). Use for any order-status question.", 'properties': {'order_id': {'title': 'Order Id', 'type': 'string'}}, 'required': ['order_id'], 'title': 'fetch_order', 'type': 'object'}
['fetch_order', 'check_showtimes']
```

- The last line reads a private attribute (`_tools_by_name`): fine for debugging, not for production code

- Most "the agent is dumb" bugs are a tool returning junk or a schema the model can't read. Check both in isolation first, then in the loop

### Async tools and tool errors (*added by Claude*)

```python
import asyncio
from langchain.tools import tool
from langchain_core.tools import StructuredTool, ToolException

@tool
async def fetch_order(order_id: str) -> str:
    """Look up an order by its id (e.g. 'A-123'). Use for any order-status question."""
    return await orders_api.get(order_id)               # non-blocking I/O

print(asyncio.run(fetch_order.ainvoke({"order_id": "A-1"})))   # in a notebook: await fetch_order.ainvoke(...)

def lookup_stock(sku: str) -> str:
    """Find stock for a SKU."""
    raise ToolException(f"SKU {sku} not found")         # a "business" error, not a crash

stock = StructuredTool.from_function(
    lookup_stock,
    handle_tool_error=lambda e: f"Error: {e}. Ask the user for a valid SKU.",
)
print(stock.invoke({"sku": "X9"}))
```

```output
A-1: shipped
Error: SKU X9 not found. Ask the user for a valid SKU.
```

- `async def` tools run with `agent.ainvoke` / `astream`; when the model asks for several tools in one turn, async lets their network calls overlap
- `ToolException` + `handle_tool_error` turns an expected failure into a **message the model can act on** (ask again, try another tool) instead of stopping the run
- `handle_tool_error=True` returns the exception text as-is; a function lets you add guidance for the model
- For agent-wide handling of *unexpected* errors, use the tool-error middleware ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md))

- `tool` and `ToolRuntime` import from `langchain.tools`; `StructuredTool` and `ToolException` only from `langchain_core.tools`

✅ *Output: run on `langchain` 1.5.0 and 1.7.1 (same output apart from random message ids); no model needed. Earlier: `handle_tool_error=True` returned the bare `SKU X9 not found`.*

### Let the tool do the exact work: the Gatsby case

- Models sound sure even when wrong. Counting, lookups and maths should come from a **tool**, not from the model
- Pattern: give a fetch tool, then tell the model not to guess
- The example is the docs quickstart's research agent, which is also the class file `langchain_basics.py`. It asks three things about *The Great Gatsby* on Project Gutenberg:
  - how many lines contain `Gatsby`
  - the line number of the first line with `Daisy`
  - a two-sentence synopsis

The docs version:

```python
import urllib.request, urllib.error
from langchain.tools import tool
from langchain.chat_models import init_chat_model

@tool
def fetch_text_from_url(url: str) -> str:
    """Fetch the text of a document from a URL."""
    req = urllib.request.Request(url, headers={"User-Agent": "notes-demo/1.0"})
    try:
        with urllib.request.urlopen(req, timeout=120) as resp:
            return resp.read().decode("utf-8", errors="replace")
    except urllib.error.URLError as e:
        return f"Fetch failed: {e}"

SYSTEM_PROMPT = """You are a literary data assistant.

## Capabilities
- `fetch_text_from_url`: loads document text from a URL.

Do not guess line counts or positions. Ground them in tool results.
If an exact answer cannot be verified, return null and explain why."""

model = init_chat_model("openai:gpt-5.4-mini", temperature=0.5, timeout=300, max_tokens=25000)
```

Three habits to copy:

1. **Name each tool's purpose** in the system prompt, not only its docstring
2. **Allow "I cannot verify this."** Otherwise the model invents a number
3. **Return errors as text** (`"Fetch failed: ..."`) so the model can react instead of the run crashing

`init_chat_model(...)` sets `temperature`, `timeout` and `max_tokens` ([Chapter 3](03-models-messages-and-parameters.md)).

> [!CAUTION]
> This tool fetches **any** URL the model chooses. That opens two holes: **prompt injection** (the page contains fake instructions) and **SSRF** (the model is steered to internal addresses). `find_lines` below closes the second with an allow-list. Prompt injection: [Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.1.

#### What happens when you run it

- **The tool returns the whole novel.** The docs warn: "This example sends the entire text of The Great Gatsby to the model and may take a minute or two to respond." The book is about 50,000 words, so tens of thousands of tokens on **every** model call that follows (*size added by Claude, approximate*)
- **The mentor did not run it** in class: "lots of tokens … very costly"
- **The docs' own sample output:**

| Agent | Lines with `Gatsby` | First `Daisy` line | How |
|---|---|---|---|
| `create_agent` + `fetch_text_from_url` | `null` | `null` | It refused to guess: "LLMs cannot reliably perform exact line-counting or indexing over massive texts" |
| `create_deep_agent`, same tool | 258 | 181 | Its harness saved the huge tool result to a file, then ran `grep` on it |

- The docs also warn: "You may also get errors that the prompt is too long"
- **The lesson:** the prompt was right to forbid guessing, but the agent had no way to count. Either give it a harness that can search files (Deep Agents, see the [Deep Agents book](../deep-agents/README.md)), or give it a tool that does the counting

#### The industrial fix: count in the tool, return a small answer

*Added by Claude; tested offline (details at the end).*

```python
import functools, urllib.error, urllib.request
from urllib.parse import urlparse
from langchain.tools import tool

ALLOWED_HOSTS = {"www.gutenberg.org"}            # SSRF guard: only hosts you trust

@functools.lru_cache(maxsize=32)                  # one download per URL; errors are not cached
def _download(url: str) -> str:
    if urlparse(url).hostname not in ALLOWED_HOSTS:
        raise ValueError(f"host not allowed: {url}")
    req = urllib.request.Request(url, headers={"User-Agent": "notes-demo/1.0"})
    with urllib.request.urlopen(req, timeout=60) as resp:
        return resp.read(5_000_000).decode("utf-8", errors="replace")   # size cap

@tool
def find_lines(url: str, substring: str) -> dict:
    """Count the lines of a text file that contain `substring` (case-sensitive).
    Returns the count, the 1-based number of the first matching line and its text.
    Use it for any question about counts or positions in a document."""
    try:
        lines = _download(url).splitlines()
    except (ValueError, urllib.error.URLError) as e:
        return {"error": str(e)}
    hits = [n for n, line in enumerate(lines, start=1) if substring in line]
    return {"total_lines": len(lines), "matching_lines": len(hits),
            "first_match_line": hits[0] if hits else None,
            "first_match_text": lines[hits[0] - 1].strip() if hits else None}

url = "https://www.gutenberg.org/files/64317/64317-0.txt"     # the copy the docs use
print(find_lines.invoke({"url": url, "substring": "Gatsby"}))
print(find_lines.invoke({"url": url, "substring": "Daisy"}))
print(find_lines.invoke({"url": "http://169.254.169.254/latest/meta-data/", "substring": "x"}))
```

```output
{'total_lines': 6407, 'matching_lines': 258, 'first_match_line': 6, 'first_match_text': 'The Great Gatsby'}
{'total_lines': 6407, 'matching_lines': 184, 'first_match_line': 181, 'first_match_text': 'Buchanans. Daisy was my second cousin once removed, and I’d known Tom'}
{'error': 'host not allowed: http://169.254.169.254/latest/meta-data/'}
```

- **258 and 181: exactly the docs' Deep Agents answer**, counted by Python in milliseconds, from a download of the real file on 21 Dec 2026
- The third call tried the cloud metadata address, the classic SSRF target. The allow-list refused it before any request
- **Pin your source.** Gutenberg's other copy of the same book (`cache/epub/64317/pg64317.txt`, a different header and licence text) gives 260 and 207. Same question, same tool, different file, different numbers

Then ask for a typed answer instead of free text:

```python
from pydantic import BaseModel, Field
from langchain.agents import create_agent
from langgraph.checkpoint.memory import InMemorySaver

class GatsbyAnswer(BaseModel):
    lines_with_gatsby: int | None = Field(description="From find_lines. null if not verified")
    first_daisy_line: int | None = Field(description="From find_lines. null if not verified")
    synopsis: str = Field(description="Two neutral sentences")
    how_you_computed_counts: str

agent = create_agent(
    model=model,
    tools=[find_lines],
    system_prompt="You are a literary data assistant. Use `find_lines` for every count or "
                  "line number. Never count by reading the text yourself.",
    checkpointer=InMemorySaver(),
    response_format=GatsbyAnswer,
)
result = agent.invoke({"messages": [{"role": "user", "content": content}]},   # the same questions
                      config={"configurable": {"thread_id": "great-gatsby-lc"}})
answer = result["structured_response"]    # a GatsbyAnswer object, not text to parse
print(answer.lines_with_gatsby, answer.first_daisy_line)
print(answer.synopsis)
```

```output
258 181
Nick Carraway watches his neighbour Jay Gatsby try to win back Daisy Buchanan. The dream ends in death and disillusion.
```

- The stand-in played the model: it called `find_lines` twice, then copied the tool's numbers into the answer and wrote the synopsis. The counts are real, from the tool; the synopsis is the stand-in's

| | Docs version: `fetch_text_from_url` | `find_lines` |
|---|---|---|
| What enters the context | The whole novel, on every later call | Under 200 characters of JSON |
| Who counts | The model: unreliable, so it answers `null` | Python: exact |
| Downloads | One per tool call | One per URL (`lru_cache`) |
| Unsafe URLs | Fetched | Refused (`ALLOWED_HOSTS`) |
| Final answer | Free text | A validated `GatsbyAnswer` |

- `response_format` also fixes a gap in the class file. Its prompt asks for a `how_you_computed_counts` field, but nothing defines that field. With `GatsbyAnswer` the field exists and is validated
- For an OpenAI model, `create_agent` used the provider's native structured output: every request carried a `json_schema` `response_format` ([Chapter 4](04-structured-output.md))
- `content` in `agent.invoke` is the class's question text, the same one the docs use
- **Design rule:** tools do the exact work (count, search, compute) and return **small, structured** results. The model plans, picks tools and writes the words
- **What the class file got wrong**, besides the cost:
  - `checkpointer` is used but never created, which raises a `NameError`: create the saver first
  - `deepagents` is imported but never used

### Caching tool results

Cache time depends on **how fast the data changes**:

| Data | Cache for | The class's example |
|---|---|---|
| Stock prices | Don't cache | "They change every second" |
| Currency rates | Minutes | About 10 minutes |
| Weather | Hours | Up to a day |
| Static reference data | Days or longer | |

- **TTL** (time-to-live) = how long a stored result may be reused
- A cached wrong answer is worse than a slow right one
- **Why it matters:** in class the same Tokyo question, asked twice, made a second tool call. Nothing was cached, and the model can't know your data is still fresh
- `@tool` has no TTL option. Caching is your code, inside the tool

```python
import time
from langchain.tools import tool

_cache = {}

def cached(key, ttl_seconds, fetch):
    hit = _cache.get(key)
    if hit and time.monotonic() - hit[0] < ttl_seconds:
        return hit[1]
    value = fetch()                              # if this raises, nothing is stored
    _cache[key] = (time.monotonic(), value)
    return value

api_calls = 0
def call_rates_api(base, quote):                 # stand-in for a real rates API
    global api_calls
    api_calls += 1
    if quote == "XXX":
        raise ConnectionError("rates API timed out")
    return f"1 {base} = 84.2 {quote}"

@tool
def get_fx_rate(base: str, quote: str) -> str:
    """Current exchange rate between two currency codes, e.g. base='USD', quote='INR'."""
    key = ("fx", base.strip().upper(), quote.strip().upper())   # 'usd ' and 'USD' share one entry
    try:
        return cached(key, 600, lambda: call_rates_api(key[1], key[2]))   # 10 minutes
    except Exception as e:
        return f"Rate lookup failed: {e}"        # an error is returned, never cached

print(get_fx_rate.invoke({"base": "usd ", "quote": "inr"}))
print(get_fx_rate.invoke({"base": "USD", "quote": "INR"}))   # same key: served from the cache
print(get_fx_rate.invoke({"base": "USD", "quote": "XXX"}))
print(get_fx_rate.invoke({"base": "USD", "quote": "XXX"}))   # the error was not cached: tried again
print("API calls:", api_calls)
```

```output
1 USD = 84.2 INR
1 USD = 84.2 INR
Rate lookup failed: rates API timed out
Rate lookup failed: rates API timed out
API calls: 3
```

- Two calls for INR, one API call: the second was served from the cache, though the model wrote `usd ` and `USD` differently. The failing call reached the API both times, because the error was not stored

- **Normalise the key.** The model may write `usd`, `USD` or `USD `. Without normalising, each spelling is a separate cache miss
- **Never cache a failure.** One API outage would otherwise be served for the next 10 minutes
- `time.monotonic()`, not `time.time()`: a clock change can't make an old entry look fresh
- **Several workers or servers:** a dict lives in one process. Use a shared cache such as Redis; `r.set("fx:USD:INR", value, ex=600)` expires the key by itself (the class's answer too: "we cache these things in Redis")

✅ *Output: run on `langchain` 1.5.0 and 1.7.1 (same output apart from random message ids); no model needed. Earlier: the entry expired after 600 s (fake clock), and the Redis `ex=600` call gave a TTL of 600 (`fakeredis`).*

## 5.5 Argument schemas: `args_schema` and `Field()`

Plain type hints work but tell the model little. A Pydantic schema gives descriptions, limits and defaults.

```python
from pydantic import BaseModel, Field, ValidationError
from typing import Literal

class SeatBookingInput(BaseModel):
    movie_title: str = Field(description="Exact movie title")
    seat_count: int = Field(gt=0, description="Number of seats")
    preferred_row: Literal["front", "middle", "back"] = Field(default="middle")

@tool(args_schema=SeatBookingInput)
def book_seats(movie_title: str, seat_count: int, preferred_row: str) -> str:
    """Book seats for a movie."""
    return f"Booked {seat_count} seat(s) for {movie_title} in the {preferred_row} row"

print(book_seats.args)
print(book_seats.invoke({"movie_title": "Dune", "seat_count": 2}))
try:
    book_seats.invoke({"movie_title": "Dune", "seat_count": 0})
except ValidationError as e:
    print(str(e).splitlines()[2])
```

```output
{'movie_title': {'description': 'Exact movie title', 'title': 'Movie Title', 'type': 'string'}, 'seat_count': {'description': 'Number of seats', 'exclusiveMinimum': 0, 'title': 'Seat Count', 'type': 'integer'}, 'preferred_row': {'default': 'middle', 'enum': ['front', 'middle', 'back'], 'title': 'Preferred Row', 'type': 'string'}}
Booked 2 seat(s) for Dune in the middle row
  Input should be greater than 0 [type=greater_than, input_value=0, input_type=int]
```

- `args` carries each description, the `exclusiveMinimum: 0` limit and the default. `seat_count=0` was rejected before the function ran

- **Rule 1:** schema field names must match the function's parameter names **exactly**. No automatic mapping
- **Rule 2:** plain Python does not check types at runtime. Pydantic adds the enforcement
- A richer schema costs a few extra tokens (class figure: 20 to 30). That is cheaper than malformed input plus a retry
- A function with no `@tool` is also accepted, but you lose this argument detail

### A schema written as a JSON-schema dict

- `args_schema` also takes a plain JSON-schema `dict`. Useful when the schema already exists as JSON (an OpenAPI spec, a registry)

```python
weather_schema = {
    "type": "object",
    "properties": {
        "location": {"type": "string", "description": "City name"},
        "units": {"type": "string", "enum": ["celsius", "fahrenheit"]},
    },
    "required": ["location"],
}

@tool(args_schema=weather_schema)
def get_weather(location: str, units: str = "celsius") -> str:
    """Get current weather for a city."""
    return f"22 degrees {units} in {location}"

print(get_weather.args)                      # the dict's properties, exactly as written
print(get_weather.invoke({"location": 5}))   # not a string, but it runs
```

```output
{'location': {'type': 'string', 'description': 'City name'}, 'units': {'type': 'string', 'enum': ['celsius', 'fahrenheit']}}
22 degrees celsius in 5
```

> [!WARNING]
> **A dict schema is not validated when the tool runs.**
> - The docs present Pydantic and JSON schema as equal ways to define inputs
> - *Checked on 1.5.0:* `get_weather.invoke({"location": 5})` ran and returned `22 degrees celsius in 5`. The Pydantic version raised `ValidationError`
> - A missing required field failed only as the function's own `TypeError`
> - Use Pydantic when you want the input checked

## 5.6 Two names you cannot use: `config` and `runtime`

- `config` and `runtime` are names LangChain uses itself. Both tools below **define without any error**:

```python
@tool
def weather_a(location: str, config: str) -> str:
    """Get weather for a location."""
    return f"config={config!r}"

@tool
def weather_b(location: str, runtime: str) -> str:
    """Get weather for a location."""
    return f"runtime={runtime!r}"

for t, extra in ((weather_a, {"config": "x"}), (weather_b, {"runtime": "x"})):
    print(t.name, "args:", list(t.args))
    try:
        print("   direct call:", t.invoke({"location": "Pune", **extra}))
    except TypeError as e:
        print("   direct call: TypeError:", e)
```

```output
weather_a args: ['location', 'config']
   direct call: TypeError: weather_a() missing 1 required positional argument: 'config'
weather_b args: ['location', 'runtime']
   direct call: runtime='x'
```

- **`config`** is in `args`, so the model sees it and may fill it in. But LangChain strips a `config` argument from every call, so the function never gets one: `TypeError`, called directly or by an agent (where the error stops the run)
- **`runtime: str`** works when you call the tool yourself. Inside an agent it breaks, because the agent fills `runtime` itself:

```python
agent = create_agent(model, tools=[weather_b])
result = agent.invoke({"messages": [{"role": "user", "content": "Weather in Pune?"}]})
print(repr(result["messages"][2].content))
```

```output
"Error invoking tool 'weather_b' with kwargs {'location': 'Pune', 'runtime': 'x'} with error:\n \n Please fix the error and try again."
```

- An empty error, so the model gets nothing to fix
- **Only `runtime: ToolRuntime` is safe:** LangChain hides it from the model and passes the runtime in (5.8)
- Why no error at definition? The class explanation: LangChain cannot know how the function will be used, and the same function might run in another framework where those names are not reserved
- Class demo: "Is Interstellar showing tonight, can you book two seats?" gave empty `content` and `tool_calls` with `book_seats` (movie Interstellar, two seats, middle row) **plus a `config` value the model tried to fill in**, a live reminder of why that name is off limits
- Fix: use a different name

✅ *Output: run on `langchain` 1.5.0 and 1.7.1 (same output apart from random message ids) against a local stand-in for the OpenAI API, which plays the model: it chooses the tool calls and writes the final words; the tools, LangChain's messages and the state are real.*

## 5.7 Four kinds of tool

- **Custom function:** your own `@tool` function
- **Built-in LangChain tool:** pre-built, such as Tavily web search
- **Server-side (provider) tool:** runs on the provider's servers, for example web search or a code interpreter in a chat product. You neither write nor run it
- **JSON-schema tool:** schema written directly as JSON, no Python function. Valid, but Pydantic is easier to read (5.5 shows a dict `args_schema`)

The server-side kind is the odd one out: when a chat product searches the web, that is not on your machine and not a tool you control.

## 5.8 `ToolRuntime`: what the tool sees that the model does not

- The model only sees the arguments a tool declares (its own reflection in a mirror)
- The tool itself can see more, through a `runtime` parameter

```python
from langchain.tools import ToolRuntime

@tool
def get_weather(location: str, runtime: ToolRuntime) -> str:
    """Get weather for a location."""
    return f"Sunny in {location}"

print(get_weather.args)
```

```output
{'location': {'title': 'Location', 'type': 'string'}}
```

- Only `location`: LangChain hides `runtime` by recognising the `ToolRuntime` annotation

What `runtime` holds (checked: these 9 fields on `langchain` 1.5.0):

| Field | What it holds | Use it for |
|---|---|---|
| **`state`** | the conversation so far, mutable. This conversation only | read history, custom state fields |
| **`context`** | immutable settings given when the agent is invoked (for example a paid plan). One invocation, pass it again on every call | user id, plan, permissions |
| **`store`** | long-term memory. Survives across conversations | preferences, saved facts |
| **`stream_writer`** | live progress updates ("searching..."). While the tool runs | progress for slow tools ([Ch11](11-runtime-and-human-in-the-loop.md), 11.10) |
| **`execution_info`** | thread ID, run ID, attempt number | logs, behaving differently on a retry |
| **`server_info`** | assistant ID, graph ID, authenticated user, when running on LangSmith Agent Server. `None` locally | data scoped to one assistant or user |
| **`config`** | the `RunnableConfig` | callbacks, tags, metadata |
| **`tool_call_id`** | the id of this tool call | the `ToolMessage` inside a `Command` (5.9), log correlation |
| **`tools`** | **every** tool registered on the agent. In 1.5.0, not in the docs table | debugging only |

- `execution_info` and `server_info` need `langgraph>=1.1.5` (or `deepagents>=0.5.0`)
- `stream_writer` works only inside a LangGraph run, such as an agent. Not on a bare `tool.invoke()`

**Reading state** (`runtime.state` is a dict, `messages` included):

```python
from langchain.messages import HumanMessage

@tool
def get_last_user_message(runtime: ToolRuntime) -> str:
    """Get the most recent message from the user."""
    for message in reversed(runtime.state["messages"]):
        if isinstance(message, HumanMessage):
            return message.content
    return "No user messages found"

print(get_last_user_message.args)            # the model sees no arguments at all
agent = create_agent(model, tools=[get_last_user_message])
result = agent.invoke({"messages": [{"role": "user", "content": "What did I just say?"}]})
print(result["messages"][2].content)          # the ToolMessage
```

```output
{}
What did I just say?
```

✅ *Output: run on `langchain` 1.5.0 and 1.7.1 (same output apart from random message ids) against a local stand-in for the OpenAI API, which plays the model: it chooses the tool calls and writes the final words; the tools, LangChain's messages and the state are real. Earlier, on 1.5.0: `execution_info` gave the thread id and attempt 1, and `server_info` was `None` (details at the end).*

- **Typing it:** `ToolRuntime[Context, State]`, context type first. `ToolRuntime[None, MyState]` when there is no context schema
  - If the agent gets a context, always type it. With a bare `ToolRuntime`, every tool call printed two Pydantic warnings (checked)
- **Steering with a `Command` that holds only a `ToolMessage`:** a tool that is called too early can answer "call `update_user_info` first" without changing any state (docs, Short-term memory)

```python
from langchain.messages import ToolMessage
from langgraph.types import Command
# CustomContext holds user_id; CustomState(AgentState) adds user_name: str
# update_user_info (docs) looks the user up and writes user_name with a Command

@tool
def greet(runtime: ToolRuntime[CustomContext, CustomState]) -> str | Command:
    """Use this to greet the user once you found their info."""
    user_name = runtime.state.get("user_name")
    if user_name is None:
        return Command(update={"messages": [ToolMessage(
            "Please call the 'update_user_info' tool first.", tool_call_id=runtime.tool_call_id)]})
    return f"Hello {user_name}!"

agent = create_agent(model, tools=[update_user_info, greet],
                     context_schema=CustomContext, state_schema=CustomState)
result = agent.invoke({"messages": [{"role": "user", "content": "Greet me"}]},
                      context=CustomContext(user_id="user_123"))
for m in result["messages"]:
    if m.type == "tool":
        print(f"{m.name:17} {m.content}")
```

```output
greet             Please call the 'update_user_info' tool first.
update_user_info  Successfully looked up user information
greet             Hello John Smith!
```

- The stand-in called `greet` too early and got the instruction, then `update_user_info` stored the name, and the second `greet` found it

> [!WARNING]
> **`runtime.tools` is not "what the model can see".** *Checked:* with middleware hiding a tool from the model, `runtime.tools` still listed it. It holds every registered tool, so never use it to make permission decisions.

**Migrating older code.** Older examples inject each piece on its own. The docs now recommend one `runtime: ToolRuntime` parameter.

| Older pattern | Now |
|---|---|
| `state: Annotated[dict, InjectedState]` | `runtime.state` |
| `store: Annotated[BaseStore, InjectedStore()]` | `runtime.store` |
| `tool_call_id: Annotated[str, InjectedToolCallId]` | `runtime.tool_call_id` |
| `get_runtime()` inside the tool | the `runtime` parameter |

- *Checked on 1.5.0:* all four older forms **still work**, and are hidden from the model
- **Docs vs package:** the docs' "previous pattern" writes `state: InjectedState` with no `Annotated[...]`
  - On 1.5.0 that breaks: `.args` raised `PydanticInvalidForJsonSchema`
  - The old form that worked was always `Annotated[dict, InjectedState]`
- Runtime in depth (context schemas, store, middleware): [Chapter 11](11-runtime-and-human-in-the-loop.md), 11.3 to 11.10

Every serious agent framework has some version of this. LangChain is the concrete example.

## 5.9 A tool with memory, `return_direct` and gating

**Memory with `runtime.store`**

```python
from langgraph.store.memory import InMemoryStore
from langchain.tools import ToolRuntime, tool
from langchain.agents import create_agent

loyalty_store = InMemoryStore()

@tool
def save_favorite_genre(customer_id: str, genre: str, runtime: ToolRuntime) -> str:
    """Save a customer's favorite movie genre for future visits."""
    runtime.store.put((customer_id, "preferences"), "favorite_genre", {"value": genre})
    return f"Got it! I'll remember you like {genre} movies."

@tool
def recall_favorite_genre(customer_id: str, runtime: ToolRuntime) -> str:
    """Recall a customer's favorite genre if previously saved."""
    result = runtime.store.get((customer_id, "preferences"), "favorite_genre")
    return f"Your favorite genre is {result.value['value']}" if result else "No saved preference."

agent = create_agent(model=model, tools=[save_favorite_genre, recall_favorite_genre], store=loyalty_store)

first = agent.invoke({"messages": [{"role": "user", "content": "I'm C42 and I love horror movies"}]})
later = agent.invoke({"messages": [{"role": "user", "content": "I'm C42. Which genre do I like?"}]})  # a new conversation
print(first["messages"][2].content)
print(later["messages"][2].content)
print(loyalty_store.get(("C42", "preferences"), "favorite_genre").value)
```

```output
Got it! I'll remember you like horror movies.
Your favorite genre is horror
{'value': 'horror'}
```

- Two separate conversations (no checkpointer, no `thread_id`): the second found the genre because it lives in the **store**

- Use a **tuple namespace**: `put((customer_id, "preferences"), key, value)`. The class write-up showed three loose arguments, but the reference notebook and assignment solution use the tuple form (store call checked)
- `InMemoryStore` is a dictionary in RAM. Nothing survives a restart. Production uses a database-backed store such as Postgres (the docs name `PostgresStore`, `MongoDBStore` and `RedisStore`)
- Scaling is a database question, not LangChain's
- General-purpose storage, not only chat history
- Using LangGraph's store inside LangChain is not mixing frameworks. LangChain is built on LangGraph

> [!WARNING]
> **`InMemorySaver` is not `InMemoryStore`.** In class 10 the demo first failed because the two were mixed up.
> - **`InMemorySaver`** (`langgraph.checkpoint.memory`) is a **checkpointer**: `create_agent(checkpointer=...)`. It keeps one conversation's state per `thread_id` ([Chapter 6](06-agents-and-memory.md)).
> - **`InMemoryStore`** (`langgraph.store.memory`) is a **store**: `create_agent(store=...)`. It keeps long-term data across conversations, read by tools through `runtime.store`.
> - Both are RAM only and vanish on restart.

- **The mentor's rule, "least moving parts":** use the store the agent already has before adding Redis or a separate database for a small feature. Every extra system is another thing to deploy, secure and debug

**`return_direct`**

- Sends a tool's raw output straight to the user, skipping the model's final pass
- Use it when the model rewording an output (a refund policy, say) could change its meaning
- Cannot be combined with a model double-check, because that puts the model back in the loop
- **The class's demo:** asked to "explain the refund policy in points", the model added advice that wasn't in the policy (contact customer support, check your booking details). With `return_direct=True` the policy came back word for word, and the second model call was skipped (fewer tokens)
- **Why it matters, the case the class cited:** *Moffatt v. Air Canada* (British Columbia Civil Resolution Tribunal, 2024 BCCRT 149, 14 Feb 2024)
  - Air Canada's website chatbot told a customer he could apply for a bereavement fare **after** travelling. The airline's own policy page said the opposite
  - Air Canada argued the chatbot was responsible for its own words. The tribunal rejected that and found the airline liable for negligent misrepresentation: CA$812.02, including CA$650.88 in damages
  - *Added by Claude:* the decision doesn't say whether the bot was generative AI; "AI chatbot" is the media's label. The lesson holds either way: **the company owns what its bot says**. Serve policy, legal and pricing text verbatim from a tool, and keep the model away from rewording it

```python
@tool(return_direct=True)
def refund_policy(x: str) -> str:
    """Return the refund policy text."""
    return "Refunds within 30 days."

agent = create_agent(model, tools=[refund_policy])
result = agent.invoke({"messages": [{"role": "user", "content": "Explain the refund policy in points"}]})
print([type(m).__name__ for m in result["messages"]])
print(result["messages"][-1].content)
```

```output
['HumanMessage', 'AIMessage', 'ToolMessage']
Refunds within 30 days.
```

- The run ended on the `ToolMessage`: the policy word for word, and the stand-in received only **one** model call
- The class did not show the syntax

- **The run ends with the tool's message.** `result["messages"][-1]` is the `ToolMessage`, not an `AIMessage` (checked). Code that reads "the last AI reply" must allow for this
- **Parallel calls are all or nothing.** All tools in the step run first. The agent stops only if **every** tool called in that step has `return_direct=True`
- **Mixed batch:** one `return_direct` tool plus one normal tool → the agent goes **back to the model** with every `ToolMessage` from the step

```mermaid
flowchart TD
    M[Model turn with tool calls] --> R[Run every tool in the step]
    R --> Q{Every tool called has<br/>return_direct=True?}
    Q -->|yes| E[END: the final messages are the ToolMessages]
    Q -->|no, mixed or none| B[Back to the model with all ToolMessages]
```

✅ *Earlier, on 1.5.0: one direct tool and two direct tools both ended on a `ToolMessage`; a direct tool plus a normal tool went back to the model (details at the end).*

- A `return_direct` tool can also update state by returning a `Command`. See "What a tool can return" below

**Gating a tool**

- Telling the model "do not use this tool" in the system prompt relies on the model obeying. **Removing the tool before the call does not**: a tool not in the list is not available
- That is done in middleware (`wrap_model_call`), taught in [Chapter 7](07-middleware.md), 7.4, with this chapter's VIP example and the class's state-versus-context bug
- Mentioning VIP status in the prompt does not make a VIP tool available either

### What a tool can return

| Return | What the model gets | Changes state? | Use when |
|---|---|---|---|
| `str` | a `ToolMessage` with that text | no | the result reads naturally as text |
| `dict` | a `ToolMessage` with the dict as a **JSON string** | no | the model should reason over named fields |
| `list` of content blocks | a `ToolMessage` with text **and** images (or other media) | no | screenshots, charts, files |
| `Command` | whatever `ToolMessage` you put inside it | **yes** | the tool must write to agent state |

```python
@tool
def get_weather_data(city: str) -> dict:
    """Get structured weather data for a city."""
    return {"city": city, "temperature_c": 22, "conditions": "sunny"}

@tool
def capture_screenshot() -> list[dict]:
    """Capture a screenshot of the current page."""
    return [
        {"type": "text", "text": "Screenshot of the current page:"},
        {"type": "image", "url": "https://example.com/page.png"},
    ]

weather = get_weather_data.invoke({"type": "tool_call", "id": "call_1", "name": "get_weather_data", "args": {"city": "Pune"}})
shot = capture_screenshot.invoke({"type": "tool_call", "id": "call_2", "name": "capture_screenshot", "args": {}})
print(repr(weather.content))
print([block["type"] for block in shot.content_blocks])
```

```output
'{"city": "Pune", "temperature_c": 22, "conditions": "sunny"}'
['text', 'image']
```

- Invoked with a full tool call, each tool returned its `ToolMessage`: the dict became a JSON **string**, the list became a text block and an image block

- **Multimodal returns:** the model must support the media you return (check its capabilities first). Block types: [Chapter 3](03-models-messages-and-parameters.md), 3.3 (multimodal input) and 3.4 (standard content blocks)
- MCP tools that return images or mixed content are converted the same way ([Chapter 12](12-mcp-in-langchain.md), 12.5)

**Returning a `Command` to update state**

```python
from langchain.agents import AgentState
from langchain.messages import ToolMessage
from langgraph.types import Command

class LangState(AgentState):
    preferred_language: str

@tool
def set_language(language: str, runtime: ToolRuntime) -> Command:
    """Set the preferred response language."""
    return Command(update={
        "preferred_language": language,
        "messages": [ToolMessage(f"Language set to {language}.",
                                 tool_call_id=runtime.tool_call_id)],
    })

agent = create_agent(model, tools=[set_language], state_schema=LangState)
result = agent.invoke({"messages": [{"role": "user", "content": "Reply in Hindi from now on"}]})
print(result["preferred_language"])
print(result["messages"][2].content)
```

```output
Hindi
Language set to Hindi.
```

- The new value is visible to later steps in the **same run** (and later turns, with a checkpointer)
- **The `ToolMessage` is required.** Every tool call in the history needs a matching `ToolMessage`, and a `Command` is not turned into one for you
  - Use `runtime.tool_call_id` for its id
- **Parallel calls writing one field need a reducer.** The model may call the same tool twice in one step

```python
from typing import Annotated
import operator

class TagState(AgentState):
    tags: Annotated[list, operator.add]   # without the reducer: InvalidUpdateError

@tool
def add_tag(tag: str, runtime: ToolRuntime) -> Command:
    """Tag the conversation."""
    return Command(update={"tags": [tag],
                           "messages": [ToolMessage(f"Tagged {tag}", tool_call_id=runtime.tool_call_id)]})

agent = create_agent(model, tools=[add_tag], state_schema=TagState)
result = agent.invoke({"messages": [{"role": "user", "content": "Tag this a and b"}]})   # two calls in one step
print(result["tags"])
```

```output
['a', 'b']
```

- The stand-in asked for `add_tag` twice in one step; the reducer joined both writes

- **`return_direct` + `Command`:** the tool updates state and the run ends. Same `ToolMessage` rule
- **`Command(graph=Command.PARENT)`** writes to the parent graph instead (multi-agent handoffs). LangChain does not insist on a `ToolMessage` there
  - But if you pass the tool call on to the next agent, pass its `ToolMessage` too, or that call stays unanswered ([Chapter 14](14-handoffs-skills-router-and-custom-workflows.md), 14.3)

> [!WARNING]
> **A `Command` without its `ToolMessage` crashes the run.** *Checked on 1.5.0:*
> - `ToolNode` raised `ValueError: Expected to have a matching ToolMessage in Command.update for tool 'bad_set_language', got: []`
> - Two parallel `Command`s writing a plain `tags` field raised `InvalidUpdateError: Can receive only one value per step`
> - With `Annotated[list, operator.add]` the result was `['a', 'b']`

✅ *Output: run on `langchain` 1.5.0 and 1.7.1 (same output apart from random message ids) against a local stand-in for the OpenAI API, which plays the model: it chooses the tool calls and writes the final words; the tools, LangChain's messages and the state are real. The two failures in the warning were checked earlier on 1.5.0 (details at the end).*

### Loading and calling tools

- **Dynamic tool calling:** the default. The model picks which available tool to use
- **Dynamic tool loading:** decide **before** the model is called which subset of a large set (class range 25 to 50 tools) to show it
- **Why it matters (class 10):**
  - **Tokens:** every bound tool's name, description and schema is sent on **every** model call. *Measured with a stand-in server:* one compact booking tool added 559 characters to the request; 50 of them added about 28,000 characters, roughly 7,000 tokens, before the user's question. The mentor's rough figure was about 500 tokens per real-world tool
  - **Accuracy:** many similar tools confuse the model
  - **Access:** a tool that is on the menu can be called. A free user's agent shouldn't even see the VIP lounge tool (gating, above)
  - **Tools that appear mid-run,** such as a newly connected MCP server, must be loaded at run time
- **The mentor's Claude observation:** a plain "hi" counted about 4,169 tokens; with many connectors switched on it rose to about 27,000–35,000. In his account the larger models load connector tools only when needed, while Haiku loaded them all. *Class observation, not checked here*
- MCP is not an alternative to loading. It is a packaged set of tools. Loading is about which tools, from any source, are exposed
- Two ways to load: filter tools registered up front ([Chapter 7](07-middleware.md), 7.4), or **register a tool at run time** with two middleware hooks ([Chapter 7](07-middleware.md), end of 7.4)

### Assignment questions on this chapter (Q18 to Q24)

- **Docstring as the tool's pitch to the model:** largely true. The model reads it to decide whether and when to call. Even a tool that is always the only option suffers from a poor docstring
- **Plain string vs `Command`:** a string only answers. A `Command` can write to agent state (key example: raise a customer's loyalty tier and store it for later tools). How to write one: "What a tool can return", above
- **`wrap_model_call` vs the system prompt:** the first removes the tool structurally. The second only asks
- **Headless tool:** per the key, the schema is registered on the server but execution happens on the client (a browser, for example) via interrupt and resume. Its example is browser geolocation. Not covered in the class material read so far
  - The Tools docs page describes a Python API for it, but that API is not in `langchain` 1.5.0 yet (the call raised `TypeError`, checked 2026-11-15)

### More questions from the class (class 10)

Rows not already covered above.

| Question | Answer |
|---|---|
| The OpenAI API stops my requests. Do I need a card? | Yes. OpenAI needs at least $5 of prepaid credit before the API works. Groq and OpenRouter are better for learning: free, rate-limited, no card |
| How do I switch a working setup to another provider? | Swap the model string (`groq:llama-3.3-70b` for `openai:gpt-5-mini`) and make sure the matching key is available. Nothing else changes |
| My `.env` key does not load, even with `load_dotenv()`. Why? | Usually mundane: a mismatched variable name, stray spaces, or the file not read from the working directory you expect |
| How do I manage a growing conversation context? | No single technique. Summarise older messages, drop old ones, or mix, chosen by results. Aim: best performance from the least context, since cost scales with tokens ([Ch 7](07-middleware.md), `SummarizationMiddleware`) |
| How do I build a tool for an internal service behind a VPN? | A tool is just an API call. If your code can call it, you can wrap it |
| Is model choice a one-time decision? | No. Compare candidate models before any production choice, and again later |

**Asked in the teaching part of classes 09–10 (25–26 Jul)**, rows not already covered above:

| Question | Answer |
|---|---|
| What does an `args_schema` add? | Field checks (limits, allowed values) run before your function does, and the model sees each field's description (5.5) |
| Doesn't a richer schema cost more tokens? | The mentor: a little, and it is worth it, because one wrong call costs a whole extra model call. *Added by Claude:* the cost that adds up is the number of tools: every bound tool is sent on every call (50 small tools ≈ 7,000 tokens, measured above) |
| Can a parameter be called `config` or `runtime`? | No. Both are reserved. Defining the tool works; calling it fails at run time (5.6) |
| Why a run-time error and not an error when the tool is defined? | The mentor: LangChain checks when the tool runs, because the same function may be used with other frameworks or decorators |
| Do LangChain's ready-made tools (Tavily) have limits? | Yes, your key's limits. The mentor: about 1,000 free calls, then paid. Check the provider's current pricing |
| Does a provider's web search run on my machine? | No. Server-side tools run on the provider's servers (Ch3, 3.4) |
| How long does `InMemoryStore` keep data? | Until the process stops. It lives in RAM |
| Besides the store, what is `runtime` for? | State, context, progress updates and execution info (5.8) |
| Does `return_direct` save tokens? | Yes. The second model call, which would reword the result, is skipped |
| Is `runtime` what picks the right 5 of 50 tools? | No. Choosing which tools the model sees is middleware's job (`wrap_model_call`, gating above, [Chapter 7](07-middleware.md)) |

**Learning advice from the same Q&A** (the mentor's view):

- AI coding assistants write as well as the prompt and context you give them. Knowing the basics (Pydantic validation, tool strategy, dynamic loading) is what makes them a multiplier
- Fundamentals first. Blogs and news give awareness, not a substitute for basics
- You need not master every cloud or framework in a job post. Ecosystems differ in detail, not philosophy. Going deep on one transfers to the others

*Source: `classes_transcription_summary/10`, the Q&A table. The other rows of that table are covered in 5.4 to 5.9.*

### Two whiteboard sketches (`Langchain-2-Updated.pdf`)

- **Cost of a tool call.** The board says the model is used **at least twice**: once to choose the tool and its arguments, once to summarise the tool's output. It marks each step as about **500 tokens** and adds that the code should have the least moving parts, because simple systems scale
  - ✅ *Verified (details in "How this chapter was checked").*
  - The "500 tokens" figure is the sketch's illustration, not a measurement
- **Refund policy.** The board sets a CineBot system prompt ("very helpful ... but we don't do refund") beside a "Refund Policy" box. My reading, from the sketch plus the class answer on `return_direct`: an exact rule such as a refund policy is safer as a tool whose output is returned directly (5.9) than as a line the model may reword

*Source: `Langchain-2-Updated.pdf`, text layer. The sketches have little text; the second item is my reading.*

> [!IMPORTANT]
> **🏭 In production**
> - Least privilege: give each agent only the tools its job needs; a read agent should not hold a delete tool
> - Every tool needs a timeout, a size cap on what it returns, and errors returned as text
> - Tools that write, send or charge must be idempotent or behind approval, because the model can call them twice
> - *Added by Claude.*

## 5.10 Interview corner

**What interviewers listen for:** you know the model only **requests** a tool and your code runs it, that the docstring is part of the prompt, and how you keep dangerous tools out of reach.

### 🟢 Basic

<details class="qa"><summary>1. What does <code>bind_tools</code> do?</summary>

- Tells the model which tools exist and their schemas
- It does **not** run anything
- *Stronger answer:* the model replies with a tool call (name, args, id) and empty content. Your code, or `create_agent`, must run it

</details>

### 🟡 Intermediate

<details class="qa"><summary>2. <code>content</code> vs <code>artifact</code> on a <code>ToolMessage</code>?</summary>

- Content goes to the model. Artifact is for your app
- *Stronger answer:* retrieval tools return the passage as content and the document id as artifact for citations

</details>

<details class="qa"><summary>3. How do you stop the model calling a tool it should not have?</summary>

- Remove it from the tool list before the call (`wrap_model_call`), not just a prompt instruction
- *Stronger answer:* do the same check again inside the tool, because defence in depth beats trust

</details>

### 🔴 Senior

<details class="qa"><summary>4. What is <code>ToolRuntime</code>?</summary>

- A parameter that gives the tool state, context, store and more, hidden from the model
- *Stronger answer:* `context` is per-invocation and immutable. `store` is long-term. `state` is this conversation

</details>

<details class="qa"><summary>5. Why does <code>InMemoryStore</code> not suit production?</summary>

- It lives in RAM and is lost on restart. Use a database-backed store

</details>

<details class="qa"><summary>6. Your agent has 60 tools and keeps picking the wrong one. How do you fix it?</summary>

- Better names and docstrings that say when **not** to use a tool; remove overlapping tools
- *Stronger answer:* show only relevant tools per request (`LLMToolSelectorMiddleware`, Ch9, or filtering in middleware, Ch7), or split into specialist subagents (Ch13)

</details>

<details class="qa"><summary>7. A tool must save the user's language for later turns. What does it return, and what can go wrong?</summary>

- A `Command(update={...})` with the new field **and** a `ToolMessage` carrying `runtime.tool_call_id`
- The field must exist in the agent's state schema
- Missing `ToolMessage` → `ValueError`. Two parallel writes to a plain field → `InvalidUpdateError`
- *Stronger answer:* give fields that parallel calls may write a reducer (`Annotated[list, operator.add]`), and use `Command.PARENT` only for handoffs to a parent graph

</details>

<details class="qa"><summary>8. The model calls a <code>return_direct</code> tool and a normal tool in the same turn. What happens?</summary>

- Both tools run
- The agent does **not** stop: it goes back to the model with both `ToolMessage`s
- It stops only when every tool called in that step has `return_direct=True`

</details>

<details class="qa"><summary>9. Why serve a refund policy through a <code>return_direct</code> tool instead of letting the model answer?</summary>

- The model rewords, summarises and adds "helpful" extras; with policy text that changes meaning
- `return_direct=True` returns the tool's text as is and skips the second model call
- *Stronger answer:* the company is liable for what its bot says (*Moffatt v. Air Canada*, 2024). Keep policy, legal and pricing text in one source of truth, serve it verbatim, and test that the agent routes those questions to the tool
- *Stronger answer:* if the exact wording matters (a policy text), set `parallel_tool_calls=False` or give that tool its own turn, so the batch cannot be mixed. *Added by Claude*

</details>

<details class="qa"><summary>10. A tool fetches any URL. What can go wrong, and how do you harden it?</summary>

- Huge pages, hangs, failures → timeouts, size caps, errors returned as text
- *Stronger answer:* prompt injection (treat output as data, no dangerous tools next to a web reader without approval) and SSRF (allow-list domains, block private IPs)

</details>

<details class="qa"><summary>11. An agent must give exact counts over a 300-page document. How do you design it?</summary>

- Don't paste the document into the context and ask the model to count: it is slow and costly, and the answer is unreliable
- A tool does the exact work (search, count, compute) and returns a small JSON result; `response_format` makes the final answer typed
- *Stronger answer:* the docs' own run shows both sides. `create_agent` with a fetch-everything tool answered `null`. Deep Agents got 258 and 181 because its harness saved the big result to a file and ran `grep` on it. Either way, exact work happens in code

</details>

> [!TIP]
> **🧩 Design question to practise:** *"Give an agent safe access to a company's ticketing system."* Cover which tools exist, their argument schemas, read vs write split, approval, and what the tool returns on error.

## 5.11 Added by Claude, not from the sources

Not in the course material. Established practice, but check current docs.

- **Never trust model-supplied arguments.** Validate them like user input: ids, amounts, paths, SQL. The model can be steered by injected text
- **Check permissions inside the tool.** Hiding a tool is a good first layer. The tool should still verify that this user may do this action
- **Keep secrets out of arguments.** Pass tokens and user ids through `runtime.context`, so the model never sees or invents them
- **Write docstrings like a job posting.** What it does, when to use it, when **not** to, and what the arguments mean. Vague docstrings are the top cause of wrong tool choice
- **Return errors as text.** Let the model read "not found" and adapt, instead of crashing the run ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md))
- **Fewer, sharper tools.** Accuracy of tool choice tends to drop as the list grows. That is the reason dynamic loading exists
- **Make side-effect tools safe to repeat** (idempotent), because loops and retries can call them twice
- **Structured returns cost tokens like text.** A returned `dict` is sent as a JSON string (checked), so return only the fields the model needs, not a whole API response

## Cheat sheet

```python
from dataclasses import dataclass
from langchain.tools import tool, ToolRuntime
from langchain.messages import ToolMessage
from langgraph.types import Command

@dataclass(frozen=True)
class Ctx:                                  # the agent gets context_schema=Ctx
    user_id: str

@tool
def get_order(order_id: str, runtime: ToolRuntime[Ctx]) -> str:
    """Look up one order by id. Do not use for refunds."""
    user = runtime.context.user_id          # app data the model never sees
    return f"order {order_id} for {user}"
model.bind_tools([get_order])               # model can now request it

# return: str | dict (sent as JSON) | list of content blocks | Command (writes state)
@tool
def set_tier(tier: str, runtime: ToolRuntime) -> Command:
    """Set the customer's loyalty tier."""
    return Command(update={"tier": tier,       # field must be in the state schema
        "messages": [ToolMessage(f"Tier set to {tier}", tool_call_id=runtime.tool_call_id)]})

@tool(return_direct=True)                   # ends the run only if EVERY tool in the step has it
def refund_policy() -> str:
    """Return the exact refund policy text."""
    return "Refunds within 30 days."
```

## Recap

- **Binding** = awareness only. The model **requests** a call. Your code or the agent **runs** it
- Result goes back as a `ToolMessage` with the same `tool_call_id`. `.content` for the model, `.artifact` for your app
- `@tool` takes name and docstring from the function. Override with arguments
- `args_schema` adds descriptions, limits, defaults. Field names must match the parameters
- Never name a parameter `config` or `runtime` (except `runtime: ToolRuntime`)
- `ToolRuntime` gives state, context, store, stream writer and more, hidden from the model
- A tool returns text, a dict (sent as JSON), content blocks, or a `Command`. A `Command` must carry its `ToolMessage`
- `return_direct` ends the run only when every tool called in that step has it
- Gate by **removing** tools, using context or a state schema. A prompt only asks
- Every bound tool is sent on every call (50 small tools ≈ 7,000 tokens): load only what the request needs
- Policy text goes out verbatim through `return_direct`. The company owns what its bot says (*Moffatt v. Air Canada*)
- `InMemorySaver` is a checkpointer, `InMemoryStore` is a store. Prefer the store you have to a new system
- Tools do the exact work (count, search, compute) and return **small** results. Cache by how fast the data changes; never cache errors

## Practice

1. `bind_tools()` on a simple function, `.invoke()`, inspect `response.tool_calls`. Remember nothing has executed
2. Call the real function yourself and send the result back as a `ToolMessage`
3. Build a `ToolMessage` with `.artifact` and confirm the model's answer never mentions it
4. Write a `@tool` with a clear docstring, then override its name and description and compare
5. Make an `args_schema` with a constraint and a default. Print `.args` with and without it
6. Give a tool a parameter called `config` and watch the failure when an agent calls it
7. Add `runtime: ToolRuntime` and print `.args` to confirm the model never sees it
8. Rebuild save and recall genre tools with `InMemoryStore` and prove memory survives two `.invoke()` calls
9. Assignment B1.1, B2.2, B3.1, B3.2: a table-availability tool, an order tool with `args_schema`, a dietary-preference memory pair, and a gated private-dining tool (GreenPlate). For B3.2 use context or a state schema, not a bare input key
10. Write `set_language` returning a `Command`. Remove the `ToolMessage` and read the `ValueError`
11. Give the model one `return_direct` tool and one normal tool in the same turn, and check which message ends the run
12. Pass `{"location": 5}` to a dict-schema tool and to a Pydantic-schema tool, and compare
13. Run the line-counting agent from 5.4 on a real text and check its numbers yourself with `grep -c`
14. Run the docs version and the `find_lines` version, and compare `usage_metadata["input_tokens"]` on the second model call
15. Add the 5.4 cache to a tool, ask the same question twice, and check the second answer makes no API call

## How this chapter was checked

- **Reorganised 2026-12-21:** old 5.7 ("Binding versus running, once more") removed: its point is made in 5.1 to 5.3; its class demo moved to 5.6 and the registered-tools check to 5.4. The gating code and the class's state-versus-context correction left 5.9 for [Chapter 7](07-middleware.md), 7.4, which teaches that middleware. Interview questions 2 and 3 were removed as duplicates of Chapter 1's. Sections are now 5.1 to 5.11 (old 5.8 to 5.12 became 5.7 to 5.11)
- **Output blocks (2026-12-21):** every `output` block comes from running its code on `langchain` 1.5.0 and 1.7.1 (`langchain-core` 1.9.6, `langchain-openai` 1.8.11), identical apart from random message ids, against a local stand-in for the OpenAI API that plays the model: scripted tool calls (also streamed in pieces), then a scripted final reply. Tools, `ToolMessage`s, the store, state updates and errors are real. `find_lines` downloaded the real Gutenberg file on 21 Dec 2026 and reproduced the docs' 258 and 181
- **Found while running them:** `config` is stripped from every tool call (direct or in an agent), while `runtime: str` works directly but fails inside an agent with an empty error; `StructuredTool` and `ToolException` do not import from `langchain.tools`; Gutenberg serves two copies of the book with different counts (258/181 and 260/207)
- Run offline for the additions: the `Args:` block with and without `parse_docstring=True`, `config` and `runtime` as plain arguments, and the registered-tools listing of a built agent
- Run offline with a stand-in model on `langchain` 1.4.7: the manual tool loop from 5.3, `ToolMessage` content and artifact, `@tool` name and description override, `args_schema` output, the `config` parameter failure, `runtime` hidden from `.args`, `InMemoryStore` with a tuple namespace, `return_direct`, and gating with both context and a state schema (plus the failing bare-input version)
- **Not run against a live model:** what a real model returns for `tool_calls`, Tavily, a real model reading an image tool result. Those are class or answer-key statements
- **Could not run:** headless tools. The Python API is not in `langchain` 1.5.0
- **Details by section** (moved here from the ✅ markers):
  - *5.6 Two names you cannot use: `config` and `runtime`:* Checked, and a refinement: `config` as a plain `str` argument defines fine and fails when called. **`runtime` as a plain `str` argument worked** (the call returned normally). What LangChain treats specially is a parameter **annotated as `ToolRuntime`**, which it hides from the model. Do not rely on a plain `runtime: str` working in other versions. Avoid both names
  - *Two whiteboard sketches (`Langchain-2-Updated.pdf`):* Checked* in [LLM Ch 6](../llm/02-the-agentic-loop-in-pure-python.md): one tool use took **2 model calls**
  - *Tools docs page merge (2026-11-15), on `langchain` 1.5.0, `langchain-core` 1.8.0, `langgraph` 1.2.22, with a scripted `GenericFakeChatModel` (no keys, no network):*
    - 5.4: a tool without type hints defined, with schema `{'x': {'title': 'X'}}`
    - 5.5: the dict `args_schema` showed its properties in `.args`. `invoke({"location": 5})` ran (no validation); the Pydantic schema raised `ValidationError`
    - 5.8: `ToolRuntime` dataclass fields listed (9, including `tools`). In an agent with a checkpointer: `get_last_user_message` returned `hello there`. `execution_info.thread_id` was `t-1`, `node_attempt` 1, `run_id` `None` (no tracing). `server_info` was `None`. `runtime.tools` listed a tool that middleware had hidden from the model
    - 5.8 migration: `Annotated[dict, InjectedState]`, `Annotated[BaseStore, InjectedStore()]`, `Annotated[str, InjectedToolCallId]` and `get_runtime()` all worked and were hidden from `.args`. A bare `state: InjectedState` raised `PydanticInvalidForJsonSchema` on `.args`
    - 5.9 returns: `str` → text; `dict` → JSON string; content-block list → `content_blocks` `['text', 'image']`. `Command` set `preferred_language`; the same without a `ToolMessage` raised `ValueError`. Parallel `Command`s on a plain list field raised `InvalidUpdateError`; with `operator.add` gave `['a', 'b']`
    - 5.9 `return_direct`: one and two direct calls ended on the `ToolMessage` (3 and 4 messages); direct + normal went back to the model (5 messages, last an `AIMessage`). `return_direct` + `Command` set `last_order_status` and ended on the `ToolMessage`
    - 5.8 `greet` steering (from the Short-term memory page): with a Pydantic `CustomContext(user_id="user_123")` and `CustomState.user_name`, a scripted model called `greet`, `update_user_info`, `greet`; the tool messages were the instruction, `Successfully looked up user information`, then `Hello John Smith!`
    - Headless: `tool(name=..., description=..., args_schema=...)` raised `TypeError: tool() got an unexpected keyword argument 'name'`; `langchain.tools` has no `HeadlessTool`
    - Cheat sheet additions ran inside an agent: `set_tier` set `tier` to `gold` (alongside two parallel `add_tag` calls → `['a', 'b']`), and `refund_policy` ended the run on its text. All new 5.x blocks were extracted from this file and run as written (the model swapped for the fake)
  - *Steering which tool, and how many (2026-11-15):* Checked on `langchain-openai` 1.8.0 (dummy key, no call): `tool_choice="any"` was sent as `"required"`, a tool name became `{"type": "function", "function": {"name": "get_weather"}}`, and `parallel_tool_calls=False` was passed through. A scripted model streamed the arguments as `{"lo`, `cation": "B`, `oston"}`; summing the chunks gave `get_weather {'location': 'Boston'}`. `get_weather.invoke(tool_call)` returned a `ToolMessage` with the call's id. **Not run:** a real model's parallel calls
  - *Class transcripts (25–26 Jul), added 2026-11-15, `langchain` 1.5.0, `langchain-openai` 1.8.0:* 50 booking tools with a Pydantic `args_schema` were bound and sent to a local stand-in server; the request's `tools` part was 559 characters for one tool and 27,990 for fifty (token figure is a ~4 characters per token estimate). The *Moffatt v. Air Canada* facts were web-checked; the mentor's Claude token counts were not
- **Moved from Chapter 1 on 2026-12-21** (tested then on `langchain` 1.5.0, `langgraph` 1.2.22, `langchain-openai` 1.8.0, Python 3.13, with scripted fake models and a local stand-in for the OpenAI API; no keys):
  - *Let the tool do the exact work (moved from Ch 1):* `find_lines` against a local copy of a small text: counts matched `grep -c` and `grep -n`; a host outside `ALLOWED_HOSTS` was refused and not cached; a second question on the same URL reused the download. The `GatsbyAnswer` agent returned a `GatsbyAnswer` in `structured_response`, and every request carried a `json_schema` `response_format`. The real Gutenberg file and the docs' 258 / 181 were **not** checked: the site isn't reachable from the test machine
  - *Caching tool results (moved from Ch 1):* the `get_fx_rate` cache with a fake clock (error not cached, normalised key hit, expiry after 600 s); the Redis call with `fakeredis`
- The 2026 review added the diagrams, 🏭 In production boxes, graded interview layout, extra senior and design questions and the cheat sheet. These are Added by Claude: standard engineering practice. Cheat-sheet APIs were checked against the installed `langchain` 1.4.7 signatures
- **Cheat sheet:** ran a `ToolRuntime` tool inside an agent and confirmed `runtime.context.user_id` reached the tool; `bind_tools` was constructed, not called. Ran on `langchain` 1.4.7 with a scripted fake chat model (no API keys, no network), so no real model call was made.
- **2026-12-23:** `get_order` in the cheat sheet is now typed, `ToolRuntime[Ctx]`. Run in an agent on `langchain` 1.5.0 and 1.7.1: no warning, against two Pydantic warnings per call with the bare form (5.8)

## Sources and further reading

- Live-Class-2026, `classes_summary/08 - 19 Jul - Inside the Model.md`
- Live-Class-2026, `classes_transcription_summary/08 - 19 Jul - LangChain - Inside the Model.md`
- Live-Class-2026, `classes_summary/10 - 26 Jul - Tools Deep Dive.md` and the matching `classes_transcription_summary/10`
- Live-Class-2026, `Weekend 05 - 25-26 Jul/` overview and folder READMEs, `Langchain-Tools.ipynb` (two Mermaid diagrams only), and the `Assignment & Questions/` notebooks
- Colab used in class (Student Reference, class 10): https://colab.research.google.com/drive/1KlOpWf5-KIwsA0UaqWH98eISyZZQphXD?usp=sharing
- Live-Class-2026, notebooks `02_03_environment_models_messages_student_notes.ipynb` and `Revision_Parts_1-4.ipynb` in `Weekend 04 - 18-19 Jul/07-08 - .../Notebook For Reference/`
- Section 5.11 is added by Claude and is not from these sources
- Live-Class-2026, `Student_Reference_Structured_Output_and_Tools.ipynb` and `Langchain_Till_Agents.ipynb` (Weekend 5). The `parse_docstring` and `runtime` findings are from testing
- LangChain docs: [Models](https://docs.langchain.com/oss/python/langchain/models), section "Tool calling" (read 2026-11-15), for "Steering which tool, and how many" in 5.1 and the `tool.invoke(tool_call)` shortcut in 5.3
- LangChain docs: [Tools](https://docs.langchain.com/oss/python/langchain/tools), read 2026-11-15 in full from its source, `langchain-ai/docs` commit `04d4d4a`, `src/oss/langchain/tools.mdx` plus its Python snippets in `src/snippets/code-samples/` (docs.langchain.com was blocked from this environment). Used for 5.4 names and type hints, 5.5 dict schema, the 5.8 runtime table and migration, "What a tool can return", the `return_direct` rules, and 7.2 runtime registration
- LangChain docs: [Short-term memory](https://docs.langchain.com/oss/python/langchain/short-term-memory), read 2026-11-15 from its source (commit `04d4d4a`), for the `ToolRuntime[Context, State]` typing and the `greet` steering example in 5.8
- Class recording transcripts, 25 Jul 2026 (Class 09) and 26 Jul 2026 (Class 10), uploaded by you; teaching part only: the refund-policy demo, the Air Canada case, the tool-count and Claude observations, the store mix-up and the class questions
- *Moffatt v. Air Canada*, 2024 BCCRT 149, web-checked 2026-11-15: [American Bar Association summary](https://www.americanbar.org/groups/business_law/resources/business-law-today/2024-february/bc-tribunal-confirms-companies-remain-liable-information-provided-ai-chatbot/), [CBS News](https://www.cbsnews.com/news/aircanada-chatbot-discount-customer)
- LangChain docs, [Quickstart](https://docs.langchain.com/oss/python/langchain/quickstart), read in full 2026-11-15: the Gatsby example, its warning and its sample results (5.4, moved from Chapter 1)
- Live-Class-2026, `Weekend 03 - 11-12 Jul/06 - 12 Jul - Introduction to LangChain/langchain_basics.py`, and the class 06 recording transcript (12 Jul 2026): the Gatsby agent, the caching TTLs and the Redis answer in 5.4, moved from Chapter 1
- Added by Claude: the `find_lines` fix and the cache rules in 5.4 (moved from Chapter 1), interview questions 12 and 13, the tool-size measurement, the `InMemorySaver`/`InMemoryStore` warning, interview question 11, and the answers marked as such in the class-questions table

Previous: [Chapter 4](04-structured-output.md) · Next: [Chapter 6, Agents and memory](06-agents-and-memory.md)
