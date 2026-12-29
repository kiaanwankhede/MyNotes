# Chapter 5: Behind the scenes

**In this chapter:** you look over the shoulder of the app and the server, and read the messages they really send. After that, words like "JSON-RPC" and "stateless" are easy to explain.

> [!NOTE]
> **How to read this chapter**
> - **First read: 5.1 to 5.5.** Interviewers like these questions, and it's not much
> - **Later: 5.6 to 5.10.** Versions, old features, and where to look things up
> - **You don't write any of this yourself.** FastMCP does it for you. You need it to explain MCP, and to find mistakes

## 5.1 The messages: JSON-RPC

> [!IMPORTANT]
> **🎤 "How do an MCP client and server talk?"**
>
> *"With JSON-RPC messages. A request has a number, a method and parameters. The answer carries the same number, so the client knows which question it belongs to. It's the same format whether the server runs locally or online."*

**Picture this.** You order at a counter and get number 3. When your popcorn is ready, somebody calls "number 3". Orders may be ready in any order, and nobody mixes them up.

**The client asks:**

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "check_showtimes",
    "arguments": {"movie_title": "Dune"}
  }
}
```

**The server from Chapter 2 answers:**

```output
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [{"type": "text", "text": "7:00 PM, 9:30 PM"}],
    "isError": false,
    "resultType": "complete",
    "structuredContent": {"result": "7:00 PM, 9:30 PM"}
  }
}
```

*Shortened: both messages also have a part called `_meta`. It comes in 5.3.*

**Read it piece by piece:**

| Part | Meaning |
|---|---|
| `id: 3` | The number of the question, and the same in the answer |
| `method` | What the client wants: `tools/call` = "call a tool" |
| `params` | The details: which tool, with which values |
| `result` | The answer. If something is wrong with the request itself, there is an `error` instead |
| `content` and `structuredContent` | Text for the model, data for programs (Chapter 4) |

**There is a third kind of message:** a **notification**. It has no `id`, because nobody waits for an answer. Example: "40% done".

## 5.2 "What can you do?"

> [!IMPORTANT]
> **🎤 "How does a client find out what a server can do?"**
>
> *"It can call `server/discover`. The server answers with its versions and its capabilities, so whether it offers tools, resources or prompts. Then the client asks for the lists, for example with `tools/list`. It gets each tool with its name, description and input schema, and the app gives them to the model."*

**From question to answer, for one request:**

| Step | Who → whom | Message |
|---|---|---|
| 1 | App → server | `server/discover`: who are you, what can you do? |
| 2 | App → server | `tools/list`: which tools do you have? |
| 3 | App → model | The user's question, plus the list of tools |
| 4 | Model → app | "I'd like `check_showtimes` with Dune" |
| 5 | App → server | `tools/call` |
| 6 | App → model | The result. The model writes the answer |

**Look at steps 3 and 4.** They aren't MCP. MCP is only what happens between the app and the server. **The model never talks to your server directly.**

**The answer to `server/discover`:**

```output
{
  "supportedVersions": ["2026-07-28"],
  "capabilities": {
    "tools": {"listChanged": true},
    "resources": {"subscribe": true, "listChanged": true},
    "prompts": {"listChanged": true}
  },
  "resultType": "complete"
}
```

*Shortened to the important part.* The list of versions shows only the new way. FastMCP also understands old clients, but they use the old greeting (5.5).

**`capabilities`** is the official word for what a server can do. When both sides tell each other what they can do, that's called **capability negotiation**. This one can offer tools, resources and prompts. `listChanged: true` means "I can tell you when the list changes".

**Must the client call `server/discover` first?** No. It may also call a tool right away.

## 5.3 Stateless: every request brings everything along

> [!IMPORTANT]
> **🎤 "MCP is stateless. What does that mean?"**
>
> *"The server doesn't have to remember the client between two requests. Each request brings its protocol version, the client's abilities and, if there is a login, its login token. So any copy of the server can answer any request, which makes it easy to run several copies."*

**Picture this.** At one doctor's, everybody knows you, but only at that desk. At another, you bring your full card every time, and any of ten desks can help you. MCP works like the second one.

**That's what `_meta` is for.** It travels with every request:

```json
"_meta": {
  "io.modelcontextprotocol/protocolVersion": "2026-07-28",
  "io.modelcontextprotocol/clientInfo": {"name": "tiny", "version": "1"},
  "io.modelcontextprotocol/clientCapabilities": {}
}
```

| Part | It says |
|---|---|
| `protocolVersion` | "I speak this version" |
| `clientInfo` | "This is my name" |
| `clientCapabilities` | "I can do this", for example show a question to the user |

> [!WARNING]
> **The name in `clientInfo` proves nothing.** Every client can write what it wants there. It's fine for your log, but not for deciding rights.

## 5.4 Remember something anyway: the cloakroom ticket

> [!IMPORTANT]
> **🎤 "If MCP is stateless, how do you build a shopping cart?"**
>
> *"The server saves the cart in its own database and returns an ID. The model sends this ID with each next call. So the protocol stays stateless, but my application can remember. And I check on every call that this cart belongs to this user."*

**Picture this.** You hand in your coat and get number 27. The person at the desk doesn't have to remember your face. The number is enough.

```python
import uuid

from fastmcp import FastMCP
from fastmcp.exceptions import ToolError

mcp = FastMCP("Cinema")
CARTS = {}


@mcp.tool
def create_cart() -> str:
    """Create an empty cart. Use the returned cart_id in the next calls."""
    cart_id = str(uuid.uuid4())
    CARTS[cart_id] = []
    return cart_id


@mcp.tool
def add_ticket(cart_id: str, movie_title: str) -> list[str]:
    """Add one ticket to a cart."""
    if cart_id not in CARTS:
        raise ToolError("This cart doesn't exist or has expired. Create a new one.")
    CARTS[cart_id].append(movie_title)
    return CARTS[cart_id]
```

```python
cart_id = (await client.call_tool("create_cart")).data
await client.call_tool("add_ticket", {"cart_id": cart_id, "movie_title": "Dune"})
result = await client.call_tool("add_ticket", {"cart_id": cart_id, "movie_title": "Inside Out"})
print(result.data)
```

```output
['Dune', 'Inside Out']
```

**Two rules for the ticket:**

1. **Nobody may guess it.** `uuid.uuid4()` makes a long random ID. With 1, 2, 3 anybody could open another cart
2. **A found ticket must not open everything.** With a login, check on each call: does this cart belong to this user?

In real life `CARTS` is a database. Here it lives in memory, and a restart empties it.

## 5.5 The old way and the new way

> [!IMPORTANT]
> **🎤 "What changed in MCP with the version of July 2026?"**
>
> *"The biggest change: it became stateless. Before, client and server first did a handshake with `initialize`, and online servers often kept a session with a session ID. Both are gone. Every request now stands alone. Servers can still support both ways, so old clients keep working."*

You'll still meet the old way in blog posts, older servers and interview questions. So know both:

| | Until `2025-11-25` | Since `2026-07-28` |
|---|---|---|
| Start | Greeting: `initialize`, then "I'm ready" | No greeting |
| Version and abilities | Agreed once at the start | In every request, in `_meta` |
| Session ID online | Possible (`Mcp-Session-Id`) | Gone |
| Question to the user in the middle | The server sends its own request | The server answers "I need more", and the client asks again |
| Remember something | Often in the session | With an ID, as in 5.4 |

**The old greeting (handshake) had three steps:**

1. **Client → server, `initialize`:** "Hello, I speak `2025-11-25`, and I can do this"
2. **Server → client, the answer:** "Good, we use `2025-11-25`, and I can do this"
3. **Client → server, `notifications/initialized`:** "I'm ready"

Only then came `tools/list` and `tools/call`. In interviews you may hear the word **lifecycle** for this: greeting, work, end.

**The same server can do both ways.** Here are steps 1 and 2 with our server from Chapter 2:

```json
{"jsonrpc": "2.0", "id": 1, "method": "initialize",
 "params": {"protocolVersion": "2025-11-25", "capabilities": {},
            "clientInfo": {"name": "tiny", "version": "1"}}}
```

```output
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2025-11-25",
    "serverInfo": {"name": "Cinema", "version": "4.2.12"}
  }
}
```

*Shortened: the list of abilities is left out.*

**What do you change in old code?** Look for data that is kept "for this connection", such as a logged-in user or a cart. Move it to a database and give it an ID.

> [!TIP]
> **First read done.** You can explain a tool call message by message, and why MCP is stateless. Go on to Chapter 6: the same server on your computer and online.

## 5.6 Versions and extensions

*Later reading.*

> [!IMPORTANT]
> **🎤 "What if the client and the server speak different versions?"**
>
> *"The client writes its version into each request. If the server doesn't know it, it answers with an error and a list of its versions. The client then picks one that both know, or tells the user."*

A version is simply a date, such as `2026-07-28`. This is what our server says to a version from the future:

```output
{
  "error": {
    "code": -32022,
    "message": "Unsupported protocol version",
    "data": {
      "supported": ["2026-07-28"],
      "requested": "2030-01-01"
    }
  }
}
```

**And if one side only knows the old way, with the greeting?**

"Both" means: this side knows the old and the new way.

| Client | Old server | Both | New server |
|---|---|---|---|
| **Old** | Old way | Old way | **Fails** |
| **Both** | Old way | New way | New way |
| **New** | **Fails** | New way | New way |

**Remember only this:** it works if both sides share one way. So for some time, it's best when a server knows both. FastMCP does that by itself.

A client that knows both tries the new way first. If the server doesn't understand it, the client starts with the old greeting.

**Extensions** are optional parts next to the core. Both sides must say that they know one, otherwise it isn't used. Official examples: **MCP Apps** (a small screen in the chat, Chapter 10) and **Tasks** (long jobs, Chapter 7).

## 5.7 What is on its way out

*Later reading.*

> [!IMPORTANT]
> **🎤 "What is sampling in MCP?"**
>
> *"With sampling, a server could ask the client's model to write something. Then the server needed no model key of its own. It has been deprecated since July 2026, so for new servers I would call a model provider directly."*

These parts still work, but don't start anything new with them:

| Name | What it was | Use now |
|---|---|---|
| **Sampling** | The server borrows the app's model | Call a model provider directly |
| **Roots** | The app tells the server which folders matter | A normal input, or the server's settings |
| **Logging** | The server sends log lines to the app | Write to `stderr` locally, or use OpenTelemetry |
| **HTTP+SSE** | The old way for online servers | Streamable HTTP (Chapter 6) |
| **Dynamic Client Registration** | An app registers itself at a login | A newer way (Chapter 8) |

**What is SSE?** Server-Sent Events: the server keeps one HTTP answer open and sends one message after another, like a live ticker. Only the old **transport** that was built on it is on its way out. The technique itself stays (6.6).

The parts in the table may be removed in a version from **July 2027** on. HTTP+SSE could already have gone since September 2026.

**In a sample of 361 public servers,** only 3% used sampling and 1% used roots. You need them for the interview, hardly for work.

## 5.8 "My tools have changed"

*Later reading.*

A server can get new tools while it runs. How does the app notice?

1. **It asks again** from time to time with `tools/list`
2. **It subscribes.** It sends `subscriptions/listen` and says what interests it, for example `toolsListChanged`. This connection stays open, and the server reports changes there: `notifications/tools/list_changed`
3. **Then it loads the list again.** The message only says "something changed", not what

> [!WARNING]
> **A changed description can be an attack.** A server may look harmless when you approve it, and change its tools later. Chapter 9 explains this.

## 5.9 How long is a list valid?

*Later reading.*

Loading the list before every question would be a waste. So the server adds two hints to the answer:

| Field | Meaning | Example |
|---|---|---|
| `ttlMs` | How long it's fresh, in milliseconds | `60000` = one minute. `0` = ask again each time |
| `cacheScope` | Who may share the saved copy | `private` = only this user. `public` = everybody |

Our cinema says `ttlMs: 0` and `private`. That's the careful setting.

> [!CAUTION]
> **Never say `public` when the list depends on the user.** Otherwise Priya could see the manager's tools.

## 5.10 The full message list

*Later reading.*

| Message | Purpose |
|---|---|
| `server/discover` | Versions and abilities |
| `tools/list`, `tools/call` | List tools, call one |
| `resources/list`, `resources/templates/list`, `resources/read` | List and read resources |
| `prompts/list`, `prompts/get` | List prompts, fill one in |
| `completion/complete` | Suggestions while typing |
| `subscriptions/listen` | Hear about changes |

**Error codes that you'll meet:**

| Code | Meaning |
|---|---|
| `-32601` | This method doesn't exist |
| `-32602` | Something in the message is wrong or missing, for example the tool's name |
| `-32020` | The HTTP headers don't match the message |
| `-32021` | The client lacks an ability that is needed |
| `-32022` | Version not supported |

**Careful, this isn't `-32602`:** somebody wants 20 seats, but only 8 are allowed. The message is fine, only the value is wrong. So the model gets a **tool error** (4.4), reads it and can try again with 8.

You don't have to learn the codes by heart. The specification has a page called "Schema Reference" with every field.

## 5.11 Interview corner

**What interviewers listen for:** you can walk through one tool call, and you know that the app sits between the model and the server.

### 🟢 Basic

<details class="qa"><summary>1. Walk me through a tool call from start to end.</summary>

- The app asks the server for its tools, and gives them to the model together with the question. The model asks for a tool. The app calls the server, gives the result to the model, and the model answers
- *Stronger answer:* I point out where the app can stop and ask the user: between the model's wish and the call

</details>

<details class="qa"><summary>2. Why does each request have an ID?</summary>

- To match the answer to the question. Several requests can run at the same time
- *Stronger answer:* notifications have none, because nobody expects an answer

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. Is MCP stateful or stateless?</summary>

- Stateless since the version 2026-07-28. Before, there was a handshake, and online servers could keep a session
- *Stronger answer:* the protocol is stateless, but the application may still store things. It gives out an ID and checks it on each call

</details>

<details class="qa"><summary>4. How do JSON-RPC and REST differ?</summary>

- REST has many addresses, and the address says what you want. JSON-RPC sends messages to one place, and the `method` inside says what you want
- *Stronger answer:* that's why the same messages work both through a local program and over HTTP

</details>

<details class="qa"><summary>5. An old client meets a server that only speaks the new version. What happens?</summary>

- It fails. The client sends `initialize`, and the server doesn't know this message
- *Stronger answer:* so I let the server support both ways for a while, look in the logs who still uses the old one, and then switch it off

</details>

### 🔴 Senior

<details class="qa"><summary>6. You must move an old server with sessions to the new version. What do you do?</summary>

- Find everything that is kept per session. Move it to a database, and return IDs from the tools
- *Stronger answer:* support both versions for a while, measure which clients still use the old one, and replace server requests in the middle of a call by the "I need more" answer (Chapter 7)

</details>

## Recap

- **JSON-RPC:** a request with a number, an answer with the same number. Notifications have no number
- **`server/discover`, `tools/list`, `tools/call`** are the three most important messages
- **The app sits in the middle.** The model never talks to the server directly
- **Stateless:** every request brings version and abilities along
- **To remember something,** give out an ID that nobody can guess, and check who owns it
- **Gone since July 2026:** the greeting and the session. **On the way out:** sampling, roots, logging

## Practice

1. Explain the six steps of a tool call aloud, without looking
2. Start the Inspector (Chapter 2), call a tool, and look at the messages. Find `id`, `method` and `result`
3. Send `method: "tools/fly"` in your mind. Which error code comes back?
4. Add `remove_ticket` to the cart. Which three cases do you handle?
5. Say in one sentence each: sampling, roots, handshake

## How this chapter was checked

- **Run on 2026-12-29:** I sent these messages by hand to the server from Chapter 2, with the new version, the old version and an unknown version. The answers are real, and shortened where it says so
- **The table in 5.6** comes from the specification. With FastMCP, I ran an old client, a new client and one that knows both against a server that knows both. All three worked
- **The changes and the features on their way out** were compared with the changelog and the list of deprecated features of the version 2026-07-28
- **The percentages** come from a text search in 361 public servers from the Registry (28 December 2026) and are estimates
- The stories, the 🎤 answers and the interview questions are *added by Claude*

## Sources and further reading

- MCP docs: [Architecture](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture), [Versioning](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning), [Changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog), [Deprecated features](https://modelcontextprotocol.io/specification/2026-07-28/deprecated), [Subscriptions](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/subscriptions), [Caching](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching) and the [Schema Reference](https://modelcontextprotocol.io/specification/2026-07-28/schema)
