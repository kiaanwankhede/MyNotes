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

> [!NOTE]
> **🛑 First read: stop here** and go on to 13.2. The rest of 13.1 is for later.

- **The docs call context engineering the core of it:** the quality depends on what each agent gets to see ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.8)
- **In LangChain's words:** `Agent = Model + Harness`. A multi-agent system is several agent objects, connected in one of a few known shapes
- **Ready-made subagents,** skills, planning and a virtual file system come with **Deep Agents** ([Deep Agents, Chapter 2](../deep-agents/02-deep-agents-middleware.md)). **LangSmith Managed Agents** runs them for you (docs)

> [!IMPORTANT]
> **🏭 In production.** *Added by Claude.*
> - Add a subagent only when you can **show** the problem: a full context, or wrong tool choices
> - Trace the whole tree. A wrong answer often starts in a subagent's last message

## 13.2 Context bloat and context isolation

> [!IMPORTANT]
> **🎤 "What is context isolation?"**
>
> *"A subagent does the heavy reading in its own context and gives back only a short summary. The main agent never sees the big files. So its own context stays small, and every later message in the chat stays cheap. The opposite is context bloat: old material fills the chat, and I pay for it again with every call."*

**Picture this.** You need one fact from ten thick books. You can carry all ten to your desk and keep them there. Or you ask an assistant: "Read them, and give me one page." Your desk stays free. Somebody still had to read the books.

**What the class saw** (Claude Code, reading a whole codebase):

| | The main agent's context |
|---|---|
| Reads all files itself | Grew from 5K to about **178K** tokens |
| Sends a subagent, gets a summary | Stayed at **10K to 11K** |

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

### More from the class

- **How it was shown:** Agent Flow, a small viewer, read Claude Code's local files and drew agents, tools and tokens. It makes no model calls of its own
- **The saving came from the structure,** not from a smaller model
- **Why not simply summarise the main chat?** If 170K of it is code, the summary is mostly about code, and the earlier conversation gets lost. With a subagent, both stay in proportion
- **A summary loses details.** The files are still there, so they can be read again
- **Each job its own model:** a strong one for the main agent, a cheap one for reading. The class example: Haiku for summaries, Opus for design, Sonnet for writing code
- **Models remember the start and the end** of a long context best, like a person after a long meeting. So send what is relevant, not everything

### The measurement

How to build a subagent comes in 13.6. Here, look only at the numbers:

```python
import sysconfig
from pathlib import Path

from langchain.agents import create_agent
from langchain.tools import tool
from langgraph.checkpoint.memory import InMemorySaver

PYTHON_FILES = Path(sysconfig.get_path("stdlib"))      # the source code of Python itself

@tool
def read_file(name: str) -> str:
    """Read one source file."""
    return (PYTHON_FILES / name).read_text()

reader = create_agent("openai:gpt-5-mini", tools=[read_file])

@tool
def analyse_code(question: str) -> str:
    """A separate agent reads the files and returns a short summary."""
    result = reader.invoke({"messages": [("user", question)]})
    return result["messages"][-1].text

one_agent = create_agent("openai:gpt-5-mini", tools=[read_file],
                         checkpointer=InMemorySaver())
main_agent = create_agent("openai:gpt-5-mini", tools=[analyse_code],
                          checkpointer=InMemorySaver())
```

```python
from langchain_core.callbacks import get_usage_metadata_callback

config = {"configurable": {"thread_id": "1"}}
question = "Explain textwrap.py, sched.py, shlex.py, statistics.py, csv.py and string.py"

def tokens_sent(agent, text) -> int:
    """Send one message. Returns the input tokens of all model calls it caused."""
    with get_usage_metadata_callback() as used:          # counts the subagent's calls too
        agent.invoke({"messages": [("user", text)]}, config)
    return sum(model["input_tokens"] for model in used.usage_metadata.values())

for name, agent in [("one agent", one_agent), ("with a subagent", main_agent)]:
    print(name)
    print(f"  the question: {tokens_sent(agent, question):>9,} tokens")
    print(f"  then 'Thanks!': {tokens_sent(agent, 'Thanks!'):>7,} tokens")
```

```output
one agent
  the question:   116,185 tokens
  then 'Thanks!':  35,017 tokens
with a subagent
  the question:   116,429 tokens
  then 'Thanks!':     188 tokens
```

- The files hold about 35,000 tokens, but 116,000 were sent: every model call sends the files read so far again
- Prompt caching ([Chapter 3](03-models-messages-and-parameters.md), 3.8) makes the repeated part cheaper, not smaller. The files still fill the context window
- *Estimates: four characters were counted as one token. Your Python version changes them a little, because the files differ*

## 13.3 The common shapes, with no framework

> [!IMPORTANT]
> **🎤 "Which multi-agent shapes do you know?"**
>
> *"The most common one is hierarchical: a main agent gives work to subagents and uses their results. A router only sends the request to the right agent, and the result doesn't come back to it. Then there are chains, where one output is the next input, agents that work in parallel, and a loop, where one agent works and another one checks."*

| Shape | Everyday picture | When it fits |
|---|---|---|
| **Hierarchical** | A manager gives out work, collects it and answers the customer | The most common one |
| **Router** | The reception desk: "Third floor, please" | Sort requests to specialists |
| **Chain** | An assembly line | Each step needs the one before |
| **Parallel** | Four people each read one chapter | Independent tasks |
| **Feedback loop** | A writer and an editor | Work that needs a check |
| **Planner and executor** | An architect plans, builders build | Big jobs in steps |

**Router or hierarchical?** Ask one question: **does the result come back to the top agent?** Yes: hierarchical. No: router.

> [!NOTE]
> **🛑 First read: stop here** and go on to 13.4. The rest of 13.3 is for later.

- **How does the top agent choose?** Like it chooses a tool: from each agent's **name and description**. So the choice is only as good as the descriptions. "Secondary school maths" and "high school maths" get mixed up
- **To make it better:** say it in the prompt too ("use `handle_booking_question` for seat questions", class), allow a question back when it is unsure, and test the choice with a set of real requests *(the test is added by Claude)*
- **No agent fits?** The request may go to the closest one. It says that it can't help, and the main agent tells the user
- **"Agent as a tool", subagent and hierarchical** mean largely the same thing (class)
- **A2A** is something else: a protocol so that agents from **different frameworks** can talk to each other
- **OpenRouter** is a catalogue of many models, not a router in this sense

## 13.4 LangChain's five patterns

> [!IMPORTANT]
> **🎤 "Which multi-agent patterns does LangChain have?"**
>
> *"Five. Subagents: a supervisor calls other agents as tools. Handoffs: the state decides who is active now. Skills: one agent loads special knowledge when it needs it. Router: one step sorts the request and sends it on. And a custom workflow, my own graph in LangGraph. I can mix them."*

| Pattern | In one sentence | Take it when |
|---|---|---|
| **Subagents** | A main agent calls other agents **as tools** | You have clearly separate jobs |
| **Handoffs** | The **state** says which step or agent is active | The chat goes through stages |
| **Skills** | One agent **loads instructions when needed** | One agent, many special topics |
| **Router** | One step sorts the request and sends it on, often to several at once | You have separate knowledge areas |
| **Custom workflow** | Your own LangGraph graph | Nothing else fits |

This chapter covers **subagents**. [Chapter 14](14-handoffs-skills-router-and-custom-workflows.md) covers the other four and compares them all.

**Four of them, as the docs draw them:**

![Subagents (LangChain docs): the user request goes to a main agent, which calls subagents A, B and C as tools, each returning to it, then answers](images/pattern-subagents.png)

![Handoffs (LangChain docs): agents pass control to each other through tool calls; each can hand off or answer the user directly](images/pattern-handoffs.png)

![Skills (LangChain docs): one agent stays in control and loads specialised prompts and knowledge on demand](images/pattern-skills.png)

![Router (LangChain docs): a routing step classifies the input, sends it to one or more specialised agents, and the results are combined](images/pattern-router.png)

> [!NOTE]
> **🛑 First read: stop here** and go on to 13.5. The rest of 13.4 is for later.

### LangChain or CrewAI for multi-agent work?

- **Patterns can be mixed:** a subagent can be a router itself, and a handoff step can load skills. Choose for each part of the problem
- **CrewAI:** a **crew** is a team of agents, each with a role, a goal and a backstory. Tasks run one after another, or under a manager agent that plans and checks. For more control there are **Flows**, workflows driven by events (its docs)
- **The class's view:** LangChain and LangGraph, because middleware sees and changes every model call. That is where you control cost and errors. In CrewAI it is "possible, just harder to gauge"
- New CrewAI projects keep their agents in `agents/*.jsonc` files. `--classic` gives the older `config/agents.yaml` and `config/tasks.yaml`
- Choose by the control you need, and prove it with traces and costs *(added by Claude)*

## 13.5 Two specialists, each tested alone

> [!IMPORTANT]
> **🎤 "How do you start building a multi-agent system?"**
>
> *"With the specialists. Each one is a normal agent with a few tools and one clear job. I test each of them alone before I connect them. If the whole system gives a wrong answer later, I know where to look. And I tell each one to repeat all important facts in its last message."*

**Step 1. The calendar specialist.** A normal agent, nothing new:

```python
from langchain.agents import create_agent
from langchain.tools import tool

TODAY = "2026-09-10"             # a Thursday. In a real app: date.today()
EVENTS, SENT = [], []            # stand in for a real calendar and a real mail server

@tool
def get_available_time_slots(guest: str, date: str) -> list[str]:
    """Free one-hour slots of a guest on a date, such as 2026-09-15."""
    return ["09:00", "14:00", "16:00"]

@tool
def create_calendar_event(title: str, start: str, guest: str) -> str:
    """Create a one-hour event. The start must be exact, such as 2026-09-15T14:00."""
    EVENTS.append(f"{start} {title}")
    return f"Created evt_{len(EVENTS)}: {title}, {start}, {guest}"

calendar_agent = create_agent(
    "openai:gpt-5-mini",
    tools=[get_available_time_slots, create_calendar_event],
    system_prompt=f"You manage a calendar. Today is {TODAY}. Work out exact dates. "
                  "In your last message, repeat what you booked: title, time and guest.",
    name="calendar_agent",
)
```

**Step 2. Test it alone.** `show` prints one line for each message:

```python
def show(messages):
    """One line per message, and one per tool call."""
    for m in messages:
        for call in getattr(m, "tool_calls", []):
            values = ", ".join(str(value) for value in call["args"].values())
            print(f"{m.type:6}-> {call['name']}({values})")
        if m.text:
            print(f"{m.type:6}{m.text}")

request = "Design review with design@shop.com next Tuesday at 2 pm"
show(calendar_agent.invoke({"messages": [("user", request)]})["messages"])
```

```output
human Design review with design@shop.com next Tuesday at 2 pm
ai    -> get_available_time_slots(design@shop.com, 2026-09-15)
tool  ["09:00", "14:00", "16:00"]
ai    -> create_calendar_event(Design review, 2026-09-15T14:00, design@shop.com)
tool  Created evt_1: Design review, 2026-09-15T14:00, design@shop.com
ai    Booked: Design review, Tuesday 15 September, 14:00 to 15:00, design@shop.com.
```

**What happened?** "Next Tuesday at 2 pm" became `2026-09-15T14:00`. That is the specialist's job: it turns words into the exact values that a calendar needs.

**Step 3. The email specialist,** in the same way:

```python
@tool
def send_email(to: str, subject: str, body: str) -> str:
    """Send an email. Needs a complete address."""
    SENT.append(f"{to}: {subject}")
    return f"Sent to {to}: {subject}"

email_agent = create_agent(
    "openai:gpt-5-mini",
    tools=[send_email],
    system_prompt="You write and send short emails. "
                  "In your last message, repeat who got the email and its subject.",
    name="email_agent",
)
request = "Remind design@shop.com of the design review, Tuesday at 2 pm"
show(email_agent.invoke({"messages": [("user", request)]})["messages"])
```

```output
human Remind design@shop.com of the design review, Tuesday at 2 pm
ai    -> send_email(design@shop.com, Design review on Tuesday, See you at 2 pm.)
tool  Sent to design@shop.com: Design review on Tuesday
ai    Sent to design@shop.com, subject: Design review on Tuesday.
```

> [!WARNING]
> **The most common mistake:** the specialist does everything right and then only says "Done". The supervisor will see **nothing but this last message**. So the prompt says: repeat the facts.

**Good to know:**

- **The date in this prompt is fixed** when the agent is created. A server that runs for days needs a `@dynamic_prompt` that reads the clock ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.8)
- To test without an API key, use a scripted model ([Chapter 15](15-testing-agents-and-tracing.md), 15.2). It can't tell you whether a real model picks the right tool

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

### Build it in three steps

**Step 1. Put each specialist into a tool.** This is the whole trick:

```python
@tool
def schedule_event(request: str) -> str:
    """Create or check calendar events. Give the full request in plain words."""
    result = calendar_agent.invoke({"messages": [("user", request)]})
    return result["messages"][-1].text                  # only the last message goes back

@tool
def manage_email(request: str) -> str:
    """Write and send emails. Give the full request in plain words."""
    result = email_agent.invoke({"messages": [("user", request)]})
    return result["messages"][-1].text
```

**Step 2. The supervisor** is a normal agent. Its tools are the two wrappers:

```python
SUPERVISOR_PROMPT = ("You are a personal assistant. Use schedule_event for the calendar "
                     "and manage_email for emails. Call independent tools together.")
supervisor = create_agent("openai:gpt-6.1-sol", tools=[schedule_event, manage_email],
                          system_prompt=SUPERVISOR_PROMPT, name="supervisor")
```

**Step 3. Ask for both things at once:**

```python
question = "Design review with design@shop.com next Tuesday, 2 pm, and remind them by email"
result = supervisor.invoke({"messages": [("user", question)]})
show(result["messages"])
```

```output
human Design review with design@shop.com next Tuesday, 2 pm, and remind them by email
ai    -> schedule_event(Design review with design@shop.com next Tuesday at 2 pm)
ai    -> manage_email(Remind design@shop.com of the design review next Tuesday at 2 pm)
tool  Booked: Design review, Tuesday 15 September, 14:00 to 15:00, design@shop.com.
tool  Sent to design@shop.com, subject: Design review on Tuesday.
ai    The design review is on Tuesday 15 September at 14:00. I sent design@shop.com a reminder.
```

**What happened?**

1. The supervisor split the sentence into two requests, **in its own words**
2. Each specialist did its work in its own chat
3. Only two short messages came back. The free slots and the event id stayed inside
4. The supervisor made one answer out of them

### What a subagent knows, and what it doesn't

| | Does the subagent get it? |
|---|---|
| The request that the supervisor wrote | **Yes.** Normally this is all it reads |
| Who is signed in (`context`) and the store | **Yes**, by itself |
| The chat with the user | **No** |
| Its own earlier calls | **No.** It starts fresh every time |

So write in the supervisor's prompt: **"always give exact dates, times and names"**. "Same time as yesterday" means nothing to a subagent.

### Three rules before you use it for real

| Rule | Why | How |
|---|---|---|
| **1. Give every subagent its own limit** | A limit on the supervisor doesn't count the subagent's steps. One request can turn into thousands of calls | `ModelCallLimitMiddleware(run_limit=10)` on the **subagent** |
| **2. Handle errors on the supervisor** | One failing subagent ends the whole run, even when the other one has already booked something | `ToolErrorMiddleware` on the **supervisor** ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.4) |
| **3. Ask a person before risky actions** | The person should see the exact email or booking | Approval on the **specialist**, a checkpointer only on the **supervisor** |

> [!TIP]
> **First read done.** You can say when several agents help, name the shapes, build two specialists, and put a supervisor on top. Go on to [Chapter 14](14-handoffs-skills-router-and-custom-workflows.md). The rest of 13.6 shows each of these points with code.

*Later reading.*

### More about the mechanism

- **The project has three layers:** the exact tools at the bottom (`create_calendar_event`), the specialists in the middle, the supervisor on top. The supervisor never sees the tools at the bottom, so it can't call `send_email` itself
- **A new job** (restaurant booking) needs a new specialist and a new wrapper. The old ones don't change
- **What the class demo showed** (class 25, a `booking_specialist` behind the tool `handle_booking_question`): the subagent got the supervisor's own wording, not the user's. "hi" called no subagent at all. A router would still sort it ([Chapter 14](14-handoffs-skills-router-and-custom-workflows.md), 14.5)
- **Subagents don't talk to each other,** unless you give one agent another one as a tool
- **A subagent with MCP tools needs an async wrapper:** `async def` with `await agent.ainvoke(...)` inside ([Chapter 12](12-mcp-in-langchain.md), 12.4). With a plain `def` the run ended in a `NotImplementedError` (checked)

Wrappers differ only in the agent, the name and the description. So a small function can build them. The examples below use it:

```python
def as_tool(agent, name, description):
    """Wrap an agent as a tool that returns the agent's last message."""

    @tool(name, description=description)
    def call_agent(request: str) -> str:
        result = agent.invoke({"messages": [("user", request)]})
        return result["messages"][-1].text

    return call_agent
```

### What it costs

```python
from langchain_core.callbacks import get_usage_metadata_callback

with get_usage_metadata_callback() as used:              # counts every agent in the run
    result = supervisor.invoke({"messages": [("user", question)]})

own = sum(m.usage_metadata["input_tokens"] for m in result["messages"] if m.type == "ai")
print("in the supervisor's messages:", own, "input tokens")
for model, usage in used.usage_metadata.items():
    print(f"in the whole run, {model}:", usage["input_tokens"], "input tokens")
```

```output
in the supervisor's messages: 484 input tokens
in the whole run, gpt-6.1-sol: 484 input tokens
in the whole run, gpt-5-mini: 1081 input tokens
```

- The request took **7 model calls:** 2 by the supervisor, 3 by the calendar agent, 2 by the email agent
- **The supervisor's messages show only its own tokens.** Adding them up misses most of the bill. The callback counts every agent, for each model ([Chapter 3](03-models-messages-and-parameters.md), 3.4)
- The list also shows whether each agent really uses the model you meant for it
- All patterns compared: [Chapter 14](14-handoffs-skills-router-and-custom-workflows.md), 14.7

### What a subagent gets automatically

| From the supervisor's run | Does the subagent get it? |
|---|---|
| `context` (who is signed in), the store, the thread id, callbacks and tags | **Yes**, without any code |
| The chat's messages, and every other state key | **No.** Put them in the input |
| The supervisor's prompt, tools, middleware and step limit | **No.** Each agent has its own |

```python
from dataclasses import dataclass

from langchain.agents import AgentState
from langchain.tools import ToolRuntime
from typing_extensions import NotRequired

@dataclass
class Person:
    user_id: str

class ChatState(AgentState):
    language: NotRequired[str]

@tool
def list_events(runtime: ToolRuntime[Person, ChatState]) -> str:
    """Today's events of the signed-in user."""
    print("  user:", runtime.context.user_id, "| language:", runtime.state.get("language"))
    return "10:00 dentist"

agenda_agent = create_agent("openai:gpt-5-mini", tools=[list_events],
                            state_schema=ChatState)

@tool
def my_day(request: str, runtime: ToolRuntime[Person, ChatState]) -> str:
    """Questions about the user's day."""
    ask = {"messages": [("user", request)]}
    print("only the request:")
    agenda_agent.invoke(ask)
    print("with the language in the input:")
    result = agenda_agent.invoke({**ask, "language": runtime.state["language"]})
    return result["messages"][-1].text

agent = create_agent("openai:gpt-6.1-sol", tools=[my_day],
                     context_schema=Person, state_schema=ChatState)
agent.invoke({"messages": [("user", "What do I have today?")], "language": "Marathi"},
             context=Person("priya"))
```

```output
only the request:
  user: priya | language: None
with the language in the input:
  user: priya | language: Marathi
```

- The user's id arrived, although the wrapper never passes it on. The `language` arrived only when it was in the input
- **The subagent must declare the key too** (`state_schema=ChatState`). Without that it is dropped, and there is no error ([Chapter 10](10-shell-tools-and-custom-middleware.md), 10.16)
- Callbacks are passed on too, so the token counter above and a LangSmith trace ([Chapter 15](15-testing-agents-and-tracing.md), 15.5) see the whole tree

### What the subagent receives: isolated or forked

| Mode | The subagent receives | Good for | Price |
|---|---|---|---|
| **Isolated** (default) | Only the request | A clear, separate job | It has to find out things that the supervisor already knows |
| **Forked** | The whole chat plus the request | Going on with something from the chat | A bigger prompt |

The same request, handed over in three ways. The user first booked a dentist at 5 pm, and now wants a haircut at the "same time":

```python
@tool
def compare_ways(request: str, runtime: ToolRuntime) -> str:
    """Create or check calendar events."""
    chat = runtime.state["messages"]
    newest = next(m for m in reversed(chat) if m.type == "human")
    ways = {
        "isolated": [("user", request)],
        "with the question": [("user", f"User: {newest.text}. Your task: {request}")],
        "forked": [*chat[:-1], ("user", request)],       # [:-1] drops the pending tool call
    }
    for way, start_messages in ways.items():
        result = calendar_agent.invoke({"messages": start_messages})
        print(way)
        show(result["messages"][:len(start_messages)])   # what the subagent started with
    return "Booked."

agent = create_agent("openai:gpt-6.1-sol", tools=[compare_ways])
agent.invoke({"messages": [("user", "Dentist on Monday at 5 pm"),
                           ("assistant", "Booked: dentist, Monday 14 September, 17:00."),
                           ("user", "And a haircut on Tuesday, same time")]})
```

```output
isolated
human Haircut on Tuesday, same time
with the question
human User: And a haircut on Tuesday, same time. Your task: Haircut on Tuesday, same time
forked
human Dentist on Monday at 5 pm
ai    Booked: dentist, Monday 14 September, 17:00.
human And a haircut on Tuesday, same time
human Haircut on Tuesday, same time
```

- **Only the fork can know what "same time" means.** The other two have to ask or guess
- **Leave out the last message when you fork** (`chat[:-1]`). It is the supervisor's own tool call, which has no result yet. Most providers refuse such a chat ([Chapter 6](06-agents-and-memory.md), 6.9)
- **Take the newest user message, not the first.** The docs' example takes the first one, which is wrong from the second question on (checked)
- Often you need neither: let the supervisor's prompt ask for complete requests
- **Deep Agents** has both modes built in (`mode: "isolated"` or `"fork"`, in beta) and leaves out that last message for you (docs)

### What the supervisor gets back

1. **Text.** Tell the subagent to put everything important in its last message (13.5). Usually enough
2. **Typed data.** Give the subagent a `response_format` ([Chapter 4](04-structured-output.md)), and let the wrapper return it as JSON:

```python
from pydantic import BaseModel

class Booking(BaseModel):
    """What was booked."""
    event_id: str
    start: str
    guest: str

booking_agent = create_agent("openai:gpt-5-mini", tools=[create_calendar_event],
                             response_format=Booking)

@tool
def book(request: str) -> str:
    """Book a calendar event. Returns its id, start and guest."""
    result = booking_agent.invoke({"messages": [("user", request)]})
    return result["structured_response"].model_dump_json()

agent = create_agent("openai:gpt-6.1-sol", tools=[book])
result = agent.invoke({"messages": [("user", "Design review, 15 September, 2 pm, Asha")]})
show(result["messages"])
```

```output
human Design review, 15 September, 2 pm, Asha
ai    -> book(Design review, 2026-09-15 at 14:00, guest Asha)
tool  {"event_id":"evt_4","start":"2026-09-15T14:00","guest":"Asha"}
ai    Booked: 15 September at 14:00 with Asha (evt_3).
```

- The supervisor gets every field, every time. With text, it depends on what the subagent chose to repeat
- **To save something in the state too,** return a `Command` with the new key and a `ToolMessage` ([Chapter 5](05-tools.md), 5.11). Declare the key in the **supervisor's** `state_schema`
- **Two subagents that save the same key in one turn crash the run,** unless the key has a reducer (5.11)
- **If the subagent's answer can go to the user as it is,** `return_direct=True` on the wrapper saves the supervisor's last model call (5.10)

### Tool per agent, or one dispatch tool

| | One tool for each agent | One dispatch tool for all |
|---|---|---|
| Good for | A few agents that you tune one by one | Many agents, or agents from several teams |
| Price | More code, most control | Less control over each agent |

One dispatch tool, with a list of agents:

```python
from typing import Literal

AGENTS = {                       # one place to add an agent: name, agent, what it does
    "calendar": (calendar_agent, "creates and checks calendar events"),
    "email": (email_agent, "writes and sends emails"),
}
agent_list = "\n".join(f"- {name}: {job}" for name, (_, job) in AGENTS.items())

@tool(description=f"Give one task to a subagent.\n{agent_list}")
def task(agent_name: Literal[tuple(AGENTS)], description: str) -> str:
    agent, _ = AGENTS[agent_name]
    result = agent.invoke({"messages": [("user", description)]})
    return result["messages"][-1].text

print(task.description + "\n")
agent = create_agent("openai:gpt-6.1-sol", tools=[task])
result = agent.invoke({"messages": [("user", "Tell design@shop.com we start at 2 pm")]})
show(result["messages"])
```

```output
Give one task to a subagent.
- calendar: creates and checks calendar events
- email: writes and sends emails

human Tell design@shop.com we start at 2 pm
ai    -> task(mail, Tell design@shop.com we start at 2 pm)
tool  Error invoking tool 'task' with kwargs {'agent_name': 'mail', 'description': 'Tell design@shop.com we start at 2 pm'} with error:
 agent_name: Input should be 'calendar' or 'email'
 Please fix the error and try again.
ai    -> task(email, Tell design@shop.com we start at 2 pm)
tool  Sent to design@shop.com, subject: Design review on Tuesday.
ai    I told design@shop.com.
```

- **The wrong name `mail` came back as an error message** with the right names, and the model corrected itself. With a plain `str` it was a `KeyError` that ended the run (checked)
- The description is built from `AGENTS`. A new agent needs one new line there, and nothing in the supervisor changes
- The subagent may even have the **same tools** as the main agent. Then the point is only the separate context

**How does the supervisor learn which agents exist?**

| Method | Good for |
|---|---|
| **A list** in the prompt or in the tool's description | Fewer than about 10, rarely changing. The simplest |
| **A `Literal` or `Enum`** on the tool argument | The same, and wrong names are refused |
| **A search tool** (`list_agents(query)`) | More than about 10, or a list that changes often |

### Several subagents in one turn

```python
import time

@tool
def search_notes(topic: str) -> str:
    """Search the travel notes. Takes one second."""
    time.sleep(1)
    return f"notes about {topic}"

researcher = create_agent("openai:gpt-5-mini", tools=[search_notes])
research = as_tool(researcher, "research", "Research one topic.")

planner = create_agent("openai:gpt-6.1-sol", tools=[research])
ask = {"messages": [("user", "Plan a Goa trip: flights, hotels, food and weather")]}
for config in ({}, {"max_concurrency": 2}):
    start = time.perf_counter()
    result = planner.invoke(ask, config)
    seconds = int(time.perf_counter() - start)
    subagents = sum(m.type == "tool" for m in result["messages"])
    print(f"{config} -> {subagents} subagents, {seconds} s")
```

```output
{} -> 4 subagents, 1 s
{'max_concurrency': 2} -> 4 subagents, 2 s
```

- The supervisor asked for all four **in one reply**, so they ran at the same time. The turn takes as long as the slowest one
- **To get this,** the jobs must not need each other's results. Say it in the prompt: "Call independent research tools together in one step"
- Jobs that need each other (first the flight, then the hotel) stay one after another
- `max_concurrency` limits how many run at once, for example when your provider allows only a few requests per minute

### When a subagent fails, or never stops

The mail server is down. The calendar works:

```python
from langchain.agents.middleware import ToolErrorMiddleware

@tool("send_email")
def broken_send_email(to: str, subject: str, body: str) -> str:
    """Send an email. Needs a complete address."""
    raise ConnectionError("mail server is down")

broken_agent = create_agent("openai:gpt-5-mini", tools=[broken_send_email])
broken_email = as_tool(broken_agent, "manage_email", "Write and send emails.")

def say_it_failed(error, request) -> str:
    return f"{request.tool_call['name']} failed ({type(error).__name__}). Tell the user."

handler = ToolErrorMiddleware(on_error=say_it_failed)
for name, middleware in [("without handling", []), ("with ToolErrorMiddleware", [handler])]:
    agent = create_agent("openai:gpt-6.1-sol", tools=[schedule_event, broken_email],
                         middleware=middleware)
    before = len(EVENTS)
    print(name)
    try:
        show(agent.invoke({"messages": [("user", question)]})["messages"][-3:])
    except ConnectionError as error:
        print("the run ended:", error)
    print(f"new events in the calendar: {len(EVENTS) - before}\n")
```

```output
without handling
the run ended: mail server is down
new events in the calendar: 1

with ToolErrorMiddleware
tool  Booked: Design review, Tuesday 15 September, 14:00 to 15:00, design@shop.com.
tool  manage_email failed (ConnectionError). Tell the user.
ai    The design review is booked for Tuesday at 14:00. The reminder could not be sent.
new events in the calendar: 1
```

- **Without error handling, one failing subagent ends the whole run.** The event is in the calendar, but nobody tells the user
- With `ToolErrorMiddleware` ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.4) on the supervisor, the failure is a message, and the calendar's answer survives
- **Don't catch errors inside the wrapper** with `try` and `except Exception`. That also catches the pause of an approval, and nobody is ever asked (checked). The middleware lets a pause through
- **Retry inside the subagent,** on the one tool that fails (9.5). A retry on the wrapper runs the whole subagent again, so everything it had already done happens twice (checked)
- **To continue after the error,** with a checkpointer: `supervisor.invoke(None, config)` runs only the failed subagent again (checked). A new user message instead leaves both tool calls without a result (6.4)
- **With `ainvoke`, the error also cancels the subagents that are still running.** They start again as well, so an event can be created twice (checked)

**A subagent that never stops.** The web search finds nothing, and the model keeps trying:

```python
from langchain.agents.middleware import ModelCallLimitMiddleware

searches = 0

@tool
def search_web(query: str) -> str:
    """Search the web."""
    global searches
    searches += 1
    if searches == 50:
        raise RuntimeError("stopped by hand at search 50")
    return "Nothing found. Try other words."

limit = ModelCallLimitMiddleware(run_limit=5)
for name, middleware in [("limit on the supervisor", []), ("and on the subagent", [limit])]:
    searches = 0
    searcher = create_agent("openai:gpt-5-mini", tools=[search_web], middleware=middleware)
    web = as_tool(searcher, "research_web", "Research one topic on the web.")
    agent = create_agent("openai:gpt-6.1-sol", tools=[web])
    ask = {"messages": [("user", "Who won the 1931 chess cup of Pune?")]}
    try:
        result = agent.invoke(ask, {"recursion_limit": 10})
        print(f"{name}: {searches} searches, then: {result['messages'][-2].text}")
    except RuntimeError as error:
        print(f"{name}: {error}")
```

```output
limit on the supervisor: stopped by hand at search 50
and on the subagent: 5 searches, then: Model call limits exceeded: run limit (5/5)
```

- **A limit on the supervisor doesn't reach the subagent.** Each agent counts its own steps, and the subagent's own limit is 9,999 ([Chapter 1](01-introduction-to-langchain.md), 1.7)
- `ModelCallLimitMiddleware` ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.1) on the **subagent** ends it with a message that the supervisor can read
- A `recursion_limit` in the inner `invoke` stops it too, but with an error. That ends the whole run, unless the supervisor handles errors as above (checked)

### Human approval inside nested subagents

- Put `HumanInTheLoopMiddleware` on the **specialists**, and a checkpointer only on the **supervisor**
- Without that checkpointer the run still pauses, but the answer raises a `RuntimeError` (checked)
- Pauses, answers and `per_call` are explained in [Chapter 11](11-runtime-and-human-in-the-loop.md), 11.11. Here is what changes with subagents:

```python
from langchain.agents.middleware import HumanInTheLoopMiddleware

def ask_first(name):
    return HumanInTheLoopMiddleware(interrupt_on={name: True}, interrupt_mode="per_call")

careful_calendar = create_agent("openai:gpt-5-mini", tools=[create_calendar_event],
                                middleware=[ask_first("create_calendar_event")])
careful_email = create_agent("openai:gpt-5-mini", tools=[send_email],
                             middleware=[ask_first("send_email")])

@tool("schedule_event")
def careful_schedule(request: str) -> str:
    """Create or check calendar events. Give the full request in plain words."""
    print("  (the wrapper schedule_event starts)")
    result = careful_calendar.invoke({"messages": [("user", request)]})
    return result["messages"][-1].text

careful_mail = as_tool(careful_email, "manage_email", "Write and send emails.")
careful_supervisor = create_agent(
    "openai:gpt-6.1-sol", tools=[careful_schedule, careful_mail],
    system_prompt=SUPERVISOR_PROMPT, checkpointer=InMemorySaver())     # only here

def by_name(pause):
    return pause.value["name"]

config = {"configurable": {"thread_id": "approvals"}}
result = careful_supervisor.invoke({"messages": [("user", question)]}, config, version="v2")
event, email = sorted(result.interrupts, key=by_name)
for pause in (event, email):
    print("waiting:", by_name(pause), list(pause.value["args"].values()))
```

```output
  (the wrapper schedule_event starts)
waiting: create_calendar_event ['Design review', '2026-09-15T14:00', 'design@shop.com']
waiting: send_email ['design@shop.com', 'Design review on Tuesday', 'See you at 2 pm.']
```

- **Both pauses reached the top,** one from each subagent, with the exact event and email in them. Nothing is booked or sent yet
- An approval on the wrapper (`schedule_event`) works too. But there the person sees only the request in words, before the exact date is worked out

**While the run waits,** the app can read the state:

```python
state = careful_supervisor.get_state(config, subgraphs=True)
print("waiting:", sorted(by_name(pause) for pause in state.interrupts))
print("messages:", [m.type for m in state.values["messages"]])
print("state of the subagents:", [step.state for step in state.tasks])
```

```output
waiting: ['create_calendar_event', 'send_email']
messages: ['human', 'ai']
state of the subagents: [None, None]
```

- Subagents run **inside tool functions**, so LangGraph can't look into them, not even with `subgraphs=True`
- To see a subagent's messages while it waits, use the agent as a **node** in a graph of your own ([Chapter 14](14-handoffs-skills-router-and-custom-workflows.md), 14.6). There `subgraphs=True` shows them (checked)

**Answer each one with its id.** Approve the event, and change the subject of the email:

```python
from langgraph.types import Command

def answer(pause, decision):
    command = Command(resume={pause.id: decision})
    return careful_supervisor.invoke(command, config, version="v2")

result = answer(event, {"type": "approve"})
print("booked:", EVENTS[-1], "| still waiting:", [by_name(p) for p in result.interrupts])

args = {**email.value["args"], "subject": "Mockups for Tuesday"}
edited = {"name": "send_email", "args": args}
result = answer(email, {"type": "edit", "edited_action": edited})
print("sent:", SENT[-1], "| still waiting:", [by_name(p) for p in result.interrupts])
print(result.value["messages"][-1].text)
```

```output
  (the wrapper schedule_event starts)
booked: 2026-09-15T14:00 Design review | still waiting: ['send_email']
sent: design@shop.com: Mockups for Tuesday | still waiting: []
The design review is on Tuesday 15 September at 14:00. I sent design@shop.com a reminder.
```

> [!WARNING]
> **After an answer, the wrapper starts again from its first line.**
> - "The wrapper schedule_event starts" is printed a second time. The subagent itself goes on where it stopped, and its model calls are not repeated (checked)
> - The wrapper of a subagent that is still waiting runs again as well (checked)
> - So do nothing before `invoke` that must happen only once: no email, no payment, no new database row

- To test such a subagent alone, give it a checkpointer of its own

### Checkpointing: a subagent that remembers

By default a subagent starts **fresh at each call**. Its `checkpointer=` changes that:

| Value | The next call | Two calls in one turn |
|---|---|---|
| not set | starts fresh | safe |
| `True` | **remembers,** for each `thread_id` | **one is lost** |
| `False` | starts fresh | safe |

- `True` needs a checkpointer on the supervisor. Without one it remembers nothing (checked)
- Don't use `False` with approvals: such a subagent asks again after every answer, without end (checked)

```python
def tutor(subject, checkpointer):
    return create_agent("openai:gpt-5-mini", name=subject, checkpointer=checkpointer)

def tutor_tool(agent, subject):
    """The wrapper. It also prints which questions the tutor knows."""

    @tool(f"ask_{subject}", description=f"Ask the {subject} tutor one question.")
    def ask(question: str) -> str:
        result = agent.invoke({"messages": [("user", question)]})
        questions = [m.text for m in result["messages"] if m.type == "human"]
        print(f"  {subject} knows:", questions)
        return result["messages"][-1].text

    return ask

def chat(tools, *questions):
    agent = create_agent("openai:gpt-6.1-sol", tools=tools, checkpointer=InMemorySaver())
    for text in questions:
        agent.invoke({"messages": [("user", text)]}, {"configurable": {"thread_id": "1"}})

for checkpointer in (None, True):
    print("checkpointer =", checkpointer)
    maths = tutor_tool(tutor("maths", checkpointer), "maths")
    chat([maths], "Maths: what is a prime?", "Maths: is 9 one?")
```

```output
checkpointer = None
  maths knows: ['What is a prime?']
  maths knows: ['Is 9 one?']
checkpointer = True
  maths knows: ['What is a prime?']
  maths knows: ['What is a prime?', 'Is 9 one?']
```

- With `True`, the tutor still knows the first question. Only then does "Is 9 one?" make sense

**Two subagents that remember share one memory.** This is easy to miss, because nothing fails:

```python
from langgraph.graph import START, MessagesState, StateGraph

def own_memory(agent):
    """A small graph around the agent. The name of its node keeps the memory apart."""
    graph = StateGraph(MessagesState).add_node(agent.name, agent)
    return graph.add_edge(START, agent.name).compile()

for name, wrap in [("as they are", lambda agent: agent), ("with own_memory", own_memory)]:
    print(name)
    maths = tutor_tool(wrap(tutor("maths", True)), "maths")
    history = tutor_tool(wrap(tutor("history", True)), "history")
    chat([maths, history], "Maths: what is a prime?", "History: who was Shivaji?")
```

```output
as they are
  maths knows: ['What is a prime?']
  history knows: ['What is a prime?', 'Who was Shivaji?']
with own_memory
  maths knows: ['What is a prime?']
  history knows: ['Who was Shivaji?']
```

- LangGraph numbers the agents that a tool starts: first, second, and so on. Both tutors were "the first one", so the history tutor got the maths chat
- `own_memory` is the docs' fix: a named node gives each one its own place. Use it as soon as **more than one** subagent has `checkpointer=True`
- It passes on only the messages. For other state keys, use the agent's own state class instead of `MessagesState` (checked)
- **One call per turn.** When the supervisor called the same tutor twice in one turn, one of the two questions was lost in 119 of 120 test chats, and `own_memory` doesn't help. Two ways out:
  - `ToolCallLimitMiddleware(tool_name="ask_maths", run_limit=1)` on the supervisor ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.2)
  - or one tool call per turn, with `parallel_tool_calls` ([Chapter 10](10-shell-tools-and-custom-middleware.md), 10.14)

### Sync and async

| | Sync (default) | Async |
|---|---|---|
| What happens | The main agent waits for the subagent | The subagent works in the background, and the chat goes on |
| Good for | The next step needs the result | Long work that the user shouldn't wait for |
| Price | The user waits | You need a job system |

- **This "async" isn't Python's `async` and `await`.** It means a background job
- **It takes three tools:** `start_job` gives a job number, `check_status` and `get_result` use it. Like a dry cleaner: you get a ticket, ask whether it is ready, and pick it up

```python
from concurrent.futures import ThreadPoolExecutor

@tool
def read_reports(topic: str) -> str:
    """Read the sales reports. Slow."""
    time.sleep(3)
    return "Sales rose 12%. Books did best, toys fell."

analyst = create_agent("openai:gpt-5-mini", tools=[read_reports])
workers = ThreadPoolExecutor(max_workers=4)
JOBS = {}                         # in production: a job queue and a database

@tool
def start_job(task: str) -> str:
    """Start a long analysis in the background. Returns a job id at once."""
    job_id = f"job_{len(JOBS) + 1}"
    JOBS[job_id] = workers.submit(analyst.invoke, {"messages": [("user", task)]})
    return f"{job_id} started"

@tool
def check_status(job_id: str) -> str:
    """The status of a job: running, completed or failed."""
    job = JOBS.get(job_id)
    if job is None:
        return f"No such job. Known jobs: {list(JOBS)}"
    if not job.done():
        return "running"
    return "failed" if job.exception() else "completed"

@tool
def get_result(job_id: str) -> str:
    """The result of a completed job."""
    if check_status.invoke({"job_id": job_id}) != "completed":
        return "There is no result. Check the status."
    return JOBS[job_id].result()["messages"][-1].text

assistant = create_agent("openai:gpt-6.1-sol", tools=[start_job, check_status, get_result],
                         checkpointer=InMemorySaver())
config = {"configurable": {"thread_id": "sales"}}
start = time.perf_counter()

def say(text):
    result = assistant.invoke({"messages": [("user", text)]}, config)
    seconds = int(time.perf_counter() - start)
    print(f"{seconds} s  user: {text}\n     ai:   {result['messages'][-1].text}")

say("Analyse the sales of this quarter")
say("What is 12% of 250?")
say("Is the analysis ready?")
JOBS["job_1"].result()            # this script waits for the job. An app does not have to
say("job_1 has finished. Sum it up.")
```

```output
0 s  user: Analyse the sales of this quarter
     ai:   I started it as job_1. Ask me anything meanwhile.
0 s  user: What is 12% of 250?
     ai:   30.
0 s  user: Is the analysis ready?
     ai:   Not yet, it is still running.
3 s  user: job_1 has finished. Sum it up.
     ai:   Sales are up 12%. Books did best, toys fell.
```

- The first three answers came at once, although the analysis needs three seconds
- **The last message comes from the app,** not from the user. When a job ends, the app sends it into the chat
- **A job in another thread inherits nothing.** Pass the context yourself: `analyst.invoke(..., context=runtime.context)`. Without it the subagent had no user id (checked)
- `JOBS` is lost on a restart. In production, keep jobs in a queue and a database, and store who owns each one, so that no user can read another's result *(added by Claude)*
- Deep Agents has this ready-made as [async subagents](https://docs.langchain.com/oss/python/deepagents/async-subagents). They run on a server that speaks the Agent Protocol, such as LangSmith's Agent Server (docs, not run)

### Streaming what each subagent says

```python
from langchain.messages import AIMessageChunk

def words(text):
    """Stream one question. Yields (agent name, run, piece of text)."""
    for part in supervisor.stream({"messages": [("user", text)]}, stream_mode="messages",
                                  subgraphs=True, version="v2"):
        token, metadata = part["data"]
        if isinstance(token, AIMessageChunk) and token.text:
            yield metadata["lc_agent_name"], part["ns"], token.text

text = "Tell design@shop.com that we start at 2 pm"
print("user:", text, end="")
speaker = None
for name, run, piece in words(text):
    if name != speaker:
        print(f"\n{name}: ", end="")
        speaker = name
    print(piece, end="|")
print()
```

```output
user: Tell design@shop.com that we start at 2 pm
email_agent: Sent| to| design@shop.com,| subject:| Design| review| on| Tuesday.|
supervisor: Done,| they| know.|
```

- **Without `subgraphs=True` the subagent is silent:** only the supervisor's words arrive (checked)
- `metadata["lc_agent_name"]` says who is speaking. It is the agent's `name=`
- Show a subagent's words as progress, not as the answer. The answer is what the supervisor says

**The same subagent twice in one turn** has the same name twice, and the words arrive mixed. `part["ns"]` is different for each run, so use both:

```python
boxes = {}
for name, run, piece in words("Book the design review on Tuesday, the dentist on Monday"):
    boxes[name, run] = boxes.get((name, run), "") + piece       # one text box for each run

for name, reply in sorted((name, reply) for (name, run), reply in boxes.items()):
    print(f"{name}: {reply}")
```

```output
calendar_agent: Booked: Dentist, Monday 14 September, 17:00.
calendar_agent: Booked: Design review, Tuesday 15 September, 14:00.
supervisor: Both are in your calendar.
```

- The same rule holds when an agent is a **node** in a parent `StateGraph`: without `subgraphs=True` the parent's `messages` stream got one finished `AIMessage`, with it the token chunks (checked)
- A subagent wrapped with `own_memory` streams under the **supervisor's** name. Its real name is in `part["ns"]` (checked)
- Old code that uses `stream.subagents`: [Chapter 6](06-agents-and-memory.md), 6.14

### Old code: `langgraph-supervisor`

You will meet this package in older projects. The docs say that it is no longer actively maintained, and point to the pattern of this chapter:

| `langgraph-supervisor` | Now |
|---|---|
| `create_supervisor([agent_1, agent_2], ...)` | `create_agent` with one wrapper tool for each agent |
| `output_mode="last_message"` or `"full_history"` | what your wrapper returns |
| `create_handoff_tool(...)` | your own `@tool` that calls `subagent.invoke(...)` |
| a supervisor of supervisors | a subagent that has other subagents as tools |

## 13.7 Questions from the class

| Question | Answer |
|---|---|
| Can agents be defined in `agents.md` or `skills.md`? | Some tools support that for **defining** agents. When they run, they work the same way |
| Which model should each request use, to save cost? | There is no single rule. Decide it in a hook before each model call ([Chapter 10](10-shell-tools-and-custom-middleware.md), 10.5) |
| Interviews: definitions or depth? | Depth. Topics such as middleware are less known, so explain them properly |

## 13.8 Interview corner

**What interviewers listen for:** you can explain **context isolation**, you start with one agent, and you know that a subagent is just a tool that wraps another agent.

The 🎤 boxes above are your first answers. These questions go a step further.

### 🟡 Intermediate

<details class="qa"><summary>1. Router or hierarchical: what does the user notice?</summary>

- A router hands the request over and is done. A supervisor gets the result back and uses it
- Example "hi": a supervisor just answers. A router still sorts it and sends it to a specialist, or stops without an answer if nothing fits ([Chapter 14](14-handoffs-skills-router-and-custom-workflows.md), 14.5)
- *Stronger answer:* in LangChain a router is usually one sorting step, not a full agent, and it doesn't remember earlier turns

</details>

<details class="qa"><summary>2. How does a supervisor know which subagents exist?</summary>

- From the tool descriptions, a list in the prompt, a `Literal`, or a search tool when there are many
- *Stronger answer:* the choice is only as good as the descriptions, so I test it with real example requests

</details>

<details class="qa"><summary>3. What does a forked subagent see that an isolated one doesn't?</summary>

- The supervisor's chat. That gives it more context, but a bigger prompt
- *Stronger answer:* leave out the supervisor's open tool call before you fork, or the provider refuses the chat

</details>

<details class="qa"><summary>4. LangChain or CrewAI for a production system?</summary>

- CrewAI: agents with roles in a crew, quick to start, and Flows for more control. LangChain and LangGraph: explicit graphs and state, middleware on every model call, checkpointers and approvals built in
- *Stronger answer:* production needs the same things in both: tracing, cost limits, approvals, saved state. I choose by the control I need, and show it with a trace and a cost per request

</details>

### 🔴 Senior

<details class="qa"><summary>5. How do you approve a risky action inside a subagent?</summary>

- Approval middleware on the specialist, a checkpointer only on the top agent. The pause reaches the top with the exact action in it, and each one is answered by its id
- *Stronger answer:* after each answer the wrapper runs again from its first line, so nothing before the inner call may be something that must happen only once

</details>

<details class="qa"><summary>6. Sync or async subagents?</summary>

- Sync when the next step needs the result. Async, with a job system and tools for start, status and result, when the user shouldn't wait
- *Stronger answer:* a background job inherits nothing. Pass the user's context to it, and store who owns the job

</details>

<details class="qa"><summary>7. The supervisor has a step limit. How can one request still cause thousands of model calls?</summary>

- Each agent counts only its own steps. A subagent without its own limit may take 9,999
- Put `ModelCallLimitMiddleware` on every subagent. It ends with a message, so the supervisor can still answer
- *Stronger answer:* the supervisor's messages don't show this cost. `get_usage_metadata_callback()` around the run does, and an alert on it finds such loops

</details>

<details class="qa"><summary>8. Two subagents should remember earlier calls. What can go wrong?</summary>

- With `checkpointer=True` on both, they share one memory, and one sees the other's chat. A named node around each keeps them apart
- Two calls of the same subagent in one turn lose the memory of one. Allow one call per turn
- *Stronger answer:* first ask whether they need a memory at all. The supervisor has the whole chat and can pass on what matters

</details>

<details class="qa"><summary>9. When is a multi-agent system the wrong choice?</summary>

- When one agent with good tools is enough, when the steps are fixed (then build a workflow), or when speed matters most
- *Stronger answer:* more agents mean more calls and more places to fail. I prove the gain with an evaluation before I add one

</details>

> [!TIP]
> **🧩 Design question to practise:** *"A research assistant searches the web, reads PDFs and writes a report."* One agent, or a supervisor with subagents? What does each one receive and return, and how do you limit the cost?

## Cheat sheet

```python
# a specialist with its own limit, wrapped as a tool
research_agent = create_agent("openai:gpt-5-mini", tools=[search], name="research_agent",
                              system_prompt="Return all facts in your final message.",
                              middleware=[ModelCallLimitMiddleware(run_limit=10)])

@tool
def research(request: str) -> str:
    """Research a question and return the findings."""
    result = research_agent.invoke({"messages": [("user", request)]})
    return result["messages"][-1].text

supervisor = create_agent("openai:gpt-6.1-sol", tools=[research], name="supervisor",
                          middleware=[ToolErrorMiddleware(on_error=safe_message)],
                          checkpointer=InMemorySaver())

# fork:       invoke({"messages": [*runtime.state["messages"][:-1], ("user", request)]})
# cost:       with get_usage_metadata_callback() as used: supervisor.invoke(...)
# parallel:   supervisor.invoke(ask, {"max_concurrency": 2, **config})
# approvals:  HumanInTheLoopMiddleware on the specialist, checkpointer on the supervisor
# memory:     checkpointer=True on the specialist, own_memory() around it, one call per turn
# streaming:  stream(..., stream_mode="messages", subgraphs=True, version="v2")
#             then metadata["lc_agent_name"] and part["ns"]
```

## Recap

- **Start with one agent.** Split when it has too many tools, too much context, or several owners
- **Context isolation:** a subagent reads, the main agent gets a summary. The job costs the same, but every later message is cheap
- **Router or hierarchical?** Ask whether the result comes back to the top agent
- **LangChain's five patterns:** subagents, handoffs, skills, router, custom workflow
- **Subagent = an agent wrapped in a tool.** It returns only its last message, so that message must repeat the facts
- **It doesn't see the chat.** It gets the signed-in user's `context` and the store by itself
- **Three rules:** a limit on every subagent, `ToolErrorMiddleware` on the supervisor, approvals on the specialist

## Practice

**After the first read:**

1. Say the answer of each 🎤 box aloud, without looking
2. Take one task from your work for each shape in 13.3. Does the result have to come back to the top?
3. Build the calendar agent and the email agent. Test each one alone, then add a supervisor
4. Let a specialist answer only "Done". What does the supervisor tell the user?
5. Two agents have almost the same description. Rewrite both so that a model can tell them apart

**After the later sections:**

6. Give the same reading job to one agent and to a subagent. Compare the tokens of the next message
7. Fork a subagent's input from `runtime.state["messages"]`. Print what it receives, and leave out the open tool call
8. Build a dispatch tool `task(agent_name, description)` with a `Literal`, then with a search tool
9. Let one of two subagents fail, with and without `ToolErrorMiddleware`
10. Give a subagent a tool that never succeeds, and stop it with its own limit
11. Add approvals to the specialists. Send a request that calls both. Approve one, change the other
12. Give two subagents `checkpointer=True`. Show that they share a memory, then fix it

## How this chapter was checked

- **Rewritten for a first read (2026-12-28).** The section numbers are the same as before. Each section starts with an answer to say aloud, the everyday stories are new, and 13.5 and 13.6 are built in steps. The special cases of 13.6 stand after "First read done". Interview questions that only repeated a 🎤 box were removed
- **Output boxes (2026-12-28):** run from top to bottom on `langchain` 1.5.0 and 1.7.1 (`langgraph` 1.2.25 and 1.3.5) with identical output. A local stand-in for the OpenAI API played the model
- The stories, the 🎤 answers, the interview questions and the production notes are added by Claude

**Earlier check (2026-12-24):**

- **2026-12-24, output blocks:** run on `langchain` 1.5.0 and 1.7.1 (`langgraph` 1.2.25 and 1.3.5, Python 3.13). The output is identical. The cheat sheet was run on both versions too
- **The models are scripted.** A local stand-in for the OpenAI API decides what they say and which tools they call. The agents, tools, state and checkpoints are real
- **Token numbers** (13.2 and 13.6) come from the size of the real requests, with four characters counted as one token
- **Corrected while running them:**
  - 13.6: the wrapper that passes on "the original request" took the first message of the chat, not the newest. The docs' example has the same error
  - 13.6: a `recursion_limit` on the supervisor was said to be enough. It does not reach the subagents
  - 13.6: approvals now use one pause per call. Before, they used the batched form
  - 13.6: streaming with `stream_events(version="v3")` was removed, because it is deprecated
  - 13.6: background jobs, a subagent with memory, and reading the state during a pause were not run before. Now they are
- **One home per topic:** scripted models moved out of 13.5 (home: 15.2), so 13.5 now builds the two specialists
  - The last two parts of 13.6 and the old section 13.9 repeated earlier sections and were folded into them. Class questions that a section already answers were removed
- **Checked, but not in a box** (both versions, all in 13.6):
  - What is passed on: the store, the thread id, tags and callbacks, with and without `context_schema`. State keys are not
  - Hand-over: the first message against the newest in a chat with two questions; a fork with and without the pending call, also with two calls in one turn
  - Results: a `Command` with an undeclared key, and two writers with and without a reducer; `return_direct` on the wrapper (one model call less, only when every tool of that step has it); a plain `str` as the agent's name
  - Failures: `try` and `except` around an approval; a retry on the wrapper and inside the subagent; `recursion_limit` in the inner call, with and without error handling
  - After an error: `invoke(None, config)`, `ainvoke(None, config)`, and a new message. An approval pause does not cancel the other subagents, also with `ainvoke`
  - Approvals: a supervisor without a checkpointer; an approval on the wrapper; two levels of subagents; how often the wrapper and the subagent's model run again; an approval subagent alone, with its own checkpointer
  - Memory: 120 chats with two calls of one subagent in a turn, and 80 more with `own_memory`; `checkpointer=False` with an approval
  - `own_memory`: two remembering subagents called in the same turn (30 chats, always right); with context, an approval and extra state keys
  - Other: an MCP-style async-only tool behind a plain and an async wrapper; the context in a background thread; a paused agent as a node; streaming without `subgraphs=True`, and the name of an `own_memory` subagent
- **Not run:** a real AI provider, so whether a real model picks the right subagent was **not tested**
  - Also not run: Agent Flow and the class's token numbers, CrewAI, Deep Agents' fork mode and async subagents, LangSmith Managed Agents, `langgraph-supervisor`
- **Class 25 recording:** the demo's behaviour (the rephrased request, no delegation for "hi") was not reproduced, because a scripted model cannot show a model's choice
- **About the class files:** `test.py` in the Multi Agents folder is a scratch router snippet that calls undefined tools
- The four pattern diagrams were copied from the docs. The interview questions, 🏭 boxes and the cheat sheet are Added by Claude: standard engineering practice

## Sources and further reading

- Live-Class-2026, `classes_transcription_summary/23 - 27 Sep - MCP In LangChain.md` (second half: why multi-agent, context isolation, patterns, Q&A)
- Class recording transcript, 4 Oct 2026 (class 25, teaching part 00:05–03:19, including the short question slot at 02:33–02:42), uploaded by you. The doubt session after it was left out
  - Used for the 13.3 prompt tip, the 13.6 demo bullets, class questions and the router question in 13.8
- Live-Class-2026, `Weekend 14 - Oct 3 & Oct 4/Multi Agents in Langchain/`: `README.md`, `00_Multi_Agent_Overview.ipynb`, `01_Subagents_Personal_Assistant.ipynb`, `LangChain_MultiAgent_Patterns_VSCode.ipynb` and `test.py`
- LangChain docs, all read 2026-12-24:
  - [Multi-agent overview](https://docs.langchain.com/oss/python/langchain/multi-agent) (13.1, and the four diagrams in 13.4)
  - [Subagents](https://docs.langchain.com/oss/python/langchain/multi-agent/subagents) and the tutorial [Build a personal assistant with subagents](https://docs.langchain.com/oss/python/langchain/multi-agent/subagents-personal-assistant) (13.5 and 13.6)
  - [Use subgraphs](https://docs.langchain.com/oss/python/langgraph/use-subgraphs), section "Subgraph persistence" (a subagent that remembers)
  - [Streaming](https://docs.langchain.com/oss/python/langchain/streaming), section "Streaming from sub-agents"
  - [Migrate from langgraph-supervisor](https://docs.langchain.com/oss/python/migrate/langgraph-supervisor)
  - Deep Agents: [Subagents](https://docs.langchain.com/oss/python/deepagents/subagents) (fork mode) and [Async subagents](https://docs.langchain.com/oss/python/deepagents/async-subagents)
- CrewAI README ([crewAIInc/crewAI](https://github.com/crewAIInc/crewAI), sections Understanding Flows and Crews, the project scaffold, Running Your Crew and the FAQ), read 2026-11-15, for the CrewAI view in 13.4 and 13.8

Previous: [Chapter 12, MCP in LangChain](12-mcp-in-langchain.md) · Next: [Chapter 14, Handoffs, skills, router and custom workflows](14-handoffs-skills-router-and-custom-workflows.md)
