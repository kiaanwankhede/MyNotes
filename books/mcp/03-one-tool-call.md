# Chapter 3: What happens during one tool call?

*You follow one question through all its messages, learn what each part is for, and see why MCP threw away its old way of talking in July 2026.*

> [!NOTE]
> **How to read this chapter**
> - You need Chapters 1 and 2: host, client and server ([1.2](01-what-is-mcp.md)), and stdin and stdout ([2.1](02-first-server.md))
> - You will hardly ever write such messages yourself. FastMCP does it. But you will read them when something fails, and interviewers like to ask about them
> - All messages here are real. I recorded some of them between real clients and the shop server. For the others I sent the requests by hand, some of them to small test servers. I broke the messages into short lines and left out some fields. The text says where
> - If you only want the most important part, read 3.1 and the boxes with a 🎤

## 3.1 Which messages go back and forth?

> [!IMPORTANT]
> **🎤 "What happens on the wire when an agent calls an MCP tool?"**
>
> The messages are JSON-RPC, a simple standard for calling functions with JSON.
>
> - The client gets the list of tools with `tools/list`.
> - The host gives this list to the model.
> - When the model wants a tool, the client sends `tools/call` with the name and the arguments.
> - The server answers with a result that has the same id as the request.
> - The model itself never sends a message to the server.

**The problem.** In Chapter 2 you called `order_status`, and "shipped on 12 May" came back. Between the two, messages went back and forth, and you didn't see them. As long as all is well, you don't need to. But one day an app says `-32602`, or the answer never comes. Then you need to know what a normal conversation looks like.

**An everyday example.** You bring three coats to a dry cleaner. You pin a paper with a number on each of them: 1, 2 and 3. Coat 3 is ready first, then coat 1. That is no problem, because each coat comes back with your number on it. While you wait, a screen in the shop shows: "Coat 2: washed, now drying." You don't have to answer. It is only for your information.

**Now the technical part.** MCP uses **JSON-RPC 2.0**. RPC means "remote procedure call": you call a function that lives in another program. JSON-RPC is a small standard that says how such a call looks in JSON. It is older than MCP and has nothing to do with AI.

**What is the difference between JSON and JSON-RPC?** JSON is a way to write data. JSON-RPC is a set of rules for calling a function in another program, and its messages are written in JSON.

- **JSON:** you choose the fields, for example `{"order_id": "A17"}`
- **JSON-RPC:** the main fields are fixed, such as `method` and `id`, so the other side knows what to do and which answer belongs to which question

Think of a letter: JSON is the language, and JSON-RPC is the order form.

There are only three kinds of messages:

| Kind | How you recognise it | Does somebody answer? |
|---|---|---|
| **Request** | Has a `method` and an `id` | Yes, one answer, unless the client cancels |
| **Response** | Has the same `id`, and a `result` or an `error` | No, it is the answer |
| **Notification** | Has a `method`, but **no** `id` | No, never |

### One question, three pairs of messages

I put a small recorder between FastMCP's client and our server. My small program first asked for the list of tools and then called `order_status`. This is what came through. The yellow note in the middle is not a message. I added it to show where the model comes in when an agent does the same:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 70, "width": 110, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: 1 server/discover
    S-->>C: 1 who I am, what I can do
    C->>S: 2 tools/list
    S-->>C: 2 order_status, ...
    Note over C: model picks a tool
    C->>S: 3 tools/call A17
    S-->>C: 3 shipped on 12 May
```

*The numbers are the ids. Each answer has the number of its question.*

The first pair belongs to section 3.2. Here we look at the other two.

**Pair 2: the list of tools.** The client asks:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list",
  "params": { "_meta": { ... } }
}
```

- **`jsonrpc`** is always `"2.0"`. It is the version of JSON-RPC, not of MCP
- **`id`** is the number on the coat. The client chooses it
- **`method`** says what the client wants
- **`params`** has the details. `_meta` holds technical data. We open it in 3.2

The server answers:

```output
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "name": "order_status",
        "description":
        "Find the status of one order.",
        "inputSchema": {
          "type": "object",
          "properties": {
            "order_id": {
              "type": "string"
            }
          },
          "required": ["order_id"]
        }
      }
    ],
    "resultType": "complete"
  }
}
```

(I left out the output schema, the title and some technical fields.) Do you recognise it? It is your function from 2.1: its name, its docstring and its input. `inputSchema` is a **JSON Schema**, a standard way to describe what JSON must look like. LangChain describes the inputs of your `@tool` in the same way.

**What happens now is not MCP.** The host gives this list to the model, together with the user's question. The model answers: "call `order_status` with A17". This part goes between the host and the company that runs the model. The MCP server doesn't see it.

**Pair 3: the call.**

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "order_status",
    "arguments": { "order_id": "A17" },
    "_meta": { ... }
  }
}
```

The answer (it also had a `_meta`, which I left out):

```output
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "shipped on 12 May"
      }
    ],
    "structuredContent": {
      "result": "shipped on 12 May"
    },
    "isError": false,
    "resultType": "complete"
  }
}
```

- **`content`** is the answer as a list of parts. Here it is one text. It could also be a picture
- **`structuredContent`** is the same answer as data for programs. You saw it in the Inspector
- **`isError`** says whether the tool failed
- **`resultType`** is new since July 2026. `complete` means "this is the final answer". The other standard value is `input_required`: "I need something from you first", for example a yes from the user. Then the client asks the user and sends the call again, with the user's answer in it. Chapter 5 shows it

### What is the `id` for?

It shows which answer belongs to which request. A client doesn't have to wait. It can send the next request before the first answer is there. So answers can come back in another order. I sent two calls to a test server at once: number 7 to a slow tool, number 8 to a fast one. These are the ids and texts of the answers, in the order in which they came:

```output
"id": 8   "text": "fast is ready"
"id": 7   "text": "slow is ready"
```

Without the ids, the client couldn't tell which answer belongs to which question. For the same reason, a client must never use the same id for two open requests.

### What is a notification?

A message that gets no answer. For example, a tool that runs for a long time can say in between how far it is. I gave a test server a tool with three steps. Before the final result, this came three times, with `step 1`, `step 2` and `step 3`:

```output
{
  "jsonrpc": "2.0",
  "method": "notifications/progress",
  "params": {
    "progressToken": "p1",
    "progress": 1.0,
    "total": 3.0,
    "message": "step 1"
  }
}
```

There is **no `id`**, so the client must not answer. But then how does the client know which call this belongs to? By the `progressToken`. The client invented this word, `p1`, and sent it with its call. Without such a token in the call, the server must not send progress.

### Two ways to say "that went wrong"

**1. The request itself is bad.** I called a method that doesn't exist, `tools/cook`:

```output
{
  "jsonrpc": "2.0",
  "id": 4,
  "error": {
    "code": -32601,
    "message": "Method not found",
    "data": "tools/cook"
  }
}
```

There is an `error` and no `result`. Programs read the code, people read the message.

**2. The request is fine, but the tool can't do its work.** For example, the order database is down. Then there **is** a `result`, but with `"isError": true` and a text that explains the problem. This text is meant for the **model**, so that it can try something else. Chapter 4 shows how to write such texts.

**And if the model forgets an input?** This belongs to the **second** kind. I called `order_status` without `order_id`:

```output
"content": [
  {
    "type": "text",
    "text": "1 validation error for
      call[order_status]
      order_id
        Missing required argument ..."
  }
],
"isError": true
```

(This is a part of the `result`. I shortened the text and broke it into lines.) Your function didn't run. But the model can read what was missing and call the tool again, this time with the order number.

**An easy way to remember it:** `error` is for the program. `isError` is for the model.

These are the codes that you will most likely see in an `error`:

- **`-32601`:** the server doesn't know this method
- **`-32602`:** the message itself is not right. For example, `_meta` or the name of the tool is missing
- **`-32022`:** the server doesn't speak this version of MCP (3.2)
- **`-32021`:** the call needs something that the client didn't announce, for example that it can ask the user (3.2)
- **`-32020`:** only over the network. The header and the message don't match (3.4)

> [!NOTE]
> **A small difference.** If the tool doesn't exist at all, the specification wants the first kind, an `error` with `-32602`. FastMCP 4.2.12 answered with the second kind, `isError: true` and the text `Unknown tool`. So don't build a program that relies on one of the two.

### What if no answer comes at all?

Then the client stops waiting after some time, and it doesn't know whether the work was done. Perhaps the tool hangs, or the network is gone. MCP doesn't say how long is too long. It only says that a client should have a time limit. After that, it tells the server to stop. How it tells the server depends on the way the messages travel (3.4).

What then? That depends on the tool. If the tool only reads, the client can simply call it again. If the tool **changes** something, be careful: perhaps the refund was paid, and only the answer got lost. Chapter 4 shows how to build a tool that you can safely call twice.

### Who may start?

Only the client sends requests, and only the server answers them. A server can't suddenly call the client. If it needs something, it says so in its answer, with `input_required`. This is a rule of the new version. Before July 2026, servers could send requests, too.

**How the example fits.** The coat is your request, and the number that you pinned on it is the `id`. The coats come back in any order, and nobody mixes them up. The line on the screen is a notification.

**The limit.** The messages say nothing about whether the model chose well. A perfect `tools/call` for the wrong tool looks exactly like one for the right tool.

## 3.2 How does the client know what a server can do?

> [!IMPORTANT]
> **🎤 "How do client and server agree on versions and features?"**
>
> There is no handshake any more.
>
> - Each request carries the protocol version and the client's capabilities in a field called `_meta`.
> - If the server doesn't speak this version, it answers with an error that lists versions it supports, and the client tries again.
> - If the client wants to know the server first, it can call `server/discover`. This gives the versions, the capabilities and the server's instructions.

**The problem.** Your client meets a server for the first time.

- Which version of MCP does it speak?
- Does it have tools, or only data to read?
- And the other way round: may the server ask the user a question, or is there no user, because the client is a program that runs at night?

**The client can ask the server for all of this in one request. And in each of its own requests, it says what it can do itself.**

**An everyday example.** You write to a hotel that you don't know. "Do you have parking? Are dogs allowed? Which languages do you speak?" The hotel sends one page with everything. And in each letter that you write, you add: "Please answer in English. I have no fax." So whoever opens the letter in the hotel can answer it, even if that person has never heard of you.

**Now the technical part.** There are two directions.

### The server tells about itself: `server/discover`

Message 1 in the recording was this question. It says nothing but "who are you?", plus `_meta`. For the answer here I used a test server that also has instructions:

```output
{
  "supportedVersions": ["2026-07-28"],
  "capabilities": {
    "tools": { "listChanged": true },
    "resources": {
      "subscribe": true,
      "listChanged": true
    },
    "prompts": { "listChanged": true }
  },
  "instructions": "Use order_status
    when a customer asks where an
    order is."
}
```

(This is the inside of `result`. I left out some technical fields, and in `capabilities` the entries `logging` and `extensions`. I broke the last text into three lines.)

- **`supportedVersions`:** the versions that the client can use for its next requests. FastMCP lists only the new one here. It also speaks older ones, but a client can't just switch to them. They need another start (3.3)
- **`capabilities`:** what the server can do in general. If `tools` is there, you can ask for `tools/list`
- **`listChanged`:** "I can tell you when my list of tools changes"
- **`instructions`:** a text for the model on how to use this server well

**A small surprise.** My test server has only tools. Still, the list says `resources` and `prompts`. FastMCP announces all three, even if you have only tools. So a capability means "you may ask me about this", and not "I have some".

**Where do the instructions come from?** You write them when you create the server:

```python
mcp = FastMCP(
    "Shop",
    instructions=(
        "Use order_status when a "
        "customer asks where "
        "an order is."),
)
```

Not each app shows this text to the model. So don't put anything into it that is really necessary. The description of the tool is the safer place.

**Is `server/discover` a must?** Each server of the new version must offer it. The client doesn't have to call it. I sent `tools/call` as the very first message, without any question before, and the answer came at once.

### What is the difference between `server/discover` and `tools/list`?

`server/discover` asks what the server can do in general. `tools/list` asks for the tools themselves. Think of a restaurant:

- **`server/discover` is the sign at the door:** "We serve food, we speak English." You get the versions, the capabilities and the instructions, but **no tools**
- **`tools/list` is the menu.** You get each tool with its name, its description and its inputs
- **`tools/call` is your order.** You get the result

Two things follow from this:

- **You can skip the sign.** `server/discover` is optional for the client
- **The model needs the menu.** Without the list, it doesn't know which tools it can pick

### Does the client ask for the tools again each time?

No. I let LangChain's adapter fetch the tools and then call `order_status` three times. In the recording there was one `tools/list` and three `tools/call`. The program had its list and kept using it.

But what if the server gets a new tool in the meantime? Then the client works with an old list until it asks again. Two things help:

- **`ttlMs`:** with each list, the server says for how many milliseconds it counts as fresh. After that, the client should fetch it again **the next time it needs the list**. In my recording it was `0`: "I promise nothing"
- **`subscriptions/listen`:** with this request, the client says "tell me when your list of tools changes". The request stays open, and the server can send a notification when something changes. Claude Code sent this request in my recording. But FastMCP doesn't send the notification by itself. When your code adds a tool while the server is running, it must also call `notify_tools_changed()`

### The client tells about itself: `_meta`

Now we open the field that I left out. This is `_meta` from the call that LangChain's `MCPAdapter` sent. The `…` stands for `io.modelcontextprotocol`:

```output
"_meta": {
  "…/protocolVersion": "2026-07-28",
  "…/clientInfo": {
    "name": "fastmcp",
    "version": "4.2.12"
  },
  "…/clientCapabilities": {
    "elicitation": {
      "form": {}, "url": {}
    }
  }
}
```

(I left out one field for logging.)

- **`protocolVersion`** must be there. The version for **this one** request
- **`clientInfo`** should be there. Here it says `fastmcp`, because LangChain's adapter is built on FastMCP
- **`clientCapabilities`** must be there, even if it is empty. **Elicitation** means "you may ask my user something". Without this word, the server must not try it

This stands in **every** request, again and again. It looks like a waste. But this is what makes MCP stateless: whoever gets the request has all they need.

**What if it is missing?** I sent a call over the network without `_meta`, but with the right headers (3.4). The server refused it with `-32602` and said what was missing.

> [!WARNING]
> **`clientInfo` is not a proof.** Each program can write any name there. The specification says that it is for display and for finding errors, and not for security decisions. For "who is this?" you need a login (Chapter 8).

### What if the versions don't match?

Then the server refuses the request and says which versions it knows. I asked for a version that doesn't exist, `2030-01-01`:

```output
{
  "code": -32022,
  "message":
    "Unsupported protocol version",
  "data": {
    "supported": ["2026-07-28"],
    "requested": "2030-01-01"
  }
}
```

(This is the inside of `error`.) The error is helpful: it says what would work. A good client takes a version from `supported` that it knows, and sends the request again.

**How the example fits.** `server/discover` is the page from the hotel. `_meta` is the line "Please answer in English. I have no fax", which stands in each of your letters.

**The limit.** A capability says that something is possible, not that it is good or safe. And the server writes its instructions itself. A bad server can write anything there, and the model may read it. Chapter 9 comes back to this.

## 3.3 How did it work before July 2026?

> [!IMPORTANT]
> **🎤 "Why did MCP become stateless?"**
>
> - Before, a client had to start with `initialize`, and over the network the server could then give it a session id. After that, the server remembered the client.
> - That is a problem when several copies of a server run behind a load balancer: only one copy knows the session, and the others answer 'session not found'.
> - Now each request is complete, so any copy can answer.
> - If I need to remember something, such as a shopping cart, my server gives out its own id, and the client sends it back as a normal argument.

**The problem.** The old way was in use until July 2026, so you will still find it in older tutorials, servers and apps. You will meet it in error messages, in logs and in interviews. So you need to recognise it, and you need to know why it was given up.

**An everyday example.** You call an insurance company. The first person asks for your name, your contract and your problem, and writes all of it on a piece of paper on their own desk. The next day you call again and reach **another** person.

"I'm sorry, I don't know anything about this." The paper lies on the first person's desk.

If you say everything you need in each call, it doesn't matter who picks up the phone.

**Now the technical part.**

### The old way: the handshake

The Inspector still uses the old way by default. So I could record it with the same server:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 70, "width": 110, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: initialize
    S-->>C: version, capabilities
    C->>S: notifications/initialized
    Note over C,S: now the work can start
    C->>S: tools/list
    S-->>C: order_status, ...
```

*Three messages before the first real question. I left out one more pair, in which the Inspector set the level for log messages.*

1. **`initialize`:** the client says its version, its name and what it can do. Once, at the beginning
2. **The answer:** the server does the same
3. **`notifications/initialized`:** the client says "I'm ready". It is a notification, so nobody answers

After this, `tools/list` had **no `_meta`** at all in my recording. The server had to remember what it heard in step 1.

### The session, and why it is a problem

With stdio, this remembering was easy: one app, one copy of the server. Over the network, many clients talk to one server.

- So the server could give each client a **session id**, a long random text.
- It travelled in an HTTP **header**. That is a line with extra information that HTTP puts in front of a message, like the lines on an envelope.
- This one was called `Mcp-Session-Id`, and the client sent it back with each request.

A server for many users often runs as several copies. A **load balancer** stands in front and gives each request to one of them. I started two copies of an old server and sent the same request, with the session id from copy 1, to each of them:

| Request goes to | Answer |
|---|---|
| Copy 1, which gave out the session id | `shipped on 12 May` |
| Copy 2 | Error 404: `Session not found` |

This is the paper on the first person's desk. There were ways around it. The load balancer can always send a client to the same copy. Or all copies share their notes in a database. Both make things more complicated, and if copy 1 crashes in the first case, its sessions are gone.

Then I did the same with two copies of a new server. No session, and the complete request to each: **both answered `shipped on 12 May`.**

### What exactly changed?

First the two ways next to each other, step by step:

| # | Old way | New way |
|---|---|---|
| 1 | Client: `initialize` | Client: `server/discover`, if it likes |
| 2 | Server: version, what it can do | Server: versions, what it can do |
| 3 | Client: "I'm ready" | Not needed |
| 4 | `tools/list` | `tools/list` |
| 5 | `tools/call` | `tools/call` |

Steps 1 to 3 of the old way are the handshake, and the client can't skip them. From step 4 on, the order is the same. Only the content differs: in the new way, each request also carries `_meta`.

In detail, there are five things. They all follow from one idea: each request now stands alone.

- **The start.** Before: always `initialize`. Now: no fixed start, and `server/discover` if the client likes
- **What the client can do.** Before: said once, in `initialize`. Now: in each request
- **The version.** Before: agreed at the start. Since the version of June 2025, it also stood in a header of each later request over the network. Now: in each request, always
- **The session id.** Before: possible over the network. Now: gone
- **The server needs something from the user.** Before: it sent its own request to the client. Now: it answers with `input_required`

("Before" means the versions up to 2025-11-25.)

**"Stateless" doesn't mean that your server may not remember anything.** The orders are in a database, and there they stay. It only means that MCP doesn't remember for you **who said what before**. This is true for stdio as well: the same process runs the whole time, but the server must not treat it as one conversation.

If your tools need it, for example for a shopping cart, the server creates an id for the cart and returns it. The model sees this id and fills it into the next call, like any other input. The cart itself is in a database that all copies can reach. And the server must check that this cart belongs to this user. Chapter 6 builds this.

### Do old and new still work together?

Yes, if at least one of the two sides knows both ways. Such a program is called **dual-era** in the specification: it can live in both times.

| Client speaks | Server speaks | Does it work? |
|---|---|---|
| only old | both | Yes |
| only new | both | Yes |
| both | only old | Yes, the client goes back to the old way |
| only old | only new | **No** |
| only new | only old | **No** |

How does a client that speaks both notice that a server is old? It tries the new way first and looks at what comes back:

- **A normal answer:** the server speaks the new way
- **An error from the new version, such as `-32022`:** the server also speaks the new way, only with another version number. The client takes a version from the list in the error
- **Any other error, or nothing at all:** the server is old. The client starts again with `initialize`

```mermaid
%%{init: {"themeVariables": {"fontSize": "20px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A[Client sends a<br/>new request] --> B{What comes<br/>back?}
    B -->|normal<br/>answer| C[Go on in the<br/>new way]
    B -->|-32022| D[Take a version<br/>from the list]
    B -->|other error<br/>or nothing| E[Old server:<br/>initialize]
```

This is why the three new clients in the next table begin with `server/discover`, although they don't have to. It is a harmless first question.

**Your FastMCP 4 server knows both.** You don't have to do anything for that. It looks at how the client begins: with `initialize`, or with a new request. With stdio it sees this in `_meta`. Over the network, it looks at the header `MCP-Protocol-Version`: if it names the new version, the request is handled in the new way (3.4).

And the clients? Three of the four in my recordings begin in the new way. This is what they sent first:

| Client | First message |
|---|---|
| FastMCP 4.2.12 | `server/discover`: new |
| LangChain's `MCPAdapter` | `server/discover`: new |
| Claude Code 2.1.358 | `server/discover`: new |
| MCP Inspector 2.21.0 | `initialize`: old, unless you change it |

> [!TIP]
> **How to recognise the old way in a log.** You see `initialize`, `Mcp-Session-Id`, or an error with the word "session".

**One error with two causes.** My new request to the old server got the answer `Bad Request: Missing session ID`. A new FastMCP server with its normal settings gave me the same text when I sent a new request without the header `MCP-Protocol-Version`. It then took me for an old client. So if you read this error, check first whether the client sends this header. If it does, the server is probably old.

**How the example fits.** The paper on the desk is the session. The other person on the phone is the second copy of the server. "Say everything you need in each call" is the new way.

**The limit.** A new server can still give sessions to old clients, and FastMCP does this by default. So if you run several copies, old clients can still get `Session not found`. FastMCP has a switch against it, `stateless_http=True`: then it gives out no sessions at all. Chapter 7 explains it.

## 3.4 How do the messages travel?

> [!IMPORTANT]
> **🎤 "Which transports does MCP have, and when do you use which?"**
>
> Two standard ones.
>
> - stdio is for a server on the same computer: the app starts it and talks to it through standard input and output.
> - Streamable HTTP is for a server on the network: each message from the client is an HTTP POST to one address, and the answer comes back as JSON or as a stream.
> - The messages are the same in both.
> - The older HTTP+SSE transport with two addresses is deprecated. SSE itself still exists as the format of the stream inside Streamable HTTP.

**The problem.** You know the messages now. But how do they get from one program to the other? **There are two standard ways: stdio for programs on the same computer, and HTTP for the network.** On your laptop there is a direct line. A server in a data centre needs an address, and between you and the server there are other machines: load balancers, firewalls, gateways.

**An everyday example.** You write a note to a colleague. If the colleague sits next to you, you hand it over. If the colleague works in another town, you put **the same note** into an envelope. On the envelope you write the address, and perhaps "invoice" or "urgent". The post office reads the envelope and never opens it.

**Now the technical part.** The way to carry the messages is the **transport**. The note is the JSON-RPC message, and it doesn't change.

### stdio: hand it over

You know this one from 2.1. The app starts the server. Each message is one line. There is no address, no network and no login.

### Streamable HTTP: use the post

The server runs by itself and has **one** address, for example `https://shop.example.com/mcp`. Each message from the client is one **HTTP POST**.

In FastMCP, the server from 2.1 needs one changed line:

```python
mcp.run(transport="http", port=8000)
```

This is the call for A17 again, now over HTTP. I left out the ordinary HTTP headers, such as `Host` and `Content-Type`:

```http
POST /mcp HTTP/1.1
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: order_status

{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": { ... }
}
```

The lower part is the message that you know. The lines on top are the headers, and these three are special: the version, the method and the name of the tool. They stand in the message, too. **Why twice?** For the machines in between. A gateway can read "this is a `tools/call` for `order_status`" from the envelope, without opening the letter. So it can count, limit or block calls to certain tools.

**What if the envelope lies?** Then the server must refuse the request. Somebody could write a harmless tool on the envelope and a dangerous one into the letter. So the server must compare them. I wrote `cancel_order` into the header and `order_status` into the message:

```output
HTTP/1.1 400 Bad Request

"code": -32020
"message": "mcp-name header does not
  match the request body's 'name'
  parameter"
```

(Only the important part of the `error`.)

### Two forms of the answer

**1. One piece of JSON.** This is the normal case for a quick tool:

```output
HTTP/1.1 200 OK
content-type: application/json

{"jsonrpc":"2.0","id":3,"result":...}
```

**2. A stream.** If the tool sends progress in between, one piece is not enough. Then the server keeps the answer open and sends one message after the other. The tool with three steps answered like this:

```output
HTTP/1.1 200 OK
content-type: text/event-stream

event: message
data: {... "message":"step 1"}

event: message
data: {... "message":"step 2"}

event: message
data: {... "message":"step 3"}

event: message
data: {"jsonrpc":"2.0","id":5,
  "result":...}
```

(I shortened the messages and broke the last line.) This format is called **SSE**, "server-sent events". You know it from chat apps: the text of a model often comes in this way, word by word. When the final result is there, the stream ends.

The server decides which form it uses. A client must understand both.

**What does the client do if it doesn't want to wait any longer?** It closes the connection of this one call. The server must understand this as "stop". With stdio there is only one line for all calls, so closing it would end everything. There, the client sends a notification with the id of the call: `notifications/cancelled`.

**What if the stream breaks in the middle?** Then this call is lost, and the server should stop working on it. The client can't pick up the old stream again. It sends a new request with a new id. And here you need the care from 3.1: did the tool already change something?

**A trap for your monitoring.** I let the tool fail with "order database is down". The answer was a `result` with `isError: true`, and the HTTP status was `200 OK`. So a list of HTTP errors doesn't show you failed tools. The `error` answers are different: a wrong version or a wrong header came back with `400`, and an unknown method with `404`.

### Is SSE old or not?

One kind is old, and the other one isn't. This confuses many people, because the word "SSE" is used for two things:

- **SSE, the format:** current. Streamable HTTP uses it for streams, as you just saw
- **HTTP+SSE, the old transport** from 2024: out of date. It needed **two** addresses. The client opened a stream at the first address and kept it open. The server used this stream to tell it the second address. The client then sent its messages to the second one, and the answers came back over the stream

So "SSE is deprecated" means the second one. It has been out of date since March 2025, when Streamable HTTP came. If a tutorial tells you to use `transport="sse"` or shows an address that ends in `/sse`, it means the old transport. FastMCP can still do it for old clients. Don't use it for something new.

### Which one do I take?

In short: stdio for one person on one computer, HTTP as soon as others want to use it. This is the comparison:

| | stdio | Streamable HTTP |
|---|---|---|
| Where is the server? | On the same computer | Anywhere |
| Who starts it? | The app | You, on a server |
| How many users? | One copy for each app | Many |
| Who is asking? | Whoever sits at the computer | You need a login |
| Client stops a call | Sends a notification | Closes the connection of this call |

**My advice:** for a tool that works with files on your own computer, and for the first steps, take stdio. As soon as a second person wants to use it, think about HTTP.

**How the example fits.** Handing over the note is stdio. The envelope is HTTP, and the words on it are the headers. The post office is the gateway. It sorts by what stands on the envelope.

**The limit.** With HTTP, everybody who knows the address can knock. The server from this section has no login. On your own computer that is fine for a test. Before other people can reach it, read Chapters 7 and 8.

## What to remember

- **Three kinds of messages:** a request has an `id`, a response has the same `id`, and a notification has none
- **`tools/list` gets the tools, `tools/call` uses one.** The model's part happens between the host and the model, outside MCP
- **Two kinds of errors:** `error` means that the server couldn't handle the request, mostly because the message was bad. `isError: true` means that the tool couldn't do its work or got a wrong input, and the model can read why
- **Each request says its version and the client's capabilities,** in `_meta`
- **`server/discover` describes the server.** Each server of the new version must have it, but a client doesn't have to call it
- **The client doesn't need to ask for the tools before each call.** `ttlMs` says how long the list is fresh, and with `subscriptions/listen` the server can tell the client about changes
- **The old way had a handshake and sessions.** With several copies of a server, only one knew the session
- **stdio for the same computer, Streamable HTTP for the network.** The messages are the same
- **HTTP+SSE is the old transport.** SSE as the format of a stream is still in use

## Check yourself

Try to answer aloud before you open an answer.

<details class="qa"><summary>A message has a method but no id. What is it, and what does the receiver send back?</summary>

- It is a notification
- The receiver sends nothing back
- An example is `notifications/progress`: a tool says how far it is

</details>

<details class="qa"><summary>Two answers come back in the wrong order. Is that an error?</summary>

- No. The client matches them by the `id`
- A fast tool can be ready before a slow one

</details>

<details class="qa"><summary>What is the difference between an error and a result with isError true?</summary>

- `error`: the server couldn't handle the request, for example because it doesn't know the method
- `isError: true`: the message was fine, but the tool failed or got a wrong input
- The second one has a text for the model, so that it can try again in a better way

</details>

<details class="qa"><summary>The model calls a tool and forgets a required input. Which kind of error is it?</summary>

- A result with `isError: true`
- The function doesn't run, but the model reads what is missing and can call the tool again

</details>

<details class="qa"><summary>There is no handshake any more. How does the server know which version the client speaks?</summary>

- Each request says it, in `_meta`
- If the server doesn't know this version, it answers with `-32022` and lists versions that would work
- The client can also ask first with `server/discover`

</details>

<details class="qa"><summary>Your old server runs in three copies, and users sometimes get "Session not found". Why only sometimes?</summary>

- The session is known only to the copy that created it
- The load balancer sends some requests to another copy
- In the new version there is no session in the protocol, so any copy can answer

</details>

<details class="qa"><summary>If MCP is stateless, how can a shopping cart work?</summary>

- The server creates an id for the cart and returns it as a result
- The model fills this id into the next call, as a normal input, and the client sends it
- The cart itself is in a database that all copies can reach

</details>

<details class="qa"><summary>A colleague says: "SSE is deprecated, so MCP can't stream any more." What do you answer?</summary>

- The old transport HTTP+SSE with two addresses is out of date
- Streamable HTTP can still answer with a stream, and this stream has the SSE format

</details>

<details class="qa"><summary>Why does the tool's name stand in an HTTP header, although it is in the message already?</summary>

- So that gateways and load balancers can read it without opening the message
- The server must check that both are the same. If not, it answers with `-32020`

</details>

## How this chapter was checked

- **Written on 31 December 2026** from the pages below, which I opened, and from my own tests. It is for protocol version `2026-07-28`
- **Messages.** I recorded the conversations on Linux between the shop server and FastMCP 4.2.12, LangChain 1.7.1, Claude Code 2.1.358 and the Inspector 2.21.0. For the HTTP examples, the errors, the progress messages and the two calls at once, I sent the requests by hand
- **The test with the sessions:** two copies of a server with the old official package, `mcp` 1.30.0. No load balancer was running. I sent the requests to each copy myself
- **Tested during the review:** the old transport HTTP+SSE with its two addresses, cancelling a call with stdio and over HTTP, `stateless_http=True` with two copies, and `notify_tools_changed()`. All of them did what the text says
- **Not tested:** how other apps than these four begin, and MCP in a real company network with gateways
- **From the specification and not from a test:** the table about old and new programs. Three of its rows I also saw in my tests: the FastMCP server answered old and new clients, and an old server refused a new request
- **My advice, not a rule:** which transport to take, and not to rely on the instructions

**Sources**

- MCP: [messages and `_meta`](https://modelcontextprotocol.io/specification/2026-07-28/basic/index) · [message patterns](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns) · [versions](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning) · [server/discover](https://modelcontextprotocol.io/specification/2026-07-28/server/discover) · [progress](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/progress) · [cancelling and time limits](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/cancellation) · [subscriptions](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/subscriptions) · [caching](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching) · [tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- MCP transports: [stdio](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio) · [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)
- MCP: [what changed in July 2026](https://modelcontextprotocol.io/specification/2026-07-28/changelog) · [deprecated features](https://modelcontextprotocol.io/specification/2026-07-28/deprecated)
- Inspector: [old and new protocol](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/protocol-eras)
- FastMCP: [running a server](https://gofastmcp.com/docs/deployment/running-server) · [HTTP](https://gofastmcp.com/docs/deployment/http) · [tools, and telling clients about changes](https://gofastmcp.com/docs/servers/tools)
