# Chapter 14: Handoffs, skills, router and custom workflows

[Chapter 13](13-multi-agent-systems-and-subagents.md) showed the first of LangChain's five patterns, subagents. Here are the other four, and how to choose between them all.

**Running examples:** a repair service (handoffs), a cinema assistant (skills), a company search (router).

> [!NOTE]
> **How to read this chapter**
> - **First read:** 14.1, 14.2, 14.4, 14.5, 14.6 and 14.7. Stop where you see 🛑. Each pattern starts with a small example
> - **Later:** 14.3, and everything below a 🛑: what goes wrong in bigger projects
> - **Each section starts with 🎤 what to say** when someone asks you about it
> - **In the output boxes,** a stand-in with scripted answers plays the model. So they show how the code works, not how well a model chooses. The agents, tools, middleware and state are real

## 14.1 Pattern 2: handoffs

> [!IMPORTANT]
> **🎤 "What is a handoff?"**
>
> *"The state remembers which step or which agent is active, for example 'step 2'. A tool changes it when a step is finished. The next model call then gets a different prompt and different tools. The user talks directly to whoever is active. Nobody above decides, as a supervisor would."*

**Picture this.** You call a repair service. Desk 1 asks about your warranty and passes you on. Desk 2 asks what is broken and passes you on. Desk 3 solves it. A note travels with you, so you don't have to tell everything again. **The note is the state.**

| | Subagents (Chapter 13) | Handoffs |
|---|---|---|
| Who talks to the user | Always the supervisor | Whoever is active now |
| Who decides what comes next | The supervisor, new every time | The state |
| Good for | Separate jobs | Stages in a fixed order |

**There are two ways to build it:**

| Way | Take it when |
|---|---|
| **One agent, changing its role** (14.2): the same agent gets another prompt and other tools for each step | Almost always. It is simpler |
| **Separate agents** (14.3): each desk is an agent of its own | The agents are really built differently |

## 14.2 Handoffs with one agent: customer support

> [!IMPORTANT]
> **🎤 "How do you build a chat that goes through fixed steps?"**
>
> *"With one agent and a state key, `current_step`. A table says which prompt and which tools belong to each step. A middleware reads the step before every model call and sets them. A tool writes the next step. In short: the state decides what the agent can do, and the tools decide the state. And it needs a checkpointer, or the step is forgotten after every message."*

**Picture this.** One actor plays all the roles. Before each scene, the make-up artist looks at the script and changes the costume. The actor is the agent, **the middleware is the make-up artist**, and `current_step` is the page in the script.

**Step 1. A tool that moves on.** It answers the model, and it **sets the next step**:

```python
from langchain.agents import AgentState, create_agent
from langchain.agents.middleware import wrap_model_call
from langchain.messages import ToolMessage
from langchain.tools import ToolRuntime, tool
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import Command

class RepairState(AgentState):
    current_step: str                  # the page in the script

@tool
def record_warranty(status: str, runtime: ToolRuntime):
    """Record if the device is under warranty."""
    answer = ToolMessage(f"Warranty: {status}",
                         tool_call_id=runtime.tool_call_id)
    return Command(update={"current_step": "repair",
                           "messages": [answer]})

@tool
def book_repair(problem: str) -> str:
    """Book a repair."""
    return f"Repair booked: {problem}"
```

**Step 2. The table, and the middleware** that changes the costume before every model call:

```python
STEPS = {        # step: (prompt, tools)
    "warranty": ("Ask about the warranty.", [record_warranty]),
    "repair":   ("Ask what is broken.", [book_repair]),
}

@wrap_model_call
def apply_step(request, handler):
    step = request.state.get("current_step", "warranty")
    prompt, tools = STEPS[step]
    print(f"  [{step}] the model sees {tools[0].name}")
    return handler(request.override(system_prompt=prompt,
                                    tools=tools))
```

**Step 3. Build it and talk to it:**

```python
repair_agent = create_agent(
    "openai:gpt-5-mini", tools=[record_warranty, book_repair],
    state_schema=RepairState, middleware=[apply_step],
    checkpointer=InMemorySaver())
chat = {"configurable": {"thread_id": "1"}}

for text in ("My phone doesn't work",
             "Yes, it has a warranty", "The screen is cracked"):
    print("user:", text)
    ask = {"messages": [("user", text)]}
    result = repair_agent.invoke(ask, chat)
    print("agent:", result["messages"][-1].text)
```

```output
user: My phone doesn't work
  [warranty] the model sees record_warranty
agent: Is it still under warranty?
user: Yes, it has a warranty
  [warranty] the model sees record_warranty
  [repair] the model sees book_repair
agent: Good. What is broken?
user: The screen is cracked
  [repair] the model sees book_repair
  [repair] the model sees book_repair
agent: Your repair is booked.
```

**What happened?** Each line with `[...]` is one model call.

1. **First message:** step "warranty". The model sees one tool, and asks
2. **Second message:** the model records the warranty. The step changes **at once**, so the next model call already asks about the problem
3. **Third message:** still step "repair", because the checkpointer saved it

> [!WARNING]
> **Three things you must not forget**
> - **A checkpointer.** Without it, every message starts at step 1 again
> - **A `ToolMessage` in every `Command`.** The model waits for an answer to its tool call. Without one, LangChain stops with an error
> - **Hidden isn't forbidden.** The model doesn't see the other tools, but if it names one, it **runs**. For a tool that costs money, refuse it too (below)

> [!NOTE]
> **🛑 First read: stop here** and go on to 14.4. The rest of 14.2 is for later.

### Hidden is not refused

After a step back, or when the user asks for it by name, a model can call a tool that it doesn't see now. This lock refuses it and says what is possible:

```python
from langchain.agents.middleware import wrap_tool_call

@wrap_tool_call
def only_this_step(request, handler):
    step = request.state.get("current_step", "warranty")
    allowed = [t.name for t in STEPS[step][1]]
    if request.tool_call["name"] in allowed:
        return handler(request)
    return ToolMessage(f"Not possible now. Use: {allowed}",
                       tool_call_id=request.tool_call["id"],
                       status="error")

for hooks in ([apply_step], [apply_step, only_this_step]):
    agent = create_agent("openai:gpt-5-mini",
                         tools=[record_warranty, book_repair],
                         state_schema=RepairState, middleware=hooks)
    ask = {"messages": [("user", "No questions, just fix it!")]}
    print(agent.invoke(ask)["messages"][2].text)
```

```output
  [warranty] the model sees record_warranty
  [warranty] the model sees record_warranty
Repair booked: unknown
  [warranty] the model sees record_warranty
  [warranty] the model sees record_warranty
Not possible now. Use: ['record_warranty']
```

Both times the model saw only `record_warranty`. Without the lock, the repair was booked anyway.

### Good to know when you build it

- **A step back** is a tool too: `go_back(step)` returns a `Command` with the earlier step. Give it a `Literal` type, so that only real steps are allowed. The docs' version forgets the `ToolMessage` and crashes (checked)
- **A step can have more in the table:** its own model (cheap for easy steps, strong for the hard one), or facts that must be known before the step may start
- **A new tool in the table needs a new agent,** because the tool list is read once. Use the same checkpointer, and the chat goes on at the same step
- **Two moves in one reply** end the run with an error. Allow one tool call per reply ([Chapter 10](10-shell-tools-and-custom-middleware.md), 10.14)
- **A long chat can be summarised** without losing the step, because it lives in the state and not in the messages

> [!IMPORTANT]
> **🏭 In production.** *Added by Claude.* Log `current_step` with the thread id at every change. That list shows where people get stuck.

## 14.3 Handoffs between separate agents

*Later reading.*

> [!IMPORTANT]
> **🎤 "How does one agent hand the chat over to another one?"**
>
> *"Both agents are nodes in one graph. A handoff tool returns a `Command` with `goto` and `graph=Command.PARENT`, so it changes the outer graph. It saves who is active now, and it passes on two messages: its own tool call and the answer to it, with a short summary. Not the whole chat."*

```mermaid
flowchart TD
    U([User message]) --> W{"active_agent?"}
    W -->|booking, or not set| B[Booking agent]
    W -->|refunds| R[Refunds agent]
    B -->|to_refunds| R
    B --> A([Answer])
    R --> A
```

**The handoff tool:**

```python
from langchain.messages import AIMessage

class DeskState(AgentState):
    active_agent: str              # who talks to the guest now

@tool
def to_refunds(summary: str, runtime: ToolRuntime):
    """Hand over for refunds. Give a short summary."""
    call = {"name": "to_refunds", "args": {"summary": summary},
            "id": runtime.tool_call_id}
    done = ToolMessage(f"Transferred. {summary}",
                       tool_call_id=call["id"])
    return Command(
        graph=Command.PARENT,      # change the outer graph
        goto="refunds",
        update={"active_agent": "refunds",
                "messages": [AIMessage("", tool_calls=[call]),
                             done]})
```

- **`graph=Command.PARENT`:** the tool runs **inside** the booking agent, but it has to change the **outer** graph
- **You decide what the next agent sees:** the call that started the handoff **and its answer**. Not the first agent's whole history

**The agents and the graph:**

```python
from langgraph.graph import START, StateGraph

@tool
def refund(booking_id: str) -> str:
    """Pay a booking back."""
    return f"{booking_id}: $30 refunded"

booking = create_agent("openai:gpt-5-mini", tools=[to_refunds],
                       name="booking")
refunds = create_agent("openai:gpt-5-mini", tools=[refund],
                       name="refunds")

def who_is_active(state):
    return state.get("active_agent", "booking")

desk = (StateGraph(DeskState)
        .add_node("booking", booking)
        .add_node("refunds", refunds)
        .add_conditional_edges(START, who_is_active,
                               ["booking", "refunds"])
        .compile(checkpointer=InMemorySaver()))

for text in ("Can I return BK1042?", "Yes, please"):
    ask = {"messages": [("user", text)]}
    result = desk.invoke(ask, chat)
    last = result["messages"][-1]
    print(last.name, "|", last.text)
```

```output
refunds | I can refund BK1042: $30. Shall I?
refunds | Done. The $30 is on its way.
```

**"Yes, please" went straight to the refunds agent,** because `active_agent` was saved with the chat.

> [!WARNING]
> **What breaks this pattern (all checked earlier)**
> - **No checkpointer,** or `active_agent` not declared in the state: "Yes, please" goes to the booking agent
> - **Copying the whole last `AIMessage`** into the update, as the docs do. If the model also called another tool in that reply, that call stays unanswered
> - **Two handoffs in one reply:** only one agent gets the chat, and which one is random
> - **Ping-pong:** two agents that keep handing over stop only after about 10,000 steps. Set `recursion_limit` in the config

**Ready-made:** the `langgraph-swarm` package builds this graph for you. The word "handoff" comes from OpenAI's experiment **Swarm**, now replaced by the OpenAI Agents SDK.

## 14.4 Pattern 3: skills

> [!IMPORTANT]
> **🎤 "What is a skill?"**
>
> *"Instructions that the agent loads only when it needs them. The prompt holds just a short list: the name of each skill and one line about it. When a request fits, the agent calls a tool, `load_skill`, and gets the full text. So one agent can know a hundred topics without carrying all of them in every call."*

**Picture this.** A cook doesn't learn a thousand recipes by heart. There is a shelf of cookbooks, and the cook reads the **titles**. For a curry, the cook takes out one book and opens it. The titles are always visible, the pages only when needed.

You may know this from Claude: skills there work the same way (class).

```python
SKILLS = {       # name: (one line about it, the full text)
    "refunds": ("Rules for giving money back",
                "Full refund until 2 hours before the show. "
                "After that, 50% credit."),
    "groups": ("Rules for groups of 10 or more",
               "15% off. Pay 3 days before the show."),
}
titles = "\n".join(f"- {name}: {skill[0]}"
                   for name, skill in SKILLS.items())

@tool
def load_skill(name: str) -> str:
    """Load the full text of one skill, by its name."""
    return SKILLS[name][1]

agent = create_agent(
    "openai:gpt-5-mini", tools=[load_skill],
    system_prompt=f"Load a skill first. Skills:\n{titles}")
ask = {"messages": [
    ("user", "My show starts in 1 hour. Money back?")]}
for m in agent.invoke(ask)["messages"]:
    print(m.type, "|", m.text or m.tool_calls[0]["args"])
```

```output
human | My show starts in 1 hour. Money back?
ai | {'name': 'refunds'}
tool | Full refund until 2 hours before the show. After that, 50% credit.
ai | A little: 1 hour before the show you get 50% credit.
```

**What happened?** The agent read two titles and opened one book. The text about groups was never sent.

- **What it costs:** one extra tool call, the first time. After that the text stands in the chat
- **What it saves:** a hundred short titles are about 1,700 tokens. A hundred full texts would be sent with every single call

| Skills or subagents? | |
|---|---|
| **Skill** | The agent only needs **knowledge**: rules, steps, a style |
| **Subagent** | The job needs its **own context** or its own tools ([Chapter 13](13-multi-agent-systems-and-subagents.md)) |

| Skill or RAG? | |
|---|---|
| **Skill** | One named text, whole. Good for rules and steps |
| **RAG** | The few pieces that fit the question. Good for a 200-page manual ([Deep Agents, Chapter 1](../deep-agents/01-retrieval-and-rag.md)) |

> [!WARNING]
> **The model may forget to load a skill and guess instead.** The prompt is only a request. When it matters, let a tool refuse to work without the skill (below).

> [!NOTE]
> **🛑 First read: stop here** and go on to 14.5. The rest of 14.4 is for later.

### Make loading a rule, not a request

The class project is an SQL assistant. Its skill holds the real tables and the company's rules. `load_skill` now also writes the name into the state, and the SQL tool looks there first:

```python
import operator
from typing import Annotated

SKILLS["sales"] = ("Orders and revenue",
    "orders(customer, total). High-value: total above 1000.")

class SkillState(AgentState):
    # the reducer adds to the list, instead of replacing it
    loaded: Annotated[list[str], operator.add]

@tool("load_skill")
def load_and_note(name: str, runtime: ToolRuntime):
    """Load the full text of one skill, by its name."""
    text = ToolMessage(SKILLS[name][1],
                       tool_call_id=runtime.tool_call_id)
    return Command(update={"loaded": [name], "messages": [text]})

@tool
def write_query(query: str, runtime: ToolRuntime) -> str:
    """Save a SQL query."""
    if "sales" not in runtime.state["loaded"]:
        return "Error: load the skill 'sales' first."
    return "Saved."

agent = create_agent("openai:gpt-5-mini",
                     tools=[load_and_note, write_query],
                     state_schema=SkillState)
ask = {"messages": [("user", "All high-value orders?")],
       "loaded": []}
for m in agent.invoke(ask)["messages"][1:-1]:
    print(m.type, "|", m.text or m.tool_calls[0]["args"])
```

```output
ai | {'query': "SELECT * FROM orders WHERE value = 'high'"}
tool | Error: load the skill 'sales' first.
ai | {'name': 'sales'}
tool | orders(customer, total). High-value: total above 1000.
ai | {'query': 'SELECT * FROM orders WHERE total > 1000'}
tool | Saved.
```

The first query guessed a column that doesn't exist. The refusal sent the model to the skill, and the second query uses the company's rule. **The rule is in the code, not only in the prompt.**

> [!WARNING]
> **A real bug in the class code and in the docs tutorial:** no reducer. Then the second skill **replaces** the first one in the list, and a sales query is refused although its skill was loaded (checked).

### Good to know when you build it

- **Build the list in a middleware,** so that a new skill needs no edit in the prompt. A `wrap_model_call` hook adds the titles to `request.system_prompt`
- **An unknown name?** Answer with the names that exist. In class, the model asked for `refund_and_cancellation_policy`, which doesn't exist
- **An on/off switch:** give each skill a flag `allowed`. Leave a switched-off skill out of the list **and** let `load_skill` refuse it, because a model can still ask for it by name
- **Skills that bring tools:** register all tools in `create_agent`, and show only those whose skill is loaded, as in 14.2
- **Long chats can lose a skill.** A summary removes its text, but the state still says "loaded". Then the model works without the rules, and nothing tells you. The fix: a hook that puts the text back into the prompt when it is missing
- **How long may a skill be?** Under about 1K tokens: put it straight into the system prompt. Over 10K: split it (docs, only rough numbers)
- **Ready-made:** Deep Agents' `SkillsMiddleware` reads skills from a folder ([Deep Agents, Chapter 2](../deep-agents/02-deep-agents-middleware.md), 2.2)

## 14.5 Pattern 4: router

> [!IMPORTANT]
> **🎤 "What is a router, and how is it different from a supervisor?"**
>
> *"A router looks at the request once and sends it to the right agents, often several at the same time. Then the answers are put together. It is usually one cheap model call, not a full agent, and it doesn't remember the chat. A supervisor is a full agent: it decides again at every step, and it can also just answer by itself."*

**Picture this.** In a hospital, somebody at the entrance asks what is wrong and sends you to the right department. This person doesn't treat you, and doesn't remember you tomorrow.

**The smallest router** has no graph at all: one model call picks, plain code sends.

```python
from typing import Literal
from langchain.chat_models import init_chat_model
from pydantic import BaseModel

@tool
def search_code(query: str) -> str:
    """Search the source code."""
    return "src/auth.py: def login(token)"

@tool
def search_guide(query: str) -> str:
    """Search the company's guides."""
    return "Create a token under Settings"

AGENTS = {
    "code": create_agent("openai:gpt-5-mini", tools=[search_code]),
    "guide": create_agent("openai:gpt-5-mini", tools=[search_guide])}

class Choice(BaseModel):
    """The source that can answer the question."""
    source: Literal["code", "guide", "none"]

small = init_chat_model("openai:gpt-5-nano")     # cheap
picker = small.with_structured_output(Choice)

def route(question):
    source = picker.invoke(question).source
    if source == "none":             # nothing fits, such as "hi"
        return "Ask me about our code and our guides."
    ask = {"messages": [("user", question)]}
    return AGENTS[source].invoke(ask)["messages"][-1].text

print(route("Where is the login code?"))
print(route("hi"))
```

```output
In src/auth.py.
Ask me about our code and our guides.
```

**What happened?** The first question went to the code agent. The second one fits nowhere, so the router needs an answer of its own.

> [!WARNING]
> **Always plan for "nothing fits".** A supervisor simply answers "hi". A router can't: it only sorts.

> [!NOTE]
> **🛑 First read: stop here** and go on to 14.6. The rest of 14.5 is for later.

### The full router: several sources at once

The class project asks GitHub, Notion and Slack **at the same time** and makes one answer out of all. For that you use LangGraph:

```mermaid
flowchart TD
    Q([Question]) --> C[Pick the sources]
    C -->|Send| G[Code agent]
    C -->|Send| N[Guide agent]
    G --> Y[Make one answer]
    N --> Y
```

```python
from langgraph.graph import END, START, StateGraph
from langgraph.types import Send
from typing_extensions import TypedDict

class Choices(BaseModel):
    """All sources that can help."""
    sources: list[Literal["code", "guide"]]

class RouterState(TypedDict):
    question: str
    results: Annotated[list[str], operator.add]    # collects
    answer: str

def pick(state):                     # which agents to start
    many = small.with_structured_output(Choices)
    sources = many.invoke(state["question"]).sources
    # nothing fits: go straight to the answer
    return [Send("ask", {"source": s, "question": state["question"]})
            for s in sources] or "combine"

def ask_source(work):
    messages = [("user", work["question"])]
    result = AGENTS[work["source"]].invoke({"messages": messages})
    text = result["messages"][-1].text
    return {"results": [f"{work['source']}: {text}"]}

def combine(state):                  # one answer out of all
    reply = small.invoke(f"Question: {state['question']}\n"
                         f"Results: {state['results']}")
    return {"answer": reply.text}

router = (StateGraph(RouterState)
          .add_node("ask", ask_source).add_node(combine)
          .add_conditional_edges(START, pick, ["ask", "combine"])
          .add_edge("ask", "combine").add_edge("combine", END)
          .compile())
result = router.invoke({"question": "How do I log in to the API?"})
print(result["results"])
print(result["answer"])
```

```output
['code: In src/auth.py.', 'guide: Create a token under Settings.']
Create a token under Settings and send it in the header.
```

- **`Send(node, input)`** starts a node with its own small input. Several of them run at the same time
- **The reducer `operator.add`** collects the results. Without it, two agents write the same key, and the run stops with `InvalidUpdateError`

### Good to know when you build it

- **One source is down?** By default, one error ends the whole run. Catch it in `ask_source` and return "no answer", so that the others still count. But let `GraphBubbleUp` through (`from langgraph.errors import GraphBubbleUp`): it is the pause of an approval, not an error
- **A router with memory:** make the router a **tool** of a normal agent with a checkpointer. The agent remembers the chat and turns "how long does it last?" into a complete question
- **Limit the number of sources.** Every picked source is a whole agent run *(added by Claude)*
- **Three agents in one file are not a multi-agent system.** They become one when something connects them (class)

## 14.6 Pattern 5: custom workflow

> [!IMPORTANT]
> **🎤 "When do you build your own workflow?"**
>
> *"When the steps are fixed, or when no other pattern fits. I draw the graph myself in LangGraph. Some nodes are plain code, some are one model call, some are whole agents. So I use a model only where I need judgement, and everything else stays cheap and predictable."*

**Picture this.** A factory line. Most stations are machines that always do the same: that is plain code. At one station sits a person who has to think: that is the agent.

- **There is no special API.** The full router in 14.5 is itself a custom workflow
- **An agent can be a node,** because `create_agent` returns a graph

Here plain code answers small talk, and an agent writes the emails:

```python
@tool
def send_email(to: str, text: str) -> str:
    """Send an email."""
    return f"Sent to {to}"

email_agent = create_agent("openai:gpt-5-mini",
                           tools=[send_email])

def small_talk(state):                 # plain code, no model
    hello = AIMessage("Hello! I can write your email.")
    return {"messages": [hello]}

def where_to(state):
    text = state["messages"][-1].text.lower()
    return "email_agent" if "email" in text else "small_talk"

office = (StateGraph(AgentState)
          .add_node("email_agent", email_agent)   # an agent
          .add_node(small_talk)                   # plain code
          .add_conditional_edges(START, where_to,
                                 ["email_agent", "small_talk"])
          .compile(checkpointer=InMemorySaver()))

for text in ("hi", "Email Bob that Friday works"):
    ask = {"messages": [("user", text)]}
    result = office.invoke(ask, chat)
    print(text, "->", result["messages"][-1].text)
```

```output
hi -> Hello! I can write your email.
Email Bob that Friday works -> I told Bob that Friday works.
```

**"hi" cost no model call.** That is the point of mixing code and agents.

> [!NOTE]
> **🛑 First read: stop here** and go on to 14.7. The rest of 14.6 is for later.

- **As a node, the agent brings its middleware along,** also approvals. The pause reaches the outer graph, and only that one needs the checkpointer ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.11)
- **Two ways to use an agent in a graph:** as the node itself (it gets the whole chat), or called inside a node function (it gets only what you pass in, as in 14.5)
- **A typical line for a help desk:** one model call rewrites the question into search words, plain code searches, an agent answers with the notes that were found

> [!WARNING]
> **Two traps from the class notebook (both checked)**
> - It uses `DeterministicFakeEmbedding`, so it runs without an API key. Those embeddings are random. **Never judge a search with them**
> - Its rewrite is `q.replace("it", "the movie")`. That also changes letters inside words: "with" became "wthe movieh"

## 14.7 Choosing a pattern

> [!IMPORTANT]
> **🎤 "How do you choose between the patterns?"**
>
> *"I start with one agent. If the steps are fixed, I write a workflow. If the user goes through stages, I take handoffs. If one agent needs many kinds of knowledge, skills. If separate jobs each need a lot of context, subagents. If I only have to sort requests to sources, a router. And I always name the problem that made me go one step further."*

**Ask these questions from the top. Stop at the first "yes":**

| Question | If yes |
|---|---|
| 1. Is it one topic with fewer than about 10 tools? | **One agent** with middleware |
| 2. Are the steps always the same? | **Custom workflow** |
| 3. Does the user talk to one specialist for several turns? | **Handoffs** |
| 4. Are there separate jobs, each with a lot of context? | **Subagents** |
| 5. Is it mostly about loading the right instructions? | **Skills** |
| 6. Otherwise: sort and send | **Router** |

*(The order of these questions is added by Claude.)*

**Side by side:**

| | Who talks to the user | Parallel work |
|---|---|---|
| **Subagents** | The supervisor | Yes |
| **Handoffs** | The active step or agent | No |
| **Skills** | The one agent | Partly |
| **Router** | The last step | Yes |

- **Several experts one after the other** work with all of them, except the router: it sorts only once
- **A separate team for each part** works well with subagents and skills, partly with a router, and not with handoffs

**Patterns can be mixed.** A subagent can be a router inside. A handoff step can load skills. But most answers end at question 1 or 2. Every further step adds model calls, waiting time and places to fail.

> [!TIP]
> **First read done.** You can explain all five patterns, build a small version of handoffs, skills and a router, and say which one you would take. Go on to [Chapter 15](15-testing-agents-and-tracing.md).

*Later reading.*

### What each pattern costs

The same two jobs, built in all four patterns with a scripted model. **"Buy a coffee"** needs one tool. **"Compare Python, JS and Rust"** needs three guides of about 2,000 tokens each:

| Calls | Coffee | Again | Compare |
|---|:-:|:-:|:-:|
| **Subagents** | 4 | 4 | 5 |
| **Handoffs** | 3 | 2 | 4 |
| **Skills** | 3 | 2 | 2 |
| **Router** | 3 | 3 | 5 |

| Tokens | Compare | One more question |
|---|:-:|:-:|
| **Subagents** | 8,200 | 1,900 |
| **Handoffs** | 10,300 | 4,600 |
| **Skills** | 6,500 | 6,400 |
| **Router** | 8,000 | no memory |

- **Subagents** cost one extra call, because the result goes back through the main agent. Later questions stay cheap
- **Handoffs and skills** remember. The active step or the loaded skill is still there, so buying again takes only 2 calls
- **Skills are cheap for the comparison and the most expensive afterwards.** All three guides stay in the chat, and every later call carries them
- **The router** pays its sorting call every time

<details><summary>The docs' pictures: how the calls run in each pattern</summary>

**"Buy a coffee":**

![Subagents, 4 calls (LangChain docs): the main agent decides (1), calls the coffee subagent, which decides (2), runs buy_coffee and answers (3), then the main agent answers the user (4)](images/oneshot-subagents.png)

![Handoffs, 3 calls (LangChain docs): the main agent hands off with transfer_to_coffee_agent (1); the coffee agent calls buy_coffee (2) and answers the user directly (3)](images/oneshot-handoffs.png)

![Skills, 3 calls (LangChain docs): one agent loads the coffee skill (1), calls buy_coffee with that context (2), and answers (3)](images/oneshot-skills.png)

![Router, 3 calls (LangChain docs): a router LLM picks the coffee agent (1); the coffee agent calls buy_coffee (2) and answers (3)](images/oneshot-router.png)

**"Compare Python, JS and Rust".** Two of the docs' numbers are higher than in the tables above, because their agents make one more call:

![Subagents, 5 calls, about 9K tokens (LangChain docs): the main agent (1K) fans out in parallel to Python, JS and Rust subagents (2K each), then writes the comparison (2K)](images/multidomain-subagents.png)

![Handoffs, 7+ calls, about 14K+ tokens (LangChain docs): the main agent hands to the Python agent, which hands to JS, which hands to Rust, two calls each, one after another](images/multidomain-handoffs.png)

![Skills, 3 calls, about 15K tokens (LangChain docs): one agent loads all three skills (+6K); its second and third calls each carry 7K tokens](images/multidomain-skills.png)

![Router, 5 calls, about 9K tokens (LangChain docs): a router LLM (1K) fans out in parallel to three agents (2K each); a synthesis LLM combines them (2K)](images/multidomain-router.png)

</details>

### Questions from the class

| Question | Answer |
|---|---|
| Is a handoff just dynamic prompting? | Technically yes: the prompt and tools come from the state at each call |
| Skills or a config file? | A skill is for complex or repeated jobs that you don't want to explain again, such as a code review. Simple switches can stay in the config |

## 14.8 Interview corner

**What interviewers listen for:** you match a **pattern to a problem**, and you know what each one costs.

The 🎤 boxes above are your first answers. These questions go a step further.

### 🟢 Basic

<details class="qa"><summary>1. Handoff or subagent: who talks to the user?</summary>

- With subagents always the supervisor. With handoffs the agent or step that is active now
- *Stronger answer:* so handoffs fit a conversation with stages, and subagents fit separate jobs in the background

</details>

<details class="qa"><summary>2. Why not put all instructions into one long system prompt?</summary>

- Every model call carries them, also when they don't fit the question. That costs tokens and confuses the model
- *Stronger answer:* skills keep one line for each topic and load the full text only when it is needed

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. What must a handoff between separate agents pass on?</summary>

- The tool call that started it, and a `ToolMessage` that answers it. Not the whole history. And `graph=Command.PARENT`, to change the outer graph
- *Stronger answer:* copy only the handoff call. If the model also called another tool in that reply, that call would stay unanswered

</details>

<details class="qa"><summary>4. How do you make sure that the skill is loaded first?</summary>

- Keep the loaded skills in the state, and let the tool refuse otherwise
- *Stronger answer:* the list needs a reducer. And in a long chat a summary can remove the skill's text, so put it back when it is missing

</details>

<details class="qa"><summary>5. Why does a parallel router need a reducer?</summary>

- Two branches write the same key in one step. Without a reducer, LangGraph stops with `InvalidUpdateError`
- *Stronger answer:* the router alone has no memory. For a chat I make it a tool of an agent with a checkpointer

</details>

### 🔴 Senior

<details class="qa"><summary>6. Customer support has to check the warranty, classify the issue, then solve it. Which pattern, and why?</summary>

- Handoffs: each step opens the next one, and the agent talks to the user all the time
- *Stronger answer:* one agent with a step middleware, a `Command` with a `ToolMessage`, a checkpointer and a "go back" tool

</details>

<details class="qa"><summary>7. Your middleware hides the refund tool until the customer is verified. Is that safe?</summary>

- No. Hiding only takes it out of the model's list. If the model names it anyway, the agent still runs it. Check again when the tool runs
- *Stronger answer:* the last check belongs in the refund system, with the signed-in user from `runtime.context`, not in the agent

</details>

<details class="qa"><summary>8. A user asks similar things again and again. Which pattern is cheapest?</summary>

- Handoffs or skills. They remember, so they skip the sorting or the loading
- *Stronger answer:* that saves calls, not always tokens. Large skills stay in the chat and are sent again with every question

</details>

<details class="qa"><summary>9. Your router asks five sources, and one of them is down. What does the user get?</summary>

- By default nothing: one exception ends the whole run. Turn the error into a result, so that the other four still count
- *Stronger answer:* let `GraphBubbleUp` through, or approvals inside a specialist disappear. Add a time limit too, because the last step waits for the slowest source

</details>

> [!TIP]
> **🧩 Design question to practise:** *"An internal assistant answers questions from GitHub, Notion and Slack and remembers the conversation."* Router or supervisor? How do the sources run at the same time, how do you join the answers, and where is the memory?

> [!TIP]
> **💡 Lead the interview** (class advice). Show depth on purpose: "I use skills in Claude, and I know how to build the same with LangChain middleware." The next question is then "tell me more", about something that you know well.

## Cheat sheet

```python
# handoff, one agent: a tool changes the step,
# a middleware reads it before every model call
Command(update={"current_step": "step_2",
                "messages": [tool_message]})
request.override(system_prompt=prompt, tools=tools)

# handoff, separate agents: move the outer graph
Command(graph=Command.PARENT, goto="refunds",
        update={"active_agent": "refunds",
                "messages": [call, answer]})

# skills: titles in the prompt, the text through load_skill
loaded: Annotated[list[str], operator.add]

# router: one small input for each source
[Send("ask", {"source": s, "question": q}) for s in sources]

# workflow: an agent is a node
StateGraph(AgentState).add_node("email_agent", email_agent)
```

## Recap

- **Handoffs:** the state decides what the agent can do, the tools decide the state. It needs a checkpointer, and a `ToolMessage` in every `Command`
- **A hidden tool can still run.** Hide it and refuse it
- **Skills:** short titles in the prompt, the full text through `load_skill`
- **Router:** one cheap call sorts, then plain code sends. Plan for "nothing fits"
- **Custom workflow:** your own graph of code, model calls and agents
- **Choosing:** one agent first, then a workflow, and only then the rest. Name the problem that made you go further

## Practice

1. Say the answer of each 🎤 box aloud, without looking
2. Build the two-step repair agent. Remove the checkpointer and see what the third message does
3. Return a `Command` without a `ToolMessage` and read the error
4. Add a third skill to the cinema assistant. Which question makes the agent load it?
5. Add a third source to the small router
6. Take three ideas from your work and go through the questions in 14.7

## How this chapter was checked

- **Shorter version (2026-12-29):** same topics and section numbers. The complete projects from class (three-step support, SQL assistant, GitHub/Notion/Slack search) are now short examples with the same idea. All code was run on `langchain` 1.5.0 and 1.7.1 with the same output. The model's answers are scripted, so whether a real model picks the right step, skill or source was **not tested**
- **From earlier checks, not run again:** the calls and tokens in 14.7 (four characters counted as one token), the list of what breaks 14.3, `langgraph-swarm`, a summary that removes a skill (14.4), an approval inside a router (14.5), the class notebook's traps (14.6)
- **Not run:** a real model
- **Different from the class or the docs:** the docs' "go back" tool misses its `ToolMessage`; the class code and the docs tutorial miss the reducer for loaded skills; the docs' handoff copies the model's whole last reply
- The stories, the 🎤 answers and the interview questions are *added by Claude*. The eight pictures are from the docs

## Sources and further reading

- Live-Class-2026: class 25 (4 Oct), its recording transcript and the notebooks `00_Multi_Agent_Overview`, `02_Handoffs_Customer_Support`, `03_Router_Knowledge_Base`, `04_Skills_SQL_Assistant` and `LangChain_MultiAgent_Patterns_VSCode`
- LangChain docs: [Multi-agent overview](https://docs.langchain.com/oss/python/langchain/multi-agent), [Handoffs](https://docs.langchain.com/oss/python/langchain/multi-agent/handoffs), [Skills](https://docs.langchain.com/oss/python/langchain/multi-agent/skills), [Router](https://docs.langchain.com/oss/python/langchain/multi-agent/router), [Custom workflow](https://docs.langchain.com/oss/python/langchain/multi-agent/custom-workflow), and the tutorials for [customer support](https://docs.langchain.com/oss/python/langchain/multi-agent/handoffs-customer-support), the [SQL assistant](https://docs.langchain.com/oss/python/langchain/multi-agent/skills-sql-assistant) and the [knowledge base](https://docs.langchain.com/oss/python/langchain/multi-agent/router-knowledge-base)
- [`langgraph-swarm`](https://github.com/langchain-ai/langgraph-swarm-py)

Previous: [Chapter 13, Multi-agent systems and subagents](13-multi-agent-systems-and-subagents.md) · Next: [Chapter 15, Testing agents and tracing](15-testing-agents-and-tracing.md)
