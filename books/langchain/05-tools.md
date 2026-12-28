# Chapter 5: Tools

**Running example:** CineBot, the movie-ticket assistant from [Chapter 4](04-structured-output.md). There it learned to read booking requests. Here it learns to **do** things: check showtimes and book tickets.

> [!NOTE]
> **How to read this chapter**
> - **First read: 5.1 to 5.7.** That is all you need for everyday work
> - **Later: 5.8 to 5.14.** Settings and special cases. Come back when you need one
> - **In the output boxes,** a stand-in with scripted answers plays the model. The tools really run, and what LangChain does is real

## 5.1 What a tool is, and why a model needs one

Ask a model "Is Interstellar showing tonight?" and it can't know. A model only reads text and writes text. It can't open your cinema's schedule, and it can't book a seat.

**A tool is a Python function that the model may ask for.** The model is the brain, and tools are its hands.

| Without tools | With tools |
|---|---|
| Says "I can't check that", or makes something up | Asks for `check_showtimes`, reads the result, and answers from it |
| Can only talk about booking | Can ask your code to book |

If you can write a function for it, you can make it a tool: read a database, call an API, send an email, do a calculation.

## 5.2 Your first tool: `@tool`

**Step 1: write a normal function.** Here a small dictionary plays the cinema's schedule:

```python
SHOWS = {"Interstellar": "7:00 PM, 9:30 PM", "Dune: Part Two": "6:15 PM"}

def check_showtimes(movie_title: str) -> str:
    """Get tonight's showtimes for one movie."""
    return SHOWS.get(movie_title, f"{movie_title} is not showing tonight.")
```

**Step 2: put `@tool` on top.** That is the whole change:

```python
from langchain.tools import tool

@tool
def check_showtimes(movie_title: str) -> str:
    """Get tonight's showtimes for one movie."""
    return SHOWS.get(movie_title, f"{movie_title} is not showing tonight.")
```

`@tool` reads three things from your function and shows them to the model:

| Your code | What the model gets from it |
|---|---|
| `check_showtimes` | The tool's **name** |
| `"""Get tonight's showtimes..."""` | The **description**: what the tool does |
| `movie_title: str` | The **argument** it must send, and its type |

```python
print(check_showtimes.name)
print(check_showtimes.description)
print(check_showtimes.args)
```

```output
check_showtimes
Get tonight's showtimes for one movie.
{'movie_title': {'title': 'Movie Title', 'type': 'string'}}
```

The model **never sees the code inside** the function. The name, the description and the arguments are all it has to go on.

**Step 3: test the tool alone,** before any model uses it:

```python
print(check_showtimes.invoke({"movie_title": "Interstellar"}))
print(check_showtimes.invoke({"movie_title": "Titanic"}))
```

```output
7:00 PM, 9:30 PM
Titanic is not showing tonight.
```

- A tool is run with `.invoke({...})`: the argument names and their values
- Do this first, every time. Many "the agent is dumb" problems are really a tool that returns the wrong thing

## 5.3 Give the tool to an agent

An **agent** is a model that can use tools, look at the results, and go on until it can answer. You build one with `create_agent` ([Chapter 6](06-agents-and-memory.md) covers it fully):

```python
from langchain.agents import create_agent

cinebot = create_agent(model="openai:gpt-5-mini", tools=[check_showtimes])

result = cinebot.invoke({"messages": [{"role": "user", "content": "Is Interstellar showing tonight?"}]})
print(result["messages"][-1].content)
```

```output
Yes! Interstellar is showing tonight at 7:00 PM and 9:30 PM.
```

What happened in between? The agent returns the whole conversation, so you can look:

```python
def show(result):
    for m in result["messages"]:
        calls = [(c["name"], c["args"]) for c in getattr(m, "tool_calls", [])]
        print(f"{type(m).__name__:13}", calls or m.content)

show(result)
```

```output
HumanMessage  Is Interstellar showing tonight?
AIMessage     [('check_showtimes', {'movie_title': 'Interstellar'})]
ToolMessage   7:00 PM, 9:30 PM
AIMessage     Yes! Interstellar is showing tonight at 7:00 PM and 9:30 PM.
```

| Step | Who | What |
|---|---|---|
| `HumanMessage` | You | The question |
| `AIMessage` | The model | "Please run `check_showtimes` with Interstellar" |
| `ToolMessage` | Your tool | The result |
| `AIMessage` | The model | The final answer, written from the result |

So one question with one tool took **two model calls**: one to ask for the tool, one to write the answer.

## 5.4 What really happens: the model asks, your code runs

This is the most important idea in the chapter:

> **The model never runs a tool. It only asks for one. Your code runs it.**

The agent hides this, so do it by hand once.

```mermaid
sequenceDiagram
    participant C as Your code
    participant M as Model
    participant T as Your tool
    C->>M: question + list of tools
    M-->>C: "please run check_showtimes" (a tool call)
    C->>T: run it
    T-->>C: result
    C->>M: question + tool call + result
    M-->>C: final answer
```

**1. Tell the model which tools exist.** This is called **binding**:

```python
from langchain.chat_models import init_chat_model
from langchain.messages import HumanMessage, ToolMessage

model = init_chat_model("openai:gpt-5-mini")
model_with_tools = model.bind_tools([check_showtimes])

question = HumanMessage("Is Interstellar showing tonight?")
request = model_with_tools.invoke([question])
print("content:   ", repr(request.content))
print("tool_calls:", request.tool_calls)
```

```output
content:    ''
tool_calls: [{'name': 'check_showtimes', 'args': {'movie_title': 'Interstellar'}, 'id': 'call_30', 'type': 'tool_call'}]
```

- `content` is empty: there is no answer yet
- `tool_calls` holds the request: the tool's **name**, the **arguments** and an **id**
- **Nothing has run.** Binding only makes the model aware of the tool

**2. Run the tool yourself.**

```python
TOOLS = {"check_showtimes": check_showtimes}

call = request.tool_calls[0]
answer = TOOLS[call["name"]].invoke(call["args"])     # find the tool by the name the model gave
print(answer)
```

```output
7:00 PM, 9:30 PM
```

**3. Send the result back,** in a `ToolMessage` with the **same id**:

```python
tool_message = ToolMessage(content=answer, tool_call_id=call["id"])
final = model_with_tools.invoke([question, request, tool_message])
print(final.content)
```

```output
Yes! Interstellar is showing tonight at 7:00 PM and 9:30 PM.
```

- The id tells the model which request this result belongs to. It matters when it asked for several things at once
- Ask, run, send back: that is the **tool loop**. `create_agent` does it for you, as many times as needed. The same loop without LangChain is in [LLM, Chapter 6](../llm/02-the-agentic-loop-in-pure-python.md)
- **Shortcut:** give the tool the whole tool call, `check_showtimes.invoke(call)`, and you get the finished `ToolMessage` back

> [!WARNING]
> **Don't write one tool's name into the loop.** The class notebook always called `get_weather(...)`, even when the model asked for `set_password`, and got a `TypeError`. Look the tool up by name, as above.

## 5.5 What goes in: names, types and descriptions

The model chooses a tool and fills in its arguments using only what you wrote. So write it for the model.

**Give every argument a type.** Without one, the model must guess what to send:

```python
@tool
def without_type(ticket_count):
    """Book tickets."""

@tool
def with_type(ticket_count: int):
    """Book tickets."""

print(without_type.args)
print(with_type.args)
```

```output
{'ticket_count': {'title': 'Ticket Count'}}
{'ticket_count': {'title': 'Ticket Count', 'type': 'integer'}}
```

**Write a description that says when to use the tool:**

| Weak | Strong |
|---|---|
| `"""Get order."""` | `"""Look up one order's status by its id (format 'A-123'). Use for 'where is my order' questions. Do NOT use for refunds."""` |
| `"""Search."""` | `"""Search the web for recent news. Use only when the answer isn't in our own documents."""` |

A good description has four parts:

1. **What** it does
2. **When** to use it
3. **When not** to use it
4. What the **arguments** look like

If two tools could both fit a question, their descriptions aren't clear enough.

**Two naming rules:**

- Use names like `check_showtimes`, with no spaces. Some providers reject anything else
- Never call an argument `config` or `runtime`. LangChain uses those names itself (5.8)

## 5.6 What comes out: text, a `dict`, or an error as text

The model reads the result, and it can read plain text. So **no fixed format is needed**:

```python
@tool
def booking_as_text() -> str:
    """Show the booking."""
    return "2 tickets for Interstellar at 7:00 PM"

@tool
def booking_as_dict() -> dict:
    """Show the booking."""
    return {"movie": "Interstellar", "time": "7:00 PM", "tickets": 2}

for t in (booking_as_text, booking_as_dict):
    message = t.invoke({"type": "tool_call", "id": "1", "name": t.name, "args": {}})     # run it the way an agent does
    print(repr(message.content))
```

```output
'2 tickets for Interstellar at 7:00 PM'
'{"movie": "Interstellar", "time": "7:00 PM", "tickets": 2}'
```

- **Text** is fine for a simple result
- **A `dict`** is better for several values, because each one has a name. LangChain turns it into JSON text
- **A Pydantic form?** Return `form.model_dump()`, which is a `dict`
- **Return only what the model needs.** You pay for every word it reads, again on each later call

| Place | Fixed format? | Who reads it |
|---|---|---|
| What goes **into** a tool | **Yes:** names and types | Your Python code |
| What comes **out of** a tool | **No:** clear text or a `dict` | The model |
| The agent's **final answer** | **Only if your code uses it:** `response_format` ([Chapter 4](04-structured-output.md)) | Your code, or a person |

**When something goes wrong, return the problem as text.** Compare these two:

```python
@tool
def showtimes_crash(movie_title: str) -> str:
    """Get tonight's showtimes for one movie."""
    return SHOWS[movie_title]                          # Titanic is not in there: KeyError

@tool
def showtimes_safe(movie_title: str) -> str:
    """Get tonight's showtimes for one movie."""
    if movie_title not in SHOWS:
        return f"{movie_title} is not showing. Tonight we have: {', '.join(SHOWS)}."
    return SHOWS[movie_title]

for t in (showtimes_crash, showtimes_safe):
    agent = create_agent(model, tools=[t])
    try:
        result = agent.invoke({"messages": [{"role": "user", "content": "When is Titanic on?"}]})
        print(t.name, "->", result["messages"][-1].content)
    except KeyError as e:
        print(t.name, "-> the whole run stopped: KeyError", e)
```

```output
showtimes_crash -> the whole run stopped: KeyError 'Titanic'
showtimes_safe -> Sorry, Titanic isn't showing tonight. We have Interstellar and Dune: Part Two.
```

- An error **inside** a tool stops the whole agent, and the user gets nothing
- An error **returned as text** goes to the model, which can explain it or try something else
- The same trick guides the model: a tool that is called too early can return "Call `check_showtimes` first"

## 5.7 Rules belong inside the tool

Your cinema sells at most 10 tickets per booking. Where does that check go?

**Check at the place where the booking really happens.** If the agent books through a tool, that is **inside the tool**:

```python
BOOKINGS = []

@tool
def book_tickets(customer_name: str, movie_title: str, ticket_count: int) -> str:
    """Book movie tickets. Use the exact number the customer asked for."""
    if not 1 <= ticket_count <= 10:
        return (f"Not booked. {ticket_count} tickets is not allowed, the limit is 1 to 10. "
                "Ask the customer how many they want. Do not choose a number yourself.")
    BOOKINGS.append((customer_name, movie_title, ticket_count))      # the real booking
    return f"Booked {ticket_count} tickets for {customer_name}: {movie_title}"
```

Mayank asks for 15:

```python
cinebot = create_agent(model, tools=[check_showtimes, book_tickets])
result = cinebot.invoke({"messages": [{"role": "user", "content": "Book 15 tickets for Interstellar, I am Mayank"}]})
show(result)
print("Bookings:", BOOKINGS)
```

```output
HumanMessage  Book 15 tickets for Interstellar, I am Mayank
AIMessage     [('book_tickets', {'customer_name': 'Mayank', 'movie_title': 'Interstellar', 'ticket_count': 15})]
ToolMessage   Not booked. 15 tickets is not allowed, the limit is 1 to 10. Ask the customer how many they want. Do not choose a number yourself.
AIMessage     I can book at most 10 tickets at once. How many would you like?
Bookings: []
```

- The tool said no, **nothing was booked**, and the model asked Mayank
- A tool is normal Python code, so the model **can't skip** the check. "Maximum 10 tickets" in the prompt is only a request, and a model can ignore it

**One gap is left.** The message says "do not choose a number yourself", but that is also only a request. A model could still do this:

```python
result = cinebot.invoke({"messages": [{"role": "user", "content": "Book 15 tickets for Interstellar, I am Mayank"}]})
show(result)
print("Bookings:", BOOKINGS)
```

```output
HumanMessage  Book 15 tickets for Interstellar, I am Mayank
AIMessage     [('book_tickets', {'customer_name': 'Mayank', 'movie_title': 'Interstellar', 'ticket_count': 15})]
ToolMessage   Not booked. 15 tickets is not allowed, the limit is 1 to 10. Ask the customer how many they want. Do not choose a number yourself.
AIMessage     [('book_tickets', {'customer_name': 'Mayank', 'movie_title': 'Interstellar', 'ticket_count': 10})]
ToolMessage   Booked 10 tickets for Mayank: Interstellar
AIMessage     Done! I booked 10 tickets for you.
Bookings: [('Mayank', 'Interstellar', 10)]
```

10 passes the check, so it was booked, and Mayank never agreed to it. For anything that costs money or can't be undone, **stop and ask a person before the tool runs** ([Chapter 7](07-middleware.md), 7.6).

So there are three layers, and each catches something different:

| Layer | Catches | Example |
|---|---|---|
| **Types** on the arguments | The wrong shape | "fifteen" instead of `15` |
| **A check inside the tool** | A broken business rule | 15 tickets, a sold-out show |
| **Approval by a person** | An action nobody agreed to | 10 tickets for Mayank |

> [!CAUTION]
> **🔒 Never let a secret be an argument.** In class 08 a toy tool took `new_pass="admin123"`. That password is then in the prompt, in the model's reply, in your logs, and at the model's provider. And a web page or email the agent reads could tell it to change the password (**prompt injection**). Password changes belong in your own login page. *Added by Claude.*

> [!TIP]
> **First read done.** You can write a tool, give it to an agent, and keep your rules safe. Go on to [Chapter 6](06-agents-and-memory.md), and come back to the rest when you need it.

## 5.8 More control over the arguments

*Later reading.*

### Hints, limits and defaults: `args_schema`

The form from Chapter 4 also works for a tool's arguments:

```python
from typing import Literal
from pydantic import BaseModel, Field

class SeatInput(BaseModel):
    movie_title: str = Field(description="Exact movie title")
    seat_count: int = Field(gt=0, description="Number of seats")
    row: Literal["front", "middle", "back"] = Field(default="middle")

@tool(args_schema=SeatInput)
def reserve_seats(movie_title: str, seat_count: int, row: str) -> str:
    """Reserve seats for a movie."""
    return f"Reserved {seat_count} seat(s) for {movie_title} in the {row} row"

for name, details in reserve_seats.args.items():
    print(name, details)
print(reserve_seats.invoke({"movie_title": "Interstellar", "seat_count": 2}))
```

```output
movie_title {'description': 'Exact movie title', 'title': 'Movie Title', 'type': 'string'}
seat_count {'description': 'Number of seats', 'exclusiveMinimum': 0, 'title': 'Seat Count', 'type': 'integer'}
row {'default': 'middle', 'enum': ['front', 'middle', 'back'], 'title': 'Row', 'type': 'string'}
Reserved 2 seat(s) for Interstellar in the middle row
```

- The model now sees a description, a limit (`exclusiveMinimum: 0` means "more than 0"), the allowed rows and a default
- The field names must be **exactly** the function's argument names
- This costs a few more tokens (the class said 20 to 30). One wrong call costs more

**When the model breaks a limit,** the function doesn't run. The agent sends the error to the model, which tries again:

```python
agent = create_agent(model, tools=[reserve_seats])
show(agent.invoke({"messages": [{"role": "user", "content": "Reserve a seat for Interstellar"}]}))
```

```output
HumanMessage  Reserve a seat for Interstellar
AIMessage     [('reserve_seats', {'movie_title': 'Interstellar', 'seat_count': 0})]
ToolMessage   Error invoking tool 'reserve_seats' with kwargs {'movie_title': 'Interstellar', 'seat_count': 0} with error:
 seat_count: Input should be greater than 0
 Please fix the error and try again.
AIMessage     [('reserve_seats', {'movie_title': 'Interstellar', 'seat_count': 1})]
ToolMessage   Reserved 1 seat(s) for Interstellar in the middle row
AIMessage     Reserved 1 seat for you.
```

Good for the **model's** mistakes. For a limit on what the **user** asks, use a check inside the tool (5.7): this error only says "fix it", so the model may change the user's number.

### Descriptions from the docstring: `parse_docstring`

An `Args:` block in the docstring normally stays part of the tool's description. With `parse_docstring=True`, each line moves to its argument:

```python
def check_seats(movie_title: str, show_time: str) -> str:
    """Check free seats for a show.

    Args:
        movie_title: The exact title of the movie
        show_time: Show time in 24-hour format, e.g. '21:30'
    """
    return "12 seats free"

print(tool(check_seats).args["show_time"])
print(tool(check_seats, parse_docstring=True).args["show_time"])
```

```output
{'title': 'Show Time', 'type': 'string'}
{'description': "Show time in 24-hour format, e.g. '21:30'", 'title': 'Show Time', 'type': 'string'}
```

### Another name or description

Useful when you wrap someone else's function:

```python
@tool("book_seats", description="Book a seat. Use whenever a customer wants to book.")
def internal_reserve_v2(movie: str) -> str:
    """A short internal docstring."""
    return f"Booked {movie}"

print(internal_reserve_v2.name, "|", internal_reserve_v2.description)
```

```output
book_seats | Book a seat. Use whenever a customer wants to book.
```

### A schema written as JSON

`args_schema` also takes a plain JSON-schema `dict`, for example from an API's documentation. But **a `dict` schema checks nothing** when the tool runs:

```python
showtime_schema = {
    "type": "object",
    "properties": {"movie_title": {"type": "string", "description": "Exact movie title"}},
    "required": ["movie_title"],
}

@tool(args_schema=showtime_schema)
def showtimes_from_json(movie_title: str) -> str:
    """Get tonight's showtimes for one movie."""
    return f"Looking up {movie_title}"

print(showtimes_from_json.invoke({"movie_title": 5}))     # not text, but it runs
```

```output
Looking up 5
```

The docs present both ways as equal. Use Pydantic when you want the input checked.

### Two names you can't use: `config` and `runtime`

Both tools below are created without any error:

```python
@tool
def showtimes_a(movie_title: str, config: str) -> str:
    """Get showtimes."""
    return "7:00 PM"

@tool
def showtimes_b(movie_title: str, runtime: str) -> str:
    """Get showtimes."""
    return "7:00 PM"

try:
    showtimes_a.invoke({"movie_title": "Interstellar", "config": "x"})
except TypeError as e:
    print("TypeError:", e)
print(showtimes_b.invoke({"movie_title": "Interstellar", "runtime": "x"}))
```

```output
TypeError: showtimes_a() missing 1 required positional argument: 'config'
7:00 PM
```

- **`config`** is removed from every call, so the function never gets it
- **`runtime`** works when you call the tool yourself, but fails inside an agent, which fills in `runtime` itself. The model then gets an error message with no reason in it
- Only `runtime: ToolRuntime` is allowed, and it is useful (5.9)

## 5.9 `ToolRuntime`: what the tool can see but the model can't

*Later reading.* "Show my bookings." Who is "my"? The model shouldn't fill that in: it could guess wrong, or a user could ask for someone else's bookings. **Your app** knows who is logged in. `ToolRuntime` brings that into the tool, hidden from the model.

```python
from dataclasses import dataclass
from langchain.tools import ToolRuntime

@dataclass(frozen=True)
class Customer:
    customer_id: str

ORDERS = {"C42": "2 tickets for Interstellar", "C77": "1 ticket for Dune: Part Two"}

@tool
def my_bookings(runtime: ToolRuntime[Customer]) -> str:
    """Show the bookings of the logged-in customer."""
    return ORDERS.get(runtime.context.customer_id, "No bookings.")

print("The model sees these arguments:", my_bookings.args)

agent = create_agent(model, tools=[my_bookings], context_schema=Customer)
result = agent.invoke({"messages": [{"role": "user", "content": "Show my bookings"}]},
                      context=Customer(customer_id="C42"))          # from your login, not from the chat
print("The tool returned:", result["messages"][2].content)
```

```output
The model sees these arguments: {}
The tool returned: 2 tickets for Interstellar
```

- LangChain knows `runtime` by its type and hides it
- Write the context type in brackets, `ToolRuntime[Customer]`. Without it, every tool call printed two warnings (checked). With your own state class too: `ToolRuntime[Customer, MyState]`

**What `runtime` holds:**

| Part | What it is | Lasts | Use it for |
|---|---|---|---|
| **`context`** | Facts your app passes in. Can't be changed | One run | User id, plan, permissions |
| **`state`** | The conversation so far, and your own fields | One conversation | Reading earlier messages |
| **`store`** | Long-term memory | Across conversations | Preferences |
| **`stream_writer`** | Live progress messages | While the tool runs | Slow tools ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.10) |
| **`tool_call_id`** | The id of this request | One call | `Command` (5.11), logs |
| **`execution_info`** | Thread id, run id, attempt number | One run | Logs, retries |
| **`server_info`** | Assistant, graph and user, on LangSmith Agent Server. Otherwise `None` | | |
| **`config`** | Callbacks, tags, metadata | One run | Tracing |
| **`tools`** | **Every** tool of the agent, hidden ones too | | Debugging only, never permission checks |

- `stream_writer` works only inside an agent run, not with `tool.invoke(...)`
- `execution_info` and `server_info` need `langgraph>=1.1.5`

### Memory across conversations: `runtime.store`

```python
from langgraph.store.memory import InMemoryStore

@tool
def save_genre(genre: str, runtime: ToolRuntime[Customer]) -> str:
    """Save the customer's favorite movie genre."""
    runtime.store.put((runtime.context.customer_id, "preferences"), "genre", {"value": genre})
    return f"Saved: {genre}"

@tool
def recall_genre(runtime: ToolRuntime[Customer]) -> str:
    """Recall the customer's favorite movie genre."""
    item = runtime.store.get((runtime.context.customer_id, "preferences"), "genre")
    return item.value["value"] if item else "Nothing saved."

agent = create_agent(model, tools=[save_genre, recall_genre], context_schema=Customer, store=InMemoryStore())
rina = Customer(customer_id="C42")
first = agent.invoke({"messages": [{"role": "user", "content": "I love horror movies"}]}, context=rina)
later = agent.invoke({"messages": [{"role": "user", "content": "Which genre do I like?"}]}, context=rina)    # a new conversation
print(first["messages"][2].content)
print(later["messages"][2].content)
```

```output
Saved: horror
horror
```

- `(customer_id, "preferences")` is like a folder: every customer has their own
- `InMemoryStore` lives in RAM, so a restart empties it. Production uses a database (`PostgresStore`, `MongoDBStore`, `RedisStore`)
- **"Least moving parts"** (the mentor): use the store the agent already has before you add another system

> [!WARNING]
> **`InMemorySaver` is not `InMemoryStore`.** The class 10 demo first failed because of this mix-up.
> - **`InMemorySaver`** keeps **one conversation**: `create_agent(checkpointer=...)` ([Chapter 6](06-agents-and-memory.md))
> - **`InMemoryStore`** keeps facts **across conversations**: `create_agent(store=...)`

### Older code

| Older pattern | Now |
|---|---|
| `state: Annotated[dict, InjectedState]` | `runtime.state` |
| `store: Annotated[BaseStore, InjectedStore()]` | `runtime.store` |
| `tool_call_id: Annotated[str, InjectedToolCallId]` | `runtime.tool_call_id` |
| `get_runtime()` inside the tool | the `runtime` argument |

The old forms still work (checked on 1.5.0). The docs show `state: InjectedState` without `Annotated`, which breaks. More about runtime: [Chapter 11](11-runtime-and-human-in-the-loop.md), 11.3 to 11.10.

## 5.10 `return_direct`: the tool's text goes straight to the user

*Later reading.* Normally the model rewrites a tool's result in its own words. For a refund policy that is risky: a small change of words can change the meaning.

```python
@tool(return_direct=True)
def refund_policy() -> str:
    """Return the exact refund policy text."""
    return "Refunds up to 2 hours before the show. No refunds after that."

agent = create_agent(model, tools=[refund_policy])
show(agent.invoke({"messages": [{"role": "user", "content": "Explain the refund policy in points"}]}))
```

```output
HumanMessage  Explain the refund policy in points
AIMessage     [('refund_policy', {})]
ToolMessage   Refunds up to 2 hours before the show. No refunds after that.
```

- The run ends with the tool's own words. The second model call is skipped, which also saves tokens
- The last message is a `ToolMessage`, not an `AIMessage`. Code that looks for "the last AI message" must allow for that
- In class, without `return_direct`, the model added advice that wasn't in the policy

**Several tools in one step?** The agent stops only if **every** one of them has `return_direct=True`. Otherwise all results go back to the model.

> [!IMPORTANT]
> **The company owns what its bot says.** In *Moffatt v. Air Canada* (2024 BCCRT 149), the airline's chatbot told a customer he could ask for a bereavement fare **after** his trip. The real policy said the opposite. The tribunal held the airline responsible: CA$812.02. So serve policy, legal and price texts word for word from a tool.

## 5.11 Other things a tool can return

*Later reading.*

| Return | What the model gets | Use it when |
|---|---|---|
| Text or a `dict` | The text, or JSON text | Almost always (5.6) |
| A list of content blocks | Text and images | Screenshots, charts |
| A `Command` | The `ToolMessage` you put in it | The tool must also **change the agent's state** |

**Text and an image:**

```python
@tool
def seat_map() -> list[dict]:
    """Show the seat map."""
    return [{"type": "text", "text": "Seat map for 7:00 PM:"},
            {"type": "image", "url": "https://example.com/seats.png"}]

message = seat_map.invoke({"type": "tool_call", "id": "1", "name": "seat_map", "args": {}})
print([block["type"] for block in message.content_blocks])
```

```output
['text', 'image']
```

The model must be able to read images ([Chapter 3](03-models-messages-and-parameters.md), 3.3). MCP tools can return them too ([Chapter 12](12-mcp-in-langchain.md), 12.5).

### Changing the agent's state: `Command`

**State** is what the agent carries through one conversation. The messages are in it, and you can add your own fields:

```python
from langchain.agents import AgentState
from langgraph.types import Command

class CineState(AgentState):
    language: str

@tool
def set_language(language: str, runtime: ToolRuntime) -> Command:
    """Set the language for replies."""
    return Command(update={
        "language": language,                                                # the state field
        "messages": [ToolMessage(f"Language set to {language}.",             # what the model reads
                                 tool_call_id=runtime.tool_call_id)],
    })

agent = create_agent(model, tools=[set_language], state_schema=CineState)
result = agent.invoke({"messages": [{"role": "user", "content": "Reply in Hindi from now on"}]})
print(result["language"], "|", result["messages"][2].content)
```

```output
Hindi | Language set to Hindi.
```

- **Don't forget the `ToolMessage`.** Every request needs an answer. Without it: `ValueError: Expected to have a matching ToolMessage`
- **Two calls in one step that write the same field** raise `InvalidUpdateError`. Say how to join them with a **reducer**:

```python
from typing import Annotated
import operator

class TagState(AgentState):
    tags: Annotated[list, operator.add]          # the reducer: add the lists together

@tool
def add_tag(tag: str, runtime: ToolRuntime) -> Command:
    """Tag this conversation."""
    return Command(update={"tags": [tag],
                           "messages": [ToolMessage(f"Tagged {tag}", tool_call_id=runtime.tool_call_id)]})

agent = create_agent(model, tools=[add_tag], state_schema=TagState)
result = agent.invoke({"messages": [{"role": "user", "content": "It's a birthday, and we're a group"}]})
print(result["tags"])
```

```output
['birthday', 'group']
```

- `return_direct` works with a `Command` too
- `Command(graph=Command.PARENT)` writes to a parent graph, for handoffs between agents ([Chapter 14](14-handoffs-skills-router-and-custom-workflows.md), 14.3)

### Something for your app only: `artifact`

A `ToolMessage` has two parts. The model reads `content`. Your app can also use `artifact`:

```python
message = ToolMessage(content="Refunds up to 2 hours before the show.", tool_call_id="1",
                      artifact={"document": "policy.pdf", "page": 3})
print("The model reads:", message.content)
print("Your app can use:", message.artifact)
```

```output
The model reads: Refunds up to 2 hours before the show.
Your app can use: {'document': 'policy.pdf', 'page': 3}
```

Use it for a link to the source, for example. A `ToolMessage` also has a `status`: `"success"` or `"error"`.

## 5.12 Controlling the calls

*Later reading.*

### Force a tool, or allow only one at a time

By default the model decides: no tool, one, or several. You can change that:

| Setting for `bind_tools` | Effect | Use it when |
|---|---|---|
| `tool_choice="any"` | It must call some tool | The answer must come from a tool |
| `tool_choice="check_showtimes"` | It must call this tool | A fixed first step |
| `parallel_tool_calls=False` | At most one tool per turn (OpenAI, Anthropic) | The order matters |

```python
print(model.bind_tools([check_showtimes], tool_choice="any").kwargs["tool_choice"])
print(model.bind_tools([check_showtimes], tool_choice="check_showtimes").kwargs["tool_choice"])
```

```output
required
{'type': 'function', 'function': {'name': 'check_showtimes'}}
```

> [!WARNING]
> **Don't force a tool on an agent's main model.** If every turn must call a tool, the model never gets a turn to answer, and the loop may not end.

### Several tools in one step

If the questions don't depend on each other, most models ask for them together:

```python
agent = create_agent(model, tools=[check_showtimes])
show(agent.invoke({"messages": [{"role": "user", "content": "When are Interstellar and Dune: Part Two on?"}]}))
```

```output
HumanMessage  When are Interstellar and Dune: Part Two on?
AIMessage     [('check_showtimes', {'movie_title': 'Interstellar'}), ('check_showtimes', {'movie_title': 'Dune: Part Two'})]
ToolMessage   7:00 PM, 9:30 PM
ToolMessage   6:15 PM
AIMessage     Interstellar is on at 7:00 PM and 9:30 PM, Dune: Part Two at 6:15 PM.
```

Each request has its own id, and each `ToolMessage` carries the matching one.

### Streaming a tool call

While streaming, a tool call arrives in pieces. Add the pieces together to get the whole call:

```python
whole = None
for chunk in model_with_tools.stream("Is Interstellar showing tonight?"):
    for piece in chunk.tool_call_chunks:
        print(repr(piece["name"]), repr(piece["args"]))
    whole = chunk if whole is None else whole + chunk
print(whole.tool_calls[0]["args"])
```

```output
'check_showtimes' ''
None '{"mo'
None 'vie_title":'
None ' "Interstellar"}'
{'movie_title': 'Interstellar'}
```

### Async tools

Use `async def` for a tool that waits for a network. When the model asks for several, the waiting overlaps:

```python
import asyncio

@tool
async def free_seats(movie_title: str) -> str:
    """Count the free seats for a movie."""
    await asyncio.sleep(0.1)                     # stands for a slow network call
    return f"{movie_title}: 12 seats free"

print(asyncio.run(free_seats.ainvoke({"movie_title": "Interstellar"})))     # in a notebook: await free_seats.ainvoke(...)
```

```output
Interstellar: 12 seats free
```

Run the agent with `ainvoke` or `astream` too.

### Turn one kind of error into text: `ToolException`

Returning the problem as text (5.6) is the simple way. If the function is someone else's and raises an error, let the tool turn it into text:

```python
from langchain_core.tools import StructuredTool, ToolException

def lookup_booking(booking_id: str) -> str:
    """Find a booking by its id."""
    raise ToolException(f"Booking {booking_id} not found")

lookup = StructuredTool.from_function(
    lookup_booking, handle_tool_error=lambda e: f"{e}. Ask the customer for the right id.")
print(lookup.invoke({"booking_id": "X9"}))
```

```output
Booking X9 not found. Ask the customer for the right id.
```

- `handle_tool_error=True` returns only the error's own text
- For unexpected errors in all tools, use middleware ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md))

## 5.13 Many tools

*Later reading.*

### Where tools come from

| Kind | Example | Where it runs |
|---|---|---|
| Your own function | `check_showtimes` | Your machine |
| Ready-made LangChain tool | Web search: `from langchain_tavily import TavilySearch` | Your machine, calling a service |
| The provider's own tool | Web search inside a chat product | The provider's servers, out of your control |
| Tools from an MCP server | A packaged set of tools ([Chapter 12](12-mcp-in-langchain.md)) | The MCP server |

### Why not give the agent all of them?

- **Cost:** every tool's description is sent with **every** model call. *Measured:* 50 small tools added about 28,000 characters, roughly 7,000 tokens, before the user's question
- **Mistakes:** many similar tools confuse the model
- **Access:** a free user's agent shouldn't even see the VIP tool

**Two ideas with similar names:**

- **Dynamic tool calling:** the model picks from the tools it sees. This is normal
- **Dynamic tool loading:** **you** pick which tools it sees, before the call. Worth it at about 25 to 50 tools (class figure)

**To take a tool away, remove it.** "Don't use the VIP tool" in the prompt only asks. A tool that the agent doesn't have can't run. But a tool that you only **hide** from the model can still run if the model names it, so check the permission inside the tool too. The code is in [Chapter 7](07-middleware.md), 7.4.

> [!IMPORTANT]
> **🏭 In production.** *Added by Claude.*
> - Give each agent only the tools its job needs. An agent that reads shouldn't hold a delete tool
> - **Don't trust the arguments.** Check ids, amounts and paths like any user input. Check permissions again **inside** the tool, even if it is hidden from some users
> - Pass user ids and tokens through `runtime.context`, never as arguments
> - Give every tool a timeout and a size limit
> - Make tools that write, send or charge safe to run twice, because the model can call them twice

## 5.14 Let the tool do the exact work

*Later reading.* Models are bad at counting, exact lookups and maths, and they sound sure even when wrong. **Let Python do the exact work, and return a small result.**

### Example: counting in a whole book

The docs ask an agent three things about *The Great Gatsby*: how many lines contain "Gatsby", which line first has "Daisy", and a short summary. Their first tool downloads the whole novel and gives it to the model:

| Agent | Lines with "Gatsby" | First "Daisy" line |
|---|---|---|
| `create_agent` + a tool that returns the whole book | `null` | `null` |
| Deep Agents, same tool | 258 | 181 |

- The first agent refused to guess, because its prompt said so. That was right, but it had **no way to count**. It also sent the whole novel, about 50,000 words, with every later call
- Deep Agents saved the text to a file and searched it with `grep` ([Deep Agents book](../deep-agents/README.md))

**The simple fix:** a tool that counts and returns four small values. *Added by Claude.*

```python
import functools, urllib.error, urllib.request
from urllib.parse import urlparse

ALLOWED_HOSTS = {"www.gutenberg.org"}             # only sites you trust

@functools.lru_cache(maxsize=32)                   # download each address once
def download(url: str) -> str:
    if urlparse(url).hostname not in ALLOWED_HOSTS:
        raise ValueError(f"host not allowed: {url}")
    req = urllib.request.Request(url, headers={"User-Agent": "notes-demo/1.0"})
    with urllib.request.urlopen(req, timeout=60) as resp:
        return resp.read(5_000_000).decode("utf-8", errors="replace")      # size limit

@tool
def find_lines(url: str, text: str) -> dict:
    """Count the lines of a text file that contain `text`, and find the first one.
    Use for any question about counts or positions in a document."""
    try:
        lines = download(url).splitlines()
    except (ValueError, urllib.error.URLError) as e:
        return {"error": str(e)}
    hits = [n for n, line in enumerate(lines, start=1) if text in line]
    return {"total_lines": len(lines), "matching_lines": len(hits), "first_match": hits[0] if hits else None}

book = "https://www.gutenberg.org/files/64317/64317-0.txt"
print(find_lines.invoke({"url": book, "text": "Gatsby"}))
print(find_lines.invoke({"url": book, "text": "Daisy"}))
print(find_lines.invoke({"url": "http://169.254.169.254/secret", "text": "x"}))
```

```output
{'total_lines': 6407, 'matching_lines': 258, 'first_match': 6}
{'total_lines': 6407, 'matching_lines': 184, 'first_match': 181}
{'error': 'host not allowed: http://169.254.169.254/secret'}
```

- **258 and 181:** the same numbers as Deep Agents, counted in milliseconds from the real book
- The third call shows the **allow-list** at work. Without it, someone could make the agent open your company's internal addresses (this attack is called **SSRF**)
- A web page can also contain fake instructions for the model: [Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.12
- **Use one fixed source.** Gutenberg's other copy of the same book gives 260 and 207

For a checked final answer, add `response_format` ([Chapter 4](04-structured-output.md)) with fields such as `lines_with_gatsby: int | None`. The `None` lets the model say "I couldn't verify this".

*From the class:* the mentor didn't run the first version ("very costly"). The class file also uses a `checkpointer` it never creates, which gives a `NameError`.

### Caching: don't ask twice

In class the same Tokyo question, asked twice, made a second tool call. **Caching** means keeping a result for a while. How long depends on how fast the data changes:

| Data | Keep it for |
|---|---|
| Stock prices | Don't cache |
| Currency rates | About 10 minutes |
| Weather | Hours, up to a day |
| Fixed lists | Days or longer |

`@tool` has no setting for this. You write it inside the tool:

```python
import time

_cache = {}
api_calls = 0

def ask_rates_api(base, quote):                       # stands for a real rates service
    global api_calls
    api_calls += 1
    if quote == "XXX":
        raise ConnectionError("rates service timed out")
    return f"1 {base} = 84.2 {quote}"

@tool
def get_rate(base: str, quote: str) -> str:
    """Current exchange rate between two currency codes, e.g. base='USD', quote='INR'."""
    key = (base.strip().upper(), quote.strip().upper())          # 'usd ' and 'USD' are the same question
    if key in _cache and time.monotonic() - _cache[key][0] < 600:    # younger than 10 minutes
        return _cache[key][1]
    try:
        value = ask_rates_api(*key)
    except ConnectionError as e:
        return f"Rate lookup failed: {e}"                        # an error is never stored
    _cache[key] = (time.monotonic(), value)
    return value

for base, quote in [("usd ", "inr"), ("USD", "INR"), ("USD", "XXX"), ("USD", "XXX")]:
    print(get_rate.invoke({"base": base, "quote": quote}))
print("Calls to the service:", api_calls)
```

```output
1 USD = 84.2 INR
1 USD = 84.2 INR
Rate lookup failed: rates service timed out
Rate lookup failed: rates service timed out
Calls to the service: 3
```

- The second INR answer came from the cache. The failing call was tried both times
- **Never cache an error.** Otherwise one short outage is repeated for 10 minutes
- **Several servers?** A `dict` lives in one process. Use a shared cache such as Redis: `r.set("fx:USD:INR", value, ex=600)` removes the entry by itself after 10 minutes

✅ *All output boxes in 5.2 to 5.14: run on `langchain` 1.5.0 and 1.7.1 with the same result.*

## 5.15 Questions from the class

Only the ones not answered above.

| Question | Answer |
|---|---|
| Why does a wrong argument name (`config`) fail only when the tool runs, not when I create it? | LangChain can't know how you will use the function. The same function may be used with another framework |
| The OpenAI API stops my requests. Do I need a card? | Yes, OpenAI needs prepaid credit (at least $5, said in class). Groq and OpenRouter have free, limited use without a card |
| How do I switch to another provider? | Change the model string, for example to `groq:llama-3.3-70b`, and set that provider's key |
| My `.env` key doesn't load. Why? | Usually a misspelled name, extra spaces, or the file is in another folder |
| Do ready-made tools like Tavily have limits? | Yes, those of your key. The mentor said about 1,000 free calls. Check the current price |
| How do I build a tool for a service behind a VPN? | If your code can call it, you can wrap it as a tool |
| What is a "headless" tool? | The server knows the tool, but the user's browser runs it, for example to read the location. The docs describe a Python API for it that `langchain` 1.5.0 doesn't have yet |
| Is choosing a model a one-time decision? | No. Compare models before production, and again later |

- *Class observation, not checked:* a plain "hi" to Claude counted about 4,169 tokens, and with many connectors switched on 27,000 to 35,000
- *The mentor's advice:* learn the basics first. They are what make an AI coding assistant useful, and they carry over from one framework to the next

## 5.16 Interview corner

**What interviewers listen for:** the model only **requests** a tool and your code runs it, the description is part of the prompt, and rules live in code.

### 🟢 Basic

<details class="qa"><summary>1. What does <code>bind_tools</code> do?</summary>

- Tells the model which tools exist. It does **not** run anything
- *Stronger answer:* the model replies with a tool call (name, arguments, id) and empty content. Your code, or `create_agent`, runs the tool and sends back a `ToolMessage` with the same id

</details>

### 🟡 Intermediate

<details class="qa"><summary>2. <code>content</code> vs <code>artifact</code> on a <code>ToolMessage</code>?</summary>

- The model reads `content`. `artifact` is for your app
- *Stronger answer:* a search tool returns the passage as content and the document id as artifact, so the app can link the source

</details>

<details class="qa"><summary>3. How do you stop the model from calling a tool it should not have?</summary>

- Remove the tool from the list before the call (`wrap_model_call`), not just a line in the prompt
- *Stronger answer:* check the permission again inside the tool

</details>

<details class="qa"><summary>4. At most 10 tickets per booking. Where do you put this rule?</summary>

- Inside the booking tool, before it books. The prompt only asks, and the model can ignore it
- *Stronger answer:* return the problem as text and tell the model to ask the customer. The model could still try again with 10, so add an approval step before anything that costs money

</details>

### 🔴 Senior

<details class="qa"><summary>5. What is <code>ToolRuntime</code>?</summary>

- An argument that gives the tool context, state, store and more, hidden from the model
- *Stronger answer:* `context` is for one run and can't change, `state` is this conversation, `store` is long-term. User ids belong in `context`, never in the arguments

</details>

<details class="qa"><summary>6. Why is <code>InMemoryStore</code> not for production?</summary>

- It lives in RAM and is lost on restart. Use a store backed by a database

</details>

<details class="qa"><summary>7. Your agent has 60 tools and keeps picking the wrong one. How do you fix it?</summary>

- Better names and descriptions that say when **not** to use a tool. Remove overlapping tools
- *Stronger answer:* show only the relevant tools per request (`LLMToolSelectorMiddleware`, Chapter 9, or your own filter, Chapter 7), or split the work among subagents (Chapter 13)

</details>

<details class="qa"><summary>8. A tool must save the user's language for later turns. What does it return, and what can go wrong?</summary>

- A `Command` with the new field **and** a `ToolMessage` with `runtime.tool_call_id`. The field must be in the agent's state schema
- Without the `ToolMessage`: `ValueError`. Two calls writing one plain field: `InvalidUpdateError`
- *Stronger answer:* add a reducer to fields that several calls may write

</details>

<details class="qa"><summary>9. The model calls a <code>return_direct</code> tool and a normal tool in the same turn. What happens?</summary>

- Both run, and the agent goes back to the model with both results. It stops only when every tool in that step has `return_direct=True`

</details>

<details class="qa"><summary>10. Why serve a refund policy through a <code>return_direct</code> tool?</summary>

- The model rewords and adds "helpful" extras. With policy text, that changes the meaning
- *Stronger answer:* the company is responsible for what its bot says (*Moffatt v. Air Canada*, 2024). Test that such questions reach the tool, and set `parallel_tool_calls=False` so it isn't mixed with other tools

</details>

<details class="qa"><summary>11. A tool fetches any web address. What can go wrong, and how do you make it safe?</summary>

- Huge pages, long waits and failures: size limits, timeouts, errors returned as text
- *Stronger answer:* prompt injection (treat the page as data, and no dangerous tools next to it without approval) and SSRF (allow only trusted sites, block internal addresses)

</details>

<details class="qa"><summary>12. An agent must give exact counts over a 300-page document. How do you design it?</summary>

- Don't give the document to the model and ask it to count: slow, costly and unreliable
- A tool counts and returns a small result. `response_format` makes the final answer a checked form
- *Stronger answer:* allow "not verified" as an answer, so the model doesn't invent a number

</details>

> [!TIP]
> **🧩 Design question to practise:** *"Give an agent safe access to a company's ticketing system."* Cover which tools exist, their arguments, reading vs writing, approval, and what a tool returns on an error.

## Cheat sheet

```python
from langchain.agents import create_agent
from langchain.tools import tool, ToolRuntime

@tool                                             # name, docstring and types go to the model
def book_tickets(movie_title: str, ticket_count: int) -> str:
    """Book movie tickets. Use the exact number the customer asked for."""
    if not 1 <= ticket_count <= 10:               # rules live here, not in the prompt
        return "Not booked: the limit is 1 to 10. Ask the customer."      # errors as text
    return f"Booked {ticket_count} for {movie_title}"

book_tickets.invoke({"movie_title": "Dune", "ticket_count": 2})           # test it alone first
agent = create_agent("openai:gpt-5-mini", tools=[book_tickets])           # runs the tool loop for you

# later reading
# @tool(args_schema=Form)            hints, limits and defaults for the arguments
# @tool(return_direct=True)          the tool's text goes straight to the user
# runtime: ToolRuntime[Ctx]          hidden from the model: .context .state .store
# return Command(update={...})       change the state; must include a ToolMessage
# model.bind_tools([...])            the model can ask, but nothing runs
```

## Recap

- A tool is a Python function the model may **ask** for. **Your code** runs it
- `@tool` sends the function's name, docstring and argument types to the model, never the code
- The loop: the model asks → your code runs the tool → the result goes back as a `ToolMessage` with the same id → the model answers. `create_agent` does it for you
- The description says what the tool does, when to use it, and when not to
- Return clear text or a `dict`, only what the model needs. Return errors as text too
- Business rules go **inside the tool**. Money and actions you can't undo also need a person's approval
- User ids come from `runtime.context`, never from the model
- Let tools do the exact work, such as counting and maths

## Practice

**After the first read:**

1. Write `check_showtimes` with `@tool`, print its name, description and arguments, and test it with `.invoke`
2. Give it to an agent, and print the messages. Find the request and the result
3. Do the same by hand with `bind_tools` and a `ToolMessage` (5.4)
4. Change the description to `"""Movies."""`, and see whether the model still chooses the tool
5. Make a tool crash, then return the same problem as text, and compare
6. Write `book_tickets` with the limit of 10, and ask for 15

**After the later sections:**

7. Add an `args_schema` with a limit and a default (5.8)
8. Name an argument `config`, and read the error (5.8)
9. Write `my_bookings` with `ToolRuntime`, and run it for two customers (5.9)
10. Save and recall a genre in two separate conversations (5.9)
11. Return a `Command` without its `ToolMessage`, and read the `ValueError` (5.11)
12. Count words in a real text with a tool, and check with `grep -c` (5.14)
13. Assignment B1.1, B2.2, B3.1, B3.2 (GreenPlate): a table-availability tool, an order tool with `args_schema`, a dietary-preference memory pair, and a hidden private-dining tool

## How this chapter was checked

- **Rewritten for a first read (2026-12-26).** New order, CineBot in every example, repeats removed. Old section → new section: 5.1 → 5.4 and 5.12 (forcing, parallel, streaming) · 5.2 → 5.4 and 5.11 (artifact) · 5.3 → 5.4 · 5.4 → 5.2, 5.5, 5.8 (docstring, name), 5.12 (async, errors), 5.14 (Gatsby, caching) · 5.5 and 5.6 → 5.8 · 5.7 → 5.13 · 5.8 → 5.9 · 5.9 → 5.9 (store), 5.10, 5.11, 5.13 (gating, loading), 5.15 (questions) · 5.10 → 5.16 · 5.11 → 5.7 and 5.13. New: 5.7 (rules inside the tool)
- **Output boxes:** all Python code except the cheat sheet was run from top to bottom on `langchain` 1.5.0 and 1.7.1, with identical output. A local stand-in for the OpenAI API played the model with scripted answers; no real model was used. The tools, messages, state, store and errors are real. `find_lines` downloaded the real book from Gutenberg
- **Not checked with a real model:** which tool it picks, how it reacts to "Not booked", and whether it asks or tries 10. Both 5.7 runs are scripted to show what is possible
- **Checked earlier, on `langchain` 1.5.0:**
  - All nine parts of `ToolRuntime`; `server_info` was `None` outside a server; `runtime.tools` listed a tool that middleware had hidden
  - The four older forms worked and were hidden from the model; a bare `state: InjectedState` raised `PydanticInvalidForJsonSchema`
  - A `Command` without its `ToolMessage` raised `ValueError`; two writes to a plain field raised `InvalidUpdateError`
  - `return_direct`: one or two direct tools ended the run; a direct tool plus a normal one went back to the model
  - `runtime: str` inside an agent gave an error message with no reason in it
  - A bare `ToolRuntime` in an agent with a context printed two Pydantic warnings per call; the typed form none
  - The cache entry ran out after 600 seconds (fake clock), also in Redis (`fakeredis`)
  - Tool size: 559 characters for one tool in the request, 27,990 for fifty. Tokens are an estimate (4 characters each)
  - The headless-tool call from the docs raised `TypeError`
- **From the class or the docs, not run:** Tavily, prices and free limits, the Claude token counts, the docs' own Gatsby results
- Everything marked *Added by Claude*, 5.7, the interview levels and the design question are not from the course

## Sources and further reading

- Live-Class-2026, `classes_summary/08 - 19 Jul - Inside the Model.md`
- Live-Class-2026, `classes_transcription_summary/08 - 19 Jul - LangChain - Inside the Model.md`
- Live-Class-2026, `classes_summary/10 - 26 Jul - Tools Deep Dive.md` and the matching `classes_transcription_summary/10`
- Live-Class-2026, `Weekend 05 - 25-26 Jul/` overview and folder READMEs, `Langchain-Tools.ipynb` (two Mermaid diagrams only), and the `Assignment & Questions/` notebooks
- Colab used in class (Student Reference, class 10): https://colab.research.google.com/drive/1KlOpWf5-KIwsA0UaqWH98eISyZZQphXD?usp=sharing
- Live-Class-2026, notebooks `02_03_environment_models_messages_student_notes.ipynb` and `Revision_Parts_1-4.ipynb` in `Weekend 04 - 18-19 Jul/07-08 - .../Notebook For Reference/`
- Live-Class-2026, `Student_Reference_Structured_Output_and_Tools.ipynb` and `Langchain_Till_Agents.ipynb` (Weekend 5). The `parse_docstring` and `runtime` findings are from testing
- LangChain docs: [Models](https://docs.langchain.com/oss/python/langchain/models), section "Tool calling" (read 2026-11-15), for forcing and streaming tools in 5.12 and the `tool.invoke(tool_call)` shortcut in 5.4
- LangChain docs: [Tools](https://docs.langchain.com/oss/python/langchain/tools), read 2026-11-15 in full from its source, `langchain-ai/docs` commit `04d4d4a`, `src/oss/langchain/tools.mdx` plus its Python snippets in `src/snippets/code-samples/` (docs.langchain.com was blocked from this environment). Used for names and types (5.5), the `dict` schema (5.8), `ToolRuntime` and older code (5.9), `return_direct` (5.10) and what a tool can return (5.11)
- LangChain docs: [Short-term memory](https://docs.langchain.com/oss/python/langchain/short-term-memory), read 2026-11-15 from its source (commit `04d4d4a`), for the `ToolRuntime[Context, State]` typing in 5.9 and the "call another tool first" idea in 5.6
- Class recording transcripts, 25 Jul 2026 (Class 09) and 26 Jul 2026 (Class 10), uploaded by you; teaching part only: the refund-policy demo, the Air Canada case, the tool-count and Claude observations, the store mix-up and the class questions
- *Moffatt v. Air Canada*, 2024 BCCRT 149, web-checked 2026-11-15: [American Bar Association summary](https://www.americanbar.org/groups/business_law/resources/business-law-today/2024-february/bc-tribunal-confirms-companies-remain-liable-information-provided-ai-chatbot/), [CBS News](https://www.cbsnews.com/news/aircanada-chatbot-discount-customer)
- LangChain docs, [Quickstart](https://docs.langchain.com/oss/python/langchain/quickstart), read in full 2026-11-15: the Gatsby example, its warning and its sample results (5.14)
- Live-Class-2026, `Weekend 03 - 11-12 Jul/06 - 12 Jul - Introduction to LangChain/langchain_basics.py`, and the class 06 recording transcript (12 Jul 2026): the Gatsby agent, the caching TTLs and the Redis answer in 5.14
- Added by Claude: 5.7 (built on the class's ticket limit), the `find_lines` fix and the cache rules in 5.14, the tool-size measurement, and the `InMemorySaver`/`InMemoryStore` warning

Previous: [Chapter 4](04-structured-output.md) · Next: [Chapter 6, Agents and memory](06-agents-and-memory.md)
