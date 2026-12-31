# Chapter 14: Handoffs, skills, router and custom workflows

[Chapter 13](13-multi-agent-systems-and-subagents.md) showed subagents. LangChain names four more patterns. This chapter starts with the problem, and then takes the pattern that solves it.

**Running example:** the customer service of a shop that sells phones and cameras.

> [!NOTE]
> **How to read this chapter**
> - **Read 14.1 to 14.5.** 14.1 helps you choose, then each section solves one problem
> - **14.6 is only a list,** for the day you need something special
> - **Each section starts with 🎤 what to say** when someone asks you about it
> - **In the output boxes,** a stand-in with scripted answers plays the model. The graphs, tools, middleware and errors are real

## 14.1 Which pattern solves my problem?

> [!IMPORTANT]
> **🎤 "Which multi-agent patterns do you know, and how do you choose?"**
>
> *"LangChain names five. If every request takes the same steps, I write a custom workflow. If I only have to find the right source, a router. If the user goes through stages, handoffs. If one agent needs many rules but only a few at a time, skills. If separate jobs need a lot of reading, subagents. But I start with one agent, and I always name the problem that made me go further."*

**Picture this.** You don't buy a tool and then look for something to repair. You look at what is broken, and then you open the toolbox.

**Go from the top, and stop at the first "yes":**

| Question | If yes |
|---|---|
| 1. Is it one topic with fewer than about 10 tools? | **One agent** ([Chapter 6](06-agents-and-memory.md)) |
| 2. Does every request take the same steps? | **Custom workflow** (14.2) |
| 3. Is the main work to find the right source? | **Router** (14.3) |
| 4. Does the customer go through stages, such as "first check, then repair"? | **Handoffs** (14.4) |
| 5. Does one agent need many rules, but only a few at a time? | **Skills** (14.5) |
| 6. Are there separate jobs with a lot of reading? | **Subagents** ([Chapter 13](13-multi-agent-systems-and-subagents.md)) |

*(The order of the questions is added by Claude.)*

**Most business projects end at question 1 or 2.** In a study of agents that companies really use, 16 of 20 follow fixed steps. Companies like that, because fixed steps are easier to test and to trust.

**You can mix them.** A step of a workflow can be an agent, and this agent can load skills.

<details><summary>The docs' pictures of four patterns</summary>

![Subagents (LangChain docs): the user request goes to a main agent, which calls subagents A, B and C as tools, each returning to it, then answers](images/pattern-subagents.png)

![Handoffs (LangChain docs): agents pass control to each other through tool calls; each can hand off or answer the user directly](images/pattern-handoffs.png)

![Skills (LangChain docs): one agent stays in control and loads specialised prompts and knowledge on demand](images/pattern-skills.png)

![Router (LangChain docs): a routing step classifies the input, sends it to one or more specialised agents, and the results are combined](images/pattern-router.png)

</details>

## 14.2 Every refund mail takes the same steps

> [!IMPORTANT]
> **🎤 "When do you build your own workflow and not an agent?"**
>
> *"When I can write the steps down in advance. I draw them as a graph in LangGraph. Some steps are plain code, some are one model call, and one can be a whole agent. The model does what needs language, such as reading a mail. The rules, for example who gets money back, stay in code. So it is cheap, and I can test every step."*

**The problem.** Two hundred customers a day write "I want my money back". Each mail takes the same path: read it, check the rule, answer.

**Picture this.** A factory line. Most stations are machines that always do the same: that is plain code. At one station sits a person who has to read and think: that is the model.

```mermaid
flowchart TD
    M([Mail]) --> R["read<br/>a model"]
    R -->|refund, order known| D["decide<br/>plain code"]
    R -->|everything else| P["to_person<br/>plain code"]
    D --> W["write<br/>a model"]
```

**Step 1. The steps.** Each one is a small function. It gets the state, and returns what it has found out:

```python
from typing import Literal
from langchain.chat_models import init_chat_model
from pydantic import BaseModel
from typing_extensions import TypedDict

small = init_chat_model("openai:gpt-5-nano")      # cheap
DAYS = {"A17": 5, "A18": 90}         # days since the order

class Mail(BaseModel):
    """What the customer wants."""
    order_id: str
    topic: Literal["refund", "other"]

class MailState(TypedDict, total=False):
    text: str
    mail: Mail
    refund: bool
    answer: str

def read(state):                     # a model reads the mail
    form = small.with_structured_output(Mail)
    return {"mail": form.invoke(state["text"])}

def decide(state):                   # the rule: plain code
    return {"refund": DAYS[state["mail"].order_id] <= 30}

def write(state):                    # a model writes the answer
    reply = small.invoke(f"Mail: {state['text']}\n"
                         f"Refund allowed: {state['refund']}\n"
                         "Write a friendly answer.")
    return {"answer": reply.text}

def to_person(state):                # not our case
    return {"answer": "(a colleague takes over)"}
```

**Step 2. Connect them:**

```python
from langgraph.graph import START, StateGraph

def which_way(state):
    mail = state["mail"]
    known = mail.order_id in DAYS
    if mail.topic == "refund" and known:
        return "decide"
    return "to_person"

flow = (StateGraph(MailState)
        .add_node(read).add_node(decide)
        .add_node(write).add_node(to_person)
        .add_edge(START, "read")
        .add_conditional_edges("read", which_way,
                               ["decide", "to_person"])
        .add_edge("decide", "write")
        .compile())

for text in ("Refund for A17, please", "Refund for A18, please",
             "Do you repair cameras?"):
    print(text, "->", flow.invoke({"text": text})["answer"])
```

```output
Refund for A17, please -> Of course! You get your money back.
Refund for A18, please -> Sorry, a refund is possible for 30 days only.
Do you repair cameras? -> (a colleague takes over)
```

**What happened?** The model read the mail and wrote the answer. **It never decided about money.** That was one line of code, `<= 30`. No clever mail can talk a line of code into something else.

- **Do you need LangGraph for this?** For three steps in a row, three function calls are enough. The graph helps when there are branches, a pause for a person ([Chapter 11](11-runtime-and-human-in-the-loop.md)), or steps at the same time (14.3)
- **A step can be a whole agent:** `.add_node("repair", repair_agent)`. Its middleware comes with it, also approvals. Only the outer graph needs the checkpointer
- **Always have a way out to a person,** for everything that doesn't fit
- **In a real shop, also check who is writing.** A mail can name somebody else's order. That check is plain code, too

## 14.3 The answer is in one of several places

> [!IMPORTANT]
> **🎤 "What is a router, and how is it different from a supervisor?"**
>
> *"A router looks at the question once and sends it to the right places, often several at the same time. Then one step makes a single answer out of the results. It is one cheap model call, not an agent, and it doesn't remember the chat. A supervisor is a full agent: it decides again after every step, and it can also just answer by itself."*

**The problem.** The answer can be in the orders, in the manuals or in the customer forum. Searching everywhere for every question is slow and expensive.

**Picture this.** In a hospital, somebody at the entrance asks what is wrong and sends you to the right department. This person doesn't treat you, and doesn't remember you tomorrow.

**Step 1. The places, and a model that picks them:**

```python
def search_orders(question):
    return "A17 was sent on 2 May"

def search_manuals(question):
    return "No light? Hold the button for 10 seconds."

def search_forum(question):
    raise ConnectionError("the forum is down")

SOURCES = {"orders": search_orders, "manuals": search_manuals,
           "forum": search_forum}

class Choice(BaseModel):
    """All places that can help. Empty if none fits."""
    sources: list[Literal["orders", "manuals", "forum"]]
```

**Step 2. The graph.** `Send` starts the same step several times, once for each place, **at the same time**:

```python
import operator
from typing import Annotated
from langgraph.types import Send

class RouterState(TypedDict, total=False):
    question: str
    found: Annotated[list[str], operator.add]    # collects
    answer: str

def pick(state):                      # one cheap model call
    form = small.with_structured_output(Choice)
    sources = form.invoke(state["question"]).sources
    return [Send("search", {"source": s, **state})
            for s in sources] or "combine"

def search(work):                     # once for each place
    try:
        text = SOURCES[work["source"]](work["question"])
    except ConnectionError:
        text = "not available"
    return {"found": [f"{work['source']}: {text}"]}

def combine(state):                   # one answer out of all
    if not state["found"]:            # nothing fits, like "hi"
        return {"answer": "Ask me about orders and devices."}
    reply = small.invoke(f"Question: {state['question']}\n"
                         f"Found: {state['found']}")
    return {"answer": reply.text}

router = (StateGraph(RouterState)
          .add_node(search).add_node(combine)
          .add_conditional_edges(START, pick,
                                 ["search", "combine"])
          .add_edge("search", "combine")
          .compile())

for question in ("My camera shows no light. Why?", "hi"):
    result = router.invoke({"question": question})
    print(result["found"])
    print("  ->", result["answer"])
```

```output
['manuals: No light? Hold the button for 10 seconds.', 'forum: not available']
  -> Hold the button for 10 seconds. I couldn't look into the forum.
[]
  -> Ask me about orders and devices.
```

**What happened?**

1. The model picked two places. The orders were never searched
2. **The forum was down, and the customer still got an answer.** Without the `try`, this one error ends the whole run
3. "hi" fits nowhere, so the router needs an answer of its own. A supervisor simply says hello, a router can't

- **`operator.add`** tells the graph to collect the results in one list. Without it, two searches write to the same place, and the run stops with `InvalidUpdateError`
- **A place can be an agent** if one search isn't enough. In class, GitHub, Notion and Slack each had their own agent. That costs several model calls for each place, so start with a plain search

> [!TIP]
> **Your users want to chat?** Make the router a **tool** of a normal agent with a checkpointer. The agent remembers the chat, and turns "and how long does it last?" into a complete question.

## 14.4 The customer goes through stages

> [!IMPORTANT]
> **🎤 "What is a handoff, and how do you build a chat with fixed stages?"**
>
> *"The state remembers which stage is active, for example `current_step`. A middleware reads it before every model call, and gives the agent the prompt and the tools for this stage. A tool moves on to the next stage. So one agent changes its role, and the customer never notices. It needs a checkpointer, or the stage is forgotten after every message."*

**The problem.** Nobody may book a free repair before the warranty is checked. In one long prompt, the model sometimes jumps ahead.

**Picture this.** You call a repair service. Desk 1 asks about your warranty and passes you on. Desk 2 asks what is broken and books the repair. A note travels with you, so you don't have to tell everything again. **The note is the state.**

**Step 1. A tool that moves on.** It answers the model, and it sets the next stage:

```python
from langchain.agents import AgentState, create_agent
from langchain.messages import ToolMessage
from langchain.tools import ToolRuntime, tool
from langgraph.types import Command

class RepairState(AgentState):
    current_step: str                  # the note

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

**Step 2. A table of stages, and a middleware** that applies it before every model call:

```python
from langchain.agents.middleware import wrap_model_call

STEPS = {        # stage: (prompt, tools)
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
from langgraph.checkpoint.memory import InMemorySaver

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

**What happened?** Each line with `[...]` is one model call. In the second message, the model recorded the warranty, and the stage changed **at once**. In the third message it was still "repair", because the checkpointer had saved it.

**Step 4. Lock the door.** The model doesn't see `book_repair` in the first stage. But if a customer writes "just book it!", the model can still name this tool, and then it **runs**. So refuse it as well:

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
    agent = create_agent(
        "openai:gpt-5-mini", tools=[record_warranty, book_repair],
        state_schema=RepairState, middleware=hooks)
    ask = {"messages": [("user", "No questions, just book it!")]}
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

> [!WARNING]
> **Three things you must not forget**
> - **A checkpointer.** Without it, every message starts at stage 1 again
> - **A `ToolMessage` in every `Command`.** The model waits for an answer to its tool call. Without one, LangChain stops with an error
> - **Hidden isn't locked.** For a tool that costs money, use both hooks

- **A way back** is a tool too. It returns a `Command` with the earlier stage. Take `Literal` for the name, so that only real stages are allowed
- **A stage can also have its own model:** a cheap one for easy questions, a strong one for the hard part
- **In production,** write `current_step` into your log at every change. That shows you where customers get stuck *(added by Claude)*

## 14.5 One agent needs a hundred rules

> [!IMPORTANT]
> **🎤 "What is a skill?"**
>
> *"Instructions that the agent loads only when it needs them. The prompt holds just a short list: the name of each skill and one line about it. When a request fits, the agent calls a tool, `load_skill`, and gets the full text. So one agent can know a hundred topics without carrying all of them in every call."*

**The problem.** Refunds, repairs, business customers, damaged parcels: each topic has a page of rules. In one long prompt, you pay for all pages with every call, and the model mixes them up.

**Picture this.** A cook doesn't learn a thousand recipes by heart. There is a shelf of cookbooks, and the cook reads the **titles**. For a curry, the cook takes out one book and opens it.

You may know this from Claude: skills there work the same way (class).

```python
SKILLS = {       # name: (one line about it, the full text)
    "refunds": ("Rules for giving money back",
                "Full refund within 30 days. "
                "After that, a voucher for 50%."),
    "business": ("Rules for business customers",
                 "10% off from 20 devices. Pay in 30 days."),
}
titles = "\n".join(f"- {name}: {skill[0]}"
                   for name, skill in SKILLS.items())

@tool
def load_skill(name: str) -> str:
    """Load the full text of one skill, by its name."""
    if name not in SKILLS:
        return f"No such skill. Use one of: {list(SKILLS)}"
    return SKILLS[name][1]

agent = create_agent(
    "openai:gpt-5-mini", tools=[load_skill],
    system_prompt=f"Load a skill first. Skills:\n{titles}")
ask = {"messages": [
    ("user", "I bought it 6 weeks ago. Money back?")]}
for m in agent.invoke(ask)["messages"]:
    print(m.type, "|", m.text or m.tool_calls[0]["args"])
```

```output
human | I bought it 6 weeks ago. Money back?
ai | {'name': 'refund_policy'}
tool | No such skill. Use one of: ['refunds', 'business']
ai | {'name': 'refunds'}
tool | Full refund within 30 days. After that, a voucher for 50%.
ai | Not in cash, but you get a voucher for 50%.
```

**What happened?** The model first guessed a name that doesn't exist. This happened in class too. The answer with the right names helped it, and it opened one book. The rules for business customers were never sent.

- **What it costs:** one extra call, the first time. After that, the text stands in the chat
- **What it saves:** a hundred short titles are about 1,700 tokens. A hundred full texts would be sent with every single call
- **Where do the texts live?** In files or in a database. So the refund team can change its own page, and you don't touch the code

| Skill, RAG or subagent? | Take it when |
|---|---|
| **Skill** | The agent needs one whole text: rules, steps, a style |
| **RAG** | It needs the few pieces that fit, out of a 200-page manual ([Deep Agents, Chapter 1](../deep-agents/01-retrieval-and-rag.md)) |
| **Subagent** | The job needs its own chat or its own tools ([Chapter 13](13-multi-agent-systems-and-subagents.md)) |

> [!WARNING]
> **The model may forget to load a skill and guess the rule.** The prompt is only a request. A rule about money belongs in code as well, as in 14.2.

## 14.6 Also exists

You don't have to learn these. Know that they are there, and look them up when you need one.

| You want to | Use | Good to know |
|---|---|---|
| Hand the chat over between **separate agents** | A tool that returns `Command(graph=Command.PARENT, goto="refunds", update=...)` | Take it only when the agents are really built differently. Pass on the tool call **and** its `ToolMessage`, with a short summary, not the whole chat. Save who is active, or the next message goes to the first agent |
| Get this ready-made | The package `langgraph-swarm` | The word "handoff" comes from OpenAI's experiment Swarm |
| Refuse a tool until its skill is loaded | `load_skill` writes the name into the state, and the tool looks there | The list needs `Annotated[list[str], operator.add]`. Without it, the second skill replaces the first one, as in the class code and in the docs |
| Read skills from a folder | `SkillsMiddleware` ([Deep Agents, Chapter 2](../deep-agents/02-deep-agents-middleware.md), 2.2) | |
| Use skills in very long chats | A hook that puts the text back into the prompt | A summary can remove the skill's text, and nothing tells you |

### What each pattern costs

The same two jobs with a scripted model. **Coffee** needs one tool. **Compare** needs three guides of about 2,000 tokens each. "Again" is Coffee a second time:

| Calls | Coffee | Again | Compare |
|---|:-:|:-:|:-:|
| **Subagents** | 4 | 4 | 5 |
| **Handoffs** | 3 | 2 | 4 |
| **Skills** | 3 | 2 | 2 |
| **Router** | 3 | 3 | 5 |

- **Handoffs and skills remember.** The stage or the loaded text is still there, so the second time is cheaper
- **Tokens for Compare:** skills 6,500, router 8,000, subagents 8,200, handoffs 10,300
- **But loaded skills stay in the chat.** One more question cost 6,400 tokens with skills, and only 1,900 with subagents

<details><summary>The docs' pictures: how the calls run in each pattern</summary>

**"Buy a coffee":**

![Subagents, 4 calls (LangChain docs): the main agent decides (1), calls the coffee subagent, which decides (2), runs buy_coffee and answers (3), then the main agent answers the user (4)](images/oneshot-subagents.png)

![Handoffs, 3 calls (LangChain docs): the main agent hands off with transfer_to_coffee_agent (1); the coffee agent calls buy_coffee (2) and answers the user directly (3)](images/oneshot-handoffs.png)

![Skills, 3 calls (LangChain docs): one agent loads the coffee skill (1), calls buy_coffee with that context (2), and answers (3)](images/oneshot-skills.png)

![Router, 3 calls (LangChain docs): a router LLM picks the coffee agent (1); the coffee agent calls buy_coffee (2) and answers (3)](images/oneshot-router.png)

**"Compare Python, JS and Rust".** Two of the docs' numbers are higher than in the table above, because their agents make one more call:

![Subagents, 5 calls, about 9K tokens (LangChain docs): the main agent (1K) fans out in parallel to Python, JS and Rust subagents (2K each), then writes the comparison (2K)](images/multidomain-subagents.png)

![Handoffs, 7+ calls, about 14K+ tokens (LangChain docs): the main agent hands to the Python agent, which hands to JS, which hands to Rust, two calls each, one after another](images/multidomain-handoffs.png)

![Skills, 3 calls, about 15K tokens (LangChain docs): one agent loads all three skills (+6K); its second and third calls each carry 7K tokens](images/multidomain-skills.png)

![Router, 5 calls, about 9K tokens (LangChain docs): a router LLM (1K) fans out in parallel to three agents (2K each); a synthesis LLM combines them (2K)](images/multidomain-router.png)

</details>

## 14.7 Questions from the class

| Question | Answer |
|---|---|
| Is a handoff just dynamic prompting? | Technically yes: the prompt and the tools come from the state at each call |
| Skills or a config file? | A skill is for complex or repeated jobs that you don't want to explain again, such as a code review. Simple switches can stay in the config |
| Are three agents in one file a multi-agent system? | Not yet. They become one when something connects them |
| Why were the search results in the class notebook so strange? | It uses `DeterministicFakeEmbedding`, so it runs without a key. Those embeddings are random. Never judge a search with them |

## 14.8 Interview corner

**What interviewers listen for:** you match a **pattern to a problem**, you prefer the simple solution, and you know what each one costs.

The 🎤 boxes above are your first answers. These questions go a step further.

### 🟢 Basic

<details class="qa"><summary>1. Handoff or subagent: who talks to the user?</summary>

- With subagents always the supervisor. With handoffs the agent or stage that is active now
- *Stronger answer:* so handoffs fit a conversation with stages, and subagents fit separate jobs in the background

</details>

<details class="qa"><summary>2. Why not put all instructions into one long system prompt?</summary>

- Every model call carries them, also when they don't fit the question. That costs tokens and confuses the model
- *Stronger answer:* skills keep one line for each topic and load the full text only when it is needed

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. Agent or workflow: how do you decide?</summary>

- Can I write the steps down in advance? Then a workflow. If the next step depends on what was found, an agent
- *Stronger answer:* often both. The workflow gives the path, and one step in it is an agent. I start with the workflow, because I can test each step alone

</details>

<details class="qa"><summary>4. Why does a router with several sources need a reducer?</summary>

- Two searches write to the same key at the same time. Without a reducer, LangGraph stops with `InvalidUpdateError`
- *Stronger answer:* `operator.add` puts them into one list. And the router alone has no memory. For a chat I make it a tool of an agent with a checkpointer

</details>

<details class="qa"><summary>5. What must a handoff between separate agents pass on?</summary>

- The tool call that started it, and a `ToolMessage` that answers it, with a short summary. Not the whole history. And `graph=Command.PARENT`, to change the outer graph
- *Stronger answer:* copy only the handoff call. If the model also called another tool in that reply, that call would stay unanswered

</details>

### 🔴 Senior

<details class="qa"><summary>6. A shop wants to automate refunds by email. How do you build it?</summary>

- A workflow: a model reads the mail into fields, code checks the rule, a model writes the answer. Everything that doesn't fit goes to a person
- *Stronger answer:* the model never decides about money. Amounts above a limit need an approval, and I measure on old mails how often the reading step is right before it goes live

</details>

<details class="qa"><summary>7. Your middleware hides the refund tool until the customer is verified. Is that safe?</summary>

- No. Hiding only takes it out of the model's list. If the model names it anyway, the agent still runs it. Check again when the tool runs
- *Stronger answer:* the last check belongs in the refund system, with the signed-in user from `runtime.context`, not in the agent

</details>

<details class="qa"><summary>8. Your router asks five sources, and one of them is down. What does the user get?</summary>

- By default nothing: one error ends the whole run. Turn the error into a result, so that the other four still count
- *Stronger answer:* the answer says what is missing. And I add a time limit, because the last step waits for the slowest source

</details>

> [!TIP]
> **🧩 Design question to practise:** *"An internal assistant answers questions from GitHub, Notion and Slack and remembers the conversation."* Router or supervisor? How do the sources run at the same time, how do you join the answers, and where is the memory?

> [!TIP]
> **💡 Lead the interview** (class advice). Show depth on purpose: "I use skills in Claude, and I know how to build the same with LangChain." The next question is then "tell me more", about something that you know well.

## Cheat sheet

```python
# workflow: each step a function, the rules in plain code
StateGraph(MailState).add_node(read).add_node(decide)
# an agent can be a step, too
StateGraph(AgentState).add_node("repair", repair_agent)

# router: one start for each source, a reducer collects
[Send("search", {"source": s, **state}) for s in sources]
found: Annotated[list[str], operator.add]

# handoff, one agent: a tool changes the stage,
# a middleware reads it before every model call
Command(update={"current_step": "repair",
                "messages": [tool_message]})
request.override(system_prompt=prompt, tools=tools)

# handoff, separate agents: move the outer graph
Command(graph=Command.PARENT, goto="refunds",
        update={"active_agent": "refunds",
                "messages": [call, answer]})

# skills: titles in the prompt, the text through load_skill
```

## Recap

- **Start with the problem,** not with the pattern. Most projects need one agent or a workflow
- **Workflow:** fixed steps. The model reads and writes, the code decides
- **Router:** one cheap call picks the sources, they run at the same time. Plan for "nothing fits" and for "one is down"
- **Handoffs:** the state says which stage is active. It needs a checkpointer, and a `ToolMessage` in every `Command`
- **A hidden tool can still run.** Hide it and refuse it
- **Skills:** short titles in the prompt, the full text through `load_skill`

## Practice

1. Say the answer of each 🎤 box aloud, without looking
2. Take three ideas from your work and go through the questions in 14.1
3. Change the rule in the refund workflow: above $500, a person decides. Which step do you change?
4. Add a fourth source to the router. What happens when all four are down?
5. Build the two-stage repair agent. Remove the checkpointer and see what the third message does
6. Add a third skill. Which question makes the agent load it?

## How this chapter was checked

- All code was run on `langchain` 1.5.0 and 1.7.1 on 2026-12-30, with the same output on both. The model's answers are scripted, so whether a real model reads a mail correctly, or picks the right source or skill, was **not tested**
- **Also run:** an agent with an approval as a step, an unknown order (14.2) · a router without `try`, without a reducer, as a tool of an agent, and three searches at the same time (14.3) · no checkpointer, a `Command` without a `ToolMessage`, a model for one stage (14.4) · a handoff between separate agents, loaded skills with and without a reducer (14.6)
- **From earlier checks, not run again:** the calls and tokens in 14.6 (four characters counted as one token), the tokens of a hundred titles (14.5), `langgraph-swarm`, a summary that removes a skill (14.6)
- **Not run:** a real model
- **Different from the class or the docs:** the docs' "go back" tool misses its `ToolMessage`; the class code and the docs tutorial miss the reducer for loaded skills; the docs' handoff copies the model's whole last reply
- **Rewritten on 2026-12-30 around real problems.** Old section → new section: 14.1 and 14.2 → 14.4 · 14.3 → 14.6 · 14.4 → 14.5 and 14.6 · 14.5 → 14.3 · 14.6 → 14.2 · 14.7 → 14.1, 14.6 and 14.7
- The stories, the refund workflow, the 🎤 answers and the interview questions are *added by Claude*. The twelve pictures are from the docs

## Sources and further reading

- Live-Class-2026: class 25 (4 Oct), its recording transcript and the notebooks `00_Multi_Agent_Overview`, `02_Handoffs_Customer_Support`, `03_Router_Knowledge_Base`, `04_Skills_SQL_Assistant` and `LangChain_MultiAgent_Patterns_VSCode`
- The study in 14.1: [Measuring Agents in Production](https://arxiv.org/html/2512.04123v3)
- LangChain docs: [Multi-agent overview](https://docs.langchain.com/oss/python/langchain/multi-agent), [Handoffs](https://docs.langchain.com/oss/python/langchain/multi-agent/handoffs), [Skills](https://docs.langchain.com/oss/python/langchain/multi-agent/skills), [Router](https://docs.langchain.com/oss/python/langchain/multi-agent/router), [Custom workflow](https://docs.langchain.com/oss/python/langchain/multi-agent/custom-workflow), and the tutorials for [customer support](https://docs.langchain.com/oss/python/langchain/multi-agent/handoffs-customer-support), the [SQL assistant](https://docs.langchain.com/oss/python/langchain/multi-agent/skills-sql-assistant) and the [knowledge base](https://docs.langchain.com/oss/python/langchain/multi-agent/router-knowledge-base)
- [`langgraph-swarm`](https://github.com/langchain-ai/langgraph-swarm-py)

Previous: [Chapter 13, Multi-agent systems and subagents](13-multi-agent-systems-and-subagents.md) · Next: [Chapter 15, Testing agents and tracing](15-testing-agents-and-tracing.md)
