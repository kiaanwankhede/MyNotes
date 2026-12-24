# Chapter 14: Handoffs, skills, router and custom workflows

## 14.1 Pattern 2: handoffs

- Behaviour changes **with state**. Tools update a state variable (`current_step` or `active_agent`) that survives across turns
- The system reads that variable to change the prompt and tools, or to route to another agent
- The word "handoffs" was coined by OpenAI for tool calls such as `transfer_to_sales` that pass control between agents or states
  - It came from OpenAI's experimental **Swarm** project, where a handoff is a function that returns the next agent. AutoGen's docs credit their handoff pattern to Swarm, as the class said
  - Today Swarm is replaced by the **OpenAI Agents SDK**, and the AutoGen repository is **archived** (Microsoft points new users to Microsoft Agent Framework). Both checked 2026-11-15
- **Key traits:** state-driven behaviour, tool-based transitions, **direct conversation with the user** in every state, and state that persists across turns
- **Use it when:** sequential constraints (unlock a capability only after a precondition), or a multi-stage conversation, such as collecting a movie and showtime before unlocking seat choice
- **Against subagents:** there is **no supervisor reasoning about where to route**. State alone decides what is active now
- **Decide early** (docs): what each agent sees of the chat, and whether a handoff tool only changes state or also does something, such as opening a ticket

| Approach | What it is | Use when |
|---|---|---|
| **One agent plus middleware** | The same agent, with prompt and tools swapped per state | Most cases. Simpler |
| **Separate agent subgraphs** | Distinct agents as graph nodes | Each agent is a bespoke build, perhaps a complex graph itself |

## 14.2 Handoffs with one agent: customer support

```mermaid
stateDiagram-v2
    [*] --> warranty_collector
    warranty_collector --> issue_classifier: record_warranty_status
    issue_classifier --> resolution_specialist: record_issue_type
    resolution_specialist --> warranty_collector: go_back
    resolution_specialist --> issue_classifier: go_back
    resolution_specialist --> [*]: provide_solution
```

- The agent collects the warranty status, classifies the issue, then gives a solution or escalates
- **Each step is the same agent in a different configuration**

**1. State.** `current_step` is the core of the machine.

```python
from typing import Literal

from langchain.agents import AgentState
from typing_extensions import NotRequired

Step = Literal["warranty_collector", "issue_classifier", "resolution_specialist"]

class SupportState(AgentState):
    current_step: NotRequired[Step]
    warranty_status: NotRequired[Literal["in_warranty", "out_of_warranty"]]
    issue_type: NotRequired[Literal["hardware", "software"]]
```

**2. Tools that move the workflow.** They return a `Command` that updates the data **and** `current_step`.

```python
from langchain.messages import ToolMessage
from langchain.tools import ToolRuntime, tool
from langgraph.types import Command

def answer_and_update(runtime: ToolRuntime, text: str, **changes) -> Command:
    """Answer the tool call and change the state in one step."""
    answer = ToolMessage(text, tool_call_id=runtime.tool_call_id)
    return Command(update={"messages": [answer], **changes})

@tool
def record_warranty_status(status: Literal["in_warranty", "out_of_warranty"],
                           runtime: ToolRuntime[None, SupportState]) -> Command:
    """Record the customer's warranty status and move to issue classification."""
    known = runtime.state.get("issue_type")        # already known after a correction
    next_step = "resolution_specialist" if known else "issue_classifier"
    return answer_and_update(runtime, f"Warranty status recorded as: {status}",
                             warranty_status=status, current_step=next_step)

@tool
def record_issue_type(issue_type: Literal["hardware", "software"],
                      runtime: ToolRuntime[None, SupportState]) -> Command:
    """Record the kind of problem and move to the solution."""
    return answer_and_update(runtime, f"Issue type recorded as: {issue_type}",
                             issue_type=issue_type, current_step="resolution_specialist")

@tool
def go_back(step: Literal["warranty_collector", "issue_classifier"],
            runtime: ToolRuntime[None, SupportState]) -> Command:
    """Go back to an earlier step when the customer corrects something."""
    return answer_and_update(runtime, f"Back to {step}.", current_step=step)

@tool
def provide_solution(solution: str) -> str:
    """Save the solution you give the customer."""
    return f"Solution saved: {solution}"

@tool
def escalate_to_human(reason: str) -> str:
    """Hand the case to a human specialist."""
    return f"Ticket opened: {reason}"
```

- **Every `Command` update needs a `ToolMessage`** carrying `tool_call_id=runtime.tool_call_id`, because the model is still waiting for an answer to its tool call. `answer_and_update` always adds it
- *Checked:* without it, LangChain stops with `ValueError: Expected to have a matching ToolMessage in Command.update for tool ...`. The docs' own "go back" tool has this mistake

**3. One table for all steps.** Each step has a prompt, its tools, and the state it needs.

```python
from langchain.chat_models import init_chat_model

STEP_CONFIG = {
    "warranty_collector": {
        "prompt": "Step 1. Ask if the device is under warranty, then record it.",
        "tools": [record_warranty_status], "requires": []},
    "issue_classifier": {
        "prompt": "Step 2. The device is {warranty_status}. Ask what is wrong, "
                  "then record it as hardware or software.",
        "tools": [record_issue_type], "requires": ["warranty_status"]},
    "resolution_specialist": {
        "prompt": "Step 3. A {issue_type} problem, {warranty_status}. Give a solution. "
                  "Escalate hardware that is out of warranty. "
                  "If the customer corrects something, go back first.",
        "tools": [provide_solution, escalate_to_human, go_back],
        "requires": ["warranty_status", "issue_type"],
        "model": init_chat_model("openai:gpt-6.1-sol")},     # the step that needs judgement
}
```

- **Adding a step is adding a dictionary entry**
- **A step can also choose its model:** a cheap one for the simple steps, a strong one for the hard step

**4. Middleware applies the step.** The `print` is only there to show you each model call.

```python
from langchain.agents.middleware import ModelRequest, ModelResponse, wrap_model_call

@wrap_model_call
def apply_step_config(request: ModelRequest, handler) -> ModelResponse:
    step = request.state.get("current_step", "warranty_collector")
    cfg = STEP_CONFIG[step]
    for key in cfg["requires"]:
        if request.state.get(key) is None:
            raise ValueError(f"{key} must be set before reaching {step}")
    request = request.override(system_prompt=cfg["prompt"].format(**request.state),
                               tools=cfg["tools"],
                               model=cfg.get("model", request.model))
    names = ", ".join(t.name for t in request.tools)
    print(f"   [{step}] {request.model.model_name} sees: {names}")
    return handler(request)
```

- The `requires` check **fails loudly** if a step is skipped. *Checked:* starting at step 3 with an empty state raised "warranty_status must be set before reaching resolution_specialist"
- **Pass a model object, not a model id.** *Checked:* `request.override(model="openai:gpt-5-mini")` failed with `AttributeError: 'str' object has no attribute 'bind_tools'`
- `cfg.get("model", request.model)` keeps the agent's own model for a step without one
- `.format()` reads braces as a slot. If a step prompt contains JSON, double them: `{{` and `}}`

**5. The agent needs a checkpointer.** Then talk to it:

```python
from langchain.agents import create_agent
from langgraph.checkpoint.memory import InMemorySaver

step_tools = {t.name: t for cfg in STEP_CONFIG.values() for t in cfg["tools"]}
support_agent = create_agent("openai:gpt-5-mini", tools=list(step_tools.values()),
                             state_schema=SupportState, middleware=[apply_step_config],
                             checkpointer=InMemorySaver())
config = {"configurable": {"thread_id": "customer-1"}}

def say(text):
    print("user: ", text)
    result = support_agent.invoke({"messages": [("user", text)]}, config)
    print("agent:", result["messages"][-1].text)

say("My phone is broken")
say("Yes, it is still under warranty")
say("The screen is cracked")
```

```output
user:  My phone is broken
   [warranty_collector] gpt-5-mini sees: record_warranty_status
agent: Is it still under warranty?
user:  Yes, it is still under warranty
   [warranty_collector] gpt-5-mini sees: record_warranty_status
   [issue_classifier] gpt-5-mini sees: record_issue_type
agent: Thanks. What is wrong with it?
user:  The screen is cracked
   [issue_classifier] gpt-5-mini sees: record_issue_type
   [resolution_specialist] gpt-6.1-sol sees: provide_solution, escalate_to_human, go_back
   [resolution_specialist] gpt-6.1-sol sees: provide_solution, escalate_to_human, go_back
agent: Good news: under warranty, a cracked screen is repaired for free.
```

- **The model's replies are scripted, here and in every example of this chapter,** so they show how the code works, not how well a model chooses. The agent, tools, middleware and state are real
- **One line in square brackets is one model call:** the step, the model, and the only tools that model could see. Only the last step used the strong model
- **The step changes inside a turn.** "Yes, it is still under warranty" was recorded in step 1, and the reply came from step 2
- The tool list is built from the step table, so the two can't drift apart
- **The key line: state decides configuration, tools decide state**
- **Without a checkpointer** `current_step` is lost after every message. *Checked:* "The screen is cracked" was answered with "Is it still under warranty?"
- **Class pictures:** one actor playing every role, with the middleware as the make-up artist who changes the costume before each scene. Or a customer-care call, transferred from desk to desk
- **Why narrow the tools per step:** registering every tool costs nothing. Sending every tool's description on **every model call** does
  - Here all five descriptions are about 330 tokens per call, and step 1 sends only 77. The mechanism is the one from [Chapter 7](07-middleware.md), 7.4

### Letting the customer go back

- `go_back` is a step tool like the others, listed in step 3 and mentioned in that step's prompt. Same thread, next message:

```python
say("Sorry, I was wrong. The warranty has ended")
```

```output
user:  Sorry, I was wrong. The warranty has ended
   [resolution_specialist] gpt-6.1-sol sees: provide_solution, escalate_to_human, go_back
   [warranty_collector] gpt-5-mini sees: record_warranty_status
   [resolution_specialist] gpt-6.1-sol sees: provide_solution, escalate_to_human, go_back
   [resolution_specialist] gpt-6.1-sol sees: provide_solution, escalate_to_human, go_back
agent: Then the repair is not free. I opened a ticket: a colleague will call you.
```

- Step 3 went back to step 1, recorded the new status, and jumped **straight to step 3**, because the issue type was already known. The customer didn't have to repeat it
- The `Literal` type allows only real steps. *Checked:* `go_back("refund_desk")` was refused, and the answer listed the two valid names, so the model can try again
- A workflow that needs arbitrary jumps between most steps is probably the wrong shape. This pattern fits **a clear forward path with occasional backward corrections**

### Hidden is not refused

- The middleware hides the other steps' tools from the model. It does not stop them: every registered tool can still run
- Here the model names a tool it was never shown. First without a lock, then with one:

```python
from langchain.agents.middleware import wrap_tool_call

@wrap_tool_call
def only_this_step(request, handler):
    step = request.state.get("current_step", "warranty_collector")
    allowed = [t.name for t in STEP_CONFIG[step]["tools"]]
    if request.tool_call["name"] in allowed:
        return handler(request)
    return ToolMessage(f"Not possible in this step. Use: {', '.join(allowed)}",
                       tool_call_id=request.tool_call["id"], status="error")

for lock in ([], [only_this_step]):
    print("with the lock:" if lock else "without a lock:")
    agent = create_agent("openai:gpt-5-mini", tools=list(step_tools.values()),
                         state_schema=SupportState, middleware=[apply_step_config, *lock])
    result = agent.invoke({"messages": [("user", "No questions, just fix my phone")]})
    call, answer = result["messages"][1:3]
    print("the model calls:", call.tool_calls[0]["name"], "->", answer.text)
```

```output
without a lock:
   [warranty_collector] gpt-5-mini sees: record_warranty_status
   [warranty_collector] gpt-5-mini sees: record_warranty_status
the model calls: provide_solution -> Solution saved: Restart the phone
with the lock:
   [warranty_collector] gpt-5-mini sees: record_warranty_status
   [warranty_collector] gpt-5-mini sees: record_warranty_status
the model calls: provide_solution -> Not possible in this step. Use: record_warranty_status
```

- Both times the model saw only `record_warranty_status`. Without the lock, `provide_solution` ran in step 1 anyway
- The lock refuses it and says what is possible now, so the model can correct itself
- How does a model know a hidden tool? After `go_back`, the calls of step 3 are still in the chat. Or the user asks for it by name
- **For a tool that costs money or deletes data, hide it and refuse it**

> [!WARNING]
> **Things that go wrong later (all checked)**
> - **A new tool in the table needs a new agent.** The tool list is read once, in `create_agent`. Rebuild it with the **same checkpointer**, and the chat goes on at the same step
>   - To add a tool while the agent runs, for example from an MCP server, use the two hooks at the end of 7.4
> - **Two moves in one reply** (`go_back` called twice) end the run with `InvalidUpdateError`. Allow one tool call per reply: `parallel_tool_calls` ([Chapter 10](10-shell-tools-and-custom-middleware.md), 10.10)
> - **`ainvoke` needs async versions of both hooks** (10.6 shows how)

- **Long conversations:** add `SummarizationMiddleware` ([Chapter 7](07-middleware.md), 7.5). The step, the warranty and the issue live in state, so a summary doesn't lose them (checked)

> [!IMPORTANT]
> **🏭 In production**
> - Record `current_step` (or `active_agent`) with the thread id on every change. That list is the story of a conversation, and shows where people get stuck
> - Give the agent a database checkpointer, or a restart sends every customer back to step 1
> - *Added by Claude.*

## 14.3 Handoffs between separate agents

- Each agent is a graph node. A **handoff tool** moves control with `Command(goto=..., graph=Command.PARENT)`

```mermaid
flowchart TD
    U([User message]) --> W{"active_agent?"}
    W -->|booking, or not set| B[Booking agent]
    W -->|refunds| R[Refunds agent]
    B -->|transfer_to_refunds| R
    R -->|transfer_to_booking| B
    B --> A([Answer])
    R --> A
```

**1. The state and the handoff tool.** One function builds the tool for every direction:

```python
from langchain.messages import AIMessage

class DeskState(AgentState):
    active_agent: NotRequired[str]                 # who talks to the guest now

def transfer_tool(to: str, description: str):
    """Build a tool that hands the chat over to another agent."""
    name = f"transfer_to_{to}"

    @tool(name, description=description)
    def transfer(summary: str, runtime: ToolRuntime) -> Command:
        call = {"name": name, "args": {"summary": summary}, "id": runtime.tool_call_id}
        done = ToolMessage(f"Transferred to {to}. {summary}", tool_call_id=call["id"])
        return Command(
            graph=Command.PARENT,                  # change the outer graph, not this agent
            goto=to,
            update={"active_agent": to,
                    "messages": [AIMessage("", tool_calls=[call]), done]},
        )

    return transfer
```

- **`graph=Command.PARENT`** is what lets a tool called **inside the booking agent's own subgraph** redirect the **outer** graph
- **You decide what messages pass between agents.** Pass the tool call that triggered the handoff **plus a `ToolMessage`** that answers it. Models expect every tool call to have its response
- Do **not** pass the whole sub-agent history. It keeps the receiver focused. The `summary` argument carries what the next agent needs to know

**2. The agents and the graph.**

```python
from langgraph.graph import START, StateGraph

@tool
def find_booking(booking_id: str) -> str:
    """Look up a booking."""
    return f"{booking_id}: Dune, tonight 19:00, 2 seats, $30"

@tool
def refund_booking(booking_id: str) -> str:
    """Pay a booking back."""
    return f"{booking_id}: $30 refunded"

booking_agent = create_agent(
    "openai:gpt-5-mini", name="booking",
    tools=[find_booking, transfer_tool("refunds", "Hand over for refunds.")],
    system_prompt="You handle bookings. Look the booking up before you hand over.")
refunds_agent = create_agent(
    "openai:gpt-5-mini", name="refunds",
    tools=[refund_booking, transfer_tool("booking", "Hand over for bookings.")],
    system_prompt="You handle refunds. Confirm the amount before you pay it back.")

def who_is_active(state: DeskState) -> str:
    return state.get("active_agent", "booking")    # the first message goes to booking

desk = (StateGraph(DeskState)
        .add_node("booking", booking_agent)
        .add_node("refunds", refunds_agent)
        .add_conditional_edges(START, who_is_active, ["booking", "refunds"])
        .compile(checkpointer=InMemorySaver()))
```

- The agents are added as nodes, without a wrapper function. No edge connects them: the handoff tool does that
- An agent that answers without a handoff ends the turn, and the user can reply

**3. Two messages from a guest.**

```python
def show(messages):
    """One line per message, and one per tool call."""
    for m in messages:
        who = m.name if m.type == "ai" and m.name else m.type
        for call in getattr(m, "tool_calls", []):
            values = ", ".join(str(value) for value in call["args"].values())
            print(f"{who:8}-> {call['name']}({values})")
        if m.text:
            print(f"{who:8}{m.text}")

config = {"configurable": {"thread_id": "guest-1"}}
desk.invoke({"messages": [("user", "I can't come tonight. Can I return BK1042?")]}, config)
result = desk.invoke({"messages": [("user", "Yes, please")]}, config)
show(result["messages"])
print("active agent:", result["active_agent"])
```

```output
human   I can't come tonight. Can I return BK1042?
ai      -> transfer_to_refunds(BK1042, Dune tonight, 2 seats, $30)
tool    Transferred to refunds. BK1042, Dune tonight, 2 seats, $30
refunds I can refund BK1042: $30 for 2 seats. Shall I?
human   Yes, please
refunds -> refund_booking(BK1042)
tool    BK1042: $30 refunded
refunds Done. The $30 is on its way.
active agent: refunds
```

- **"Yes, please" went straight to the refunds agent.** `active_agent` was saved with the thread
- **The booking agent's own lookup is not in the shared chat.** The `ToolMessage` brought its result along
- An agent that hands over adds only these two messages. An agent that finishes adds everything it did (checked)

> [!WARNING]
> **What breaks this pattern (all checked)**
> - **No checkpointer:** `active_agent` is forgotten, and "Yes, please" goes to the booking agent
> - **`active_agent` not declared in the state:** LangGraph drops the value without an error, with the same result
> - **Copying the whole last `AIMessage`** into the update, as the docs do. If the model also called another tool in that reply, that call stays unanswered. The docs call such a history malformed. So the code above copies only the handoff call
> - **Two handoffs in one reply:** only one agent gets the chat, and which one is random. In 24 runs, 19 went to one agent and 5 to the other. Allow one tool call per reply (10.10)
> - **Ping-pong:** two agents that keep handing over stop only after about 10,000 steps. Set `recursion_limit` in the config

- Use this version when agents are **structurally different**, not just differently prompted. Otherwise 14.2 is simpler
- **Ready-made:** the `langgraph-swarm` package builds this graph for you: `create_handoff_tool` and `create_swarm` (0.1.0 runs with `langchain` 1.7.1, checked). Its handoff passes on the whole chat of the agent

## 14.4 Pattern 3: skills

- Specialist capability packaged as a **prompt the agent loads on demand**. It is **progressive disclosure**: the agent sees a short description up front, and the full content only when it asks
- Same idea as Agent Skills, and as progressive disclosure in `llms.txt`, applied to prompts and domain knowledge. Class: it is also how Claude Code works inside
- **Traits:** prompt-driven, loaded when needed, **teams can maintain skills independently**, lighter than a sub-agent, and a skill can **point to other assets** (files, scripts) and say when to read them
- **Use it when:** one agent with many specialisations, no hard boundary needed between them. Examples: a skill per language, per knowledge domain, per output format
- **Use subagents instead** when a specialisation needs its **own conversation state**, or tools the main agent should not have by default
- **Why it is worth it:** less context (only the needed skills load), it scales to dozens or hundreds of skills, and the history stays simple, with one agent and one thread
- **The price:** the **first** load costs one extra tool round trip

### The SQL assistant project

- Two skills, `sales_analytics` and `inventory_management`. Each has a short `description` (shown up front) and long `content` (the tables and the business rules, loaded on demand)

**1. The skills, and the tool that loads one.**

```python
import operator
from typing import Annotated

SKILLS = {
    "sales_analytics": {
        "description": "Customers, orders and revenue",
        "allowed": True,
        "content": "Tables: customers(name, tier), orders(customer, status, total).\n"
                   "Rules: a high-value order is above 1000. "
                   "Revenue counts only completed orders.",
    },
    "inventory_management": {
        "description": "Products, warehouses and stock",
        "allowed": True,
        "content": "Tables: products(name, reorder_point), stock(product, quantity).\n"
                   "Rules: reorder when the quantity is at or below reorder_point.",
    },
}

def allowed_skills() -> dict:
    """The skills that are switched on."""
    return {name: skill for name, skill in SKILLS.items() if skill["allowed"]}

class SkillState(AgentState):
    skills_loaded: Annotated[list[str], operator.add]     # the reducer adds to the list

@tool
def load_skill(skill_name: str, runtime: ToolRuntime) -> Command:
    """Load the full instructions of one skill, by its exact name."""
    skill = allowed_skills().get(skill_name)
    if skill is None:                                     # unknown, or switched off
        names = ", ".join(allowed_skills())
        return answer_and_update(runtime, f"No skill {skill_name!r}. Available: {names}")
    return answer_and_update(runtime, skill["content"], skills_loaded=[skill_name])
```

- **`load_skill(skill_name)` is the whole mechanism:** it puts the skill's text into the chat as a tool result
- It also writes the name to `skills_loaded`. The rule below needs that
- **Refuse helpfully** (*added by Claude*). The answer names the skills that exist, so a model that guessed a name can retry
  - In the class run with a real model, the names were removed from the docstring. It asked for `refund_and_cancellation_policy`: a skill that does not exist. With the names listed, it asked for `refund_policy`
- **A skill can steer tool use.** Its text can say which registered tool to call next, and in what order. The class's refund skill pointed to a `process_refund` tool

**2. A middleware that lists the skills.**

```python
from langchain.agents.middleware import AgentMiddleware

def skill_list() -> str:
    lines = [f"- {name}: {s['description']}" for name, s in allowed_skills().items()]
    return "Skills you can load with load_skill:\n" + "\n".join(lines)

class SkillMiddleware(AgentMiddleware):
    state_schema = SkillState
    tools = [load_skill]                                  # comes with the middleware

    def wrap_model_call(self, request, handler):
        prompt = f"{request.system_prompt or ''}\n\n{skill_list()}".strip()
        return handler(request.override(system_prompt=prompt))

print(skill_list())
```

```output
Skills you can load with load_skill:
- sales_analytics: Customers, orders and revenue
- inventory_management: Products, warehouses and stock
```

- **Why a middleware builds the list:** names typed into the tool's docstring need an edit for every new skill. The middleware builds the list from the registry on every call
- It brings its own tool and its own state key, so one line gives any agent these skills
- **The list is sent on every call.** Only names and descriptions, so it stays small
  - Class estimate: 20–30 tokens per skill, about 2,000 for 100 skills. *Checked:* 100 short descriptions came to about 1,700 tokens
  - The full content costs tokens only after it is loaded

### Make loading a rule, not a request

- Basic skills rely on **prompting, not hard rules**: the model may skip `load_skill` and guess
- A tool can insist. Here `write_sql_query` reads `skills_loaded` and refuses to work without the skill:

```python
@tool
def write_sql_query(query: str, skill: str, runtime: ToolRuntime) -> str:
    """Save a SQL query. Name the skill whose tables it uses."""
    if skill not in runtime.state.get("skills_loaded", []):
        return f"Error: load the {skill!r} skill first."
    return "Query saved."

sql_agent = create_agent("openai:gpt-5-mini", tools=[write_sql_query],
                         middleware=[SkillMiddleware()], checkpointer=InMemorySaver(),
                         system_prompt="You write SQL for the company's databases.")

def ask(text, thread_id):
    return sql_agent.invoke({"messages": [("user", text)]},
                            {"configurable": {"thread_id": thread_id}})

result = ask("Show me all high-value orders", "sql-1")
show(result["messages"])
print("loaded:", result["skills_loaded"])
print("two skills in one reply:", ask("Load both skills", "sql-2")["skills_loaded"])
```

```output
human   Show me all high-value orders
ai      -> write_sql_query(SELECT * FROM orders WHERE value = 'high', sales_analytics)
tool    Error: load the 'sales_analytics' skill first.
ai      -> load_skill(sales_analytics)
tool    Tables: customers(name, tier), orders(customer, status, total).
Rules: a high-value order is above 1000. Revenue counts only completed orders.
ai      -> write_sql_query(SELECT * FROM orders WHERE total > 1000, sales_analytics)
tool    Query saved.
ai      SELECT * FROM orders WHERE total > 1000
loaded: ['sales_analytics']
two skills in one reply: ['sales_analytics', 'inventory_management']
```

- The first query guessed a column that doesn't exist. The refusal sent the model to `load_skill`, and the second query uses the real column and the company's rule
- **The constraint is enforced in code, not just suggested in the prompt**
- The skill's text now stands in the chat, so the next sales question needs no second load
- **The list must add up.** In the last line, the reducer `operator.add` collected both names
- **A real bug in the class code, and in the docs tutorial:** the tool returns `"skills_loaded": [skill_name]` without a reducer, which **replaces** the list. After loading sales and then inventory, a sales query was **refused** (checked with both)

> [!WARNING]
> **Don't repair that bug inside the tool**, with `runtime.state["skills_loaded"] + [skill_name]` and no reducer. When the model loads two skills in one reply, both calls write the same key and the run ends with `InvalidUpdateError` (checked).

### An on/off switch per skill

- The class idea: give each skill an `allowed` flag, so it can be switched off. The class compared it to switching a skill or connector off in Claude's settings; how Claude does it inside is not public

```python
SKILLS["inventory_management"]["allowed"] = False         # switched off, no rebuild
print(skill_list())
print()
show(ask("What should we reorder?", "sql-3")["messages"])
SKILLS["inventory_management"]["allowed"] = True
```

```output
Skills you can load with load_skill:
- sales_analytics: Customers, orders and revenue

human   What should we reorder?
ai      -> load_skill(inventory_management)
tool    No skill 'inventory_management'. Available: sales_analytics
ai      I can't help with stock right now. I can answer questions about orders and revenue.
```

- **Hide it *and* refuse it** (*added by Claude*). The list leaves the skill out, but a model can still ask for it by name. So `load_skill` refuses too
- `allowed_skills()` runs on every call, so the switch works at once. A skill that is already in the chat stays there
- In a real app the flag can come from a database or a per-user setting. Read it per request, and key it by user when users differ (*added by Claude*)

### Skills that bring tools

- Idea (docs): loading a skill should also give the agent new tools. Loading `database_admin` adds `backup`, `restore`, `migrate`
- **The working way:** register **all** tools at `create_agent(...)`, and **show only the tools whose skill is loaded**:

```python
@tool
def order_stock(product: str, quantity: int) -> str:
    """Order new stock."""
    return f"Ordered {quantity} x {product}"

NEEDS_SKILL = {"order_stock": "inventory_management"}     # tool -> the skill that brings it

@wrap_model_call
def show_skill_tools(request, handler):
    loaded = request.state.get("skills_loaded", [])
    visible = [t for t in request.tools
               if t.name not in NEEDS_SKILL or NEEDS_SKILL[t.name] in loaded]
    print("   the model sees:", ", ".join(t.name for t in visible))
    return handler(request.override(tools=visible))

stock_agent = create_agent("openai:gpt-5-mini", tools=[write_sql_query, order_stock],
                           middleware=[SkillMiddleware(), show_skill_tools])
result = stock_agent.invoke({"messages": [("user", "Laptops are low, order 10 more")]})
print("agent:", result["messages"][-1].text)
```

```output
   the model sees: load_skill, write_sql_query
   the model sees: load_skill, write_sql_query, order_stock
   the model sees: load_skill, write_sql_query, order_stock
agent: Done: 10 laptops are on order.
```

- The first call loaded the skill, and `order_stock` appeared from the second call on
- Hidden is not refused here either (14.2): a model that named `order_stock` too early could run it (checked). Guard such a tool like `write_sql_query`, with a look at `skills_loaded`
- **The notebook's demo does not do this.** `load_skill_with_tools` builds the `new_tools` list and never uses it

### Long chats can lose a skill

- `SummarizationMiddleware` ([Chapter 7](07-middleware.md), 7.5) swaps old messages for a summary. The skill's text goes with them, but `skills_loaded` still says "loaded"
- Then the model works without the rules, and nothing tells you. **Fix:** put the text back when it is missing

```python
from langchain.agents.middleware import SummarizationMiddleware

@wrap_model_call
def keep_loaded_skills(request, handler):
    """Put a loaded skill back into the prompt when its text has left the chat."""
    chat = "\n".join(m.text for m in request.messages)
    loaded = request.state.get("skills_loaded", [])
    lost = [name for name, skill in allowed_skills().items()
            if name in loaded and skill["content"] not in chat]
    print("   loaded:", loaded, "| missing from the chat:", lost)
    texts = [SKILLS[name]["content"] for name in lost]
    prompt = "\n\n".join([request.system_prompt or "", *texts])
    return handler(request.override(system_prompt=prompt))

short_memory = SummarizationMiddleware(model="openai:gpt-5-nano",
                                       trigger=("messages", 6), keep=("messages", 2))
sql_agent = create_agent("openai:gpt-5-mini", checkpointer=InMemorySaver(),
                         middleware=[SkillMiddleware(), short_memory, keep_loaded_skills])
for text in ("Which tables hold our sales?", "And which columns?", "What is our revenue?"):
    print("user: ", text)
    print("agent:", ask(text, "sql-4")["messages"][-1].text)
```

```output
user:  Which tables hold our sales?
   loaded: [] | missing from the chat: []
   loaded: ['sales_analytics'] | missing from the chat: []
agent: customers and orders.
user:  And which columns?
   loaded: ['sales_analytics'] | missing from the chat: []
agent: customers has name and tier. orders has customer, status and total.
user:  What is our revenue?
   loaded: ['sales_analytics'] | missing from the chat: ['sales_analytics']
agent: SELECT SUM(total) FROM orders WHERE status = 'completed'
```

- The limits are tiny here, so the summary comes with the third question. The skill's text was gone, and the middleware put it into the system prompt. So the model still has the tables and the rules
- The same helps when you trim old messages

### Other shapes

| Dimension | Options |
|---|---|
| **Storage** | In memory (this project), files on disk (the Claude Code approach, skills as directories), remote (S3, a database, Notion, an API) |
| **Discovery** | List in the system prompt (this project), scan the file system, a registry service, or a `list_skills` tool |
| **Loading** | One load (this project), paginated for large skills, search inside a skill, or hierarchical (overview first, then drill in) |

- **Size guide** (the docs call it uncalibrated, so measure your own):
  - under about **1K tokens**, put it straight in the system prompt (and benefit from prompt caching)
  - **1 to 10K:** load it on demand
  - **over 10K:** paginate or search inside the skill
- **Hierarchical skills:** loading `data_science` could surface `pandas_expert` and `visualization`
- A skill can also bring **few-shot examples**, such as sample queries that fit the question, next to its tables (docs)
- **Ready-made:** Deep Agents' `SkillsMiddleware` reads skills from a folder ([Deep Agents, Chapter 2](../deep-agents/02-deep-agents-middleware.md), 2.2)

### Skill or RAG?

- Both fetch text only when it is needed. The docs even call skills a form of RAG: each skill is one unit, fetched by its name
- **A skill** is one named block that the model loads whole. It fits procedures and rules
- **RAG** searches a large body of facts, cut into chunks, for the few that match the question ([Deep Agents, Chapter 1](../deep-agents/01-retrieval-and-rag.md))
- **Combine them:** a skill that says *how* to answer (search first, cite the section), with retrieval as a tool

## 14.5 Pattern 4: router

```mermaid
flowchart TD
    Q([Query]) --> C[Classify<br/>structured output]
    C -->|Send| G[GitHub agent]
    C -->|Send| N[Notion agent]
    C -->|Send| S[Slack agent]
    G --> M[Merge with reducer]
    N --> M
    S --> M
    M --> Y[Synthesise answer]
```

- A **classification step** sends a query to specialised agents **in parallel**, and a **synthesis step** combines the answers. It suits distinct **verticals**
- The router decomposes the query. Zero or more agents run **at the same time**. One response comes back
- **Router against subagents:** a router is a dedicated classification step, often **one structured-output call**, and keeps no conversation. A supervisor is a full agent that decides turn by turn
  - Use a router for clear categories and explicit parallelism, a supervisor for flexible orchestration
- The project: a **GitHub agent**, a **Notion agent** and a **Slack agent**. Asked "How do I authenticate API requests?", the router writes one sub-question per source
- **Three agents defined are not yet a multi-agent system.** It becomes one only when a workflow connects them: here, the graph below. Class trap: most people answer "yes, there are three agents"
- **Why LangGraph here:** the entry point is a plain function (`classify_query`), not an agent

### Three state shapes

```python
from typing_extensions import TypedDict

class AgentInput(TypedDict):          # what each specialist receives
    query: str

class AgentOutput(TypedDict):         # what each returns
    source: str
    result: str

class Classification(TypedDict):      # one routing decision
    source: Literal["github", "notion", "slack"]
    query: str

class RouterState(TypedDict):
    query: str
    classifications: list[Classification]
    results: Annotated[list[AgentOutput], operator.add]  # reducer collects parallel results
    final_answer: str
```

- Import `TypedDict` from **`typing_extensions`**. *Checked on Python 3.11:* with `typing.TypedDict`, Pydantic stops with "Please use `typing_extensions.TypedDict` instead of `typing.TypedDict` on Python < 3.12"
- `Literal` turns an invented source into an error right away (checked)

### The specialists and the graph

- Three small agents, each with its own search tool. The tools return fixed text, as in the class project. Real ones can come from MCP servers ([Chapter 12](12-mcp-in-langchain.md))

```python
FACTS = {"github": "src/auth.py expects a token in the Authorization header",
         "notion": "API guide: create a token under Settings. It lasts 30 days",
         "slack": "#api: the old API keys stop working in March"}
DOWN = set()                                               # sources that don't answer now

def specialist(source: str):
    @tool(f"search_{source}", description=f"Search {source}.")
    def search(query: str) -> str:
        if source in DOWN:
            raise TimeoutError(f"{source} does not answer")
        return FACTS[source]

    return create_agent("openai:gpt-5-mini", tools=[search], name=source,
                        system_prompt=f"Answer from {source} only. Search first.")

AGENTS = {source: specialist(source) for source in FACTS}
```

**The nodes:** classify, one node per specialist, and synthesise.

```python
from langgraph.errors import GraphBubbleUp
from langgraph.types import Send
from pydantic import BaseModel

class ClassificationResult(BaseModel):
    """The sources that can help, with one question for each."""
    classifications: list[Classification]

router_model = init_chat_model("openai:gpt-5-nano")        # small and cheap
CLASSIFY_PROMPT = ("Pick the sources that can help: github (code), notion (documents), "
                   "slack (discussions). Pick none if no source fits.")
SYNTHESIS_PROMPT = ("Answer the question from the results. Don't repeat yourself. "
                    "Say so when sources disagree or are missing. "
                    "If there are no results, say what you can help with.")

def classify_query(state: RouterState) -> dict:
    structured = router_model.with_structured_output(ClassificationResult)
    result = structured.invoke([("system", CLASSIFY_PROMPT), ("user", state["query"])])
    return {"classifications": result.classifications}

def route_to_agents(state: RouterState) -> list[Send] | str:
    if not state["classifications"]:                       # "hi", or nothing in scope
        return "synthesize"
    asks = {c["source"]: c["query"] for c in state["classifications"]}  # each source once
    return [Send(source, {"query": query}) for source, query in asks.items()]

def specialist_node(source: str):
    def node(state: AgentInput) -> dict:
        try:
            result = AGENTS[source].invoke({"messages": [("user", state["query"])]})
            text = result["messages"][-1].text
        except GraphBubbleUp:                              # a pause is not an error
            raise
        except Exception as error:                         # one dead source, not a dead run
            text = f"no answer ({type(error).__name__})"
        return {"results": [{"source": source, "result": text}]}
    return node

def synthesize_results(state: RouterState) -> dict:
    results = [f"{r['source']}: {r['result']}" for r in state["results"]]
    text = "\n".join([f"Question: {state['query']}", "Results:", *results])
    reply = router_model.invoke([("system", SYNTHESIS_PROMPT), ("user", text)])
    return {"final_answer": reply.text}
```

- **Classify** uses structured output, not text parsing. Irrelevant sources are simply left out
- **Use a small, cheap model to classify.** It runs on every request (class)
- **`Send(node, payload)` fans out.** Returning several `Send` objects makes LangGraph run those nodes at once, each receiving **only** its own narrow input (`AgentInput`), not the whole router state
- **`Command(goto=agent)`** routes to **one** agent. `[Send(...), ...]` fans out to several

**The graph**, and a question for it:

```python
from langgraph.graph import END

builder = (StateGraph(RouterState)
           .add_node("classify", classify_query)
           .add_node("synthesize", synthesize_results)
           .add_edge(START, "classify")
           .add_conditional_edges("classify", route_to_agents, [*AGENTS, "synthesize"])
           .add_edge("synthesize", END))
for source in AGENTS:
    builder.add_node(source, specialist_node(source)).add_edge(source, "synthesize")
workflow = builder.compile()

def run_router(query):
    result = workflow.invoke({"query": query})
    print("question:", query)
    for c in result["classifications"]:
        print(f"   ask {c['source']}: {c['query']}")
    for r in result["results"]:
        print(f"   {r['source']} says: {r['result']}")
    print("answer:", result["final_answer"])

run_router("How do I authenticate API requests?")
```

```output
question: How do I authenticate API requests?
   ask github: Which code checks API requests?
   ask notion: How do I get access to the API?
   github says: The Authorization header must hold a token (src/auth.py).
   notion says: Create a token under Settings.
answer: Create a token under Settings and send it in the Authorization header.
```

- Slack was left out, and GitHub and Notion got a question of their own
- **Synthesize** waits for every dispatched branch, and gets the original query, so the answer addresses what was asked
- This took 6 model calls: 1 to classify, 2 for each specialist, 1 to synthesise (checked)
  - With a single source there is nothing to combine. Return its answer as it is (unless it failed), and you save the last call

### When nothing matches: "hi"

- The classifier keeps no conversation and has no "just answer" option. A supervisor answers "hi" itself ([Chapter 13](13-multi-agent-systems-and-subagents.md), 13.6)
- So `route_to_agents` has a **fallback** (*added by Claude*): with nothing picked, it goes straight to synthesis

```python
run_router("hi")
```

```output
question: hi
answer: Hello! Ask me about our code, documents or discussions.
```

- Without the fallback, the graph **stopped after classify** with **no `final_answer`** (checked). A caller that reads it gets a `KeyError`

### When a source fails

```python
DOWN.add("notion")                      # Notion stops answering
run_router("How do I authenticate API requests?")
DOWN.clear()
```

```output
question: How do I authenticate API requests?
   ask github: Which code checks API requests?
   ask notion: How do I get access to the API?
   github says: The Authorization header must hold a token (src/auth.py).
   notion says: no answer (TimeoutError)
answer: Send a token in the Authorization header. Notion could not tell me how to get one.
```

- The `except` in `specialist_node` turns the error into a result, so GitHub's answer survives. The synthesis prompt asks to name what is missing
- Without it, one `TimeoutError` ends the whole run (checked)
- **Don't swallow a pause.** An approval inside a specialist is an exception too. With only `except Exception`, it came back as "no answer (GraphInterrupt)", and nobody was asked (checked). `GraphBubbleUp` lets it through
- To try again before giving up, add `ToolRetryMiddleware` to the specialist ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.5)

### The reducer gotcha

- **Any state key written by more than one parallel node needs its own reducer.** Here that is `results`. It is the same thing `add_messages` does for `messages`
- *Checked:* with a plain `list[AgentOutput]`, the run stops with `InvalidUpdateError: At key 'results': Can receive only one value per step. Use an Annotated key to handle multiple values`
- The class README says the notebook found this error while verifying its own router

### Stateless and stateful routers

| Approach | Behaviour |
|---|---|
| **Stateless** | Each request routed alone, no memory |
| **Stateful, tool wrapper** | The stateless router becomes a **tool** of a conversational agent that has a checkpointer |
| **Stateful, full persistence** | The router itself holds message history. More complexity |

- **The tool wrapper is recommended.** The agent handles memory, the router stays a clean reusable step:

```python
@tool
def search_knowledge_base(query: str) -> str:
    """Search GitHub, Notion and Slack. Needs a complete question."""
    return workflow.invoke({"query": query})["final_answer"]

conversational_agent = create_agent("openai:gpt-5-mini", tools=[search_knowledge_base],
                                    system_prompt="Answer questions about our company.",
                                    checkpointer=InMemorySaver())
config = {"configurable": {"thread_id": "kb-1"}}
for text in ("How do I authenticate API requests?", "And how long does it last?"):
    result = conversational_agent.invoke({"messages": [("user", text)]}, config)
show(result["messages"])
```

```output
human   How do I authenticate API requests?
ai      -> search_knowledge_base(How do I authenticate API requests?)
tool    Create a token under Settings and send it in the Authorization header.
ai      Create a token under Settings and send it in the Authorization header.
human   And how long does it last?
ai      -> search_knowledge_base(How long does an API token last?)
tool    An API token lasts 30 days.
ai      It lasts 30 days. Then create a new one.
```

- The router can't know what "it" is. The agent can, so it sends a complete question. The tool's description asks for that
- The agent can also answer "hi" on its own, without the router
- Full persistence needs custom history handling, and conversations feel disjointed if agents have different tones. Consider handoffs or subagents first

> [!IMPORTANT]
> **🏭 In production**
> - **Cap the fan-out.** Every picked source is a whole agent run. With many sources, cut the list in `route_to_agents`, for example `list(asks.items())[:3]`
> - **Keep the sources' descriptions apart** and test them with real questions. Overlapping descriptions send a question to the wrong place, or to everyone
> - *Added by Claude.*

## 14.6 Pattern 5: custom workflow

- A LangGraph graph you design by hand: sequential steps, branches, loops, parallel runs. It mixes **deterministic code** with **agents**, and can embed any other pattern as a node
- **There is no separate API.** It is the same `StateGraph`, `START` and `END` used everywhere above. The router is itself a custom workflow
- **Use it when** the other four do not fit, or you want deterministic and agentic steps together: classify then route, or fixed steps around an agent

### The agent itself as a node

- `create_agent` returns a compiled graph, so it can be added directly. It then runs as a **subgraph**, and its middleware goes with it: approvals, summaries, PII redaction, retries and your own hooks (docs)
- Here plain code answers small talk, and an agent handles email. Sending needs an approval:

```python
import re

from langchain.agents.middleware import HumanInTheLoopMiddleware

@tool
def send_email(to: str, body: str) -> str:
    """Send an email."""
    return f"Sent to {to}"

approval = HumanInTheLoopMiddleware(interrupt_on={"send_email": True},
                                    interrupt_mode="per_call")
email_agent = create_agent("openai:gpt-5-mini", tools=[send_email],
                           middleware=[approval], name="email_agent")

def small_talk(state: AgentState) -> dict:                 # plain code, no model
    return {"messages": [AIMessage("Hello! I can write your email.")]}

def route(state: AgentState) -> str:
    words = re.findall(r"\w+", state["messages"][-1].text.lower())      # whole words
    return "email_agent" if "email" in words else "small_talk"

office = (StateGraph(AgentState)                           # has the agent's `messages` key
          .add_node("email_agent", email_agent)            # the agent itself, no wrapper
          .add_node("small_talk", small_talk)
          .add_conditional_edges(START, route, ["email_agent", "small_talk"])
          .compile(checkpointer=InMemorySaver()))          # saves the paused run
```

```python
config = {"configurable": {"thread_id": "office-1"}}

def send(message):
    return office.invoke(message, config, version="v2")

print("hi ->", send({"messages": [("user", "hi")]}).value["messages"][-1].text)

pause = send({"messages": [("user", "Send Bob an email: Friday works")]}).interrupts[0]
print("waiting:", pause.value["name"], pause.value["args"])

result = send(Command(resume={pause.id: {"type": "approve"}}))
print("done:", result.value["messages"][-1].text)
```

```output
hi -> Hello! I can write your email.
waiting: send_email {'to': 'Bob', 'body': 'Friday works.'}
done: I told Bob that Friday works.
```

- "hi" cost no model call (checked). That is the point of mixing code and agents
- `re.findall(r"\w+", ...)` finds "email" in "email:" too. A plain `split()` keeps the colon, and this message would have gone to small talk (checked)
- The agent's pause reached the caller of the **outer** graph. The answer goes in by the pause's id ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.11)
- The outer graph needs the checkpointer. *Checked:* without one, resuming fails with "Cannot use Command(resume=...) without checkpointer"

**Two ways to put an agent in a graph:**

| | Agent as the node (above) | Agent called inside a node function |
|---|---|---|
| **When** | The graph has the agent's `messages` key | The graph has its own state shape, as in 14.5 and below |
| **What the agent gets** | The whole chat, every time | Only what you pass in. It starts fresh, unless it has `checkpointer=True` (13.6) |
| **Its streaming** | Reaches the caller with `subgraphs=True` ([Chapter 13](13-multi-agent-systems-and-subagents.md), 13.6) | The same |

### Three kinds of node: a cinema help desk

- The question goes through **`rewrite_query`** (one model call), **`search_notes`** (plain code) and **`call_agent`** (an agent with a tool)

```python
NOTES = ["Refunds: in full until 2 hours before the show, then 50% credit.",
         "Parking: free for 3 hours with a cinema ticket.",
         "Dune: 2 h 46 min, rated PG-13."]

class HelpState(TypedDict):
    question: str
    search_words: str
    notes: list[str]
    answer: str

class SearchWords(BaseModel):
    """Words to look for in the notes."""
    search_words: str

@tool
def get_showtimes(movie: str) -> str:
    """Today's showtimes of a movie."""
    return f"{movie}: 19:00 and 22:15"

guest_agent = create_agent("openai:gpt-5-mini", tools=[get_showtimes],
                           system_prompt="Answer from the notes. Use a tool for live data.")

def rewrite_query(state: HelpState) -> dict:               # a model node
    structured = router_model.with_structured_output(SearchWords)
    prompt = "Turn the question into search words. Topics: refunds, parking, movies."
    result = structured.invoke([("system", prompt), ("user", state["question"])])
    return {"search_words": result.search_words}

def search_notes(state: HelpState) -> dict:                # plain code, no model
    wanted = set(re.findall(r"\w+", state["search_words"].lower()))
    return {"notes": [n for n in NOTES if wanted & set(re.findall(r"\w+", n.lower()))]}

def call_agent(state: HelpState) -> dict:                  # a whole agent, with a tool
    text = f"Notes: {state['notes']}\nQuestion: {state['question']}"
    result = guest_agent.invoke({"messages": [("user", text)]})
    return {"answer": result["messages"][-1].text}

help_desk = (StateGraph(HelpState)
             .add_sequence([rewrite_query, search_notes, call_agent])
             .add_edge(START, "rewrite_query")
             .compile())
```

```python
question = {"question": "Can I still return my ticket for Dune tonight?"}
for step in help_desk.stream(question, stream_mode="updates"):
    for node, change in step.items():
        print(node, "->", change)
```

```output
rewrite_query -> {'search_words': 'refunds'}
search_notes -> {'notes': ['Refunds: in full until 2 hours before the show, then 50% credit.']}
call_agent -> {'answer': 'Yes, until 17:00. That is 2 hours before the 19:00 show.'}
```

- **Model node:** turns the guest's words into search words. The question itself never says "refund". Its own words find only the parking and the Dune note (checked)
- **Deterministic node:** plain code, the same result every time, no model
- **Agent node:** reasons over the found notes, and can still call a tool for live data. Here it looked up the showtimes
- Three model calls in all (checked)
- **Real retrieval** replaces the word search with embeddings and a vector store: [Deep Agents, Chapter 1](../deep-agents/01-retrieval-and-rag.md)

> [!WARNING]
> **Two traps from the class notebook (both checked)**
> - It uses `DeterministicFakeEmbedding`, so the pipeline runs with no API key. Those embeddings are random: "Can I get a refund?" found a Dune showtimes line first. **Never judge retrieval quality with them**
> - Its rewrite is `q.replace("it", "the movie")`. That also changes the letters inside words: "with" became "wthe movieh". Match whole words, or ask a model

## 14.7 Choosing a pattern

| | Subagents | Handoffs | Skills | Router |
|---|---|---|---|---|
| **Who talks to the user** | The supervisor | The active step or agent | The one agent | The synthesis step |
| **Work in parallel** | Yes | No | Partly | Yes |
| **Several experts in a row** (*multi-hop*) | Yes | Yes | Yes | No |
| **Steps that must come in order** | | Yes | | |
| **Big context per domain** | Yes | | | Yes |
| **A separate team per part** | Yes | No | Yes | Partly |
| **Best for** | Many domains, central control | Sequential steps with the user | Many specialities, load on demand. Simple, focused tasks | Several sources, one answer |

- An empty cell means: possible, but no reason to pick that pattern
- **Mixed fixed and agentic steps:** a **custom workflow**. There you decide all of this yourself
- **Patterns combine freely.** A subagent can be a router inside. A handoff stage can use skills to manage its own context. **Pick per sub-problem, not once for the whole system**

### What each pattern costs

- *Checked:* the same two jobs, built in all four patterns with a scripted model. Counted are the model calls, and the tokens sent to the model
  - **"Buy a coffee"** needs one tool. **"Compare Python, JS and Rust"** needs three guides of about 2,000 tokens each

| | Subagents | Handoffs | Skills | Router |
|---|:-:|:-:|:-:|:-:|
| Calls: buy a coffee | 4 | 3 | 3 | 3 |
| Calls: buy another one | 4 | 2 | 2 | 3 |
| Calls: compare three topics | 5 | 4 | 2 | 5 |
| Tokens: compare three topics | 8,200 | 10,300 | 6,500 | 8,000 |
| Tokens: one more question after that | 1,900 | 4,600 | 6,400 | no memory |

- **Subagents** cost one extra call, because the result **flows back through the main agent**. That is the price of central control. Later questions stay cheap
- **Handoffs and skills** are **stateful**. The active step or the loaded skill is still there, so buying again takes 2 calls instead of 4 (subagents) or 3 (router)
- **Skills are cheap for the comparison and the most expensive afterwards.** All three guides stay in the chat, and every later call carries them
- **Handoffs** ask one expert after the other, and the history grows at every step
- **The router** pays its classification call every time. The 3 calls need a router that returns a single source's answer as it is. The graph in 14.5 makes 4
- **The answers' length matters.** Here each expert answers in about 500 tokens. With about 45, all four need 6,400 to 7,200 tokens for the comparison
  - The last row keeps its order: 400, 2,500 and 6,400

**The docs count the same requests.** Their pictures for one request, "Buy coffee":

![Subagents, 4 calls (LangChain docs): the main agent decides (1), calls the coffee subagent, which decides (2), runs buy_coffee and answers (3), then the main agent answers the user (4)](images/oneshot-subagents.png)

![Handoffs, 3 calls (LangChain docs): the main agent hands off with transfer_to_coffee_agent (1); the coffee agent calls buy_coffee (2) and answers the user directly (3)](images/oneshot-handoffs.png)

![Skills, 3 calls (LangChain docs): one agent loads the coffee skill (1), calls buy_coffee with that context (2), and answers (3)](images/oneshot-skills.png)

![Router, 3 calls (LangChain docs): a router LLM picks the coffee agent (1); the coffee agent calls buy_coffee (2) and answers (3)](images/oneshot-router.png)

**Three topics at once: "Compare Python, JS and Rust"** (each topic has about 2K tokens of documentation):

![Subagents, 5 calls, about 9K tokens (LangChain docs): the main agent (1K) fans out in parallel to Python, JS and Rust subagents (2K each), then writes the comparison (2K)](images/multidomain-subagents.png)

![Handoffs, 7+ calls, about 14K+ tokens (LangChain docs): the main agent hands to the Python agent, which hands to JS, which hands to Rust, two calls each, one after another](images/multidomain-handoffs.png)

![Skills, 3 calls, about 15K tokens (LangChain docs): one agent loads all three skills (+6K); its second and third calls each carry 7K tokens](images/multidomain-skills.png)

![Router, 5 calls, about 9K tokens (LangChain docs): a router LLM (1K) fans out in parallel to three agents (2K each); a synthesis LLM combines them (2K)](images/multidomain-router.png)

- **Why two of their numbers are higher:** their handoff agents make two calls each, here each one hands over at once. Their skills agent makes a third call, here it answers right after loading
- The docs say subagents use 67% fewer tokens than skills here. Their own figures, 9K against 15K, make it 40%

> [!IMPORTANT]
> **🏭 In production**
> - Most production systems are a **custom workflow** with one or two agentic steps, not a fully autonomous swarm
> - Measure your own case before you choose: count calls and tokens per request ([Chapter 13](13-multi-agent-systems-and-subagents.md), 13.6)
> - *Added by Claude.*

### A decision path you can say out loud (*added by Claude*)

```mermaid
flowchart TD
    S["New use case"] --> A{"One domain, &lt; ~10 tools?"}
    A -- yes --> SA["Single agent + middleware<br/>(Ch 1–11)"]
    A -- no --> B{"Fixed order of steps?"}
    B -- yes --> CW["Custom workflow<br/>(code steps + 1–2 agent steps)"]
    B -- no --> C{"User talks to one specialist<br/>for several turns?"}
    C -- yes --> H["Handoffs"]
    C -- no --> D{"Independent parts that can run<br/>in parallel, each with big context?"}
    D -- yes --> SU["Subagents (supervisor)"]
    D -- no --> E{"Mainly about which<br/>instructions to load?"}
    E -- yes --> SK["Skills"]
    E -- no --> R["Router"]
```

- Start at the top every time; most answers stop at "single agent" or "custom workflow"
- Moving down the tree adds model calls, latency and debugging cost: justify each step with a measured problem (tool-choice errors, context overflow, slow serial calls)
- In an interview, name the **signal** that pushed you to the next pattern, not just the pattern

### Questions from the class

- **Is a handoff just dynamic prompting?** Mechanically, yes: the prompt and tools are chosen from state on each call
  - Class answer: "Could the implementation be better in LangChain? Yes. Is this the right way of doing handoff? Yes"
- **Skills or a config file?** Skills are just instructions. Use them for complex or repeated jobs you don't want to explain again, such as a code-review skill. Simple switches can stay in config

## 14.8 Interview corner

**What interviewers listen for:** you can match a **pattern to a problem** (handoffs for sequential steps with the user, router for parallel sources, skills for many specialities), and you explain the cost of each.

### 🟢 Basic

<details class="qa"><summary>1. How do handoffs differ from subagents?</summary>

- In handoffs one agent changes its prompt and tools from state, and talks to the user directly. In subagents a supervisor calls other agents as tools and the user only talks to the supervisor
- *Stronger answer:* handoffs have no live routing reasoning, state decides

</details>

<details class="qa"><summary>2. How does a handoff step change?</summary>

- A tool returns a `Command` updating `current_step` plus a `ToolMessage`. Middleware reads the step on the next model call and swaps prompt and tools
- *Stronger answer:* tools decide state, state decides configuration

</details>

<details class="qa"><summary>3. Why can middleware not add a new tool at run time?</summary>

- It can, but not with `wrap_model_call` alone. The model then sees a tool that the agent can't run, and LangChain stops with an error
- A second hook, `wrap_tool_call`, must hand over the tool when it is called ([Chapter 7](07-middleware.md), 7.4)
- *Stronger answer:* for a fixed set of steps you don't need this. Register every tool up front and show only the ones of the current step

</details>

<details class="qa"><summary>4. What must a handoff between separate agents pass on?</summary>

- The tool call that triggered it and a `ToolMessage` that answers it, not the whole history, and `graph=Command.PARENT` to redirect the outer graph
- *Stronger answer:* copy only the handoff call. If the model also called another tool in that reply, copying the whole `AIMessage` leaves that call unanswered. Facts for the next agent go into the tool's arguments

</details>

### 🟡 Intermediate

<details class="qa"><summary>5. What are skills, and how do they save context?</summary>

- Short descriptions in the prompt, full content loaded through a tool only when needed
- *Stronger answer:* the first load costs a round trip, it relies on prompting unless you enforce it in state, and in a long chat a summary can remove the loaded text (14.4)

</details>

<details class="qa"><summary>6. How do you enforce "load the skill first"?</summary>

- Track loaded skills in state and make the tool refuse otherwise
- *Stronger answer:* a plain list key gets replaced, not appended. Use a reducer. Appending inside the tool crashes when two skills are loaded in one reply

</details>

<details class="qa"><summary>7. Why does a parallel router need a reducer?</summary>

- Two branches write the same key in one step, and LangGraph cannot merge them without one
- *Stronger answer:* it raises `InvalidUpdateError` otherwise

</details>

### 🔴 Senior

<details class="qa"><summary>8. How do you give a router memory?</summary>

- Wrap the stateless router as a tool of a conversational agent with a checkpointer
- *Stronger answer:* the agent also turns "how long does it last?" into a complete question, which a router alone can't do

</details>

<details class="qa"><summary>9. When would you build a custom workflow?</summary>

- When the four patterns do not fit, or you need deterministic and agentic steps together
- *Stronger answer:* the router is itself a custom workflow

</details>

<details class="qa"><summary>10. Which pattern for repeated requests?</summary>

- Handoffs or skills, since they are stateful and skip re-routing or re-loading
- *Stronger answer:* that saves calls, not always tokens. Large skills stay in the chat: 6,400 tokens for the next question, against 1,900 with subagents (14.7)

</details>

<details class="qa"><summary>11. Customer support needs: verify warranty, classify the issue, then resolve. Which pattern and why?</summary>

- Handoffs: a state machine where each step unlocks the next and the agent talks to the user throughout
- *Stronger answer:* one agent with step middleware, `Command` updates plus a `ToolMessage`, a checkpointer, and a "go back" tool. Hide the other steps' tools, and refuse them when the model names one anyway

</details>

<details class="qa"><summary>12. A teammate says "we have a multi-agent system: three agents in <code>agents.py</code>". What do you check?</summary>

- Whether anything connects them: a supervisor with agents as tools, handoff state, or a router graph. Three agents alone are three separate agents
- Who talks to the user, how control passes, and what state flows between them
- Whether one agent with good tools would do ([Chapter 13](13-multi-agent-systems-and-subagents.md), 13.1)
- *Stronger answer:* name the pattern and the signal that justified it (tool confusion, context size, parallel work), and show a trace of one request

</details>

<details class="qa"><summary>13. Add Claude-style skills, with an on/off switch, to a company assistant. How?</summary>

- A registry: name, short description, long content, and an `allowed` flag, per user if needed
- A middleware that lists only allowed names and descriptions on every call. A `load_skill` tool that returns the content, and refuses switched-off or unknown names while listing the valid ones (14.4)
- Skill text can name the tools to call next. Track loaded skills in state, with a reducer, if tools depend on them
- *Stronger answer:* measure the token cost of the list, and log which skills load per request so unused ones can be retired

</details>

<details class="qa"><summary>14. Skill or RAG for a 200-page policy manual?</summary>

- RAG: split the manual into chunks, embed them, retrieve the few most similar chunks per question. It fits a large body of facts ([Projects, Chapter 3](../projects/03-meridian-ai-learner.md), 3.4)
- A skill fits procedures and rules, not 200 pages. Combine them: a skill that says *how* to answer policy questions, with retrieval as a tool (14.4)
- *Stronger answer:* by the size guide in 14.4, anything over about 10K tokens needs search or paging anyway. Retrieval quality then decides the answer, so evaluate it

</details>

<details class="qa"><summary>15. Your middleware hides the refund tool until the customer is verified. Is that safe?</summary>

- No. Hiding only removes it from the model's list. If the model names it anyway, the agent still runs it
- Check again when the tool runs: `wrap_tool_call`, or inside the tool itself (14.2)
- *Stronger answer:* the last check belongs in the refund system, with the signed-in user from `runtime.context`, not in the agent

</details>

<details class="qa"><summary>16. Your router asks five sources, and one of them is down. What does the user get?</summary>

- By default nothing: one exception ends the whole run
- Retry inside the specialist, then turn the error into a result, so the synthesis can use the other four and say what is missing (14.5)
- *Stronger answer:* let `GraphBubbleUp` through, or approvals inside a specialist disappear. Add a time limit too, because the synthesis waits for the slowest source

</details>

> [!TIP]
> **🧩 Design question to practise:** *"An internal assistant answers questions from GitHub, Notion and Slack and remembers the conversation."* Cover router vs supervisor, parallel fan-out, the reducer, synthesis, and wrapping the router as a tool for memory.

> [!TIP]
> **💡 Steer the interview** (class advice)
> - Show depth on purpose: "I use skills in Claude, and I know how to build the same with LangChain middleware."
> - The natural follow-up is "tell me more", and that takes the interview onto ground you know

## Cheat sheet

```python
# handoff, one agent: a tool changes the step, a middleware reads it
@tool
def finish_step_1(runtime: ToolRuntime) -> Command:
    """Move on to step 2."""
    done = ToolMessage("Step 1 is done.", tool_call_id=runtime.tool_call_id)       # always
    return Command(update={"current_step": "step_2", "messages": [done]})

@wrap_model_call
def apply_step(request, handler):
    cfg = STEPS[request.state.get("current_step", "step_1")]
    return handler(request.override(system_prompt=cfg["prompt"], tools=cfg["tools"]))

agent = create_agent("openai:gpt-5-mini", tools=all_step_tools, state_schema=StepState,
                     middleware=[apply_step, only_this_step], checkpointer=InMemorySaver())

# handoff, separate agents: a tool inside one agent moves the outer graph
#             Command(graph=Command.PARENT, goto="refunds",
#                     update={"active_agent": "refunds", "messages": [call, answer]})
# skills:     the list in the system prompt, the text through load_skill
#             skills_loaded: Annotated[list[str], operator.add]
# router:     [Send(source, {"query": q}) for source, q in asks.items()] or "synthesize"
#             results: Annotated[list[AgentOutput], operator.add]
# as a tool:  workflow.invoke({"query": query})["final_answer"]
# agent node: StateGraph(AgentState).add_node("email_agent", email_agent)
```

## Recap

- **Handoffs:** state decides configuration, tools decide state. One agent with middleware, or separate agents with `Command(goto=..., graph=Command.PARENT)`
- Every `Command` update needs a `ToolMessage`. Both kinds of handoff need a checkpointer
- A hidden tool can still run. **Hide it and refuse it**
- Between agents, pass only the handoff call and its `ToolMessage`
- **Skills:** descriptions up front, `load_skill` for the content. Enforce loading in state, with a reducer. Long chats can lose a loaded skill
- **Router:** classify with structured output, `Send` to fan out, a **reducer** on any key written in parallel, then synthesise. Plan for "nothing fits" and for a dead source. Wrap it as a tool for memory
- **Custom workflow:** a hand-built graph with agents in nodes. It can hold all the others
- **Cost:** handoffs and skills save calls on the next request. Subagents keep later messages small. Loaded skills make them big
- Patterns combine. Pick per sub-problem

## Practice

1. Build the support state machine. Print the tools offered at each step and the value of `current_step` after each turn
2. Let the model name a hidden tool. Watch it run, then add the lock
3. Return a `Command` with no `ToolMessage` and read the error
4. Build the two-agent handoff graph with `Command.PARENT`. Remove the checkpointer and see who answers the second message
5. Build the SQL assistant with two skills. Remove the reducer, load both, then try a query for the first
6. Build a router with `Send`. Remove the reducer and read the error
7. Make one source fail. Keep the other answers, and let the user know what is missing
8. Wrap the router as a tool of a conversational agent with a checkpointer. Ask a question with "it"
9. Build the cinema help desk. Skip the rewrite and see which notes it finds
10. Combine two patterns: a supervisor whose sub-agent is a router

## How this chapter was checked

- **2026-12-24, output blocks:** run on `langchain` 1.5.0 and 1.7.1 (`langgraph` 1.2.25 and 1.3.5, Python 3.13). The output is identical. The cheat sheet was run on both versions too
- **The models are scripted.** A local stand-in for the OpenAI API decides what they say and which tools they call. The agents, tools, middleware, state and checkpoints are real
- **Token numbers** (14.2, 14.4 and 14.7) come from the size of the real requests, with four characters counted as one token
- **Corrected while running them:**
  - 14.2: the notes said the model "cannot call a tool from another step". It can, if it names one: the tool is only hidden
  - 14.2: middleware can add a tool while the agent runs, with a second hook. The notes said it can't
  - 14.2: the "go back" tool, copied from the docs, crashed because its `ToolMessage` was missing
  - 14.3: the two-agent graph never finished, because its state had no key for the active agent. It also had no checkpointer
  - 14.3: the handoff copied the whole last reply of the model, as the docs do
  - 14.4: the second fix for the class bug crashes when two skills are loaded in one reply
  - 14.7: "40 to 50% fewer calls" and "67% fewer tokens" were quoted from the docs. Now the numbers are counted
- **One home per topic:** the last two parts of 14.6 and the old section 14.9 repeated earlier sections and were folded into them. The step middleware, `load_skill` and the skill middleware were each shown twice, now once
  - Two class questions (is the skill list sent on every call, and skill or RAG) are now answered in 14.4
  - The retrieval example gave way to the cinema help desk (home of retrieval: [Deep Agents, Chapter 1](../deep-agents/01-retrieval-and-rag.md))
- **Checked, but not in a box** (both versions):
  - 14.2, the flow: the whole chat with the lock; no checkpointer; a rebuilt agent with the same checkpointer; a summary in the middle of the flow; two moves in one reply; an unknown step
  - 14.2, the code: a tool that is only in the table, with and without the second hook; a string model id; sync hooks with `ainvoke`; braces in a prompt
  - 14.3, the handoff: a handoff and a lookup in one reply, the docs' way and this chapter's way; a handoff on a later message; there and back in one turn; `langgraph-swarm` 0.1.0 (on 1.7.1 only)
  - 14.3, the graph: the old version; ping-pong with a limit of 10, and the default limit; an undeclared state key
  - 14.4: an invented skill name; a skill and its query in one reply (the query is refused); the class bug, which the docs tutorial has too, and both repairs; a hidden skill tool that the model names
  - 14.5: the graph without its fallback, its `except` or its reducer; an invented source; the same source twice; a cap of two; an approval in a specialist with and without `GraphBubbleUp`; `Command(goto=...)`
  - 14.6: approve and reject; no checkpointer; streaming with and without `subgraphs=True`, for both ways to add an agent; the fake embeddings and the class's `replace`
  - 14.7: both jobs with long and with short answers, and one more question after the comparison
- `typing.TypedDict` was tested on Python 3.11.18 with `pydantic` 2.14.3
- **Not run:** a real AI provider, so whether a real model picks the right step, skill or source was **not tested**
  - Also not run: how a provider reacts to an unanswered tool call. The docs call such a history malformed
- **Class 25 recording:** the class's real-model behaviour (the invented skill name, a greeting sent to a specialist) was not reproduced
- The eight call-flow pictures were copied from the docs. Q12 to Q16, the "Steer the interview" tip, the 🏭 boxes and the cheat sheet are Added by Claude

## Sources and further reading

- Live-Class-2026, `Weekend 14 - Oct 3 & Oct 4/Multi Agents in Langchain/`: `README.md`, `00_Multi_Agent_Overview.ipynb`, `02_Handoffs_Customer_Support.ipynb`, `03_Router_Knowledge_Base.ipynb`, `04_Skills_SQL_Assistant.ipynb`, `LangChain_MultiAgent_Patterns_VSCode.ipynb`
- Live-Class-2026, `classes_transcription_summary/23 - 27 Sep - MCP In LangChain.md` (pattern table and class questions, in [Chapter 13](13-multi-agent-systems-and-subagents.md))
- Class recording transcript, 4 Oct 2026 (class 25, teaching part 00:05–03:19, including the short question slot at 02:33–02:42), uploaded by you. The doubt session after it was left out
- LangChain docs, read 2026-12-24, in full unless a section is named:
  - [Multi-agent overview](https://docs.langchain.com/oss/python/langchain/multi-agent) (the comparison and the pictures in 14.7)
  - [Handoffs](https://docs.langchain.com/oss/python/langchain/multi-agent/handoffs) and the tutorial [Build customer support with handoffs](https://docs.langchain.com/oss/python/langchain/multi-agent/handoffs-customer-support) (14.2 and 14.3)
  - [Skills](https://docs.langchain.com/oss/python/langchain/multi-agent/skills) and the tutorial [Build a SQL assistant with on-demand skills](https://docs.langchain.com/oss/python/langchain/multi-agent/skills-sql-assistant) (14.4)
  - [Router](https://docs.langchain.com/oss/python/langchain/multi-agent/router) and the tutorial [Build a multi-source knowledge base with routing](https://docs.langchain.com/oss/python/langchain/multi-agent/router-knowledge-base) (14.5)
  - [Custom workflow](https://docs.langchain.com/oss/python/langchain/multi-agent/custom-workflow) (14.6)
  - [Middleware overview](https://docs.langchain.com/oss/python/langchain/middleware/overview), section "Use middleware inside a LangGraph workflow" (14.6)
- [`langgraph-swarm` README](https://github.com/langchain-ai/langgraph-swarm-py), read 2026-12-24 (14.3)
- AutoGen docs, "Handoffs" design pattern: `microsoft/autogen`, `python/docs/src/user-guide/core-user-guide/design-patterns/handoffs.ipynb` (its text cells)
  - the AutoGen repository README (the archived notice), and the OpenAI Swarm README (`openai/swarm`: its top notice, Overview and Handoffs sections). All read 2026-11-15

Previous: [Chapter 13, Multi-agent systems and subagents](13-multi-agent-systems-and-subagents.md) · Next: [Chapter 15, Testing agents and tracing](15-testing-agents-and-tracing.md)
