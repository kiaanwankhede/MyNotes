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

You could ask: why three kinds? A tool can do everything. It can return a price list, and it can return a text. So why did the inventors of MCP make it more complicated?

Because "what is it?" is only half of the question. The other half is: **who decides that it's used?** Let's stand at the cinema counter and look around.

- Behind the counter is a clerk who can **do** things: check, book, cancel. You say what you want, and the clerk decides which button to press. Those are the **tools**, and the clerk is the **model**
- On the wall hangs the price list. Nobody "calls" it. Somebody put it there so that people can **read** it. That's a **resource**. The one who hangs it up is the **app**
- On the counter lies a form, "Birthday party", with a few empty fields. **You** take it, because you want a party. Then things start. That's a **prompt**, and you are the **user**

| Kind | What for? | Who decides? |
|---|---|---|
| **Tools** | **Do** something | The **model** |
| **Resources** | **Inform** | The **app** |
| **Prompts** | **Start something** | The **user** |

The official word for all three together is **primitives**, the basic building blocks.

**Why is "who decides" so important?** Think about what can go wrong. A price list can't break anything, whoever loads it. But if the **model** decides about a booking, it may be mistaken, or somebody may have tricked it. So for tools the app can put a question in between: "May I book these seats?" MCP gives the app three separate boxes, and that's what lets the app treat them differently.

You see it in the messages too. Each kind has its own pair: one message for the list, one to use an entry. `tools/list` and `tools/call`. `resources/list` and `resources/read`. `prompts/list` and `prompts/get`. Notice the verbs: a tool is **called**, a resource is **read**.

## 3.2 Tools: something the model can do

You already have one tool from Chapter 2, and it only reads. Now the cinema gets a second one that **changes** something, and that's a bigger step than it looks. If the model calls `check_showtimes` by mistake, nothing happens. If it calls `book_seats` by mistake, somebody pays.

The new `server.py` begins like this:

```python
from fastmcp import FastMCP

mcp = FastMCP("Cinema")

SHOWS = {
    "Dune": ["7:00 PM", "9:30 PM"],
    "Inside Out": ["4:00 PM"],
}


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

Look at the inputs of `book_seats`. There are three now, and the model has to fill them all from what the user said. From "two for Dune at seven, please" it must make `Dune`, `7:00 PM` and `2`. `seats: int` tells it that the last one is a whole number, not a word.

And look at the `if`. The model can invent a time that doesn't exist. So the function checks it, although the model "should know better". Get used to this: **a tool never trusts its inputs.**

```bash
uv run fastmcp call server.py book_seats movie_title=Dune "time=7:00 PM" seats=2
```

```output
{
  "result": "Booked: 2 seats for Dune at 7:00 PM."
}
```

**Is it really booked?** Not yet. The function only says so. In Chapter 7, bookings go into a real database.

In the next two sections you add parts to this file. Always put them **above** the last two lines.

## 3.3 Resources: something to read

> [!IMPORTANT]
> **🎤 "What is a resource?"**
>
> *"A resource is data that the server offers for reading, for example a price list or a document. It has an address, a URI, like a web page. Reading it doesn't change anything. The app decides when to load it, often because the user picks it."*

Now the price list. It's the same for everyone, nobody has to calculate anything, and reading it changes nothing. In web terms: it's not a button, it's a page. So we make it a resource:

```python
@mcp.resource("cinema://prices")
def prices() -> str:
    """The price list of the cinema."""
    return "Adults: 12 euros. Children: 8 euros. Popcorn: 6 euros."
```

Compare it with a tool. The decorator is different, of course. But there's something in the brackets: `cinema://prices`. That's the **address** of the resource, its **URI**.

You know addresses such as `https://my-cinema.com/prices`. A URI has the same form, but the first part doesn't have to be a web protocol. You may invent your own. Here `cinema://` simply says "this belongs to the cinema". No browser can open it, and that's fine: only an app that is connected to your server uses it.

A tool has a name and inputs. A resource has an address and **no inputs**. That fits: you don't tell a price list what to do.

**Read it:**

```bash
uv run fastmcp call server.py cinema://prices
```

```output
Adults: 12 euros. Children: 8 euros. Popcorn: 6 euros.
```

**Now the important part: what happens with it in an app?** With a tool, the model says "I want that". With a resource, it usually goes like this:

1. The app asks for the list and gets `cinema://prices` with its description
2. It **doesn't** load everything. It shows the list to you, a bit like files that you can attach
3. You pick the price list. The app reads it and puts the text next to your question
4. The model gets both together

So the model reads the prices, but it didn't fetch them. And from this follows a mistake that many people make once:

> [!WARNING]
> **Don't expect the model to find a resource by itself.** Many apps show resources only to the user, and some don't support them at all. If the model must know the prices, make a tool for them, or put them into a tool's answer.

## 3.4 Prompts: a ready-made request

> [!IMPORTANT]
> **🎤 "What is a prompt in MCP?"**
>
> *"A prompt is a template that the server offers. The user picks it, fills in a few fields, and gets a complete, well-written request for the model. The people who built the server know best how to ask, so they write the request once for everyone."*

The word "prompt" is a bit unlucky, because in our field everything is called a prompt. Here it means something precise, so let's look at the problem that it solves.

Your guests often want the same thing: a movie night with friends. What do they type? "plan movie night dune 4 ppl". The model does something with it, but it doesn't check the times, forgets the total price, and perhaps books without asking. The guest doesn't know what a good request looks like.

But **you** know. You built the server. You know that there are showtimes, a price list, and a booking tool that needs care. So you write the good request once, and leave gaps for the parts that change:

```python
@mcp.prompt
def plan_movie_night(people: int, movie_title: str) -> str:
    """Plan a movie night for a group."""
    return (
        f"Plan a movie night for {people} people. "
        f"We want to see {movie_title}. "
        "Check tonight's showtimes, work out the total price "
        "from the price list, and ask me before you book."
    )
```

A normal function that returns a text. The two inputs are the empty fields of the form.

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

**What happened?** Look at the first line: `user:`. The result isn't an answer. It's a **message**, with the role `user`, as if the guest had typed it. **No model has thought about it yet.** The app now puts this message into the chat and sends it to the model, and only then the agent loop from 1.4 begins.

So a prompt doesn't do anything itself. It only gives the conversation a good start.

**Where does the user find it?** That depends on the app. In Claude Code, for example, it becomes a command that starts with `/`.

**Now look at the whole server.** You have all three kinds:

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

In a lecture this always looks clear, and then you sit in front of your own project and aren't sure. So let's make a small procedure. Ask these questions, **from top to bottom**, and stop at the first yes:

| Question | Yes? Then take |
|---|---|
| Does it **change** something, or work something out? | A **tool** |
| Must the **model** get it by itself, in the middle of a talk? | A **tool** |
| Is it text to read that the user or the app adds? | A **resource** |
| Do users type the same long request again and again? | A **prompt** |

The order matters. The second question comes before the third for a reason: even if something is "only text to read", it has to be a tool when the model needs it at a moment that nobody can foresee.

**Try it with the cinema.** Cover the right side with your hand and decide first:

| Wish | Choice | Why |
|---|---|---|
| Cancel a booking | Tool | It changes something |
| Free seats for a show | Tool | The answer changes every minute |
| The house rules | Resource | Fixed text to read |
| "Write a review of the movie that I saw" | Prompt | The user starts it, always in the same way |
| The price list | Both are possible | A resource for reading. A tool, if Claude should calculate with it |

The last row is the interesting one, because there's no single right answer. The same data can be offered in two ways, for two different users: the resource for the person who wants to read it, the tool for the model that has to calculate.

> [!TIP]
> **Not sure? Take a tool.** Every app supports tools.

> [!TIP]
> **First read done.** You know the three kinds, who decides about each, and how to choose. Go on to Chapter 4: how to build tools that a model uses well.

## 3.6 Resource templates: one pattern for every movie

*Later reading.*

Suppose that every movie should have a page with its genre, length and age limit. With what you know, you'd write one resource for each movie: `cinema://movies/Dune`, `cinema://movies/Inside Out`, and so on. With 300 movies that's hopeless, and next week there are new ones.

Web frameworks solved this long ago with a gap in the address. MCP does the same and calls it a **resource template**:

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

`{title}` in the address and `title` in the function belong together: whatever stands in the gap becomes the argument.

```bash
uv run fastmcp call server.py cinema://movies/Dune
```

```output
Science fiction, 155 minutes, from 12 years
```

In 3.3, I said that a resource has no inputs. A template bends this rule a little. But the idea stays the same: it's still an address for reading, only with a part that changes. The app sees templates in a separate list (`resources/templates/list`), because it can't open one before somebody fills the gap.

> [!CAUTION]
> **Never use the gap to open files without a check.** With an address like `files://{name}`, somebody can try `../../secrets.txt`. Chapter 9 shows this attack.

## 3.7 A note for the model: server instructions

*Later reading.*

> [!IMPORTANT]
> **🎤 "What are server instructions?"**
>
> *"A short text that explains how to use the server as a whole, for example in which order to call the tools. The app can give it to the model. But nobody guarantees that, so I never put a safety rule only there."*

Each tool has a description, and it explains this **one** tool. But where do you write something that concerns several of them? "First check, then book" isn't about `check_showtimes` alone, and it isn't about `book_seats` alone. It's about how they work **together**. For that, the server itself can carry a note:

```python
from fastmcp import FastMCP

mcp = FastMCP(
    "Cinema",
    instructions="First check the showtimes, then book. "
                 "Prices are in the resource cinema://prices.",
)
```

The app gets this text when it asks the server what it can do. A client can read it:

```python
async with Client(Path("server.py")) as client:
    print(client.instructions)
```

```output
First check the showtimes, then book. Prices are in the resource cinema://prices.
```

Many apps add the text to the model's context. But they don't have to. And even if the model sees it, a text is only a text.

> [!WARNING]
> **A request is not a lock.** "Never book more than 8 seats" in the instructions is only a wish. The model may not see it, or may ignore it. Put the limit into the tool's code.

## 3.8 Suggestions and icons

*Later reading.*

These two are for the **people** in front of the app, not for the model. That's why they are at the end.

**Suggestions while the user types.** You know this from every search field: you type "d" and the field offers "Dune". When somebody fills in a prompt or a resource template, your server can offer such values. It's called **completion**:

```python
@mcp.completion
def suggest(ref, argument, context):
    if argument.name in ("movie_title", "title"):
        typed = argument.value.lower()
        return [m for m in SHOWS if m.lower().startswith(typed)]
    return None
```

The function gets the name of the field and what was typed so far, and returns the matching movies. `None` means "I have no suggestions for this field". A client asks after the user has typed `d`:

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

It works for prompts and templates, not for tools. That makes sense: a tool's inputs are filled in by the model, and a model doesn't type letter by letter.

**Icons and titles.** Tools, resources and prompts can have an icon and a nice title, such as "Book seats" instead of `book_seats`. The model doesn't need them. They only make the app nicer to look at.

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

- **Run on 2026-12-29 and 31** with FastMCP 4.2.12 and Python 3.13. All output blocks are real, without the start-up messages
- **The numbers** in "Good to know" come from a text search in the code of 361 public servers from the official MCP Registry (28 December 2026). They are estimates
- The explanations, the stories, the 🎤 answers, the tables and the interview questions are *added by Claude*

## Sources and further reading

- MCP docs: [Server concepts](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts) (who controls what, templates, instructions), and the specification for [tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools), [resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources), [prompts](https://modelcontextprotocol.io/specification/2026-07-28/server/prompts) and [completion](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/completion)
- FastMCP docs: [Resources](https://gofastmcp.com/docs/servers/resources), [Prompts](https://gofastmcp.com/docs/servers/prompts) and [Argument completion](https://gofastmcp.com/docs/servers/completions)
