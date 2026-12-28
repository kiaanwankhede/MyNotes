# Chapter 13: Multi-agent systems and subagents

## 13.1 Why one agent is not enough

- The simplest setup: **one agent with a pile of tools** (email, calendar, search, a spreadsheet)
- It works until a request touches several tools at once
- Class example: "reply to Sarah confirming Thursday at 2 p.m." With fifteen or more tools competing for attention, the agent may reply "sounds good" **without checking the calendar** it had access to
- A real company splits work into teams for the same reason: it is faster, better, and easier on each person's context
- The notebook's three reasons to go multi-agent:
  - **Context management:** specialised knowledge without overwhelming one context window
  - **Distributed development:** different teams own different capabilities
  - **Parallelisation:** specialised workers run subtasks at the same time
- **Default to one agent first.** Add more only when tools, context, teams or latency really demand it
  - The docs agree: one agent with the right (sometimes dynamic) tools and prompt can often do the job ([Chapter 7](07-middleware.md), 7.4)
- **Signals that you do need more** (docs):
  - one agent has **too many tools** and keeps choosing badly
  - a domain needs **long, specialised context**: its own prompts and its own tools
  - capabilities must **unlock in order**, only after certain conditions are met
- **Context engineering is the core of it** (docs): the quality of the system depends on what each agent sees ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.8)
- For built-in subagents, skills, planning and a virtual file system, the docs point to **Deep Agents** ([Deep Agents, Chapter 2](../deep-agents/02-deep-agents-middleware.md)), or to **LangSmith Managed Agents**, which runs them for you
- In LangChain v1 the idea is `Agent = Model + Harness`. A multi-agent system is **several agent objects wired in one of a few well-understood shapes**

> [!IMPORTANT]
> **🏭 In production**
> - Start with one agent; add subagents only when you can show context bloat or tool confusion. Every extra agent multiplies model calls, cost and latency
> - Trace the whole tree: a wrong answer usually starts in a subagent's last message
> - *Added by Claude.*

## 13.2 Context bloat and context isolation

**The live demo (class 23).** A visualiser called **Agent Flow** reads a Claude Code session's local files through hooks and draws agents, tools and token use. It makes **no model calls of its own**. It needs Claude Code, which needs a subscription.

1. **Analyse a codebase in the main agent.** A fresh session started near **5K** tokens. Reading file after file, the context climbed through 8K, 15K, 71K, 85K and 101K, and ended near **178K**
2. **The bill keeps coming.** Even an unrelated follow-up started from about 178K, so every later call carried the whole codebase
3. **The same job through a sub-agent.** A fresh session (about 5K): "start a separate sub-agent, analyse the code there, return only a summary." The main agent stayed around **10 to 11K**

- **Context bloat:** the context fills with material no longer needed. Thousands of file contents sit in the history where a one-paragraph summary would do. Class picture: every book stays on the table instead of one summary
- **Context isolation:** the sub-agent does spend tokens reading, but the parent only ever sees the **summary**, so every later call is cheap
- It is like handing a ten-day task to an intern and reading their summary instead of thousands of files
- The drop came from **architecture, not from smaller models**
- Summaries lose detail. In the long run this still beats a bloated agent, and the original files can be re-read on demand
- **Why not just compress the main chat?** If about 170K of the context is code, the summary is dominated by code and can crowd out the earlier conversation. With a sub-agent the chat and the code summary stay in proportion
- **The right model for each job:** a strong model for the main agent, a cheap one for code analysis, or even another provider. The class prompt example: Haiku for summaries, Opus for design, Sonnet for implementation
  - A developer must design that split with sub-agents that each use the intended model
- **Multi-agent is not automatically cheaper.** More agents can use more tokens, depending on how they are written
- **Nothing is lossless.** The answer is sending the **relevant** context, not everything. Models also favour the start and end of a long context, like a person recalling a long meeting

### The same effect, measured

- Two agents get the same job: explain six files of Python's own source code. One reads them itself, the other gives the reading to a subagent
- How to build a subagent comes in 13.6. Here, look only at the token numbers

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

- **The job itself costs the same.** Someone has to read the files. They hold about 35,000 tokens, but 116,000 were sent, because every model call sends the files read so far again
- **After the job, the difference is large.** In the first chat the files stay in the history, so "Thanks!" costs 35,000 tokens, and so does every later message. In the second one it is 188
- So a subagent pays off when the chat **goes on** after the heavy reading. For one question and one answer it saves nothing
- Prompt caching ([Chapter 3](03-models-messages-and-parameters.md), 3.8) makes the repeated part cheaper, not smaller. The files still fill the context window
- *Estimates: four characters were counted as one token. Your Python version changes them a little, because the files differ*

## 13.3 The common shapes, with no framework

Multi-agent just means **more than one agent**. They can be combined in any shape.

| Shape | How it works | When it fits |
|---|---|---|
| **Chain** | One agent's output is the next agent's input | Steps that depend on each other |
| **Parallel** | The same request goes to several agents at once, then results merge (often just async code you write) | Independent tasks, such as research split into questions |
| **Controller or router** | One agent's only job is to decide who handles a request. The result does **not** come back | Sorting requests to specialists |
| **Reactive or feedback loop** | A worker does the job and an evaluator checks it, looping | Work that needs review |
| **Hierarchical** | An orchestrator delegates to sub-agents **and uses their results** | The most common shape in practice |
| **Planner and executor** | A planner splits a job into subtasks that other agents carry out | Larger jobs divisible into steps |

- **Router against hierarchical:** the difference is whether **control returns to the top agent**. A router hands off and is done. An orchestrator gets the result back and uses it
- **Multi-agent** means several agents. **Hierarchical** means agents living underneath another agent. Class: sub-agent and hierarchical are largely the same idea, an "agent as a tool"
- **A2A** is a separate topic: a protocol for agents built in **different frameworks** (say LangChain and ADK) to talk to each other
- **How an orchestrator chooses** is the same as tool choice. Each agent has a **name and description**, and the model decides from them
  - **Routing quality equals description quality.** Overlapping agents ("secondary school maths" and "high school maths") get confused
  - It can still be wrong. Tell it to ask a follow-up when unsure, sharpen the descriptions, and catch mistakes as a developer
  - A request that matches no agent may go to the closest one, which says it cannot help, and the orchestrator then tells the user it is unsupported
  - **Say it in the supervisor prompt too.** An explicit line such as "use `handle_booking_question` for seat questions" makes delegation more likely than a good description alone (class)
  - **Test the choice with a real model.** Send it a set of example requests and check which agent it picks *(added by Claude)*
- **Router agent against LLM router:** the same idea with different words. **OpenRouter** is a catalogue of many models, not a router in this sense

## 13.4 LangChain's five patterns

| Pattern | Core mechanism | Best fit |
|---|---|---|
| **Subagents** | A supervisor agent calls other agents **as tools** | Distinct domains with their own tools and prompts, centralised control |
| **Handoffs** | State decides which prompt and tools are active | A sequence of stages, or agents trading control |
| **Skills** | One agent **loads specialist prompt content on demand** | Many specialisations, loaded only when needed |
| **Router** | A classification step fans out to agents **in parallel**, then synthesises | Independent knowledge verticals |
| **Custom workflow** | A hand-built LangGraph graph of any shape | Anything else, or a mix |

- LangChain's own wording maps to the class shapes: **subagents** are the hierarchical shape, **handoffs** resemble routing, and a **custom workflow** is left open
- **Patterns combine.** A subagent system can have a sub-agent that is itself a router. A handoff stage can use skills to manage its context. Pick **per sub-problem**, not once for the whole system
- This chapter covers **subagents**. [Chapter 14](14-handoffs-skills-router-and-custom-workflows.md) covers the other four, and a comparison table

**The four shapes, as the docs draw them:**

![Subagents (LangChain docs): the user request goes to a main agent, which calls subagents A, B and C as tools, each returning to it, then answers](images/pattern-subagents.png)

![Handoffs (LangChain docs): agents pass control to each other through tool calls; each can hand off or answer the user directly](images/pattern-handoffs.png)

![Skills (LangChain docs): one agent stays in control and loads specialised prompts and knowledge on demand](images/pattern-skills.png)

![Router (LangChain docs): a routing step classifies the input, sends it to one or more specialised agents, and the results are combined](images/pattern-router.png)

### LangChain or CrewAI for multi-agent work?

- **Class view:** LangChain and LangGraph, for low-level control. Middleware sees and changes every model call, which is where cost, observability and execution are controlled. In CrewAI it is "possible, just harder to gauge"
- **CrewAI's own docs:** a **crew** is a team of agents, each defined by a **role, goal and backstory**
  - Its tasks run with a **sequential** process, or a **hierarchical** one where a manager agent plans, delegates and checks results
- New CrewAI projects keep agents in `agents/*.jsonc` files; `--classic` gives the older `config/agents.yaml` and `config/tasks.yaml`. For explicit control CrewAI adds **Flows**: event-driven workflows with state and branching
- Pick by the control you need, and prove it with traces and cost numbers (*added by Claude*)

## 13.5 Two specialists, each tested alone

- The class project is a **personal assistant** that manages a calendar and sends emails. Two specialists do the work. This section builds them, and 13.6 puts a supervisor on top
- **Test each specialist alone first.** When the whole system gives a wrong answer later, you know where to look

```python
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

@tool
def send_email(to: str, subject: str, body: str) -> str:
    """Send an email. Needs a complete address."""
    SENT.append(f"{to}: {subject}")
    return f"Sent to {to}: {subject}"

calendar_agent = create_agent(
    "openai:gpt-5-mini",
    tools=[get_available_time_slots, create_calendar_event],
    system_prompt=f"You manage a calendar. Today is {TODAY}. Work out exact dates. "
                  "In your last message, repeat what you booked: title, time and guest.",
    name="calendar_agent",
)
email_agent = create_agent(
    "openai:gpt-5-mini",
    tools=[send_email],
    system_prompt="You write and send short emails. "
                  "In your last message, repeat who got the email and its subject.",
    name="email_agent",
)
```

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
print()
request = "Remind design@shop.com of the design review, Tuesday at 2 pm"
show(email_agent.invoke({"messages": [("user", request)]})["messages"])
```

```output
human Design review with design@shop.com next Tuesday at 2 pm
ai    -> get_available_time_slots(design@shop.com, 2026-09-15)
tool  ["09:00", "14:00", "16:00"]
ai    -> create_calendar_event(Design review, 2026-09-15T14:00, design@shop.com)
tool  Created evt_1: Design review, 2026-09-15T14:00, design@shop.com
ai    Booked: Design review, Tuesday 15 September, 14:00 to 15:00, design@shop.com.

human Remind design@shop.com of the design review, Tuesday at 2 pm
ai    -> send_email(design@shop.com, Design review on Tuesday, See you at 2 pm.)
tool  Sent to design@shop.com: Design review on Tuesday
ai    Sent to design@shop.com, subject: Design review on Tuesday.
```

- **A specialist turns words into exact values.** "Next Tuesday at 2 pm" became `2026-09-15T14:00`, because a calendar API accepts nothing else
- **The last message repeats the facts.** The supervisor will see nothing else. The common failure is a subagent that calls its tools correctly and then only says "Done"
- **The date in this prompt is fixed when the agent is created.** A server that runs for days needs a `@dynamic_prompt` that reads the clock ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.8)
- To test the wiring without an API key, use a scripted model ([Chapter 15](15-testing-agents-and-tracing.md), 15.2). It cannot tell you whether a real model picks the right tool

## 13.6 Pattern 1: subagents

```mermaid
flowchart TD
    U([User]) --> S[Supervisor agent]
    S -->|tool: schedule_event| C[Calendar subagent]
    S -->|tool: manage_email| E[Email subagent]
    C -->|final message only| S
    E -->|final message only| S
    S --> U
```

A **supervisor** agent calls sub-agents **as tools**. It decides which to call, with what input, and how to combine the results.

- Sub-agents are **stateless by default**. They do not remember past calls. All conversation memory lives in the supervisor
- Sub-agents return results **to the supervisor**, not to the user
- **Use it when:** several distinct domains, each with its own tools or logic, and you want centralised control. With just a few tools, one agent is enough
- **What the live demo showed** (class 25: a `booking_specialist` agent with `check_seat_availability`, wrapped as the tool `handle_booking_question`):
  - The subagent received the **supervisor's rephrasing**, not the user's words. The supervisor writes the tool's `query` argument
  - "hi" called **no** subagent: the supervisor answered it itself. A router would still classify it ([Chapter 14](14-handoffs-skills-router-and-custom-workflows.md), 14.5)
  - Subagents never talk to each other. Everything goes through the supervisor, unless you give one agent another as a tool (a second level)

### The mechanism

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

SUPERVISOR_PROMPT = ("You are a personal assistant. Use schedule_event for the calendar "
                     "and manage_email for emails. Call independent tools together.")
supervisor = create_agent("openai:gpt-6.1-sol", tools=[schedule_event, manage_email],
                          system_prompt=SUPERVISOR_PROMPT, name="supervisor")

question = "Design review with design@shop.com next Tuesday, 2 pm, and remind them by email"
with get_usage_metadata_callback() as used:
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

- **Wrap each sub-agent as a tool. That is the entire mechanism.** Nothing more exotic
- The tool's **name and description** are what the supervisor reads to choose
- The supervisor wrote both requests itself, and got back one message from each subagent. The free slots and the event id stayed inside
- **An agent calls only the tools in its own list,** so the supervisor cannot call `send_email` itself
- **A subagent with MCP tools needs an async wrapper:** `async def`, and `await agent.ainvoke(...)` inside. Those tools work only with async calls ([Chapter 12](12-mcp-in-langchain.md), 12.4), and with a plain `def` the run ended in a `NotImplementedError` (checked)

Wrappers differ only in the agent, the name and the description, so a small function can build them. The examples below use it:

```python
def as_tool(agent, name, description):
    """Wrap an agent as a tool that returns the agent's last message."""

    @tool(name, description=description)
    def call_agent(request: str) -> str:
        result = agent.invoke({"messages": [("user", request)]})
        return result["messages"][-1].text

    return call_agent
```

### The three layers (the personal assistant project)

| Layer | Holds | Job |
|---|---|---|
| Bottom | `create_calendar_event`, `send_email`, `get_available_time_slots` | Rigid, exact-format API tools |
| Middle | `calendar_agent`, `email_agent` | Turn natural language into structured calls, and back |
| Top | `supervisor` | Route to high-level capabilities, combine results |

- The supervisor sees `schedule_event` and `manage_email`, **never** the low-level API tools
- A new domain (restaurant booking, say) means a **new specialist and a new wrapper tool**. The existing specialists do not change

### What it costs

```python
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

- The request above took **7 model calls:** 2 by the supervisor, 3 by the calendar agent, 2 by the email agent
- **The supervisor's messages show only its own tokens.** Adding them up misses most of the bill. `get_usage_metadata_callback()` around the run counts every agent in it, per model ([Chapter 3](03-models-messages-and-parameters.md), 3.4)
- The list per model also shows whether each agent really uses the model you meant for it
- How the patterns compare in calls and tokens: [Chapter 14](14-handoffs-skills-router-and-custom-workflows.md), 14.7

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

- The user's id arrived, although the wrapper never passes it on. The `language` key arrived only when it was put in the input
- **The subagent must declare the key too** (`state_schema=ChatState`). Without that it is dropped, and there is no error ([Chapter 10](10-shell-tools-and-custom-middleware.md), 10.11)
- Because callbacks are passed on, the token counter above and a LangSmith trace ([Chapter 15](15-testing-agents-and-tracing.md), 15.5) see the whole tree

### What the subagent receives: isolated or forked

| Mode | Subagent receives | Best for | Trade-off |
|---|---|---|---|
| **Isolated** (default) | Only the task description | Focused work needing little prior context | Re-derives what the parent already knows |
| **Forked** | The parent's message history plus the new task | Continuing something the parent started | Bigger prompt, less isolation |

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

- **Only the fork can know what "same time" means.** The other two would have to ask, or guess
- **Drop the last message when you fork** (`chat[:-1]`). It is the supervisor's own tool call. It has no result yet, and most providers refuse such a chat ([Chapter 6](06-agents-and-memory.md), 6.9)
- **Take the newest user message, not the first.** The docs' example takes the first one, which is wrong from the second question on (checked)
- Often you need neither: ask for complete requests in the supervisor's prompt, such as "always give exact dates, times and names"
- **Deep Agents** has both modes built in (`mode: "isolated"` or `"fork"`, in beta) and drops that last message for you (docs)

### What the supervisor gets back

1. **Prompt the sub-agent** to put everything the supervisor needs in its **final message**. Simplest, usually enough (13.5)
2. **Return typed data.** Give the subagent a `response_format` ([Chapter 4](04-structured-output.md)), and let the wrapper return it as JSON:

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
tool  {"event_id":"evt_3","start":"2026-09-15T14:00","guest":"Asha"}
ai    Booked: 15 September at 14:00 with Asha (evt_3).
```

- The supervisor gets every field, every time. With plain text, it depends on what the subagent chose to repeat
- **To save something in the state too** (a score, a list of ids), return a `Command` with the new key and a `ToolMessage` ([Chapter 5](05-tools.md), 5.11). Declare the key in the **supervisor's** `state_schema`
- **Two subagents that save the same key in one turn crash the run,** unless the key has a reducer (5.11)
- **When the subagent's answer can go to the user as it is,** `return_direct=True` on the wrapper saves the supervisor's last model call (5.10)

### Tool per agent, or one dispatch tool

| | Tool per agent | Single dispatch tool |
|---|---|---|
| Best for | A few sub-agents you tune one by one | Many agents, or teams publishing independently |
| Trade-off | More setup, most control | Simpler, less per-agent customisation |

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

- **The wrong name `mail` came back as an error message** that lists the right ones, and the model corrected itself. With a plain `str` it was a `KeyError` that ended the run (checked)
- The description is built from `AGENTS`. A new agent needs one new line there, and no change in the supervisor
- When the sub-agent has the **same abilities** as the main agent, the point of calling it is **context isolation**: it works in its own window and returns a concise summary

**How the supervisor learns which agents exist:**

| Method | Best for | Trade-off |
|---|---|---|
| **List them in the system prompt**, or in the tool's description | Fewer than about 10, rarely changing | Needs a prompt edit when agents change |
| **A `Literal` or `Enum`** on the tool argument | Fewer than about 10, rarely changing | Type-safe, needs a code change |
| **A discovery tool** (`list_agents(query)`) | More than about 10, or a changing registry | Flexible, adds complexity |

- Under about 10 static agents, the simplest option wins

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

- The supervisor asked for all four **in one reply**, so they ran at the same time. The turn takes as long as the slowest one, not the sum
- To get this, make the subagents **independent** (no subagent needs another's output) and say so in the supervisor prompt: "Call independent research tools together in one step"
- Dependent steps (book hotel *after* choosing flight) stay sequential by design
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

- **A limit on the supervisor does not reach the subagent.** Each agent counts its own steps, and the subagent's own limit is 9,999 ([Chapter 1](01-introduction-to-langchain.md), 1.7)
- So give **every** subagent a limit. `ModelCallLimitMiddleware` ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.1) ends it with a message that the supervisor can read
- A `recursion_limit` in the inner `invoke` stops it as well, but with an error. That ends the whole run, unless the supervisor handles errors as above (checked)

### Human approval inside nested subagents

- Add `HumanInTheLoopMiddleware` to the **specialists** for sensitive tools (create an event, send an email), and give only the **top-level supervisor** a checkpointer
- A **checkpointer is required** on the top-level agent so a paused run can resume. Without it the run still pauses, but the answer raises a `RuntimeError` (checked)
- Pauses, answers and `per_call` are explained in [Chapter 11](11-runtime-and-human-in-the-loop.md), 11.11. Here is what changes with subagents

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
- An approval on the wrapper (`schedule_event`) is possible too. But there the person sees only the request in words, before the exact date is worked out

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

- Sub-agents run **inside tool functions**, so LangGraph cannot look into them, not even with `subgraphs=True`
- To see a subagent's own messages while it waits, use the agent as a **node** in a custom graph ([Chapter 14](14-handoffs-skills-router-and-custom-workflows.md), 14.6). There `subgraphs=True` shows them (checked)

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

By default a sub-agent starts **fresh on each call**. Its `checkpointer=` changes that:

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

- With `True`, the second question makes sense to the tutor: it still knows the first one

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
- `own_memory` is the docs' fix. A named node gives each one its own place. Use it as soon as **more than one** subagent has `checkpointer=True`
- It passes on only the messages. For other state keys, use the agent's own state class instead of `MessagesState` (checked)
- **One call per turn.** When the supervisor called the same tutor twice in one turn, one of the two questions was lost in 119 of 120 test chats, and `own_memory` does not help. Two ways out:
  - `ToolCallLimitMiddleware(tool_name="ask_maths", run_limit=1)` on the supervisor ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.2)
  - or one tool call per turn, with `parallel_tool_calls` ([Chapter 10](10-shell-tools-and-custom-middleware.md), 10.10)

### Sync and async

| | Sync (default) | Async |
|---|---|---|
| Behaviour | The main agent waits for the sub-agent | The main agent carries on while the sub-agent runs in the background |
| Best for | The next step needs the result, or failure should block | Independent work the user should not wait for |
| Cost | Simple, but blocks | Needs a job system |

- **This "async" is not Python `async` and `await`.** It means a background job
- **Three-tool pattern:** `start_job` (returns a job id), `check_status` and `get_result`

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

- Same rule when an agent is a **node** in a parent `StateGraph`: without `subgraphs=True` the parent's `messages` stream got one finished `AIMessage`, with it the token chunks (checked)
- A subagent wrapped with `own_memory` streams under the **supervisor's** name. Its real name is in `part["ns"]` (checked)
- Old code that uses `stream.subagents`: [Chapter 6](06-agents-and-memory.md), 6.14

### Old code: `langgraph-supervisor`

- You will meet this package in older projects. The docs say it is no longer actively maintained, and point to the pattern of this chapter:

| `langgraph-supervisor` | Now |
|---|---|
| `create_supervisor([agent_1, agent_2], ...)` | `create_agent` with one wrapper tool for each agent |
| `output_mode="last_message"` or `"full_history"` | what your wrapper returns |
| `create_handoff_tool(...)` | your own `@tool` that calls `subagent.invoke(...)` |
| a supervisor of supervisors | a subagent that has other subagents as tools |

## 13.7 Questions from the class

- **Can agents be defined in `agents.md` or `skills.md`?** Some tools support that for **defining** agents. At run time they work the same way
- **Which model should each request use, to save cost?** There is no single right rule. Decide in a hook before each model call ([Chapter 10](10-shell-tools-and-custom-middleware.md), 10.5)
- **Interviews: definitions or depth?** Depth. Basic definitions are unlikely. Topics such as middleware are less commonly known, so explain them properly

## 13.8 Interview corner

**What interviewers listen for:** you can explain **context isolation**, you start with a single agent, and you know a subagent is just a tool that wraps another agent.

### 🟢 Basic

<details class="qa"><summary>1. Why use more than one agent?</summary>

- Context management, distributed ownership and parallelism. A single agent with dozens of tools picks badly and carries too much context
- *Stronger answer:* start with one agent and split only when a real limit appears

</details>

<details class="qa"><summary>2. What is context isolation?</summary>

- A sub-agent does the heavy reading in its own window and returns a short summary, so the parent's context stays small for every later call
- *Stronger answer:* the job itself costs the same. The saving is in every message after it: 35,000 tokens against 188 for a "Thanks!" in my test (13.2)

</details>

<details class="qa"><summary>3. Router or hierarchical?</summary>

- A router hands the request off and is done. An orchestrator gets the sub-agent's result back and uses it
- Example, "hi": a supervisor just answers it. A router still classifies it and sends it to a specialist, or stops with no answer if nothing matches ([Chapter 14](14-handoffs-skills-router-and-custom-workflows.md), 14.5)
- *Stronger answer:* a LangChain router is usually a classification step, not a full agent, and has no multi-turn state

</details>

### 🟡 Intermediate

<details class="qa"><summary>4. How do you build a subagent in LangChain?</summary>

- Wrap an agent in a tool whose body calls `agent.invoke` and returns the final message
- *Stronger answer:* the supervisor sees only that message, so tell the sub-agent to repeat its results in it, or return typed data with `response_format`

</details>

<details class="qa"><summary>5. How does a supervisor know which sub-agents exist?</summary>

- Tool descriptions, a prompt list, a `Literal` or `Enum`, or a discovery tool for large registries
- *Stronger answer:* routing quality equals description quality. Test it with real example requests

</details>

<details class="qa"><summary>6. What does a forked subagent see that an isolated one does not?</summary>

- The parent's message history. It gets more context at the price of a larger prompt and less isolation
- *Stronger answer:* drop the parent's pending tool-call message before forking

</details>

### 🔴 Senior

<details class="qa"><summary>7. How do you approve a risky action inside a subagent?</summary>

- Put human-in-the-loop middleware on the specialist, and a checkpointer only on the top-level agent. The pause reaches the top with the exact action in it. Answer each one by its id
- *Stronger answer:* after each answer the wrapper tool runs again from its first line, so it must do nothing before the inner call that may happen only once

</details>

<details class="qa"><summary>8. Sync or async subagents?</summary>

- Sync when the next step needs the result. Async, with a job system and start, status and result tools, when the user should not wait
- *Stronger answer:* a background job inherits nothing. Pass the user's context to it, and store who owns the job

</details>

<details class="qa"><summary>9. When is a multi-agent system the wrong choice?</summary>

- When one agent with good tools fits in context, when steps are fixed (use a workflow), or when latency matters more than quality
- *Stronger answer:* multi-agent multiplies calls and failure points; prove the gain with an eval before adding agents

</details>

<details class="qa"><summary>10. LangChain or CrewAI for a production multi-agent system?</summary>

- CrewAI: role-based agents in a crew; tasks run in sequence or under a manager agent. Quick to stand up, and Flows add explicit, event-driven control
- LangChain and LangGraph: explicit graphs and state, middleware on every model call, checkpointers and human-in-the-loop built in
- Production needs the same things in either: tracing, cost caps, approval gates, durable state
- *Stronger answer:* choose by how much control and visibility the use case needs, and back it with a trace and a cost-per-request number, not a framework preference

</details>

<details class="qa"><summary>11. The supervisor has a step limit. How could one request still cause thousands of model calls?</summary>

- Each agent counts only its own steps. A subagent without a limit of its own may take 9,999
- Put `ModelCallLimitMiddleware` on every subagent. It ends with a message, so the supervisor can still answer the user
- *Stronger answer:* the supervisor's messages don't show this cost. `get_usage_metadata_callback()` around the run does, and an alert on it finds such loops

</details>

<details class="qa"><summary>12. Two subagents should remember earlier calls. What can go wrong?</summary>

- With `checkpointer=True` on both, they share one memory, and one sees the other's chat. A named node around each keeps them apart
- Two calls of the same subagent in one turn lose the memory of one. Allow one call per turn
- *Stronger answer:* first ask whether they need a memory at all. The supervisor has the whole chat and can pass on what matters

</details>

> [!TIP]
> **🧩 Design question to practise:** *"A research assistant searches the web, reads PDFs and writes a report."* Decide single agent vs supervisor with subagents, what each subagent receives and returns, and how you cap cost.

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

- One agent with many tools picks badly and drags context. **Context isolation** keeps the parent small: a sub-agent reads, the parent sees a summary
- The job costs the same either way. The saving comes with every later message
- Shapes: chain, parallel, router, feedback loop, hierarchical, planner and executor. A router does not get results back. A hierarchy does
- LangChain's five patterns: **subagents, handoffs, skills, router, custom workflow**. They combine
- **Subagent = an agent wrapped in a tool.** Return only the final message. Prompt specialists to restate their results
- The signed-in user's `context` and the store reach a subagent by themselves. The chat's messages and other state keys do not
- Isolated or forked input. A forked history needs its pending tool call removed
- Every subagent needs its own limit. The supervisor needs `ToolErrorMiddleware`, or one failure ends the run
- Nested human-in-the-loop: middleware on specialists, a checkpointer on the top-level agent, one answer for each id. The wrapper then starts again from its first line
- A subagent that remembers needs `checkpointer=True`, a place of its own, and one call per turn

## Practice

1. Build a calendar sub-agent and an email sub-agent. Test each specialist on its own, then add a supervisor
2. Give the same reading job to one agent and to a subagent. Compare the tokens of the next message
3. Fork a sub-agent's input from `runtime.state["messages"]`. Print what it receives and remove the pending tool call
4. Build a dispatch tool `task(agent_name, description)` with a `Literal`, then with a discovery tool
5. Let one of two subagents fail. Run it with and without `ToolErrorMiddleware`
6. Give a subagent a tool that never succeeds, and stop it with a limit of its own
7. Add human-in-the-loop to the specialists. Send a request that calls both and approve one, edit the other
8. Give two subagents `checkpointer=True`. Show that they share a memory, then fix it
9. List one task from your work for each shape in 13.3 and mark which needs results returned to the top
10. Rewrite the names and descriptions of two overlapping agents so a model can tell them apart

## How this chapter was checked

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
  - Used for the 13.3 prompt tip, the 13.6 demo bullets, class questions and Q3's example
- Live-Class-2026, `Weekend 14 - Oct 3 & Oct 4/Multi Agents in Langchain/`: `README.md`, `00_Multi_Agent_Overview.ipynb`, `01_Subagents_Personal_Assistant.ipynb`, `LangChain_MultiAgent_Patterns_VSCode.ipynb` and `test.py`
- LangChain docs, all read 2026-12-24:
  - [Multi-agent overview](https://docs.langchain.com/oss/python/langchain/multi-agent) (13.1, and the four diagrams in 13.4)
  - [Subagents](https://docs.langchain.com/oss/python/langchain/multi-agent/subagents) and the tutorial [Build a personal assistant with subagents](https://docs.langchain.com/oss/python/langchain/multi-agent/subagents-personal-assistant) (13.5 and 13.6)
  - [Use subgraphs](https://docs.langchain.com/oss/python/langgraph/use-subgraphs), section "Subgraph persistence" (a subagent that remembers)
  - [Streaming](https://docs.langchain.com/oss/python/langchain/streaming), section "Streaming from sub-agents"
  - [Migrate from langgraph-supervisor](https://docs.langchain.com/oss/python/migrate/langgraph-supervisor)
  - Deep Agents: [Subagents](https://docs.langchain.com/oss/python/deepagents/subagents) (fork mode) and [Async subagents](https://docs.langchain.com/oss/python/deepagents/async-subagents)
- CrewAI README ([crewAIInc/crewAI](https://github.com/crewAIInc/crewAI), sections Understanding Flows and Crews, the project scaffold, Running Your Crew and the FAQ), read 2026-11-15, for the CrewAI view in 13.4 and Q10

Previous: [Chapter 12, MCP in LangChain](12-mcp-in-langchain.md) · Next: [Chapter 14, Handoffs, skills, router and custom workflows](14-handoffs-skills-router-and-custom-workflows.md)
