# Chapter 6: Agents and memory

**Running example:** CineBot, the movie-ticket assistant. It got its tools in [Chapter 5](05-tools.md). Here it becomes a full agent: it works through several steps, and it **remembers**.

> [!NOTE]
> **How to read this chapter**
> - **First read: 6.1 to 6.7.** That is all you need for everyday work
> - **Later: 6.8 to 6.15.** Settings and special cases. Come back when you need one
> - **In the output boxes,** a stand-in with scripted answers plays the model. The tools, the memory and the messages are real

## 6.1 What an agent is

A plain model answers once. An **agent** can take several steps before it answers:

| | Plain model | Agent |
|---|---|---|
| "Is Interstellar on tonight? If yes, book 2 seats" | One reply. It can't look anything up | Checks the showtimes, then books, then answers |
| Who decides the next step? | You, in your code | The model, after each result |

**Agent = model + harness.** The model decides. The **harness** is everything around it: the tools, the instructions, the memory and the loop that keeps it going.

![Agent = model + harness (LangChain docs): the model sits inside a harness of system prompt, tools, context, memory, skills and subagents](images/agent_model_harness.svg)

The harness has one job: give the model **the right information at the right time**.

**You don't need an agent for everything.** If one model call is enough, for example to translate a text or fill in a form ([Chapter 4](04-structured-output.md), 4.2), use the plain model. It is cheaper and easier to control.

## 6.2 Build one: `create_agent`

First, two tools, as in Chapter 5:

```python
from langchain.tools import tool

SHOWS = {"Interstellar": "7:00 PM, 9:30 PM", "Dune: Part Two": "6:15 PM"}

@tool
def check_showtimes(movie_title: str) -> str:
    """Get tonight's showtimes for one movie."""
    return SHOWS.get(movie_title, f"{movie_title} is not showing tonight.")

@tool
def book_tickets(customer_name: str, movie_title: str, ticket_count: int) -> str:
    """Book movie tickets. Use the exact number the customer asked for."""
    if not 1 <= ticket_count <= 10:
        return "Not booked. The limit is 1 to 10 tickets. Ask the customer how many they want."
    return f"Booked {ticket_count} tickets for {customer_name}: {movie_title}"
```

Then the agent. You give it three things:

```python
from langchain.agents import create_agent

cinebot = create_agent(
    model="openai:gpt-5-mini",
    tools=[check_showtimes, book_tickets],
    system_prompt="You are CineBot, a friendly movie-ticket assistant. Never guess a showtime: check it.",
)
```

| Argument | What it is |
|---|---|
| `model` | The brain: `"provider:model"` |
| `tools` | What it can do. The list may be empty |
| `system_prompt` | Its role and rules. The model gets it with every call |

**Run it.** You send messages, and you get messages back:

```python
question = "Is Interstellar on tonight? If yes, book 2 seats. I am Priya."
result = cinebot.invoke({"messages": [{"role": "user", "content": question}]})

print(result["messages"][-1].text)          # the last message is the answer
```

```output
Yes, at 7:00 PM and 9:30 PM. I booked 2 tickets for you, Priya.
```

- `result["messages"]` is the **whole conversation**. The answer is the last one, `[-1]`
- Use `.text`, not `.content`. For some models `.content` is a list of parts instead of text
- With `response_format`, the filled-in form is in `result["structured_response"]` ([Chapter 4](04-structured-output.md), 4.3)

## 6.3 The loop: what happens inside

Look at all the messages from that run:

```python
def show(result):
    for m in result["messages"]:
        calls = [(c["name"], c["args"]) for c in getattr(m, "tool_calls", [])]
        print(f"{type(m).__name__:13}", calls or m.text)

show(result)
```

```output
HumanMessage  Is Interstellar on tonight? If yes, book 2 seats. I am Priya.
AIMessage     [('check_showtimes', {'movie_title': 'Interstellar'})]
ToolMessage   7:00 PM, 9:30 PM
AIMessage     [('book_tickets', {'customer_name': 'Priya', 'movie_title': 'Interstellar', 'ticket_count': 2})]
ToolMessage   Booked 2 tickets for Priya: Interstellar
AIMessage     Yes, at 7:00 PM and 9:30 PM. I booked 2 tickets for you, Priya.
```

The model couldn't book first and check later. It checked, **read the result**, and only then decided to book. That is the **agent loop**:

![The core agent loop (LangChain docs): request → model → action → tools → observation → model → result](images/core_agent_loop.svg)

1. The model reads the conversation so far
2. **It asks for a tool?** The agent runs it, adds the result to the conversation, and goes back to step 1
3. **It just answers?** The loop ends, and you get the answer

You did this by hand in [Chapter 5](05-tools.md), 5.4. `create_agent` does it for you. An older name for it is the **ReAct pattern**.

**When does it stop?** The model doesn't know that it is "finished". The loop simply ends at the first reply **without** a tool request.

**What does it cost?** Every `AIMessage` above is one paid model call, so this run took **three**. Running a tool costs no tokens, but its result is sent to the model with every later call.

> [!WARNING]
> **An agent can go round and round.** If the model keeps asking for tools, almost nothing stops it: the default limit is 9,999 steps. "Stop after 10 tries" in the prompt is only a request. Set a real limit in code:
> `middleware=[ModelCallLimitMiddleware(run_limit=10)]` ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.1)

## 6.4 Why it forgets, and the fix: a checkpointer

Tell CineBot your name, then ask for it:

```python
def say(agent, text, **settings):
    result = agent.invoke({"messages": [{"role": "user", "content": text}]}, **settings)
    print(f"{text:15} -> {result['messages'][-1].text}   ({len(result['messages'])} messages)")

say(cinebot, "I am Mayank")
say(cinebot, "Who am I?")
```

```output
I am Mayank     -> Nice to meet you, Mayank!   (2 messages)
Who am I?       -> I don't know your name yet.   (2 messages)
```

It forgot at once. **Each `invoke` starts from zero:** the model sees only what you send this time.

**The fix has two parts:**

- **A checkpointer:** it saves the conversation after every step
- **A `thread_id`:** the name of the conversation, so the right one is loaded again

```python
from langgraph.checkpoint.memory import InMemorySaver

cinebot = create_agent(
    model="openai:gpt-5-mini",
    tools=[check_showtimes, book_tickets],
    checkpointer=InMemorySaver(),                          # part 1
)

chat_1 = {"configurable": {"thread_id": "chat-1"}}         # part 2
say(cinebot, "I am Mayank", config=chat_1)
say(cinebot, "Who am I?", config=chat_1)
```

```output
I am Mayank     -> Nice to meet you, Mayank!   (2 messages)
Who am I?       -> You are Mayank.   (4 messages)
```

The second time you sent one message, but the model got the whole chat: the checkpointer added the earlier messages. That is why the count is now 4.

**Another `thread_id` is another chat:**

```python
chat_2 = {"configurable": {"thread_id": "chat-2"}}
say(cinebot, "Who am I?", config=chat_2)
```

```output
Who am I?       -> I don't know your name yet.   (2 messages)
```

Think of a chat app: every "New chat" button press makes a new `thread_id`.

**Where does the id come from?** Your app makes it, never the user and never the model. Make it hard to guess, or someone could open another person's chat:

```python
from langchain_core.utils.uuid import uuid7

config = {"configurable": {"thread_id": str(uuid7())}}     # one new id per conversation
```

**If you forget it,** you get an error, not silent forgetting:

```python
try:
    say(cinebot, "Hello")
except ValueError as e:
    print("ValueError:", e)
```

```output
ValueError: Checkpointer requires one or more of the following 'configurable' keys: thread_id, checkpoint_ns, checkpoint_id
```

**Two things to know:**

- **`InMemorySaver` lives in RAM.** Restart your program and every chat is gone. It is for learning and tests. For a real app, use a database (6.8): only that one object changes
- **Long chats cost more.** The whole chat is sent with every call, so each message costs more than the last. [Chapter 7](07-middleware.md), 7.5, shows how to shorten it

## 6.5 Remember a person across chats: the store

A checkpointer remembers **one chat**. But Rina loves horror movies, and CineBot should know that in **every** chat. For that you need a **store**.

You saw the store with a tool in [Chapter 5](05-tools.md), 5.9. Here are the two kinds of memory side by side:

```python
from dataclasses import dataclass
from langchain.tools import ToolRuntime
from langgraph.store.memory import InMemoryStore

@dataclass(frozen=True)
class Customer:
    customer_id: str

@tool
def save_genre(genre: str, runtime: ToolRuntime[Customer]) -> str:
    """Save the customer's favorite movie genre."""
    runtime.store.put(("customers", runtime.context.customer_id), "genre", {"value": genre})
    return f"Saved: {genre}"

@tool
def recall_genre(runtime: ToolRuntime[Customer]) -> str:
    """Recall the customer's favorite movie genre."""
    item = runtime.store.get(("customers", runtime.context.customer_id), "genre")
    return item.value["value"] if item else "Nothing saved."

cinebot = create_agent(
    model="openai:gpt-5-mini",
    tools=[save_genre, recall_genre],
    checkpointer=InMemorySaver(),          # remembers each chat
    store=InMemoryStore(),                 # remembers facts across chats
    context_schema=Customer,
)

rina = Customer(customer_id="C42")         # from your login
monday = {"configurable": {"thread_id": "rina-monday"}}
friday = {"configurable": {"thread_id": "rina-friday"}}

say(cinebot, "I am Rina and I love horror", config=monday, context=rina)
say(cinebot, "Which genre do I like?", config=friday, context=rina)
say(cinebot, "Who am I?", config=friday, context=rina)
```

```output
I am Rina and I love horror -> Nice to meet you, Rina! I'll remember that you love horror.   (4 messages)
Which genre do I like? -> You love horror movies.   (4 messages)
Who am I?       -> I don't know your name yet.   (6 messages)
```

On Friday, in a **new chat**:

- **It knew the genre.** A tool had saved it in the store
- **It didn't know the name.** That was only said in Monday's chat

| | Checkpointer | Store |
|---|---|---|
| Remembers | The messages of one chat | Facts you choose to save |
| Belongs to | A `thread_id` | A person (or anything you choose) |
| Who saves? | The agent, by itself, after every step | Your code or a tool, with `put` |
| Also called | Short-term memory | Long-term memory |
| For learning | `InMemorySaver` | `InMemoryStore` |

- `("customers", "C42")` works like a **folder**, and `"genre"` like a **file** in it. Put the customer id in the folder, so that no customer sees another's data
- `InMemoryStore` is in RAM too, so a restart empties it

## 6.6 Which one do I use?

There are four places for information. Ask **"how long must it last, and who sets it?"**

| | What it is | Set by | Lasts |
|---|---|---|---|
| **`thread_id`** | **Which chat** is this? | Your app | As long as the chat |
| **`context`** | **Who** is asking, and what may they do? | Your app, for every message | One run |
| **State** | What happened **in this chat**: the messages, and your own fields | The agent and its tools | One chat, with a checkpointer |
| **Store** | What to remember **about this person** | A tool or your app | Across chats |

**Try it: where does it go?**

| Information | Put it in | Why |
|---|---|---|
| The customer's id and plan | `context` | Your login knows it. The model must not decide it |
| "Reply in Hindi for this chat" | State | It belongs to this chat |
| Favorite genre | Store | Useful in every later chat |
| The booking itself | Your normal database | Your whole business needs it, not only the agent |
| Tonight's showtimes, asked 1,000 times an hour | A cache ([Chapter 5](05-tools.md), 5.14) | Same answer again and again |

You usually pass the chat and the person together, as in 6.5: `config=` says **which chat**, `context=` says **who**.

- The classic mistake: the customer id as `thread_id`. Then everything this customer ever wrote is one endless chat
- **Context isn't saved.** Pass it again with every message. More about these four: [Chapter 11](11-runtime-and-human-in-the-loop.md), 11.7

## 6.7 Show progress while it works: streaming

`invoke` returns only at the end. With several steps the user stares at an empty screen. **`stream`** gives you the pieces as they happen.

**Step by step,** with `stream_mode="updates"`:

```python
cinebot = create_agent(model="openai:gpt-5-mini", tools=[check_showtimes])
question = {"messages": [{"role": "user", "content": "Is Interstellar on tonight?"}]}

for part in cinebot.stream(question, stream_mode="updates", version="v2"):
    for step, update in part["data"].items():              # step is "model" or "tools"
        message = update["messages"][-1]
        if step == "model" and message.tool_calls:
            print("Working on it:", message.tool_calls[0]["name"])
        elif step == "model":
            print("Answer:", message.text)
```

```output
Working on it: check_showtimes
Answer: Yes, at 7:00 PM and 9:30 PM.
```

**Word by word,** like a chat app, with `stream_mode="messages"`:

```python
from langchain.messages import AIMessageChunk

for part in cinebot.stream(question, stream_mode="messages", version="v2"):
    piece, info = part["data"]
    if isinstance(piece, AIMessageChunk) and piece.text:   # only the model's words, not the tool's result
        print(piece.text, end="|")
```

```output
Yes,| at| 7:00| PM| and| 9:30| PM.|
```

- Each `|` marks where one piece ended
- `version="v2"` gives every piece the same shape: a `dict` with `type` and `data`

> [!TIP]
> **First read done.** You can build an agent, give it memory, and show its progress. Go on to [Chapter 7](07-middleware.md), and come back to the rest when you need it.

## 6.8 Memory that survives a restart

*Later reading.* Swap the in-memory object for one with a database. The agent code stays the same.

**One machine: SQLite.** Here a new saver and a new agent read the same file, as after a restart:

```python
from langgraph.checkpoint.sqlite import SqliteSaver        # uv add langgraph-checkpoint-sqlite

with SqliteSaver.from_conn_string("chats.db") as saver:
    agent = create_agent("openai:gpt-5-mini", tools=[], checkpointer=saver)
    say(agent, "I am Mayank", config=chat_1)

with SqliteSaver.from_conn_string("chats.db") as saver:    # like after a restart
    agent = create_agent("openai:gpt-5-mini", tools=[], checkpointer=saver)
    say(agent, "Who am I?", config=chat_1)
```

```output
I am Mayank     -> Nice to meet you, Mayank!   (2 messages)
Who am I?       -> You are Mayank.   (4 messages)
```

**Several servers: Postgres,** for the chats and for the store:

```python
# uv add langgraph-checkpoint-postgres "psycopg[binary]"
from langgraph.checkpoint.postgres import PostgresSaver
from langgraph.store.postgres import PostgresStore

with PostgresSaver.from_conn_string(DB_URI) as saver, PostgresStore.from_conn_string(DB_URI) as store:
    saver.setup(); store.setup()               # creates the tables, needed once
    agent = create_agent(model=..., tools=..., checkpointer=saver, store=store)
```

- *Not run: there is no Postgres server here.* `DB_URI` holds a password, so read it from your settings, never write it in code
- There are also packages for Redis (`RedisSaver`, `RedisStore`), MongoDB and Azure Cosmos DB
- **On LangSmith's servers** a checkpointer is already there. On your own machine you must pass one

**Saver, store, cache or database?**

| You want to keep | Use | Example |
|---|---|---|
| One chat, so it can go on | Saver (checkpointer) | A support chat |
| Facts about a person, for every chat | Store | "I like Python" |
| The answer to an expensive question, for a while | Cache | The weather in Delhi, asked a million times an hour |
| Everything your business needs | Database | Bookings, payments |

> [!IMPORTANT]
> **🏭 In production.** *Added by Claude.*
> - Use a database saver, never `InMemorySaver`
> - Check on your server that this user owns this `thread_id`
> - Chats and saved facts are personal data. Decide how long you keep them, and make deleting possible (GDPR, India's DPDP Act)

## 6.9 Look at a saved chat, and delete messages

*Later reading.*

**Look:** `get_state` shows what is saved for a chat:

```python
agent = create_agent("openai:gpt-5-mini", tools=[], checkpointer=InMemorySaver())
say(agent, "I am Mayank", config=chat_1)

state = agent.get_state(chat_1)
print([m.text for m in state.values["messages"]])
print("next step:", state.next)                # empty: the run is finished, not waiting for anything
```

```output
I am Mayank     -> Nice to meet you, Mayank!   (2 messages)
['I am Mayank', 'Nice to meet you, Mayank!']
next step: ()
```

**Delete:** return `RemoveMessage` from a hook. A **hook** is your own function that the agent calls at a fixed moment ([Chapter 7](07-middleware.md), 7.2). This one keeps only the newest question and answer:

```python
from langchain.agents.middleware import after_model
from langchain.messages import RemoveMessage

@after_model
def keep_last_turn(state, runtime):
    """Delete everything except the last two messages."""
    old = state["messages"][:-2]
    return {"messages": [RemoveMessage(id=m.id) for m in old]} if old else None

agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[keep_last_turn], checkpointer=InMemorySaver())
for text in ["I am Mayank", "Write a poem about cats", "Who am I?"]:
    say(agent, text, config=chat_1)
```

```output
I am Mayank     -> Nice to meet you, Mayank!   (2 messages)
Write a poem about cats -> Cats nap in sunny spots.   (2 messages)
Who am I?       -> I don't know your name yet.   (2 messages)
```

- The count stays at 2, and the name is lost. **Deleting is forgetting,** and it is permanent
- To remove everything: `RemoveMessage(id=REMOVE_ALL_MESSAGES)`, from `langgraph.graph.message`
- To shorten the chat only for the model, or to summarise it instead: [Chapter 7](07-middleware.md), 7.5 and 7.10

> [!WARNING]
> **What is left must still make sense to the model's provider.**
> - A tool request must be **followed by its result**. Never delete only one of the two. The small hook above can do that in an agent **with** tools, so check what you cut there
> - Some providers want the chat to **start with a user message**

## 6.10 More about the store

*Later reading.* The store keeps small JSON documents. Each has a **namespace** (the folder) and a **key** (the file name).

```python
store = InMemoryStore()
store.put(("customers", "C42"), "profile", {"name": "Rina", "language": "English"})

store.put(("customers", "C42"), "profile", {"name": "Rina Shah"})        # change the name only?
print(store.get(("customers", "C42"), "profile").value)
```

```output
{'name': 'Rina Shah'}
```

**`put` replaces the whole document.** The language is gone. To change one field, read, merge, then write:

```python
old = store.get(("customers", "C42"), "profile").value
store.put(("customers", "C42"), "profile", {**old, "language": "Hindi"})
print(store.get(("customers", "C42"), "profile").value)
```

```output
{'name': 'Rina Shah', 'language': 'Hindi'}
```

**Search a folder.** `search` returns everything **below** the namespace you give it:

```python
store.put(("customers", "C77"), "profile", {"name": "Dev"})

print([item.value["name"] for item in store.search(("customers", "C42"))])
print([item.value["name"] for item in store.search(("customers",))])
```

```output
['Rina Shah']
['Rina Shah', 'Dev']
```

> [!CAUTION]
> **🔒 The second search returned every customer.** The docs' example keeps all users in one folder, `("users",)`, with the user id as the key. A search tool built on that can show one user's facts to another. Put the id **in the namespace**, and take it from `context`, never from the model. *Added by Claude.*

**Search by meaning.** With an `index`, `query=` finds the closest text. It needs an embedding function, which turns text into numbers. This toy one only checks for the word "movie":

```python
def embed(texts):                                         # use a real embedding model here
    return [[1.0, 0.0] if "movie" in t else [0.0, 1.0] for t in texts]

store = InMemoryStore(index={"embed": embed, "dims": 2})
store.put(("customers", "C42"), "taste", {"text": "Loves scary movies"})
store.put(("customers", "C42"), "snack", {"text": "Always buys popcorn"})
for item in store.search(("customers", "C42"), query="Which movie fits?"):
    print(item.key, item.score)
```

```output
taste 1.0
snack 0.0
```

- `filter={"field": "value"}` finds exact matches, and `limit=` changes the maximum of 10 results
- Without an index, `query` gives **no error**: you get the items unsorted, with `score=None`
- Also there: `delete(namespace, key)` and `list_namespaces()`

## 6.11 A tool for a real service

*Later reading.* Our tools used a small dictionary. A real service can be slow, down, or changed. In class, the **TripMate** travel agent got a real weather tool for Open-Meteo, a free service without a key. It worked on a good day. I tested it on bad ones:

| The weather service... | The class tool said | Why that hurts |
|---|---|---|
| is down (error 500) | "Could not find a location matching 'Bengaluru'" | It blames the user's spelling |
| leaves out a field | "None°C, wind None km/h" | The model repeats it as a fact |
| never answers | Nothing, it waits forever | `requests` has **no time limit** by default, so the whole agent hangs |

The safer version (*added by Claude*):

```python
import requests

GEO_URL = "https://geocoding-api.open-meteo.com/v1/search"
FORECAST_URL = "https://api.open-meteo.com/v1/forecast"
TIMEOUT = (3, 10)          # seconds: 3 to connect, 10 to answer

@tool
def get_real_weather(city: str) -> str:
    """Get the current temperature and wind for a city (live data)."""
    try:
        geo = requests.get(GEO_URL, params={"name": city, "count": 1}, timeout=TIMEOUT)
        geo.raise_for_status()                         # an error 500 is an outage, not "city not found"
        places = geo.json().get("results")
        if not places:
            return f"No place called '{city}' was found. Ask the user to check the spelling."
        place = places[0]
        weather = requests.get(FORECAST_URL, timeout=TIMEOUT, params={
            "latitude": place["latitude"], "longitude": place["longitude"], "current_weather": "true"})
        weather.raise_for_status()
        now = weather.json()["current_weather"]        # an error if the field is missing, never None
        return f"{place['name']}: {now['temperature']}°C, wind {now['windspeed']} km/h"
    except requests.RequestException as e:             # too slow, no connection, or an error code
        return f"Weather service unavailable ({type(e).__name__}). Do not guess the weather; tell the user."
    except (KeyError, ValueError) as e:                # a field is missing, or the reply isn't JSON
        return f"Weather service sent an unexpected reply ({type(e).__name__}). Do not guess the weather."
```

`meteo` is a small local copy of the service that can misbehave on purpose:

```python
for mode in ["ok", "outage", "missing", "silent"]:
    meteo.MODE["value"] = mode
    print(f"{mode:8} -> {get_real_weather.invoke({'city': 'Bengaluru'})}")
```

```output
ok       -> Bengaluru: 24.9°C, wind 21.0 km/h
outage   -> Weather service unavailable (HTTPError). Do not guess the weather; tell the user.
missing  -> Weather service sent an unexpected reply (KeyError). Do not guess the weather.
silent   -> Weather service unavailable (ReadTimeout). Do not guess the weather; tell the user.
```

**Four rules for every tool that calls a service:**

1. **Set a time limit** on every request
2. **"Not found" and "service is down" are different.** The model acts on your words
3. **Fail when a field is missing.** A wrong number is worse than an error
4. **Tell the model not to guess**

To try again automatically instead of returning text, let the error out and use `ToolRetryMiddleware` ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.4 to 9.6). Open-Meteo's current docs show `current=temperature_2m,wind_speed_10m` instead of `current_weather=true`, so check them before you build.

**A tool that saves to your own database:**

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect("cinema.db")) as db:
    db.execute("CREATE TABLE IF NOT EXISTS bookings (id INTEGER PRIMARY KEY, customer_id TEXT, movie TEXT)")

@tool
def save_booking(movie: str, runtime: ToolRuntime[Customer]) -> str:
    """Save a confirmed booking for the logged-in customer."""
    with closing(sqlite3.connect("cinema.db")) as db:              # a new connection for every call
        new = db.execute("INSERT INTO bookings (customer_id, movie) VALUES (?, ?)",
                         (runtime.context.customer_id, movie))
        db.commit()
    return f"Booking #{new.lastrowid} saved: {movie}"
```

```python
agent = create_agent("openai:gpt-5-mini", tools=[save_booking], context_schema=Customer)
result = agent.invoke({"messages": [{"role": "user", "content": "Save both of my movies"}]}, context=rina)
print(sorted(m.text.split("saved: ")[1] for m in result["messages"] if m.type == "tool"))
```

```output
['Dune: Part Two', 'Interstellar']
```

- **The `?` marks** keep the model's text out of the SQL command, so nobody can change the query through the chat. Never build SQL by joining strings
- **A new connection for every call.** Tools in one step run at the same time. With one shared connection, my test lost data and crashed
- **Return the id.** The model needs it to change or cancel the booking later

## 6.12 The agent that never finished

*Later reading.* In class 11, the full TripMate agent was asked about the weather in Bali. It ran on and on, and had cost about $0.50 when the mentor stopped it. The same mistake with CineBot:

```python
from typing import Union
from pydantic import BaseModel
from langchain.agents.structured_output import ToolStrategy
from langgraph.errors import GraphRecursionError

class NewBooking(BaseModel):
    """A request to book tickets."""
    customer_name: str
    movie_title: str
    ticket_count: int

class CancelBooking(BaseModel):
    """A request to cancel a booking."""
    customer_name: str
    movie_title: str

agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes],
                     response_format=ToolStrategy(Union[NewBooking, CancelBooking]))
question = {"messages": [{"role": "user", "content": "Is Interstellar on tonight?"}]}
try:
    agent.invoke(question, config={"recursion_limit": 25})         # 25 steps instead of 9,999
except GraphRecursionError:
    print("Stopped by the step limit after", model_calls(), "model calls")      # model_calls() counts them
```

```output
Stopped by the step limit after 13 model calls
```

**Why?** `ToolStrategy` makes the model call a tool **every time**, so it can never just answer ([Chapter 4](04-structured-output.md), 4.7). The run ends only when it fills in a form. But this question is neither a booking nor a cancellation, so there is **no way out**.

**The fix: a way out, and a real limit:**

```python
from langchain.agents.middleware import ModelCallLimitMiddleware

class GeneralReply(BaseModel):
    """Any other answer: showtimes, questions, small talk."""
    message: str

agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes],
                     response_format=ToolStrategy(Union[NewBooking, CancelBooking, GeneralReply]),   # the way out
                     middleware=[ModelCallLimitMiddleware(run_limit=10, exit_behavior="end")])       # the limit
print(repr(agent.invoke(question).get("structured_response")))
```

```output
GeneralReply(message='Yes, at 7:00 PM and 9:30 PM.')
```

If the model still never takes the way out, the limit ends the run:

```python
result = agent.invoke(question)
print(result.get("structured_response"), "|", result["messages"][-1].text)
```

```output
None | Model call limits exceeded: run limit (10/10)
```

So your code must be ready for `None`.

- **Better still: does a chat agent need `response_format` at all?** It fits agents that always end in a form, such as an extractor. For a chat, let it talk, and fill in the form with `with_structured_output` once the customer confirms (*added by Claude*)
- **Find such a loop in the trace** ([Chapter 15](15-testing-agents-and-tracing.md)): the same tool ten times in a row
- TripMate's prompt said "give the answer after running for 10 times". A prompt is not a limit
- The warnings in that class run were harmless. They came from a bare `runtime: ToolRuntime`. With the type in brackets they go away ([Chapter 5](05-tools.md), 5.9)
- The class notebook also puts `@dataclass` on a `BaseModel`. That fails with an `AttributeError`. Use one or the other

## 6.13 Every `create_agent` argument

*Later reading.*

| Argument | Use it for | Taught in |
|---|---|---|
| `model` | The brain: a string, or a model object when you need settings | [Ch 3](03-models-messages-and-parameters.md) |
| `tools` | What it can do | [Ch 5](05-tools.md) |
| `system_prompt` | Role and rules | 6.2 |
| `response_format` | A filled-in form as the answer | [Ch 4](04-structured-output.md) |
| `checkpointer` | Remembering a chat | 6.4 |
| `store` | Remembering facts across chats | 6.5 |
| `context_schema` | The type of `context` | 6.5, [Ch 11](11-runtime-and-human-in-the-loop.md) |
| `state_schema` | Your own fields in the state | below |
| `middleware` | Your own code inside the loop | [Ch 7](07-middleware.md) to [10](10-shell-tools-and-custom-middleware.md) |
| `name` | The agent's name, when several agents work together | [Ch 13](13-multi-agent-systems-and-subagents.md) |

Also there, rarely needed: `interrupt_before`, `interrupt_after`, `debug`, `cache`, `transformers`.

**Your own state fields, and a name:**

```python
from langchain.agents import AgentState

class CineState(AgentState):          # AgentState already has "messages"
    language: str

agent = create_agent("openai:gpt-5-mini", tools=[], state_schema=CineState, name="cinebot")
result = agent.invoke({"messages": [{"role": "user", "content": "Hi"}], "language": "Hindi"})
print(result["language"], "|", result["messages"][-1].name)
```

```output
Hindi | cinebot
```

- Without `state_schema`, the extra field is dropped silently
- How a tool changes such a field: [Chapter 5](05-tools.md), 5.11
- Keep the name simple, such as `research_assistant`. Some providers refuse other characters

**What middleware can add.** `create_agent` starts small, and each middleware solves one problem:

![Harness capabilities (LangChain docs): execution environment, context management, delegation and steering, with the middleware in each](images/agent_harness_capabilities.svg)

| Problem | Examples | Where |
|---|---|---|
| It must work with files or run code | Filesystem, shell | [Ch 10](10-shell-tools-and-custom-middleware.md) |
| The chat gets too long | Summaries, skills | [Ch 7](07-middleware.md), [Ch 14](14-handoffs-skills-router-and-custom-workflows.md) |
| The job is too big | To-do lists, subagents | [Ch 9](09-guardrails-to-do-lists-and-tool-resilience.md), [Ch 13](13-multi-agent-systems-and-subagents.md) |
| Services fail | Retries, fallbacks, limits | [Ch 8](08-prebuilt-middleware-limits-fallback-and-pii.md), [Ch 9](09-guardrails-to-do-lists-and-tool-resilience.md) |
| Some rules must always hold | Hiding personal data, filters | [Ch 8](08-prebuilt-middleware-limits-fallback-and-pii.md), [Ch 9](09-guardrails-to-do-lists-and-tool-resilience.md) |
| A person must decide | Approval | [Ch 7](07-middleware.md), [Ch 11](11-runtime-and-human-in-the-loop.md) |

A ready-made agent with many of these built in is `create_deep_agent` ([Deep Agents, Chapter 2](../deep-agents/02-deep-agents-middleware.md)).

## 6.14 More streaming

*Later reading.*

| You want | `stream_mode=` |
|---|---|
| Each finished step | `"updates"` (6.7) |
| The model's words as they are written | `"messages"` (6.7) |
| Your own progress lines from a tool | `"custom"` |
| When each tool starts and finishes | `"tools"` (needs `langgraph` 1.2.25 or later) |
| The whole state after every step | `"values"` |
| Several at once | A list, such as `["messages", "tools"]` |

**Your own progress lines:**

```python
from langgraph.config import get_stream_writer

@tool
def find_seats(movie_title: str) -> str:
    """Find free seats for a movie."""
    get_stream_writer()(f"Checking the seat map for {movie_title}...")
    return "Row F: 4 free seats"

agent = create_agent("openai:gpt-5-mini", tools=[find_seats])
for part in agent.stream({"messages": [{"role": "user", "content": "Any seats for Interstellar?"}]},
                         stream_mode="custom", version="v2"):
    print(part["data"])
```

```output
Checking the seat map for Interstellar...
```

A tool with `get_stream_writer()` works only inside an agent, not with `.invoke()` alone.

**The model's words and the tools together:**

```python
cinebot = create_agent("openai:gpt-5-mini", tools=[check_showtimes])
for part in cinebot.stream(question, stream_mode=["messages", "tools"], version="v2"):
    if part["type"] == "tools":
        event = part["data"]
        if event["event"] == "tool-started":
            print(f"[{event['tool_name']} started]")
        elif event["event"] == "tool-finished":
            print(f"[finished: {event['output'].text}]")
    else:
        piece, info = part["data"]
        if isinstance(piece, AIMessageChunk) and piece.text:
            print(piece.text, end="|")
```

```output
[check_showtimes started]
[finished: 7:00 PM, 9:30 PM]
Yes,| at| 7:00| PM| and| 9:30| PM.|
```

- A tool that fails sends `"tool-error"`
- `info["langgraph_node"]` says which step a piece came from, `info["lc_agent_name"]` which agent

**A tool request arrives in pieces too.** Add the pieces up until the last one:

```python
whole = None
for part in cinebot.stream(question, stream_mode="messages", version="v2"):
    piece, info = part["data"]
    if isinstance(piece, AIMessageChunk):
        whole = piece if whole is None else whole + piece
        if piece.chunk_position == "last":                 # this model call is complete
            print([(c["name"], c["args"]) for c in whole.tool_calls] or whole.text)
            whole = None
```

```output
[('check_showtimes', {'movie_title': 'Interstellar'})]
Yes, at 7:00 PM and 9:30 PM.
```

Simpler, if you don't need the pieces: read the finished messages from `"updates"`.

**The model's thinking,** if it is switched on ([Chapter 3](03-models-messages-and-parameters.md)):

```python
for block in piece.content_blocks:
    if block["type"] == "reasoning":
        print(f"[thinking] {block['reasoning']}")
```

- **`version="v2"`** needs LangGraph 1.1 or later. Without it, one mode gives you the bare data, and a list of modes gives `(mode, data)` pairs
- **`invoke(..., version="v2")`** returns an object with `.value` and `.interrupts`
- **More:** approval while streaming ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.13), subagents ([Chapter 13](13-multi-agent-systems-and-subagents.md), 13.6), messages from your own middleware ([Chapter 10](10-shell-tools-and-custom-middleware.md), 10.10)

### Old code: `stream_events(version="v3")`

You will meet it in older projects. It is **deprecated**. What to use now:

| Old (v3) | Now |
|---|---|
| `stream.messages`, `message.text` | `stream_mode="messages"`, `piece.text` |
| `message.tool_calls`, `message.reasoning` | `piece.tool_call_chunks`, the `reasoning` blocks in `piece.content_blocks` |
| `stream.tool_calls`, `stream.interleave(...)` | `stream_mode=["messages", "tools"]` |
| `stream.values`, `stream.output` | `stream_mode="values"`: every part, the last part |
| `stream.interrupted`, `stream.interrupts` | `.interrupts` from `invoke(..., version="v2")` |
| `stream.subagents`, `stream.subgraphs` | `subgraphs=True` and `part["ns"]` |
| `stream.extensions`, `transformers=` | `get_stream_writer()` and `"custom"` |

- **You may not see the warning.** Python hides it for code in imported files. `python -W default` shows it
- **Two bugs in such code:** a loop over `stream.messages` and then one over `stream.tool_calls` leaves the second one **empty**. And `.content` is a list there, so `"YES" in message.content` is always false; use `.text`
- `astream_events()` on a plain **model** is something else, and is not deprecated ([Chapter 3](03-models-messages-and-parameters.md), 3.5)

## 6.15 Headless tools

*Later reading.* Some things only the **user's own device** can do: read its location or the clipboard, or start a payment. A **headless tool** is described on your server, but runs in the user's browser. The agent pauses, the browser does the work and sends the result, and the agent goes on.

The docs show this for Python, but it isn't in the package yet (checked on 1.5.0 and 1.7.1):

```python
try:
    tool(name="get_location", description="Get the user's location.", args_schema={"type": "object", "properties": {}})
except TypeError as e:
    print("TypeError:", e)
```

```output
TypeError: tool() got an unexpected keyword argument 'name'
```

✅ *All output boxes in this chapter: run on `langchain` 1.5.0 and 1.7.1 with the same result.*

## 6.16 Questions from the class

Only the ones not answered above.

| Question | Answer |
|---|---|
| Is `thread_id` a reserved word? | It is the key the checkpointer looks for in the config. What you put in it is up to you |
| `thread_id` or session id? | The same idea: one id per chat. One user can have many |
| Does `InMemorySaver` have a time limit? | No. It lasts until the program stops |
| Is there a size limit per chat? | No, only your memory. But every message sends the whole chat again, so it gets slower and more expensive |
| Does the store save my configuration? | No, that was corrected in class. Configuration for a run goes in `context`. The store keeps long-term facts |
| Is Redis used for memory? | In class it was named as a cache. It can also hold chats and facts, with the package `langgraph-checkpoint-redis` |
| Is the older ("Classic") course still useful? | The ideas are. The code is for the old version |

## 6.17 Interview corner

**What interviewers listen for:** you can explain the loop, you separate **one chat** (checkpointer) from **across chats** (store), and you think about limits and privacy.

### 🟢 Basic

<details class="qa"><summary>1. What is an agent, and how does its loop end?</summary>

- A model plus a harness: tools, instructions, memory and the loop
- The model asks for a tool, the agent runs it and sends the result back, again and again. The loop ends at the first reply without a tool request
- *Stronger answer:* nothing guarantees that this happens, so set a call limit in code

</details>

<details class="qa"><summary>2. Why does an agent forget between runs, and how do you fix it?</summary>

- Each `invoke` sees only what you pass in. Add a checkpointer, and pass the same `thread_id`
- *Stronger answer:* `InMemorySaver` lives in one process. Production needs a saver with a database

</details>

<details class="qa"><summary>3. Checkpointer or store?</summary>

- Checkpointer: the messages of one chat, saved automatically, found by `thread_id`
- Store: facts you choose to save, available in every chat, under a namespace such as `("customers", id)`

</details>

### 🟡 Intermediate

<details class="qa"><summary>4. Where does a tool's result go, and what does that cost?</summary>

- Back to the model, not to the user. So one tool means at least two model calls
- *Stronger answer:* `return_direct` skips the second call. The result also stays in the chat and is paid for again with every later call

</details>

<details class="qa"><summary>5. <code>thread_id</code> or <code>context</code>?</summary>

- `thread_id` says which chat to load. `context` says who is asking, for this run
- *Stronger answer:* your app sets both, never the model. Context isn't saved, so pass it with every message

</details>

<details class="qa"><summary>6. A value must reach a tool. State, context or store?</summary>

- **Context:** set by your app and fixed for the run (user id, plan)
- **State:** changes during this chat (a cart, a language)
- **Store:** must outlive the chat (preferences)
- *Stronger answer:* anything about permissions goes in context, because the model can change the state through tools but can't touch the context

</details>

<details class="qa"><summary>7. When would you add a cache?</summary>

- When the same expensive question comes again and the answer stays right for a while, such as weather or currency rates

</details>

### 🔴 Senior

<details class="qa"><summary>8. Design the memory for an assistant with 10,000 users.</summary>

- A checkpointer with a database, one thread per chat. A store with one namespace per user
- *Stronger answer:* shorten long chats, check who owns a thread, set how long data is kept, and offer "forget me"

</details>

<details class="qa"><summary>9. Each user's memory under <code>("users",)</code> with the id as key, or under <code>("users", user_id)</code>?</summary>

- The second. `search` returns everything below a namespace, so with the first one, a single search returns every user's facts
- *Stronger answer:* take the id from `context`, and remember that `put` replaces the whole document

</details>

<details class="qa"><summary>10. Your agent has a <code>response_format</code>, keeps calling tools, and the bill climbs. Why?</summary>

- With `ToolStrategy` the model must call a tool every time. A question that fits no form has no way out, and the default limit is 9,999 steps
- Add a general reply form, or drop `response_format` from a chat agent. Limit the calls with `ModelCallLimitMiddleware`
- *Stronger answer:* confirm it in the trace first, and set an alarm on cost per chat

</details>

<details class="qa"><summary>11. Your chat shows the model's words live, but never that a tool is running. Why?</summary>

- `"messages"` doesn't say when a tool starts. Use `stream_mode=["messages", "tools"]`, or your own lines with `get_stream_writer()` and `"custom"`
- *Stronger answer:* in an old project, look for `stream_events(version="v3")` read in two loops: the second one stays empty

</details>

<details class="qa"><summary>12. How do you show a tool request while it is being written, and then the finished one?</summary>

- `stream_mode=["messages", "updates"]`: the pieces are in `tool_call_chunks`, the finished request and the tool's result in `updates`
- *Stronger answer:* or add the pieces up until `chunk_position == "last"`

</details>

<details class="qa"><summary>13. What does a tool that calls an outside service need before an agent uses it?</summary>

- A time limit, a clear difference between "not found" and "service down", and an error when a field is missing
- *Stronger answer:* choose per tool: return the problem as text, or raise it and let retry middleware handle it. Cache what stays valid, and log how long and how often it fails

</details>

> [!TIP]
> **🧩 Design question to practise:** *"A travel assistant must remember a user's preferences across trips, but never show them to other users."* Cover chat vs store, namespaces, what you save, and deleting.

## Cheat sheet

```python
from langchain.agents import create_agent
from langchain.agents.middleware import ModelCallLimitMiddleware
from langgraph.checkpoint.memory import InMemorySaver      # production: PostgresSaver
from langgraph.store.memory import InMemoryStore           # production: PostgresStore

agent = create_agent(
    model="openai:gpt-5-mini",
    tools=[check_showtimes],
    system_prompt="You are CineBot.",
    checkpointer=InMemorySaver(),                          # one chat
    store=InMemoryStore(),                                 # facts across chats
    context_schema=Customer,                               # who is asking
    middleware=[ModelCallLimitMiddleware(run_limit=10)],   # a real limit
)
result = agent.invoke(
    {"messages": [{"role": "user", "content": "Is Interstellar on tonight?"}]},
    config={"configurable": {"thread_id": "chat-1"}},      # which chat
    context=Customer(customer_id="C42"),                   # who
)
result["messages"][-1].text                                # the answer

# in a tool: runtime.store.put(("customers", id), "genre", {...})   replaces the whole document
# agent.stream(..., stream_mode="updates", version="v2")            each step
# agent.stream(..., stream_mode="messages", version="v2")           word by word
```

## Recap

- **Agent = model + harness.** Build one with `create_agent(model, tools, system_prompt)`
- **The loop:** the model asks for a tool → the agent runs it → the result goes back to the model → again, until a reply without a tool request
- Every model call costs money. Put a limit in code, not in the prompt
- **No memory by default.** A checkpointer plus a `thread_id` remembers one chat
- **The store** remembers facts across chats. Put the person's id in the namespace
- `thread_id` = which chat · `context` = who is asking · state = this chat · store = this person
- The `InMemory...` classes are for learning. A real app uses a database
- `stream` shows progress: `"updates"` for steps, `"messages"` for words

## Practice

**After the first read:**

1. Build CineBot with two tools. Ask a question that needs both, and count the model calls
2. Tell it your name and ask for it, without a checkpointer and then with one
3. Change the `thread_id`, and see it forget
4. Save a genre in one chat and recall it in another (6.5)
5. Put these in the right place, and say why: the user's plan, a shopping cart, a food allergy, tonight's weather
6. Print each step with `stream_mode="updates"`

**After the later sections:**

7. Use `SqliteSaver`, restart Python, and go on with the same chat (6.8)
8. Print the saved messages with `get_state`, then delete the old ones with a hook (6.9)
9. Change one field in a store document without losing the others (6.10)
10. Build a tool for a free public service, and test it when the service is down (6.11)
11. Make an agent that can't finish, stop it with a limit, then give it a way out (6.12)
12. Assignment 2 (NovaBank): A1 Q1 to Q3 (6.3, 6.4, 6.6), Q4 (6.7, 6.14), Q5 (6.13); B1.1 two tools with memory (6.4); B1.2 a tool that reads `account_tier` from the context (6.5)

## How this chapter was checked

- **Rewritten for a first read (2026-12-27).** New order, CineBot in every main example, repeats removed. Old section → new section: 6.1 → 6.1 and 6.13 (what middleware adds) · 6.2 → 6.3 · 6.3 → 6.11 · 6.4 → 6.4, 6.6 (`context`), 6.9 (looking and deleting) · 6.5 → 6.5, 6.8 (databases, which one), 6.10 (store) · 6.6 → 6.13 (arguments, state, name), 6.12 (the run that never finished) · 6.7 → 6.15 · 6.8 → 6.7 and 6.14 · 6.9 → 6.16 · 6.10 → 6.17 · 6.11 → 6.8 and 6.10. The full TripMate code left the chapter; it is in the class notebook (Sources)
- **Output boxes:** all code except the four blocks marked below was run from top to bottom on `langchain` 1.5.0 and 1.7.1, with identical output. A local stand-in for the OpenAI API played the model with scripted answers. Its "Who am I?" answer depends on what it was really sent: it gives the name only if the name is in the messages. Tools, memory, state, store and errors are real
- **Not run in this version:** Postgres (no server), the `uuid7` line, the "thinking" snippet and the cheat sheet. No real model, no live Open-Meteo
- **Checked earlier (on `langchain` 1.4.7 to 1.7.1):**
  - `uuid7()` ids are ordered by time. The thinking snippet printed the thoughts of a scripted model
  - The class weather tool: the three results in 6.11's table. With an HTML error page it crashed with `JSONDecodeError`
  - One shared SQLite connection: with four reads in one turn, 17 of 140 turns gave a wrong answer; with four saves, 114 of 193 crashed. With a connection per call, all 389 were right
  - TripMate's loop: every request with `ToolStrategy` carried `tool_choice: "required"`. What the real model did in class is my conclusion from that, not a reproduction
  - The warnings: two per call with a bare `ToolRuntime`, none with the type. `@dataclass` on a `BaseModel` failed on Pydantic 2.10 to 2.14
  - `stream_events(version="v3")` gives a deprecation warning, and both bugs in 6.14 were reproduced
  - Redis: the class names were read from the package `langgraph-checkpoint-redis` 0.6.0, not run
- **From the docs or the class, not checked:** the automatic checkpointer on LangSmith, what providers refuse in a chat, the $0.50
- 6.6's "Try it", 6.10's search warning, 6.11's safe version, the fix in 6.12, the production notes, the interview levels and the design question are added by Claude

## Sources and further reading

- Live-Class-2026, `classes_summary/11 - 01 Aug - Agents, Middleware & Memory.md`
- Live-Class-2026, `classes_transcription_summary/11 - 01 Aug - LangChain - Agents, Memory, Middleware.md`
- Live-Class-2026, whiteboards `Langchain-2-Updated.pdf` and `Agent-Middleware-Architecture.pdf` in `Weekend 06 - 1 Aug/11-12 - 1-8 Aug - Agents, Memory & Middleware/`
- Live-Class-2026, `MIddleware.ipynb` (cells 0 to 56) in the same folder
- Live-Class-2026, `Weekend 05 - 25-26 Jul/09-10 - 25-26 Jul - Structured Output & Tools (CineBot)/Langchain_Till_Agents.ipynb`, cells 84–144 (real weather, Tavily, SQLite trips, the trip schemas, the store tools, the premium gate and the full TripMate run), run in class 11
- Class 11 recording transcript (1 Aug 2026), teaching part only (00:00–03:11; the doubt session after it was left out): the TripMate run and its cost, the store vs saver answer, the questions in 6.16
- Open-Meteo docs: [open-meteo.com/en/docs](https://open-meteo.com/en/docs) (the `current=` parameter; web-checked 2026-11-15, the site itself was blocked here)
- PyPI: [langgraph-checkpoint-redis](https://pypi.org/project/langgraph-checkpoint-redis/) (Redis checkpointer and store, 0.6.0)
- LangChain docs: [Agents](https://docs.langchain.com/oss/python/langchain/agents) (read in full 2026-11-15): agent anatomy, `AgentState`, invocation with `thread_id` and `context`, streaming, the harness capability areas. The three diagrams in `images/` are copied from this page
- LangChain docs: `short-term-memory.mdx`, `streaming.mdx` (earlier batches)
- LangChain docs: [Streaming](https://docs.langchain.com/oss/python/langchain/streaming), read in full 2026-11-15 from its source (`langchain-ai/docs` commit `04d4d4a`, `src/oss/langchain/streaming.mdx` and two snippet files; docs.langchain.com was blocked from this environment). Used for 6.7 and 6.14
- LangChain docs: [Move from event streaming to `stream()`](https://docs.langchain.com/oss/python/migrate/event-streaming) (read 2026-12-22). Used for the `tools` mode and "Old code" in 6.14. The two bugs listed there are from testing
- LangChain docs: [Short-term memory](https://docs.langchain.com/oss/python/langchain/short-term-memory), read in full 2026-11-15 from its source (`langchain-ai/docs` commit `04d4d4a`, `src/oss/langchain/short-term-memory.mdx`; docs.langchain.com was blocked from this environment). Used for 6.4 (threads, when memory is saved), 6.9 (deleting and its warning) and 6.8 (the Postgres saver)
- LangChain docs: [Long-term memory](https://docs.langchain.com/oss/python/langchain/long-term-memory), read in full 2026-11-15 from its source (`langchain-ai/docs` commit `04d4d4a`, `src/oss/langchain/long-term-memory.mdx` and eight Python snippet files; docs.langchain.com was blocked from this environment). Used for 6.5, 6.10 (put, get, search, the index) and the Postgres store in 6.8

Previous: [Chapter 5, Tools](05-tools.md) · Next: [Chapter 7, Middleware](07-middleware.md)
