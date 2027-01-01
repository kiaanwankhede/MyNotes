# Chapter 1: What is MCP, and do I need it?

*You know agents and tools already. This chapter shows what MCP adds, where it stops, and when you are better off without it.*

> [!NOTE]
> **How to read this chapter**
> - Each section starts with 🎤: a short answer you can give when somebody asks you. The explanation comes after it
> - The example in the whole book is an **online shop**. Its AI assistant must answer questions such as "Where is my order A17?"
> - You don't need to run the code. Every output you see comes from a real run
> - You need to know what an LLM, an agent and a tool are. Some examples use **LangChain**, a Python library for building agents

## 1.1 What problem does MCP solve?

> [!IMPORTANT]
> **🎤 "What is MCP, and why was it created?"**
>
> MCP, the Model Context Protocol, is an open standard for connecting AI applications to other systems, such as databases, files or company software.
>
> - Before it, every AI app needed its own connector for every system.
> - With MCP, a system gets one server, and many different apps can use it, because they all speak MCP.
> - Anthropic published it in November 2024. Today it belongs to the Agentic AI Foundation, which is part of the Linux Foundation.

**The problem.** Our shop has four systems: orders, stock, invoices and support tickets. It also has three AI apps:

- a chat assistant for the support team
- a coding assistant for the developers
- an agent that you wrote yourself with LangChain

Each app should be able to use each system. Without a standard, somebody writes a connector for the chat assistant and the orders, another one for the coding assistant and the orders, and so on. Three apps times four systems makes **12 connectors**. Each one is written differently, and each one can break. If the shop adds a fifth system, it needs three more.

People call this the **N×M problem**: N apps times M systems.

**An everyday example.** Think of paying by card in a supermarket. Imagine that every bank had its own kind of card machine. Then each supermarket would need ten machines next to each till. In reality there are common rules, so one machine can take the cards of many banks. The supermarkets are our AI apps, the banks are our systems, and the common rules are what MCP is for AI.

**Now the technical part.** MCP is such a set of rules. The technical word is **protocol**: a fixed agreement about which messages two programs send each other, and what these messages look like.

- Each **system** gets one **MCP server**. That is a small program in front of the system that answers MCP messages
- Each **app** learns to speak MCP once. The part of the app that does this is the **MCP client**

```mermaid
flowchart LR
    A1[Chat<br/>assistant] --> M((MCP))
    A2[Coding<br/>assistant]
    A3[Your<br/>agent]
    A2 --> M
    A3 --> M
    M --> S1[Orders<br/>server]
    M --> S2[Stock<br/>server]
    M --> S3[Invoices<br/>server]
    M --> S4[Tickets<br/>server]
```

*Left: the apps. Right: the servers. MCP in the middle is not a program. It is the shared language.*

Now count again. Four servers, plus three apps that speak MCP: **7 pieces of work and not 12**. A fifth system costs one more server, and not three connectors. In short, **N×M becomes N+M**.

What exactly do the rules fix? Only how an app and a server talk to each other, and not how the server does its work inside. These are the most important points:

| The question | The fixed answer in MCP |
|---|---|
| Which tools does this server have? | The app asks for a list. The message is called `tools/list` |
| How do I use one of these tools? | The app sends `tools/call` with the tool's name and the inputs |
| What does a tool look like? | A name, a description and a description of its inputs |
| How do the messages travel? | Two standard ways: **stdio** for programs on the same computer, **Streamable HTTP** for the network (Chapter 3) |
| What do the messages look like? | They are JSON in a fixed form that is called **JSON-RPC** |
| How does a login work? | For servers on the network, there is a standard for that, too |

**How the example fits.** A new bank follows the card rules once, and it doesn't have to visit every supermarket. In the same way, a new system gets one MCP server, and you don't have to change every app.

**What MCP does not do.** These points are easy to get wrong:

- It doesn't write the connection to your orders for you. Somebody still has to build the orders server
- It doesn't decide **which** tool to use. The AI model does that, as before
- It is not an agent framework. The official page says that MCP "does not dictate how AI applications use LLMs"
- It helps only if both sides speak it. An app without MCP support can't use your server

**Who is behind it?** Anthropic published MCP on 25 November 2024 as open source.

- On 9 December 2025 it gave the project to the **Agentic AI Foundation**, a fund under the Linux Foundation that Anthropic, Block and OpenAI founded together.
- Google, Microsoft and AWS support the fund, too.
- For you this means that one server can work in the apps of companies that compete with each other.
- The official page names Claude, ChatGPT, Visual Studio Code and Cursor as examples.

The idea isn't completely new. The specification says that MCP takes some inspiration from the **Language Server Protocol** (LSP). LSP did something similar for code editors: support for a programming language is written once and can be used in many editors.

## 1.2 Who are the host, the client and the server, and where is the AI model?

> [!IMPORTANT]
> **🎤 "Explain the MCP architecture."**
>
> There are three parts.
>
> - The host is the AI application, for example Claude Desktop or my own agent.
> - Inside the host there is one client for each server, and the client exchanges the messages with it.
> - The server offers tools, data and prompt templates.
> - The AI model is not one of the three. The host talks to the model, and the model only says which tool it wants.

**The problem.** The picture in 1.1 was too simple. It showed "the app" and "the server", but where is the AI model? Does the model call the server? **No. The model only says which tool it wants, and the app calls the server.** If you know who talks to whom, a lot of what follows becomes easy: security, errors, and where to look when something fails.

**An everyday example.** A manager has an adviser in the office. The adviser is very clever, but has **no phone**. When a customer asks something, the adviser can only say: "Please ask the warehouse about order A17." The manager has several clerks, one for each supplier. The clerk for the warehouse makes the call, and the manager passes the answer on to the adviser.

**Now the technical part.** The three official roles:

| Role | What it is | What it does |
|---|---|---|
| **Host** | The AI application, for example the chat assistant | Talks to the user and the model, creates the clients, decides what is allowed |
| **Client** | A part inside the host | Exchanges messages with **exactly one** server |
| **Server** | A separate program, for example the orders server | Offers its tools and does the work |

With two servers it looks like this:

```mermaid
flowchart TD
    U[User] <--> H
    subgraph APP[The AI application]
      H[Host]
      C1[Client 1]
      C2[Client 2]
      H <--> C1
      H <--> C2
    end
    L[AI model] <--> H
    C1 <--> S1[Orders<br/>server]
    C2 <--> S2[Tickets<br/>server]
```

*Look at the AI model: its only line goes to the host.*

**Why one client for each server?** It keeps the servers apart. The orders server and the tickets server are not connected to each other, and only the host knows both.

**What can a server offer?** Three things:

- **Tools:** actions that the model can ask for, such as `order_status`
- **Resources:** data to read, such as a file or a price list
- **Prompts:** ready-made message templates that a user can pick

Most of this book is about tools. Chapter 5 explains the other two.

Here is what happens when the user asks **"Where is my order A17?"**

First as a picture. "App" stands for the host and its client together:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant M as AI model
    participant A as App
    participant S as Orders server
    A->>S: which tools?
    S-->>A: order_status
    A->>M: question + tools
    M-->>A: wish: A17
    Note over A: allowed?
    A->>S: call it, A17
    S-->>A: shipped
    A->>M: this text
    M-->>A: final sentence
```

No arrow goes from the model to the server. Everything passes through the app in the middle. Now step by step:

1. The host has already asked the orders server for its tools. It knows that there is a tool `order_status`
2. The host sends the user's question **and the list of tools** to the AI model
3. The model can't look anything up. It answers with a wish: "call `order_status` with `order_id` A17". (Without an order number, it could ask the user for it first)
4. The host checks whether this is allowed, for example by asking the user. Then the client sends this message to the server:

```json
{
  "method": "tools/call",
  "params": {
    "name": "order_status",
    "arguments": { "order_id": "A17" }
  }
}
```

5. The server looks up the order and sends back a result:

```json
{
  "result": {
    "content": [
      {
        "type": "text",
        "text": "shipped on 12 May"
      }
    ]
  }
}
```

6. The host gives this text to the model. The model writes the final sentence for the user: "Your order was shipped on 12 May."

These are real messages between a client and a server. I left out some technical fields. Chapter 3 shows the messages in more detail.

Read step 4 again. `method` says **what** the client wants, `name` says **which tool**, and `arguments` holds the inputs. There is no chat history in there, and no question from the user. The fields I left out hold technical data, such as the name of the app. The server gets only what the host sends. This is one of the design rules of MCP: a server should not be able to read the whole conversation.

**One thing is missing on purpose: who is asking?** Anybody could write "A17". A server with private data needs two things: a **login**, so that it knows the user, and a **check** whether this order belongs to that user. The small servers in this chapter have neither, because their data is invented. Chapter 8 shows both.

**How the example fits.** The manager is the host, the adviser without a phone is the AI model, each clerk is a client, and the warehouse is a server. "Has no phone" is the important part: the model can only ask, and somebody else acts.

**Two things that confuse people:**

- **"Client" has two meanings.** In the exact sense it is the part inside the host. But many people, and some official pages, call the whole app "an MCP client", for example Claude Desktop. In an interview, say which one you mean
- **"Server" doesn't mean "a computer far away".** An MCP server can be a small program on your own laptop, started by the app. It can also run on the internet. Chapter 7 compares both

## 1.3 My agent already has tools. What is different?

> [!IMPORTANT]
> **🎤 "Isn't MCP just function calling with extra steps?"**
>
> They solve two different problems and work together.
>
> - Function calling is between the model and my app: the model says which function it wants, with which inputs.
> - MCP is between my app and the program that has the function. It says how my app finds the tool and runs it, even if another team wrote it.
> - For the model, both are just tools with a name, a description and inputs.
>
> **If they ask "So what is the difference between a LangChain tool and an MCP tool?"**
>
> There are two.
>
> - First, where the function runs: a LangChain tool runs inside my agent's program, an MCP tool runs in a separate server program.
> - Second, who can use it: the LangChain tool belongs to my agent, the MCP server can be used by every app that speaks MCP and is allowed to connect.

**The problem.** In LangChain, `@tool` turns a Python function into a tool, and `create_agent` builds an agent from a model and a list of tools. That works well. So why should anybody start a second program for the same thing?

**The short answer: there are two differences.**

1. **Where the function runs.** With `@tool`, it runs inside your agent's program. With MCP, it runs in a separate program, the server
2. **Who can use it.** With `@tool`, only your agent. With MCP, every app that speaks MCP and is allowed to connect

One thing is **not** different: the AI model. It asks for the tool in the same way in both cases.

**An everyday example.** Back to the office from 1.2. The adviser says: "Please find out the status of A17." This is always the same sentence. What happens next can differ. Maybe the manager only has to open their own drawer. Maybe a clerk has to call the warehouse. The adviser doesn't notice. The answer comes back in both cases.

**Now the technical part.** We go through both differences, and then we look at them in code.

### Difference 1: where the function runs

The user asks: "Where is my order A17?" Follow the steps:

| Step | With `@tool` | With MCP |
|---|---|---|
| 1 | The model says: call `order_status` with A17 | **The same** |
| 2 | Your agent runs its own function | Your agent sends a message to the server |
| 3 | – | The server runs the function and sends the answer back |
| 4 | Your agent gives the answer to the model | **The same** |

Steps 1 and 4 are the same. The difference is only in the middle: who runs the function.

Why does this matter? Because the server is a program of its own. That has a good side: another team can write it, in another programming language, and can correct it without touching your agent. And it has a bad side: it can be down when you need it.

### Difference 2: who can use it

Your company has three AI apps: your LangChain agent, Claude Desktop and a coding assistant. All three should be able to look up orders.

- **With `@tool`,** the function is in the code of your agent. Claude Desktop can't use it, because you can't put your Python function into its code
- **With MCP,** you write one server and connect all three apps to it. If there is a mistake in the function, you correct it in one place

So the question for your own project is simple: **will anything other than your own agent need this tool?** If not, `@tool` is enough. Section 1.6 has the full decision.

### Function calling and MCP are two connections

Now you can also see why the question "MCP or function calling?" is wrong. They are two different connections, and with MCP you use both. "Your app" is the host from 1.2:

```mermaid
flowchart TD
    M[AI model] <-->|function calling| H[Your app]
    H <-->|MCP| S[MCP server]
```

- **Function calling** (also called tool calling) is the upper line. Your app describes the functions to the model. The model answers with a function name and inputs. Then **your app** has to run the function
- **MCP** is the lower line. It starts where function calling stops: when the function is not in your app but in another program

### The same tool in code, twice

First as a normal LangChain tool, inside the agent's own code. The file is `order_tool.py`:

```python
from langchain.tools import tool

ORDERS = {"A17": "shipped on 12 May"}

@tool
def order_status(order_id: str) -> str:
    """Find the status of one order."""
    return ORDERS.get(
        order_id, "order not found")
```

And now as an MCP server. This is a program of its own, in the file `shop_server.py`:

```python
from fastmcp import FastMCP

mcp = FastMCP("Shop")
ORDERS = {"A17": "shipped on 12 May"}

@mcp.tool
def order_status(order_id: str) -> str:
    """Find the status of one order."""
    return ORDERS.get(
        order_id, "order not found")

if __name__ == "__main__":
    mcp.run()
```

The function is the same. Only the lines around it are new: `FastMCP("Shop")` creates a server with a name, `@mcp.tool` puts the function on the server's list, and `mcp.run()` starts the server, so that it waits for messages.

**Does the server need an AI?** No. This program uses it, and there is no model anywhere:

```python
import asyncio
from pathlib import Path
from fastmcp import Client

async def main():
    server = Path("shop_server.py")
    async with Client(server) as client:
        result = await client.call_tool(
            "order_status",
            {"order_id": "A17"})
        print(result.data)

asyncio.run(main())
```

```output
shipped on 12 May
```

**What happened?** `Client` started the server program and connected to it. `call_tool` sent the message from step 4 in 1.2, and the answer came back. `await` means "wait for the answer of the other program". It is only allowed inside an `async def` function, and `asyncio.run` starts such a function. `async with` closes the connection at the end. You will use this often, because you can test a server without paying for a model.

**What does the model see?** The same in both cases: a name, a description and the inputs. It doesn't see where the tool lives. To prove it, we compare both tools from the side of a LangChain agent. `MCPAdapter` is LangChain's bridge to MCP servers. The program prints the name, the description and the inputs of each tool:

```python
import asyncio
from pathlib import Path
from langchain.mcp import MCPAdapter
from order_tool import order_status

def show(title, tool):
    print(title)
    print("  ", tool.name)
    print("  ", tool.description)
    print("  ", list(tool.args))

async def main():
    show("Own code:", order_status)
    shop = MCPAdapter(Path("shop_server.py"))
    async with shop:
        tools = await shop.list_tools()
    show("MCP server:", tools[0])

asyncio.run(main())
```

```output
Own code:
   order_status
   Find the status of one order.
   ['order_id']
MCP server:
   order_status
   Find the status of one order.
   ['order_id']
```

LangChain also prints a warning here, because `langchain.mcp` is still **beta**: it may change in a later version.

**What happened?** LangChain asked the server for its list and turned each entry into a LangChain tool. Both parts of the output are the same. The model gets a name, a description and inputs, and **nothing here tells it where the tool lives**. (Some apps put the server's name in front of the tool's name. Then the model sees that name, but it still asks for the tool in the same way.)

**Both kinds in one agent.** `delivery_costs` is a normal `@tool` here, and `model` is the chat model. These lines stand inside `main()`:

```python
shop = MCPAdapter(Path("shop_server.py"))
async with shop:
    tools = await shop.list_tools()
    agent = create_agent(
        model,
        tools=[*tools, delivery_costs])
    question = "Where is my order A17?"
    result = await agent.ainvoke({
        "messages": [("user", question)]})
for message in result["messages"]:
    print(message.type, "|", message.text)
```

```output
human | Where is my order A17?
ai | 
tool | shipped on 12 May
ai | Your order was shipped on 12 May.
```

**What happened?** You see the steps from 1.2 again. The first `ai` line is empty, because the model wrote no text there: it only asked for the tool `order_status`. The `tool` line is the answer of the MCP server. The last line is the final sentence. (So that the result is the same in each run, I used fixed model answers here and no real AI.)

### All differences in one table

The first two rows are the two main differences. The other rows follow from them:

| Question | `@tool` in your code | On an MCP server |
|---|---|---|
| Where does it run? | Inside your agent's program | In another program, maybe on another computer |
| Who can use it? | This agent | Any app that speaks MCP, can reach the server and is allowed to use it |
| Who updates it? | You | Any team. You don't install its code, but the tool can also change without you |
| How does the agent know it? | You write it into the code | The app asks the server for its list |
| Which language? | The same as your agent | Any. The two sides only exchange messages |
| What can go wrong? | An error in the function | Also: the server is down, slow, or refuses the login |

**How the example fits.** What the adviser says to the manager is function calling. The clerk's call to the warehouse is MCP. The manager's own drawer is a `@tool`.

**The limit.** The last row of the table is the price: a second program is one more thing to start, watch and protect. Section 1.6 helps you to decide when this is worth it.

If you want to see the LangChain side in detail, read [Chapter 10](10-own-agent.md).

## 1.4 Why not just use the API?

> [!IMPORTANT]
> **🎤 "We already have a good REST API. Why build an MCP server?"**
>
> The API stays, and the MCP server uses it.
>
> - The API is made for developers, who read the documentation and write code for it.
> - The MCP server is made for AI apps.
> - I can't put my code into ChatGPT or Claude Desktop, but I can connect my MCP server to them, because they speak MCP already.
> - If only my own program uses the API, I don't need MCP.

**The problem.** The shop already has a web API for its orders. The developers know it well. Then somebody says "we need MCP now", and a fair question comes up: isn't that the same thing twice? **No. The API is made for developers, and the MCP server makes it usable for AI apps.** It uses the API inside.

**An everyday example.** Think of a hotel. In the cellar there is a technical room with many switches and pipes. The technicians know what each one does, because they have learned it. The guest doesn't go there. The guest goes to **reception** and says: "It is too cold in my room." Reception knows what to do in the cellar. The technical room is still needed, but it is the wrong place for a guest.

**Now the technical part.** Two different questions are mixed here. Let us take them one by one.

**Question 1: is the API easy to use for a model?**

**Often not.** One answer may need several calls, and the results contain codes that only the documentation explains. So the model has to call, combine and guess. It is better to do this work once in your code, inside one tool.

Here is an example. This is what the shop's API answers to `GET /orders/A17`:

```output
{
  "id": "A17",
  "status": 3,
  "carrier_id": 8,
  "sent_on": "2026-05-12"
}
```

A developer looks into the documentation. There it says that status 3 means "on its way", and that 8 is the number of the delivery company. Its name needs a second request, `GET /carriers/8`:

```output
{
  "id": 8,
  "name": "DHL",
  "active": true
}
```

A model that gets only the first answer sees a 3 and an 8. It may guess what they mean. So we write one tool that does the whole job:

```python
import httpx2
from fastmcp import FastMCP

mcp = FastMCP("Shop")
api = httpx2.AsyncClient(
    base_url="http://localhost:8655")
STATUS = {1: "ordered", 2: "packed",
          3: "on its way", 4: "delivered"}

async def get(kind, number):
    answer = await api.get(
        f"/{kind}/{number}")
    return answer.json()

@mcp.tool
async def order_status(
        order_id: str) -> str:
    """Find out where an order is."""
    order = await get("orders", order_id)
    company = await get(
        "carriers", order["carrier_id"])
    status = STATUS[order["status"]]
    return (f"{order_id}: {status} "
            f"({company['name']}, "
            f"sent {order['sent_on']})")
```

Calling this tool with `A17` gives:

```output
A17: on its way (DHL, sent 2026-05-12)
```

**What happened?** `httpx2` is a Python library for web requests. The tool sent **two** requests to the API, turned the 3 into "on its way" and the 8 into "DHL", and returned one clear line. The API didn't change at all. (Two things are left out here: what the tool does for an unknown order, see Chapter 4, and the login, see Chapter 8.)

Be honest about this step: **a normal `@tool` could do the same.** A clear tool is good design, with or without MCP.

**Question 2: how does the tool get into the AI apps?**

**Through MCP.** You can't put your own `@tool` into the code of ChatGPT or Claude Desktop. But these apps speak MCP, so you can connect your server to them. And you write the tool only once: the support team's assistant, the coding assistant and your agent all use the same one, and you correct it in one place.

(How do these apps reach your server? ChatGPT in the browser connects over the network: to a server that runs online, or through a tunnel program from OpenAI to a private one. The desktop apps of ChatGPT and Claude can also start a server on your computer.)

The two side by side:

| Question | REST API | MCP server |
|---|---|---|
| Who is it made for? | Developers who write programs | AI apps and the model inside them |
| How do you learn what it can do? | From its documentation or an API description | The app asks the server while it is running |
| Is it always the same? | No. Each API has its own addresses and fields | Within one version of MCP, a tool is listed and called in the same way on every server |
| What is one unit? | Often one record: an order, a delivery company | Best: one task, such as "where is my order?" |
| Does it need the other one? | No | Often. It uses APIs inside |

**"But my API has an OpenAPI description. A program can read that, too."** That is right, and "only MCP can describe itself" would be a wrong answer. OpenAPI describes **one API** with all its addresses. MCP fixes the **whole exchange** between an AI app and any server: ask for the list, call a tool, get the result. And many AI apps have this built in already.

There are programs that turn an OpenAPI description into an MCP server, with one tool for each operation: reading an order is one tool, and creating an order is another one. The makers of FastMCP, the library we use, warn against copying a whole API like this. They say that models do "much better" with a few tools made for tasks. Chapter 4 shows why.

**How the example fits.** The technical room is the API, reception is the MCP server, and the guest is the AI app. Reception doesn't replace the pipes. It knows which ones to use, and every guest knows how to talk to a reception.

**The limit.** If the server only copies each address of the API, the model still has to combine the answers and guess the numbers. Then you have more work and win little.

## 1.5 How does it fit with RAG, A2A, skills and LangGraph?

> [!IMPORTANT]
> **🎤 "MCP or RAG? MCP or A2A?"**
>
> They don't compete.
>
> - RAG is a method: search first, then answer with what you found.
> - MCP is a connection to other systems, so the search can be a tool on an MCP server.
> - A2A is for another agent that plans its own work.
> - I look up my order with MCP, and I give a task to the delivery company's agent with A2A.

**The problem.** These names often appear together, so it looks as if you had to choose one of them. **You don't, because each one solves a different problem.** Ask of each one: **which question does it answer?**

| Name | The question it answers |
|---|---|
| **MCP** | How does my app reach tools and data in other systems? |
| **RAG** | How does the model get the right knowledge for its answer? |
| **A2A** | How do independent agents work together? |
| **Agent Skills** | How does an agent know the steps of a task? |
| **LangGraph** | In which order do the steps of my agent run, and what is saved? |

Interviewers like to ask about the borders:

**MCP and RAG.** MCP says nothing about how to search well. But the search can be a tool on an MCP server, for example `search_shop_rules`. Then RAG is the method, and MCP is the way to reach it. So "MCP replaces RAG" is wrong.

**MCP and A2A.** A2A (Agent2Agent) is an open protocol for communication between agents. The test is: **who plans?** With MCP, your agent plans, and the tool carries out one step. With A2A, you hand over a task, and the other agent decides by itself how to do it. (You can also hide an agent behind an MCP tool. For your agent this is still a normal tool call: inputs go in, a result comes back.)

**MCP and Agent Skills.** A skill is a folder with a file named `SKILL.md`. It says when to use the skill and what to do, step by step. MCP gives the agent **hands**, a skill gives it **instructions**.

**MCP and LangGraph.** LangGraph runs the steps **inside** your app. MCP connects the app with the **outside**. A step in your graph can call an MCP tool.

**All five in one case.** A customer writes: "My parcel A17 arrived broken." LangGraph runs the steps and saves where we are. A skill says how the shop handles damage. An MCP tool looks up the order. RAG finds the right paragraph in the return rules. And with A2A, our agent asks the agent of the delivery company to look into the case.

**The limit.** Few projects need all of this. An assistant that only answers from documents needs RAG, and maybe nothing else from this list.

## 1.6 When should I not use MCP?

> [!IMPORTANT]
> **🎤 "When would you not use MCP?"**
>
> When there is only one app, and I own both the app and the tool.
>
> - Then a normal function is simpler: no second program, no connection, no extra login.
> - I would also not use it when no model has to choose, because then I simply call the API.
> - And for coding agents that already work in a terminal, a command line tool can be better.
> - MCP pays off when several apps share a tool, or when I can't change the code of the app.

If you can name the costs of MCP, you show that you have thought about it and not only heard about it.

**The problem.** An MCP server is never free. You get a second program that must be started, updated and watched. If it runs online and its data is not public, it needs a login.

There is also a cost that is easy to miss.

- Normally, every tool that you give to a model uses tokens, because its name, description and inputs are sent as text. A normal `@tool` costs the same.
- But with MCP it adds up faster: you connect one server and may get fifty tools at once.
- For a handful of tools this is fine. For hundreds, the official guide says that the definitions alone can take up most of the context window.

**What do you do with hundreds of tools?** Connect only the servers that the task needs, or let the app search: the model first gets one search tool, and the full description of a tool is loaded only when it is needed. Chapter 10 shows this.

To decide, ask these questions in this order:

```mermaid
%%{init: {"themeVariables": {"fontSize": "20px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A{Must a model<br/>choose?} -->|no| A1[Call the API<br/>in your code]
    A -->|yes| B{Good server<br/>exists?}
    B -->|yes| B1[Use it]
    B -->|no| C{Several apps, or<br/>one you can't<br/>change?}
    C -->|yes| C1[Build an<br/>MCP server]
    C -->|no| C2[Normal tool,<br/>#64;tool]
```

*This picture is my advice, not an official rule. For a coding agent with a terminal, also look at a command line tool, see case 3 below.*

**Three cases where something else is better:**

1. **The step always happens.** Every night, your program loads all new orders. No model has to decide anything. Call the API from your code. An AI in the middle only makes it slower and less certain
2. **One agent, one tool, one team.** Your LangChain agent needs a function that calculates the delivery costs. Nobody else needs it. Write a `@tool`. You can move the function to an MCP server later, as you saw in 1.3: the function itself stays the same
3. **A coding agent with a terminal.** Such an agent can run command line programs by itself. Two reports from practice:
   - The makers of the **Playwright** server, which controls a browser, write that coding agents may be better off with their command line tool, because it needs fewer tokens
   - An engineer at **Sierra** writes about GitHub's MCP server: agents spent a lot of time looking through its hundreds of tools, and large answers filled the context. Agents know the command line tool `gh` well from their training, so for this job they got `gh`, with a key that can only read

**The other side is just as important.**

- The same engineer helped to build an MCP gateway for the company, one shared entrance to many servers.
- So the lesson is not "MCP is bad". For one job it didn't fit, and for many others it did.
- A command line tool also has weak points. The agent needs a terminal and a login on that computer, and a chat app for the support team usually has neither.
- And with one MCP server, the company has one place where it can check who may do what.

**When does MCP pay off?** If at least one of these is true:

- **Several apps** need the same system, such as the three apps in 1.1
- **You can't change the app**, such as ChatGPT or Claude Desktop
- **Another team or company already offers an MCP server.** Then you use it and don't write the tool again. If they offer only an API, a `@tool` that calls the API is enough for one agent

**A good sentence for the interview:** *"I start with a normal tool, and I move it to an MCP server when a second app needs it."*

## 1.7 Why do so many tutorials look different?

> [!IMPORTANT]
> **🎤 "Which version of MCP do you use, and what changed?"**
>
> The current version is 2026-07-28, and its biggest change is that MCP is stateless now.
>
> - Before, client and server first introduced themselves, and then the server remembered the client.
> - Now each request says by itself which version it uses and what the client can do.
> - So any copy of a server can answer it, which makes it easier to run online.
> - In Python I would use FastMCP 4, because it serves old and new clients.

**The problem.** You search for "MCP server Python", copy an example, and the first line already fails. This line is from version 1 of the official package:

```python
from mcp.server.fastmcp import FastMCP
```

With version 2 installed, this happens:

```output
ModuleNotFoundError: No module named
'mcp.server.fastmcp'. This is mcp 2.x,
where FastMCP was renamed to MCPServer ...
or pin 'mcp<2' to keep running v1 code.
```

You did nothing wrong. The example is older than your package. There are **two** separate reasons why examples look so different:

| What changed? | Old | New |
|---|---|---|
| **1. The protocol:** how client and server talk | With a handshake | Version 2026-07-28, without one |
| **2. The Python package** `mcp`: the names in the code | Version 1, class `FastMCP` | Version 2, class `MCPServer` |

### Reason 1: the protocol itself changed

In July 2026, MCP changed the way in which client and server talk.

**An everyday example.** The old way is a **phone call**. First you say hello and who you are, then the line stays open, and the other side remembers what you said a minute ago. The new way is a **letter**. Each letter must say who writes and what it is about, because the person who opens it may not know the letter before.

**In technical terms:**

- **Old way.** The client starts with a message called `initialize`. Both sides tell each other their version and what they can do. This is the **handshake**. After that they usually share a **session** over the network: the server remembers the client
- **New way.** There is no `initialize` and no session in the protocol. **Every request** says which version it uses and what the client can do. The word for this is **stateless**: the server needs nothing from earlier requests to answer this one

**The same as two pictures.** The server runs as two copies, A and B. First the old way:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant A as Copy A
    participant C as Client
    participant B as Copy B
    C->>A: initialize
    A-->>C: session 7
    Note over A: knows 7
    C->>A: tool, 7
    A-->>C: result
    C->>B: tool, 7
    B-->>C: error
```

Read it from top to bottom. The handshake goes to copy A, and A remembers session 7. The next request with this number goes well. But the last one lands on copy B, and B has never heard of session 7. So there is an error.

Now the new way:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant A as Copy A
    participant C as Client
    participant B as Copy B
    C->>A: tool + who I am
    A-->>C: result
    C->>B: tool + who I am
    B-->>C: result
```

There is no handshake and no session. "Who I am" stands for the version and what the client can do, and it is in each request. So copy B can answer, although it has never seen this client.

**Why is that good?** Because any copy of the server can answer any request. A busy server runs as several copies, so that they share the work. With a session, a client must always come back to the copy that remembers it. If each request is complete, it doesn't matter which copy gets it, as long as all copies reach the same data, such as the orders.

**Three questions that follow from this:**

- **How does the client learn what the server can do?** It can ask with `server/discover`. This replaces what the handshake did
- **What about a shopping cart?** The server creates an ID for the cart and gives it back as a result. From then on, the ID is a normal input of the cart tools, so the model passes it on with each call. Chapter 6 shows it
- **Can the connection still stay open?** Yes. But the server must not use it to remember who said what

**All versions at a glance.** Versions of MCP have a date as a name. There are five:

| Version | One thing it brought | Start |
|---|---|---|
| 2024-11-05 | The first version | handshake |
| 2025-03-26 | Streamable HTTP for the network | handshake |
| 2025-06-18 | A tool can ask the user something | handshake |
| 2025-11-25 | Tasks for long work, as a test. Today they are an extra part, an extension | handshake |
| **2026-07-28** | **Stateless. The current version** | **none** |

You don't need to learn the middle column by heart. If you see old examples with **sampling** or **roots**, two older features: new servers should not use them any more, and FastMCP 4 has removed its functions for them. Chapter 5 says what they were.

**Is the old way dead?** No. Not every app changes at once. A server built with FastMCP 4 answers old and new clients. For a simple tool like ours, you don't have to do anything for that. A tool that asks the user something, or a server with several copies, needs more care. Chapters 5 and 7 show it.

### Reason 2: two Python packages with almost the same name

For a long time, two packages had a class with the same name, `FastMCP`: the official package `mcp`, and the separate project `fastmcp`. In version 2 of the official package, the class is now called `MCPServer`.

The `import` line tells you which one you have.

**Old:** the package `mcp`, version 1. It fails with version 2, and it knows only the protocol versions with a handshake:

```python
from mcp.server.fastmcp import FastMCP
```

**The official package today:** `mcp`, version 2:

```python
from mcp.server import MCPServer
```

**FastMCP, its own project:** the package `fastmcp`. **This book uses it:**

```python
from fastmcp import FastMCP
```

Both are an **SDK**: a package of ready-made code, so that you don't have to write the MCP messages yourself. FastMCP uses the official one inside.

**Why FastMCP?** This is my choice, for two reasons. You write little code for a server. And LangChain's `MCPAdapter` is built on FastMCP as well, so you learn one library and not two. The book uses version 4.2 of FastMCP.

**How to check a tutorial quickly:**

- **The import line.** `mcp.server.fastmcp` means version 1 of the official package
- **The message `initialize`, or `Mcp-Session-Id`, the name of the old session's ID.** Then it probably explains the old way
- **"SSE" as the way to connect over the network.** That is older still. It was replaced by Streamable HTTP. Chapter 3 explains both
- **The date.** The new version became official on 28 July 2026, and a public preview came out in May 2026. An older text most likely shows the old way. A newer one can still show it, too

An old tutorial is not worthless. What it says about good tools and descriptions can still help you. Be careful with what it says about connections.

## What to remember

- **MCP is a protocol**, a set of rules for messages between AI apps and other systems. It turns N×M connectors into N+M
- **Host, client, server.** The model is none of the three. It only says what it wants, and the host acts
- **Function calling** is between model and app. **MCP** is between app and server. You use both together
- **The API stays.** The MCP server is a layer on top, made for tasks and not for records
- **RAG, A2A, skills and LangGraph** answer other questions and can work together with MCP
- **Use it** when several apps need a tool, or when you can't change the app. Otherwise a `@tool` or a plain API call is simpler
- **2026-07-28** is the current version. It is stateless: no handshake, no sessions

## Check yourself

Try to answer aloud before you open an answer.

<details class="qa"><summary>A colleague says: "The LLM calls the MCP server." What do you answer?</summary>

- Not directly. The model only returns a wish: the tool's name and the inputs
- The host decides whether to do it, and the client inside the host sends the message
- That is why the host is the right place to ask the user for permission

</details>

<details class="qa"><summary>Your company has 5 AI apps and 8 systems. How many pieces of work with and without MCP?</summary>

- Without a standard: up to 5 × 8 = 40 connectors
- With MCP: 8 servers, plus 5 apps that speak MCP, so 13
- Many apps speak MCP already. Then mostly the 8 servers are left

</details>

<details class="qa"><summary>Your team has one LangChain agent and wants to add a tool that calculates delivery costs. MCP or not?</summary>

- Not now. A normal `@tool` is enough
- If a second app needs it later, move the same function to an MCP server

</details>

<details class="qa"><summary>Does an MCP server replace your REST API?</summary>

- No. The server usually calls the API inside
- Other programs go on using the API directly
- The server offers tasks such as "where is my order?", and not every single address of the API

</details>

<details class="qa"><summary>A supplier offers an MCP server, another one offers an A2A agent. How do you explain the difference?</summary>

- The MCP server offers tools: our agent plans, and each tool carries out one step
- The A2A agent is a partner: we give it a task, and it plans by itself how to do it
- Our agent can use both

</details>

<details class="qa"><summary>MCP has no sessions any more. How can a server handle a shopping cart?</summary>

- The server creates an ID for the cart and returns it as a result
- The ID is a normal input of the cart tools. The model passes it on with each later call
- The server must still check that the cart belongs to this user

</details>

## How this chapter was checked

**Run on 31 December 2026** with FastMCP 4.2.12, MCP SDK 2.4.1 and Python 3.13; the LangChain part with LangChain 1.7.1:

- the tool as `@tool` and on the MCP server, the call without an AI, the comparison, and one agent with both kinds of tools (1.3). In this last test the model's answers were fixed, and no real AI was used. FastMCP also prints a start message, and I left it out
- the two messages in 1.2. They were recorded during a real call, and I left out some fields
- the small web API and the tool on top of it (1.4)
- the old import line and its error (1.7). I changed the line breaks and shortened the text at the three dots

**Read in the official sources:** the MCP pages on introduction, architecture, versions and SDKs; the pages of FastMCP, the Python SDK, LangChain, LangGraph, A2A and Agent Skills; Anthropic's two announcements.

**My own advice, not an official rule:** the test "who plans?" in 1.5, the decision picture and the three cases in 1.6, the choice of FastMCP and the quick check of tutorials in 1.7. The everyday examples are mine, too.

**Reports of single companies:** what Playwright and Sierra write in 1.6 is their experience, not a general measurement.

## Sources

- [What is MCP?](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro) · [Architecture](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture) · [Design principles](https://modelcontextprotocol.io/specification/2026-07-28/architecture) · [Versions](https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning) · [Changes in 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [Many tools: client best practices](https://modelcontextprotocol.io/docs/2026-07-28/develop/clients/client-best-practices)
- Anthropic: [Introducing MCP](https://www.anthropic.com/news/model-context-protocol) · [Donating MCP](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation)
- [MCPServer and FastMCP](https://py.sdk.modelcontextprotocol.io/fastmcp/) · [FastMCP: questions and answers](https://gofastmcp.com/docs/more/faq) · [FastMCP and OpenAPI](https://gofastmcp.com/docs/integrations/openapi)
- [OpenAI: function calling](https://developers.openai.com/api/docs/guides/function-calling) · [OpenAI: MCP in ChatGPT](https://learn.chatgpt.com/docs/extend/mcp) · [OpenAI: tunnel to private MCP servers](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels) · [LangChain: MCP](https://docs.langchain.com/oss/python/langchain/mcp) · [LangChain: retrieval](https://docs.langchain.com/oss/python/langchain/retrieval) · [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview)
- [A2A and MCP](https://github.com/a2aproject/A2A/blob/main/docs/topics/a2a-and-mcp.md) · [Agent Skills](https://agentskills.io/home)
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) · [Sierra: MCP gateway diary](https://blog.persistent.info/2026/07/sierra-mcp-gateway-dev-diary.html)
