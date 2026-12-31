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

For four chapters I've said "the app asks the server" and "the server answers". Today we open the envelope and read the letter.

When you wrote `client.call_tool("check_showtimes", {"movie_title": "Dune"})`, FastMCP made this text out of it and sent it to the server:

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

It's plain JSON. You could type it by hand, and for this chapter I did. Let's read it from top to bottom.

**`jsonrpc: "2.0"`** names the format. **JSON-RPC** is older than MCP. RPC means "remote procedure call": calling a function that runs somewhere else. MCP didn't invent its own format, it took one that existed.

**`method`** says what the client wants. `tools/call` means "call a tool". You've already met others: `tools/list`, `resources/read`, `prompts/get`.

**`params`** are the details of this wish: which tool, with which values.

**And `id: 3`?** To see why it's there, stand at the popcorn counter on a busy evening. You order and get number 3. Others order after you. Number 5 only wants water and is served first. Then somebody calls "number 3!", and you know that this popcorn is yours. Orders may be finished in any order, and nobody mixes them up.

It's the same here. An app can send several requests without waiting. The `id` tells it which answer belongs to which question. And here is the answer that the server from Chapter 2 gave:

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

The same number 3. Then the `result`, with `content` for the model, `structuredContent` for programs, and `isError` (Chapter 4). `resultType: "complete"` says "I'm finished". It sounds unnecessary, but in Chapter 7 you'll meet a server that answers "I'm **not** finished, I need something from you".

If something is wrong with the request itself, there's an `error` field instead of `result`. That's the protocol error from 4.4.

**There is a third kind of message:** a **notification**. It has no `id`. Can you guess why? Because nobody waits for an answer. "40% done" is such a message: the server says it, and nothing comes back.

So you now know the whole language of MCP: **requests, answers and notifications**. Everything else in this chapter is about which ones are sent, and when.

## 5.2 "What can you do?"

> [!IMPORTANT]
> **🎤 "How does a client find out what a server can do?"**
>
> *"It can call `server/discover`. The server answers with its versions and its capabilities, so whether it offers tools, resources or prompts. Then the client asks for the lists, for example with `tools/list`. It gets each tool with its name, description and input schema, and the app gives them to the model."*

Your app has never seen this server before. It knows only the address. How does it get from there to a working call?

It has to ask two questions, and it's worth keeping them apart. The first is general: **who are you, and what kind of things do you offer?** The second is exact: **which tools do you have?**

**The first question is `server/discover`.** Our cinema answers:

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

*Shortened to the important part.*

Look at `capabilities`. That's the official word for what a side can do. This server says: "I can offer tools, resources and prompts." There's no list yet, only the headings, like the signs above the departments in a shop. `listChanged: true` is a small promise: "I can tell you when a list changes" (5.8).

Why is that useful? A server without prompts simply leaves the line out, and then the app doesn't even ask for them. The client has abilities too, for example "I can show my user a question", and it tells the server about them. When both sides say what they can do and then use only what both know, that's called **capability negotiation**.

*The list of versions shows only the new way. FastMCP also understands old clients, but they use the old greeting (5.5).*

**The second question is `tools/list`.** The answer holds each tool with name, description and input schema. You saw it in 2.2.

**Now put everything together.** Here is one question from start to end, this time with the real names of the messages:

| Step | Who → whom | Message |
|---|---|---|
| 1 | App → server | `server/discover`: who are you, what can you do? |
| 2 | App → server | `tools/list`: which tools do you have? |
| 3 | App → model | The user's question, plus the list of tools |
| 4 | Model → app | "I'd like `check_showtimes` with Dune" |
| 5 | App → server | `tools/call` |
| 6 | App → model | The result. The model writes the answer |

**Which of these steps aren't MCP?** Steps 3, 4 and 6. They happen between the app and the model, and each model provider has its own format for them. MCP is only what happens between the app and the server. That's why the same server works with Claude and with ChatGPT.

**Must the client call `server/discover` first?** No. It may also call a tool right away. How can that work, if the two have never met? The next section answers it.

## 5.3 Stateless: every request brings everything along

> [!IMPORTANT]
> **🎤 "MCP is stateless. What does that mean?"**
>
> *"The server doesn't have to remember the client between two requests. Each request brings its protocol version, the client's abilities and, if there is a login, its login token. So any copy of the server can answer any request, which makes it easy to run several copies."*

This is the most important idea in the chapter, so let's take our time. And let's not start with the definition, but with a problem.

It's Friday evening, and one copy of your cinema server isn't enough. So you start two, **copy A** and **copy B**. In front of them stands a **load balancer**, a program that gives each request to the copy that has time.

Before the version of July 2026, a client and a server began with a greeting. An online server then often kept a **session**: a note in its memory, "this client speaks this version and can do this". I started the same server twice, greeted copy A in the old way, and then called `check_showtimes` on both:

```output
copy A: 200 7:00 PM, 9:30 PM
copy B: 404 Session not found
```

What happened? The session was only in the memory of **copy A**. Copy B had never heard of this client, so it refused. And now think of the users: they don't know that there are two copies. They see an error that comes and goes, depending on where the load balancer sends them. That's one of the hardest mistakes to find.

**The problem isn't the second copy. The problem is that the server has to remember something.**

Compare two doctor's offices. In the first, only the person at desk 1 knows you. If desk 1 is closed, nobody can help you. In the second, you bring your **full patient card** every time. It's a bit more to carry, but any of the ten desks can help you, and it doesn't matter where you were last time.

The first office is **stateful**: it keeps your state, what it knows about you, in its head. The second is **stateless**.

Since version `2026-07-28`, MCP works like the second office. There's no greeting and no session. The client puts the information into **every** request, in a part called `_meta`. This is the call from 5.1 again, now complete:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "check_showtimes",
    "arguments": {"movie_title": "Dune"},
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {"name": "tiny", "version": "1"},
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

**Three fields are on the patient card:**

- **`protocolVersion`** (required): the server reads the message by the rules of this version, or refuses it (5.6)
- **`clientCapabilities`** (required): what the app can do, for example show the user a question (7.4). `{}` means "nothing extra"
- **`clientInfo`** (recommended): the app's name, for the server's log

The long beginning, `io.modelcontextprotocol/`, only makes sure that nobody else uses the same name by accident.

**Where is the login?** Not in `_meta`. Online, the token travels in the HTTP header `Authorization`, also with every request (Chapter 8).

Now the same test in the new way, without any greeting:

```output
copy A: 200 7:00 PM, 9:30 PM
copy B: 200 7:00 PM, 9:30 PM
```

Copy B **still** doesn't know this client. But it doesn't have to, because everything it needs is in the request. And what if I leave the card at home, so that `_meta` is missing?

```output
copy B: 400 params._meta must be an
object carrying the required
'io.modelcontextprotocol/protocolVersion' and
'io.modelcontextprotocol/clientCapabilities' envelope keys
```

The server refuses. It has no memory to look into, so it insists on the card.

**So how does the picture match the technical words?** The patient card is `_meta`. The ten desks are the copies of your server. The person who sends you to a free desk is the load balancer. And "only desk 1 knows you" was the old session.

**What does it cost?** Three things to remember:

- **Each request is a little bigger,** because the same information travels every time
- **"Stateless" is about the protocol, not about your app.** You can still build a shopping cart, but it needs another place. That's the next section
- **Old clients still need a session.** How to run several copies for them, too: 10.7

> [!WARNING]
> **The name in `clientInfo` proves nothing.** Every client can write what it wants there. It's fine for your log, but not for deciding rights.

## 5.4 Remember something anyway: the cloakroom ticket

> [!IMPORTANT]
> **🎤 "If MCP is stateless, how do you build a shopping cart?"**
>
> *"The server saves the cart in its own database and returns an ID. The model sends this ID with each next call. So the protocol stays stateless, but my application can remember. And I check on every call that this cart belongs to this user."*

After 5.3, a good student raises a hand: "If the server forgets me after every request, how can I put two movies into one cart?"

A fair question. The guest says "one ticket for Dune", and a minute later "and one for Inside Out". Those are two requests. The second one has to find the cart of the first one, and there's no session any more in which it could lie.

The theatre has solved this for a hundred years, at the cloakroom. You hand in your coat and get a ticket with the number 27. The person at the desk doesn't remember your face, and doesn't have to. Maybe somebody else is there when you come back. The coat hangs safely in the back, and **the number is enough** to find it.

For our server that means: the cart hangs in the database, and the caller gets a number. So we need two tools. One hands out the ticket:

```python
import uuid

from fastmcp import FastMCP
from fastmcp.exceptions import ToolError

mcp = FastMCP("Cinema")
CARTS = {}


@mcp.tool
def create_cart() -> str:
    """Create an empty cart.

    Use the returned cart_id in the next calls.
    """
    cart_id = str(uuid.uuid4())
    CARTS[cart_id] = []
    return cart_id
```

And the other takes the ticket and finds the cart:

```python
@mcp.tool
def add_ticket(cart_id: str, movie_title: str) -> list[str]:
    """Add one ticket to a cart."""
    if cart_id not in CARTS:
        raise ToolError("This cart doesn't exist or has expired. "
                        "Create a new one.")
    CARTS[cart_id].append(movie_title)
    return CARTS[cart_id]
```

`cart_id` is a completely normal input. And who remembers it between the calls? **The model does.** It got the ID as a result, so it's in the conversation, and the docstring says what to do with it.

```python
cart_id = (await client.call_tool("create_cart")).data
for movie in ("Dune", "Inside Out"):
    ticket = {"cart_id": cart_id, "movie_title": movie}
    result = await client.call_tool("add_ticket", ticket)
print(result.data)
```

```output
['Dune', 'Inside Out']
```

Two separate requests, one cart. Do you see the trick? The state didn't disappear. It moved from the **protocol**, where nobody could see it, into the **application**, where it's an ordinary value with a name.

**Now think like a thief for a moment.** Whoever has the number gets the coat. From that follow two rules:

1. **Nobody may guess it.** `uuid.uuid4()` makes a long random ID. With 1, 2, 3 anybody could open another cart
2. **A found ticket must not open everything.** With a login, check on each call: does this cart belong to this user?

In real life `CARTS` is a database. Here it lives in memory, and a restart empties it. And with two copies of the server, each copy would have its own `CARTS`, which is exactly the mistake from 5.3 again.

## 5.5 The old way and the new way

> [!IMPORTANT]
> **🎤 "What changed in MCP with the version of July 2026?"**
>
> *"The biggest change: it became stateless. Before, client and server first did a handshake with `initialize`, and online servers often kept a session with a session ID. Both are gone. Every request now stands alone. Servers can still support both ways, so old clients keep working."*

Why should you learn the old way, if it's old? Because most of what you'll read about MCP was written before July 2026: blog posts, courses, and interview questions too. And many servers still speak it. If you know only the new way, a word like `initialize` will confuse you.

**The old way began like a phone call.** Before you could say what you wanted, you had to greet each other. This greeting is called a **handshake**, and it had three steps:

1. **Client → server, `initialize`:** "Hello, I speak `2025-11-25`, and I can do this"
2. **Server → client, the answer:** "Good, we use `2025-11-25`, and I can do this"
3. **Client → server, `notifications/initialized`:** "I'm ready"

Only then came `tools/list` and `tools/call`, and everything that was agreed at the start was valid until somebody hung up. In interviews you may hear the word **lifecycle** for this: greeting, work, end.

**The new way works more like letters.** Each letter names the sender and everything that's needed to understand it. Nothing has to be open between two letters.

Side by side:

| | Until `2025-11-25` | Since `2026-07-28` |
|---|---|---|
| Start | Greeting: `initialize`, then "I'm ready" | No greeting |
| Version and abilities | Agreed once at the start | In every request, in `_meta` |
| Session ID online | Possible (`Mcp-Session-Id`) | Gone |
| Question to the user in the middle | The server sends its own request | The server answers "I need more", and the client asks again |
| Remember something | Often in the session | With an ID, as in 5.4 |

If you look closely, all five rows say the same thing: **what used to be remembered now travels with the message.**

**One server can do both ways.** Here are steps 1 and 2 with our server from Chapter 2. I sent the old greeting:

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

The server noticed the old greeting and answered in the old way. You didn't have to write anything for that.

**What do you change in old code?** Look for data that is kept "for this connection", such as a logged-in user or a cart. Move it to a database and give it an ID.

> [!TIP]
> **First read done.** You can explain a tool call message by message, and why MCP is stateless. Go on to Chapter 6: the same server on your computer and online.

## 5.6 Versions and extensions

*Later reading.*

> [!IMPORTANT]
> **🎤 "What if the client and the server speak different versions?"**
>
> *"The client writes its version into each request. If the server doesn't know it, it answers with an error and a list of its versions. The client then picks one that both know, or tells the user."*

A standard that never changes becomes useless, and a standard that changes breaks things. So the two sides need a way to find out whether they understand each other.

The field `protocolVersion` in `_meta` does that. I sent our server a version from the future:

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

It's a polite "no": the answer names what the server **does** support, so the client can choose and try again.

**That works between two new sides. But what if one side only knows the old way, with the greeting?** Then they can't even read each other's first message. "Both" in this table means: this side knows the old and the new way.

| Client | Old server | Both | New server |
|---|---|---|---|
| **Old** | Old way | Old way | **Fails** |
| **Both** | Old way | New way | New way |
| **New** | **Fails** | New way | New way |

You don't have to learn nine boxes. **Remember only this:** it works if both sides share one way. So for some time, it's best when a server knows both. FastMCP does that by itself.

A client that knows both tries the new way first. If the server doesn't understand it, the client starts with the old greeting.

**Extensions** are the other way for a standard to grow. They are optional parts next to the core, and nobody has to support them. Both sides must say in their capabilities that they know one, otherwise it isn't used. Official examples: **MCP Apps** (a small screen in the chat, Chapter 10) and **Tasks** (long jobs, Chapter 7).

## 5.7 What is on its way out

*Later reading.*

> [!IMPORTANT]
> **🎤 "What is sampling in MCP?"**
>
> *"With sampling, a server could ask the client's model to write something. Then the server needed no model key of its own. It has been deprecated since July 2026, so for new servers I would call a model provider directly."*

"Deprecated" means: it still works, but it will be removed, so don't start anything new with it. Interviewers like this list, because it shows whether you've read anything recent.

**Sampling** deserves a closer look, because the idea is clever. Suppose that your server should summarise a long review. For that it needs a model, and so a key, and somebody has to pay. With sampling, the server said to the app: "You have a model. Please let it write this for me." The direction turned around: the **server** asked the **client**.

It's still a good idea on paper, but hardly any server used it. The official advice is now simpler: if your server needs a model, call a model provider yourself.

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

The app asked for the list of tools in the morning. At noon you add `cancel_booking` to the running server. The app still has the morning's list. How does it notice?

It has two possibilities, the same two that you have with news. You can look at the website from time to time, or you can subscribe.

1. **It asks again** from time to time with `tools/list`. Simple, but sometimes late, and often for nothing
2. **It subscribes.** It sends `subscriptions/listen` and says what interests it, for example `toolsListChanged`. This connection stays open, and the server reports changes there: `notifications/tools/list_changed`

The message only says "something changed", not what. So in both cases the app **loads the list again**. That may look clumsy, but it's safe: there's only one way to get the list, and it's always complete.

> [!WARNING]
> **A changed description can be an attack.** A server may look harmless when you approve it, and change its tools later. Chapter 9 explains this.

## 5.9 How long is a list valid?

*Later reading.*

Stay with the same question from the other side. If the app loaded the list before every single question, that would be a waste, because the list hardly ever changes. If it kept the list forever, it would be wrong one day. Who knows how long is right? The **server** does. So it adds two hints to the answer, like the date on a carton of milk:

| Field | Meaning | Example |
|---|---|---|
| `ttlMs` | How long it's fresh, in milliseconds | `60000` = one minute. `0` = ask again each time |
| `cacheScope` | Who may share the saved copy | `private` = only this user. `public` = everybody |

TTL means "time to live". Our cinema says `ttlMs: 0` and `private`. That's the careful setting.

**Why does the second field exist?** Because sometimes a station in the middle, such as a gateway, keeps the copy, and many users pass there.

> [!CAUTION]
> **Never say `public` when the list depends on the user.** Otherwise Priya could see the manager's tools.

## 5.10 The full message list

*Later reading.*

This section is for looking things up. You've met nearly all of these messages by now, and notice how regular the names are: first the kind of thing, then what you do with it.

| Message | Purpose |
|---|---|
| `server/discover` | Versions and abilities |
| `tools/list`, `tools/call` | List tools, call one |
| `resources/list`, `resources/templates/list`, `resources/read` | List and read resources |
| `prompts/list`, `prompts/get` | List prompts, fill one in |
| `completion/complete` | Suggestions while typing |
| `subscriptions/listen` | Hear about changes |

**Error codes that you'll meet.** They stand in the `error` field, so all of them are protocol errors (4.4):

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
- **The test in 5.3** ran on 2026-12-31 and used two copies of the server from Chapter 2, with an old and a new client
- **The table in 5.6** comes from the specification. With FastMCP, I ran an old client, a new client and one that knows both against a server that knows both. All three worked
- **The changes and the features on their way out** were compared with the changelog and the list of deprecated features of the version 2026-07-28
- **The percentages** come from a text search in 361 public servers from the Registry (28 December 2026) and are estimates
- The explanations, the stories, the 🎤 answers and the interview questions are *added by Claude*

## Sources and further reading

- MCP docs: [Architecture](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture), [Versioning](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning), [Changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog), [Deprecated features](https://modelcontextprotocol.io/specification/2026-07-28/deprecated), [Subscriptions](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/subscriptions), [Caching](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching) and the [Schema Reference](https://modelcontextprotocol.io/specification/2026-07-28/schema)
