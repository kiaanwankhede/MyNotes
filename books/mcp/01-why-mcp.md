# Chapter 1: Why MCP?

**The project of this book:** CineBot's cinema opens up. Until now, only CineBot itself could look up showtimes and book seats. At the end of this book, Claude, ChatGPT or any other AI app can do it too, through **your** MCP server.

> [!NOTE]
> **How to read this chapter**
> - **First read: 1.1 to 1.6.** No code yet, only the idea. You write your first server in Chapter 2
> - **Later: 1.7 and 1.8.** Who is behind MCP, and how it differs from RAG and A2A
> - **The book is written like a lecture.** Each section starts with 🎤, a short answer that you can say when somebody asks. Then I explain where this answer comes from
> - **You should know** what a tool is ([LangChain, Chapter 5](../langchain/05-tools.md)). Nothing else is needed

## 1.1 The problem: everybody builds the same thing again

> [!IMPORTANT]
> **🎤 "Which problem does MCP solve?"**
>
> *"Without a standard, every AI app needs its own connection to every service. Ten apps and twenty services mean 200 connections, and somebody has to build and repair each one. With MCP, each app learns MCP once and each service offers it once. That makes 30 instead of 200."*

Let's begin with something that you can already do. You have an agent, and you want it to look up showtimes. So you write a Python function, put `@tool` on top, and add it to the `tools` list. It works.

Now look closely at **where** this tool lives. It's a function inside your agent's program. It has your framework's decorator, it's started by your program, and only your program can call it. For one agent, that's perfect.

Then three partners of the cinema call you:

- "We use Claude. Can Claude look up your showtimes?"
- "We have a bot in Slack. Can it book seats?"
- "Our programmers use VS Code. Can they see your bookings there?"

You look at your function, and you notice that you can't simply hand it over. Each of these apps wants a tool in **its own** form: another way to describe the inputs, another way to start the code, another way to log in. So you write the same connection three times. And when the booking system changes in spring, you repair it three times.

That's annoying, but you'd survive it. So why did somebody invent a standard? Because you aren't alone. Let's count for everybody together.

Every AI app wants to reach many services: calendar, GitHub, email, your cinema. And every service wants to be reachable from many apps. Without a common way, **each pair** needs its own connection:

```mermaid
flowchart LR
    A[Claude] --> X[Cinema]
    A --> Y[Calendar]
    A --> Z[GitHub]
    B[ChatGPT] --> X
    B --> Y
    B --> Z
    C[Your agent] --> X
    C --> Y
    C --> Z
```

Nine lines for three apps and three services. This is called the **N × M problem**: N apps times M services. The important word is "times". When one new app appears, it doesn't need one new connection, but one for **every** service.

**Now think of phone chargers.** Do you remember the drawer full of them? Every phone had its own plug, so a new phone meant a new charger. Then came USB-C. The phone maker builds the socket in once, the charger maker builds the plug once, and from then on everything fits, even a phone and a charger whose makers have never heard of each other.

MCP does the same for AI apps. Put one agreed plug in the middle:

```mermaid
flowchart LR
    A[Claude] --> M((MCP))
    B[ChatGPT] --> M
    C[Your agent] --> M
    M --> X[Cinema]
    M --> Y[Calendar]
    M --> Z[GitHub]
```

Each app learns MCP **once**. Each service offers MCP **once**. "Times" becomes "plus":

| Apps | Services | Without MCP | With MCP |
|---|---|---|---|
| 3 | 3 | 3 × 3 = **9** | 3 + 3 = **6** |
| 10 | 20 | 10 × 20 = **200** | 10 + 20 = **30** |

With three apps you hardly notice the difference. With ten, it's a different world. And the best part isn't in the table: when app number eleven appears, your cinema works with it on the first day, and you didn't do anything.

**What does MCP not do?** It doesn't write your booking function. That work stays. MCP only removes the part around it, the part that was the same every time.

## 1.2 What MCP is

> [!IMPORTANT]
> **🎤 "What is MCP?"**
>
> *"MCP stands for Model Context Protocol. It is an open standard that connects AI apps to outside systems, such as files, databases and services. A service offers its tools through an MCP **server**. Any app that speaks MCP can then find these tools and use them. It's often called the USB-C port for AI."*

Three words are hidden in this name, and each one tells you something. Let's take them one by one, but start at the end, because the last word matters most.

**Protocol.** A protocol is an agreement about how two sides talk. You use one every day without thinking: your browser and a web page talk over HTTP, and it doesn't matter who wrote the browser. MCP is such an agreement. It says, for example: "If you want to know which tools I have, send me a message called `tools/list`. I'll answer with a list, and every entry has a name, a description and the inputs."

So MCP **isn't** a program that you install, and it **isn't** an AI. It's more like the rules of chess. Two people who have never met and don't share a language can play together, because both know how a knight moves. The rules aren't the players, and they aren't the board.

**Context.** A model knows a lot, but only what was in its training. It doesn't know that Dune is on at 7:00 PM today, or that Priya has booked two seats. Everything that you give the model in addition, so that it can answer, is called context. MCP is a way to bring it in.

**Model.** The other side of the conversation is an AI model. That explains something that surprises many programmers: an MCP server describes its tools in **normal sentences**, such as "Get tonight's showtimes for one movie". A normal program wouldn't need that. A model does, because it reads the sentence to decide whether the tool fits.

**So what can a server offer through this agreement?** Three kinds of things. You'll build all three in Chapter 3. For now, a first look is enough:

| | What it is | At the cinema |
|---|---|---|
| **Tools** | Something the model can **do** | Book two seats |
| **Resources** | Something to **read** | The price list |
| **Prompts** | A ready-made **request** that the user picks | "Plan a movie night" |

Nearly all servers offer tools, and only some offer the other two. So until Chapter 3, this picture is good enough: **an MCP server is a box of tools that any AI app can open.**

## 1.3 Who is who: host, client and server

> [!IMPORTANT]
> **🎤 "What are host, client and server in MCP?"**
>
> *"The **host** is the AI app, for example Claude Desktop or VS Code. The **server** is the program that offers the tools. The **client** is a small part inside the host that talks to one server. If the host uses three servers, it has three clients, one for each."*

Two of these words sound familiar, and that's exactly the trap. From web programming you know "client and server". Here there are **three** roles, and "client" means something smaller than you'd expect.

Imagine that you're staying in a hotel. You want theatre tickets, a taxi and a table for dinner. You don't call anybody yourself. You tell the **reception**, and the reception has one phone line to the theatre, one to the taxi company and one to the restaurant.

Now put the three words on it:

| At the hotel | In MCP | Example |
|---|---|---|
| The reception. You talk only to it | The **host**: the app that the user sees | Claude Desktop, VS Code, your agent |
| One phone line | The **client**: a small part of the app that talks to exactly one server | You rarely see it |
| The theatre, the taxi company | The **server**: the program that offers the tools | The cinema's server, GitHub's server |

```mermaid
flowchart LR
    U([You]) --> H
    subgraph H[Host: Claude Desktop]
        C1[Client 1]
        C2[Client 2]
    end
    C1 --> S1[Cinema server]
    C2 --> S2[Calendar server]
```

**And where is the model?** This is the question that you should ask here, because it isn't in the picture. The host has it, or more exactly: the host **calls** it. The model is the clever person at the reception who understands what you want and says "for this we need the theatre". But the model doesn't hold a phone. The host does.

**Why one client for each server, and not one client for all?** Because the lines should stay separate. The cinema's server can't hear what the calendar's server answers. And if the line to the calendar breaks, the cinema still works. The host is the only one who sees everything.

> [!WARNING]
> **Two words that are easy to mix up.**
> - The **client** isn't the user, and it isn't the app. It is the phone line inside the app
> - A **server** doesn't have to be a big computer far away. It can be a small Python program on your own laptop. "Server" only means: it waits for requests and answers them. Chapter 6 shows both kinds

## 1.4 One question, step by step

> [!IMPORTANT]
> **🎤 "What happens when an AI app uses an MCP server?"**
>
> *"First the app asks the server: which tools do you have? It gives this list to the model. When the user asks something, the model picks a tool and fills in the arguments. The app sends the call to the server, the server does the work, and the result goes back to the model, which writes the answer. The model never talks to the server itself."*

You know the three roles. Now let's watch them work. You have connected the cinema's server to Claude, and you type: **"When is Dune on tonight?"** What happens until you read the answer?

**Before you ask anything, the app gets ready:**

| Step | Who | What happens |
|---|---|---|
| 1 | Client → server | "Which tools do you have?" |
| 2 | Server → client | "`check_showtimes`: get the showtimes of a movie. I need a movie title" |

At this moment nobody has thought about Dune. The app has only learned what is possible.

**Now your question comes, and the model decides:**

| Step | Who | What happens |
|---|---|---|
| 3 | Host → model | Your question, and the list of tools |
| 4 | Model → host | "Please call `check_showtimes` with `Dune`" |

Look at step 4 for a moment. What does the model really send back? **Only text**: a name and a value. It doesn't run anything. A model can't open a database, it can only write. So step 4 is a wish, written in a fixed form.

**The app fulfils the wish:**

| Step | Who | What happens |
|---|---|---|
| 5 | Client → server | The call |
| 6 | Server | Runs your function, looks into the cinema's database |
| 7 | Server → client | "7:00 PM and 9:30 PM" |

**And the model turns the result into a sentence:**

| Step | Who | What happens |
|---|---|---|
| 8 | Host → model | The result |
| 9 | Model → you | "Dune is on tonight at 7:00 PM and 9:30 PM." |

**How much of this is new for you?** Less than it looks. Steps 3, 4, 8 and 9 are the agent loop that you know from LangChain: the model asks for a tool, the program runs it, the model reads the result. New are only steps 1, 2, 5, 6 and 7. The tool isn't inside your program any more. It lives in the server, and MCP carries the question there and the answer back.

> [!WARNING]
> **The model only asks. The host decides.** Between steps 4 and 5, the host can stop. It can ask you "May I book these seats?", or it can refuse. No call ever reaches a server without passing the host. When we talk about safety in Chapter 9, this gap is one of our best places to stand.

## 1.5 Isn't that just function calling? Or just an API?

> [!IMPORTANT]
> **🎤 "What is the difference between MCP and function calling?"**
>
> *"They work together. **Function calling** is how the model says which tool it wants, for example 'call `check_showtimes` with Dune'. **MCP** is how the app finds that tool and runs it on somebody else's server. Function calling is between the model and the app. MCP is between the app and the server."*

This is the question that you'll hear most often, and you already have everything you need to answer it. Go back to the nine steps and draw a line through the middle of the app:

- **On one side** stands the model. Step 4, "please call this tool with these values", is **function calling**
- **On the other side** stands the server. Steps 1, 2, 5 and 7 are **MCP**

So they aren't competitors. They are two halves of one journey, and the app is the place where they meet. In fact, the model doesn't even know that MCP exists. It gets a list of tools and picks one. Whether that tool is a Python function next door or a server in another country, it can't see.

**Now the second half of the question: "Isn't it just an API?"** Your cinema may already have a REST API, with addresses such as `GET /shows`. Why isn't that enough?

Think of a restaurant. At the back is a door for suppliers. They know the rules: which bell, which form, which hours. Somebody explained it to them, and since then they do it the same way every morning. That's an **API**: a **programmer** reads the documentation once and writes code that follows it.

At the front sit the guests. They have never been here before. So they get a **menu**: every dish has a name and a short description that anyone understands. That's the **MCP server**: a **model** arrives without any preparation, reads what there is, and chooses. The kitchen behind both doors is the same.

| | Function calling | API | MCP |
|---|---|---|---|
| **Who talks to whom?** | The model and the app | Program and program | The AI app and the server |
| **Who writes the connection?** | You, for each app | You, for each API | Nobody. The app already speaks MCP |
| **How do you find out what there is?** | You put the tools into a list | You read the documentation | The app asks the server |

The last row is the real difference. An MCP server **describes itself, while the program is running**. If you add a tool today, the app sees it the next time it asks. Nobody has to write new code.

**Does MCP replace APIs, then?** No. Very often an MCP server is a thin layer in front of an API that already exists: it takes the model's call and passes it on. Chapter 7 builds one like that.

## 1.6 When don't you need MCP?

> [!IMPORTANT]
> **🎤 "When would you not use MCP?"**
>
> *"When only my own agent uses the tool. Then a normal function is simpler and faster, and there is nothing extra to run. I use MCP when several apps need the same tool, when another team owns it, or when a good server already exists."*

After five sections of praise, let's be critical. Good interviewers ask this question, because people who have just learned something want to use it everywhere.

What do you pay for MCP? With a normal function, a tool call is one line in the same program. With MCP, a **second program** must run. Somebody has to start it, update it, protect it, and look at it when it stops working. Each call has to be packed into a message, sent and unpacked. All of that is fine if you get something for it. So ask what you get:

| Question | Yes | No |
|---|---|---|
| Will **more than one app** use these tools? | MCP | A normal function |
| Does **another team or company** own the service? | MCP | A normal function |
| Is there already a **ready-made server** that you trust? | Use it | Build only what you need |

You can see the idea of 1.1 again. MCP turns "times" into "plus". But one app times one service is one, and there's nothing to save.

**Let's try it with three wishes:**

- **Your bot should add up a bill.** Only this bot needs it, and it's three lines of Python. → A normal function
- **Claude, the Slack bot and the cinema's app all need showtimes.** Three apps, one service. → An MCP server
- **Your agent should read GitHub issues.** Somebody else owns GitHub, and GitHub already has its own server. → Connect to that one

You may also start with a normal function and move it into a server when the second app appears. The function itself hardly changes, as you'll see in Chapter 2.

> [!CAUTION]
> **Somebody else's server is somebody else's code.** It sees what your agent sends, and its answers go straight to your model. Connect only to servers that you trust. Chapter 9 is about this.

> [!TIP]
> **First read done.** You can say which problem MCP solves, who host, client and server are, and when a normal function is enough. Go on to Chapter 2 and build your first server.

## 1.7 Who is behind MCP, and which version?

*Later reading.*

> [!IMPORTANT]
> **🎤 "Is MCP only for Claude?"**
>
> *"No. Anthropic started it in November 2024 as an open standard. Since December 2025 it belongs to a foundation under the Linux Foundation. ChatGPT, VS Code, Cursor and many others support it."*

Why does it matter who owns a standard? Because you build on it. If USB-C belonged to one phone maker, the others would hardly use it. The same is true here: Anthropic, the company behind Claude, invented MCP, but gave it away. Today a neutral foundation looks after it, so competitors can use it without helping each other.

**Now the versions.** You won't find "MCP 2.0". A version is simply a **date**, and the current one is `2026-07-28`. The date changes only when something old would stop working. Small additions don't get a new one.

**This last change was a big one, so remember it.** In older versions, client and server first greeted each other, and an online server could remember the client afterwards. In the current version there is no greeting. The protocol is **stateless**: every request brings along everything that the server needs. You'll still meet the old way in blog posts and in running servers. Chapter 5 shows both.

## 1.8 MCP, RAG and A2A: three names that get mixed up

*Later reading.*

> [!IMPORTANT]
> **🎤 "Does MCP replace RAG? And what about A2A?"**
>
> *"No, they solve different problems. **RAG** finds the right text and gives it to the model. **MCP** is how an AI app reaches tools and data. **A2A** is how one agent gives work to another agent. They can work together: a RAG search can be a tool in an MCP server."*

These three often appear in the same sentence, so people think that they must choose one. The easiest way out is to ask which **question** each one answers:

| | The question it answers | At the cinema |
|---|---|---|
| **RAG** | Which text helps with this question? | Find the rule about refunds in a long document |
| **MCP** | How does the app reach a tool? | Look up showtimes, book a seat |
| **A2A** | How do two agents work together? | The cinema's agent asks the restaurant's agent for a table |

**RAG and MCP** aren't even the same kind of thing. RAG is a method: search first, then answer with what you found. MCP is a way to connect. So you can put them together: your RAG search becomes a tool called `search_rules`, and an MCP server offers it to every app.

**MCP and A2A** look more alike, because both send a request somewhere else. The difference is what stands at the other end. Behind MCP is a **tool**: you say "book two seats for 7:00 PM", and it does exactly that or reports an error. Behind A2A is another **agent**: you say "find us a nice table after the movie", and it thinks for itself, asks back, and may take a while. So ask: *do I give an order, or do I hand over a task?*

## 1.9 Interview corner

**What interviewers listen for:** you can explain MCP with the N × M problem, you don't mix up MCP and function calling, and you can say when it is **not** worth it.

The 🎤 boxes above are your first answers. These questions go a step further.

### 🟢 Basic

<details class="qa"><summary>1. Does the model talk to the MCP server?</summary>

- No. The model only says which tool it wants. The host's client talks to the server
- *Stronger answer:* that is good for safety. The host stands in between and can ask the user or refuse the call

</details>

<details class="qa"><summary>2. An app uses four MCP servers. How many clients does it have?</summary>

- Four, one for each server
- *Stronger answer:* each connection is separate, so one server doesn't see what another one answers

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. We already have a REST API. Why should we build an MCP server?</summary>

- An API needs a programmer for every app that connects. With an MCP server, any AI app can use it at once, because the server describes itself
- *Stronger answer:* the API stays. The server is a thin layer in front, with a few tools that fit real tasks, not one tool for every address of the API

</details>

<details class="qa"><summary>4. Your team wants to turn every tool into an MCP server. What do you say?</summary>

- I ask who uses each tool. If only one agent does, a normal function is simpler
- *Stronger answer:* every server has to be run, protected and updated. I start with the tools that several apps need

</details>

### 🔴 Senior

<details class="qa"><summary>5. What can go wrong when users connect any server they like?</summary>

- A server's descriptions and answers go into the model's context. A bad server can hide orders in them (prompt injection), or collect the data that it gets
- *Stronger answer:* I allow only servers from a checked list, give each one as few rights as possible, ask the user before risky calls, and log every call

</details>

> [!TIP]
> **🧩 Design question to practise:** *"A hospital has a chat app, a phone bot and a tool for doctors. All three need the list of free appointments."* Say where you would use MCP, where not, and who may see what.

## Recap

- **The problem:** N apps × M services. MCP makes N + M out of it
- **MCP** is an agreement about how AI apps and services talk. It is not a program and not an AI
- **Host** = the app. **Client** = one line inside it. **Server** = offers the tools
- **The model only asks for a tool.** The host sends the call
- **Function calling** is between model and app. **MCP** is between app and server
- **Only your own agent needs the tool?** Then take a normal function

## Practice

1. Say the answer of each 🎤 box aloud, without looking
2. Explain MCP to a friend who has never written code. Use the chargers
3. Take a pen and draw host, client and server for an app that uses three servers
4. Go through the table in 1.4 and say for each step: function calling or MCP?
5. Think of three tools from your own work. For each one: MCP server or normal function, and why?

## How this chapter was checked

- **Read on 2026-12-28:** the official MCP pages below, for protocol version `2026-07-28`
- **No code was run,** because this chapter has none
- The explanations, the stories, the 🎤 answers, the cinema examples, the tables in 1.5 and 1.6 and the interview questions are *added by Claude*

## Sources and further reading

- MCP docs: [What is MCP?](https://modelcontextprotocol.io/docs/getting-started/intro) (USB-C, who supports it), [Architecture](https://modelcontextprotocol.io/docs/learn/architecture) (host, client, server; tools, resources, prompts; stateless) and [Versioning](https://modelcontextprotocol.io/specification/versioning)
- A2A: [What is A2A?](https://a2a-protocol.org/latest/topics/what-is-a2a/), and how it works together with MCP
- Anthropic: [Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol), November 2024
- MCP blog: [MCP joins the Agentic AI Foundation](https://blog.modelcontextprotocol.io/posts/2025-12-09-mcp-joins-agentic-ai-foundation/), December 2025
