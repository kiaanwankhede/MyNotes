# Chapter 6: Local or online?

**In this chapter:** the cinema's server runs in two ways: on your own computer, and at a web address that many people can use. The tools stay the same. Only one line changes.

> [!NOTE]
> **How to read this chapter**
> - **First read: 6.1 to 6.4.** The two ways, and how to choose
> - **Later: 6.5 to 6.7.** Headers, the old way, and protection on your own computer
> - **Not here:** the login comes in Chapter 8, and putting a server on the internet in Chapter 10

## 6.1 Local: stdio

> [!IMPORTANT]
> **🎤 "How does stdio work?"**
>
> *"The app starts my server as a program on the same computer. They talk through the program's input and output, one message per line. There is no network, no port and no web address. It's good for one user and for local files."*

**Picture this.** You and a friend sit at the same table and pass notes to each other. Nobody else can join, and nobody needs an address.

You did this in Chapter 2: `mcp.run()` uses stdio if you say nothing else. stdio is one of two **transports**. A transport is simply the way the messages travel. The other one is HTTP (6.2).

| Good to know about stdio | Why |
|---|---|
| The app starts and stops the server | You don't leave it running yourself |
| Each app starts its own copy | Two apps don't share anything in memory |
| Output belongs to MCP | Write your own notes to `stderr`, as in Chapter 2 |
| Keys come from the settings, as environment variables | There is no login in stdio |

**How does the app stop the server?** In three steps, from polite to hard:

1. The app closes the server's input. That means: "Nothing more will come"
2. The server notices it and ends by itself
3. If it doesn't, the app waits a moment and then stops it by force

Our server ended 0.3 seconds after step 1. If a local server crashes, the app should start it again. The request that was running is lost.

> [!WARNING]
> **A local server isn't locked in.** It runs with **your** rights and can read your files. Chapter 9 shows what to check before you install somebody else's.

## 6.2 Online: Streamable HTTP

> [!IMPORTANT]
> **🎤 "What is Streamable HTTP?"**
>
> *"The way to reach an MCP server over the network. There is one address, for example `/mcp`. The client sends each message there with a POST request. The server answers with a normal JSON answer, or with a stream if it wants to send progress first."*

**Picture this.** Now the cinema opens a counter in the street. It has an address, and many people can come at the same time.

**Change the last line of `server.py`:**

```python
if __name__ == "__main__":
    mcp.run(transport="http", host="127.0.0.1", port=8000)
```

**Start it.** This time you start it yourself, and it keeps running:

```bash
uv run python server.py
```

Your server is now at `http://127.0.0.1:8000/mcp`. `127.0.0.1` means "only this computer". So nobody else can reach it yet, and that's good while you test.

**Use it from a second terminal:**

```bash
uv run fastmcp list http://127.0.0.1:8000/mcp
```

```output
Tools (1)

  check_showtimes(movie_title: str) -> str
    Get tonight's showtimes for one movie.
```

**And from Python:**

```python
import asyncio

from fastmcp import Client


async def main():
    async with Client("http://127.0.0.1:8000/mcp") as client:
        result = await client.call_tool("check_showtimes", {"movie_title": "Dune"})
        print(result.data)


asyncio.run(main())
```

```output
7:00 PM, 9:30 PM
```

**What happened?** The same tool, the same answer. Only the way there is different: a web address instead of a file name. Stop the server with `Ctrl+C`.

## 6.3 Which one, and when?

> [!IMPORTANT]
> **🎤 "stdio or HTTP: how do you decide?"**
>
> *"I ask two questions. Does the server need something on the user's own computer, such as local files? Then stdio. Do several people or apps use it? Then HTTP. With HTTP I also need a login, encryption and somebody who runs it."*

| | stdio | Streamable HTTP |
|---|---|---|
| Runs | On the user's computer | On a server |
| Users | One | Many |
| Who starts it? | The app | You, or your company |
| New version | Each user must update | Once, for everybody |
| Login | None. Keys in the settings | Needed, see Chapter 8 |
| Works with an app in the browser? | No | Yes |
| Good for | Local files, own tools, trying things out | Company data, a product for customers |

**Three examples:**

| Wish | Choice | Why |
|---|---|---|
| Search in my own notes on the laptop | stdio | The files are there |
| All 200 colleagues ask about bookings | HTTP | One place, one update, each with their own login |
| A server for a customer's phone app | HTTP | A phone can't start your Python file |

> [!TIP]
> **You don't have to decide forever.** Tools don't know how they are called. Many people start with stdio and change the last line later.

## 6.4 Connect Claude to an online server

> [!IMPORTANT]
> **🎤 "How do you connect Claude to a remote server?"**
>
> *"By its web address, not by a file. In Claude I add a custom connector with the URL and log in if the server asks for it. In Claude Code it's one command. Then I decide which tools it may use."*

**In Claude (browser or desktop app):**

1. Open **Settings** → **Connectors**
2. Choose **Add** → **Add custom connector**
3. Type the address of the server, for example `https://mcp.my-cinema.com/mcp`
4. Log in, if the server asks
5. Decide for each tool whether Claude may use it

**In Claude Code**, for your test server from 6.2 while it's running:

```bash
claude mcp add --transport http cinema http://127.0.0.1:8000/mcp
```

> [!WARNING]
> **`127.0.0.1` doesn't work as a connector in the browser.** Claude's connectors come from the internet, not from your computer. There, "127.0.0.1" would be a different machine. Your server first needs a public address with `https` (Chapter 10). Claude Code runs on your own computer, so there it works.

**Your app knows only local servers?** Then the small helper program `mcp-remote` can stand in between: the app starts it like a local server (`npx -y mcp-remote@0.20.0 https://...`), and it passes everything on to the web address. It doesn't come from the MCP project itself, so fix the version (9.5).

> [!TIP]
> **First read done.** You can run a server both ways and give a reason for your choice. Go on to Chapter 7, where bookings are really saved.

## 6.5 Headers and streaming in detail

*Later reading.*

> [!IMPORTANT]
> **🎤 "Why does MCP repeat the tool's name in an HTTP header?"**
>
> *"So that a load balancer or a gateway can read it without opening the message. It can count calls or block one tool. The server compares the header with the message and refuses the call if they differ. Otherwise somebody could show one tool to the gateway and call another."*

**Two words from this answer:**

- **Load balancer:** it stands in front of several copies of a server and gives each call to one of them, like the person who sends you to the next free desk
- **Gateway:** one common entrance in front of several servers, which checks and counts (10.10)

**These headers travel with a request:**

| Header | Example | Purpose |
|---|---|---|
| `MCP-Protocol-Version` | `2026-07-28` | Which version |
| `Mcp-Method` | `tools/call` | What is wanted |
| `Mcp-Name` | `check_showtimes` | Which tool, prompt or resource. Only when you use one: `tools/call`, `prompts/get`, `resources/read` |
| `Accept` | `application/json, text/event-stream` | "I can read both kinds of answer" |

I sent a message for `check_showtimes`, but wrote `other` in the header. The server refused:

```output
HTTP/1.1 400 Bad Request

{"jsonrpc":"2.0","id":1,"error":{"code":-32020,"message":"mcp-name header does not match the request body's 'name' parameter"}}
```

**An input can go into a header too.** The server marks it in the tool's schema with `x-mcp-header`. For example, an input `region` marked with the name `Region` is also sent as `Mcp-Param-Region: eu`. Then the gateway can send the call to the servers in Europe. Never do that with secrets, because headers often end up in logs.

**The two kinds of answer:**

- **One JSON answer:** done quickly, nothing in between
- **A stream:** first a few notifications, for example "40% done", then the answer. The stream belongs to this one request

**If the connection breaks,** the answer is lost, and closing it also cancels the request. The client has to ask again. That is one more reason for tools that are safe to repeat (Chapter 4).

## 6.6 The old HTTP+SSE way

*Later reading.*

> [!IMPORTANT]
> **🎤 "Is SSE deprecated in MCP?"**
>
> *"The old transport called HTTP+SSE is, since March 2025. It needed two addresses, one of them open all the time. Streamable HTTP replaced it with one address. But SSE as a technique isn't gone: a Streamable HTTP answer can still be an SSE stream."*

| | Old: HTTP+SSE | Now: Streamable HTTP |
|---|---|---|
| Addresses | Two, often `/sse` and `/messages` | One, often `/mcp` |
| Connection | Always open | Only during a request |
| Behind a load balancer | Difficult | Easy |

**You see an address that ends in `/sse`?** Then it's probably an old server. Look in its documentation for a new address.

## 6.7 Protect a server on your own computer

*Later reading.*

> [!IMPORTANT]
> **🎤 "Can a website attack a server that only runs on my laptop?"**
>
> *"Yes, through my browser. The browser runs on the same computer, so a bad page can try to reach the local address. This trick is called DNS rebinding. The server must check the `Origin` header and refuse unknown pages, and it should listen only on 127.0.0.1."*

**Picture this.** Your front door is closed to the street. But a visitor who is already in your house can open the kitchen. The bad web page is that visitor: your browser let it in.

**The `Origin` header** says from which page a request comes. FastMCP checks it for a server on `127.0.0.1`. I sent a request that claimed to come from a strange page:

```output
HTTP/1.1 403 Forbidden

Forbidden Origin
```

**Three rules:**

1. **For tests, always use `host="127.0.0.1"`.** With `0.0.0.0`, others in the same Wi-Fi can reach your server
2. **Don't switch the check off** just because a page doesn't work. Allow only the page you need, with `allowed_origins`
3. **Behind a public address,** switch the check on yourself and name your own address:

```python
mcp.run(
    transport="http",
    host="0.0.0.0",
    port=8000,
    host_origin_protection=True,
    allowed_hosts=["mcp.my-cinema.com"],
)
```

## 6.8 Interview corner

**What interviewers listen for:** a reason for your choice, and what HTTP costs you: login, encryption, operation.

### 🟢 Basic

<details class="qa"><summary>1. Which two transports does MCP have today?</summary>

- stdio for local servers and Streamable HTTP for online ones
- *Stronger answer:* the messages are the same in both. Only the way is different

</details>

<details class="qa"><summary>2. Why may a stdio server not print to the normal output?</summary>

- The messages travel there. A strange line in between breaks the talk
- *Stronger answer:* I write my notes to `stderr` or a log file

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. Your team wants to share a server that runs with stdio. What changes?</summary>

- Run it over HTTP, add a login, use encryption, and put data into a database instead of memory
- *Stronger answer:* I also check each tool. "Read a file" was fine on one laptop, but on a shared server it's a danger

</details>

<details class="qa"><summary>4. When does the server answer with a stream?</summary>

- When it wants to send something before the result, such as progress
- *Stronger answer:* a client must understand both kinds, and it says so in the `Accept` header

</details>

<details class="qa"><summary>5. How does an app stop a stdio server?</summary>

- It closes the server's input. The server notices that and ends. If it doesn't, the app stops it by force
- *Stronger answer:* so my server must not hang at the end. And if it crashes, the app starts it again, but the running request is lost

</details>

### 🔴 Senior

<details class="qa"><summary>6. A local HTTP server has no login "because it's only local". What do you say?</summary>

- A web page in the browser, or another program on the same computer, could reach it
- *Stronger answer:* check `Origin` and `Host`, listen only on 127.0.0.1, and add a login (Chapter 8). Or use stdio, where no port is open at all

</details>

## Recap

- **stdio:** the app starts your program on the same computer. One user, local files
- **Streamable HTTP:** one address such as `/mcp`, many users
- **Only the last line changes.** The tools stay the same
- **HTTP needs more:** login, encryption, somebody who runs it
- **Headers repeat the method and the name.** They must match the message
- **HTTP+SSE is old.** Don't build anything new with it
- **Local isn't automatically safe.** Check `Origin`, and use `127.0.0.1`

## Practice

1. Start your server with HTTP and call it from a second terminal
2. Start it twice at the same time on port 8000. What happens? How do you fix it?
3. Choose stdio or HTTP and give a reason: a server for your photos, one for the holiday calendar of your company, one that controls your music player
4. Explain in two sentences why an address that ends in `/sse` is a warning sign
5. Say aloud: why is a server on 127.0.0.1 not automatically safe?

## How this chapter was checked

- **Run on 2026-12-29** with FastMCP 4.2.12: the server over HTTP, both clients, the wrong header and the strange origin. The answers are real. Some header lines are left out
- **Also run:** closing the input of a stdio server, and `mcp-remote` 0.20.0 in front of my HTTP server, with an old and a new client
- **Claude's connector steps** come from the official MCP docs. I didn't click through them. The `claude mcp add` command was compared with its built-in help
- The stories, the 🎤 answers and the interview questions are *added by Claude*

## Sources and further reading

- MCP specification: [stdio](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio), [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) and [Deprecated features](https://modelcontextprotocol.io/specification/2026-07-28/deprecated)
- MCP docs: [Connect to remote servers](https://modelcontextprotocol.io/docs/2026-07-28/develop/connect-remote-servers)
- FastMCP docs: [Running a server](https://gofastmcp.com/docs/deployment/running-server) and [HTTP deployment](https://gofastmcp.com/docs/deployment/http)
