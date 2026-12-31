# Chapter 7: A real server

**In this chapter:** until now, the cinema only pretended. Now bookings go into a real database, the server asks another company's API for reviews, and small tests check that everything works.

> [!NOTE]
> **How to read this chapter**
> - **First read: 7.1 to 7.3.** Database, API, tests. This is most of the daily work
> - **Later: 7.4 to 7.8.** Asking the user in the middle, slow tools, long jobs, one rule for all tools
> - **You need:** a little SQL. Only `SELECT`, `INSERT` and `UPDATE`
> - **You don't have to type the code.** It comes in short pieces, and I explain each one

## 7.1 Bookings in a database

> [!IMPORTANT]
> **🎤 "How do you connect an MCP server to a database?"**
>
> *"Each task gets its own tool with a fixed query, and the model only fills in the values. I never let the model write SQL. For a booking I use one transaction: take the seats and save the booking together, or do nothing at all. So two guests can't get the same last seat."*

In Chapter 4, `BOOKINGS` was a Python dictionary. It was good enough to learn from, but it has two serious faults. When the server stops, all bookings are gone. And with two copies of the server, each copy has its own dictionary and sells the same seats. You know this problem from 5.3 and 5.4: important data doesn't belong into the server's memory.

So we need a database. The example uses **SQLite**, a small one that comes with Python and keeps everything in one file. There are two tables:

```sql
CREATE TABLE shows (id INTEGER PRIMARY KEY,
    movie TEXT, time TEXT, seats_left INTEGER);

CREATE TABLE bookings (id INTEGER PRIMARY KEY,
    request_id TEXT UNIQUE, show_id INTEGER, seats INTEGER);
```

`shows` knows how many seats are left. `bookings` holds what was booked. Notice the word `UNIQUE` at `request_id`: the database itself makes sure that the same ID can't be saved twice. That's our idea from 4.6, now with a real lock.

**Every tool opens the database in the same way:**

```python
# always next to this file, wherever the app starts us
DB = Path(__file__).with_name("cinema.db")


def connect():
    db = sqlite3.connect(DB, timeout=5, isolation_level=None)
    db.row_factory = sqlite3.Row    # rows with names
    return db
```

Look at the first line of code. Why not simply `"cinema.db"`? Because Claude starts your server from some other folder (2.4). Then the server would look there, find nothing, and create a new, empty database. With `Path(__file__)`, the file is always next to `server.py`.

`timeout=5` means: if somebody else is writing at this moment, wait up to 5 seconds. `isolation_level=None` means: I say myself when a transaction begins and ends. You'll see it in a minute.

**The reading tool** is easy:

```python
@mcp.tool(annotations={"readOnlyHint": True})
def find_showtimes(movie_title: Title) -> list[dict]:
    """Find tonight's shows of one movie, with the free seats."""
    query = "SELECT time, seats_left FROM shows WHERE movie = ?"
    with closing(connect()) as db:
        rows = db.execute(query, (movie_title,)).fetchall()
    return [dict(row) for row in rows]
```

Two details in it matter more than they look:

- **The `?`** is a gap. You give the query and the value to the database **separately**, so the value can never become part of the command. With an f-string, somebody could hide a command inside the movie title. In 9.7, I do exactly that
- **`closing(...)`** closes the connection in every case, even after an error

Notice also who writes the query: **you**. The model only supplies the title. It can't ask for other tables, and it can't delete anything.

### The last seat

Now comes the hard part. One seat is left. Priya and Tom click at the same moment. A simple program does what you'd do by hand: first look, then book.

| Moment | Priya's request | Tom's request |
|---|---|---|
| 1 | "How many seats?" → 1 | |
| 2 | | "How many seats?" → 1 |
| 3 | Books | |
| 4 | | Books |

Both looked, both saw a free seat, and both were right **when they looked**. Two people now have the same seat. The mistake is the gap between looking and taking. In a test you'll never see it. On a Friday evening you will.

So looking and taking must become **one step**. SQL can do that in a single command:

```python
TAKE = """UPDATE shows SET seats_left = seats_left - ?
          WHERE movie = ? AND time = ? AND seats_left >= ?"""
```

Read the end: `AND seats_left >= ?`. The condition is **inside** the command that takes the seats. "Take 2 seats, but only where at least 2 are left." The database does this in one go, nobody can step in between, and it tells you how many rows it changed. One row: you have the seats. Zero rows: too late.

After that, the booking has to be saved:

```python
SAVE = """INSERT INTO bookings (request_id, show_id, seats)
          SELECT ?, id, ? FROM shows WHERE movie = ? AND time = ?"""
```

**And now there are two commands, so there's a new gap.** What if the server crashes after `TAKE` and before `SAVE`? The seats are gone, and nobody has booked them. For that, databases have **transactions**: a bracket around several commands, with the promise "**all of them, or none**".

One more piece is missing: was this order here before? That's the check from 4.6, now with the database:

```python
SEEN = """SELECT bookings.id, movie, time, seats FROM bookings
          JOIN shows ON shows.id = show_id WHERE request_id = ?"""


def seen_before(db, request_id, order):
    old = db.execute(SEEN, (request_id,)).fetchone()
    if old and (old["movie"], old["time"], old["seats"]) != order:
        raise ToolError("This request_id belongs to another "
                        "booking. Use a new one.")
    return old
```

**With these pieces, the booking tool reads like a recipe:**

```python
@mcp.tool(annotations={"destructiveHint": False,
                       "idempotentHint": True})
def book_seats(movie_title: Title, time: str, seats: Seats,
               request_id: RequestId) -> str:
    """Book seats for one show tonight."""
    order = (movie_title, time, seats)
    with closing(connect()) as db:
        db.execute("BEGIN IMMEDIATE")                       # 1
        old = seen_before(db, request_id, order)            # 2
        if old:
            return f"Booking number {old['id']}"
        done = db.execute(TAKE, (seats, *order[:2], seats)) # 3
        if done.rowcount == 0:
            raise ToolError("Not enough free seats, or no such "
                            "show. Check find_showtimes.")
        new = db.execute(SAVE, (request_id, seats, *order[:2]))
        db.execute("COMMIT")                                # 4
    return f"Booking number {new.lastrowid}"
```

1. **`BEGIN IMMEDIATE`** opens the bracket and says: "One moment, nobody else may write now." The next writer waits, for up to our 5 seconds
2. **Was this order here before?** Then return the old number and change nothing
3. **Take the seats,** if enough are free. No row changed? Then a helpful error
4. **Save the booking, then `COMMIT`.** Only now does everything count

And if something goes wrong between 1 and 4, an error or even a crash? Then `COMMIT` was never reached, the connection closes, and the database throws away what was begun. All or nothing.

**Try it.** I sent the same order for 2 seats twice, and then asked for the showtimes:

```output
Booking number 1
Booking number 1
[{"time": "7:00 PM", "seats_left": 3}, {"time": "9:30 PM", "seats_left": 40}]
```

Five seats minus two is three. The second call changed nothing. A **different** order with the same ID gets an error, as in 4.6. And the data stays there, even when the server starts again.

**And the last seat?** That's the real exam. In a fresh database, 20 guests tried to book one of the 5 seats at the same moment. Exactly 5 got one, and 15 got the error text.

> [!TIP]
> **At work** you'll often use PostgreSQL or MySQL instead of SQLite. The idea stays the same: fixed queries, gaps for the values, one transaction. Give the server its own database user with only the rights that it needs. And with a login (Chapter 8), save the user next to the `request_id`, so that two guests can't get in each other's way.

## 7.2 A server in front of an API

> [!IMPORTANT]
> **🎤 "How do you make an MCP server for an existing API?"**
>
> *"I write a thin layer. The tool calls the API, picks out the few fields that the model needs, and turns errors into helpful texts. The API key stays in the server and never reaches the model. I can also generate tools from the API's description, but that's mostly a quick start."*

This is probably the most common case at work: the data already has an API, and the model should be able to use it.

In our example, the movie reviews belong to another company. Its API has an address for each movie. Ask for `/reviews/dune`, and you get this:

```json
{"movie": "dune",
 "items": [{"stars": 5, "text": "Wow!"},
           {"stars": 4, "text": "Long, but great."}],
 "internal_id": 8841}
```

For a movie that it doesn't know, it answers with the status `404`, "not found".

Why not pass this answer on to the model as it is? Think of an interpreter between two people. A good one understands both sides, leaves out the coughs, and says "he's asking for the price" when somebody mumbles. Your server is this interpreter. It has three jobs: **ask** in the way the API wants, **tidy** the answer for the model, and **translate** the errors.

### Step 1: a normal function

Begin with the second and third job. This function takes the API's answer and makes something useful from it:

```python
def tidy(answer) -> dict:
    if answer.status_code == 404:
        return {"average": None, "reviews": []}
    if answer.status_code >= 400:
        raise ToolError("The review service has a problem. "
                        "Try again later.")
    items = answer.json()["items"]
    average = sum(i["stars"] for i in items) / len(items)
    texts = [i["text"] for i in items[:3]]
    return {"average": average, "reviews": texts}
```

You can see Chapter 4 in every line. `404` means "looked, found nothing", so it's an empty result and no error (4.5). Every other bad status means "couldn't look", so it's a `ToolError` with a way out (4.4). The code calculates the average, so that the model doesn't have to. And `internal_id` is simply not passed on, because the model doesn't need it (4.3).

**Now the first job, the call.** `httpx2` is a package for web calls, like `requests`. It comes with FastMCP:

```python
@mcp.tool(annotations={"readOnlyHint": True})
def get_reviews(movie_title: str) -> dict:
    """Get the average stars and up to three reviews."""
    movie = quote(movie_title.lower(), safe="")
    try:
        answer = httpx2.get(f"{API}/reviews/{movie}", timeout=10)
    except httpx2.TransportError:
        raise ToolError("The review service can't be reached. "
                        "Try again later.")
    return tidy(answer)
```

- **`quote(...)`** makes the title safe for a web address. Without it, the title `../admin` would leave the folder `reviews` and reach another address of the API. (A title that is just `..` still goes up one step, so refuse that in a real server)
- **`timeout=10`:** never wait forever for somebody else. If the other company sleeps, your server mustn't sleep too
- **`TransportError`** means that no answer came at all

I called the tool with `Dune`, and then once more after I stopped the API:

```output
{"average": 4.5, "reviews": ["Wow!", "Long, but great."]}
The review service can't be reached. Try again later.
```

**This version is good enough for a start.** If you're tired, go on to "Where does the API key go?". The next two steps make it faster when many people use it.

### Step 2: `async`, for many guests at once

What does this tool do most of the time? It **waits**. The request travels to the other company, they search, the answer travels back. Your program does nothing in the meantime.

Think of a restaurant with 40 waiters. Each one takes one guest, goes to the kitchen, and **stands there** until the soup is ready. With 40 guests, that's fine. Guest 41 has to wait until a waiter is free, although 40 waiters are only standing around. In FastMCP, normal functions work like that, and the waiters are called **threads**.

Now a clever waiter gives the order to the kitchen and serves other tables until the bell rings. One such waiter can look after a hundred guests. That's an **`async`** function. `async def` says "this function may wait", and `await` marks the place where it waits and others may go on:

```python
@mcp.tool
async def get_reviews(movie_title: str) -> dict:
    movie = quote(movie_title.lower(), safe="")
    async with httpx2.AsyncClient(timeout=10) as api:
        answer = await api.get(f"{API}/reviews/{movie}")
    return tidy(answer)
```

I sent 100 calls at once, and each one waits a second. The normal function needed 3 seconds for all of them, the `async` one needed 1. So a normal function isn't wrong. `async` helps when **many** calls wait at the same time.

**But there's one dangerous mix:** `async def`, and inside it something that waits **without** `await`. That's the clever waiter who suddenly stands in the kitchen like the others, and now he's the only waiter in the house. Nobody gets served. I sent 5 calls at once, and each one waits a second:

| Tool | Time |
|---|---|
| Normal function with `time.sleep(1)` | 1 s |
| `async def` with `await asyncio.sleep(1)` | 1 s |
| **`async def` with `time.sleep(1)`** | **5 s** |

**The rule:** `async def` only with `await`. If your package can't do that, for example `requests`, stay with a normal function.

### Step 3: open the connection only once

Look at step 2 again. For each call, it opens a new connection and closes it afterwards. That's like hanging up the phone after each sentence and dialling again. It would be better to open the line once, when the server starts, and close it when the server stops.

A server's life from start to stop is called its **lifespan**, and you can write code for both ends:

```python
from fastmcp import Context
from fastmcp.server.lifespan import lifespan


@lifespan
async def open_api(server):
    async with httpx2.AsyncClient(base_url=API, timeout=10) as api:
        yield {"api": api}


mcp = FastMCP("Reviews", lifespan=open_api,
              mask_error_details=True)
```

Everything before `yield` runs at the start, everything after it at the stop. In between, the server works and the line stays open. What you `yield` is kept, and each tool can get it:

```python
@mcp.tool
async def get_reviews(movie_title: str, ctx: Context) -> dict:
    """Get the average stars and up to three reviews."""
    api = ctx.lifespan_context["api"]
    movie = quote(movie_title.lower(), safe="")
    try:
        answer = await api.get(f"/reviews/{movie}")
    except httpx2.TransportError:
        raise ToolError("The review service can't be reached. "
                        "Try again later.")
    return tidy(answer)
```

`ctx: Context` is a helper object that FastMCP hands in. The model never sees it as an input. Here the tool uses it to find the open connection.

### Where does the API key go?

Most APIs want a key. Into an environment variable, and from there into the header of the connection:

```python
key = os.environ["REVIEWS_KEY"]
headers = {"Authorization": f"Bearer {key}"}
```

You give `headers` to the `AsyncClient` in step 3. **Never make the key an input of the tool.** Then the model would have to know it, and what a model knows, it can say.

### Written by hand or converted automatically?

Many APIs publish a description of themselves, called OpenAPI. FastMCP can turn it into tools with one line, `FastMCP.from_openapi(...)`. So why did I write one by hand?

You know the answer from 4.8: an API is cut for programmers, not for tasks. And there's a danger. In my test, a tool that **deletes** a cache came along, and nobody had asked for it.

| | Automatic | By hand |
|---|---|---|
| Speed | Minutes | Hours |
| Names and descriptions | Written for programmers | Written for the model |
| Number of tools | One for each address | One for each task |
| Good for | A quick test, a small internal API | Real users |

## 7.3 Tests

> [!IMPORTANT]
> **🎤 "How do you test an MCP server?"**
>
> *"In three steps. First, normal automatic tests: a client talks to the server directly in memory, without a model. Then I click through it with the Inspector. And at the end I give a real model typical questions and check whether it picks the right tools."*

"How do you test something with AI? It answers differently every time!" You'll hear this objection. For an MCP server, it isn't true. The **model** is unpredictable. Your **server** isn't: the same call gives the same result. So most of the tests don't need any AI at all.

The first step costs nothing and takes a second. You need the packages `pytest` and `pytest-asyncio`, and a file `pytest.ini` with the setting `asyncio_mode = auto`.

**First, the preparation.** Tests must not touch the real bookings, and one test must not disturb the next. So each test gets its own fresh database:

```python
import pytest
from fastmcp import Client

import server


@pytest.fixture(autouse=True)
def empty_database(tmp_path, monkeypatch):
    monkeypatch.setattr(server, "DB", tmp_path / "test.db")
    server.create_database()
```

`autouse=True` means: run this before every test, without being asked. `monkeypatch` replaces the path of the database for the time of the test, and puts the old one back afterwards.

**Then a small helper,** because each test needs an order, and mostly the same one:

```python
def order(**changes):
    standard = {"movie_title": "Dune", "time": "7:00 PM",
                "seats": 2, "request_id": "a1"}
    return standard | changes
```

**And now the tests.** Each one checks one promise that the tool makes:

```python
async def test_repeat_books_only_once():
    async with Client(server.mcp) as client:
        first = await client.call_tool("book_seats", order())
        second = await client.call_tool("book_seats", order())
    assert first.data == second.data


async def test_too_many_seats_is_a_helpful_error():
    async with Client(server.mcp) as client:
        result = await client.call_tool(
            "book_seats", order(seats=8), raise_on_error=False)
    assert result.is_error
    assert "Not enough free seats" in result.content[0].text
```

Look at `Client(server.mcp)`. In Chapter 2 you gave the client a file name, in Chapter 6 an address. Here it gets the **server object itself**. No second program starts, no network is used, and everything happens in memory. That's why it's so fast.

And look at `raise_on_error=False`. Normally the client turns a tool error into a Python error. Here we **want** to see the error and check its text, because the text is part of the promise: it has to help the model.

A third test, built in the same way, books two seats and checks that three are left. All together:

```bash
uv run pytest -q
```

```output
...                                                                      [100%]
3 passed in 1.18s
```

**What do you test for each tool?** Make it a habit: one normal case, one empty case, one error, and one repeat if it changes something. With a login, also: a stranger gets nothing.

**The two other steps** come after that. The Inspector (2.3) shows you whether the inputs are understandable for a human. And the list of real questions (4.9) shows whether a model picks the right tool. Only this last step needs a model, so you run it less often.

> [!TIP]
> **First read done.** You can build a server that people really use: with a database, an API behind it, and tests. Go on to Chapter 8: who may do what?

## 7.4 Ask the user in the middle: elicitation

*Later reading.*

> [!IMPORTANT]
> **🎤 "What is elicitation?"**
>
> *"The server can ask the user a question in the middle of a tool call, for example 'Which row?'. The app shows a small form, and the user can answer, refuse or cancel. The answer goes to the server without the model making it up. Passwords must never be asked for this way."*

A guest writes: "Reserve two seats together for Dune." The model calls the tool. But which row? The guest didn't say, and the tool needs to know.

What would the model do? It might ask, or it might simply write "middle", because that sounds reasonable. The guest wanted the front row and finds out at the cinema. A clerk at the counter wouldn't guess. The clerk would look at the guest and ask: "Front, middle or back?"

That's **elicitation**, which means "drawing an answer out of somebody". The **server** asks the **user**, past the model.

> [!WARNING]
> **There are two ways to write it, and each works only with one kind of client.** Old clients (until `2025-11-25`) need the old way, new ones (`2026-07-28`) need the new way. You can already guess why: the new protocol is stateless (Chapter 5), so a tool can't stop in the middle and wait.

**The form is the same for both.** One field with three possible answers:

```python
from typing import Literal

from fastmcp import Context, FastMCP
from pydantic import BaseModel

mcp = FastMCP("Cinema")


class Row(BaseModel):
    row: Literal["front", "middle", "back"]
```

**The old way: ask and wait.** It reads like a conversation:

```python
@mcp.tool
async def reserve_old(movie_title: str, ctx: Context) -> str:
    """Reserve two seats together. The user chooses the row."""
    answer = await ctx.elicit("Which row?", response_type=Row)
    if answer.action != "accept":
        return "Nothing reserved."
    return f"Two seats for {movie_title}, {answer.data.row} row."
```

At `await ctx.elicit(...)`, the function stops, the question goes to the user, and the function continues with the answer. Very comfortable, but the server has to keep the half-finished call in its memory, perhaps for minutes. With a stateless protocol and several copies, that isn't possible any more.

**The new way: answer "I need more".** Think of a letter to an office. You send a form, and it comes back with a note: "Please fill in field 4 and send it **again**." The office doesn't sit there and wait for you. It has finished with your letter. When it arrives again, complete this time, anybody in the office can work on it.

In code, the function has two halves. First: **is there an answer yet?** If not, send the note back:

```python
from mcp.types import (ElicitRequest, ElicitRequestFormParams,
                       InputRequiredResult)


def ask_for_row():
    form = ElicitRequestFormParams(
        message="Which row?",
        requested_schema=Row.model_json_schema())
    question = ElicitRequest(method="elicitation/create",
                             params=form)
    return InputRequiredResult(result_type="input_required",
                               input_requests={"row": question})
```

Three new names, one inside the other, and the letter helps to sort them:

| Name | In the letter |
|---|---|
| `ElicitRequestFormParams` | The page with the question and the form |
| `ElicitRequest` | The envelope around it. It says: "a question for the user" |
| `InputRequiredResult` | The note "I'm not done, please answer this first" |

And the tool itself:

```python
@mcp.tool
async def reserve_new(movie_title: str, ctx: Context
                      ) -> str | InputRequiredResult:
    """Reserve two seats together. The user chooses the row."""
    if ctx.input_responses is None:      # no answer yet
        return ask_for_row()
    answer = ctx.input_responses["row"]
    if answer.action != "accept":
        return "Nothing reserved."
    row = answer.content["row"]
    return f"Two seats for {movie_title}, {row} row."
```

`ctx.input_responses` is your letter box. In the first call it's empty (`None`), so the tool asks. In the second call the answer lies in it.

**All four combinations, tested.** A small function played the user, who chose "back":

| | Old client | New client |
|---|---|---|
| **Old way** (`ctx.elicit`) | Two seats for Dune, back row. | Error: `unavailable on 2026-07-28 connections` |
| **New way** (`InputRequiredResult`) | Error: `only exists at MCP 2026-07-28` | Two seats for Dune, back row. |

*The error texts are shortened.*

**One tool for both?** It asks first which version the client speaks. Because versions are dates, you can compare them:

```python
@mcp.tool
async def reserve_row(movie_title: str, ctx: Context
                      ) -> str | InputRequiredResult:
    """Reserve two seats together. The user chooses the row."""
    if ctx.request_context.protocol_version < "2026-07-28":
        return await reserve_old(movie_title, ctx)
    return await reserve_new(movie_title, ctx)
```

This one worked with both clients.

**The user has three choices:** `accept`, `decline` (no) and `cancel` (closed the window). Always handle all three. In the code above, everything that isn't `accept` means "Nothing reserved."

> [!WARNING]
> - **Not every app can show questions.** Then the call fails. Often a normal input, `row`, is simpler and works everywhere
> - **Never ask for passwords, card numbers or keys in such a form.** For that, a server can send the user to a safe web page

In a sample of 361 public servers, only about 4% used elicitation. Good to know, but not needed every day.

## 7.5 How that question travels

*Later reading.*

> [!IMPORTANT]
> **🎤 "How can a stateless server ask a question in the middle?"**
>
> *"It doesn't wait. It answers 'I need more' together with the question. The app asks the user and then calls the same tool again, this time with the answer. Nothing has to stay open on the server in between. MCP calls this a multi round-trip request, MRTR."*

You've seen the code of the new way. Let's look at the messages once more, because this is a favourite question in interviews. On first hearing, it's a contradiction: a server that remembers nothing, and still asks a question in the middle of its work.

| Step | Who | Message |
|---|---|---|
| 1 | App → server | `tools/call` `reserve_row` |
| 2 | Server → app | `resultType: "input_required"` and the question |
| 3 | App → user | Shows the form |
| 4 | App → server | The **same call again**, plus `inputResponses` |
| 5 | Server → app | `resultType: "complete"` and the result |

There it is again, the field `resultType` from 5.1. And now you see what it's good for.

Look at the moment between steps 2 and 4. What does the server know about this call? **Nothing.** For the server, step 2 was a finished answer, and step 4 is a new request that happens to have everything in it. The one who remembers is the **app**. So step 4 may even go to another copy of the server.

**One thing follows that you must not forget:** your function runs **twice, from the top**. Everything that stands above the question runs twice too. If you take the seats first and then ask for the row, you take them twice. So: ask first, change afterwards.

**What if the server wants to keep something from the first round?** It can send a small sealed text along (`request_state`) and gets it back in step 4. The app carries it, but can't change it unnoticed. With several copies, all of them need the same secret key to check the seal.

## 7.6 Slow tools: progress, cancel, time limit

*Later reading.*

Some work simply takes time. Printing twenty tickets, for example. If the user sees nothing for ten seconds, they think that the app hangs, and they press the button again. So a slow tool should talk while it works:

```python
import asyncio

from fastmcp import Context, FastMCP

mcp = FastMCP("Cinema")


@mcp.tool(timeout=3)
async def print_tickets(count: int, ctx: Context) -> str:
    """Print tickets, one after the other."""
    for done in range(1, count + 1):
        await asyncio.sleep(0.5)     # the printer is slow
        await ctx.report_progress(done, count)
    return f"{count} tickets printed"
```

`ctx.report_progress(done, count)` sends a **notification**, the kind of message from 5.1 that expects no answer. The app decides how to show it, as a bar for example. My test client simply printed it. First a call with 3 tickets:

```output
1 of 3
2 of 3
3 of 3
3 tickets printed
```

Then one with 20. That would take ten seconds, but `timeout=3` in the decorator is a limit:

```output
Tool 'print_tickets' execution timed out after 3.0s
```

And there's a third tool for slow work, on the user's side: when they press "Stop", the app **cancels** the request.

**Now the question that matters.** The call ended after 3 seconds. How many tickets came out of the printer? Five. A time limit stops the **function**. It doesn't take back what the function has already done.

> [!WARNING]
> **Stopped doesn't mean undone.** After a time-out, check what really happened before you repeat. And two more surprises from my tests:
> - A **normal** function, without `async`, can't be stopped at all. With a limit of 1 second and 3 seconds of work, the error came only after 3 seconds
> - If you hide error details (4.4), the model only reads "Error calling tool", not that it was a time-out

## 7.7 Jobs that take minutes: Tasks

*Later reading.*

> [!IMPORTANT]
> **🎤 "A report takes ten minutes. How do you offer it over MCP?"**
>
> *"Not in one open call, because connections break. The server starts the job, returns a number right away, and the app asks later whether it's done. MCP has an extension for that, called Tasks. Without it, I build the same with two tools: start the report, and get the report."*

Progress messages help for ten seconds. For ten minutes they don't, because during all this time one connection has to stay open. The laptop goes to sleep, the Wi-Fi changes, a load balancer in the middle loses patience, and the work was for nothing.

At the photo shop, you don't stand at the counter for an hour while they print your pictures. You get a **receipt with a number**, go for a coffee, and come back. The trick is the same for a server: **separate starting from fetching.**

1. "Please make the report." → "Started. Your number is 17." This takes a moment
2. Later: "Is number 17 ready?" → "Not yet." This takes a moment, too
3. Later still: "Is number 17 ready?" → "Yes, here it is"

No call is long, so nothing can break in the middle.

MCP has an extension that does exactly this, called **Tasks**. In FastMCP, you install `fastmcp[tasks]`, switch on the extension (`TasksExtension`), and mark the slow tool with `@mcp.tool(task=True)`. The tool itself stays the same, and the library handles the numbers.

I tried it with a report that takes three seconds. The client asked for the status right away, and later for the result:

```output
working
Report 2026: 48,210 tickets
```

> [!TIP]
> **Good to know.** Tasks is an extension, so the app must support it too. In our sample only about 2% of the servers used it. Two normal tools, `start_report` and `get_report(job_id)`, work with every app.

## 7.8 One rule for all tools: middleware

*Later reading.*

Your boss wants a log line for every tool call. You have twelve tools. Do you write the same two lines twelve times? And will you remember them when you write the thirteenth?

You know the answer from LangChain: **middleware**. There it stands around the model and the tools of **your agent**. Here it stands around the tools of **your server**, whoever calls them.

Think of the reception of an office building. Whoever wants to go in passes it, and whoever comes out passes it again. The offices behind it don't have to do anything. In the same way, a call goes through your middleware **before** it reaches the tool, and the result goes through it **on the way back**. You write it once, and it counts for all tools, also for those that you add next year.

**Typical uses:** measure time, write a log, limit the number of calls. FastMCP brings ready ones for logging, limits and errors. Section 10.6 shows a complete example. It's a feature of FastMCP, not of MCP itself, so the app doesn't notice it.

## 7.9 Interview corner

**What interviewers listen for:** fixed queries, transactions, clean errors, and tests without a model.

### 🟢 Basic

<details class="qa"><summary>1. Why don't you simply offer a tool `run_sql`?</summary>

- The model could read or delete everything, and a hidden instruction in some text could make it do so
- *Stronger answer:* one tool for each task with a fixed query, and a database user with few rights as a second lock

</details>

<details class="qa"><summary>2. How do you test a tool without a model?</summary>

- With a client in memory: call the tool, check the result
- *Stronger answer:* then the Inspector, and a small list of real questions to see whether a model picks the right tool

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. Two users book the last seat at the same time. What happens in your server?</summary>

- One transaction checks and takes the seat in one step. The second one gets a clear error
- *Stronger answer:* the condition stands in the `UPDATE` itself (`seats_left >= ?`), so there's no gap between looking and taking

</details>

<details class="qa"><summary>4. The API behind your server is down. What does the model see?</summary>

- A short, helpful tool error, such as "Try again later". No internal details, and never an empty list
- *Stronger answer:* a time limit, one or two careful repeats for reading calls, and an alert for me

</details>

### 🔴 Senior

<details class="qa"><summary>5. How do you offer an API with an existing OpenAPI description?</summary>

- I convert it to try it out. For real users I choose the tasks and write a few tools by hand
- *Stronger answer:* if I keep converted tools, I list the allowed ones. Everything else, above all deleting and admin addresses, stays out by default

</details>

<details class="qa"><summary>6. A tool needs an approval from the user. Do you use elicitation?</summary>

- It's possible, but only where the app supports it. Many apps already ask before a tool call
- *Stronger answer:* the server must still check the rights itself. A click in the app is no proof of who clicked

</details>

## Recap

- **One tool per task, with a fixed query.** Values go into the gaps (`?`)
- **Look and take in one step:** one transaction, and the condition in the `UPDATE`
- **In front of an API:** pick the needed fields, translate errors, keep the key in the server
- **Tests in memory** with `Client(server.mcp)` are quick and need no model
- **Elicitation** asks the user. Old clients wait, new clients get "I need more" and call again
- **Long jobs:** give out a number and let the app ask later

## Practice

1. Add `cancel_booking(booking_id)` with the database. The seats must be free again
2. Write a test for it: cancel the same booking twice
3. Add a movie with an empty list of reviews to the practice API. What happens to the average? Repair it
4. Explain aloud: why does a function with elicitation run twice?
5. Which three endpoints of an API that you know would you never offer to a model?

## How this chapter was checked

- **Run on 2026-12-29 and 31** with FastMCP 4.2.12, Python 3.13 and pytest 9.2. I put the pieces from this chapter together and ran them. The outputs are real. In 7.1 and 7.2 they are written in one line
- **Separate tests:** the 20 guests at the same moment, the 5 and 100 calls at once in 7.2, the time limit in 7.6 (with a normal function, and with hidden error details), the start from another folder in 7.1, and all combinations in 7.4, also with `decline` and `cancel`
- **The review service in 7.2** was a small practice API on my own computer, with invented reviews
- **The OpenAPI example** used a small description that I wrote myself, with two addresses
- **The percentages** come from a text search in 361 public servers from the Registry (28 December 2026) and are estimates
- The explanations, the stories, the 🎤 answers and the interview questions are *added by Claude*

## Sources and further reading

- MCP specification: [Elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation), [Multi round-trip requests](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr), [Progress](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/progress), [Cancellation](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/cancellation) and the [Tasks extension](https://modelcontextprotocol.io/extensions/tasks/overview)
- FastMCP docs: [Tools](https://gofastmcp.com/docs/servers/tools) (normal and `async`), [Lifespan](https://gofastmcp.com/docs/servers/lifespan), [OpenAPI](https://gofastmcp.com/docs/integrations/openapi), [Testing](https://gofastmcp.com/docs/servers/testing), [Elicitation](https://gofastmcp.com/docs/servers/elicitation), [Tasks](https://gofastmcp.com/docs/servers/tasks) and [Middleware](https://gofastmcp.com/docs/servers/middleware)
