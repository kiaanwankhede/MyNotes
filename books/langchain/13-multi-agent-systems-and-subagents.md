# Chapter 13: Multi-agent systems and subagents

**Running example:** an assistant for a sales team. It looks things up in contracts, books meetings and writes emails to customers.

> [!NOTE]
> **How to read this chapter**
> - **Read 13.1 to 13.5.** 13.1 is the most important one: most projects need only one agent
> - **13.6 is only a list,** for the day you need something special
> - **Each section starts with 🎤 what to say** when someone asks you about it
> - **In the output boxes,** a stand-in with scripted answers plays the model. The agents, tools, limits and errors are real

## 13.1 Do I need more than one agent?

> [!IMPORTANT]
> **🎤 "When do you need more than one agent?"**
>
> *"Not at the start. I begin with one agent. I split it for three reasons: heavy reading fills up its chat, separate jobs can run at the same time, or it has so many tools that it picks the wrong one. Every extra agent costs more model calls and is one more thing that can fail, so I need a reason."*

**Picture this.** In a small shop, one person does everything: sells, counts the money, answers the phone. That works. When the shop grows, this person starts to forget things. Only then do you hire a cashier.

**What companies report:**

- Anthropic saw teams spend months on several agents. Then **one agent with a better prompt** gave the same results. In its own tests, several agents used **3 to 10 times more tokens** for the same task
- In a study of agents that companies really use, 16 of 20 follow **steps that a developer has fixed**. The agent doesn't plan everything by itself

So look at your problem first:

| Your problem | Try this first |
|---|---|
| The agent picks the wrong tool | Show it only the tools it needs now ([Chapter 7](07-middleware.md), 7.4) |
| The steps are always the same | Fixed steps in plain code ([Chapter 14](14-handoffs-skills-router-and-custom-workflows.md), 14.2) |
| Long documents fill up the chat | **A subagent that reads them** (13.2) |
| Separate jobs, one after the other, are too slow | **Subagents at the same time** (13.3) |
| Two teams want to own and change their own part | **One subagent for each team** (13.3) |

**The class example.** "Reply to Sarah and confirm Thursday at 2 p.m." An agent with fifteen tools answers "sounds good", **without looking into the calendar**. It had the right tool, but got lost among the others.

## 13.2 Long documents make every message expensive

> [!IMPORTANT]
> **🎤 "What is context isolation?"**
>
> *"A subagent does the heavy reading in its own chat and gives back only a short answer. The main agent never sees the long documents. So its chat stays small, and every later message stays cheap. The opposite is context bloat: old text fills the chat, and I pay for it again with every call."*

**The problem.** A salesperson asks when two customers have to pay. The answer is one line, but it stands in two long contracts.

**Picture this.** You need one fact from ten thick files. You can carry all ten to your desk and leave them there. Or you ask an assistant: "Look it up and tell me." Your desk stays free.

**One agent does it all:**

```python
from langchain.agents import create_agent
from langchain.tools import tool

rest = "Many other rules. " * 2000           # a long contract
CONTRACTS = {"Acme": "Payment within 30 days. " + rest,
             "Bolt": "Payment within 60 days. " + rest}

@tool
def read_contract(customer: str) -> str:
    """Read the whole contract of one customer."""
    return CONTRACTS[customer]

alone = create_agent("openai:gpt-6.1-sol", tools=[read_contract])
```

**Now with a subagent.** The reader is a normal agent with a **cheap model**. We put it into a tool, and the main agent gets this tool:

```python
reader = create_agent(
    "openai:gpt-5-nano", tools=[read_contract], name="reader",
    system_prompt="Answer in one line, with names and numbers.")

@tool
def ask_reader(question: str) -> str:
    """Look something up in contracts. Name the customers."""
    ask = {"messages": [("user", question)]}
    result = reader.invoke(ask)
    return result["messages"][-1].text     # only the last one

boss = create_agent("openai:gpt-6.1-sol", tools=[ask_reader])
```

**What does each one cost?** We count the tokens that every model reads. Then the user only says "Thanks!":

```python
from langchain_core.callbacks import get_usage_metadata_callback

def run(agent, messages):
    with get_usage_metadata_callback() as used:
        chat = agent.invoke({"messages": messages})["messages"]
    tokens = {model: count["input_tokens"]
              for model, count in used.usage_metadata.items()}
    return chat, tokens

for name, agent in (("ALONE", alone), ("WITH READER", boss)):
    question = ("user", "When do Acme and Bolt have to pay?")
    chat, tokens = run(agent, [question])
    print(name, "|", chat[-1].text)
    print("  question:", tokens)
    chat, tokens = run(agent, [*chat, ("user", "Thanks!")])
    print("  Thanks!: ", tokens)
```

```output
ALONE | Acme within 30 days, Bolt within 60 days.
  question: {'gpt-6.1-sol': 18105}
  Thanks!:  {'gpt-6.1-sol': 18114}
WITH READER | Acme within 30 days, Bolt within 60 days.
  question: {'gpt-6.1-sol': 79, 'gpt-5-nano': 18138}
  Thanks!:  {'gpt-6.1-sol': 88}
```

**What happened?**

1. **The reading costs the same.** Somebody has to read the contracts. But now the **cheap** model does it
2. **"Thanks!" is the big difference.** Without the reader, both contracts are still in the chat, and they are sent again for one polite word

**The class saw the same** with Claude Code: the agent that read a whole codebase itself grew to about 178K tokens. With a subagent it stayed at 10K to 11K.

> [!WARNING]
> **It isn't always cheaper.** For short texts, or for one question and one answer, a subagent only adds calls. It pays off when the text is long, you need little of it, and the chat goes on.

## 13.3 One assistant, several specialists

> [!IMPORTANT]
> **🎤 "How do you build a system with several agents in LangChain?"**
>
> *"I start with the specialists. Each one is a normal agent with a few tools and one clear job, and I test each one alone. Then I put each of them into a tool. The main agent, called the supervisor, sees them as normal tools and decides which one to call. A specialist doesn't see the chat, so the supervisor has to give it a complete request."*

**The problem.** The calendar belongs to one team, and the emails to another one. Each team wants its own instructions, tools and tests.

**Picture this.** You tell your assistant: "Set up a meeting and tell the customer." The assistant calls the calendar office and the mail office. You never talk to them. Each office knows only what your assistant told it on the phone.

```mermaid
flowchart TD
    U([User]) <--> S[Supervisor]
    S <--> C["Calendar agent<br/>its own tools and chat"]
    S <--> E["Email agent<br/>its own tools and chat"]
```

**Down** goes a full request. **Up** comes only the last message.

**Step 1. Build one specialist, and test it alone:**

```python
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

ask = {"messages": [("user", "Demo for Acme, Tuesday 2 pm")]}
show(calendar_agent.invoke(ask)["messages"])
```

```output
human | Demo for Acme, Tuesday 2 pm
ai -> create_event {'title': 'Demo for Acme', 'start': '2026-09-15T14:00'}
tool | Created: Demo for Acme, 2026-09-15T14:00
ai | Booked: Demo for Acme, Tuesday 15 September, 14:00.
```

The date in this prompt is fixed, so that the example always works. In a real app, set it at each call ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.3).

**Step 2. The second specialist** is built in the same way:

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

**Step 3. Put each one into a tool, and give both to the supervisor:**

```python
@tool
def schedule_event(request: str) -> str:
    """Create calendar events. Give the full request."""
    ask = {"messages": [("user", request)]}
    return calendar_agent.invoke(ask)["messages"][-1].text

@tool
def manage_email(request: str) -> str:
    """Write and send emails. Give the full request."""
    ask = {"messages": [("user", request)]}
    return email_agent.invoke(ask)["messages"][-1].text

supervisor = create_agent(
    "openai:gpt-6.1-sol", tools=[schedule_event, manage_email],
    system_prompt="You help a sales team. Always give exact "
                  "dates, names and addresses to your tools.",
    name="supervisor")

ask = {"messages": [("user", "Demo for Acme next Tuesday, 2 pm. "
                             "Tell ana@acme.com by email")]}
show(supervisor.invoke(ask)["messages"])
```

```output
human | Demo for Acme next Tuesday, 2 pm. Tell ana@acme.com by email
ai -> schedule_event {'request': 'Demo for Acme next Tuesday, 2 pm'}
ai -> manage_email {'request': 'Tell ana@acme.com: demo next Tuesday, 2 pm'}
tool | Booked: Demo for Acme, Tuesday 15 September, 14:00.
tool | Sent to ana@acme.com: Demo on Tuesday, 2 pm.
ai | The demo is on Tuesday at 14:00, and ana@acme.com knows about it.
```

**What happened?**

1. The supervisor split the sentence into two requests, **in its own words**
2. Both calls stood in one reply, so the two specialists worked **at the same time**. That is only right when no job needs the result of the other
3. Two short messages came back, and the supervisor made one answer out of them

**What does a specialist know?**

| | Does it get this? |
|---|---|
| The request that the supervisor wrote | **Yes.** Normally this is all it reads |
| Who is signed in (`context`), and the store | **Yes**, by itself |
| The chat with the user | **No** |
| Its own earlier calls | **No.** It starts fresh every time |

> [!WARNING]
> **The two most common mistakes**
> - **The specialist only says "Done".** The supervisor sees nothing but this last message. So its prompt says: repeat the facts
> - **The request says "same time as yesterday".** The specialist has never seen yesterday. So the supervisor's prompt says: always give exact dates and names

**How does the supervisor choose?** From each tool's name and description, as always. If two descriptions sound alike, it mixes them up. So test the choice with real requests ([Chapter 15](15-testing-agents-and-tracing.md)).

## 13.4 One specialist fails, or never stops

> [!IMPORTANT]
> **🎤 "What goes wrong with several agents in production?"**
>
> *"Two things first. One specialist fails, and the whole run ends, although the other one has already booked something. So I put `ToolErrorMiddleware` on the supervisor. And a specialist searches forever, because the supervisor's limit doesn't count its steps. So every specialist gets its own limit."*

**Problem 1. The mail server is down, but the meeting is already booked.** Without help, the run ends with an error, and nobody tells the user about the meeting. One middleware on the **supervisor** changes that:

```python
from langchain.agents.middleware import ToolErrorMiddleware

@tool("manage_email")
def broken_email(request: str) -> str:
    """Write and send emails. Give the full request."""
    raise ConnectionError("mail server is down")

def say_it_failed(error, request):
    return f"{request.tool_call['name']} failed. Tell the user."

catch = ToolErrorMiddleware(on_error=say_it_failed)
for middleware in ([], [catch]):
    agent = create_agent("openai:gpt-6.1-sol",
                         tools=[schedule_event, broken_email],
                         middleware=middleware)
    try:
        print(agent.invoke(ask)["messages"][-1].text)
    except ConnectionError as error:
        print("the run stopped:", error)
```

```output
the run stopped: mail server is down
The demo is booked, but I could not send the email to Ana.
```

**Problem 2. The web search finds nothing, and the model tries again and again.** Every specialist needs its own limit ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.1):

```python
from langchain.agents.middleware import ModelCallLimitMiddleware

@tool
def search_web(query: str) -> str:
    """Search the web."""
    return "Nothing found."

researcher = create_agent(
    "openai:gpt-5-nano", tools=[search_web], name="researcher",
    middleware=[ModelCallLimitMiddleware(run_limit=5)])

ask_boss = {"messages": [("user", "Who is the CEO of Bolt?")]}
messages = researcher.invoke(ask_boss)["messages"]
print(sum(m.type == "tool" for m in messages), "searches")
print(messages[-1].text)
```

```output
5 searches
Model call limits exceeded: run limit (5/5)
```

The last message goes to the supervisor, and it can tell the user that nothing was found.

> [!WARNING]
> - **A limit on the supervisor doesn't help here.** It counts only the supervisor's own calls. In a test with a limit of 10 steps on top, the specialist was still searching after 50 tries
> - **Try again inside the specialist,** on the one tool that fails ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.5). A retry around the whole specialist does all its work a second time, also an email that is already sent
> - **Count the cost of all agents** as in 13.2. The supervisor's messages show only its own tokens

## 13.5 A specialist must ask before it acts

> [!IMPORTANT]
> **🎤 "How do you approve a risky action inside a subagent?"**
>
> *"The approval goes on the specialist, because only there is the exact action known, for example the finished email. The checkpointer goes only on the supervisor. The pause travels up to my app, a person says yes, and the specialist goes on. One trap: the wrapper tool starts again from its first line."*

**The problem.** The assistant writes to real customers. A person wants to see each email before it goes out.

```python
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import Command

careful = create_agent(
    "openai:gpt-5-mini", tools=[send_email], name="email_agent",
    middleware=[HumanInTheLoopMiddleware(
        interrupt_on={"send_email": True},
        interrupt_mode="per_call")])

@tool("manage_email")
def careful_email(request: str) -> str:
    """Write and send emails. Give the full request."""
    print("the wrapper starts")
    ask = {"messages": [("user", request)]}
    return careful.invoke(ask)["messages"][-1].text

boss = create_agent("openai:gpt-6.1-sol",
                    tools=[schedule_event, careful_email],
                    checkpointer=InMemorySaver())    # only here
chat = {"configurable": {"thread_id": "1"}}
pause = boss.invoke(ask, chat, version="v2").interrupts[0]
print("waiting:", pause.value["name"], pause.value["args"])

yes = Command(resume={pause.id: {"type": "approve"}})
print(boss.invoke(yes, chat)["messages"][-1].text)
```

```output
the wrapper starts
waiting: send_email {'to': 'ana@acme.com', 'subject': 'Demo on Tuesday, 2 pm'}
the wrapper starts
The demo is on Tuesday at 14:00, and ana@acme.com knows about it.
```

**What happened?** The person saw the finished email, not only "write to Ana". After the yes, it went out. How to change or refuse it is the same as with one agent ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.4).

> [!WARNING]
> - **The wrapper starts twice.** You see it in the output. So before `invoke`, do nothing that may happen only once: no payment, no new row in a database
> - **No `try` with `except Exception` in the wrapper.** It also catches the pause, and nobody is ever asked. `ToolErrorMiddleware` (13.4) lets the pause through

## 13.6 Also exists

You don't have to learn these. Know that they are there, and look them up when you need one.

| You want to | Use | Good to know |
|---|---|---|
| Get exact fields back from a specialist, not a sentence | `response_format` on the specialist ([Chapter 4](04-structured-output.md), 4.3) | The wrapper returns `result["structured_response"].model_dump_json()` |
| Give the specialist the whole chat (**fork**) | `ToolRuntime` in the wrapper, then `runtime.state["messages"][:-1]` | Without `[:-1]` most providers refuse the chat. Often a complete request is enough |
| Have ten or more specialists | One tool with `agent_name: Literal["calendar", "email"]` | Take `Literal`, not `str`. A wrong name then becomes a message to the model, not a crash |
| Limit how many work at once | `invoke(ask, {"max_concurrency": 2})` | |
| Show in the chat who is working | `stream(..., stream_mode="messages", subgraphs=True)` | Without `subgraphs=True` the specialists are silent. The name is in `info["lc_agent_name"]` |
| Use MCP tools in a specialist | `async def` and `await agent.ainvoke(...)` ([Chapter 12](12-mcp-in-langchain.md), 12.1) | |
| Let a specialist remember its earlier calls | `checkpointer=True` on the specialist | Two of them share one memory, without an error. Ask first whether the supervisor can pass on what matters |
| Run a long job in the background | Three tools: start, status, result | Like a dry cleaner: you get a ticket and come back. Keep the jobs in a database. Deep Agents has it ready-made |
| Get subagents, planning and files ready-made | [Deep Agents, Chapter 2](../deep-agents/02-deep-agents-middleware.md) | |
| Understand old code with `create_supervisor` | The package `langgraph-supervisor` | No longer actively maintained (docs). Today: one wrapper tool for each agent |
| Connect agents from different companies | **A2A**, a protocol ([MCP, Chapter 1](../mcp/01-why-mcp.md), 1.8) | |

**Names of shapes** that you may hear in an interview:

| Shape | Everyday picture |
|---|---|
| **Hierarchical** (supervisor) | A manager gives out work, collects it and answers the customer. This chapter |
| **Router** | The reception desk: "Third floor, please". The result doesn't come back to it |
| **Chain** | An assembly line. Each step needs the one before |
| **Parallel** | Four people each read one chapter |
| **Feedback loop** | A writer and an editor |
| **Planner and executor** | An architect plans, builders build |

## 13.7 Questions from the class

| Question | Answer |
|---|---|
| Why not simply summarise the main chat? | If most of it is a long document, the summary is mostly about the document, and the conversation gets lost |
| Can agents be defined in `agents.md` or `skills.md`? | Some tools support that for **defining** agents. When they run, they work the same way |
| Which model should each request use, to save cost? | There is no single rule. A cheap one for reading is a good start (13.2). More in [Chapter 10](10-shell-tools-and-custom-middleware.md), 10.3 |
| LangChain or CrewAI? | In CrewAI, a **crew** is a team of agents with roles, and **Flows** give more control. The class prefers LangChain and LangGraph, because middleware sees and changes every model call |
| Interviews: definitions or depth? | Depth. Topics such as middleware are less known, so explain them properly |

## 13.8 Interview corner

**What interviewers listen for:** you start with one agent, you can explain **context isolation**, and you know that a subagent is just an agent inside a tool.

The 🎤 boxes above are your first answers. These questions go a step further.

### 🟢 Basic

<details class="qa"><summary>1. What does the supervisor see of a subagent's work?</summary>

- Only what the wrapper returns, normally the last message. Not the tool calls and not the documents
- *Stronger answer:* so the subagent's prompt says "repeat all facts in your last message". A lazy "Done" is useless for the supervisor

</details>

<details class="qa"><summary>2. Is a system with subagents cheaper?</summary>

- Not by itself. Somebody still has to do the work, and there are extra calls
- *Stronger answer:* it gets cheaper when a cheap model does the reading and the chat goes on, because the long documents don't stay in the main chat

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. How does a supervisor know which subagents exist?</summary>

- From the names and descriptions of its tools
- *Stronger answer:* the choice is only as good as the descriptions, so I test it with real example requests

</details>

<details class="qa"><summary>4. One of three subagents crashes. What does the user get?</summary>

- By default nothing: the error ends the whole run. With `ToolErrorMiddleware` on the supervisor, the other two results still count
- *Stronger answer:* what the others did is already done. So the answer must say what worked and what didn't, or the user books the meeting twice

</details>

<details class="qa"><summary>5. LangChain or CrewAI for a production system?</summary>

- CrewAI: agents with roles in a crew, quick to start, and Flows for more control. LangChain and LangGraph: explicit graphs and state, middleware on every model call, checkpointers and approvals built in
- *Stronger answer:* production needs the same things in both: tracing, cost limits, approvals, saved state. I choose by the control I need

</details>

### 🔴 Senior

<details class="qa"><summary>6. The supervisor has a step limit. How can one request still cause thousands of model calls?</summary>

- Each agent counts only its own steps. A subagent without its own limit can go on for thousands of steps
- *Stronger answer:* put `ModelCallLimitMiddleware` on every subagent, and count the cost with `get_usage_metadata_callback()`, because the supervisor's messages don't show it

</details>

<details class="qa"><summary>7. A manager approved an email inside a subagent, and the customer was charged twice. How can that happen?</summary>

- After the approval, the wrapper runs again from its first line. If the payment stands before the inner `invoke`, it runs twice
- *Stronger answer:* I move it into a tool of the specialist, after the approval. And the payment gets a fixed key, so that the payment system ignores the second one

</details>

<details class="qa"><summary>8. Your colleague plans five agents for a new support bot. What do you say?</summary>

- "Which problem does each one solve?" One agent with good tools is often enough. If the steps are fixed, a workflow is better
- *Stronger answer:* I build the version with one agent first and measure it. A second agent must beat it on the same questions, at a price that we accept

</details>

> [!TIP]
> **🧩 Design question to practise:** *"An assistant for lawyers searches 500 contracts, answers questions and writes to clients."* One agent, or a supervisor with subagents? What does each one receive and return? Which model does the reading, and where does a person say yes?

## Cheat sheet

```python
# a specialist with its own limit
reader = create_agent(
    small_model, tools=[read_contract], name="reader",
    system_prompt="Repeat all facts in your last message.",
    middleware=[ModelCallLimitMiddleware(run_limit=10)])

@tool                             # an agent inside a tool
def ask_reader(question: str) -> str:
    """Look something up in contracts. Name the customers."""
    ask = {"messages": [("user", question)]}
    return reader.invoke(ask)["messages"][-1].text

supervisor = create_agent(
    model, tools=[ask_reader], name="supervisor",
    middleware=[ToolErrorMiddleware(on_error=say_it_failed)],
    checkpointer=InMemorySaver())
```

## Recap

- **Start with one agent.** Fewer tools at a time, a better prompt and fixed steps solve most problems
- **Best reason for a subagent:** long texts. It reads them with a cheap model, and the main chat stays small
- **Subagent = an agent inside a tool.** It returns only its last message, so this message must repeat the facts
- **It doesn't see the chat.** The supervisor has to give it a complete request
- **Three rules:** a limit on every specialist, `ToolErrorMiddleware` on the supervisor, the approval on the specialist

## Practice

1. Say the answer of each 🎤 box aloud, without looking
2. Take a task from your work. Go through the table in 13.1. Does it need a second agent?
3. Build the contract reader. Ask three questions in one chat, with and without it, and compare the tokens
4. Let a specialist answer only "Done". What does the supervisor tell the user?
5. Let one of two specialists fail, with and without `ToolErrorMiddleware`
6. Add an approval to a specialist. Who sees the pause?

## How this chapter was checked

- All code was run on `langchain` 1.5.0 and 1.7.1 on 2026-12-30, with the same output on both. The model's answers are scripted, so whether a real model picks the right specialist was **not tested**
- **The tokens in 13.2** are counted by a rule of thumb: about four characters are one token. Your provider's numbers will differ a little
- **Also run:** a step limit only on the supervisor (13.4), an approval with `ToolErrorMiddleware` on top, `try` and `except` around an approval, the meeting isn't booked twice after a yes (13.5), four jobs at the same time, what a specialist inherits (13.3), and these rows of 13.6: exact fields, fork, `Literal`, `max_concurrency`, streaming, MCP-style async tools, a specialist that remembers
- **From an earlier check, not run again:** background jobs (13.6)
- **Not run:** a real model, CrewAI, Deep Agents, `langgraph-supervisor`, the class's token numbers
- **Rewritten on 2026-12-30 around real problems.** Old section → new section: 13.2 → 13.2 and 13.7 · 13.3 → 13.6 · 13.4 → [Chapter 14](14-handoffs-skills-router-and-custom-workflows.md), 14.1, and 13.7 · 13.5 → 13.3 · 13.6 → 13.3 to 13.6
- The stories, the contract example, the 🎤 answers and the interview questions are *added by Claude*

## Sources and further reading

- Live-Class-2026: class 23 (27 Sep, second half) and class 25 (4 Oct): the summary, the recording transcript, `00_Multi_Agent_Overview.ipynb`, `01_Subagents_Personal_Assistant.ipynb` and `LangChain_MultiAgent_Patterns_VSCode.ipynb`
- What companies report (13.1): Anthropic, [Building multi-agent systems: when and how to use them](https://www.claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them) (January 2026; it also sells models) · [Measuring Agents in Production](https://arxiv.org/html/2512.04123v3) (study with 20 case studies)
- LangChain docs: [Multi-agent overview](https://docs.langchain.com/oss/python/langchain/multi-agent), [Subagents](https://docs.langchain.com/oss/python/langchain/multi-agent/subagents), the tutorial [Build a personal assistant with subagents](https://docs.langchain.com/oss/python/langchain/multi-agent/subagents-personal-assistant), [Use subgraphs](https://docs.langchain.com/oss/python/langgraph/use-subgraphs), [Migrate from langgraph-supervisor](https://docs.langchain.com/oss/python/migrate/langgraph-supervisor)
- Deep Agents: [Async subagents](https://docs.langchain.com/oss/python/deepagents/async-subagents) · [CrewAI README](https://github.com/crewAIInc/crewAI)

Previous: [Chapter 12, MCP in LangChain](12-mcp-in-langchain.md) · Next: [Chapter 14, Handoffs, skills, router and custom workflows](14-handoffs-skills-router-and-custom-workflows.md)
