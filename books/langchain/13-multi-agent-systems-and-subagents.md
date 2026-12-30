# Chapter 13: Multi-agent systems and subagents

**Running example:** a personal assistant that manages a calendar and writes emails. First each job gets its own small agent. Then a "boss" agent uses both.

> [!NOTE]
> **How to read this chapter**
> - **First read:** 13.1 to 13.6. Stop where you see 🛑
> - **Later:** everything below a 🛑. Most of it is in 13.6: approvals, memory, background jobs, streaming
> - **Each section starts with 🎤 what to say** when someone asks you about it
> - **In the output boxes,** a stand-in with scripted answers plays the model. The agents, tools, state and errors are real

## 13.1 Why one agent is not enough

> [!IMPORTANT]
> **🎤 "When do you need more than one agent?"**
>
> *"Not at the start. I begin with one agent. I split it when it has so many tools that it picks the wrong one, when its context gets too full, or when different teams own different parts. Every extra agent costs more model calls and more time, so I need a reason."*

**Picture this.** In a small shop, one person does everything: sells, counts the money, answers the phone. That works. When the shop grows, this person starts to forget things. So you hire a cashier and somebody for the phone.

The class example: "Reply to Sarah and confirm Thursday at 2 p.m." An agent with fifteen tools answers "sounds good", **without looking into the calendar**. It had the right tool. It just got lost among the others.

| Sign | What it means |
|---|---|
| **Too many tools** | The agent often picks the wrong one |
| **Too much context** | Each topic needs its own long instructions |
| **Several teams** | Each team wants to own and change its part |
| **Slow** | Independent jobs could run at the same time |

> [!WARNING]
> **Try the cheaper fix first.** Often one agent is enough if it sees only the tools it needs right now ([Chapter 7](07-middleware.md), 7.4).

**Ready-made subagents,** planning and a virtual file system come with **Deep Agents** ([Deep Agents, Chapter 2](../deep-agents/02-deep-agents-middleware.md)).

## 13.2 Context bloat and context isolation

> [!IMPORTANT]
> **🎤 "What is context isolation?"**
>
> *"A subagent does the heavy reading in its own context and gives back only a short summary. The main agent never sees the big files. So its own context stays small, and every later message in the chat stays cheap. The opposite is context bloat: old material fills the chat, and I pay for it again with every call."*

**Picture this.** You need one fact from ten thick books. You can carry all ten to your desk and keep them there. Or you ask an assistant: "Read them, and give me one page." Your desk stays free. Somebody still had to read the books.

**What the class saw** (Claude Code, reading a whole codebase): the main agent that read all files itself grew from 5K to about **178K** tokens. With a subagent it stayed at **10K to 11K**.

**The same, measured here.** Two agents explain six long files. Then the user only says "Thanks!":

| Input tokens | One agent | With a subagent |
|---|---|---|
| The job itself | 116,185 | 116,429 |
| Then "Thanks!" | **35,017** | **188** |

**What happened?**

1. **The job costs the same.** Somebody has to read the files
2. **Every message after it is cheap.** In the first chat, the files are still there, and they are sent again even for a "Thanks!"

> [!WARNING]
> **A subagent isn't automatically cheaper.** It pays off when the chat **goes on** after the heavy reading. For one question and one answer it saves nothing.

> [!NOTE]
> **🛑 First read: stop here** and go on to 13.3. The rest of 13.2 is for later.

- **Why not simply summarise the main chat?** If 170K of it is code, the summary is mostly about code, and the earlier conversation gets lost
- **A summary loses details.** The files are still there, so they can be read again
- **Each job its own model:** a strong one for the main agent, a cheap one for reading

## 13.3 The common shapes, with no framework

> [!IMPORTANT]
> **🎤 "Which multi-agent shapes do you know?"**
>
> *"The most common one is hierarchical: a main agent gives work to subagents and uses their results. A router only sends the request to the right agent, and the result doesn't come back to it. Then there are chains, where one output is the next input, agents that work in parallel, and a loop, where one agent works and another one checks."*

| Shape | Everyday picture, and when it fits |
|---|---|
| **Hierarchical** | A manager gives out work, collects it and answers the customer. The most common one |
| **Router** | The reception desk: "Third floor, please". Sorts requests to specialists |
| **Chain** | An assembly line. Each step needs the one before |
| **Parallel** | Four people each read one chapter. For independent tasks |
| **Feedback loop** | A writer and an editor. For work that needs a check |
| **Planner and executor** | An architect plans, builders build. For big jobs in steps |

**Router or hierarchical?** Ask one question: **does the result come back to the top agent?** Yes: hierarchical. No: router.

**How does the top agent choose?** Like it chooses a tool: from each agent's **name and description**. "Secondary school maths" and "high school maths" get mixed up. So write clear descriptions, and test the choice with real requests.

**A2A** is something else: a protocol so that agents from **different frameworks** can talk to each other ([MCP, Chapter 1](../mcp/01-why-mcp.md), 1.8).

## 13.4 LangChain's five patterns

> [!IMPORTANT]
> **🎤 "Which multi-agent patterns does LangChain have?"**
>
> *"Five. Subagents: a supervisor calls other agents as tools. Handoffs: the state decides who is active now. Skills: one agent loads special knowledge when it needs it. Router: one step sorts the request and sends it on. And a custom workflow, my own graph in LangGraph. I can mix them."*

| Pattern | What it is, and when you take it |
|---|---|
| **Subagents** | A main agent calls other agents **as tools**. For clearly separate jobs |
| **Handoffs** | The **state** says which step or agent is active. For chats that go through stages |
| **Skills** | One agent **loads instructions when needed**. For many special topics |
| **Router** | One step sorts the request and sends it on, often to several at once. For separate knowledge areas |
| **Custom workflow** | Your own LangGraph graph. When nothing else fits |

This chapter covers **subagents**. [Chapter 14](14-handoffs-skills-router-and-custom-workflows.md) covers the other four and compares them all.

**Four of them, as the docs draw them:**

![Subagents (LangChain docs): the user request goes to a main agent, which calls subagents A, B and C as tools, each returning to it, then answers](images/pattern-subagents.png)

![Handoffs (LangChain docs): agents pass control to each other through tool calls; each can hand off or answer the user directly](images/pattern-handoffs.png)

![Skills (LangChain docs): one agent stays in control and loads specialised prompts and knowledge on demand](images/pattern-skills.png)

![Router (LangChain docs): a routing step classifies the input, sends it to one or more specialised agents, and the results are combined](images/pattern-router.png)

> [!NOTE]
> **🛑 First read: stop here** and go on to 13.5. The rest of 13.4 is for later.

**LangChain or CrewAI?** In CrewAI, a **crew** is a team of agents, each with a role, a goal and a backstory. For more control it has **Flows**, workflows driven by events (its docs). The class prefers LangChain and LangGraph, because middleware sees and changes every model call. That is where you control cost and errors.

## 13.5 Two specialists, each tested alone

> [!IMPORTANT]
> **🎤 "How do you start building a multi-agent system?"**
>
> *"With the specialists. Each one is a normal agent with a few tools and one clear job. I test each of them alone before I connect them. If the whole system gives a wrong answer later, I know where to look. And I tell each one to repeat all important facts in its last message."*

**The calendar specialist.** A normal agent, nothing new. We test it alone:

```python
from langchain.agents import create_agent
from langchain.tools import tool

@tool
def create_event(title: str, start: str) -> str:
    """Create an event. Start such as 2026-09-15T14:00."""
    return f"Created: {title}, {start}"

calendar_agent = create_agent(
    "openai:gpt-5-mini", tools=[create_event],
    system_prompt="You manage a calendar. Today is Thursday, "
                  "2026-09-10. In your last message, repeat "
                  "what you booked.",
    name="calendar_agent")

def show(messages):          # one line for each message
    for m in messages:
        for call in getattr(m, "tool_calls", []):
            print(m.type, "->", call["name"], call["args"])
        if m.text:
            print(m.type, "|", m.text)

ask = {"messages": [("user", "Design review, Tuesday 2 pm")]}
show(calendar_agent.invoke(ask)["messages"])
```

```output
human | Design review, Tuesday 2 pm
ai -> create_event {'title': 'Design review', 'start': '2026-09-15T14:00'}
tool | Created: Design review, 2026-09-15T14:00
ai | Booked: Design review, Tuesday 15 September, 14:00.
```

**What happened?** "Tuesday 2 pm" became `2026-09-15T14:00`. That is the specialist's job: it turns words into the exact values that a calendar needs.

**The email specialist** is built in the same way:

```python
@tool
def send_email(to: str, subject: str) -> str:
    """Send an email. Needs a complete address."""
    return f"Sent to {to}: {subject}"

email_agent = create_agent(
    "openai:gpt-5-mini", tools=[send_email],
    system_prompt="You write short emails. In your last "
                  "message, repeat who got it and the subject.",
    name="email_agent")
```

> [!WARNING]
> **The most common mistake:** the specialist does everything right and then only says "Done". The supervisor will see **nothing but this last message**. So the prompt says: repeat the facts.

**The date in this prompt is fixed.** A server that runs for days needs a `@dynamic_prompt` that reads the clock ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.8).

## 13.6 Pattern 1: subagents

> [!IMPORTANT]
> **🎤 "How do you build a subagent in LangChain?"**
>
> *"I wrap an agent in a tool. The tool's body calls `agent.invoke` and returns only the last message. The main agent, called the supervisor, sees it as a normal tool and decides when to call it. The subagent doesn't see the chat, so the supervisor has to give it a complete request."*

**Picture this.** You tell your assistant: "Set up a meeting and remind the others." The assistant calls the calendar office and the mail office. You never talk to them. Each office only knows what your assistant told it on the phone.

```mermaid
flowchart TD
    U([User]) --> S[Supervisor agent]
    S -->|tool: schedule_event| C[Calendar subagent]
    S -->|tool: manage_email| E[Email subagent]
    C -->|last message only| S
    E -->|last message only| S
    S --> U
```

**Step 1. Put each specialist into a tool.** This is the whole trick:

```python
@tool
def schedule_event(request: str) -> str:
    """Create calendar events. Give the full request."""
    ask = {"messages": [("user", request)]}
    result = calendar_agent.invoke(ask)
    return result["messages"][-1].text     # only the last one

@tool
def manage_email(request: str) -> str:
    """Write and send emails. Give the full request."""
    ask = {"messages": [("user", request)]}
    result = email_agent.invoke(ask)
    return result["messages"][-1].text
```

**Step 2. The supervisor** is a normal agent. Its tools are the two wrappers:

```python
supervisor = create_agent(
    "openai:gpt-6.1-sol", tools=[schedule_event, manage_email],
    system_prompt="You are a personal assistant. "
                  "Call independent tools together.",
    name="supervisor")

ask = {"messages": [("user", "Design review next Tuesday, 2 pm. "
                             "Remind design@shop.com by email")]}
show(supervisor.invoke(ask)["messages"])
```

```output
human | Design review next Tuesday, 2 pm. Remind design@shop.com by email
ai -> schedule_event {'request': 'Design review next Tuesday, 2 pm'}
ai -> manage_email {'request': 'Remind design@shop.com of the design review next Tuesday, 2 pm'}
tool | Booked: Design review, Tuesday 15 September, 14:00.
tool | Sent to design@shop.com: Design review on Tuesday.
ai | The design review is on Tuesday at 14:00, and design@shop.com got a reminder.
```

**What happened?**

1. The supervisor split the sentence into two requests, **in its own words**
2. Each specialist did its work in its own chat
3. Only two short messages came back, and the supervisor made one answer out of them

### What a subagent knows, and what it doesn't

| | Does the subagent get it? |
|---|---|
| The request that the supervisor wrote | **Yes.** Normally this is all it reads |
| Who is signed in (`context`) and the store | **Yes**, by itself |
| The chat with the user, and other state keys | **No.** Put them into the input |
| Its own earlier calls | **No.** It starts fresh every time |

So write in the supervisor's prompt: **"always give exact dates, times and names"**. "Same time as yesterday" means nothing to a subagent.

### Three rules before you use it for real

1. **Give every subagent its own limit.** A limit on the supervisor doesn't count the subagent's steps, so one request can turn into thousands of calls. Put `ModelCallLimitMiddleware(run_limit=10)` on the **subagent**
2. **Handle errors on the supervisor.** One failing subagent ends the whole run, even when the other one has already booked something. Put `ToolErrorMiddleware` on the **supervisor** ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.4)
3. **Ask a person before risky actions.** The person should see the exact email or booking. Put the approval on the **specialist**, and a checkpointer only on the **supervisor**

> [!TIP]
> **First read done.** You can say when several agents help, name the shapes, build two specialists, and put a supervisor on top. Go on to [Chapter 14](14-handoffs-skills-router-and-custom-workflows.md).

*Later reading: the special cases, one by one.*

### What it costs

The supervisor's messages show **only its own tokens**. Adding them up misses most of the bill. This counts every agent, for each model:

```python
from langchain_core.callbacks import get_usage_metadata_callback

with get_usage_metadata_callback() as used:
    supervisor.invoke(ask)
print(list(used.usage_metadata))      # one entry for each model
```

```output
['gpt-6.1-sol', 'gpt-5-mini']
```

The request above took **6 model calls**: 2 by each of the three agents.

### Isolated or forked: what the subagent receives

| Mode | The subagent receives | Price |
|---|---|---|
| **Isolated** (normal) | Only the request | It has to find out things that the supervisor already knows |
| **Forked** | The whole chat plus the request | A bigger prompt |

The user booked a dentist at 5 pm, and now wants a haircut at the "same time". **Only the fork can know what that means.** So you fork like this:

```python
def schedule_event(request: str, runtime: ToolRuntime) -> str:
    # without the last message: it is the supervisor's own
    # tool call, and that has no result yet
    chat = runtime.state["messages"][:-1]
    ask = {"messages": [*chat, ("user", request)]}
```

Forget the `[:-1]`, and most providers refuse the chat ([Chapter 6](06-agents-and-memory.md), 6.9). Often you don't need a fork at all: let the supervisor's prompt ask for complete requests.

### Get data back instead of text

Give the subagent a `response_format` ([Chapter 4](04-structured-output.md)), and let the wrapper return it as JSON:

```python
return result["structured_response"].model_dump_json()
```

The supervisor then gets every field, every time. With text, it depends on what the subagent chose to repeat.

### Many agents: one tool for all

With two or three agents, one tool for each is best. With many, take one tool and a list:

```python
from typing import Literal

AGENTS = {"calendar": calendar_agent, "email": email_agent}

@tool
def task(agent_name: Literal["calendar", "email"],
         request: str) -> str:
    """Give one task to a subagent.
    calendar: creates events. email: sends emails."""
    ask = {"messages": [("user", request)]}
    result = AGENTS[agent_name].invoke(ask)
    return result["messages"][-1].text
```

**Use `Literal`, not `str`.** When the model writes `mail` instead of `email`, it gets an error message with the right names and tries again. With a plain `str`, a `KeyError` ended the run. For more than about ten agents, add a search tool (`list_agents(query)`).

### Several subagents at the same time

When the supervisor asks for four subagents **in one reply**, they run at the same time. In a test, four jobs of one second each took one second. For this, the jobs must not need each other's results. `invoke(ask, {"max_concurrency": 2})` limits how many run at once.

### When a subagent fails

The mail server is down, and the calendar works:

```python
from langchain.agents.middleware import ToolErrorMiddleware

@tool("manage_email")
def broken_email(request: str) -> str:
    """Write and send emails."""
    raise ConnectionError("mail server is down")

def say_it_failed(error, request):
    return f"{request.tool_call['name']} failed. Tell the user."

safe = create_agent(
    "openai:gpt-6.1-sol", tools=[schedule_event, broken_email],
    middleware=[ToolErrorMiddleware(on_error=say_it_failed)])
print(safe.invoke(ask)["messages"][-1].text)
```

```output
The design review is booked. The reminder could not be sent.
```

**Without the middleware, the whole run ends.** The event is in the calendar, but nobody tells the user.

- **Don't use `try` and `except Exception` inside the wrapper.** That also catches the pause of an approval, and nobody is ever asked
- **Retry inside the subagent,** on the one tool that fails ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.5). A retry on the wrapper runs the whole subagent again, so everything it had already done happens twice

### A subagent that never stops

The web search finds nothing, and the model keeps trying. A `recursion_limit` of 10 on the **supervisor** didn't help: in a test, the subagent was still searching after 50 tries. With `ModelCallLimitMiddleware(run_limit=5)` on the **subagent** ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.1), it stopped after 5 and told the supervisor so.

### Approval inside a subagent

Put `HumanInTheLoopMiddleware` on the **specialist**, and a checkpointer only on the **supervisor**. The pause then reaches the top with the exact event in it. You answer it by its id, as in [Chapter 11](11-runtime-and-human-in-the-loop.md), 11.11:

```python
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import Command

careful = create_agent(
    "openai:gpt-5-mini", tools=[create_event],
    middleware=[HumanInTheLoopMiddleware(
        interrupt_on={"create_event": True},
        interrupt_mode="per_call")])

@tool("schedule_event")
def careful_event(request: str) -> str:
    """Create calendar events. Give the full request."""
    print("the wrapper starts")
    ask = {"messages": [("user", request)]}
    return careful.invoke(ask)["messages"][-1].text

boss = create_agent("openai:gpt-6.1-sol",
                    tools=[careful_event, manage_email],
                    checkpointer=InMemorySaver())   # only here
chat = {"configurable": {"thread_id": "1"}}
pause = boss.invoke(ask, chat, version="v2").interrupts[0]
print("waiting:", pause.value["name"], pause.value["args"])

yes = Command(resume={pause.id: {"type": "approve"}})
result = boss.invoke(yes, chat)
print(result["messages"][-1].text)
```

```output
the wrapper starts
waiting: create_event {'title': 'Design review', 'start': '2026-09-15T14:00'}
the wrapper starts
The design review is on Tuesday at 14:00, and design@shop.com got a reminder.
```

> [!WARNING]
> **After an answer, the wrapper starts again from its first line.** You see it in the output. The subagent itself goes on where it stopped. So do nothing before `invoke` that must happen only once: no email, no payment, no new database row.

### A subagent that remembers

By default a subagent starts fresh at each call. With `checkpointer=True` on the subagent (and a normal checkpointer on the supervisor), it remembers its earlier calls in this chat. Two traps:

- **Two subagents with `checkpointer=True` share one memory.** In a test, the history tutor saw the maths questions, without an error. The docs' fix: put each agent into its own small graph, as a node with its own name
- **Two calls of the same subagent in one turn:** one of them is lost. Allow only one call per turn ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.2)

Ask first whether it needs a memory at all. The supervisor has the whole chat and can pass on what matters.

### Background jobs

A long analysis shouldn't block the chat. Then you give the agent three tools: `start_job` returns a job number at once, `check_status` and `get_result` use it. **Like a dry cleaner:** you get a ticket, ask whether it is ready, and pick it up.

- When a job ends, your **app** sends a message into the chat: "job_1 has finished"
- **A job in another thread inherits nothing.** Pass the user's `context` to it yourself
- Keep jobs in a queue and a database, and store who owns each one *(added by Claude)*
- This is often called an "async subagent". It isn't Python's `async` and `await`. Deep Agents has it ready-made

### Streaming what each subagent says

```python
stream = supervisor.stream(ask, stream_mode="messages",
                           subgraphs=True, version="v2")
speakers = set()
for part in stream:
    token, info = part["data"]
    if token.text and token.type == "AIMessageChunk":
        speakers.add(info["lc_agent_name"])
print(sorted(speakers))
```

```output
['calendar_agent', 'email_agent', 'supervisor']
```

- **Without `subgraphs=True` the subagents are silent**
- Show their words as progress, not as the answer. The answer is what the supervisor says
- The same subagent twice in one turn has the same name twice. `part["ns"]` is different for each run

### Good to know

- **A subagent with MCP tools needs an async wrapper:** `async def` with `await agent.ainvoke(...)` ([Chapter 12](12-mcp-in-langchain.md), 12.4)
- **Old projects use the package `langgraph-supervisor`** with `create_supervisor([...])`. It is no longer actively maintained (docs). Now you write `create_agent` with one wrapper tool for each agent

## 13.7 Questions from the class

| Question | Answer |
|---|---|
| Can agents be defined in `agents.md` or `skills.md`? | Some tools support that for **defining** agents. When they run, they work the same way |
| Which model should each request use, to save cost? | There is no single rule. Decide it in a hook before each model call ([Chapter 10](10-shell-tools-and-custom-middleware.md), 10.3) |
| Interviews: definitions or depth? | Depth. Topics such as middleware are less known, so explain them properly |

## 13.8 Interview corner

**What interviewers listen for:** you can explain **context isolation**, you start with one agent, and you know that a subagent is just a tool that wraps another agent.

The 🎤 boxes above are your first answers. These questions go a step further.

### 🟢 Basic

<details class="qa"><summary>1. What does the supervisor see of a subagent's work?</summary>

- Only what the wrapper returns, normally the last message. Not the tool calls and not the files
- *Stronger answer:* so the subagent's prompt says "repeat all facts in your last message". A lazy "Done" is useless for the supervisor

</details>

<details class="qa"><summary>2. Is a system with subagents cheaper?</summary>

- Not for one question: somebody still has to do the work, and there are extra calls
- *Stronger answer:* it gets cheaper when the chat goes on, because the big files don't stay in the main chat

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. How does a supervisor know which subagents exist?</summary>

- From the tool descriptions, a list in the prompt, a `Literal`, or a search tool when there are many
- *Stronger answer:* the choice is only as good as the descriptions, so I test it with real example requests

</details>

<details class="qa"><summary>4. What does a forked subagent see that an isolated one doesn't?</summary>

- The supervisor's chat. That gives it more context, but a bigger prompt
- *Stronger answer:* leave out the supervisor's open tool call before you fork, or the provider refuses the chat

</details>

<details class="qa"><summary>5. LangChain or CrewAI for a production system?</summary>

- CrewAI: agents with roles in a crew, quick to start, and Flows for more control. LangChain and LangGraph: explicit graphs and state, middleware on every model call, checkpointers and approvals built in
- *Stronger answer:* production needs the same things in both: tracing, cost limits, approvals, saved state. I choose by the control I need

</details>

### 🔴 Senior

<details class="qa"><summary>6. How do you approve a risky action inside a subagent?</summary>

- Approval middleware on the specialist, a checkpointer only on the top agent. The pause reaches the top with the exact action in it
- *Stronger answer:* after each answer the wrapper runs again from its first line, so nothing before the inner call may be something that must happen only once

</details>

<details class="qa"><summary>7. The supervisor has a step limit. How can one request still cause thousands of model calls?</summary>

- Each agent counts only its own steps. A subagent without its own limit may take 9,999
- *Stronger answer:* put `ModelCallLimitMiddleware` on every subagent, and count the cost with `get_usage_metadata_callback()`, because the supervisor's messages don't show it

</details>

<details class="qa"><summary>8. When is a multi-agent system the wrong choice?</summary>

- When one agent with good tools is enough, when the steps are fixed (then build a workflow), or when speed matters most
- *Stronger answer:* more agents mean more calls and more places to fail. I prove the gain with an evaluation before I add one

</details>

> [!TIP]
> **🧩 Design question to practise:** *"A research assistant searches the web, reads PDFs and writes a report."* One agent, or a supervisor with subagents? What does each one receive and return, and how do you limit the cost?

## Cheat sheet

```python
# a specialist with its own limit
researcher = create_agent(
    model, tools=[search], name="researcher",
    system_prompt="Repeat all facts in your last message.",
    middleware=[ModelCallLimitMiddleware(run_limit=10)])

@tool                             # wrapped as a tool
def research(request: str) -> str:
    """Research a question. Give the full request."""
    ask = {"messages": [("user", request)]}
    return researcher.invoke(ask)["messages"][-1].text

supervisor = create_agent(
    model, tools=[research], name="supervisor",
    middleware=[ToolErrorMiddleware(on_error=say_it_failed)],
    checkpointer=InMemorySaver())
```

## Recap

- **Start with one agent.** Split when it has too many tools, too much context, or several owners
- **Context isolation:** a subagent reads, the main agent gets a summary. The job costs the same, but every later message is cheap
- **Router or hierarchical?** Ask whether the result comes back to the top agent
- **Subagent = an agent wrapped in a tool.** It returns only its last message, so that message must repeat the facts
- **It doesn't see the chat.** It gets the signed-in user's `context` and the store by itself
- **Three rules:** a limit on every subagent, `ToolErrorMiddleware` on the supervisor, approvals on the specialist

## Practice

1. Say the answer of each 🎤 box aloud, without looking
2. Take one task from your work for each shape in 13.3. Does the result have to come back to the top?
3. Build the calendar agent and the email agent. Test each one alone, then add a supervisor
4. Let a specialist answer only "Done". What does the supervisor tell the user?
5. Let one of two subagents fail, with and without `ToolErrorMiddleware`
6. Add an approval to a specialist. Who sees the pause?

## How this chapter was checked

- **Shorter version (2026-12-29):** same topics and section numbers, shorter code. All code was run on `langchain` 1.5.0 and 1.7.1 with the same output. The model's answers are scripted, so whether a real model picks the right subagent was **not tested**
- **From earlier checks, not run again:** the token numbers in 13.2 (four characters counted as one token), a retry on the wrapper, `try` and `except` around an approval, subagents that share a memory, background jobs, and the async wrapper (all 13.6)
- **Not run:** a real model, CrewAI, Deep Agents, `langgraph-supervisor`, the class's token numbers
- **Different from the docs:** their example for passing on the user's question takes the first message of the chat instead of the newest
- The stories, the 🎤 answers and the interview questions are *added by Claude*. The four pattern diagrams are from the docs

## Sources and further reading

- Live-Class-2026: class 23 (27 Sep, second half) and class 25 (4 Oct): the summary, the recording transcript, `00_Multi_Agent_Overview.ipynb`, `01_Subagents_Personal_Assistant.ipynb` and `LangChain_MultiAgent_Patterns_VSCode.ipynb`
- LangChain docs: [Multi-agent overview](https://docs.langchain.com/oss/python/langchain/multi-agent), [Subagents](https://docs.langchain.com/oss/python/langchain/multi-agent/subagents), the tutorial [Build a personal assistant with subagents](https://docs.langchain.com/oss/python/langchain/multi-agent/subagents-personal-assistant), [Use subgraphs](https://docs.langchain.com/oss/python/langgraph/use-subgraphs), [Migrate from langgraph-supervisor](https://docs.langchain.com/oss/python/migrate/langgraph-supervisor)
- Deep Agents: [Async subagents](https://docs.langchain.com/oss/python/deepagents/async-subagents) · [CrewAI README](https://github.com/crewAIInc/crewAI)

Previous: [Chapter 12, MCP in LangChain](12-mcp-in-langchain.md) · Next: [Chapter 14, Handoffs, skills, router and custom workflows](14-handoffs-skills-router-and-custom-workflows.md)
