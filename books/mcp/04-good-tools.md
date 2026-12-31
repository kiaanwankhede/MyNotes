# Chapter 4: Good tools

**In this chapter:** a tool can work perfectly in your test, and the model still uses it wrongly. You learn what the model sees, and you turn the booking tool into one that a model understands and can safely repeat.

> [!NOTE]
> **How to read this chapter**
> - **First read: 4.1 to 4.8.** This is the most useful chapter for your work
> - **Later: 4.9 and 4.10.** Changing tools that people already use, and very large results
> - **You don't have to type anything.** Each section improves one part of `server.py`. In 4.6 the parts come together in the finished booking tool
> - **You know from LangChain:** names, descriptions and inputs of a tool. Here you see what is special when strangers use your tool

## 4.1 Names and descriptions: what the model reads

> [!IMPORTANT]
> **🎤 "How does the model know which tool to use?"**
>
> *"It only sees the name, the description and the inputs, never my code. So I write them like instructions for a new colleague: what the tool does, when to use it, and what the result means. If the model picks the wrong tool, I check the description first."*

Imagine that you start a new job at the cinema. On your desk are four buttons, and each has a small label. The first one says "Data". Would you press it?

You wouldn't dare. Data of what? And what happens then? But that's exactly the situation of a model that gets this tool:

```python
@mcp.tool
def get_data(x: str) -> list[str]:
    """Gets data."""
```

The code behind it may be excellent. The model doesn't know, because it never sees the code. In Chapter 2 you saw what it gets: name, description, schema of the inputs. That's the label on the button, and it's **all** there is.

So what does the model do with these labels? With every question, the app sends the whole list of tools along. The model compares the question "When is Dune on?" with each description and chooses the one that fits best. If the description says nothing, it has to guess from the name. And if two descriptions sound alike, it will sometimes take the wrong one.

**Now the same tool with a good label:**

```python
from typing import Annotated

from fastmcp import FastMCP

mcp = FastMCP("Cinema")

SHOWS = {
    "Dune": ["7:00 PM", "9:30 PM"],
    "Inside Out": ["4:00 PM"],
}

Title = Annotated[str, "Exact movie title, like 'Inside Out'"]


@mcp.tool
def find_showtimes(movie_title: Title) -> list[str]:
    """Find tonight's showtimes for one movie.

    Use this before you book.
    An empty list means: the movie isn't on tonight.
    """
    return SHOWS.get(movie_title, [])
```

There's one new word, `Annotated`. It means: "this is a `str`, **and** here is a note about it". Python ignores the note. FastMCP writes it into the schema, so each input gets its own small description. I gave the whole thing the name `Title`, because the booking tool will need it again.

**Look at the docstring with the eyes of the new colleague.** It answers the three questions that you'd ask:

| Question | In our example |
|---|---|
| **What** does it do? | "Find tonight's showtimes for one movie" |
| **When** do I use it? | "Use this before you book" |
| **What does the result mean?** | "An empty list means: the movie isn't on tonight" |

Most programmers write only the first line. The second and the third are the ones that help the model, because they say things that nobody can guess from the name.

**And the name itself?** Start with a verb, such as `find_showtimes` or `cancel_booking`, because a tool is an action. Use only letters, digits, `_`, `-` and `.`, and no spaces.

## 4.2 Clear inputs

> [!IMPORTANT]
> **🎤 "How do you stop a model from sending wrong values?"**
>
> *"I describe the inputs strictly: the type, the limits, and the allowed values. The library checks every call before my function runs. If something is wrong, the model gets the error text and can try again."*

The cinema has a rule: at most 8 seats in one booking. Where do you put this rule?

You could write it into the docstring: "at most 8 seats". Then the model knows it, but nobody checks. Or you could write an `if` into the function. Then it's checked, but the model finds out only after a failed call. You want both, and you want to write it only once.

That's what `Field` is for. It belongs to Pydantic, which you know from LangChain:

```python
from pydantic import Field

Seats = Annotated[int, Field(description="Number of seats",
                             ge=1, le=8)]
```

`ge` means "greater or equal", so at least 1. `le` means "less or equal", so at most 8. This one line does two jobs:

1. **Before the call,** the limits go into the schema, as `minimum: 1` and `maximum: 8`. The model reads them and usually stays inside
2. **During the call,** FastMCP checks the value. If it's outside, the call ends right there

Now somebody asks for 20 seats anyway. (This is the finished tool from 4.6. What `request_id` is for, you'll see there.)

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

**What happened?** Your function never started. The check stands in front of it like a doorman. And the text isn't only for you: the model reads "less than or equal to 8", understands what was wrong, and can tell the user or ask for fewer seats.

**Three more helpers of this kind:**

| You want | Write |
|---|---|
| Only a few allowed values | `Literal["adult", "child"]` |
| A real date | `date` instead of `str` |
| An input that may be missing | A default, such as `limit: int = 10` |

The idea is always the same: **the more exactly you describe the input, the less the model has to guess, and the less you have to check yourself.**

## 4.3 Structured results: text for the model, data for programs

> [!IMPORTANT]
> **🎤 "What is structured output in MCP?"**
>
> *"A tool can send its result twice: as text for the model, and as data with fixed fields for a program. The tool can also announce the fields in advance, in an output schema. Then the app doesn't have to cut values out of a sentence."*

We've talked about what goes into a tool. Now, what comes out? Until now, `book_seats` returned a sentence: "Booked: 2 seats for Dune, 24 euros."

For a model, that's perfect. It reads the sentence and tells the guest. But suppose that the app wants to show the price in a nice box. A **program** has to find it, so it searches for the number before the word "euros". That works until you change the sentence. Then the box is empty, and nobody knows why.

People like sentences, programs like fields. So give them both. You describe the result as a small form, with a Pydantic class:

```python
from pydantic import BaseModel


class Booking(BaseModel):
    booking_id: str
    movie_title: str
    time: str
    seats: int
    total_euros: int
```

Then you write `-> Booking` at the function and return such an object. FastMCP does the rest:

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

**What travels in the message?** You already met the two parts at the end of Chapter 2:

| Part | Who uses it? |
|---|---|
| `content`: the result as text | The model |
| `structuredContent`: the same as data | Programs, for example the app's own display |

And there's a third piece, which is sent **earlier**. Because you wrote `-> Booking`, FastMCP puts an **output schema** into the list of tools. So the app knows before the first call: "this tool will return five fields, and `total_euros` is a whole number".

**One rule for the end: return only what is needed.** Every field costs tokens, and everything that you return can be seen by the model. A customer's phone number doesn't belong in a showtime.

## 4.4 Two kinds of errors

> [!IMPORTANT]
> **🎤 "What is the difference between a protocol error and a tool error?"**
>
> *"A protocol error means that the request itself was wrong, for example a method that doesn't exist. The model can rarely repair that. A tool error is a normal result with `isError: true` and a helpful text. The model reads it and can try again, with a better time for example."*

Something always goes wrong. The question is only **who can do something about it**, and that's the difference between the two kinds.

Go to the counter and ask for the 8 PM show. The clerk says: "No show at 8. We have 7:00 and 9:30." That's a refusal, but a useful one. You think for a second and say "then 7:00, please". This is a **tool error**. The request arrived, somebody understood it, and the answer explains the problem.

Now you call the cinema, and the line is dead. Nobody understood you. It doesn't help to choose another time. This is a **protocol error**.

In the messages, you can see the difference immediately. A tool error comes back in the `result`, because the call itself worked:

```json
"result": {
  "isError": true,
  "content": [{"type": "text", "text": "No show of Dune at 8:00 PM..."}]
}
```

A protocol error comes back in a separate field, with a number:

```json
"error": {"code": -32601, "message": "Method not found"}
```

**Why does that matter for you?** Because the `result` goes to the **model**, even when it says `isError: true`. An `error` usually stops at the **app**. So if you want the model to repair a mistake, it has to be a tool error, and it has to say what's wrong **and** what would be right.

In FastMCP, you raise a `ToolError`:

```python
from fastmcp.exceptions import ToolError


def check_time(movie_title, time):
    times = SHOWS.get(movie_title, [])
    if time not in times:
        tonight = ", ".join(times) or "none"
        raise ToolError(f"No show of {movie_title} at {time}. "
                        f"Tonight's times: {tonight}.")
```

```bash
uv run fastmcp call server.py book_seats movie_title=Dune "time=8:00 PM" seats=2 request_id=a1
```

```output
Error: No show of Dune at 8:00 PM. Tonight's times: 7:00 PM, 9:30 PM.
```

The first sentence names the problem, the second names the way out. The model can now offer 7:00 or 9:30 by itself, without another call.

**A special case that interviewers like: a tool that doesn't exist.** A model sometimes invents a name, for example `fly_to_moon`. Is that a protocol error or a tool error?

| Who | What comes back |
|---|---|
| The MCP specification | A **protocol error** with the code `-32602` |
| FastMCP | A **normal result** with `isError: true` and the text `Unknown tool: 'fly_to_moon'` |

The two don't agree. FastMCP's way has an advantage, and you can now say why: the text reaches the model, and the model can choose another tool. In an interview, name the rule first, then say that libraries may differ. If you write a client, expect both.

> [!WARNING]
> **An unexpected error can give away secrets.** Suppose the database fails with "Login failed for user admin with password 1234". With the normal setting, FastMCP sends this text to the client, and so to the model:
>
> `Error calling tool 'a': Login failed for user admin with password 1234`
>
> One setting stops that: `FastMCP("Cinema", mask_error_details=True)`. Now the client only sees `Error calling tool 'a'`. Your own `ToolError` texts still arrive, because you wrote them on purpose. The details stay in your server's log.

## 4.5 Empty is not an error

> [!IMPORTANT]
> **🎤 "What should a tool return when it finds nothing?"**
>
> *"An empty result, not an error. And the other way round: if the database is down, I never return an empty list. Otherwise the model says 'You have no bookings', although nobody could look."*

This section is short, but the mistake in it is one of the most common in real projects. Let me ask you: a guest wants to see Barbie, and Barbie isn't on. Did something go wrong?

No. Somebody looked, carefully, and the answer is "nothing". That's a **correct answer**, so it's a normal result:

```bash
uv run fastmcp call server.py find_showtimes movie_title=Barbie
```

```output
{
  "result": []
}
```

Now the opposite case. The database is down, and the tool couldn't look at all. Here an error is right, because the honest answer is "I don't know". But many programs do this:

```python
try:
    return load_bookings(user)
except Exception:
    return []        # looks tidy, but it's a lie
```

It looks like clean programming: the server doesn't crash. But follow the empty list on its way. The model gets `[]` and thinks what everybody would think: there are none. So it tells the guest in a friendly voice: "You have no booking for tonight." The guest **has** one, and stays at home.

A crash would have been better, because somebody would have noticed it. So keep the **three cases** apart:

| What happened | Return | The model says |
|---|---|---|
| Found something | The data | "At 7:00 and 9:30" |
| Looked, found nothing | An empty list | "Barbie isn't on tonight" |
| **Couldn't look** | A `ToolError` | "The system is down, try later" |

## 4.6 Safe to repeat

> [!IMPORTANT]
> **🎤 "The answer of a tool call gets lost. Can the app simply call again?"**
>
> *"For reading, yes. For a booking or a payment, only if the tool is built for it. The first call may already have worked. So each request carries an ID, and if the same ID comes again, the server returns the first result instead of booking twice. This is called idempotent."*

You know this situation from your own life. You buy something online, press "Pay", and at that moment your Wi-Fi drops. The page doesn't load. Did it work?

You can't know. There are two possibilities, and from outside they look exactly the same:

1. Your request got lost **on the way there**. Nothing was paid
2. The shop took the money, and only the **answer** got lost on the way back

If you press again in case 1, everything is fine. In case 2, you pay twice.

An app that calls your tool has the same problem. After a lost answer it will often try again, and it can't know which case it is. So the **server** has to make the repeat harmless. How? It has to recognise: "this is the same order as before, not a new one". But two orders for 2 seats at 7:00 PM may look alike and still be two real orders, from two friends.

The way out: the caller gives each order its own number, a **request ID**. A new order gets a new number. A repeat gets **the same** number again. Then the server only has to look into its book.

Here is the finished booking tool. First the inputs. You know `Title` and `Seats`, and the note at `request_id` explains the rule to the model:

```python
RequestId = Annotated[str, "A new random ID for each new booking. "
                           "If you repeat a call, send the same ID"]
PRICE = 12     # euros for one seat
BOOKINGS = {}  # request_id -> booking
```

And the function:

```python
@mcp.tool
def book_seats(movie_title: Title, time: str, seats: Seats,
               request_id: RequestId) -> Booking:
    """Book seats for one show tonight.

    Take the time from find_showtimes. Ask the user first.
    """
    old = BOOKINGS.get(request_id)
    if old:                                       # seen before?
        order = (movie_title, time, seats)
        if (old.movie_title, old.time, old.seats) != order:
            raise ToolError("This request_id belongs to another "
                            "booking. Use a new one.")
        return old

    check_time(movie_title, time)                 # from 4.4
    booking = Booking(booking_id=f"B{len(BOOKINGS) + 1}",
                      movie_title=movie_title, time=time,
                      seats=seats, total_euros=seats * PRICE)
    BOOKINGS[request_id] = booking                # remember it
    return booking
```

Read it in three steps. **Was this ID here before?** Then give back the old booking and do nothing else. **Is it new?** Then check the time and book. **At the end,** write the ID into the book, so that the next repeat is recognised.

**Test it:** send the same call twice.

```python
order = {"movie_title": "Dune", "time": "7:00 PM",
         "seats": 2, "request_id": "a1"}
first = await client.call_tool("book_seats", order)
second = await client.call_tool("book_seats", order)
print(first.data.booking_id, second.data.booking_id)
```

```output
B1 B1
```

**What happened?** The second call found the ID `a1` and returned the old booking. Without this check you'd get `B1 B2`, and pay for four seats. A tool with this property, that a repeat changes nothing more, is called **idempotent**.

**Now the `if` in the middle. Why isn't "seen before" enough?** Suppose that the model makes a mistake and uses `a1` for a completely new order, 5 seats at 9:30 PM. If the server simply answered "B1", the guest would believe that the new order worked. So the server compares the details, and refuses:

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

Put yourself in the app's place for a moment. It gets a list of ten tools and would like to know: which of them may I run without a question, and before which should I ask the user? The description is written for the model, in free text. A program can't rely on it.

So MCP has four small yes-or-no fields for the **app**, called annotations:

```python
@mcp.tool(annotations={"readOnlyHint": True})
def find_showtimes(...): ...


@mcp.tool(annotations={"readOnlyHint": False,
                       "destructiveHint": False,
                       "idempotentHint": True})
def book_seats(...): ...
```

| Hint | Question | If you say nothing |
|---|---|---|
| `readOnlyHint` | Does it only read? | No |
| `destructiveHint` | Can it delete or overwrite something? | **Yes** |
| `idempotentHint` | Does a repeat change nothing more? | No |
| `openWorldHint` | Does it touch the outside world, like a web search? | **Yes** |

Look at the last column. Do you see the pattern? Without hints, an app should expect the **worst**: this tool changes things, may destroy something, and can't be repeated. That's sensible, but it means that an app may ask the user even before your harmless showtimes. So it's worth marking the tools that only read.

And look at `idempotentHint: True` at `book_seats`. You may say this only **because** of the work in 4.6. The hint doesn't make the tool safe to repeat. It only reports that you made it so.

> [!WARNING]
> **A hint protects nothing.** It's a sticker on the door, not a lock. Every server writes its own stickers, also a bad one. The real check belongs in your code (Chapter 8).

## 4.8 From an API to good tools

> [!IMPORTANT]
> **🎤 "Your company's API has 80 endpoints. Do you make 80 tools?"**
>
> *"No. All those descriptions fill the model's context, and similar tools get mixed up. I start from the tasks of the users and build a few tools for them. One tool may call several endpoints. I add more only when a real task is missing."*

This is where theory meets work. Your company has an API, your boss wants MCP, and the first idea is: one tool for each endpoint. It's quick, a script can do it. Let's see what happens with it.

The cinema's API has `GET /shows`, `GET /halls`, `GET /seats` and `GET /prices`. A guest asks: "Can four of us still get into Dune tonight, and what does it cost?"

With four tools, the model has to work like this: ask for the shows, find the hall of the 7:00 show, ask for the seats of this hall, count the free ones, ask for the prices, and multiply. After every step it reads a long result and thinks about the next call. Each step costs time and tokens, and each one is a chance for a mistake.

Now turn it around. Don't ask "what can the API do?", ask "**what does the guest want?**" The guest wants one thing, so there should be one tool:

| One tool for each endpoint | One tool for the task |
|---|---|
| The model calls 4 tools and puts it all together | `check_group_visit("Dune", 4)` |
| 4 chances for a mistake | 1 call, and your code calculates |
| 4 long results in the context | 1 short answer |

The four API calls still happen. But now **your code** makes them, in the right order, every time. Code is good at that, and a model isn't.

**Why does an API look so different from a good set of tools?** Because they have different readers. An API is made for programmers, who combine small parts and have time to read. A model decides anew with every question, and every tool on the list costs attention.

**Three rules for the cut:**

1. **One tool for one task** that a user would name
2. **Keep reading and changing apart.** "Show" and "cancel" never belong in one tool. Otherwise the app can't allow one and ask for the other
3. **No tool that can do everything.** `run_sql(query)` looks practical, but it lets the model do anything. More on that in Chapter 9

**And how do you know that your cut is good?** Give the model ten real questions, and look which tools it picks. Better labels often help more than new code.

> [!TIP]
> **First read done.** You can now build tools that a model understands: clear label, strict inputs, tidy results, helpful errors, safe to repeat. Go on to Chapter 5 and see what is really sent.

## 4.9 Changing a tool that people already use

*Later reading.*

> [!IMPORTANT]
> **🎤 "How do you change a tool without breaking the apps that use it?"**
>
> *"I only add things: a new tool, or a new input with a default. I don't rename or remove anything right away. The old tool stays for a while, with a note in its description. And a small test compares the list of tools with the last release."*

As long as only you use your server, you can change what you like. Then other teams connect to it. They have instructions, tests and saved permissions that mention `find_showtimes`. One morning you find the name ugly and call it `get_shows`. Your tests are green. Their apps are broken.

The rule behind the table is simple: **everything that worked yesterday must still work today.** Go through it with this question:

| Change | Safe? |
|---|---|
| New tool | Yes |
| New input with a default | Yes |
| New **required** input | No, old calls fail |
| Rename a tool or an input | No |
| New meaning for the same field | No, and nobody gets an error |
| New description | Careful: the model may choose differently |

The last two rows are the nasty ones, because **nothing breaks visibly**. If `total` was in euros and is now in cents, every call still works, and every price is wrong.

**A small test helps against the visible part.** It saves the names of all tools and inputs once, and compares them before each release. I renamed `find_showtimes` to see what it says:

```output
MISSING TOOL: find_showtimes
```

In a team, let the build stop when something is missing.

**The other part needs a different test: does the model still pick the right tool?** You changed only one sentence in a description, but the model decides by these sentences. So write down 20 to 50 typical questions, each with the tool that you expect. Send each question to the model with your list of tools, and only look at **which tool it asks for**. Nothing has to be booked for that.

| Question | Expected | Old text | New text |
|---|---|---|---|
| "When is Dune on?" | `find_showtimes` | ✓ | ✓ |
| "Two seats for Dune at 7, please" | `book_seats` | ✓ | ✓ |
| "Can I see Dune at 9:30?" | `find_showtimes` | ✗ `book_seats` | ✓ |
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

A tool `list_bookings` works well in the test, because the test has five bookings. In real life there are 40,000. If the tool returns them all, they go into the model's context: slow, expensive, and probably more than fits. And even if it did fit, a model that has to find one row among 40,000 makes mistakes.

A library doesn't put all its books on your table either. You get a few, and a note: "there's more, ask for shelf 4 next". This is called **paging**. The tool needs two extra inputs, where to start and how many, and it has to say in the result how to go on:

```python
from typing import Annotated

from fastmcp import FastMCP
from pydantic import Field

mcp = FastMCP("Cinema")
# stands for a table with 40,000 bookings
ALL = [{"id": i, "movie": "Dune", "seats": 2}
       for i in range(1, 40_001)]

After = Annotated[int, "Start after this booking. "
                       "For the next page, use next_after_id"]
Limit = Annotated[int, Field(description="How many", ge=1, le=50)]


@mcp.tool(annotations={"readOnlyHint": True})
def list_bookings(movie_title: str, after_id: After = 0,
                  limit: Limit = 3) -> dict:
    """List the bookings of one movie, page by page."""
    found = [b for b in ALL
             if b["movie"] == movie_title and b["id"] > after_id]
    page = found[:limit]
    more = len(found) > limit
    return {"bookings": page,
            "next_after_id": page[-1]["id"] if more else None}
```

Two things protect you here. The default `3` makes the normal answer small. And `le=50` is the hard limit: the model can't ask for everything at once, even if the user wants it.

The next page, with one booking:

```bash
uv run fastmcp call pages.py list_bookings movie_title=Dune after_id=3 limit=1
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

`next_after_id: 4` means: there is more, go on after 4. On the last page it is `null`, and the model knows that it's done.

**But often paging is the wrong answer,** because the user doesn't want the rows at all. Ask what the question behind it is:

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

- **Run on 2026-12-29 and 31** with FastMCP 4.2.12 and Python 3.13. I put the pieces from this chapter together and ran them. The output blocks are real, some shortened where it says so
- **The rules** for names, errors (also the unknown tool) and hints were compared with the MCP specification of 2026-07-28
- The explanations, the stories, the 🎤 answers, the examples and the interview questions are *added by Claude*

## Sources and further reading

- MCP specification: [Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) (names, errors, structured content) and [ToolAnnotations](https://modelcontextprotocol.io/specification/2026-07-28/schema#toolannotations)
- FastMCP docs: [Tools](https://gofastmcp.com/docs/servers/tools)
