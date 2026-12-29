# Chapter 7: A real server

**In this chapter:** until now, the cinema only pretended. Now bookings go into a real database, the server asks another company's API for reviews, and small tests check that everything works.

> [!NOTE]
> **How to read this chapter**
> - **First read: 7.1 to 7.3.** Database, API, tests. This is most of the daily work
> - **Later: 7.4 to 7.8.** Asking the user in the middle, slow tools, long jobs, one rule for all tools
> - **You need:** a little SQL. Only `SELECT`, `INSERT` and `UPDATE`

## 7.1 Bookings in a database

> [!IMPORTANT]
> **🎤 "How do you connect an MCP server to a database?"**
>
> *"Each task gets its own tool with a fixed query, and the model only fills in the values. I never let the model write SQL. For a booking I use one transaction: take the seats and save the booking together, or do nothing at all. So two guests can't get the same last seat."*

**Picture this.** One seat is left. Two guests click at the same moment. If the program first looks ("one seat is free") and then books, both see the free seat, and both get it. So looking and taking must be **one step**.

**`server.py`.** It uses SQLite, a small database that comes with Python:

```python
import sqlite3
from contextlib import closing
from typing import Annotated

from fastmcp import FastMCP
from fastmcp.exceptions import ToolError
from pydantic import Field

DB = "cinema.db"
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

**The booking tool:**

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
        old = db.execute("SELECT id FROM bookings WHERE request_id = ?", (request_id,)).fetchone()
        if old:
            db.execute("ROLLBACK")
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

**Read it in four steps:**

| Step | Code | In simple words |
|---|---|---|
| 1 | `BEGIN IMMEDIATE` | "One moment, nobody else may write now" |
| 2 | `SELECT ... request_id` | Was this order here before? Then return the old number |
| 3 | `UPDATE ... seats_left >= ?` | Take the seats, but only if enough are free |
| 4 | `INSERT`, then `COMMIT` | Save the booking. Now everything counts |

If something goes wrong, `ROLLBACK` undoes it all.

**Try it.** The same order twice, then look at the seats:

```bash
uv run fastmcp call server.py book_seats movie_title=Dune "time=7:00 PM" seats=2 request_id=a1
uv run fastmcp call server.py book_seats movie_title=Dune "time=7:00 PM" seats=2 request_id=a1
uv run fastmcp call server.py find_showtimes movie_title=Dune
```

```output
{
  "result": "Booking number 1"
}
{
  "result": "Booking number 1"
}
{
  "result": [
    {
      "time": "7:00 PM",
      "seats_left": 3
    },
    {
      "time": "9:30 PM",
      "seats_left": 40
    }
  ]
}
```

**What happened?** Five seats minus two is three. The second call changed nothing, and the data survived although each command started a new server.

**And the last seat?** In a fresh database, 20 guests tried to book one of the 5 seats at the same moment. Exactly 5 got one, and 15 got the error text.

> [!TIP]
> **At work** you'll often use PostgreSQL or MySQL instead of SQLite. The idea stays the same: fixed queries, gaps for the values, one transaction. Give the server its own database user with only the rights that it needs.

## 7.2 A server in front of an API

> [!IMPORTANT]
> **🎤 "How do you make an MCP server for an existing API?"**
>
> *"I write a thin layer. The tool calls the API, picks out the few fields that the model needs, and turns errors into helpful texts. The API key stays in the server and never reaches the model. I can also generate tools from the API's description, but that's mostly a quick start."*

**Picture this.** The reviews belong to another company, with its own API. Your server is the interpreter: it understands both sides, and it doesn't translate every cough.

**This is probably the most common case at work:** the data already has an API, and the model should be able to use it.

**First a small API to practise with.** Save it as `reviews_api.py`:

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

You don't have to understand this file. It stands for the other company. Start it with `uv run python reviews_api.py` and leave it running.

**Now your server,** `reviews_server.py`:

```python
from urllib.parse import quote

import httpx2
from fastmcp import Context, FastMCP
from fastmcp.exceptions import ToolError
from fastmcp.server.lifespan import lifespan


@lifespan
async def open_api(server):
    async with httpx2.AsyncClient(base_url="http://127.0.0.1:9000", timeout=10) as api:
        yield {"api": api}


mcp = FastMCP("Reviews", lifespan=open_api, mask_error_details=True)


@mcp.tool(annotations={"readOnlyHint": True})
async def get_reviews(movie_title: str, ctx: Context) -> dict:
    """Get the average stars and up to three reviews of one movie."""
    api = ctx.lifespan_context["api"]
    try:
        answer = await api.get(f"/reviews/{quote(movie_title.lower(), safe='')}")
    except httpx2.TransportError:
        raise ToolError("The review service can't be reached. Try again later.")
    if answer.status_code == 404:
        return {"average": None, "reviews": []}
    if answer.status_code == 429:
        raise ToolError("Too many requests. Wait a minute, then try again.")
    if answer.status_code >= 400:
        raise ToolError("The review service has a problem. Try again later.")
    items = answer.json()["items"]
    average = sum(i["stars"] for i in items) / len(items)
    return {"average": average, "reviews": [i["text"] for i in items[:3]]}


if __name__ == "__main__":
    mcp.run()
```

```bash
uv run fastmcp call reviews_server.py get_reviews movie_title=Dune
```

```output
{
  "average": 4.5,
  "reviews": [
    "Wow!",
    "Long, but great."
  ]
}
```

**What happened?**

| Part | Why |
|---|---|
| `lifespan` | Opens the connection **once** when the server starts, and closes it at the end. Everything after `yield` is the closing |
| `ctx: Context` | FastMCP hands this in. The model never sees it as an input |
| `quote(...)` | Makes the title safe for a web address. `../admin` can't leave the folder |
| `timeout=10` | Never wait forever for somebody else |
| `404` → empty list | "Unknown" isn't a failure (Chapter 4) |
| `internal_id` is missing in the result | The model doesn't need it |

Now stop the API with `Ctrl+C` and call again:

```output
Error: The review service can't be reached. Try again later.
```

**Where does the API key go?** Into an environment variable, and from there into the header of the connection: `headers={"Authorization": f"Bearer {os.environ['REVIEWS_KEY']}"}`. Never into a tool's input. Otherwise the model sees it.

**Written by hand or converted automatically?** Many APIs publish a description called OpenAPI. FastMCP can turn it into tools with `FastMCP.from_openapi(...)`. For a small example API, I got this:

```output
get_reviews_reviews - Get Reviews
clear_cache_admin_cache_delete - Clear Cache
```

Look at the second line: a tool that **deletes** the cache came along, and nobody asked for it.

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

**The first step costs nothing and takes a second.** You need two packages:

```bash
uv add --dev pytest pytest-asyncio
```

Write this into a file `pytest.ini`, so that async tests run:

```text
[pytest]
asyncio_mode = auto
```

**`test_server.py`:**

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

```python
from fastmcp import Context, FastMCP
from mcp.types import ElicitRequest, ElicitRequestFormParams, InputRequiredResult

mcp = FastMCP("Cinema")


@mcp.tool
async def reserve_row(movie_title: str, ctx: Context) -> str | InputRequiredResult:
    """Reserve two seats together. The user chooses the row."""
    if ctx.input_responses is None:
        question = ElicitRequest(
            method="elicitation/create",
            params=ElicitRequestFormParams(
                message="Which row?",
                requested_schema={
                    "type": "object",
                    "properties": {"row": {"type": "string", "enum": ["front", "middle", "back"]}},
                    "required": ["row"],
                },
            ),
        )
        return InputRequiredResult(result_type="input_required", input_requests={"row": question})

    answer = ctx.input_responses["row"]
    if answer.action != "accept":
        return "Nothing reserved."
    return f"Two seats for {movie_title}, {answer.content['row']} row."
```

**The app's side.** Here a function plays the user, who chooses "back":

```python
from fastmcp import Client
from fastmcp.client.elicitation import ElicitResult


async def ask_user(message, response_type, params, ctx):
    print("Question:", message)
    return ElicitResult(action="accept", content=response_type(row="back"))


async with Client(mcp, elicitation_handler=ask_user) as client:
    result = await client.call_tool("reserve_row", {"movie_title": "Dune"})
    print(result.data)
```

```output
Question: Which row?
Two seats for Dune, back row.
```

**The user has three choices:** `accept`, `decline` (no) and `cancel` (closed the window). Always handle all three.

> [!WARNING]
> - **Not every app can show questions.** Without that ability the call fails with `Elicitation not supported`. Often a normal input, `row`, is simpler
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

**That explains the code in 7.4.** The function runs twice, from the top. The first time `ctx.input_responses` is `None`, so it asks. The second time the answer is there.

**So be careful:** everything above the question runs twice. Don't book anything there.

**A note for later:** the server can also send a small sealed text along (`request_state`) and get it back in step 4. If several copies of the server run, they need the same secret key for it.

## 7.6 Slow tools: progress, cancel, time limit

*Later reading.*

```python
@mcp.tool(timeout=3)
async def print_tickets(count: int, ctx: Context) -> str:
    """Print tickets, one after the other."""
    for done in range(1, count + 1):
        await asyncio.sleep(0.5)
        await ctx.report_progress(done, count)
    return f"{count} tickets printed"
```

The app decides how to show it. Here it simply prints each message:

```python
async def show(progress, total, message):
    print(f"{progress:.0f} of {total:.0f}")


async with Client(mcp, progress_handler=show) as client:
    print((await client.call_tool("print_tickets", {"count": 3})).data)
```

```output
1 of 3
2 of 3
3 of 3
3 tickets printed
```

**With 20 tickets** it takes longer than 3 seconds, so FastMCP stops the tool:

```output
Tool 'print_tickets' execution timed out after 3.0s
```

| You want | How |
|---|---|
| Show progress | `ctx.report_progress(done, total)` |
| A limit in the server | `@mcp.tool(timeout=3)` |
| The user presses "Stop" | The app cancels the request, and your tool should stop as soon as possible |

> [!WARNING]
> **Stopped doesn't mean undone.** In this example, five tickets were already printed. After a time-out, check what really happened before you repeat.

## 7.7 Jobs that take minutes: Tasks

*Later reading.*

> [!IMPORTANT]
> **🎤 "A report takes ten minutes. How do you offer it over MCP?"**
>
> *"Not in one open call, because connections break. The server starts the job, returns a number right away, and the app asks later whether it's done. MCP has an extension for that, called Tasks. Without it, I build the same with two tools: start the report, and get the report."*

**Picture this.** At the photo shop you get a receipt with a number. You don't stand at the counter for an hour. You come back and ask.

```bash
uv add "fastmcp[tasks]"
```

```python
import asyncio

from fastmcp import Client, FastMCP
from fastmcp_tasks import TasksExtension, call_tool_task

mcp = FastMCP("Cinema")
mcp.add_extension(TasksExtension())


@mcp.tool(task=True)
async def yearly_report(year: int) -> str:
    """Create the report of one year. This takes a while."""
    await asyncio.sleep(3)
    return f"Report {year}: 48,210 tickets"


async def main():
    async with Client(mcp) as client:
        task = await call_tool_task(client, "yearly_report", {"year": 2026})
        print((await task.status()).status)
        result = await task.result()
        print(result.data)


asyncio.run(main())
```

```output
working
Report 2026: 48,210 tickets
```

> [!TIP]
> **Good to know.** Tasks is an extension, so the app must support it too. In our sample only about 2% of the servers used it. Two normal tools, `start_report` and `get_report(job_id)`, work with every app.

## 7.8 One rule for all tools: middleware

*Later reading.*

You know middleware from LangChain. There it stands around the model and the tools of **your agent**. Here it stands around the tools of **your server**, whoever calls them.

```python
import time

from fastmcp.server.middleware import Middleware


class Stopwatch(Middleware):
    async def on_call_tool(self, context, call_next):
        start = time.perf_counter()
        result = await call_next(context)
        ms = (time.perf_counter() - start) * 1000
        print(f"{context.message.name}: {ms:.0f} ms")
        return result


mcp.add_middleware(Stopwatch())
```

A call to `check_showtimes`, with a small pause built in:

```output
check_showtimes: 203 ms
```

**Typical uses:** measure time, write a log, limit the number of calls. FastMCP brings ready ones for logging, limits and errors. It's a feature of FastMCP, not of MCP itself.

> [!WARNING]
> With stdio, write to `stderr` or a log file instead of using `print` (Chapter 2).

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
- **Elicitation** asks the user. The server says "I need more", and the app calls again
- **Long jobs:** give out a number and let the app ask later

## Practice

1. Add `cancel_booking(booking_id)` with the database. The seats must be free again
2. Write a test for it: cancel the same booking twice
3. Add a movie with an empty list of reviews to the practice API. What happens to the average? Repair it
4. Explain aloud: why does a function with elicitation run twice?
5. Which three endpoints of an API that you know would you never offer to a model?

## How this chapter was checked

- **Run on 2026-12-29** with FastMCP 4.2.11, Python 3.13 and pytest 9.2. All output blocks are real. The 20 guests at the same moment were a separate test
- **The OpenAPI example** used a small description that I wrote myself, with two addresses
- **The percentages** come from a text search in 361 public servers from the Registry (28 December 2026) and are estimates
- The stories, the 🎤 answers and the interview questions are *added by Claude*

## Sources and further reading

- MCP specification: [Elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation), [Multi round-trip requests](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr), [Progress](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/progress), [Cancellation](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/cancellation) and the [Tasks extension](https://modelcontextprotocol.io/extensions/tasks/overview)
- FastMCP docs: [Lifespan](https://gofastmcp.com/docs/servers/lifespan), [OpenAPI](https://gofastmcp.com/docs/integrations/openapi), [Testing](https://gofastmcp.com/docs/servers/testing), [Elicitation](https://gofastmcp.com/docs/servers/elicitation), [Tasks](https://gofastmcp.com/docs/servers/tasks) and [Middleware](https://gofastmcp.com/docs/servers/middleware)
