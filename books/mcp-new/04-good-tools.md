# Chapter 4: Good tools

**In this chapter:** a tool can work perfectly in your test, and the model still uses it wrongly. You learn what the model sees, and you turn the booking tool into one that a model understands and can safely repeat.

> [!NOTE]
> **How to read this chapter**
> - **First read: 4.1 to 4.8.** This is the most useful chapter for your work
> - **Later: 4.9 and 4.10.** Changing tools that people already use, and very large results
> - **You don't have to type anything.** The sections change `server.py` piece by piece. The whole finished file is at the end of 4.8, in a box that you can open
> - **You know from LangChain:** names, descriptions and inputs of a tool. Here you see what is special when strangers use your tool

## 4.1 Names and descriptions: what the model reads

> [!IMPORTANT]
> **🎤 "How does the model know which tool to use?"**
>
> *"It only sees the name, the description and the inputs, never my code. So I write them like instructions for a new colleague: what the tool does, when to use it, and what the result means. If the model picks the wrong tool, I check the description first."*

**Picture this.** A new colleague starts at the cinema. On the desk are four buttons, and each has only a small label. Label one says "Data". Would you press it?

**A weak tool:**

```python
@mcp.tool
def get_data(x: str) -> list[str]:
    """Gets data."""
```

**A good one:**

```python
from typing import Annotated


@mcp.tool
def find_showtimes(
    movie_title: Annotated[str, "Exact movie title, for example 'Inside Out'"],
) -> list[str]:
    """Find tonight's showtimes for one movie.

    Use this before you book. An empty list means: the movie isn't on tonight.
    """
    return SHOWS.get(movie_title, [])
```

`Annotated[str, "..."]` means: a text, and here is an explanation for the model.

**A good description answers three questions:**

| Question | In our example |
|---|---|
| **What** does it do? | "Find tonight's showtimes for one movie" |
| **When** do I use it? | "Use this before you book" |
| **What does the result mean?** | "An empty list means: the movie isn't on tonight" |

**For the name:** start with a verb, such as `find_showtimes` or `cancel_booking`. Use only letters, digits, `_`, `-` and `.`, and no spaces.

## 4.2 Clear inputs

> [!IMPORTANT]
> **🎤 "How do you stop a model from sending wrong values?"**
>
> *"I describe the inputs strictly: the type, the limits, and the allowed values. The library checks every call before my function runs. If something is wrong, the model gets the error text and can try again."*

One booking may have at most 8 seats. Tell that to the model **and** check it, in one line:

```python
from pydantic import Field

seats: Annotated[int, Field(description="Number of seats", ge=1, le=8)]
```

`ge=1` means "at least 1", and `le=8` means "at most 8". The model sees both limits. Now somebody asks for 20 seats (this is the finished tool from 4.6, where `request_id` is explained):

```bash
uv run fastmcp call server.py book_seats movie_title=Dune "time=7:00 PM" seats=20 request_id=a1
```

```output
Error: 1 validation error for call[book_seats]
seats
  Input should be less than or equal to 8 [type=less_than_equal, input_value=20,
input_type=int]
```

*Shortened: the last line with a link is left out.*

**What happened?** Your function never started. The model reads "less than or equal to 8" and can tell the user, or ask again with fewer seats.

**Three more helpers:**

| You want | Write |
|---|---|
| Only a few allowed values | `Literal["adult", "child"]` |
| A real date | `date` instead of `str` |
| An input that may be missing | A default, such as `limit: int = 10` |

## 4.3 Structured results: text for the model, data for programs

> [!IMPORTANT]
> **🎤 "What is structured output in MCP?"**
>
> *"A tool can send its result twice: as text for the model, and as data with fixed fields for a program. The tool can also announce the fields in advance, in an output schema. Then the app doesn't have to cut values out of a sentence."*

"Booked: 2 seats for Dune, 24 euros" is fine for reading. But an app that wants to show the price would have to search for it in the sentence. So describe the result as a small form:

```python
from pydantic import BaseModel


class Booking(BaseModel):
    booking_id: str
    movie_title: str
    time: str
    seats: int
    total_euros: int
```

If the tool says `-> Booking`, FastMCP does the rest:

```bash
uv run fastmcp call server.py book_seats movie_title=Dune "time=7:00 PM" seats=2 request_id=a1
```

```output
{
  "booking_id": "B1",
  "movie_title": "Dune",
  "time": "7:00 PM",
  "seats": 2,
  "total_euros": 24
}
```

**In the message there are now two parts:**

| Part | Who uses it? |
|---|---|
| `content`: the result as text | The model |
| `structuredContent`: the same as data | Programs, for example the app's own display |

**Return only what is needed.** Every field costs tokens, and everything you return can be seen by the model. A customer's phone number doesn't belong in a showtime.

## 4.4 Two kinds of errors

> [!IMPORTANT]
> **🎤 "What is the difference between a protocol error and a tool error?"**
>
> *"A protocol error means that the request itself was wrong, for example a method that doesn't exist. The model can rarely repair that. A tool error is a normal result with `isError: true` and a helpful text. The model reads it and can try again, with a better time for example."*

**Picture this.** You ask the clerk for the 8 PM show.

- **"No show at 8. We have 7:00 and 9:30."** You can do something with that. This is a **tool error**
- **You speak into a phone with no connection.** Nobody understood you. This is a **protocol error**

**So write errors that help.** Raise a `ToolError` that names the problem **and** the way out:

```python
from fastmcp.exceptions import ToolError

times = SHOWS.get(movie_title, [])
if time not in times:
    raise ToolError(f"No show of {movie_title} at {time}. Tonight's times: {', '.join(times) or 'none'}.")
```

```bash
uv run fastmcp call server.py book_seats movie_title=Dune "time=8:00 PM" seats=2 request_id=a1
```

```output
Error: No show of Dune at 8:00 PM. Tonight's times: 7:00 PM, 9:30 PM.
```

The model can now offer 7:00 or 9:30 by itself, without asking you.

**A special case: a tool that doesn't exist.** A model sometimes invents a name, for example `fly_to_moon`. What comes back?

| Who | What comes back |
|---|---|
| The MCP specification | A **protocol error** with the code `-32602` |
| FastMCP | A **normal result** with `isError: true` and the text `Unknown tool: 'fly_to_moon'` |

FastMCP's way has an advantage: the model can read the text and choose another tool. In an interview, name the rule first, then say that libraries may differ. If you write a client, expect both.

> [!WARNING]
> **An unexpected error can give away secrets.** Suppose the database fails with "Login failed for user admin with password 1234". With the normal setting, FastMCP sends this text to the client, and so to the model:
>
> `Error calling tool 'a': Login failed for user admin with password 1234`
>
> Switch that off with one setting:
>
> ```python
> mcp = FastMCP("Cinema", mask_error_details=True)
> ```
>
> Now the client only sees `Error calling tool 'a'`. Your own `ToolError` texts still arrive, because you wrote them on purpose. The details stay in your server's log.

## 4.5 Empty is not an error

> [!IMPORTANT]
> **🎤 "What should a tool return when it finds nothing?"**
>
> *"An empty result, not an error. And the other way round: if the database is down, I never return an empty list. Otherwise the model says 'You have no bookings', although nobody could look."*

**Three cases must look different:**

| What happened | Return | The model says |
|---|---|---|
| Found something | The data | "At 7:00 and 9:30" |
| Looked, found nothing | An empty list | "Barbie isn't on tonight" |
| **Couldn't look** | A `ToolError` | "The system is down, try later" |

```bash
uv run fastmcp call server.py find_showtimes movie_title=Barbie
```

```output
{
  "result": []
}
```

**The dangerous mistake** is this one:

```python
try:
    return load_bookings(user)
except Exception:
    return []        # looks tidy, but it's a lie
```

The program doesn't crash, and nobody notices the problem. But the guest hears "You have no booking" and stays at home.

## 4.6 Safe to repeat

> [!IMPORTANT]
> **🎤 "The answer of a tool call gets lost. Can the app simply call again?"**
>
> *"For reading, yes. For a booking or a payment, only if the tool is built for it. The first call may already have worked. So each request carries an ID, and if the same ID comes again, the server returns the first result instead of booking twice. This is called idempotent."*

**Picture this.** You press "Pay" and your Wi-Fi drops. Did it work? If you press again, you may pay twice.

**The fix is a request ID.** Same ID = same booking:

```python
PRICE = 12  # euros for one seat
BOOKINGS = {}


@mcp.tool
def book_seats(
    movie_title: Annotated[str, "Exact movie title"],
    time: Annotated[str, "Showtime from find_showtimes, for example '7:00 PM'"],
    seats: Annotated[int, Field(description="Number of seats", ge=1, le=8)],
    request_id: Annotated[str, "A new random ID for each new booking. If you repeat a call, send the same ID again"],
) -> Booking:
    """Book seats for one show tonight. Ask the user before you call this."""
    if request_id in BOOKINGS:
        old = BOOKINGS[request_id]
        if (old.movie_title, old.time, old.seats) != (movie_title, time, seats):
            raise ToolError("This request_id belongs to another booking. Use a new one.")
        return old
    ...  # check the time, as in 4.4
    booking = Booking(
        booking_id=f"B{len(BOOKINGS) + 1}",
        movie_title=movie_title,
        time=time,
        seats=seats,
        total_euros=seats * PRICE,
    )
    BOOKINGS[request_id] = booking
    return booking
```

**Test it:** send the same call twice.

```python
order = {"movie_title": "Dune", "time": "7:00 PM", "seats": 2, "request_id": "a1"}
first = await client.call_tool("book_seats", order)
second = await client.call_tool("book_seats", order)
print(first.data.booking_id, second.data.booking_id)
```

```output
B1 B1
```

**What happened?** The second call found the ID `a1` and returned the old booking. Without this check you'd get `B1 B2`, and pay for four seats.

**And a different order with the same ID?** I sent `a1` again, but for 9:30 PM and 5 seats. The server must not simply answer "B1", or the guest believes that the new order worked:

```output
This request_id belongs to another booking. Use a new one.
```

> [!TIP]
> **Good to know.** The model has to send the same ID again, and it can make mistakes. Where money is involved, also check on the server: does this user already have the same booking from the last minute?

## 4.7 Hints on a tool: annotations

> [!IMPORTANT]
> **🎤 "What are tool annotations, and can you trust them?"**
>
> *"Small hints about a tool: it only reads, it can delete, it's safe to repeat. An app can use them, for example to ask the user before a dangerous tool. But the server writes them itself, so a bad server can lie. I only trust them from servers that I trust."*

```python
@mcp.tool(annotations={"readOnlyHint": True})
def find_showtimes(...):

@mcp.tool(annotations={"readOnlyHint": False, "destructiveHint": False, "idempotentHint": True})
def book_seats(...):
```

| Hint | Question | If you say nothing |
|---|---|---|
| `readOnlyHint` | Does it only read? | No |
| `destructiveHint` | Can it delete or overwrite something? | **Yes** |
| `idempotentHint` | Does a repeat change nothing more? | No |
| `openWorldHint` | Does it touch the outside world, like a web search? | **Yes** |

**See the pattern?** Without hints, an app should expect the worst. So it's worth marking your harmless tools as "only reads".

> [!WARNING]
> **A hint protects nothing.** It's a sticker on the door, not a lock. The real check belongs in your code (Chapter 8).

## 4.8 From an API to good tools

> [!IMPORTANT]
> **🎤 "Your company's API has 80 endpoints. Do you make 80 tools?"**
>
> *"No. All those descriptions fill the model's context, and similar tools get mixed up. I start from the tasks of the users and build a few tools for them. One tool may call several endpoints. I add more only when a real task is missing."*

**Picture this.** The cinema's API has `GET /shows`, `GET /halls`, `GET /seats` and `GET /prices`. A guest asks: "Can four of us still get into Dune tonight, and what does it cost?"

| One tool for each endpoint | One tool for the task |
|---|---|
| The model calls 4 tools and puts it all together | `check_group_visit("Dune", 4)` |
| 4 chances for a mistake | 1 call, and your code calculates |
| 4 long results in the context | 1 short answer |

**Three rules for the cut:**

1. **One tool for one task** that a user would name
2. **Keep reading and changing apart.** "Show" and "cancel" never belong in one tool. Otherwise the app can't allow one and ask for the other
3. **No tool that can do everything.** `run_sql(query)` looks practical, but it lets the model do anything. More on that in Chapter 9

**A good test:** give the model ten real questions, and look which tools it picks. Better labels often help more than new code.

**The finished `server.py`.** It puts together everything from 4.1 to 4.7:

<details><summary>Show the whole file</summary>

```python
from typing import Annotated

from fastmcp import FastMCP
from fastmcp.exceptions import ToolError
from pydantic import BaseModel, Field

mcp = FastMCP("Cinema", mask_error_details=True)

SHOWS = {"Dune": ["7:00 PM", "9:30 PM"], "Inside Out": ["4:00 PM"]}
PRICE = 12  # euros for one seat
BOOKINGS = {}


class Booking(BaseModel):
    booking_id: str
    movie_title: str
    time: str
    seats: int
    total_euros: int


@mcp.tool(annotations={"readOnlyHint": True})
def find_showtimes(
    movie_title: Annotated[str, "Exact movie title, for example 'Inside Out'"],
) -> list[str]:
    """Find tonight's showtimes for one movie.

    Use this before you book. An empty list means: the movie isn't on tonight.
    """
    return SHOWS.get(movie_title, [])


@mcp.tool(annotations={"readOnlyHint": False, "destructiveHint": False, "idempotentHint": True})
def book_seats(
    movie_title: Annotated[str, "Exact movie title"],
    time: Annotated[str, "Showtime from find_showtimes, for example '7:00 PM'"],
    seats: Annotated[int, Field(description="Number of seats", ge=1, le=8)],
    request_id: Annotated[str, "A new random ID for each new booking. If you repeat a call, send the same ID again"],
) -> Booking:
    """Book seats for one show tonight. Ask the user before you call this."""
    if request_id in BOOKINGS:
        old = BOOKINGS[request_id]
        if (old.movie_title, old.time, old.seats) != (movie_title, time, seats):
            raise ToolError("This request_id belongs to another booking. Use a new one.")
        return old
    times = SHOWS.get(movie_title, [])
    if time not in times:
        raise ToolError(f"No show of {movie_title} at {time}. Tonight's times: {', '.join(times) or 'none'}.")
    booking = Booking(
        booking_id=f"B{len(BOOKINGS) + 1}",
        movie_title=movie_title,
        time=time,
        seats=seats,
        total_euros=seats * PRICE,
    )
    BOOKINGS[request_id] = booking
    return booking


if __name__ == "__main__":
    mcp.run()
```

</details>

> [!TIP]
> **First read done.** You can now build tools that a model understands: clear label, strict inputs, tidy results, helpful errors, safe to repeat. Go on to Chapter 5 and see what is really sent.

## 4.9 Changing a tool that people already use

*Later reading.*

> [!IMPORTANT]
> **🎤 "How do you change a tool without breaking the apps that use it?"**
>
> *"I only add things: a new tool, or a new input with a default. I don't rename or remove anything right away. The old tool stays for a while, with a note in its description. And a small test compares the list of tools with the last release."*

| Change | Safe? |
|---|---|
| New tool | Yes |
| New input with a default | Yes |
| New **required** input | No, old calls fail |
| Rename a tool or an input | No |
| New meaning for the same field | No, and nobody gets an error |
| New description | Careful: the model may choose differently |

**A small test helps.** It saves the names of all tools and inputs once, and compares them before each release. I renamed `find_showtimes` to see what it says:

```output
MISSING TOOL: find_showtimes
```

In a team, let the build stop when something is missing.

**A new description needs another test: does the model still pick the right tool?** Write down 20 to 50 typical questions, each with the tool that you expect. Send each question to the model with your list of tools, and only look at which tool it asks for. Nothing has to be booked for that.

| Question | Expected | Old text | New text |
|---|---|---|---|
| "When is Dune on?" | `find_showtimes` | ✓ | ✓ |
| "Two seats for Dune at 7, please" | `book_seats` | ✓ | ✓ |
| "Is there still room at 9:30?" | `find_showtimes` | ✗ `book_seats` | ✓ |
| "Thank you, bye!" | No tool | ✓ | ✓ |
| **Right** | | **3 of 4** | **4 of 4** |

*This table is an invented example. I had no real model here.*

A model doesn't always answer the same way, so ask each question a few times. **In an interview:** *"I have a list of real questions with the expected tool. I measure how often the model is right, before and after each change of a description."*

## 4.10 Very large results

*Later reading.*

> [!IMPORTANT]
> **🎤 "A tool would return 40,000 rows. What do you do?"**
>
> *"I never send them all. The tool has filters and a small limit, and it returns page by page, with a marker for the next page. If the user needs a total, the server calculates it. For a big file, I return a link instead of the content."*

```python
ALL = [{"id": i, "movie": "Dune", "seats": 2} for i in range(1, 40_001)]


@mcp.tool(annotations={"readOnlyHint": True})
def list_bookings(
    movie_title: Annotated[str, "Exact movie title"],
    after_id: Annotated[int, "Start after this booking. For the next page, use next_after_id"] = 0,
    limit: Annotated[int, Field(description="How many bookings", ge=1, le=50)] = 3,
) -> dict:
    """List the bookings of one movie, page by page."""
    found = [b for b in ALL if b["movie"] == movie_title and b["id"] > after_id]
    page = found[:limit]
    more = len(found) > limit
    return {"bookings": page, "next_after_id": page[-1]["id"] if more else None}
```

`ALL` stands for a table with 40,000 bookings. The next page, with one booking:

```bash
uv run fastmcp call server.py list_bookings movie_title=Dune after_id=3 limit=1
```

```output
{
  "bookings": [
    {
      "id": 4,
      "movie": "Dune",
      "seats": 2
    }
  ],
  "next_after_id": 4
}
```

`next_after_id: 4` means: there is more, go on after 4. On the last page it is `null`.

**Which way fits?**

| The user wants | Give |
|---|---|
| "How many bookings?" | A tool that counts. One number |
| "Show me the latest" | A page with a small limit |
| "The whole list as a file" | A link to the file (`resource_link`) |

> [!TIP]
> **Don't mix this up.** MCP can also page the **list of tools**, if a server has very many. The app does that by itself. The rows inside **your result** are your job.

## 4.11 Interview corner

**What interviewers listen for:** you look at a tool from the model's side, and you think of the lost answer.

### 🟢 Basic

<details class="qa"><summary>1. The model picks the wrong tool. Where do you look first?</summary>

- At the names and descriptions. Are two tools similar? Does each say when to use it?
- *Stronger answer:* I collect real questions with the expected tool, change one description, and compare again

</details>

<details class="qa"><summary>2. What does `isError: true` mean?</summary>

- The tool ran into a problem, and the text explains it. The model can read it and try something else
- *Stronger answer:* it isn't a protocol error. The request itself was fine

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. A guest got two bookings after a time-out. What went wrong?</summary>

- The first call worked, but the answer got lost. The app tried again, and the tool wasn't idempotent
- *Stronger answer:* a request ID, saved together with the booking in one step in the database, so that even two calls at the same time make only one booking

</details>

<details class="qa"><summary>4. May an app skip the question to the user because a tool says "readOnlyHint: true"?</summary>

- Only if it trusts the server. The hint comes from the server itself
- *Stronger answer:* for unknown servers the app should treat it as untrusted, and ask

</details>

<details class="qa"><summary>5. The model calls a tool that doesn't exist. What comes back?</summary>

- By the specification, a protocol error with the code `-32602`
- *Stronger answer:* some libraries, such as FastMCP, return a normal result with `isError: true` instead, so that the model can read it. My client handles both

</details>

### 🔴 Senior

<details class="qa"><summary>6. You wrap an API with 80 endpoints. How do you find the right tools?</summary>

- From the ten most common tasks of the users, not from the list of endpoints
- *Stronger answer:* reading and changing apart, a small set first, then measure: does the model pick the right tool, how many calls does a task need, how many tokens? Add tools only for tasks that fail

</details>

<details class="qa"><summary>7. Your tool returns an empty list in every error case. Why is that dangerous?</summary>

- The model reports "nothing found", although nobody could look. A failure looks like a fact
- *Stronger answer:* three separate cases, a test for each, and an alert when errors rise

</details>

## Recap

- **The model sees only the label:** name, description, inputs. It never sees your code
- **Strict inputs** stop wrong values before your function runs
- **Structured results:** text for the model, data for programs
- **A helpful error** names the problem and the way out. Hide unexpected errors with `mask_error_details=True`
- **Empty** means "looked and found nothing". Never use it for "couldn't look"
- **Same request ID, same booking**
- **Hints are stickers, not locks**
- **Few tools for real tasks,** and reading separate from changing

## Practice

1. Improve this label: `def process(d: str)` with "Processes data."
2. Add a tool `cancel_booking(booking_id)`. Which hints fit? What does it say if the booking doesn't exist?
3. Call `book_seats` twice with the same ID, then with a new one. What changes?
4. Say aloud: what is the difference between a protocol error and a tool error?
5. Take an API that you know. Write down its five most common tasks, and design five tools

## How this chapter was checked

- **Run on 2026-12-29** with FastMCP 4.2.12 and Python 3.13. I copied the finished file out of this chapter and ran it. The output blocks are real, some shortened where it says so
- **The rules** for names, errors (also the unknown tool) and hints were compared with the MCP specification of 2026-07-28
- The stories, the 🎤 answers, the examples and the interview questions are *added by Claude*

## Sources and further reading

- MCP specification: [Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) (names, errors, structured content) and [ToolAnnotations](https://modelcontextprotocol.io/specification/2026-07-28/schema#toolannotations)
- FastMCP docs: [Tools](https://gofastmcp.com/docs/servers/tools)
