# Chapter 1: What is LangChain, and do I need it? (overview)

*You have heard the name, and maybe you have seen ten different tutorials. This chapter shows what LangChain does for you, what an agent is, and when you are better off without either of them.*

> [!NOTE]
> **How to read this chapter**
> - Each section starts with 🎤: a short answer that you can give when somebody asks you. The explanation comes after it
> - The example in the whole book is an **assistant for the employees of a company**. They write things such as "How many days of leave do I have left? Take Friday off for me."
> - You don't need to run the code. Every output that you see comes from a real run, sometimes with shorter lines so that it fits on a phone. Where a model had to answer, I used prepared answers and no real AI, and I say so
> - You need to know Python, and that a large language model (LLM) gets a text and returns a text. Everything else is explained

## 1.1 What problem does LangChain solve?

> [!IMPORTANT]
> **🎤 "What is LangChain, and why would you use it?"**
>
> LangChain is an open-source framework for applications with language models. It solves two problems.
>
> - Each provider has its own API, and LangChain gives me one way to use them all.
> - And every agent needs the same loop: ask the model, run the tool it wants, and ask again. LangChain has this loop ready, and I can add my own rules to it.
> - So I can change the model with little code, but I still have to test the answers again.

**The problem.** Your company wants an assistant for its employees. You take a model from OpenAI, and it works. (A company that offers models is called a **provider**.) Three months later, somebody asks: "Can we try Claude?" How much of your code do you have to change? **Everything that builds a request or reads an answer.** If you were careful, that is one file. But you must write this translation yourself, and maintain it.

And there is a second job that has nothing to do with your company: the loop that lets the model use your functions.

So there are **two problems**:

1. **Each provider speaks its own language.** The same request looks different at OpenAI and at Anthropic
2. **Everybody writes the same loop.** The model asks for a function, your code runs it, and the model continues

A ready-made solution for such common jobs is called a **framework**: it brings the frame, and you fill in your part.

**An everyday example.** You rent a car on holiday. You have never driven this model, but you can drive away at once: steering wheel and pedals work as in your own car. The engines are very different, but you don't have to care. You learned *driving* once, not each single car.

**Now the technical part.** We go through both problems.

### Problem 1: each provider speaks its own language

What is really different? **Almost everything around the text: the names, and the places where things stand.** An example: a user writes "Take Friday off for me", and our assistant has a function `book_leave`. The model can't run it. It can only *ask* for it. In LangChain, this request always looks the same:

```output
{
  "type": "tool_call",
  "name": "book_leave",
  "args": {"day": "Friday"},
  "id": "call_1"
}
```

I gave exactly this to LangChain and looked at what it makes out of it for each provider. For OpenAI:

```output
{
  "type": "function_call",
  "name": "book_leave",
  "arguments": "{\"day\": \"Friday\"}",
  "call_id": "call_1"
}
```

And for Anthropic:

```output
{
  "type": "tool_use",
  "name": "book_leave",
  "input": {"day": "Friday"},
  "id": "call_1"
}
```

**What do you see?** All three say: "Please run `book_leave` for Friday." But OpenAI calls it `function_call`, and Anthropic calls it `tool_use`. At OpenAI, the value "Friday" sits in a *text* that contains JSON. At Anthropic, it is a real object. So code that reads one of them fails with the other.

It goes on like this:

| What | OpenAI | Anthropic |
|---|---|---|
| You describe which inputs a function has | `parameters` | `input_schema` |
| You send back the result | `function_call_output` | `tool_result`, inside a user message |
| In the result, you name the request that it answers | `call_id` | `tool_use_id` |

This is where LangChain helps:

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    Y["Your code"] -->|one form| L["LangChain"]
    L --> O["langchain-openai"]
    L --> A["langchain-anthropic"]
    O -->|function_call| P["OpenAI"]
    A -->|tool_use| Q["Anthropic"]
```

In LangChain you write your code for the **one** form at the top. A small package for each provider translates it: `langchain-openai`, `langchain-anthropic` and so on. To change the provider, you change the name of the model, the package and the API key (your password for the provider). Your messages and functions stay the same. Chapter 2 does this step by step.

### Problem 2: everybody writes the same loop

Somebody must read the request of the model, run the function, give the result back and ask the model again. That happens until the model needs nothing more:

1. Send the question and the list of functions to the model
2. Does it want a function? Then run it, add the result, and go back to step 1
3. Does it answer with text? Then you are finished

A first version is short, and in [Chapter 4](04-build-my-first-agent.md) you write it yourself. The real work is everything that can happen on the way. LangChain's loop is called `create_agent`. **Does it solve all of this alone? No. It has a ready part for each case, but you must switch most of them on:**

| What happens | `create_agent` alone | What you add |
|---|---|---|
| A function crashes, for example because the database is down | The whole run stops with an error | Your own error handling (5.1) |
| The model never stops | The loop ends only after about 5,000 model calls | A call limit (8.3) |
| A person must say yes first | It doesn't ask | *Human-in-the-loop* and a checkpointer (9.6) |
| The server restarts | The run is lost | A *checkpointer*: it saves each step, so that you can start the run again from there (8.5) |
| The answer should appear word by word | It can do that | You ask for *streaming* (10.1) |

The first two rows are from my own test. The 5,000 are worth remembering, because you pay for each model call. The additions in the first three rows step into the loop. LangChain calls such parts **middleware**, and Chapter 5 is about them.

### Couldn't I write that myself?

**Yes, and for the first problem alone, that is a good way.** There are also finished solutions only for it, such as **LiteLLM**: one form for more than 100 models, as a library or as a central server (a *gateway*). If you only need that, you don't need LangChain. LangChain pays off when you want both: one form for the models *and* the loop with its ready parts.

**How the example fits.** The steering wheel and the pedals are LangChain's one form, and the engines are the providers. The package `langchain-openai` connects the pedal to this one engine.

**The limit.** A rental car has buttons that your own car doesn't have. If you use a special feature of one provider, you write code for exactly this provider, and a change isn't easy any more. Also, the same prompt can work well with one model and badly with another. LangChain makes the change in the *code* small. You must still test the *answers*.

## 1.2 What is an agent, and what isn't one?

> [!IMPORTANT]
> **🎤 "What is the difference between an agent and a workflow?"**
>
> The question is who decides what happens next.
>
> - In a workflow, my code decides: the steps are fixed, and a model may do some of them.
> - In an agent, the model decides: it uses tools in a loop until the task is done.
> - So an agent can handle requests that I didn't foresee. But it's harder to predict, and more expensive, because each round is another model call.
> - If I can write down the steps, I use a workflow. Reading sick notes is a workflow for me, and free questions about leave are an agent.

**The problem.** Today almost everything is called an "agent": a chatbot, a script with a model in it, a program that sorts mails. Then your boss says "build an agent", and you don't know what they expect. What makes a program an agent? **That the model chooses the next step, and not your code.**

**An everyday example.** You want to get to the airport.

- You ask somebody at the bus stop, and they tell you the way. You get **one answer**, and the rest is your job
- You take the **bus**. The stops are fixed. That is cheap, and you know when you arrive. But if the road is closed, the bus has a problem
- You take a **taxi** and only say: "To the airport." The driver chooses the way, sees the closed road and turns around. That costs more, and you don't know before which way they will take

**Now the technical part.** These three kinds have names:

| Kind | Who chooses the next step? | In our company |
|---|---|---|
| **Single call** | There is no next step | "Make this mail friendlier" |
| **Workflow** | Your code | Each sick note: read it, save the dates, tell the boss |
| **Agent** | The model | Employees write *anything* about leave, pay and rules |

### The parts of an agent

An agent needs three things: a **model**, some **tools** and the **loop** around them. A **tool** is a function that the model may ask for. Our assistant gets two of them:

```python
from langchain.tools import tool

@tool
def leave_days() -> str:
    """Days of leave the user has."""
    return "3 days left"

@tool
def book_leave(day: str) -> str:
    """Book one day of leave."""
    return f"booked: {day}"
```

`@tool` turns a normal Python function into a tool. The model never sees the code inside. It sees the name, the inputs and the text in `"""`, and from these it decides whether it needs the tool.

(The tools return fixed texts here. A real one would ask the personnel system, and it must know *who* is asking. That comes in 4.7.)

And this is the agent:

```python
from langchain.agents import create_agent

agent = create_agent(
    model=model,
    tools=[leave_days, book_leave],
    system_prompt="You help employees.",
)
```

- `model` is the connection to a language model, for example from OpenAI. How you create it comes in 2.1
- `tools` is the list of functions
- `system_prompt` contains your instructions

Look for what is **missing**: there is no order in this code. Nowhere does it say "first check the days, then book".

### The same agent takes three different paths

This is how you ask it something:

```python
result = agent.invoke({"messages": [
    {"role": "user",
     "content": "Thank you!"}]})
```

`invoke` means "run it once". In `result` you find everything that happened. I did this with three messages and printed each step. First a question:

```output
human: How many days of leave do I
       have left?
model wants: leave_days
tool:  3 days left
ai:    You have 3 days left.
```

`human` is the user. In the second line, the model asks for a tool. `tool` is the result of your function, and `ai` is the answer. Now a task with a condition:

```output
human: Take Friday off for me, if I
       have enough days.
model wants: leave_days
tool:  3 days left
model wants: book_leave
             day = Friday
tool:  booked: Friday
ai:    Done. Friday is booked, and
       2 days are left.
```

And a short message:

```output
human: Thank you!
ai:    You're welcome.
```

**What happened?** The model chose the tools each time: one, then two, then none. I didn't change the code.

Now an honest question: couldn't you write down the steps of the second message, first check, then book? **Yes. For this one request, a workflow would be enough.** But your code doesn't know *which* message comes next. It may be a question, a booking, both together, or a "thank you". The agent is worth its price because the same few lines handle all of them.

The second message also shows the price. Two tools, one after the other, meant **three** model calls: one that asks for the days, one that books, and one that writes the answer. And each call sends the whole chat again.

You can count the three calls here. They are the three solid arrows to the model:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant M as Model
    participant A as Agent loop
    participant T as Tools
    A->>M: 1 question
    M-->>A: leave_days
    A->>T: leave_days
    T-->>A: 3 days left
    A->>M: 2 all + result
    M-->>A: book_leave
    A->>T: book Friday
    T-->>A: booked
    A->>M: 3 all + result
    M-->>A: Done.
```

**Is this booking safe? No, not yet.** Here only the *model* looks at "if I have enough days". `book_leave` books everything that it is asked for. A model can make a mistake, or a user can talk it into something. So the rule belongs in your code: `book_leave` itself must check the days and refuse. Remember this sentence for interviews: **the model proposes, your code decides.** Chapter 4 and Chapter 9 come back to it.

(So that you see the same result each time, I prepared the answers of the model here. A real model may choose differently. That is the strength of an agent, and also its risk.)

This is the loop behind it:

```mermaid
flowchart TD
    Q[Message of<br/>the user] --> M{Model:<br/>do I need<br/>a tool?}
    M -->|yes| T[Your code runs<br/>the tool]
    T -->|result| M
    M -->|no| A[Answer]
```

*The arrow from the tool back to the model is the loop. The model sees the result and decides again.*

### What is *not* the difference

- **"It remembers the chat."** A simple chatbot can do that, too
- **"It uses tools."** A workflow can also call functions. The question is who decides *which one* and *when*
- **"It answers from our documents."** If your code always searches first and then asks the model, it is a workflow. If the model decides whether and what to search, it is an agent
- **"A model decides something in it."** A model sorts mails into three groups, and your code has a fixed path for each group. That is normally still a workflow, because you wrote all the paths

You will also hear the word **harness**. LangChain's documentation writes "Agent = Model + Harness". It simply means everything around the model: the prompt, the tools, the loop and your rules in it.

**How the example fits.** The person at the bus stop is the single call, the bus is the workflow, and the taxi driver is the model in an agent. You give the driver a goal and not a list of streets.

**The limit.** In practice, there is no sharp border. A good system is often a workflow in which *one* step is an agent: the taxi only for the part of the way where no bus goes. Chapter 11 builds such a mixture.

## 1.3 LangChain, LangGraph, Deep Agents, LangSmith: who does what?

> [!IMPORTANT]
> **🎤 "What is the difference between LangChain and LangGraph?"**
>
> They aren't rivals, they are layers.
>
> - LangGraph is the lower one: it runs steps, saves the progress, and can pause and continue.
> - LangChain is built on top of it and gives me the ready agent loop and one form for all models.
> - I start with LangChain. I go down to LangGraph when the normal loop doesn't fit: when I set the order of the steps myself, and the run has to wait, branch or survive a restart.

If they ask for the others, add: "Deep Agents is one layer higher, for long tasks with files and subagents. LangSmith is a platform beside them that shows and tests what the agent did."

**The problem.** Four names, one company, and each tutorial uses another one. Do you have to choose one of them? **Mostly not.** Three of them are built on top of each other, and if you use the upper one, you use the lower ones, too. The fourth stands beside them.

**An everyday example.** Think of a house. **LangGraph** is the foundation with the pipes and the electricity: nobody sees it, but nothing works without it. **LangChain** is the finished house: you can move in, and you can still change the rooms. **Deep Agents** is the furnished house for a long stay. And **LangSmith** is the inspector with a camera: nobody lives in it, but it shows you where the water comes through.

**Now the technical part.** This is how they fit together:

```mermaid
flowchart TD
    D[<b>Deep Agents</b><br/>files, subagents,<br/>long tasks] --> C[<b>LangChain</b><br/>agent loop,<br/>one form for<br/>all models]
    C --> G[<b>LangGraph</b><br/>runs steps, saves,<br/>pauses, continues]
    S[<b>LangSmith</b><br/>shows and tests<br/>what happened]
    S -.- D
    S -.- C
    S -.- G
```

*An arrow means "is built on". The dotted lines mean "can watch it". A **subagent** is a helper agent that gets one part of the work.*

You can see the lower layer yourself. I asked for the type of the agent from 1.2:

```python
print(type(agent))
```

```output
<class 'langgraph.graph.state
.CompiledStateGraph'>
```

So the "LangChain agent" *is* a LangGraph program. A **graph** is a plan of steps and of the connections between them: after this step comes that one. When you install `langchain`, `langgraph` is installed with it. That is why "LangChain or LangGraph?" is the wrong question. The right one is: **on which level do I write my code?** Usually on the highest one that still lets you do what you need:

| | What you write | Take it if |
|---|---|---|
| **Plain Python** | Functions, one after the other | A few fixed steps, finished in seconds |
| **LangChain** | Model, tools, prompt, your rules | The normal loop fits: a model that uses tools |
| **LangGraph** | Each step and each connection | You need your own order of steps, with waiting, branches or agents in between |
| **Deep Agents** | The goal, the tools, some settings | Long tasks with files and helpers, such as research or coding |

### When do I really need to write LangGraph myself?

**When you set the order yourself, and plain Python isn't enough for it any more.** That is the case when the run must wait for days and survive a restart, when it has many branches or steps at the same time, or when you mix fixed steps with agents. Look at three cases:

- **A sick note is read, saved and reported.** It takes some seconds. Normal Python functions are enough, and one of them calls a model. You need neither LangChain's agent nor LangGraph
- **Employees ask anything, and a booking needs a yes from the boss.** The normal agent loop fits. LangChain has a ready part for the yes, and with a checkpointer the agent can wait for it (9.6)
- **A leave request goes to the boss, two days later to the personnel department, and then into the calendar.** You fix the order, the run waits for days, and the server may restart in between. This is a job for LangGraph (Chapter 11)

### And LangSmith?

**It shows you what your agent did.** You send it the steps of your program, and a web page shows each model call and each tool call, with texts, time and cost. This record of a run is called a **trace**, and the recording is called **tracing**. You can also test your agent there. Three things are important:

- It is a commercial product, and the platform isn't open source. LangChain, LangGraph and Deep Agents are
- You don't *need* it. Your agent runs without it, and there are other tools for the same job (Chapter 12)
- It also works with agents that aren't built with LangChain

Under the same name, the company also offers a service that *runs* agents for you. So if somebody says "we use LangSmith", ask which part they mean.

### Where should I start?

**With LangChain, if you want to understand and adapt your agent.** That is my advice, and this book does it. The documentation agrees that you don't need to know LangGraph for it. But it also names another start: the ready Deep Agents, or a service that runs them for you, if you want to have much finished at once.

**The limit.** A higher layer isn't a better one. It decides more for you. That is good as long as you want the same as its makers.

## 1.4 When should I not use LangChain, or not build an agent?

> [!IMPORTANT]
> **🎤 "When would you not use LangChain?"**
>
> - When I have simple calls to one provider. Then the provider's own library is enough, and I have one layer fewer.
> - And I don't build an agent if I can write down the steps, because normal code is cheaper and easier to predict.
> - I use LangChain when I need an agent with approvals, limits or saved chats around it, and I don't want to depend on one provider.

An interviewer doesn't want to hear praise here. They want to hear that you can say no.

**The problem.** You have learned a new tool, and now everything looks like a task for it. But an agent that nobody needs is slow, expensive and hard to test. So how do you decide? **Take the simplest thing that does the job, and go one step up only when it isn't enough.** The steps are: normal code, one model call, a workflow, an agent.

**Now the technical part.** There are two questions, and you answer them separately.

### Question 1: do I need an agent?

**Only if you can't write down the steps beforehand.** Anthropic, the company behind Claude, gives the same advice: look for the simplest solution, and make it more complex only when you need to. It may mean that you don't build an agent at all. This is the way to the answer. You stop at the first "yes":

```mermaid
%%{init: {"themeVariables": {"fontSize": "20px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A{"Works without<br/>understanding<br/>a text?"} -->|yes| A1["Normal code"]
    A -->|no| B{"Is one answer<br/>enough?"}
    B -->|yes| B1["One model call"]
    B -->|no| C{"Can you write<br/>down the steps?"}
    C -->|yes| C1["Workflow"]
    C -->|no| C2["Agent"]
```

Look at four requests from our company:

| The request | What you need | Why |
|---|---|---|
| "Each Monday, send a list of who is on leave" | Normal code, no AI | Nobody has to understand a text |
| "Translate this notice into English" | One model call | No steps, no tools |
| "Each sick note: read it, save the dates, tell the boss" | A workflow | The steps are always the same |
| "Employees ask anything about leave, pay and rules" | An agent | You can't know the questions before |

In the third case, a model *reads* the note, and your code does the rest. The steps are always the same, but the reading can still be wrong. So your code checks the dates before it saves them. Many projects that are called "agent" are really this.

### Question 2: do I need LangChain?

**Yes, if you want an agent with things around its loop, and you don't want to depend on one provider.** "Things around the loop" are approvals by a person, limits, saved chats, or hiding personal data from the model.

If only a part of this is true, something smaller is often enough:

- **Simple calls to one provider:** take the provider's own library
- **Several providers, but no agent:** a small library such as LiteLLM (see 1.1)
- **A small agent, and you stay with one provider:** look at the provider's own agent library first. OpenAI, Anthropic and Google each offer one, and they have approvals and saved chats, too
- **Your product is mostly searching in documents:** compare with LlamaIndex

So why not always the provider's library? Because no single part is special in LangChain. Its strength is the combination: many providers, a loop that you can change at every point, and LangGraph below it when the loop isn't enough.

### What do people criticize, and is it still true?

**Three things: too many layers, too big, and updates that break something. The first is still true, and the other two are much better now.**

| The complaint | Today |
|---|---|
| "Too many layers. I can't see what is sent to the model" | Still a layer. But tracing shows you the messages and tools of each call |
| "Too big. There are five ways for everything" | Much better. The old parts are in another package, and in `langchain` itself there is one way to an agent |
| "Each update breaks my code" | Much better, but not perfect (see below) |

The makers know this criticism. When version 1.0 came out in October 2025, they wrote that they had heard from users for three years that LangChain's abstractions "were sometimes too heavy", and that they took it seriously. (An *abstraction* is a simple cover over something complicated.) And Anthropic gives a good rule for every framework: understand the code below it, because the layers can hide your prompts and make errors harder to find.

**Can you trust updates?** Mostly. The promise is: the public functions of `langchain` and `langchain-core` don't break before version 2.0.

But there are exceptions.

- Version 1.5 no longer runs on Python 3.10.
- Parts marked as *beta*, which means "not finished yet", may change at any time, and that has already happened.
- And Deep Agents is still at 0.x, so the promise doesn't cover it.

So write exact versions into your project, and read the list of changes before you update.

**Does anybody use it in production?** Yes. One example is close to our own: Rippling, a company for HR and payroll software, runs its assistant on Deep Agents, which is built on LangChain. A customer story from June 2026 says that it is in production. The story is on LangChain's own website, so it shows that LangChain is *used*, and not that it is the best choice for you.

### What else is there?

**Several good frameworks, and no clear winner.** These are the names that you should have heard:

| Name | Look at it if |
|---|---|
| **LlamaIndex** | Searching your own documents is the main thing |
| **OpenAI Agents SDK** | You work mostly with OpenAI's models |
| **Claude Agent SDK** | You work with Claude, and your agent needs files and commands |
| **Google ADK** | You work mostly with Google |
| **Microsoft Agent Framework** | Your company builds with Microsoft, for example in .NET |
| **CrewAI** | You want a team of agents with roles |
| **Pydantic AI** | You want strict Python types for everything |

Several of them can also use models of other providers. So "only LangChain can change the model" would be a wrong answer. I read their start pages, but I didn't build with all of them.

**How do I choose, then?** My advice: first look at what your team uses already. A framework that three colleagues know is worth more than one with a slightly better list of features. Then build the hardest part of your project in two of them, for one day each.

**The limit.** A small project often grows, and then a move is work. It gets easier if your own functions know nothing about LangChain. Keep the real work, for example booking a day, in normal Python functions, and put `@tool` only on a thin one around them.

## 1.5 Why do so many tutorials look different?

> [!IMPORTANT]
> **🎤 "Why do LangChain tutorials look so different from each other?"**
>
> Because the recommended way to build has changed twice since 2022.
>
> - First there were ready-made classes such as `AgentExecutor`. Then came the pipe style, where I connect the steps myself.
> - Since version 1.0, in October 2025, the standard for agents is `create_agent`.
> - The old classes were moved to another package, and I wouldn't start anything new with them.
> - The pipe style still works.

**The problem.** You copy an example from a blog, and the first line fails:

```python
from langchain.chains import LLMChain
```

```output
ModuleNotFoundError: No module named
'langchain.chains'
```

Did you do something wrong? **No. The example is older than your package.** LangChain started in October 2022, a month before ChatGPT, and since then the recommended way to build has changed twice.

**These are the three styles:**

| Since | How you built | Today |
|---|---|---|
| 2022 | Ready-made chains and agents: `LLMChain`, `AgentExecutor` | Moved to `langchain-classic` |
| 2023 | Your own chain with the sign `\|` | Still works |
| 2025 | `create_agent`, with LangGraph below | The standard for agents |

A **chain** is a small workflow: fixed steps, one after the other. The name LangChain comes from it: **Lang**uage and **Chain**s. This is a chain in the second style:

```python
chain = prompt | model | parser

chain.invoke({"text": "Guten Morgen"})
```

```output
'Good morning'
```

Read the sign `|` as "then". First the `prompt` puts your text into a template ("Translate into English: …"), then the `model` answers, and then the `parser` takes only the text out of the answer. (The model's answer was prepared here, too.) You will meet this style in many projects, so you should be able to read it. Section 2.7 explains it.

**How do I recognize an old tutorial in ten seconds?** Look at the **import lines**. I tried these with LangChain 1.7.1:

| You see | Result | Instead |
|---|---|---|
| `langchain.chains` | Error | `create_agent`, or a chain with `\|` (2.7) |
| `langchain.memory` | Error | Saved chats (Chapter 6) |
| `AgentExecutor`, `initialize_agent` | Error | `create_agent` |
| `langchain.llms`, `langchain.prompts` | Error | One function for all models, `init_chat_model` (2.1) |
| `create_react_agent` from `langgraph` | Works, with a warning | `create_agent` |

The last line is a trap. Shortly before version 1.0, this function from LangGraph was the recommended way to an agent, so you find it in many good articles from 2024 and 2025. `create_agent` has replaced it. The old one works in nearly the same way, so you can still learn from these articles. But it is **deprecated**: it works for now, and it will be removed later.

Three more tips:

- **Look at the date.** Before October 2025, it is probably an old style
- **AI assistants write old code, too.** They have learned from the same old articles. So tell them the version, and check the import lines
- **You must keep an old program alive?** Install `langchain-classic` and change `langchain.chains` to `langchain_classic.chains`. I tried it with `LLMChain`: it runs, with a warning. Moving old code for good is in 12.8

**The limit.** Old doesn't mean useless. The *ideas* in old articles, such as good prompts or searching documents, are still right. Only the code around them has changed.

## What to remember

- **LangChain solves two problems:** one form for the models of all big providers, and one ready loop for agents. For the loop, you must still switch on limits, error rules and approvals
- **Agent or workflow?** Ask who decides the next step: the model or your code
- **Three layers:** Deep Agents on LangChain on LangGraph. Write LangGraph yourself when you set the order, and the run must wait, branch or survive a restart. **LangSmith** stands beside them and shows what happened
- **Start simple:** normal code, then one call, then a workflow, and an agent only if you can't write down the steps
- **LangChain pays off** when you want both: an agent with approvals, limits or saved chats, and freedom to change the provider. For less than that, take something smaller
- **The model proposes, your code decides.** Rules such as "enough days?" belong in the tool
- **The import line** shows you whether a tutorial is old. `create_agent` is the standard since version 1.0

## Check yourself

Try to answer aloud before you open an answer.

<details class="qa"><summary>Your boss wants "an agent" that reads each sick note and saves the dates. What do you answer?</summary>

- The steps are always the same: read, save, tell the boss. So it is a workflow
- A model reads the note, and normal code does the rest
- The model can read a date wrong. So the code checks the dates before it saves them

</details>

<details class="qa"><summary>A colleague says: "We use LangGraph, so we don't need LangChain." Is that right?</summary>

- It can be right. LangGraph also works without LangChain, and then you write each step yourself
- But they aren't rivals: an agent from LangChain is a LangGraph program inside
- The question is on which level you want to write your code

</details>

<details class="qa"><summary>With LangChain, can you change from OpenAI to Anthropic without any work?</summary>

- The change in the code is small: model name, package and key
- Special features of one provider don't move with you
- And you must test the answers again, because the same prompt can work differently

</details>

<details class="qa"><summary>An interviewer says: "LangChain is too complicated, nobody uses it in production." How do you react?</summary>

- Don't fight, and don't simply agree. The criticism was partly right, and the makers changed a lot because of it
- Companies do use it in production, for example Rippling, and version 1.0 is smaller and more stable
- It is still a layer. So say when you would use it, and when you would take the provider's library

</details>

<details class="qa"><summary>You find an article with AgentExecutor. Can you still learn something from it?</summary>

- The idea yes, the code no. AgentExecutor isn't in the langchain package any more
- Today the same thing is done with create_agent
- For a program that already exists, there is langchain-classic

</details>

<details class="qa"><summary>Your agent has create_agent and nothing else. What can go wrong?</summary>

- One tool fails, and the whole run stops
- The model never stops asking for tools, and you pay for thousands of calls
- Nobody has to say yes before something is booked
- There is a ready part for each of these, but you must switch it on

</details>

## How this chapter was checked

**Run on 1 January 2027** with LangChain 1.7.1, LangGraph 1.3.6, `langchain-openai` 1.8.11, `langchain-anthropic` 1.9.3 and Python 3.13:

- the three forms in 1.1. I printed the two requests before sending. Nothing was sent, because I have no key here. OpenAI's form is the one of its newer interface, the *Responses API*, which LangChain uses for the model `gpt-6.1-sol` as soon as it gets functions. In other cases it uses the older one, *Chat Completions*, and that looks different again
- a tool that fails, and a model that never stops (1.1).
- the agent in 1.2 with its three ways, and the chain in 1.5. **The answers of the model were prepared**
- the type of the agent in 1.3, and that Deep Agents 0.7.58 builds on `create_agent`
- each import line in 1.5, and `LLMChain` with `langchain-classic`

**Read in the official sources:** LangChain's pages on overview, philosophy and history, products, agents, version 1.0, migration and release policy; the announcement of version 1.0; Anthropic's article on building agents; the start pages of LiteLLM and of the frameworks in 1.4; LangChain's story about Rippling; the pages on tools, human-in-the-loop, streaming and saving for the last three rows of the table in 1.1.

**My own advice, not an official rule:** where to start and the three cases for LangGraph (1.3), the four requests, the answer to "do I need LangChain?" and the table of frameworks (1.4), and the quick check of tutorials (1.5). The everyday examples are mine, too.

**Less certain:** which complaints come up most, and how much better they are today (1.4). That is my impression from articles by single developers, not a measurement.

## Sources

- LangChain: [Overview](https://docs.langchain.com/oss/python/langchain/overview) · [Philosophy and history](https://docs.langchain.com/oss/python/langchain/philosophy) · [LangChain, LangGraph and Deep Agents](https://docs.langchain.com/oss/python/concepts/products) · [Agents](https://docs.langchain.com/oss/python/langchain/agents) · [Workflows and agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents)
- Versions: [What is new in v1](https://docs.langchain.com/oss/python/releases/langchain-v1) · [Moving to v1](https://docs.langchain.com/oss/python/migrate/langchain-v1) · [Release policy](https://docs.langchain.com/oss/python/release-policy) · [Changelog](https://docs.langchain.com/oss/python/releases/changelog) · [Announcement of 1.0](https://www.langchain.com/blog/langchain-langgraph-1dot0) · [The pipe style, 2023](https://www.langchain.com/blog/langchain-expression-language)
- [LangSmith: observability](https://docs.langchain.com/langsmith/observability) · [Story: Rippling](https://www.langchain.com/blog/how-rippling-went-ai-native-across-every-product-in-6-months-with-deep-agents-and-langsmith)
- [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [LlamaIndex](https://developers.llamaindex.ai/python/framework/) · [CrewAI](https://docs.crewai.com/en/introduction) · [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) · [Google ADK](https://adk.dev/) · [Pydantic AI](https://pydantic.dev/docs/ai/overview/) · [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) · [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/overview/) · [LiteLLM](https://docs.litellm.ai/docs/)
