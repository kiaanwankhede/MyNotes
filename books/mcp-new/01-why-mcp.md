# Chapter 1: Why MCP?

**The project of this book:** CineBot's cinema opens up. Until now, only CineBot itself could look up showtimes and book seats. At the end of this book, Claude, ChatGPT or any other AI app can do it too, through **your** MCP server.

> [!NOTE]
> **How to read this chapter**
> - **First read: 1.1 to 1.6.** No code yet, only the idea. You write your first server in Chapter 2
> - **Later: 1.7 and 1.8.** Who is behind MCP, and how it differs from RAG and A2A
> - **Each section starts with 🎤 what to say** when someone asks you about it
> - **You should know** what a tool is ([LangChain, Chapter 5](../langchain/05-tools.md)). Nothing else is needed

## 1.1 The problem: everybody builds the same thing again

> [!IMPORTANT]
> **🎤 "Which problem does MCP solve?"**
>
> *"Without a standard, every AI app needs its own connection to every service. Ten apps and twenty services mean 200 connections, and somebody has to build and repair each one. With MCP, each app learns MCP once and each service offers it once. That makes 30 instead of 200."*

You already know how to give an agent a tool: you write a Python function and put it into the `tools` list. That works well, for **your** agent.

Now your cinema's partners call:

- "We use Claude. Can Claude look up your showtimes?"
- "We have a bot in Slack. Can it book seats?"
- "Our programmers use VS Code. Can they see your bookings there?"

It is the same function three times. But each app wants it in its own way, so you build it three times. When you change something, you repair it three times.

**Picture this.** Do you remember the drawer full of phone chargers? Every phone had its own plug. A new phone meant a new charger. Then came **USB-C**: one plug for all. The phone maker builds it in once, the charger maker builds it once, and everything fits.

MCP is the USB-C plug for AI apps.

**Without MCP: every app to every service**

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

**With MCP: everyone builds one plug**

```mermaid
flowchart LR
    A[Claude] --> M((MCP))
    B[ChatGPT] --> M
    C[Your agent] --> M
    M --> X[Cinema]
    M --> Y[Calendar]
    M --> Z[GitHub]
```

**Count the connections that somebody has to build:**

| Apps | Services | Without MCP | With MCP |
|---|---|---|---|
| 3 | 3 | 3 × 3 = **9** | 3 + 3 = **6** |
| 10 | 20 | 10 × 20 = **200** | 10 + 20 = **30** |

With three apps you hardly notice it. With ten, it is a different world. People call this the **N × M problem**: N apps times M services.

## 1.2 What MCP is

> [!IMPORTANT]
> **🎤 "What is MCP?"**
>
> *"MCP stands for Model Context Protocol. It is an open standard that connects AI apps to outside systems, such as files, databases and services. A service offers its tools through an MCP **server**. Any app that speaks MCP can then find these tools and use them. It's often called the USB-C port for AI."*

Take the name apart, and you understand it:

| Word | It means | At the cinema |
|---|---|---|
| **Model** | It is made for AI models | The model wants to know when Dune is on |
| **Context** | Everything the model needs but doesn't know | Today's showtimes, free seats, your booking |
| **Protocol** | Rules that both sides follow, so that they understand each other | "First ask which tools there are. Then call one" |

**The word that matters is "protocol".** MCP isn't a program that you install, and it isn't an AI. It is an **agreement about how to talk**.

**Picture this.** Two people who have never met can play chess, because both know the rules. They don't need to speak the same language. MCP is the rules, not the players and not the board.

**What can a server offer?** Three kinds of things. Chapter 3 explains them:

| | What it is | At the cinema |
|---|---|---|
| **Tools** | Something the model can **do** | Book two seats |
| **Resources** | Something to **read** | The price list |
| **Prompts** | A ready-made **request** that the user picks | "Plan a movie night" |

Most servers offer mainly tools. So for now, think: **an MCP server is a box of tools that any AI app can use.**

## 1.3 Who is who: host, client and server

> [!IMPORTANT]
> **🎤 "What are host, client and server in MCP?"**
>
> *"The **host** is the AI app, for example Claude Desktop or VS Code. The **server** is the program that offers the tools. The **client** is a small part inside the host that talks to one server. If the host uses three servers, it has three clients, one for each."*

**Picture this.** You are in a hotel and want theatre tickets, a taxi and a table for dinner. You don't call anyone yourself. You tell the **reception**. The reception has one phone line to the theatre, one to the taxi company and one to the restaurant.

| At the hotel | In MCP | Example |
|---|---|---|
| The reception | The **host**: the app that the user sees | Claude Desktop, VS Code, your agent |
| One phone line | The **client**: talks to exactly one server | You rarely see it. It is part of the app |
| The theatre, the taxi company | The **server**: offers the tools | The cinema's server, GitHub's server |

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

> [!WARNING]
> **Two words that are easy to mix up.**
> - The **client** isn't the user, and it isn't the app. It is the phone line inside the app
> - A **server** doesn't have to be a big computer far away. It can be a small Python program on your own laptop. Chapter 6 shows both

**One line for each server: why?** The cinema doesn't see what the calendar says, and if one line breaks, the others still work.

## 1.4 One question, step by step

> [!IMPORTANT]
> **🎤 "What happens when an AI app uses an MCP server?"**
>
> *"First the app asks the server: which tools do you have? It gives this list to the model. When the user asks something, the model picks a tool and fills in the arguments. The app sends the call to the server, the server does the work, and the result goes back to the model, which writes the answer. The model never talks to the server itself."*

You ask Claude: **"When is Dune on tonight?"** The cinema's server is connected.

| Step | Who | What happens |
|---|---|---|
| 1 | Client → server | "Which tools do you have?" |
| 2 | Server → client | "`check_showtimes`: get the showtimes of a movie. I need a movie title" |
| 3 | Host → model | Your question, and the list of tools |
| 4 | Model → host | "Please call `check_showtimes` with `Dune`" |
| 5 | Client → server | The call |
| 6 | Server | Looks into the cinema's database |
| 7 | Server → client | "7:00 PM and 9:30 PM" |
| 8 | Host → model | The result |
| 9 | Model → you | "Dune is on tonight at 7:00 PM and 9:30 PM." |

**What do you know already?** Steps 3, 4, 8 and 9 are the normal agent loop: the model asks for a tool, the app runs it, and the model reads the result.

**What is new?** Only steps 1, 2, 5, 6 and 7. The tool isn't inside your program any more. It lives in the server, and MCP carries the question there and the answer back.

> [!WARNING]
> **The model only asks. The host decides.** Between steps 4 and 5, the host can stop: it can ask you "May I book these seats?" or refuse. So the model never reaches a server without the host.

## 1.5 Isn't that just function calling? Or just an API?

> [!IMPORTANT]
> **🎤 "What is the difference between MCP and function calling?"**
>
> *"They work together. **Function calling** is how the model says which tool it wants, for example 'call `check_showtimes` with Dune'. **MCP** is how the app finds that tool and runs it on somebody else's server. Function calling is between the model and the app. MCP is between the app and the server."*

This is the question that you will hear most often. Look at the table in 1.4 again: step 4 is function calling, and steps 1, 2, 5 and 7 are MCP.

**And an API?** An API (such as a REST API) is how one **program** talks to another. A programmer reads its documentation and writes code for it. An MCP server describes itself, so that a **model** can use it without new code.

**Picture this.** A restaurant kitchen has a back door for suppliers. They know the rules: which bell, which form, which hours. That is the **API**. The guests sit in front and get a **menu** with descriptions that anyone understands. That is the **MCP server**. Behind both is the same kitchen.

| | Function calling | API | MCP |
|---|---|---|---|
| **Who talks to whom?** | The model and the app | Program and program | The AI app and the server |
| **Who writes the connection?** | You, for each app | You, for each API | Nobody. The app already speaks MCP |
| **How do you find out what there is?** | You put the tools into a list | You read the documentation | The app asks the server |

**MCP doesn't replace APIs.** Often an MCP server is a thin layer in front of an API that already exists: it takes the model's call and passes it on. Chapter 7 builds one like that.

## 1.6 When don't you need MCP?

> [!IMPORTANT]
> **🎤 "When would you not use MCP?"**
>
> *"When only my own agent uses the tool. Then a normal function is simpler and faster, and there is nothing extra to run. I use MCP when several apps need the same tool, when another team owns it, or when a good server already exists."*

A new standard is tempting. But an MCP server is one more program that you have to run, protect and update.

**Ask three questions:**

| Question | Yes | No |
|---|---|---|
| Will **more than one app** use these tools? | MCP | A normal function |
| Does **another team or company** own the service? | MCP | A normal function |
| Is there already a **ready-made server** that you trust? | Use it | Build only what you need |

**Three examples:**

- **Your bot adds up a bill.** Only this bot needs it. → A normal function
- **Claude, the Slack bot and the app all need showtimes.** → An MCP server
- **Your agent should read GitHub issues.** GitHub has its own server. → Connect to that one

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

**The versions are dates.** The current one is `2026-07-28`. The number changes only when something old would stop working.

**What you need to know about the change:** older versions began every connection with a greeting, and the server could remember you. The current version is **stateless**: every request brings along everything the server needs, so it doesn't have to remember anything. You will still meet the old way in existing code. Chapter 5 shows both.

## 1.8 MCP, RAG and A2A: three names that get mixed up

*Later reading.*

> [!IMPORTANT]
> **🎤 "Does MCP replace RAG? And what about A2A?"**
>
> *"No, they solve different problems. **RAG** finds the right text and gives it to the model. **MCP** is how an AI app reaches tools and data. **A2A** is how one agent gives work to another agent. They can work together: a RAG search can be a tool in an MCP server."*

| | The question it answers | At the cinema |
|---|---|---|
| **RAG** | Which text helps with this question? | Find the rule about refunds in a long document |
| **MCP** | How does the app reach a tool? | Look up showtimes, book a seat |
| **A2A** | How do two agents work together? | The cinema's agent asks the restaurant's agent for a table |

**How to tell MCP and A2A apart:** behind MCP is a **tool** that does exactly what you call. Behind A2A is another **agent** that thinks for itself.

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
- The stories, the 🎤 answers, the cinema examples, the tables in 1.5 and 1.6 and the interview questions are *added by Claude*

## Sources and further reading

- MCP docs: [What is MCP?](https://modelcontextprotocol.io/docs/getting-started/intro) (USB-C, who supports it), [Architecture](https://modelcontextprotocol.io/docs/learn/architecture) (host, client, server; tools, resources, prompts; stateless) and [Versioning](https://modelcontextprotocol.io/specification/versioning)
- A2A: [What is A2A?](https://a2a-protocol.org/latest/topics/what-is-a2a/), and how it works together with MCP
- Anthropic: [Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol), November 2024
- MCP blog: [MCP joins the Agentic AI Foundation](https://blog.modelcontextprotocol.io/posts/2025-12-09-mcp-joins-agentic-ai-foundation/), December 2025
