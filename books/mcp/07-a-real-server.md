# Chapter 7: A real server

**In this chapter:** until now, the cinema only pretended. Now bookings go into a real database, the server asks another company's API for reviews, and small tests check that everything works.

> [!NOTE]
> **How to read this chapter**
> - **First read: 7.1 to 7.3.** Database, API, tests. This is most of the daily work
> - **Later: 7.4 to 7.8.** Asking the user in the middle, slow tools, long jobs, one rule for all tools
> - **You need:** a little SQL. Only `SELECT`, `INSERT` and `UPDATE`
> - **Long code is in boxes** that you can open. The text explains the important lines

## 7.1 Bookings in a database

> [!IMPORTANT]
> **🎤 "How do you connect an MCP server to a database?"**
>
> *"Each task gets its own tool with a fixed query, and the model only fills in the values. I never let the model write SQL. For a booking I use one transaction: take the seats and save the booking together, or do nothing at all. So two guests can't get the same last seat."*

**Picture this.** One seat is left. Two guests click at the same moment. If the program first looks ("one seat is free") and then books, both see the free seat, and both get it. So looking and taking must be **one step**.

The example uses **SQLite**, a small database that comes with Python. It has two tables: `shows` (with the free seats) and `bookings`.

<details><summary>Show imports and tables</summary>

```python
import sqlite3
from contextlib import closing
from pathlib import Path
from typing import Annotated

from fastmcp import FastMCP
from fastmcp.exceptions import ToolError
from pydantic import Field

DB = Path(__file__).with_name("cinema.db")  # next to this file
mcp = FastMCP("Cinema", mask_error_details=True)


def connect():
    db = sqlite3.connect(DB, timeout=5, isolation_level=None)
    db.row_factory = sqlite3.Row
    return db


def create_database():
    with closing(connect()) as db:
        db.executescript("""
            CREATE TABLE IF NOT EXISTS shows (
                id INTEGER PRIMARY KEY, movie TEXT, time TEXT, seats_left INTEGER,
                UNIQUE (movie, time));
            CREATE TABLE IF NOT EXISTS bookings (
                id INTEGER PRIMARY KEY, request_id TEXT UNIQUE, show_id INTEGER, seats INTEGER);
            INSERT OR IGNORE INTO shows (movie, time, seats_left)
                VALUES ('Dune', '7:00 PM', 5), ('Dune', '9:30 PM', 40);
        """)
```

</details>

**The reading tool:**

```python
@mcp.tool(annotations={"readOnlyHint": True})
def find_showtimes(movie_title: Annotated[str, "Exact movie title"]) -> list[dict]:
    """Find tonight's shows of one movie, with the free seats."""
    with closing(connect()) as db:
        rows = db.execute(
            "SELECT time, seats_left FROM shows WHERE movie = ?", (movie_title,)
        ).fetchall()
    return [dict(row) for row in rows]
```

**Two things to notice:**

- **The `?`** is a gap that the database fills in safely. Never build the query with an f-string. Otherwise somebody can hide a command inside the movie title
- **`closing(...)`** closes the connection in every case, even after an error

**The booking tool** does four things, one after the other:

| Step | Code | In simple words |
|---|---|---|
| 1 | `BEGIN IMMEDIATE` | "One moment, nobody else may write now" |
| 2 | `SELECT ... request_id` | Was this order here before? Then return the old number |
| 3 | `UPDATE ... seats_left >= ?` | Take the seats, but only if enough are free |
| 4 | `INSERT`, then `COMMIT` | Save the booking. Now everything counts |

If something goes wrong, `ROLLBACK` undoes it all.

<details><summary>Show the booking tool</summary>

```python
@mcp.tool(annotations={"destructiveHint": False, "idempotentHint": True})
def book_seats(
    movie_title: Annotated[str, "Exact movie title"],
    time: Annotated[str, "A time from find_showtimes"],
    seats: Annotated[int, Field(ge=1, le=8)],
    request_id: Annotated[str, "A new random ID for each new booking. Same ID if you repeat"],
) -> str:
    """Book seats for one show tonight."""
    with closing(connect()) as db:
        db.execute("BEGIN IMMEDIATE")
        old = db.execute(
            "SELECT bookings.id, movie, time, seats FROM bookings "
            "JOIN shows ON shows.id = show_id WHERE request_id = ?", (request_id,)
        ).fetchone()
        if old:
            db.execute("ROLLBACK")
            if (old["movie"], old["time"], old["seats"]) != (movie_title, time, seats):
                raise ToolError("This request_id belongs to another booking. Use a new one.")
            return f"Booking number {old['id']}"
        done = db.execute(
            "UPDATE shows SET seats_left = seats_left - ? WHERE movie = ? AND time = ? AND seats_left >= ?",
            (seats, movie_title, time, seats),
        )
        if done.rowcount == 0:
            db.execute("ROLLBACK")
            raise ToolError("Not enough free seats, or no such show. Check find_showtimes.")
        new = db.execute(
            "INSERT INTO bookings (request_id, show_id, seats) "
            "SELECT ?, id, ? FROM shows WHERE movie = ? AND time = ?",
            (request_id, seats, movie_title, time),
        )
        db.execute("COMMIT")
        return f"Booking number {new.lastrowid}"


create_database()

if __name__ == "__main__":
    mcp.run()
```

</details>

**Try it.** I sent the same order for 2 seats twice, and then asked for the showtimes:

```output
Booking number 1
Booking number 1
[{"time": "7:00 PM", "seats_left": 3}, {"time": "9:30 PM", "seats_left": 40}]
```

**What happened?** Five seats minus two is three. The second call changed nothing. A **different** order with the same ID gets an error, as in 4.6. And the data stays there, even when the server starts again.

**And the last seat?** In a fresh database, 20 guests tried to book one of the 5 seats at the same moment. Exactly 5 got one, and 15 got the error text.

> [!TIP]
> **At work** you'll often use PostgreSQL or MySQL instead of SQLite. The idea stays the same: fixed queries, gaps for the values, one transaction. Give the server its own database user with only the rights that it needs. And with a login (Chapter 8), save the user next to the `request_id`, so that two guests can't get in each other's way.

## 7.2 A server in front of an API

> [!IMPORTANT]
> **🎤 "How do you make an MCP server for an existing API?"**
>
> *"I write a thin layer. The tool calls the API, picks out the few fields that the model needs, and turns errors into helpful texts. The API key stays in the server and never reaches the model. I can also generate tools from the API's description, but that's mostly a quick start."*

**Picture this.** The reviews belong to another company, with its own API. Your server is the interpreter: it understands both sides, and it doesn't translate every cough.

**This is probably the most common case at work:** the data already has an API, and the model should be able to use it.

**An API to practise with.** This small program plays the other company. For `dune` it knows two reviews, for all other movies it answers `404` ("not found"):

<details><summary>Show the practice API</summary>

```python
import uvicorn
from starlette.applications import Starlette
from starlette.responses import JSONResponse
from starlette.routing import Route

REVIEWS = {"dune": [{"stars": 5, "text": "Wow!"}, {"stars": 4, "text": "Long, but great."}]}


async def reviews(request):
    movie = request.path_params["movie"]
    if movie not in REVIEWS:
        return JSONResponse({"error": "unknown movie"}, status_code=404)
    return JSONResponse({"movie": movie, "items": REVIEWS[movie], "internal_id": 8841})


app = Starlette(routes=[Route("/reviews/{movie}", reviews)])

if __name__ == "__main__":
    uvicorn.run(app, host="127.0.0.1", port=9000)
```

</details>

**Step 1: a normal function.** `httpx2` is a package for web calls, like `requests`. It comes with FastMCP:

```python
from urllib.parse import quote

import httpx2
from fastmcp import FastMCP
from fastmcp.exceptions import ToolError

API = "http://127.0.0.1:9000"
mcp = FastMCP("Reviews", mask_error_details=True)


@mcp.tool(annotations={"readOnlyHint": True})
def get_reviews(movie_title: str) -> dict:
    """Get the average stars and up to three reviews of one movie."""
    try:
        answer = httpx2.get(f"{API}/reviews/{quote(movie_title.lower(), safe='')}", timeout=10)
    except httpx2.TransportError:
        raise ToolError("The review service can't be reached. Try again later.")
    if answer.status_code == 404:
        return {"average": None, "reviews": []}
    if answer.status_code >= 400:
        raise ToolError("The review service has a problem. Try again later.")
    items = answer.json()["items"]
    average = sum(i["stars"] for i in items) / len(items)
    return {"average": average, "reviews": [i["text"] for i in items[:3]]}
```

The tool called with `Dune`, and then once more after I stopped the API:

```output
{"average": 4.5, "reviews": ["Wow!", "Long, but great."]}
The review service can't be reached. Try again later.
```

| Part | Why |
|---|---|
| `quote(...)` | Makes the title safe for a web address. `../admin` can't leave the folder. Only a title that is just `..` still goes up one step, so refuse that in a real server |
| `timeout=10` | Never wait forever for somebody else |
| `404` → empty list | "Unknown" isn't a failure (Chapter 4) |
| `internal_id` is missing in the result | The model doesn't need it |

**This version is good enough for a start.** The next two steps make it faster when many people use it.

**Step 2: `async`, for many guests at once.** This tool mostly waits for the other company. **Picture this:**

- **Normal functions** are a restaurant with about 40 waiters. Each one takes one guest and stands in the kitchen until the soup is ready. With 40 guests, nobody waits for anybody else. **Guest 41 waits until a waiter is free.** In FastMCP, these waiters are called **threads**
- **An `async` function** is a waiter who serves other tables in the meantime. So one waiter is enough for many guests

I sent 100 calls at once, and each one waits a second. The normal function needed 3 seconds for all of them, the `async` one needed 1. So a normal function isn't wrong. `async` helps when **many** calls wait at the same time. `async def` says "this function may wait", and `await` marks the place where it waits:

```python
@mcp.tool
async def get_reviews(movie_title: str) -> dict:
    async with httpx2.AsyncClient(base_url=API, timeout=10) as api:
        answer = await api.get(f"/reviews/{quote(movie_title.lower(), safe='')}")
    ...  # the errors and the result as in step 1
```

**What blocks everybody at once** is the mix: `async def`, but inside it something that waits without `await`. I sent 5 calls at once, and each one waits a second:

| Tool | Time |
|---|---|
| Normal function with `time.sleep(1)` | 1 s |
| `async def` with `await asyncio.sleep(1)` | 1 s |
| **`async def` with `time.sleep(1)`** | **5 s** |

**The rule:** `async def` only with `await`. If your package can't do that, for example `requests`, stay with a normal function.

**Step 3: open the connection only once.** Step 2 opens a new connection for each call. That's like hanging up the phone after each sentence. A **lifespan** is code that runs once when the server starts, and once when it stops:

```python
from fastmcp import Context
from fastmcp.server.lifespan import lifespan


@lifespan
async def open_api(server):
    async with httpx2.AsyncClient(base_url=API, timeout=10) as api:
        yield {"api": api}  # before: starting. After: stopping


mcp = FastMCP("Reviews", lifespan=open_api, mask_error_details=True)


@mcp.tool
async def get_reviews(movie_title: str, ctx: Context) -> dict:
    api = ctx.lifespan_context["api"]
    try:
        answer = await api.get(f"/reviews/{quote(movie_title.lower(), safe='')}")
    except httpx2.TransportError:
        raise ToolError("The review service can't be reached. Try again later.")
    ...  # the rest is the same as in step 1
```

`ctx: Context` is a helper object that FastMCP hands in. The model never sees it as an input. Here the tool uses it to find the open connection.

**Where does the API key go?** Into an environment variable, and from there into the header of the connection: `headers={"Authorization": f"Bearer {os.environ['REVIEWS_KEY']}"}`. Never into a tool's input. Otherwise the model sees it.

**Written by hand or converted automatically?** Many APIs publish a description called OpenAPI. FastMCP can turn it into tools with `FastMCP.from_openapi(...)`. But be careful: in my test, a tool that **deletes** a cache came along, and nobody had asked for it.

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

**The first step costs nothing and takes a second.** You need the packages `pytest` and `pytest-asyncio`, and a file `pytest.ini` with the setting `asyncio_mode = auto`.

<details><summary>Show the three tests</summary>

```python
import pytest
from fastmcp import Client

import server


@pytest.fixture(autouse=True)
def empty_database(tmp_path, monkeypatch):
    monkeypatch.setattr(server, "DB", str(tmp_path / "test.db"))
    server.create_database()


def order(**changes):
    return {"movie_title": "Dune", "time": "7:00 PM", "seats": 2, "request_id": "a1"} | changes


async def test_booking_takes_seats():
    async with Client(server.mcp) as client:
        await client.call_tool("book_seats", order())
        shows = (await client.call_tool("find_showtimes", {"movie_title": "Dune"})).structured_content
    assert shows["result"][0]["seats_left"] == 3


async def test_repeat_books_only_once():
    async with Client(server.mcp) as client:
        first = await client.call_tool("book_seats", order())
        second = await client.call_tool("book_seats", order())
    assert first.data == second.data


async def test_too_many_seats_is_a_helpful_error():
    async with Client(server.mcp) as client:
        result = await client.call_tool("book_seats", order(seats=8), raise_on_error=False)
    assert result.is_error
    assert "Not enough free seats" in result.content[0].text
```

</details>

```bash
uv run pytest -q
```

```output
...                                                                      [100%]
3 passed in 1.18s
```

**What happened?**

- **`Client(server.mcp)`** gets the server object itself instead of a file name. Nothing is started, everything happens in memory
- **`empty_database`** gives each test its own fresh database. So your real bookings stay untouched
- **Each test checks one promise:** seats are taken, a repeat is harmless, the error helps

**What do you test for each tool?** One normal case, one empty case, one error, one repeat (if it changes something). With a login, also: a stranger gets nothing.

> [!TIP]
> **First read done.** You can build a server that people really use: with a database, an API behind it, and tests. Go on to Chapter 8: who may do what?

## 7.4 Ask the user in the middle: elicitation

*Later reading.*

> [!IMPORTANT]
> **🎤 "What is elicitation?"**
>
> *"The server can ask the user a question in the middle of a tool call, for example 'Which row?'. The app shows a small form, and the user can answer, refuse or cancel. The answer goes to the server without the model making it up. Passwords must never be asked for this way."*

**Picture this.** You buy two tickets, and the clerk asks: "Front, middle or back?" The clerk doesn't guess, and doesn't ask your friend.

> [!WARNING]
> **There are two ways to write it, and each works only with one kind of client.** Old clients (until `2025-11-25`) need the old way, new ones (`2026-07-28`) need the new way. Why? The new protocol is stateless (Chapter 5), so a tool can't stop in the middle and wait.

**First the form.** It's the same for both ways: one field with three possible answers.

```python
from typing import Literal

from fastmcp import Context, FastMCP
from pydantic import BaseModel

mcp = FastMCP("Cinema")


class Row(BaseModel):
    row: Literal["front", "middle", "back"]
```

**The old way: ask and wait.** One line, easy to read:

```python
@mcp.tool
async def reserve_old(movie_title: str, ctx: Context) -> str:
    """Reserve two seats together. The user chooses the row."""
    answer = await ctx.elicit("Which row?", response_type=Row)
    if answer.action != "accept":
        return "Nothing reserved."
    return f"Two seats for {movie_title}, {answer.data.row} row."
```

**The new way: answer "I need more".** The tool doesn't wait. It ends with a question, and is called again with the answer:

```python
from mcp.types import ElicitRequest, ElicitRequestFormParams, InputRequiredResult


@mcp.tool
async def reserve_new(movie_title: str, ctx: Context) -> str | InputRequiredResult:
    """Reserve two seats together. The user chooses the row."""
    if ctx.input_responses is None:
        form = ElicitRequestFormParams(message="Which row?", requested_schema=Row.model_json_schema())
        question = ElicitRequest(method="elicitation/create", params=form)
        return InputRequiredResult(result_type="input_required", input_requests={"row": question})

    answer = ctx.input_responses["row"]
    if answer.action != "accept":
        return "Nothing reserved."
    return f"Two seats for {movie_title}, {answer.content['row']} row."
```

**Four new names, one at a time.** Think of a letter:

| Name | In the letter |
|---|---|
| `ElicitRequestFormParams` | The page with the question and the form |
| `ElicitRequest` | The envelope around it. It says: "a question for the user" |
| `InputRequiredResult` | The reply "I'm not done, please answer these letters first" |
| `ctx.input_responses` | Your letter box. `None` = no answer yet, so ask |

**All four combinations, tested.** A small function played the user, who chose "back":

| | Old client | New client |
|---|---|---|
| **Old way** (`ctx.elicit`) | Two seats for Dune, back row. | Error: `unavailable on 2026-07-28 connections` |
| **New way** (`InputRequiredResult`) | Error: `only exists at MCP 2026-07-28` | Two seats for Dune, back row. |

*The error texts are shortened.*

**One tool for both?** It asks first which version the client speaks:

```python
@mcp.tool
async def reserve_row(movie_title: str, ctx: Context) -> str | InputRequiredResult:
    """Reserve two seats together. The user chooses the row."""
    if ctx.request_context.protocol_version < "2026-07-28":
        return await reserve_old(movie_title, ctx)
    return await reserve_new(movie_title, ctx)
```

This one worked with both clients.

**The user has three choices:** `accept`, `decline` (no) and `cancel` (closed the window). Always handle all three.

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

| Step | Who | Message |
|---|---|---|
| 1 | App → server | `tools/call` `reserve_row` |
| 2 | Server → app | `resultType: "input_required"` and the question |
| 3 | App → user | Shows the form |
| 4 | App → server | The **same call again**, plus `inputResponses` |
| 5 | Server → app | `resultType: "complete"` and the result |

**So be careful:** the function runs twice, from the top. Everything above the question runs twice too. Don't book anything there.

**With several copies of the server:** the server can send a small sealed text along (`request_state`) and gets it back in step 4. Then all copies need the same secret key.

## 7.6 Slow tools: progress, cancel, time limit

*Later reading.*

```python
import asyncio


@mcp.tool(timeout=3)
async def print_tickets(count: int, ctx: Context) -> str:
    """Print tickets, one after the other."""
    for done in range(1, count + 1):
        await asyncio.sleep(0.5)
        await ctx.report_progress(done, count)
    return f"{count} tickets printed"
```

I called it with 3 tickets, and then with 20. The app decides how to show the progress. My test client simply printed it:

```output
1 of 3
2 of 3
3 of 3
3 tickets printed
```

```output
Tool 'print_tickets' execution timed out after 3.0s
```

**Three tools for slow work:** `ctx.report_progress(...)` shows how far it is, `timeout=3` is a limit in the server, and when the user presses "Stop", the app cancels the request.

> [!WARNING]
> **Stopped doesn't mean undone.** In this example, five tickets were already printed. After a time-out, check what really happened before you repeat. And a **normal** function can't be stopped at all: with a limit of 1 second and 3 seconds of work, the error came only after 3 seconds. And if you hide error details (4.4), the model only reads "Error calling tool", not that it was a time-out.

## 7.7 Jobs that take minutes: Tasks

*Later reading.*

> [!IMPORTANT]
> **🎤 "A report takes ten minutes. How do you offer it over MCP?"**
>
> *"Not in one open call, because connections break. The server starts the job, returns a number right away, and the app asks later whether it's done. MCP has an extension for that, called Tasks. Without it, I build the same with two tools: start the report, and get the report."*

**Picture this.** At the photo shop you get a receipt with a number. You don't stand at the counter for an hour. You come back and ask.

**In FastMCP,** you install `fastmcp[tasks]`, switch on the extension (`TasksExtension`), and mark the slow tool with `@mcp.tool(task=True)`. The tool itself stays the same.

I tried it with a report that takes three seconds. The client asked for the status right away, and later for the result:

```output
working
Report 2026: 48,210 tickets
```

> [!TIP]
> **Good to know.** Tasks is an extension, so the app must support it too. In our sample only about 2% of the servers used it. Two normal tools, `start_report` and `get_report(job_id)`, work with every app.

## 7.8 One rule for all tools: middleware

*Later reading.*

You know middleware from LangChain. There it stands around the model and the tools of **your agent**. Here it stands around the tools of **your server**, whoever calls them.

**The idea:** a call goes through your code before it reaches the tool, and the result goes through it on the way back. You write this once, and it counts for all tools. Section 10.6 shows a complete example: one log line for each call.

**Typical uses:** measure time, write a log, limit the number of calls. FastMCP brings ready ones for logging, limits and errors. It's a feature of FastMCP, not of MCP itself.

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

- **Run on 2026-12-29** with FastMCP 4.2.12, Python 3.13 and pytest 9.2. I copied the code out of this chapter and ran it. The outputs are real. In 7.1 and 7.2 they are written in one line
- **Separate tests:** the 20 guests at the same moment, the 5 and 100 calls at once in 7.2, the time limit in 7.6 (with a normal function, and with hidden error details), the start from another folder in 7.1, and all combinations in 7.4, also with `decline` and `cancel`
- **The OpenAPI example** used a small description that I wrote myself, with two addresses
- **The percentages** come from a text search in 361 public servers from the Registry (28 December 2026) and are estimates
- The stories, the 🎤 answers and the interview questions are *added by Claude*

## Sources and further reading

- MCP specification: [Elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation), [Multi round-trip requests](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr), [Progress](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/progress), [Cancellation](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/cancellation) and the [Tasks extension](https://modelcontextprotocol.io/extensions/tasks/overview)
- FastMCP docs: [Tools](https://gofastmcp.com/docs/servers/tools) (normal and `async`), [Lifespan](https://gofastmcp.com/docs/servers/lifespan), [OpenAPI](https://gofastmcp.com/docs/integrations/openapi), [Testing](https://gofastmcp.com/docs/servers/testing), [Elicitation](https://gofastmcp.com/docs/servers/elicitation), [Tasks](https://gofastmcp.com/docs/servers/tasks) and [Middleware](https://gofastmcp.com/docs/servers/middleware)
