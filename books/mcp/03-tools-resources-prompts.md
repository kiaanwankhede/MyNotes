# Chapter 3: Tools, resources and prompts

**In this chapter:** the cinema's server offers more than one tool. You add a booking tool, a price list and a ready-made request, and you learn which of the three kinds to choose.

> [!NOTE]
> **How to read this chapter**
> - **First read: 3.1 to 3.5.** The three kinds, and how to choose
> - **Later: 3.6 to 3.8.** Small extras: patterns, a note for the model, suggestions, icons
> - **Good to know:** in a sample of 361 public servers, 99% had tools, but only about 1 in 5 had resources or prompts. So learn tools well, and know the other two

## 3.1 The three things a server can offer

> [!IMPORTANT]
> **🎤 "What can an MCP server offer?"**
>
> *"Three things. **Tools** are actions that the model can call, such as booking a seat. **Resources** are data to read, such as a price list. **Prompts** are ready-made requests that the user picks. The big difference is who decides: the model uses tools, the app loads resources, and the user chooses prompts."*

**Picture this.** You are at the cinema counter:

| At the counter | In MCP | Who decides? |
|---|---|---|
| The clerk can **do** things: check, book, cancel | **Tools** | The **model** |
| The price list on the wall. You only **read** it | **Resources** | The **app** |
| The form "Birthday party", with a few empty fields | **Prompts** | The **user** |

**Remember it like this:** tools **do**, resources **inform**, prompts **start something**. The official word for all three together is **primitives**.

The last column is what interviewers ask about. Why does it matter? Because a price list can't break anything, but a booking can. So the model may ask for a tool, but the app can first ask you.

## 3.2 Tools: something the model can do

You know tools from Chapter 2. Now the cinema gets a second one that **changes** something. The new `server.py` begins like this:

```python
from fastmcp import FastMCP

mcp = FastMCP("Cinema")

SHOWS = {"Dune": ["7:00 PM", "9:30 PM"], "Inside Out": ["4:00 PM"]}


@mcp.tool
def check_showtimes(movie_title: str) -> str:
    """Get tonight's showtimes for one movie."""
    if movie_title not in SHOWS:
        return f"{movie_title} is not showing tonight."
    return ", ".join(SHOWS[movie_title])


@mcp.tool
def book_seats(movie_title: str, time: str, seats: int) -> str:
    """Book seats for one show tonight."""
    if time not in SHOWS.get(movie_title, []):
        return f"There is no show of {movie_title} at {time}."
    return f"Booked: {seats} seats for {movie_title} at {time}."


if __name__ == "__main__":
    mcp.run()
```

Try the new tool:

```bash
uv run fastmcp call server.py book_seats movie_title=Dune "time=7:00 PM" seats=2
```

```output
{
  "result": "Booked: 2 seats for Dune at 7:00 PM."
}
```

**Is it really booked?** Not yet. The tool only says so. In Chapter 7, bookings go into a real database.

In the next two sections you add parts to this file. Always put them **above** the last two lines.

## 3.3 Resources: something to read

> [!IMPORTANT]
> **🎤 "What is a resource?"**
>
> *"A resource is data that the server offers for reading, for example a price list or a document. It has an address, a URI, like a web page. Reading it doesn't change anything. The app decides when to load it, often because the user picks it."*

The price list is the same for everyone, and nobody has to calculate anything. That is a resource:

```python
@mcp.resource("cinema://prices")
def prices() -> str:
    """The price list of the cinema."""
    return "Adults: 12 euros. Children under 12: 8 euros. Popcorn: 6 euros."
```

`cinema://prices` is the **address**. You may choose the first part yourself. Here it says "this belongs to the cinema".

**Read it:**

```bash
uv run fastmcp call server.py cinema://prices
```

```output
Adults: 12 euros. Children under 12: 8 euros. Popcorn: 6 euros.
```

**What happens in an app?** The app gets the list of resources, but doesn't load them all. In many apps, **you** pick one, a bit like adding a file to your message. Then its text goes to the model.

> [!WARNING]
> **Don't expect the model to find a resource by itself.** Many apps show resources only to the user, and some don't support them at all. If the model must know the prices, make a tool for them, or put them into a tool's answer.

## 3.4 Prompts: a ready-made request

> [!IMPORTANT]
> **🎤 "What is a prompt in MCP?"**
>
> *"A prompt is a template that the server offers. The user picks it, fills in a few fields, and gets a complete, well-written request for the model. The people who built the server know best how to ask, so they write the request once for everyone."*

Your guests always want the same thing: a movie night with friends. Nobody writes a good request for that every time. So the cinema does it for them:

```python
@mcp.prompt
def plan_movie_night(people: int, movie_title: str) -> str:
    """Plan a movie night for a group."""
    return (
        f"Plan a movie night for {people} people. We want to see {movie_title}. "
        "Check tonight's showtimes, work out the total price from the price list, "
        "and ask me before you book."
    )
```

**Fill it in:**

```bash
uv run fastmcp call server.py plan_movie_night --prompt people=4 movie_title=Dune
```

```output
user:
  Plan a movie night for 4 people. We want to see Dune. Check tonight's 
showtimes, work out the total price from the price list, and ask me before you 
book.
```

**What happened?** You typed two small things and got a complete request. It has the role `user`, as if you had written it yourself. **No model has answered yet.** The app now sends this text to the model.

**Where does the user find it?** That depends on the app. In Claude Code, for example, it becomes a command that starts with `/`.

**Now look at the whole server:**

```bash
uv run fastmcp list server.py --resources --prompts
```

```output
Tools (2)

  check_showtimes(movie_title: str) -> str
    Get tonight's showtimes for one movie.

  book_seats(movie_title: str, time: str, seats: int) -> str
    Book seats for one show tonight.

Resources (1)

  cinema://prices
    prices — The price list of the cinema.

Prompts (1)

  plan_movie_night(people, movie_title)
    Plan a movie night for a group.
```

## 3.5 Which one do I choose?

> [!IMPORTANT]
> **🎤 "When do you take a resource instead of a tool?"**
>
> *"If it changes something or needs a calculation, it's a tool. If it's fixed information to read, it can be a resource. But I also ask who needs it: when the model has to fetch it by itself, I use a tool, because many apps let only the user pick resources."*

**Ask these questions, from top to bottom:**

| Question | Yes? Then take |
|---|---|
| Does it **change** something, or work something out? | A **tool** |
| Must the **model** get it by itself, in the middle of a talk? | A **tool** |
| Is it text to read that the user or the app adds? | A **resource** |
| Do users type the same long request again and again? | A **prompt** |

**Try it with the cinema:**

| Wish | Choice | Why |
|---|---|---|
| Cancel a booking | Tool | It changes something |
| Free seats for a show | Tool | The answer changes every minute |
| The house rules | Resource | Fixed text to read |
| "Write a review of the movie that I saw" | Prompt | The user starts it, always in the same way |
| The price list | Both are possible | A resource for reading. A tool, if Claude should calculate with it |

> [!TIP]
> **Not sure? Take a tool.** Every app supports tools.

> [!TIP]
> **First read done.** You know the three kinds, who decides about each, and how to choose. Go on to Chapter 4: how to build tools that a model uses well.

## 3.6 Resource templates: one pattern for every movie

*Later reading.*

You don't want to write one resource for each movie. A **template** has a gap in the address:

```python
MOVIES = {
    "Dune": "Science fiction, 155 minutes, from 12 years",
    "Inside Out": "Animation, 95 minutes, for all ages",
}


@mcp.resource("cinema://movies/{title}")
def movie_info(title: str) -> str:
    """Genre, length and age limit of one movie."""
    return MOVIES.get(title, "Unknown movie")
```

What stands in the gap becomes the argument `title`:

```bash
uv run fastmcp call server.py cinema://movies/Dune
```

```output
Science fiction, 155 minutes, from 12 years
```

> [!CAUTION]
> **Never use the gap to open files without a check.** With an address like `files://{name}`, somebody can try `../../secrets.txt`. Chapter 9 shows this attack.

## 3.7 A note for the model: server instructions

*Later reading.*

> [!IMPORTANT]
> **🎤 "What are server instructions?"**
>
> *"A short text that explains how to use the server as a whole, for example in which order to call the tools. The app can give it to the model. But nobody guarantees that, so I never put a safety rule only there."*

A tool's description explains **one** tool. The instructions explain how they work **together**:

```python
mcp = FastMCP(
    "Cinema",
    instructions="First check the showtimes, then book. Prices are in the resource cinema://prices.",
)
```

A client can read them:

```python
async with Client(Path("server.py")) as client:
    print(client.instructions)
```

```output
First check the showtimes, then book. Prices are in the resource cinema://prices.
```

> [!WARNING]
> **A request is not a lock.** "Never book more than 8 seats" in the instructions is only a wish. The model may not see it, or may ignore it. Put the limit into the tool's code.

## 3.8 Suggestions and icons

*Later reading.*

**Suggestions while the user types.** When somebody fills in a prompt or a template, your server can offer matching values. This is called **completion**:

```python
@mcp.completion
def suggest(ref, argument, context):
    if argument.name in ("movie_title", "title"):
        return [m for m in SHOWS if m.lower().startswith(argument.value.lower())]
    return None
```

A client asks for suggestions after the user has typed `d`:

```python
from mcp.types import PromptReference

result = await client.complete(
    PromptReference(type="ref/prompt", name="plan_movie_night"),
    {"name": "movie_title", "value": "d"},
)
print(result.values)
```

```output
['Dune']
```

It works for prompts and templates, not for tools. The model doesn't need it.

**Icons and titles.** Tools, resources and prompts can have an icon and a nice title, such as "Book seats" instead of `book_seats`. They are only for people who look at the app.

## 3.9 Interview corner

**What interviewers listen for:** "who decides?" for each kind, and an honest answer that most servers mainly have tools.

### 🟢 Basic

<details class="qa"><summary>1. Name the three kinds, and who controls each.</summary>

- Tools: the model. Resources: the app. Prompts: the user
- *Stronger answer:* that is also about safety. A tool can change things, so the app can ask the user before it runs

</details>

<details class="qa"><summary>2. Is a prompt in MCP the same as a system prompt?</summary>

- No. It is a template that the user picks. It usually arrives as a user message
- *Stronger answer:* the system prompt belongs to the app. A server can't set it. It can only offer `instructions`, and the app decides what to do with them

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. You offer a document as a resource, but the model never uses it. Why?</summary>

- Usually the app, not the model, loads resources. Perhaps the user never picked it, or the app doesn't support resources
- *Stronger answer:* if the model needs it by itself, I add a tool such as `search_rules`

</details>

<details class="qa"><summary>4. Should "read the customer list" be a tool or a resource?</summary>

- Probably a tool. The list changes, it's long, and you want only a part of it
- *Stronger answer:* a tool can also filter, check the user's rights, and return only what is needed

</details>

### 🔴 Senior

<details class="qa"><summary>5. A colleague writes into the server instructions: "Never show data of other customers." Is that enough?</summary>

- No. Instructions are only a hint for the model
- *Stronger answer:* the server has to check on every call who is asking, and return only their data. Then it doesn't matter what the model tries

</details>

## Recap

- **Tools do** something, and the model decides. **Resources** are read, and the app decides. **Prompts** start something, and the user decides
- **Resources have an address,** such as `cinema://prices`. A template has a gap: `cinema://movies/{title}`
- **A prompt** turns a few fields into a complete request
- **Not sure? Take a tool.** Every app supports tools
- **Instructions are wishes, not locks.** Limits belong in the code

## Practice

1. Say for each kind aloud: what it is, who decides, one example from your work
2. Add a resource `cinema://rules` with three house rules, and read it
3. Write a prompt `complain_politely(problem)` that asks for a friendly complaint letter
4. Your company has: a holiday calendar, "request a day off", and "write my weekly report". Tool, resource or prompt?
5. Turn the price list into a tool `total_price(adults, children)`. What is better now?

## How this chapter was checked

- **Run on 2026-12-29** with FastMCP 4.2.12 and Python 3.13. All output blocks are real, without the start-up messages
- **The numbers** in "Good to know" come from a text search in the code of 361 public servers from the official MCP Registry (28 December 2026). They are estimates
- The stories, the 🎤 answers, the tables and the interview questions are *added by Claude*

## Sources and further reading

- MCP docs: [Server concepts](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts) (who controls what, templates, instructions), and the specification for [tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools), [resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources), [prompts](https://modelcontextprotocol.io/specification/2026-07-28/server/prompts) and [completion](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/completion)
- FastMCP docs: [Resources](https://gofastmcp.com/docs/servers/resources), [Prompts](https://gofastmcp.com/docs/servers/prompts) and [Argument completion](https://gofastmcp.com/docs/servers/completions)
