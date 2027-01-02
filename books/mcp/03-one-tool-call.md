# Chapter 3: What happens during one tool call?

*You follow one question through all its messages, learn what each part is for, and see how client and server began a conversation before July 2026 and how they do it now.*

> [!NOTE]
> **How to read this chapter**
> - You need Chapters 1 and 2: host, client and server ([1.2](01-what-is-mcp.md)), and stdin and stdout ([2.1](02-first-server.md))
> - You will hardly ever write such messages yourself. FastMCP does it. But you will read them when something fails, and interviewers like to ask about them
> - All messages here are real. I recorded some of them between real clients and the shop server. For the others I sent the requests by hand, some of them to small test servers. I broke the messages into short lines and left out some fields. The text says where
> - If you only want the most important part, read 3.1, the two pictures in 3.3 and the boxes with a 🎤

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
> - The host gives the result to the model, and the model writes the answer.
> - Two details: before the list, the client may ask `server/discover`, "who are you, and what can you do?". And each request carries the version of MCP in `_meta`.

**The problem.** In Chapter 2 you called `order_status`, and "shipped on 12 May" came back. Between the two, messages went back and forth, and you didn't see them. As long as all is well, you don't need to. But one day an app says `-32602`, or the answer never comes. Then you need to know what a normal conversation looks like.

**An everyday example.** You bring three coats to a dry cleaner. You pin a paper with a number on each of them: 1, 2 and 3. Coat 3 is ready first, then coat 1. That is no problem, because each coat comes back with your number on it. While you wait, a screen in the shop shows: "Coat 2: washed, now drying." You don't have to answer. It is only for your information.

**Now the technical part.** MCP uses **JSON-RPC 2.0**. RPC means "remote procedure call": you call a function that lives in another program. JSON-RPC is a small standard that says how such a call looks in JSON. It is older than MCP and has nothing to do with AI.

**What is the difference between JSON and JSON-RPC?** JSON is a way to write data. JSON-RPC is a set of rules for calling a function in another program, and its messages are written in JSON.

- **JSON:** you choose the fields, for example `{"order_id": "A17"}`
- **JSON-RPC:** the main fields are fixed, such as `method` and `id`, so the other side knows what to do and which answer belongs to which question

**Is JSON-RPC only for the new MCP?** No. Old and new versions of MCP both use it. What changed in July 2026 is how the conversation begins and what each request carries (3.3).

There are only three kinds of messages:

| Kind | How you recognise it | Does somebody answer? |
|---|---|---|
| **Request** | Has a `method` and an `id` | Yes, one answer, unless the client cancels |
| **Response** | Has the same `id`, and a `result` or an `error` | No, it is the answer |
| **Notification** | Has a `method`, but **no** `id` | No, never |

### One question, three pairs of messages

I put a small recorder between FastMCP's client and our server. My small program first asked for the list of tools and then called `order_status`. This is what came through. The yellow notes are not messages. I added them to show where the model comes in when an agent does the same:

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
    Note over C: model answers
```

*The numbers are the ids. Each answer has the number of its question.*

**Do I need all three?**

- **Pair 1, `server/discover`,** is optional. The client can leave it out (3.2)
- **Pair 2, `tools/list`,** gives the tools. Without it, the model doesn't know what it can choose
- **Pair 3, `tools/call`,** does the work. It comes once for each call

Pair 1 comes in section 3.2. Here we look at the other two.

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

There is **no `id`**, so the client must not answer. But then how does the client know which call this belongs to? By the `progressToken`. The client invented this word, `p1`, and sent it with its call, in the `_meta` field. Without such a token in the call, the server must not send progress. So the token also says: "Yes, please tell me how far you are."

### Which number is for what?

You will meet several numbers that look alike. They have nothing to do with each other:

| Number | Who makes it? | What does it connect? |
|---|---|---|
| `id` | The client | A request and its answer |
| progress token | The client | A progress message and its call |
| tool call id, as in a LangChain `ToolMessage` | The model's side | The model's wish and the result that it gets back |
| session id, only in the old way (3.3) | The server | All requests of one session |

If a call is sent a second time, it gets a new `id`. This is also true when the server first needed something from the user.

The tool call id stays in your agent. The MCP server doesn't need it: in the call above, you see only `id`, the name and the inputs.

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

**But in both cases something was missing. So why two kinds?** Ask **what** is missing:

| What went wrong? | The answer | Did your function run? |
|---|---|---|
| The method doesn't exist | `error`, code `-32601` | No |
| A field of MCP is missing, such as `_meta` | `error`, code `-32602` | No |
| An input of **your tool** is missing | `isError: true` | No |
| Your tool failed, for example no database | `isError: true` | Yes |

The model can't repair a field of MCP, because it never sees it. But it chose the inputs of your tool itself, so it can correct them. At the end of 3.4 you find a list with more codes.

> [!NOTE]
> **One exception.** If the tool doesn't exist at all, the specification wants an `error` with `-32602`. FastMCP 4.2.12 answered with `isError: true` and the text `Unknown tool`. So don't build a program that relies on one of the two.

### What if no answer comes at all?

Then the client stops waiting after some time, and it doesn't know whether the work was done. Perhaps the tool hangs, or the network is gone. MCP doesn't say how long is too long. It only says that a client should have a time limit. After that, it tells the server to stop. How it tells the server depends on the way the messages travel (3.4).

What then? That depends on the tool. If the tool only reads, the client can simply call it again. If the tool **changes** something, be careful: perhaps the refund was paid, and only the answer got lost. Chapter 4 shows how to build a tool that you can safely call twice.

### Who may start?

Only the client sends requests, and only the server answers them. A server can't suddenly call the client. If it needs something, it says so in its answer, with `input_required`. This is a rule of the new version. Before July 2026, servers could send requests, too.

**And notifications?** The server may send them, but only as part of a request that is still open. The progress messages belong to your open call, for example.

**How the example fits.** The coat is your request, and the number that you pinned on it is the `id`. The coats come back in any order, and nobody mixes them up. The line on the screen is a notification.

**The limit.** The messages say nothing about whether the model chose well. A perfect `tools/call` for the wrong tool looks exactly like one for the right tool.

## 3.2 How does the client know what a server can do?

> [!IMPORTANT]
> **🎤 "How do client and server agree on versions and features?"**
>
> There is no handshake any more, so no fixed conversation at the start (3.3).
>
> - Each request carries the protocol version and the client's capabilities in a field called `_meta`.
> - If the server doesn't speak this version, it answers with an error that lists versions it supports, and the client tries again.
> - If the client wants to know the server first, it can call `server/discover`. This gives the versions, the capabilities and the server's instructions.

**The problem.** Your client meets a server for the first time.

- Which version of MCP does it speak?
- Does it have tools, or only data to read?
- And the other way round: may the server ask the user a question, or is there no user, because the client is a program that runs at night?

**The client can ask the server for all of this in one request. And in each of its own requests, it says what it can do itself.**

**An everyday example.** You go to a restaurant that you don't know.

- At the door there is a **sign**: "We serve food and drinks. We speak English and Hindi."
- At the table you get the **menu**
- Then you write your **order** on a slip of paper. On each slip you also write: "English, please. You may come to my table and ask me." So any waiter can take your slip, even one who has never seen you

**Now the technical part.** The sign is `server/discover`, the menu is `tools/list`, and the order is `tools/call`. The extra line on each slip is `_meta`.

### What is the difference between `server/discover` and `tools/list`?

`server/discover` asks what the server can do in general. `tools/list` asks for the tools themselves:

| Request | What comes back? | Must the client send it? |
|---|---|---|
| server/discover | Versions, capabilities, instructions. **No tools** | No |
| tools/list | Each tool with its name, description and inputs | Yes, if a model should choose a tool |
| tools/call | The result | Yes, for each call |

**Is `server/discover` a must?** Each server of the new version must offer it. The client doesn't have to call it. I sent `tools/call` as the very first message, without any question before, and the answer came at once.

**Then why do many clients send it?** It is a harmless first question that changes nothing. And from the answer, the client sees at once whether the server is old or new (3.3).

### The server tells about itself: `server/discover`

This is the question. It has no details of its own, only `_meta`:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "server/discover",
  "params": { "_meta": { ... } }
}
```

For the answer, I used a test server that also has instructions:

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

- **`supportedVersions`:** the versions that the client can use for its next requests. My FastMCP server also understands the old way, but that isn't in this list, because an old conversation begins differently (3.3)
- **`capabilities`:** what the server can do in general. If `tools` is there, you can ask for `tools/list`
- **`listChanged`:** "I can tell you when my list of tools changes"
- **`instructions`:** a text for the model on how to use this server well

**A small surprise.** My test server has only tools. Still, the list says `resources` and `prompts`. FastMCP announces all three, even if you have only tools. So a capability means "you may ask me about this", and not "I have some".

**The instructions** are written by you, with `FastMCP("Shop", instructions="...")`. Not each app shows this text to the model. So don't put anything into it that is really necessary. The description of the tool is the safer place.

### The client tells about itself: `_meta`

Now we open the field that I left out. This is `_meta` from the call that LangChain's `MCPAdapter` sent. I shortened the names: the first one is really `io.modelcontextprotocol/protocolVersion`, and the others begin in the same way:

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

This stands in **every** request, again and again. It looks like a waste, but it is short. And it is what makes MCP stateless: whoever gets the request has all they need. Your library writes it, not you and not the model.

**But the server never calls the client. Why does it need this, then?** Because it has to answer, and the right answer depends on who is asking. Say your tool wants to ask: "Cancel the order for 120 euros?"

- **The client can show questions:** the server answers with the question, as `input_required` (3.1)
- **It can't:** the server must not send a question. It can answer with a text instead: "This app can't ask the user. Nothing was cancelled."

It is the same with the version: the server must answer in a form that this client understands.

**So both sides have capabilities.** Don't mix them up:

| Who says it? | Where? | Example |
|---|---|---|
| The server | In the answer to server/discover | "You may ask me for tools" |
| The client | In `_meta`, in each request | "You may ask my user" |

**What if `_meta` is missing?** I sent a call over the network without it, but with the right headers (3.4). The server refused it with `-32602` and said what was missing.

> [!WARNING]
> **`clientInfo` is not a proof.** Each program can write any name there. The specification says that it is for display and for finding errors, and not for security decisions. For "who is this?" you need a login (Chapter 8).

### Does the client ask for the tools again each time?

It doesn't have to. As long as the connection is open, one list is enough. I let LangChain's adapter fetch the tools and then call `order_status` three times over one open connection. In the recording there was one `tools/list` and three `tools/call`.

**But LangChain's default is different.** Over the network, it opens a new connection for each call, and then it also asks for the list again each time. [10.2](10-own-agent.md) shows the numbers and how to avoid it.

But what if the server gets a new tool in the meantime? Then the client works with an old list until it asks again. Two things help:

- **`ttlMs`:** with each list, the server says for how many milliseconds it counts as fresh. In my recording it was `0`: "this list may be old at once". Then the client may fetch it again each time, but it doesn't have to
- **`subscriptions/listen`:** with this request, the client says "tell me when your list changes". It is a special request: it stays open, and notifications come back on it. Claude Code sent it in my recording. But FastMCP doesn't send the notification by itself. If your code adds a tool while the server is running, it must also call `notify_tools_changed()`

[7.5](07-online.md) shows what this means when you change a tool.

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

(This is the inside of `error`.) The error is helpful: it says what would work. A good client takes a version from `supported` that it knows, and sends the request again. If there is no version that both know, they can't work together. Then the client should show the user an error.

**How the example fits.** You can walk past the sign. A program that already knows the name of a tool can even order without the menu. But a model can't choose without it. And because the extra line stands on each slip, it doesn't matter which waiter takes it.

**The limit.** A capability says that something is possible, not that it is good or safe. And the server writes its instructions itself. A bad server can write anything there, and the model may read it. Chapter 9 comes back to this.

## 3.3 How did it work before July 2026?

> [!IMPORTANT]
> **🎤 "What was the handshake, and why did MCP become stateless?"**
>
> - Before July 2026, a conversation had to start with three messages: the client sent `initialize`, the server answered, and the client sent `notifications/initialized`, which means "I'm ready". That was the handshake.
> - Over the network, the server could then give the client a session id and remember it.
> - That is a problem when several copies of a server run behind a load balancer: only one copy knows the session, and the others answer 'session not found'.
> - Now there is no handshake, and each request is complete, so any copy can answer.
> - If I need to remember something, such as a shopping cart, my server gives out its own id, and the client sends it back as a normal argument.

**The problem.** The old way was in use until July 2026, so you will still find it in older tutorials, servers and apps. You will meet it in error messages, in logs and in interviews. So you need to recognise it, and you need to know why it was given up.

**An everyday example.** You call an insurance company. The first person asks for your name, your contract and your problem, and writes all of it on a piece of paper on their own desk. The next day you call again and reach **another** person. "I'm sorry, I don't know anything about this." The paper lies on the first person's desk.

Now you write a letter instead, as in [1.7](01-what-is-mcp.md). Your name, your contract and your problem are in it. So it doesn't matter who opens it.

**Now the technical part.** First you see both ways from the first message to the call. Then we look at the differences.

### Old and new, from the first message to the call

**The old way.** The Inspector still uses it by default, so I could record it with the same server:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 70, "width": 110, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: initialize
    S-->>C: version, capabilities
    C->>S: I am ready
    Note over C,S: handshake done
    C->>S: tools/list
    S-->>C: order_status, ...
    C->>S: tools/call A17
    S-->>C: shipped on 12 May
```

*"I am ready" is `notifications/initialized` in the log. I left out one more pair, in which the Inspector set the level for log messages.*

**The new way.** This is the flow from 3.1:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 70, "width": 110, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant C as Client
    participant S as Server
    opt if the client likes
    C->>S: server/discover
    S-->>C: versions, capabilities
    end
    C->>S: tools/list + _meta
    S-->>C: order_status, ...
    C->>S: tools/call A17 + _meta
    S-->>C: shipped on 12 May
```

So `tools/list` and `tools/call` come in both, in the same order. In these pictures you see two differences: **how it begins**, and **what each request carries**.

### What does the handshake look like?

You will see these messages in logs, so here is one from my test. The client begins:

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {},
    "clientInfo": {
      "name": "my-client",
      "version": "1.0"
    }
  }
}
```

The server answers:

```output
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": {
    "protocolVersion": "2025-11-25",
    "capabilities": {
      "tools": { "listChanged": true },
      ...
    },
    "serverInfo": {
      "name": "Shop",
      "version": "4.2.12"
    }
  }
}
```

And the client says "I'm ready". It is a notification, so nobody answers:

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}
```

Do you see it? It is the same information as in `_meta`: version, name and capabilities. But here the client says it only **once**. The next message, `tools/list`, had no version and no capabilities in it. The server had to remember them.

**And if the versions don't match?** In the old way, the server normally doesn't send an error. It answers with another version that it knows. I asked for `2030-01-01`, and `2025-11-25` came back. If the client doesn't know this version, it should end the connection.

### Is `server/discover` just the handshake with a new name?

No. Both give you versions and capabilities, and that is why they look alike. But they do different jobs:

| | Old: initialize | New: discover |
|---|---|---|
| Must it come first? | Yes | No, it is optional |
| Does the server have to remember it? | Yes | No |
| What does it do? | Opens a conversation | Only gives information |

### The session, and why it is a problem

With stdio, this remembering was easy: one app, one copy of the server, and no id was needed. Over the network, many clients talk to one server.

- So the server could give each client a **session id**, a long random text.
- The client got it together with the answer to `initialize`, so right at the start.
- It travelled in an HTTP **header**. That is a line with extra information that HTTP puts in front of a message, like the lines on an envelope.
- This one was called `Mcp-Session-Id`, and the client sent it back with each request.

**So handshake and session are not the same.** The handshake is the three messages at the start. The session is what the server remembers afterwards.

A server for many users often runs as several copies. A **load balancer** stands in front and gives each request to one of them. I started two copies of an old server and sent the same request, with the session id from copy 1, to each of them:

| Request goes to | Answer |
|---|---|
| Copy 1, which gave out the session id | `shipped on 12 May` |
| Copy 2 | Error 404: `Session not found` |

This is the paper on the first person's desk. There were ways around it. The load balancer can always send a client to the same copy. Or all copies share their notes in a database. Both make things more complicated, and if copy 1 crashes in the first case, its sessions are gone.

Then I did the same with two copies of a new server. No session, and the complete request to each: **both answered `shipped on 12 May`.**

### What exactly changed?

All changes follow from one idea: each request now stands alone.

| | Before | Now |
|---|---|---|
| The start | Always the handshake | No fixed start |
| Version and client's capabilities | Said once, at the start | In each request |
| Session id | Possible over the network | Gone |
| The server needs something from the user | It sent a request to the client | It asks in its answer |

("Before" means the versions up to 2025-11-25. Since June 2025, the version also stood in a header of each later request over the network.)

### May my server still remember things?

Yes. The orders are in a database, and there they stay. "Stateless" only means that MCP doesn't remember for you **who said what before**. If your tools need it, your server gives out its own id. A shopping cart works like this (I wrote this example by hand, [6.5](06-real-server.md) builds the real one):

```text
create_cart()
  -> "C-81"

add_to_cart(cart_id="C-81",
            product="lamp")
  -> "1 lamp in the cart"
```

- The model sees the id in the first result and fills it into the next call, like any other input
- The cart itself is in a database that all copies can reach
- The server must check that this cart belongs to this user

**This is true for stdio as well.** The same process runs the whole time, so it could remember. But the new version forbids it to treat all requests as one conversation. If a call needs something from before, it must name it, for example with the id of the cart.

### Do old and new still work together?

Yes, if at least one of the two sides knows both ways. Such a program is called **dual-era** in the specification: it can live in both times.

| Client speaks | Server speaks | Does it work? |
|---|---|---|
| only old | both | Yes |
| only new | both | Yes |
| both | only old | Yes, the client goes back to the old way |
| only old | only new | **No** |
| only new | only old | **No** |

**What do clients do today?** I recorded the first message of four clients:

| Client | First message |
|---|---|
| FastMCP 4.2.12 | `server/discover`: new |
| LangChain's `MCPAdapter` | `server/discover`: new |
| Claude Code 2.1.358 | `server/discover`: new |
| MCP Inspector 2.21.0 | `initialize`: old, unless you change it |

**And can they also talk to an old server?** I tried it with FastMCP's client and with LangChain's adapter. Both called a tool on an old server without any extra setting. So your LangChain agent can also use the old server of your company.

**How does a client that speaks both notice that a server is old?** It asks `server/discover` first and looks at what comes back. (Over the network, it may also try any other new request.)

- **A normal answer:** the server is new
- **An error that only the new version has:** `-32022`, `-32021` or `-32020`. The server is new, too, but something in the request doesn't fit. With `-32022`, the client takes a version from the list in the error
- **Another error:** the server is probably old, and the client starts again with `initialize`. My old server answered `-32602` over stdio, and `Missing session ID` over the network
- **No answer (stdio):** some old servers say nothing if the handshake is missing. So after a time limit, the client tries `initialize`

Over the network, not every error means "old". 401 means that a login is missing, and 502 comes from a machine in between.

```mermaid
%%{init: {"themeVariables": {"fontSize": "20px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A[Client sends<br/>server/discover] --> B{What comes<br/>back?}
    B -->|normal<br/>answer| C[New server:<br/>go on]
    B -->|error of the<br/>new version| D[New server:<br/>correct it]
    B -->|other error<br/>or nothing| E[Probably old:<br/>initialize]
```

**Your FastMCP 4 server knows both.** You don't have to do anything for that. It looks at how the client begins: with `initialize`, or with a new request.

> [!TIP]
> **How to recognise the old way in a log.** You see `initialize`, `Mcp-Session-Id`, or an error with the word "session".

**An error that you may see:** `Bad Request: Missing session ID`. It means: "I took you for an old client, and you sent no session id." There are three causes:

| Cause | What to do |
|---|---|
| The server is old, and your client is new | Use a client that also speaks the old way |
| The server is new, but the header with the version was missing (3.4) | Let the client send it |
| The client is old, and the session id got lost on the way | Check the machines in between |

The second one happens with FastMCP's normal settings.

**How the example fits.** The paper on the desk is the session. The other person on the phone is the second copy of the server. The letter is the new way.

**The limit.** Sessions are gone for **new** clients. But an old client still begins with the handshake, and then FastMCP gives it a session, by default. So if you run several copies, old clients can still get `Session not found`. FastMCP has a switch against it, `stateless_http=True`: then it gives out no sessions at all.

It has a price: the server can't ask the user of an old client something during a call. [7.4](07-online.md) explains it.

## 3.4 How do the messages travel?

> [!IMPORTANT]
> **🎤 "Which transports does MCP have, and when do you use which?"**
>
> Two standard ones.
>
> - stdio is for a server on the same computer: the app starts it and talks to it through standard input and output. Each app has its own copy.
> - Streamable HTTP is for a server on the network: each message from the client is an HTTP POST to one address, and the answer comes back as JSON or as a stream. Many users can share it, but I need a login and have to run it.
> - The messages are the same in both.
> - The older HTTP+SSE transport with two addresses is deprecated. SSE itself still exists as the format of the stream inside Streamable HTTP.

**The problem.** You know the messages now. But how do they get from one program to the other? **There are two standard ways: stdio for programs on the same computer, and HTTP for the network.** On your laptop there is a direct line. A server in a data centre needs an address, and between you and the server there are other machines:

- **A load balancer** spreads the requests over several copies
- **A firewall** blocks connections that aren't allowed
- **A gateway** is a door that all requests go through. It can count them, check them or refuse them

**An everyday example.** You write a note to a colleague. If the colleague sits next to you, you hand it over. If the colleague works in another town, you put **the same note** into an envelope. On the envelope you write the address, and perhaps "invoice" or "urgent". The post office reads the envelope and never opens it.

**Now the technical part.** The way to carry the messages is the **transport**. The note is the JSON-RPC message, and it doesn't change.

### stdio: hand it over

You know this one from 2.1. The app starts the server. Each message is one line. There is no address, no network and no login. But that doesn't mean "harmless": the server is a program on your computer, and it runs with your rights. So start only servers that you trust (Chapter 9). Progress messages come back in the same way, each one as a line.

### Streamable HTTP: use the post

The server runs by itself and has **one** address, for example `https://shop.example.com/mcp`. Each message from the client is one **HTTP POST**. POST is the kind of web request with which you send something, for example a form on a website. So `tools/list` is one POST, and `tools/call` is the next one.

In FastMCP, the server from 2.1 needs one changed line:

```python
mcp.run(transport="http", port=8000)
```

FastMCP calls it `http`, and it means Streamable HTTP. A client on the same computer now uses the address `http://127.0.0.1:8000/mcp`. (`127.0.0.1` always means "this computer".)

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

The lower part is the message that you know. The lines on top are the headers, and these three are special: the version, the method and the name of the tool. They stand in the message, too: the version in `_meta`, the other two as `method` and `name`.

**Why twice?** For the machines in between. A gateway can read "this is a `tools/call` for `order_status`" from the envelope, without opening the letter. So it can count, limit or block calls to certain tools.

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

(steps 2 and 3 in the same way)

event: message
data: {"jsonrpc":"2.0","id":5,
  "result":...}
```

(I shortened the messages and broke the last line.) Each block is one message, and the message itself stands after `data:`. This format is called **SSE**, "server-sent events". You know it from chat apps: the text of a model often comes in this way, word by word. When the final result is there, the stream ends.

The server decides which form it uses. A client must understand both.

**What does the client do if it doesn't want to wait any longer?** It closes the connection of this one call. The server must understand this as "stop". With stdio there is only one line for all calls, so closing it would end everything. There, the client sends a notification with the id of the call: `notifications/cancelled`.

**What if the stream breaks in the middle?** In the new version, this looks the same as "stop" for the server. So this call is lost, and the server should stop working on it. The client can't pick up the old stream again. It sends a new request with a new id. And here you need the care from 3.1: did the tool already change something?

### Is SSE old or not?

One kind is old, and the other one isn't. The word "SSE" is used for two things:

| | SSE, the format | HTTP+SSE, the old transport |
|---|---|---|
| What is it? | A way to write a stream | A way to connect, with **two** addresses |
| Still in use? | Yes, inside Streamable HTTP | Out of date since March 2025 |
| How do you see it? | text/event-stream | `"sse"` in the code, or an address that ends in `/sse` |

So "SSE is deprecated" means the second one. FastMCP can still do it for old clients. Don't use it for something new.

### Two changes that people mix up

The **transport** changed in 2025, and the **handshake** went away in 2026. These are two different things:

| Since | Over the network | The start |
|---|---|---|
| November 2024 | HTTP+SSE | Handshake |
| March 2025 | **Streamable HTTP**, a session is possible | Handshake |
| July 2026 | Streamable HTTP, no session | **No handshake** |

stdio was there the whole time. So stdio isn't "the old way". The handshake is about **what** is said, and stdio or HTTP is about **how it travels**.

### Which one do I take?

In short: stdio if one app uses its own copy on the same computer, HTTP as soon as several want to share it. This is the comparison:

| | stdio | Streamable HTTP |
|---|---|---|
| Who starts the server? | The app | You, on a computer that is always on |
| How many users? | One copy for each app | Many share it |
| Who is asking? | Whoever sits at the computer | You need a login |
| What does it cost you? | Each user must install it | You must run and protect it |

And these are typical cases. The choice is my advice, not a rule:

- **A tool that works with files on your laptop:** stdio
- **Your first steps and tests:** stdio
- **A server for your whole team, in Claude or VS Code:** HTTP. Then you update it in one place
- **Your LangChain agent runs on a server and needs a tool that only it uses:** both work. With stdio, the tool is a program next to your agent, and you install both together. That is simple. But if you run ten copies of the agent, you also get ten copies of the tool, and a change to the tool means a change to all of them. Then HTTP is better
- **Several agents use the same tool:** HTTP

### The errors in one list

You don't need to learn this. Come back when you see one of them. The HTTP status is the number with which a web server says whether the web request itself worked: 200 means yes, and 400 or 404 means no. With stdio, there is no status.

| What went wrong? | The answer | HTTP status |
|---|---|---|
| Your tool failed, or an input is missing | `isError: true` | **200** |
| A field of MCP is missing | `-32602` | 400 |
| Version unknown (3.2) | `-32022` | 400 |
| A header is missing or doesn't fit the message | `-32020` | 400 |
| The client didn't say that it can do something, for example ask the user | `-32021` | 400 |
| Method doesn't exist | `-32601` | 404 |
| Tool doesn't exist | `Unknown tool` in FastMCP (3.1) | 200 |
| Taken for an old client (3.3) | `Missing session ID` | 400 |
| Old client, session unknown (3.3) | `Session not found` | 404 |

**No answer at all** isn't in the table, because then there is no status. Use a time limit (3.1). A missing login has its own numbers, 401 and 403 (Chapter 8).

**A trap for your monitoring.** Look at the first line: the tool failed, and the status is still `200 OK`. So a list of HTTP errors doesn't show you failed tools. So count `isError` where the message is opened, for example in the log of your server.

**How the example fits.** Handing over the note is stdio. The envelope is HTTP, and the words on it are the headers. The post office is the gateway. It sorts by what stands on the envelope.

**The limit.** With HTTP, everybody who knows the address can knock. The server from this section has no login. On your own computer that is fine for a test. Before other people can reach it, read Chapters 7 and 8.

## What to remember

- **Three kinds of messages:** a request has an `id`, a response has the same `id`, and a notification has none
- **`tools/list` gets the tools, `tools/call` uses one.** The model's part happens between the host and the model, outside MCP
- **Two kinds of errors:** `error` means that the server couldn't handle the request, mostly because the message was bad. `isError: true` means that the tool couldn't do its work or got a wrong input, and the model can read why
- **Each request says its version and the client's capabilities,** in `_meta`
- **`server/discover` describes the server, `tools/list` gives the tools.** Each server of the new version must have `server/discover`, but a client doesn't have to call it
- **The client doesn't need to ask for the tools before each call.** `ttlMs` says how long the list is fresh, and with `subscriptions/listen` the server can tell the client about changes
- **The old way had a handshake:** `initialize`, the answer, "I'm ready". Over the network there could also be a session. With several copies of a server, only one knew it
- **The transport and the handshake are two different things.** Streamable HTTP came in 2025, and the handshake went away in 2026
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
- `isError: true`: the message was fine, but the tool failed or got a wrong input. So a forgotten input belongs here
- The second one has a text for the model, so that it can try again in a better way

</details>

<details class="qa"><summary>What is the difference between server/discover and tools/list?</summary>

- `server/discover` describes the server: versions, capabilities, instructions. It gives no tools, and the client can leave it out
- `tools/list` gives the tools with their descriptions and inputs. The model needs them to choose

</details>

<details class="qa"><summary>Is server/discover the new name for initialize?</summary>

- No. `initialize` was a must, it opened a conversation, and the server had to remember it
- `server/discover` is optional, and the server remembers nothing from it
- Version and capabilities of the client now stand in each request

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

<details class="qa"><summary>When do you take stdio, and when Streamable HTTP?</summary>

- stdio: one person, one computer, for example a tool for local files. The app starts the server, and no login is needed
- Streamable HTTP: several people or several agents use the same server. Then you need a login and have to run it
- The messages are the same in both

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
- **Also tested:** a server of the old package `mcp` 1.30.0, with LangChain's adapter over stdio and HTTP, and with FastMCP's client over HTTP
- **Tested again on 2 January 2027:** the handshake, the unknown version in the old way, and the status numbers in the list of errors, except `-32021`, which is from the specification
- **Not tested:** how other apps than these four begin, and MCP in a real company network with gateways
- **From the specification and not from a test:** the table about old and new programs. Three of its rows I also saw in my tests: the FastMCP server answered old and new clients, and an old server refused a new request
- **My advice, not a rule:** which transport to take, and not to rely on the instructions

**Sources**

- MCP: [messages and `_meta`](https://modelcontextprotocol.io/specification/2026-07-28/basic/index) · [message patterns](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns) · [versions](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning) · [server/discover](https://modelcontextprotocol.io/specification/2026-07-28/server/discover) · [progress](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/progress) · [cancelling and time limits](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/cancellation) · [subscriptions](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/subscriptions) · [caching](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching) · [tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- MCP transports: [stdio](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio) · [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)
- MCP: [what changed in July 2026](https://modelcontextprotocol.io/specification/2026-07-28/changelog) · [deprecated features](https://modelcontextprotocol.io/specification/2026-07-28/deprecated) · [the old handshake](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle) · [what changed in March 2025](https://modelcontextprotocol.io/specification/2025-03-26/changelog)
- Inspector: [old and new protocol](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/protocol-eras)
- FastMCP: [running a server](https://gofastmcp.com/docs/deployment/running-server) · [HTTP](https://gofastmcp.com/docs/deployment/http) · [tools, and telling clients about changes](https://gofastmcp.com/docs/servers/tools)
