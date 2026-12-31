# Chapter 10: Your own agent, and production

**In this chapter:** the other side. You write a small program that uses the server, connect it to an agent, and then put the server online so that others can work with it.

> [!NOTE]
> **How to read this chapter**
> - **First read: 10.1 to 10.6.** Client, agent, several servers, going online, watching it
> - **Later: 10.7 to 10.14.** Several copies, limits, and names that you should have heard
> - **Before an interview, also read 10.7.** Several copies are a typical question
> - **You know from LangChain:** agents and the loop. [LangChain, Chapter 12](../langchain/12-mcp-in-langchain.md) goes deeper into MCP there

## 10.1 Write a small client

> [!IMPORTANT]
> **🎤 "What does an MCP client do?"**
>
> *"It connects to one server, asks for the tools, and calls them. It also keeps the connection and the version in order. The model isn't part of the client. My app takes the list of tools from the client, gives it to the model, and decides which calls it allows."*

For nine chapters, somebody else was the app: Claude, VS Code, or the Inspector. You were always behind the counter. Today you change sides and become the customer.

You've already seen small clients in this book. Here's a complete one:

```python
import asyncio
from pathlib import Path

from fastmcp import Client


async def main():
    async with Client(Path("server.py")) as client:
        for tool in await client.list_tools():
            print(tool.name, "-", tool.description)
        dune = {"movie_title": "Dune"}
        result = await client.call_tool("check_showtimes", dune)
        print(result.data)


asyncio.run(main())
```

```output
check_showtimes - Get tonight's showtimes for one movie.
7:00 PM, 9:30 PM
```

Read it as the diagram from 5.2. `async with Client(...)` opens the connection, and closes it at the end. `list_tools()` sends `tools/list`. `call_tool()` sends `tools/call`. Three lines, three steps.

**And where's the model?** Nowhere. That surprises many people, and it's worth an exam question: the client is only the telephone. It doesn't think. Whoever decides what is called stands behind it. In Claude, that's a model. In this program it's you, because you wrote `check_showtimes` into the code.

So a client without a model is useful too. A nightly program can call the same tools, because it simply knows itself what it wants.

**What you put into `Client(...)` decides where the server is:**

| You write | The server is |
|---|---|
| `Client(Path("server.py"))` | A file. The client starts it (stdio) |
| `Client("https://mcp.my-cinema.com/mcp")` | Online |
| `Client(mcp)` | In the same program. Good for tests (7.3) |

## 10.2 Your LangChain agent uses the server

> [!IMPORTANT]
> **🎤 "How do you use MCP tools in a LangChain agent?"**
>
> *"With the adapter in `langchain.mcp`. It asks the server for its tools and turns them into normal LangChain tools. Then I give them to `create_agent` as always. The agent doesn't notice that the tool runs in another program."*

Now we put a model behind the telephone. You know agents from LangChain: `create_agent` gets a model and a list of tools, and runs the loop. But it wants **LangChain** tools, and our server has **MCP** tools. What's missing between the two is a travel adapter, like the one for the socket in a hotel abroad. The electricity is the same, only the plug doesn't fit.

```bash
uv add "langchain[mcp]==1.7.1" langchain-openai
```

```python
import asyncio
from pathlib import Path

from langchain.agents import create_agent
from langchain.mcp import MCPAdapter


async def main():
    tools = await MCPAdapter(Path("server.py")).list_tools()
    agent = create_agent("openai:gpt-5-mini", tools=tools)
    question = {"role": "user", "content": "When is Dune on?"}
    result = await agent.ainvoke({"messages": [question]})
    for m in result["messages"]:
        print(m.type, "|",
              m.text or f"calls {m.tool_calls[0]['name']}")


asyncio.run(main())
```

Only the first line in `main` is new. `MCPAdapter(...).list_tools()` asks the server for its list and makes a LangChain tool out of each entry, with the same name, description and inputs. From the second line on, it's the agent that you know.

```output
human | When is Dune on?
ai | calls check_showtimes
tool | 7:00 PM, 9:30 PM
```

*The last line is the model's answer. I left it out, because my test used a stand-in instead of a real model.*

**What happened?** The model asked for a tool (`ai`), and LangChain called it (`tool`). But this time the call didn't end in a Python function next door. The adapter sent it as `tools/call` to our server, in another program. The agent didn't notice.

**Always `ainvoke`, not `invoke`.** MCP tools are async, because they wait for another program (7.2).

> [!WARNING]
> **`langchain.mcp` is still in beta.** When it starts, LangChain says so:
>
> `LangChainBetaWarning: langchain.mcp is in beta. It is actively being worked on, so the API may change.`
>
> So fix the version, as in the command above, and test before you update.

**The rest is in [LangChain, Chapter 12](../langchain/12-mcp-in-langchain.md):** several servers (12.8), a login for each user (12.9), and the older package `langchain-mcp-adapters` that you'll still see in many projects (12.10).

## 10.3 Ten servers at once

> [!IMPORTANT]
> **🎤 "An agent is connected to ten servers. Which problems do you expect?"**
>
> *"Three. Two servers can have a tool with the same name, so I put the server's name in front. Too many descriptions fill the context, so I load only what this task needs. And a bad server can influence the others, so I connect only servers that I trust."*

One server works, so why not ten? Each server was written by people who thought only of **their** tools. Your agent is the first place where they all meet. Three things happen there.

**Problem 1: the same name.** The cinema and the library both have a tool called `search`. Each name is good at home. Together, nobody knows which one is meant. In a family with two Toms, you add the surname. Here you add the server's name, a **prefix**:

```python
from fastmcp import FastMCP

cinema = FastMCP("Cinema")
library = FastMCP("Library")


@cinema.tool(name="search")
def search_movies(title: str) -> str:
    """Search for a movie that is on tonight."""
    return f"{title}: 7:00 PM"


@library.tool(name="search")
def search_books(title: str) -> str:
    """Search for a book in the library."""
    return f"{title}: shelf 4"


main = FastMCP("All")
main.mount(cinema, namespace="cinema")
main.mount(library, namespace="library")
```

The list of tools of `main`:

```output
['cinema_search', 'library_search']
```

`mount` hangs one server into another. So there's a third server, `All`, and it passes each call on to the right one. That also works with servers that run elsewhere.

**Problem 2: too many tools.** Do you remember that the whole list goes to the model with **every** question (4.1)? With ten servers, that can be a hundred descriptions, before the user has said a word. It costs tokens each time, and similar tools get mixed up:

| How many tools? | What to do |
|---|---|
| A few | Give them all |
| Some servers, clear tasks | Choose per agent: the booking agent gets only the booking tools |
| Very many | Let the model search for tools (10.9) |

**Problem 3: they see each other.** All descriptions end up in the same model. You know from 9.1 what that means: one poisoned description is enough to change how the tools of the nine others are used. Your agent is as safe as the worst server that you connect.

## 10.4 An agent without LangChain

You don't need a framework to use MCP. There are two ways without one, and they differ in one question: **who makes the call?**

**Way 1: write the loop yourself.** You know it from [LangChain, Chapter 6](../langchain/06-agents-and-memory.md): the model asks for a tool, your code calls it, the result goes back to the model, until it answers with text. With MCP, only the call is different: `await client.call_tool(name, values, raise_on_error=False)`. The last part makes sure that the model sees an error and can react to it (4.4).

Two things are your job in this loop. **Before** the call, you decide whether the tool may run. And you set a maximum number of rounds, so that the agent can't go on forever.

**Way 2: let the model's API do it.**

> [!IMPORTANT]
> **🎤 "Can you use an MCP server without writing a client?"**
>
> *"Yes, if the server is online. I give the Claude or OpenAI API the server's address and a token. Then their side is the client: it lists the tools, calls them and gives me the finished answer. That's little code, but I have less control. For local servers, or if my own code must check each call, I write the client myself."*

A friend asks you when Dune is on. You can call the cinema yourself and tell your friend the answer. That's way 1. Or you give your friend the phone number. That's way 2: less work for you, but you don't hear what they talk about.

With Claude it looks like this:

```python
import os

import anthropic

client = anthropic.Anthropic()

answer = client.beta.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    messages=[{"role": "user", "content": "When is Dune on?"}],
    mcp_servers=[{
        "type": "url",
        "name": "cinema",
        "url": "https://mcp.my-cinema.com/mcp",
        "authorization_token": os.environ["CINEMA_TOKEN"],
    }],
    tools=[{"type": "mcp_toolset", "mcp_server_name": "cinema"}],
    betas=["mcp-client-2026-11-21"],
)

for block in answer.content:
    if block.type == "text":
        print(block.text)
```

**Two parts belong together:** `mcp_servers` says where the server is (the phone number), and `tools` says "you may use its tools". The name `cinema` connects the two. There's no loop in your code, because it runs on their side.

**The two big providers compared:**

| | Claude API | OpenAI API |
|---|---|---|
| Where in the call? | `mcp_servers` and `tools` | One entry in `tools` with `"type": "mcp"` |
| Which server? | Online, with a public address. Private ones through a tunnel (preview, on request) | Online, with a public address. Private ones through a tunnel |
| Asks before a call? | The docs describe no question. Switch off the tools that you don't want | Yes, by default. You can change it with `require_approval` |
| Only some tools? | `configs`, with `enabled` for each tool | `allowed_tools` |
| State | Beta | Part of the Responses API |

*This comes from the official docs of both companies. I only checked that the Python package sends this call. I had no API key, so no model answered.*

> [!WARNING]
> **Your data takes another way here.** The tool's results go straight from the server to the model's company. Your own code can't check or shorten them first. So connect only servers that you trust, and think of Chapter 9.

## 10.5 Put the server online

> [!IMPORTANT]
> **🎤 "What do you need to bring an MCP server into production?"**
>
> *"It speaks HTTP and runs in a container. In front of it there's `https`. It has a login, limits and a health check. Data lives in a real database, not in memory, and keys come from a secret store. And I can see in the logs who called what."*

"But it works on my computer!" Every programmer has said that once. On your computer you have the right Python, the right packages, and you're there when something crashes. On a server on the internet, none of that is certain. So we go in four small steps, and each one removes one of these worries.

**Step 1: read the address from the settings, and add a health check.**

```python
import os

from fastmcp import FastMCP
from starlette.responses import JSONResponse

mcp = FastMCP("Cinema", mask_error_details=True)


@mcp.tool
def check_showtimes(movie_title: str) -> str:
    """Get tonight's showtimes for one movie."""
    return "7:00 PM, 9:30 PM"


@mcp.custom_route("/health", methods=["GET"])
async def health(request):
    return JSONResponse({"status": "ok"})


if __name__ == "__main__":
    mcp.run(
        transport="http",
        host=os.environ.get("HOST", "127.0.0.1"),
        port=int(os.environ.get("PORT", "8000")),
    )
```

The address isn't fixed in the code any more, because it's different on your laptop and online. The code asks for it, and without a setting it takes the careful one, `127.0.0.1`.

And who notices at 3 in the night that the server hangs? The **health check** does. It's a small address that only says "I'm alive". The hosting service asks there every few seconds and restarts the server if nobody answers. It has no login, so never show anything secret there.

**Step 2: pack it into a container.** In Chapter 9 the container was a cage. Here it's a **suitcase**: Python, the packages and your code travel together, and it's the same everywhere. You need two files. `requirements.txt` says which packages:

```text
fastmcp==4.2.12
```

`Dockerfile` is the packing list:

```text
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY server.py .
RUN useradd app
USER app
ENV HOST=0.0.0.0 PORT=8000
CMD ["python", "server.py"]
```

Read it from top to bottom: take a small computer with Python, put the packages in, put the server in, start it. Three lines need a reason:

| Line | Why |
|---|---|
| `fastmcp==4.2.12` | A fixed version. The next build gives the same result |
| `useradd app`, `USER app` | The server doesn't run as administrator |
| `HOST=0.0.0.0` | Inside a container the server must listen to the outside. On your laptop, stay with `127.0.0.1` |

**Step 3: build, start, test.**

```bash
docker build -t cinema-mcp .
docker run -d --rm --name cinema \
  -p 127.0.0.1:8000:8000 cinema-mcp
curl http://127.0.0.1:8000/health
uv run fastmcp list http://127.0.0.1:8000/mcp
```

*(The long code that `docker run` prints is left out here.)*

```output
{"status":"ok"}
Tools (1)

  check_showtimes(movie_title: str) -> str
    Get tonight's showtimes for one movie.
```

The first line is the health check, the rest is the MCP server, both from inside the suitcase.

**Step 4: give it an address.** Any service that runs containers will do. It usually also takes care of `https`.

### You already have a FastAPI app?

Then you don't need a second server. Put MCP next to your normal addresses:

```python
from fastapi import FastAPI
from fastmcp import FastMCP

mcp = FastMCP("Cinema")


@mcp.tool
def check_showtimes(movie_title: str) -> str:
    """Get tonight's showtimes for one movie."""
    return "7:00 PM, 9:30 PM"


mcp_app = mcp.http_app(path="/mcp")
app = FastAPI(lifespan=mcp_app.lifespan)


@app.get("/api/shows")
def shows() -> list[str]:
    return ["7:00 PM", "9:30 PM"]


app.mount("/", mcp_app)  # always the last line
```

`mcp.http_app(...)` makes a small web app out of the server, and `mount` hangs it into your big one. Now `/api/shows` is for your website, and `/mcp` is for AI apps. **There are three rules. I broke each of them once, so that you know the symptom:**

| Rule | If you forget it |
|---|---|
| Give the `lifespan` to `FastAPI(...)` | The app starts, but the first MCP call fails |
| `app.mount(...)` comes **last** | MCP takes all addresses. `/api/shows` answers "Not Found" |
| Mount at `"/"`, not at `"/mcp"` | The address becomes `/mcp/mcp`, and `/mcp` answers "Not Found" |

The first rule makes sense when you think of 7.2: the lifespan is what a server does at its start and stop. If FastAPI doesn't know about it, the MCP part is never really started.

**In other examples you see `http_app(path="/")` and a mount at `/mcp`.** That works without a login. With one (Chapter 8), apps don't find the page that says where to log in.

Your website's own login doesn't protect the MCP tools. Give `FastMCP(...)` its own `auth=`. And the address check from 6.7 is off here, so switch it on in `http_app(...)` with the same two settings.

*From version 0.169 on, FastAPI has a shorter way: `mcp = app.mcp()`. I only read about it, I didn't try it.*

### Before you open it to others

This list is a summary of half the book. Can you say for each line what happens without it?

| Check | Chapter |
|---|---|
| `https` only | |
| Login, and rights for each user | 8 |
| `allowed_hosts` with your own address | 6 |
| Errors are masked, inputs are checked | 4 and 9 |
| Data in a database, keys in a secret store | 7 and 8 |
| Logs and limits | 10.6 and 10.8 |

## 10.6 See what happens

> [!IMPORTANT]
> **🎤 "What do you log and measure for an MCP server?"**
>
> *"For each call: who, which tool, how long, and did it work? From that I get the error rate for each tool, and the slowest tools. I don't log secrets or whole results. And I set an alert, for example when many calls fail or somebody suddenly cancels a hundred bookings."*

The server is online. On Monday morning the phone rings: "On Saturday the assistant cancelled my booking, and I never asked for it." What do you do?

Without a log, nothing. You can apologise. With a log, you look at one line and know: who was logged in, which tool, at what time, did it work.

You don't write this line in each tool. In 7.8 you met the reception that every call passes, the **middleware**. Here's a real one:

```python
import json
import sys
import time

from fastmcp.server.dependencies import get_access_token
from fastmcp.server.middleware import Middleware


class AuditLog(Middleware):
    async def on_call_tool(self, context, call_next):
        token = get_access_token()
        user = token.claims["sub"] if token else "local"
        entry = {"user": user, "tool": context.message.name}
        start = time.perf_counter()
        try:
            result = await call_next(context)
            entry["ok"] = not result.is_error
            return result
        except Exception as error:
            entry["ok"] = False
            entry["error"] = type(error).__name__
            raise
        finally:
            seconds = time.perf_counter() - start
            entry["ms"] = round(seconds * 1000)
            print(json.dumps(entry), file=sys.stderr)
```

You switch it on with `mcp.add_middleware(AuditLog())`.

The most important line is in the middle: **`await call_next(context)`**. That's where the tool really runs. Everything above it happens **before** the call: who is it, which tool, start the clock. Everything below happens **after** it. The `except` part notes a failure and then says `raise`, so the error goes on its way as if nobody had listened. And `finally` runs in both cases, so no call is ever missing.

One call that works, and one where the database is down:

```output
{"user": "local", "tool": "check_showtimes", "ok": true, "ms": 2}
{"user": "local", "tool": "check_showtimes", "ok": false, "error": "ToolError", "ms": 56}
```

Notice `sys.stderr`. A `print` to the normal output would destroy the messages of a local server (2.5).

**This log answers one kind of question. There are three:**

| Name | Question | Example |
|---|---|---|
| **Logs** | What happened? | "Priya, cancel_booking, worked" |
| **Numbers** (metrics) | How is it going overall? | 2% errors, half of the calls under 80 ms |
| **Traces** | Where did the time go? | Agent → server → database: 1.2 seconds in the database |

FastMCP can send traces to tools that understand **OpenTelemetry**, a common standard. You have to switch the sending on.

> [!WARNING]
> **What doesn't belong in a log:** tokens, passwords, whole results, personal data. If you need the inputs to find a mistake, log only the harmless ones.

**The audit question** in many companies is: "Who cancelled this booking?" The answer must be a person, not "the AI". For that, the name has to come from the token (Chapter 8), and that's exactly where our middleware gets it.

> [!TIP]
> **First read done. And with it the whole book, apart from practising!** You can explain MCP, build a server, protect it, connect it and run it. Go on to Chapter 11 and say it aloud.

## 10.7 Several copies of the server

*Later reading, but read it before an interview.*

> [!IMPORTANT]
> **🎤 "Your server works with one copy, but sometimes fails behind a load balancer. Why?"**
>
> *"Something is stored in one copy's memory. With older clients that's the session: they start at copy 1, and the next call lands at copy 2, which doesn't know them. I switch on stateless mode, and I move carts and similar data into a shared database. With the new protocol version there are no sessions any more."*

The word that should ring a bell in this question is "**sometimes**". A mistake in the code fails always. If it fails only now and then, and only with several copies, then it depends on **which copy** answers. And why should two copies of the same program behave differently? Because one knows something that the other doesn't.

You've already seen this in 5.3, with the old greeting and the two copies. Here's the same test once more, now as a comparison. An old client (`2025-11-25`) opened a session at copy 1. Then it asked both:

| Client | Copy 1 | Copy 2 |
|---|---|---|
| Old, with a session | `200 OK` | **`404`, "Session not found"** |
| New (`2026-07-28`) | `200 OK` | `200 OK` |

New clients are no problem. But you can't forbid the old ones, so you tell the server not to open sessions for them at all:

```python
mcp.run(transport="http", stateless_http=True)
```

**What does it cost?** The server can't ask **old** clients anything in the middle of a call any more, so the question from 7.4 fails for them. New clients aren't affected.

**That repairs the protocol's memory. Now look for your own.** A normal variable such as `CARTS = {}` (Chapter 5) exists once **per copy**. The cart is there, then gone, then there again. No setting helps against that. Such data belongs in a database that all copies share.

## 10.8 Limits

*Later reading.*

> [!IMPORTANT]
> **🎤 "How do you stop one user from slowing down everybody?"**
>
> *"With a limit for each user, not one for all together. If somebody is over it, they get a clear message and can try again later. In addition: a time limit for each tool, a maximum size for results, and careful limits towards the API behind it."*

A person clicks a few times a minute. An agent that is stuck in a loop calls a hundred times a minute, and never gets tired. So a server for AI apps needs a limit earlier than a website does.

FastMCP has a ready middleware for it. It works like a glass of tokens at the counter: each message costs one, and one new token drops in every second. When the glass is empty, you wait.

```python
from fastmcp.server.dependencies import get_access_token
from fastmcp.server.middleware.rate_limiting import (
    RateLimitingMiddleware)


def who(context) -> str:
    token = get_access_token()
    return token.claims["sub"] if token else "anonymous"


limit = RateLimitingMiddleware(max_requests_per_second=1,
                               burst_capacity=5,
                               get_client_id=who)
```

`burst_capacity=5` is the size of the glass, `max_requests_per_second=1` is how fast it fills up again. You switch it on with `mcp.add_middleware(limit)`. Priya makes 10 calls very quickly, then Tom makes 2:

```output
priya ok: 3 of 10 Rate limit exceeded for client: priya
tom ok: 2 of 2
```

Tom isn't affected, because he has his own glass. **But why only 3 for Priya, when 5 are allowed?** Because every message counts, not only tool calls. The client also asked "What can you do?" (`server/discover`) and for the list of tools. 5 minus 2 is 3.

> [!CAUTION]
> **Don't forget `get_client_id`.** Without it, FastMCP counts everybody **together**, one glass for all. Then one busy user locks out all the others, which is exactly what you wanted to avoid. My first test showed it: `Rate limit exceeded for client: global`.

With several copies, each one counts for itself. For an exact limit, count in a shared place or in the gateway (10.10).

## 10.9 Tools only when they're needed

*Later reading.*

> [!IMPORTANT]
> **🎤 "You have 500 tools. How does the model find the right one?"**
>
> *"I don't show it all 500. It gets one tool for searching. It searches for 'cancel booking', gets one or two matching tools with their descriptions, and calls them. That saves many tokens."*

In a small bakery, everything lies in the window. A builders' store with 50,000 things can't do that. It has an information desk: "I need something to hang up a picture." "Row 12, on the left."

With 500 tools, your server becomes such a store. If each question brings 500 descriptions along, the context is full before the work begins. So you put up an information desk. In FastMCP, one line does it: `main.add_transform(BM25SearchTransform(max_results=1))`. The model then sees only two tools: `search_tools` and `call_tool`. It searches first and calls afterwards. That costs one extra step, so it isn't worth it for ten tools. The MCP docs suggest it when the descriptions fill about 1% to 5% of the context.

**A second way is "code mode":** the model writes a small program that calls several tools, and only the final result comes back. This program must run in a locked environment.

## 10.10 A gateway

*Later reading.*

> [!IMPORTANT]
> **🎤 "What does an MCP gateway do, and do you need one?"**
>
> *"It's one entrance in front of all servers. There you have the login, the rights, the limits and the logs in one place. With two or three servers I don't need it. With many teams it saves everybody from building the same things again. But if it breaks, everything stands still."*

In this chapter you've built a log and a limit, and in Chapter 8 a login. For one server, that's fine. Now your company has 30 servers from 12 teams. Does each team build all of this again, each in its own way?

An office building with 30 companies has one reception, not 30 doormen. That's a **gateway**: all apps connect to one address, and behind it are the servers. You already know how it can sort the calls so quickly: it reads the headers from 6.5.

**But the reception doesn't know which drawer you may open.** It checks that you're Priya and may use the booking server. Whether booking B2 belongs to you, only the booking server knows. So each server still checks the rights for its own data. That's lock 3 from 8.4, and nobody can take it away from you.

## 10.11 The Registry

*Later reading.*

Where do you find servers, and how do others find yours? The **MCP Registry** is the official public list, still in a preview version. Think of it as a phone book: it says where a server is (a package or a web address), and it checks who owns the **name**. It doesn't check whether the code is good. A phone book doesn't either.

Private servers don't belong there. To publish, you use the tool `mcp-publisher`.

## 10.12 MCP Apps: a small screen in the chat

*Later reading.*

"Which seat would you like?" In text, that's hard: "Row 7, seats 3 to 9 are free, except 5." Nobody wants to read that. A **seat map** to click on says it at once.

With the extension MCP Apps, a tool can return such a small interactive page inside the chat. The page comes from a server, so it's foreign code, and the app runs it locked in. Always return text too, because some apps can't show the page, and the model needs something to read as well. Only about 3% of the servers in our sample used it.

## 10.13 Two names to have heard

*Later reading.*

- **Skills over MCP:** a server gives the agent not only tools, but also instructions for whole tasks, such as "How we handle a complaint"
- **Events:** the server reports by itself that something happened, such as "new booking". Still in a beta version

## 10.14 From the first server to the whole company

*Later reading.*

> [!IMPORTANT]
> **🎤 "How would you introduce MCP in a company?"**
>
> *"Small and in the right order. First one real problem, one read-only server and one team. Then the login with the company account, and logs. Then single writing tools with confirmation. Only after that come more teams, a list of allowed servers, and perhaps a gateway."*

**The boss says: "All our APIs as MCP tools by next month!"** What do you answer?

You know what would come out of it: hundreds of tools cut for programmers (4.8), a full context (10.3), and nobody who feels responsible for the rights (8.4). Ask back: **"Which three tasks should become easier?"** Hundreds of tools that nobody chose help nobody.

And look at the order in the answer above. Each step makes the next one safer: first you learn with a server that can't break anything. Then you know **who** is asking and **what** happens. Only then do you allow something that changes data. It's the same order as in this book.

## 10.15 Interview corner

**What interviewers listen for:** you've run something, not only built it. Limits, logs, several copies.

### 🟢 Basic

<details class="qa"><summary>1. Who calls the tool: the model or the app?</summary>

- The app. The model only asks for it
- *Stronger answer:* that's exactly where the app can check rights, ask the user, and write a log

</details>

<details class="qa"><summary>2. What is a health check for?</summary>

- The hosting service notices whether the server is alive, and can restart it
- *Stronger answer:* it has no login, so it shows no details. A second check can say whether the database is reachable

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. Two connected servers both have a tool `search`. What now?</summary>

- Put the server's name in front: `cinema_search`, `library_search`
- *Stronger answer:* also improve the descriptions, and give each agent only the tools for its task

</details>

<details class="qa"><summary>4. Which numbers do you look at every morning?</summary>

- Calls, errors and time for each tool, and refused logins
- *Stronger answer:* also calls that the model repeats again and again. They show me an unclear tool

</details>

### 🔴 Senior

<details class="qa"><summary>5. When is a gateway wrong?</summary>

- With a few servers. It costs money, adds a step to every call, and can take everything down
- *Stronger answer:* I start without one, but keep login, logs and names the same in all servers. Then it's easy to add later

</details>

<details class="qa"><summary>6. Your agent became slow and expensive after you connected five servers. What do you do?</summary>

- Measure: how many tokens do the descriptions take, how large are the results, how many rounds does a task need?
- *Stronger answer:* fewer tools per agent, shorter results, tool search only if it's still too much, and then measure again

</details>

## Recap

- **The client** lists and calls tools. **The app** decides. **The model** only asks
- **The loop:** model → wish → your code calls → result → model. With a limit
- **Without your own client:** the Claude or OpenAI API calls an online server directly. Less code, less control
- **Several servers:** a prefix, only the needed tools, only trusted servers
- **Online:** container, `https`, login, health check, database, secret store
- **One log line per call:** who, what, how long, worked or not
- **Several copies:** nothing important in memory
- **Limits per user,** not for all together

## Practice

1. Write a client that prints all tools of your server from Chapter 7
2. Explain aloud: when do you write the client yourself, and when do you let the model's API call the server?
3. Build the container and call the health check
4. Add the audit log to your server. Which field would you add for your boss?
5. Explain aloud why a cart in memory disappears "sometimes"

## How this chapter was checked

- **Run on 2026-12-29 and 31** with FastMCP 4.2.12: the client, the two joined servers, tool search, the FastAPI app (also with each rule broken, and with a login up to the info page), the log, the limits, two copies of the server with an old and a new client, and the question from 7.4 in stateless mode
- **The container** was built with this Dockerfile and called from outside. Putting it online at a hosting service wasn't tested
- **The Claude example in 10.4** was sent to a small stand-in on my own computer, to see that the package accepts it. The rest of the section comes from the docs of Anthropic and OpenAI
- **LangChain 1.7.1:** a scripted stand-in played the model, so no API key was used
- **MCP Apps, Skills, Events and the Registry steps** come from the official docs and weren't tried
- The explanations, the stories, the 🎤 answers, the steps in 10.14 and the interview questions are *added by Claude*

## Sources and further reading

- MCP docs: [Client best practices](https://modelcontextprotocol.io/docs/2026-07-28/develop/clients/client-best-practices) (many tools), [About the Registry](https://modelcontextprotocol.io/registry/about), [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview), [Skills](https://modelcontextprotocol.io/extensions/skills/overview) and [Events](https://modelcontextprotocol.io/extensions/events/overview)
- FastMCP docs: [Client](https://gofastmcp.com/docs/clients/client), [HTTP deployment](https://gofastmcp.com/docs/deployment/http), [FastAPI](https://gofastmcp.com/docs/integrations/fastapi), [Composition](https://gofastmcp.com/docs/servers/composition), [Tool search](https://gofastmcp.com/docs/servers/transforms/tool-search) and [Telemetry](https://gofastmcp.com/docs/servers/telemetry)
- Model APIs: [Claude, MCP connector](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector), [Claude, MCP tunnels](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/overview) and [OpenAI, MCP servers](https://platform.openai.com/docs/guides/tools-connectors-mcp)
