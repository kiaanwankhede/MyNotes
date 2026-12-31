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

In Chapter 5 you read the letters. Now we ask how a letter gets from one side to the other. MCP calls this the **transport**. It's a separate question, and that's a good design: the letter stays the same, whether you hand it over or send it by post.

There are two transports. You've used the first one since Chapter 2 without noticing it, because `mcp.run()` takes it if you say nothing else. It's called **stdio**, short for "standard input/output".

Do you remember the three channels from 2.5? Every program has an input, a normal output and an error output. When Claude Desktop starts your server, this happens:

1. Claude runs your command, and your server starts **as its child**. Claude holds both ends: it can write into the server's input and read the server's output
2. To send a request, Claude writes one line of JSON into the **input**
3. Your server reads the line, runs the tool, and writes one line of JSON to its **output**

That's the whole transport. Imagine two friends at the same table who pass notes to each other. They don't need an address, and nobody else can join.

**Four things follow from this picture,** and you can work them out yourself:

| What you notice | Why |
|---|---|
| The app starts and stops the server | The server is its child. You don't leave it running yourself |
| Each app starts its own copy | Claude and VS Code each have their own table. They don't share anything in memory |
| Output belongs to MCP | A `print` would be a wrong note on the table. Write to `stderr` |
| There is no login | Whoever can start programs on your computer is already you. Keys come as environment variables from the settings |

**And how does it end?** Politely, in three steps:

1. The app closes the server's input. That means: "Nothing more will come"
2. The server notices it and ends by itself
3. If it doesn't, the app waits a moment and then stops it by force

Our server ended 0.3 seconds after step 1. If a local server crashes, the app should start it again. The request that was running is lost.

> [!WARNING]
> **A local server isn't locked in.** It runs with **your** rights and can read your files. That's practical for your own server, and dangerous for a stranger's. Chapter 9 shows what to check before you install one.

## 6.2 Online: Streamable HTTP

> [!IMPORTANT]
> **🎤 "What is Streamable HTTP?"**
>
> *"The way to reach an MCP server over the network. There is one address, for example `/mcp`. The client sends each message there with a POST request. The server answers with a normal JSON answer, or with a stream if it wants to send progress first."*

The two friends at the table have a problem: a third one lives in another city. With stdio there's no way in. If all your colleagues should use the cinema's server, then the server needs an **address**, and it must run all the time, not only while one app is open.

So the cinema opens a counter in the street. Technically that's an ordinary web server, and the transport is called **Streamable HTTP**. You change the last line of `server.py`:

```python
from fastmcp import FastMCP

mcp = FastMCP("Cinema")


@mcp.tool
def check_showtimes(movie_title: str) -> str:
    """Get tonight's showtimes for one movie."""
    return "7:00 PM, 9:30 PM"


if __name__ == "__main__":
    mcp.run(transport="http", host="127.0.0.1", port=8000)
```

Look at the tool. It hasn't changed, and it doesn't know anything about HTTP. Only `mcp.run(...)` is different, and it now has two pieces of an address: `host`, which computer, and `port`, which door of this computer.

**Now you start it yourself,** because there's no app any more that does it for you:

```bash
uv run python server.py
```

It keeps running. Your server is at `http://127.0.0.1:8000/mcp`. `127.0.0.1` is a special address: it means "this computer here". So nobody else can reach the server yet, and that's good while you test.

**Use it from a second terminal.** Where you wrote the file name before, you now write the address:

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

URL = "http://127.0.0.1:8000/mcp"


async def main():
    async with Client(URL) as client:
        dune = {"movie_title": "Dune"}
        result = await client.call_tool("check_showtimes", dune)
        print(result.data)


asyncio.run(main())
```

```output
7:00 PM, 9:30 PM
```

The same tool, the same answer. The letter from Chapter 5 is the same too. Only the envelope is new: the client sends the JSON as the body of an HTTP `POST` request to the one address `/mcp`, and the answer comes back as the HTTP response.

**Why "streamable"?** Normally a web server gives one answer and is done. But a slow tool may want to say something earlier: "20% done", "40% done". So the server may also answer with a **stream**, which means that it sends several messages, one after the other, in the same response. The client accepts both.

Stop the server with `Ctrl+C`.

## 6.3 Which one, and when?

> [!IMPORTANT]
> **🎤 "stdio or HTTP: how do you decide?"**
>
> *"I ask two questions. Does the server need something on the user's own computer, such as local files? Then stdio. Do several people or apps use it? Then HTTP. With HTTP I also need a login, encryption and somebody who runs it."*

You could think that HTTP is simply the better, more modern one. It isn't. It's more powerful, and you pay for it. Let's compare what each of them gives you and what it costs you:

| | stdio | Streamable HTTP |
|---|---|---|
| Runs | On the user's computer | On a server |
| Users | One | Many |
| Who starts it? | The app | You, or your company |
| New version | Each user must update | Once, for everybody |
| Login | None. Keys in the settings | Needed, see Chapter 8 |
| Works with an app in the browser? | No | Yes |
| Good for | Local files, own tools, trying things out | Company data, a product for customers |

Two rows usually decide. **"Runs"**: a server on the internet can't read the files on your laptop, so for local files you need stdio. **"New version"**: with stdio, 200 colleagues have 200 copies, and after a bug fix some of them still use the old one for months. With HTTP you change it once.

**Three examples.** Decide first, then read the right side:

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

In Chapter 2, Claude needed a **command**, because it had to start your server. An online server is already running. So now Claude needs only an **address**.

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

Now you might try the same address, `http://127.0.0.1:8000/mcp`, as a connector in the browser. It fails. Why?

Remember what `127.0.0.1` means: "**this** computer here". Whose computer is "here"? The connector's request doesn't come from your laptop. It comes from Anthropic's servers on the internet. For them, "here" is their own machine, and there's no cinema on it.

> [!WARNING]
> **For a connector, your server needs a public address with `https`** (Chapter 10). Claude Code runs on your own computer, so there `127.0.0.1` works.

**Your app knows only local servers?** Then the small helper program `mcp-remote` can stand in between: the app starts it like a local server (`npx -y mcp-remote@0.20.0 https://...`), and it passes everything on to the web address. On one side it speaks stdio, on the other HTTP. It doesn't come from the MCP project itself, so fix the version (9.5).

> [!TIP]
> **First read done.** You can run a server both ways and give a reason for your choice. Go on to Chapter 7, where bookings are really saved.

## 6.5 Headers and streaming in detail

*Later reading.*

> [!IMPORTANT]
> **🎤 "Why does MCP repeat the tool's name in an HTTP header?"**
>
> *"So that a load balancer or a gateway can read it without opening the message. It can count calls or block one tool. The server compares the header with the message and refuses the call if they differ. Otherwise somebody could show one tool to the gateway and call another."*

Between the app and your server there are often other machines. You know the **load balancer** from 5.3, which gives each request to a free copy. In companies there may also be a **gateway**, one common entrance for many servers, which checks and counts (10.10).

These machines work like a post office: they sort letters. Would you want them to open each letter to find out where it goes? No. So the important facts are written **on the envelope**. In HTTP, the envelope is the headers:

| Header | Example | Purpose |
|---|---|---|
| `MCP-Protocol-Version` | `2026-07-28` | Which version |
| `Mcp-Method` | `tools/call` | What is wanted |
| `Mcp-Name` | `check_showtimes` | Which tool, prompt or resource. Only when you use one: `tools/call`, `prompts/get`, `resources/read` |
| `Accept` | `application/json, text/event-stream` | "I can read both kinds of answer" |

Now a gateway can say "nobody may call `cancel_booking` today" by looking at one header.

**But do you see the hole?** The name is now written in two places, on the envelope and in the letter. What if they differ? A clever user writes `check_showtimes` on the envelope and puts `cancel_booking` into the letter. The gateway lets it pass, and the server cancels.

So the server must compare the two. I tried it: a message for `check_showtimes`, but `other` in the header.

```output
HTTP/1.1 400 Bad Request

{"jsonrpc":"2.0","id":1,"error":{"code":-32020,"message":"mcp-name header does not match the request body's 'name' parameter"}}
```

Refused, with the code `-32020` from the list in 5.10.

**An input can go onto the envelope too.** The server marks it in the tool's schema with `x-mcp-header`. For example, an input `region` marked with the name `Region` is also sent as `Mcp-Param-Region: eu`. Then the gateway can send the call to the servers in Europe. Never do that with secrets, because headers often end up in logs.

**Now to the answer.** The `Accept` header says that the client can read two kinds:

- **One JSON answer:** done quickly, nothing in between
- **A stream:** first a few notifications, for example "40% done", then the answer. The stream belongs to this one request

**If the connection breaks,** the answer is lost, and closing it also cancels the request. The client has to ask again. You've heard this story before, in 4.6: that's one more reason for tools that are safe to repeat.

## 6.6 The old HTTP+SSE way

*Later reading.*

> [!IMPORTANT]
> **🎤 "Is SSE deprecated in MCP?"**
>
> *"The old transport called HTTP+SSE is, since March 2025. It needed two addresses, one of them open all the time. Streamable HTTP replaced it with one address. But SSE as a technique isn't gone: a Streamable HTTP answer can still be an SSE stream."*

This question is a small trap, because "SSE" means two different things. Let's separate them.

**SSE the technique** is a way to send several messages in one HTTP response. Every browser knows it. MCP still uses it: when a server answers with a stream, as in 6.5, the format of this stream is SSE.

**HTTP+SSE the transport** was MCP's first way to go online, and it was built around one stream that stayed open **the whole time**. The client opened the first address and kept it open, like a phone line. It sent its questions to a second address, and the answers came back through the open line.

Now think of the load balancer again. The open line goes to copy A. The question arrives at copy B. Copy B has the answer, but not the line. You see why this was difficult to run.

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

"My server listens only on `127.0.0.1`, so nobody from outside can reach it." It sounds convincing, and it's almost true. Where's the mistake?

It's in the word "outside". Your front door is closed to the street. But a visitor who is **already in your house** can walk into the kitchen. And you let visitors in all day long: every web page that you open runs code in your browser, and your browser runs on your computer. For your server, a request from the browser comes from inside.

Normally, the browser stops a page from reading other addresses. **DNS rebinding** is a trick around that. A DNS name is like an entry in a phone book: it says which address belongs to `bad-page.com`. The attacker owns this entry and changes it, after you've opened the page, to `127.0.0.1`. The browser still thinks that it talks to `bad-page.com`, but the request arrives at your cinema.

**How can the server notice it?** The browser writes on each such request which page it comes from, in the header `Origin`. The page can't change this. So the server looks at it. FastMCP does that for a server on `127.0.0.1`. I sent a request that claimed to come from a strange page:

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

- **Run on 2026-12-29 and 31** with FastMCP 4.2.12: the server over HTTP, both clients, the wrong header and the strange origin. The answers are real. Some header lines are left out
- **Also run:** closing the input of a stdio server, and `mcp-remote` 0.20.0 in front of my HTTP server, with an old and a new client
- **Claude's connector steps** come from the official MCP docs. I didn't click through them. The `claude mcp add` command was compared with its built-in help
- The explanations, the stories, the 🎤 answers and the interview questions are *added by Claude*

## Sources and further reading

- MCP specification: [stdio](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio), [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) and [Deprecated features](https://modelcontextprotocol.io/specification/2026-07-28/deprecated)
- MCP docs: [Connect to remote servers](https://modelcontextprotocol.io/docs/2026-07-28/develop/connect-remote-servers)
- FastMCP docs: [Running a server](https://gofastmcp.com/docs/deployment/running-server) and [HTTP deployment](https://gofastmcp.com/docs/deployment/http)
