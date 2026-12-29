# Chapter 10: Your own agent, and production

**In this chapter:** the other side. You write a small program that uses the server, connect it to an agent, and then put the server online so that others can work with it.

> [!NOTE]
> **How to read this chapter**
> - **First read: 10.1 to 10.6.** Client, agent, several servers, going online, watching it
> - **Later: 10.7 to 10.14.** Several copies, limits, very many tools, gateway, Registry, small screens
> - **You know from LangChain:** agents and the loop. [LangChain, Chapter 12](../langchain/12-mcp-in-langchain.md) goes deeper into MCP there

## 10.1 Write a small client

> [!IMPORTANT]
> **🎤 "What does an MCP client do?"**
>
> *"It connects to one server, asks for the tools, and calls them. It also keeps the connection and the version in order. The model isn't part of the client. My app takes the list of tools from the client, gives it to the model, and decides which calls it allows."*

You've used a client since Chapter 2. Here is the whole thing:

```python
import asyncio
from pathlib import Path

from fastmcp import Client


async def main():
    async with Client(Path("server.py")) as client:
        for tool in await client.list_tools():
            print(tool.name, "-", tool.description)
        result = await client.call_tool("check_showtimes", {"movie_title": "Dune"})
        print(result.data)


asyncio.run(main())
```

```output
check_showtimes - Get tonight's showtimes for one movie.
7:00 PM, 9:30 PM
```

**What you put into `Client(...)` decides where the server is:**

| You write | The server is |
|---|---|
| `Client(Path("server.py"))` | A file. The client starts it (stdio) |
| `Client("https://mcp.my-cinema.com/mcp")` | Online |
| `Client(mcp)` | In the same program. Good for tests |

**A client without a model is useful too.** A nightly program can call the same tools. It simply knows itself what it wants.

## 10.2 Your LangChain agent uses the server

> [!IMPORTANT]
> **🎤 "How do you use MCP tools in a LangChain agent?"**
>
> *"With the adapter in `langchain.mcp`. It asks the server for its tools and turns them into normal LangChain tools. Then I give them to `create_agent` as always. The agent doesn't notice that the tool runs in another program."*

```bash
uv add "langchain[mcp]" langchain-openai
```

```python
import asyncio
from pathlib import Path

from langchain.agents import create_agent
from langchain.mcp import MCPAdapter


async def main():
    tools = await MCPAdapter(Path("server.py")).list_tools()
    agent = create_agent("openai:gpt-5-mini", tools=tools)
    ask = {"messages": [{"role": "user", "content": "When is Dune on?"}]}
    result = await agent.ainvoke(ask)
    for m in result["messages"]:
        print(m.type, "|", m.text or f"calls {m.tool_calls[0]['name']}")


asyncio.run(main())
```

```output
human | When is Dune on?
ai | calls check_showtimes
tool | 7:00 PM, 9:30 PM
```

*The last line is the model's answer. I left it out, because my test used a stand-in instead of a real model.*

**Always `ainvoke`, not `invoke`.** MCP tools are async.

Middleware, human confirmation and limits work here as with every other tool. The details are in [LangChain, Chapter 12](../langchain/12-mcp-in-langchain.md).

## 10.3 Ten servers at once

> [!IMPORTANT]
> **🎤 "An agent is connected to ten servers. Which problems do you expect?"**
>
> *"Three. Two servers can have a tool with the same name, so I put the server's name in front. Too many descriptions fill the context, so I load only what this task needs. And a bad server can influence the others, so I connect only servers that I trust."*

**Problem 1: the same name.** The cinema and the library both have a tool called `search`. Give each server a prefix:

```python
from fastmcp import Client, FastMCP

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

```output
['cinema_search', 'library_search']
```

`mount` joins several servers into one. That also works with servers that run elsewhere.

**Problem 2: too many tools.** Each description costs tokens at every model call, and similar tools get mixed up:

| How many tools? | What to do |
|---|---|
| A few | Give them all |
| Some servers, clear tasks | Choose per agent: the booking agent gets only the booking tools |
| Very many | Let the model search for tools (10.9) |

**Problem 3: they see each other.** All descriptions end up in the same model. One poisoned description is enough (Chapter 9).

## 10.4 An agent without LangChain

*You can also read this later. But many interviewers like the question.*

> [!IMPORTANT]
> **🎤 "Explain the agent loop without any framework."**
>
> *"The model never calls a tool itself. It only answers: 'I'd like this tool with these values.' My code calls the tool, adds the result to the messages, and asks the model again. That repeats until the model answers with text. And I set a maximum number of rounds."*

Here a small function plays the model, so that you see every step without an API key:

```python
import asyncio
from pathlib import Path

from fastmcp import Client


def fake_model(messages, tools):
    """Plays the model: first it asks for a tool, then it answers."""
    last = messages[-1]
    if last["role"] == "user":
        return {"tool_calls": [{"id": "c1", "name": "check_showtimes", "input": {"movie_title": "Dune"}}]}
    return {"text": f"Dune is on tonight: {last['results'][0]['text']}."}


async def main():
    async with Client(Path("server.py")) as client:
        tools = await client.list_tools()
        messages = [{"role": "user", "text": "When is Dune on?"}]
        for step in range(5):
            answer = fake_model(messages, tools)
            if "text" in answer:
                print(answer["text"])
                break
            messages.append({"role": "assistant", **answer})
            results = []
            for call in answer["tool_calls"]:
                print("The model wants:", call["name"], call["input"])
                result = await client.call_tool(call["name"], call["input"], raise_on_error=False)
                results.append({"id": call["id"], "text": result.content[0].text, "is_error": result.is_error})
            messages.append({"role": "tool", "results": results})


asyncio.run(main())
```

```output
The model wants: check_showtimes {'movie_title': 'Dune'}
Dune is on tonight: 7:00 PM, 9:30 PM.
```

**Four details that interviewers like:**

| Detail | Why |
|---|---|
| `range(5)` | A model could go on forever. So there's a limit |
| `raise_on_error=False` | The model should see the error and react to it |
| The `id` goes back with the result | If the model wants two tools at once, it knows which result belongs where |
| The place before `call_tool` | Here you check: may this tool run? Ask the user? |

With a real model you replace `fake_model` by a call to your provider. Each one wants the messages in a slightly different form. If the model asks for several tools at once, send back **all** results before you call it again.

## 10.5 Put the server online

> [!IMPORTANT]
> **🎤 "What do you need to bring an MCP server into production?"**
>
> *"It speaks HTTP and runs in a container. In front of it there's `https`. It has a login, limits and a health check. Data lives in a real database, not in memory, and keys come from a secret store. And I can see in the logs who called what."*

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

A **health check** is a small address that only says "I'm alive". The hosting service asks there every few seconds and restarts the server if nobody answers. It has no login, so never show anything secret there.

**Step 2: pack it into a container.** Two files, `requirements.txt`:

```text
fastmcp==4.2.11
```

and `Dockerfile`:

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

| Line | Why |
|---|---|
| `fastmcp==4.2.11` | A fixed version. The next build gives the same result |
| `useradd app`, `USER app` | The server doesn't run as administrator |
| `HOST=0.0.0.0` | Inside a container the server must listen to the outside. On your laptop, stay with `127.0.0.1` |

**Step 3: build, start, test.**

```bash
docker build -t cinema-mcp .
docker run -d --rm --name cinema -p 127.0.0.1:8000:8000 cinema-mcp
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

**Step 4: give it an address.** Any service that runs containers will do. It usually also takes care of `https`.

**Before you open it to others:**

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
> *"For each call: who, which tool, how long, and did it work? From that I get the error rate and the slowest tools for each tool. I don't log secrets or whole results. And I set an alert, for example when many calls fail or somebody suddenly cancels a hundred bookings."*

One middleware writes one line for each call:

```python
import json
import sys
import time

from fastmcp.server.dependencies import get_access_token
from fastmcp.server.middleware import Middleware


class AuditLog(Middleware):
    async def on_call_tool(self, context, call_next):
        token = get_access_token()
        entry = {"user": token.claims["sub"] if token else "local", "tool": context.message.name}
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
            entry["ms"] = round((time.perf_counter() - start) * 1000)
            print(json.dumps(entry), file=sys.stderr)


mcp.add_middleware(AuditLog())
```

One call that works, and one where the database is down:

```output
{"user": "local", "tool": "check_showtimes", "ok": true, "ms": 2}
{"user": "local", "tool": "check_showtimes", "ok": false, "error": "ToolError", "ms": 56}
```

**Three kinds of watching:**

| Name | Question | Example |
|---|---|---|
| **Logs** | What happened? | "Priya, cancel_booking, worked" |
| **Numbers** (metrics) | How is it going overall? | 2% errors, half of the calls under 80 ms |
| **Traces** | Where did the time go? | Agent → server → database: 1.2 seconds in the database |

FastMCP can send traces to tools that understand **OpenTelemetry**, a common standard. You have to switch the sending on.

> [!WARNING]
> **What doesn't belong in a log:** tokens, passwords, whole results, personal data. If you need the inputs to find a mistake, log only the harmless ones.

**The audit question** in many companies is: "Who cancelled this booking?" The answer must be a person, not "the AI". For that, the name has to come from the token (Chapter 8).

> [!TIP]
> **First read done. And with it the whole book, apart from practising!** You can explain MCP, build a server, protect it, connect it and run it. Go on to Chapter 11 and say it aloud.

## 10.7 Several copies of the server

*Later reading.*

> [!IMPORTANT]
> **🎤 "Your server works with one copy, but sometimes fails behind a load balancer. Why?"**
>
> *"Something is stored in one copy's memory. With older clients that's the session: they start at copy 1, and the next call lands at copy 2, which doesn't know them. I switch on stateless mode, and I move carts and similar data into a shared database. With the new protocol version there are no sessions any more."*

I started the same server twice. An old client (`2025-11-25`) opened a session at copy 1. Then it asked both:

| Client | Copy 1 | Copy 2 |
|---|---|---|
| Old, with a session | `200 OK` | **`404`, "Session not found"** |
| New (`2026-07-28`) | `200 OK` | `200 OK` |

**The repair:**

```python
mcp.run(transport="http", stateless_http=True)
```

**And look for your own memory:** a normal variable such as `CARTS = {}` (Chapter 5) exists once **per copy**. The cart is there, then gone, then there again. Such data belongs in a database that all copies share.

## 10.8 Limits

*Later reading.*

> [!IMPORTANT]
> **🎤 "How do you stop one user from slowing down everybody?"**
>
> *"With a limit for each user, not one for all together. If somebody is over it, they get a clear message and can try again later. In addition: a time limit for each tool, a maximum size for results, and careful limits towards the API behind it."*

```python
from fastmcp.server.dependencies import get_access_token
from fastmcp.server.middleware.rate_limiting import RateLimitingMiddleware


def who(context) -> str:
    token = get_access_token()
    return token.claims["sub"] if token else "anonymous"


mcp.add_middleware(
    RateLimitingMiddleware(max_requests_per_second=1, burst_capacity=5, get_client_id=who)
)
```

Priya makes 10 calls very quickly, then Tom makes 2:

```output
priya ok: 3 of 10 Rate limit exceeded for client: priya
tom ok: 2 of 2
```

**Why only 3, when 5 are allowed at once?** Every message counts, not only tool calls. The client also asked "What can you do?" (`server/discover`) and for the list of tools. 5 minus 2 is 3.

> [!CAUTION]
> **Don't forget `get_client_id`.** Without it, FastMCP counts everybody **together**. Then one busy user locks out all the others, which is exactly what you wanted to avoid. My first test showed it: `Rate limit exceeded for client: global`.

With several copies, each one counts for itself. For an exact limit, count in a shared place or in the gateway (10.10).

## 10.9 Tools only when they're needed

*Later reading.*

> [!IMPORTANT]
> **🎤 "You have 500 tools. How does the model find the right one?"**
>
> *"I don't show it all 500. It gets one tool for searching. It searches for 'cancel booking', gets one or two matching tools with their descriptions, and calls them. That saves many tokens. Another way: the model writes a small program that calls several tools at once."*

**Way 1: search for tools.** With the two servers from 10.3:

```python
from fastmcp.server.transforms.search import BM25SearchTransform

main.add_transform(BM25SearchTransform(max_results=1))
```

The list is now short, whatever you have behind it:

```output
['search_tools', 'call_tool']
```

The search for "find a book" returned `library_search` with its full description. Then `call_tool` starts it.

**When is it worth it?** The MCP docs suggest switching when the descriptions fill about 1% to 5% of the context. With ten tools you don't need it.

**Way 2: the model writes code** ("code mode", "programmatic tool calling"). Instead of 20 single calls, it writes a loop. Only the final result goes back to the model. That saves a lot, but the code must run in a locked environment.

## 10.10 A gateway

*Later reading.*

> [!IMPORTANT]
> **🎤 "What does an MCP gateway do, and do you need one?"**
>
> *"It's one entrance in front of all servers. There you have the login, the rights, the limits and the logs in one place. With two or three servers I don't need it. With many teams and servers it saves everybody from building the same things again. But it must not become a single point where everything breaks."*

**Picture this.** An office building with 30 companies. Each could hire its own doorman. Or there's one reception for the whole building.

| Without a gateway | With a gateway |
|---|---|
| Each server checks the login itself | Once at the entrance |
| Logs in 30 places | One place |
| Each app needs 30 addresses | One address |
| A bad server: tell everybody | Switch it off at the entrance |

**The servers still check the rights for their own data.** The reception doesn't know which drawer you may open.

## 10.11 The Registry

*Later reading.*

The **MCP Registry** is the official public list of servers, still in a preview version. Three things to know:

- **It's only a list.** The entry says where the server is: a package or a web address. The code itself lies elsewhere
- **It checks the name.** `io.github.priya/cinema` can only be published by the GitHub account `priya`. It doesn't check whether the code is good
- **It isn't for private servers.** Companies run their own list

**To publish,** you write a file `server.json` with name, description, version and address, and send it with the tool `mcp-publisher`.

## 10.12 MCP Apps: a small screen in the chat

*Later reading.*

> [!IMPORTANT]
> **🎤 "What are MCP Apps?"**
>
> *"An extension. A tool can return a small interactive page that appears inside the chat, for example a seat map to click on. The page runs locked in, so it can't touch the rest of the app. If the app doesn't support it, the user should still get the text."*

"Row 5, seats 7 and 8 are free" is hard to imagine. A picture of the hall, where you click on two seats, is better. That's what MCP Apps are for.

- **Useful for:** maps, tables with filters, forms, charts
- **Not needed for:** a time or a yes/no
- **Always return text too.** Some apps can't show the page, and the model needs text anyway

Only about 3% of the servers in our sample used it.

## 10.13 Two names to have heard

*Later reading.*

| Name | In one sentence |
|---|---|
| **Skills over MCP** | A server hands the agent not only tools, but also instructions for whole tasks, such as "How we handle a complaint" |
| **Events** | The server reports by itself that something happened, such as "new booking", even when nobody asked. Still in a beta version |

## 10.14 From the first server to the whole company

*Later reading.*

> [!IMPORTANT]
> **🎤 "How would you introduce MCP in a company?"**
>
> *"Small and in the right order. One real problem, one server, read-only, one team. Measure whether it helps. Then the login with the company account and logs, then single writing tools with confirmation. Only after that come more teams, a list of allowed servers, and perhaps a gateway."*

| Step | What | Go on when |
|---|---|---|
| 1 | One problem, one read-only server, five users | People really use it |
| 2 | Company login, logs, limits | You can say who did what |
| 3 | A few writing tools, with confirmation | No bad surprise for some weeks |
| 4 | More teams, a list of allowed servers | Each server has a responsible person |
| 5 | A gateway, common rules, training | |

**The boss says: "All our APIs as MCP tools by next month!"** Ask back: "Which three tasks should become easier?" Hundreds of tools that nobody chose help nobody.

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
- **Several servers:** a prefix, only the needed tools, only trusted servers
- **Online:** container, `https`, login, health check, database, secret store
- **One log line per call:** who, what, how long, worked or not
- **Several copies:** nothing important in memory
- **Limits per user,** not for all together

## Practice

1. Write a client that prints all tools of your server from Chapter 7
2. Change `fake_model` so that it asks for two movies at once. Does the loop still work?
3. Build the container and call the health check
4. Add the audit log to your server. Which field would you add for your boss?
5. Explain aloud why a cart in memory disappears "sometimes"

## How this chapter was checked

- **Run on 2026-12-29** with FastMCP 4.2.11: the client, the loop, the two joined servers, tool search, the log, the limits and two copies of the server with an old and a new client
- **The container** was built with this Dockerfile and called from outside. Putting it online at a hosting service wasn't tested
- **LangChain 1.7.1:** a scripted stand-in played the model, so no API key was used
- **MCP Apps, Skills, Events and the Registry steps** come from the official docs and weren't tried
- The stories, the 🎤 answers, the steps in 10.14 and the interview questions are *added by Claude*

## Sources and further reading

- MCP docs: [Client best practices](https://modelcontextprotocol.io/docs/2026-07-28/develop/clients/client-best-practices) (many tools), [About the Registry](https://modelcontextprotocol.io/registry/about), [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview), [Skills](https://modelcontextprotocol.io/extensions/skills/overview) and [Events](https://modelcontextprotocol.io/extensions/events/overview)
- FastMCP docs: [Client](https://gofastmcp.com/docs/clients/client), [HTTP deployment](https://gofastmcp.com/docs/deployment/http), [Composition](https://gofastmcp.com/docs/servers/composition), [Tool search](https://gofastmcp.com/docs/servers/transforms/tool-search) and [Telemetry](https://gofastmcp.com/docs/servers/telemetry)
