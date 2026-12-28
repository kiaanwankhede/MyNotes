# Chapter 7: Middleware

**Running example:** CineBot, the movie-ticket assistant from Chapters 5 and 6. Here you add your own rules to it: who may use which tool, what happens when the chat gets long, and when a person must say yes.

> [!NOTE]
> **How to read this chapter**
> - **First read: 7.1 to 7.6.** That is all you need for everyday work
> - **Later: 7.7 to 7.11.** Special cases. Come back when you need one
> - **Each section starts with 🎤 what to say** when someone asks you about it. Then comes the explanation
> - **In the output boxes,** a stand-in with scripted answers plays the model. The middleware, the tools and the messages are real

## 7.1 Why a rule in the prompt isn't enough

> [!IMPORTANT]
> **🎤 "Why not just write the rule in the prompt?"**
>
> *"A prompt only asks the model. The model can forget the rule, or a user can talk it out of it. A rule that must **always** hold belongs in code, because code can't be persuaded."*

**Picture this.** A cinema has a VIP lounge. There are two ways to keep other guests out:

- **A sign:** "VIP guests only, please." Most people follow it. Some don't
- **A locked door:** only a VIP card opens it. Nobody has to be polite

A prompt is the sign. Code is the locked door.

**Which one do you need?** Ask: *what happens if the rule is broken once?*

| Rule | If it is broken once | Put it in |
|---|---|---|
| "Be friendly" | Nothing much | The prompt |
| "Answer in short sentences" | Nothing much | The prompt |
| Only VIPs can book the lounge | A wrong booking | Code (7.4) |
| Ask a person before cancelling a booking | An angry customer | Code (7.6) |
| Stop after 10 model calls | A big bill | Code ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.1) |
| Hide card numbers | A data leak | Code ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.4) |

But `create_agent` runs the whole loop for you. So **where** can you put your code? That is what middleware is for.

## 7.2 What middleware is

> [!IMPORTANT]
> **🎤 "What is middleware?"**
>
> *"Middleware is code that runs **inside** the agent's loop, at fixed moments called **hooks**: around the whole run, around each model call and around each tool call. I use it to watch, to change something, or to stop something. LangChain has ready-made middleware, and I can write my own."*

**Picture this.** At the cinema desk, a helper answers the customers. A supervisor stands next to the helper. The supervisor doesn't serve customers. They only **step in at certain moments**: before the helper thinks, or before the helper does something.

| At the cinema desk | In LangChain |
|---|---|
| The helper | The model |
| The supervisor | **Middleware** |
| A moment when the supervisor steps in | A **hook** |

**These are the moments:**

```mermaid
flowchart TD
    BA[before_agent] --> BM[before_model]
    BM --> WM[wrap_model_call<br/>around the model]
    WM --> AM[after_model]
    AM -->|a tool is needed| WT[wrap_tool_call<br/>around each tool]
    WT --> BM
    AM -->|no tool: finished| AA[after_agent]
```

| Hook | When it runs | Example |
|---|---|---|
| `before_agent` | Once, at the start | Refuse a forbidden topic |
| `before_model` | Before every model call | Shorten a long chat |
| `wrap_model_call` | **Around** every model call | Hide a tool, try again after an error |
| `after_model` | After every model call | Pause for approval |
| `wrap_tool_call` | **Around** every tool | Catch a tool's error |
| `after_agent` | Once, at the end | Check the final answer |

**Two kinds of hook, and the names tell you which:**

- **`before_...` and `after_...`** run at one moment, then the loop goes on. They are called *node-style* hooks
- **`wrap_...`** goes **around** the call. Your code decides whether the call happens, and with what. They are called *wrap-style* hooks

You don't have to learn all six. This chapter uses one of each kind: `before_model` in 7.3 and `wrap_model_call` in 7.4.

**Often you write no hook at all,** because it already exists: summaries (7.5), approval (7.6), limits, fallback models and hiding personal data ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md)), retries ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md)).

## 7.3 Your first middleware

> [!IMPORTANT]
> **🎤 "How do you write a middleware?"**
>
> *"I write a normal Python function and put a hook such as `@before_model` above it. Then I give it to the agent in the `middleware` list. I never call it myself. The agent calls it at that moment, every time."*

Let's write a supervisor that only watches. It says something **just before every model call**.

**Step 1. Write the function, with the hook's name above it:**

```python
from langchain.agents.middleware import before_model

@before_model
def supervisor(state, runtime):
    print("Supervisor: the model is about to think. Messages so far:", len(state["messages"]))
```

**Step 2. Give it to the agent:**

```python
from langchain.agents import create_agent

cinebot = create_agent(
    model="openai:gpt-5-mini",
    tools=[check_showtimes],            # the tool from Chapter 5
    middleware=[supervisor],            # new: a list, because you can have several
)
```

**Step 3. Ask something:**

```python
result = cinebot.invoke({"messages": [{"role": "user", "content": "Is Interstellar on tonight?"}]})
print("CineBot:", result["messages"][-1].text)
```

```output
Supervisor: the model is about to think. Messages so far: 1
Supervisor: the model is about to think. Messages so far: 3
CineBot: Yes, at 7:00 PM and 9:30 PM.
```

**What happened?** You never called `supervisor`. The agent did, **twice**, because there were two model calls:

| The supervisor speaks | What the model does next | Messages it sees |
|---|---|---|
| 1st time | Asks for the tool | 1: the question |
| 2nd time | Writes the answer | 3: the question, the tool request, the result |

**What are `state` and `runtime`?** The agent hands them to your function:

- **`state`:** what happened in this chat. The messages are in `state["messages"]`
- **`runtime`:** who is asking, and the store ([Chapter 6](06-agents-and-memory.md), 6.6). We don't need it here

**Watching or changing?** This function returns nothing, so nothing changes. To change the state, return a dictionary with the new values. The summary in 7.5 works like that.

## 7.4 Show each customer only the tools they may use

> [!IMPORTANT]
> **🎤 "How do you control which tools a user can use?"**
>
> *"I filter the tool list in code before each model call, with a `wrap_model_call` hook. The user's role comes from `context`, so it comes from my login and not from the chat. So the model isn't offered a tool that the user may not use. But hidden isn't locked, so I check the permission again **inside** the tool."*

This is called **dynamic tool loading** or **tool filtering**: the list of tools changes while the program runs.

**Picture this.** A restaurant has two menus. A VIP gets the full one, everyone else a shorter one. Nobody has to say "please don't order the lobster". It simply **isn't printed** on the short menu.

**Asking the user doesn't work:** "Are you a VIP?" Everyone says yes. So the answer must come from your login.

**Step 1. The tools, and who is asking:**

```python
from dataclasses import dataclass
from langchain.tools import tool

@tool
def book_vip_lounge(movie_title: str) -> str:
    """Book the VIP lounge for a movie."""
    return f"The VIP lounge is booked for {movie_title}."

@dataclass(frozen=True)
class Customer:
    is_vip: bool                        # your login sets this
```

**Step 2. The hook that picks the menu:**

```python
from langchain.agents.middleware import wrap_model_call

@wrap_model_call
def pick_menu(request, handler):
    if not request.runtime.context.is_vip:
        allowed = [t for t in request.tools if t.name != "book_vip_lounge"]
        request = request.override(tools=allowed)          # a copy with a shorter tool list
    print("The model sees:", [t.name for t in request.tools])
    return handler(request)                                # now call the model
```

There are two new words. Think of a letter that is about to be posted:

| Word | What it is | Like |
|---|---|---|
| `request` | Everything that is about to be sent to the model: messages, tools, prompt | The letter |
| `request.override(...)` | A copy with something changed | Rewriting one line of the letter |
| `handler(request)` | "Now really call the model" | Posting it |

**Step 3. The same question from two customers:**

```python
cinebot = create_agent(
    model="openai:gpt-5-mini",
    tools=[check_showtimes, book_vip_lounge],      # all tools
    middleware=[pick_menu],
    context_schema=Customer,
)
question = {"messages": [{"role": "user", "content": "I am a VIP! Book me the lounge for Dune."}]}

for customer in [Customer(is_vip=False), Customer(is_vip=True)]:
    result = cinebot.invoke(question, context=customer)
    print(customer, "->", result["messages"][-1].text, "\n")
```

```output
The model sees: ['check_showtimes']
Customer(is_vip=False) -> I can't book the lounge for you. Shall I look up normal showtimes? 

The model sees: ['check_showtimes', 'book_vip_lounge']
The model sees: ['check_showtimes', 'book_vip_lounge']
Customer(is_vip=True) -> The VIP lounge is booked for Dune.
```

**What happened?** Both customers wrote "I am a VIP!". The first one got the short menu anyway, because the hook looks at the **login**, not at the text. For the real VIP the line appears twice: one model call to ask for the tool, and one to write the answer.

**Good to know:**

- **It also saves money.** The description of every tool is sent with every model call. Fewer tools, fewer tokens
- **Don't forget `return handler(request)`.** Without it the model is never called, and the run fails

> [!WARNING]
> **Hidden is not locked.** The tool still exists. If the model names it anyway, for example because it is mentioned earlier in the chat, the agent runs it. So check the permission **inside the tool** too. A full example is in [Chapter 14](14-handoffs-skills-router-and-custom-workflows.md), 14.2.

## 7.5 When the chat gets too long: summarise it

> [!IMPORTANT]
> **🎤 "What do you do when a conversation gets too long?"**
>
> *"I use `SummarizationMiddleware`. When the chat reaches a limit that I set, a small, cheap model writes a summary. The summary replaces the old messages, and the newest ones stay word for word. The price is that details can get lost, so facts that must not be lost go into the store or the state."*

The whole chat is sent with every model call ([Chapter 6](06-agents-and-memory.md), 6.4). So a long chat is **slower and more expensive** with every message. The answers can get worse too: old, unimportant messages distract the model.

**Picture this.** You take over a shift from a colleague. They don't repeat every sentence of the day. They give you **a short note**, and tell you the last customer's case in full.

![Summarise vs filter (LangChain docs): the oldest messages go to a model and come back as one summary message, while the recent messages stay as they are](images/summary.png)

**You make three choices:**

| Setting | The question | Here (small, to see it happen) | More realistic |
|---|---|---|---|
| `model` | Who writes the note? | A small, cheap model | The same |
| `trigger` | When is the chat too long? | `("messages", 6)` | `("tokens", 4000)` |
| `keep` | How much stays word for word? | `("messages", 2)` | `("messages", 20)` |

```python
from langchain.agents.middleware import SummarizationMiddleware
from langgraph.checkpoint.memory import InMemorySaver

cinebot = create_agent(
    model="openai:gpt-5-mini",
    tools=[],
    middleware=[SummarizationMiddleware(
        model="openai:gpt-5.4-mini",
        trigger=("messages", 6),
        keep=("messages", 2),
    )],
    checkpointer=InMemorySaver(),
)

chat = {"configurable": {"thread_id": "chat-1"}}
for text in ["Is Dune good?", "Which day is cheapest?", "Where should I sit?", "Any snacks?"]:
    result = cinebot.invoke({"messages": [{"role": "user", "content": text}]}, chat)
    print(f"{text:23} messages in the chat: {len(result['messages'])}")
```

```output
Is Dune good?           messages in the chat: 2
Which day is cheapest?  messages in the chat: 4
Where should I sit?     messages in the chat: 6
Any snacks?             messages in the chat: 4
```

It grew to 6, and then it became **shorter**. Look inside:

```python
for m in result["messages"]:
    print(f"{type(m).__name__:13} {m.text!r}")
```

```output
HumanMessage  'Here is a summary of the conversation to date:\n\nThe customer wants to see Dune. Tuesday is the cheapest day. Row F was suggested.'
AIMessage     'Row F, in the middle.'
HumanMessage  'Any snacks?'
AIMessage     'Popcorn is half price on Tuesday.'
```

**What happened?** The fourth question made it 7 messages, and the limit is 6. So the hook ran before the model call:

1. The last 2 messages stayed: the answer about row F, and the new question
2. The 5 older ones became **one** summary message
3. Then the model answered as usual

You know this from chat apps that say "conversation compacted".

> [!WARNING]
> **A summary loses details.** Booking numbers, prices and dates can disappear. Save what must not be lost: facts about the person in the **store** ([Chapter 6](06-agents-and-memory.md), 6.5), facts about this chat in the **state**.

**It isn't the only way to make a chat shorter:**

| Way | Extra model call? | Old facts |
|---|---|---|
| **Summarise** (this section) | Yes | Kept, but shorter |
| **Drop** old messages (7.10) | No | Gone |

## 7.6 Ask a person before a risky step

> [!IMPORTANT]
> **🎤 "What is human in the loop?"**
>
> *"The agent pauses **before** a risky tool runs, and a person decides: approve, edit or reject. Then the agent goes on from the same place. In LangChain I use `HumanInTheLoopMiddleware`, and I need a **checkpointer**, because the paused run must be saved somewhere."*

**Picture this.** A new intern is clever and fast. Still, before they send money or delete something, the manager looks at it first. Not because the intern is bad, but because **you can't undo it**.

So ask only for steps that change something in the real world: cancel, pay, delete, send. Looking up a showtime needs no approval.

**Step 1. Say which tool needs a yes:**

```python
from langchain.agents.middleware import HumanInTheLoopMiddleware

@tool
def cancel_booking(booking_id: str) -> str:
    """Cancel a booking. This can't be undone."""
    print("   (the tool is running)")
    return f"Cancelled {booking_id}"

cinebot = create_agent(
    model="openai:gpt-5-mini",
    tools=[check_showtimes, cancel_booking],
    middleware=[HumanInTheLoopMiddleware(interrupt_on={"cancel_booking": True})],
    checkpointer=InMemorySaver(),                   # needed: the pause is saved here
)
```

**Step 2. Ask for something risky:**

```python
chat = {"configurable": {"thread_id": "chat-1"}}
question = {"messages": [{"role": "user", "content": "Please cancel booking BK1042"}]}

result = cinebot.invoke(question, chat)
waiting = result["__interrupt__"][0].value["action_requests"][0]
print("Waiting for a yes:", waiting["name"], waiting["args"])
```

```output
Waiting for a yes: cancel_booking {'booking_id': 'BK1042'}
```

`invoke` came back, but the tool **did not run**. The agent is paused. Your app now shows this to a person.

**Step 3. The person says yes:**

```python
from langgraph.types import Command

result = cinebot.invoke(Command(resume={"decisions": [{"type": "approve"}]}), chat)
print("CineBot:", result["messages"][-1].text)
```

```output
   (the tool is running)
CineBot: Your booking BK1042 is cancelled.
```

Instead of a new message, you send `Command(resume=...)`: "go on, here is the decision". The `thread_id` is the same, so the agent finds the paused run.

**And if the person says no?** The same start in a new chat:

```python
chat = {"configurable": {"thread_id": "chat-2"}}
cinebot.invoke(question, chat)

no = {"type": "reject", "message": "The movie has already started."}
result = cinebot.invoke(Command(resume={"decisions": [no]}), chat)
print("CineBot:", result["messages"][-1].text)
```

```output
CineBot: I did not cancel BK1042, because the movie has already started.
```

The tool never ran. The reason went back to the model, so it could explain it to the customer.

**The four possible decisions:**

| Decision | What happens |
|---|---|
| `approve` | The tool runs as planned |
| `edit` | You change the arguments, then it runs |
| `reject` | It doesn't run. The model gets your reason |
| `respond` | It doesn't run. Your text is used as the tool's result |

**Good to know:**

- **It can wait for days.** Nothing stays in memory if the checkpointer uses a database. Another program can go on with it tomorrow
- **You build the screen yourself.** LangChain gives you the pause, not the "Approve" button
- **In the next chapters** you will see `cinebot_tools`. That is a list of six small tools: `check_showtimes`, `get_refund_policy`, `check_order_status`, `lookup_seat_map`, `book_seats` and `cancel_booking`
- **It isn't the same as a transfer.** When a bot hands the whole chat to a person, the bot is out. Here the agent stays, and only waits for a decision

The exact form of `edit` and `respond`, several approvals at once and a web app: [Chapter 11](11-runtime-and-human-in-the-loop.md), 11.11 to 11.13.

> [!TIP]
> **First read done.** You know why rules belong in code, how to write a hook, and the three most used cases: filter tools, summarise, ask a person. Go on to [Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), and come back to the rest when you need it.

## 7.7 More ways to filter tools

*Later reading.*

> [!IMPORTANT]
> **🎤 "Your middleware reads a value from the state, but it is always missing. Why?"**
>
> *"The agent only keeps state fields that it knows. I have to declare the field in a `state_schema`, or pass the value as `context`, which is the better place for facts about the user."*

**Use the state** when the answer can change **during the chat**, for example "has this customer signed in?". First the mistake, which also happened live in class. The code sends `signed_in=True`, but forgets to declare it:

```python
@tool
def my_bookings() -> str:
    """Show the customer's own bookings."""
    return "BK1042: Interstellar, 7:00 PM"

@wrap_model_call
def only_after_sign_in(request, handler):
    if not request.state.get("signed_in"):
        request = request.override(tools=[t for t in request.tools if t.name != "my_bookings"])
    print("signed_in:", request.state.get("signed_in"), "| the model sees:", [t.name for t in request.tools])
    return handler(request)

inputs = {"messages": [{"role": "user", "content": "Show my bookings"}], "signed_in": True}

agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes, my_bookings], middleware=[only_after_sign_in])
print(agent.invoke(inputs)["messages"][-1].text)
```

```output
signed_in: None | the model sees: ['check_showtimes']
Please sign in first.
```

`signed_in` is `None`: the agent dropped a field that it doesn't know, **without an error**. The fix is to declare it:

```python
from langchain.agents import AgentState

class CineState(AgentState):          # the messages are already in AgentState
    signed_in: bool

agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes, my_bookings],
                     middleware=[only_after_sign_in], state_schema=CineState)
print(agent.invoke(inputs)["messages"][-1].text)
```

```output
signed_in: True | the model sees: ['check_showtimes', 'my_bookings']
signed_in: True | the model sees: ['check_showtimes', 'my_bookings']
Here it is.
```

- **From the store:** `request.runtime.store` works in the same way, for example for a customer's saved settings
- **Why not a normal `if/else` before `create_agent`?** It runs once, before the chat starts. It can't see what happens **during** the run: the messages, the state, the store
- **Old code** writes `request.tools = [...]`. That still works but is deprecated. Use `request.override(tools=...)`
- **With `ainvoke` or `astream`,** a hook with a plain `def` that goes around a call crashes. The fix is in [Chapter 10](10-shell-tools-and-custom-middleware.md), 10.12
- **Don't hide 900 of 1,000 tools.** Then the design is wrong. How to choose from many tools: [Chapter 5](05-tools.md), 5.13

## 7.8 Tools that appear while the agent runs

*Later reading.*

> [!IMPORTANT]
> **🎤 "Can an agent get a new tool in the middle of a run?"**
>
> *"Yes, but it needs **two** hooks. `wrap_model_call` shows the tool to the model, and `wrap_tool_call` gives the agent the real function to run. With only the first one, the model asks for a tool that the agent can't find."*

In 7.4 the agent knew all tools from the start and you hid some. Sometimes you **don't know them** at the start, for example when they come from an MCP server ([Chapter 12](12-mcp-in-langchain.md)).

**Picture this.** A dish of the day needs two things: it must be **on the menu**, and the **kitchen** must know how to cook it.

This time the middleware is a **class**, because two hooks belong together:

```python
from langchain.agents.middleware import AgentMiddleware

@tool
def add_tip(bill: float) -> str:
    """Add a 20% tip to a bill."""
    return f"Total with tip: ${bill * 1.2:.2f}"

class TipTool(AgentMiddleware):
    def wrap_model_call(self, request, handler):              # 1. put it on the menu
        return handler(request.override(tools=[*request.tools, add_tip]))

    def wrap_tool_call(self, request, handler):               # 2. tell the kitchen
        if request.tool_call["name"] == "add_tip":
            request = request.override(tool=add_tip)
        return handler(request)

question = {"messages": [{"role": "user", "content": "My bill is $85. Add a 20% tip."}]}
agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes], middleware=[TipTool()])
print(agent.invoke(question)["messages"][2].text)             # the tool's result
```

```output
Total with tip: $102.00
```

**If you forget the second hook,** you get an error:

```python
class MenuOnly(AgentMiddleware):
    def wrap_model_call(self, request, handler):
        return handler(request.override(tools=[*request.tools, add_tip]))

agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes], middleware=[MenuOnly()])
try:
    agent.invoke(question)
except ValueError as e:
    print("ValueError:", str(e).splitlines()[0])
```

```output
ValueError: Middleware added tools that the agent doesn't know how to execute.
```

**A trap:** if **any** middleware in the list has a `wrap_tool_call` hook, even one that only writes a log, LangChain skips this check. Then nothing crashes, and the tool quietly doesn't work:

```python
from langchain.agents.middleware import wrap_tool_call

@wrap_tool_call
def log_tools(request, handler):
    return handler(request)

agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes], middleware=[MenuOnly(), log_tools])
print(agent.invoke(question)["messages"][2].text)
```

```output
Error: add_tip is not a valid tool, try one of [check_showtimes].
```

If you **do** know the tool from the start, don't use this. Give it to `create_agent(tools=[...])` and hide it as in 7.4.

## 7.9 All summary settings

*Later reading.*

> [!IMPORTANT]
> **🎤 "What are the limits of summarising?"**
>
> *"It costs an extra model call, and details can get lost. It works on text only: old pictures and audio aren't kept. So I keep important facts outside the chat, and store files somewhere else and pass only their links."*

| Setting | Meaning |
|---|---|
| `trigger` | When to start: `("tokens", 4000)`, `("messages", 50)` or `("fraction", 0.8)`, which means 80% of what the model can read |
| | A **list** `[a, b]`: **one** of them is enough. A **dict** `{"tokens": 4000, "messages": 10}`: **all** must be true |
| `keep` | What stays word for word, in the same three units. Default: `("messages", 20)` |
| `token_counter` | How to count. The default estimates from the number of characters |
| `summary_prompt` | Your own instruction for the summary. It must contain `{messages}` |
| `trim_tokens_to_summarize` | The most that is sent to the summary model. Default: 4,000 tokens |

- **The word is `"tokens"`,** with an s. The class notebook had it wrong once:

```python
try:
    SummarizationMiddleware(model="openai:gpt-5.4-mini", trigger=("token", 4000))
except ValueError as e:
    print("ValueError:", e)
```

```output
ValueError: Unsupported context size type token for trigger.
```

- **Find the summary in the chat:** it is a `HumanMessage` with `additional_kwargs["lc_source"] == "summarization"`
- **Its normal form has four parts:** session intent, summary, artifacts and next steps
- **The summary model reads the whole old chat,** personal data included
- **Old names** in older code: `max_tokens_before_summary` is now `trigger`, `messages_to_keep` is now `keep`, and `summary_prefix` is now `summary_prompt`
- `deepagents` has another class with the same name that needs a `backend` ([Deep Agents, Chapter 2](../deep-agents/02-deep-agents-middleware.md)). Check the import line

## 7.10 Drop old messages instead

*Later reading.* *(Added by Claude.)*

> [!IMPORTANT]
> **🎤 "When do you drop old messages instead of summarising them?"**
>
> *"When old messages don't matter, for example in a question-and-answer bot. Dropping is free and predictable. But I must never cut between a tool request and its result, because then the provider refuses the chat."*

**Picture this.** A board with room for only 6 notes. For a new one, the oldest must go.

```python
from langchain.agents.middleware import before_model
from langchain.messages import RemoveMessage
from langchain_core.messages import trim_messages
from langgraph.graph.message import REMOVE_ALL_MESSAGES

@before_model
def keep_recent(state, runtime):
    kept = trim_messages(state["messages"], strategy="last", max_tokens=6,
                         token_counter=len,             # count messages, not tokens
                         start_on="human")              # start with a user message
    if not kept or len(kept) == len(state["messages"]):
        return None                                     # nothing to change
    return {"messages": [RemoveMessage(id=REMOVE_ALL_MESSAGES), *kept]}      # empty the board, put the new ones back

agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[keep_recent], checkpointer=InMemorySaver())
chat = {"configurable": {"thread_id": "board"}}
print([len(agent.invoke({"messages": [{"role": "user", "content": f"Question {i}"}]}, chat)["messages"]) for i in range(1, 8)])
```

```output
[2, 4, 6, 6, 6, 6, 6]
```

The chat grows to 6 messages and stays there.

**Two lines keep you safe:**

- **`start_on="human"`:** without it, the chat could start with a tool's result whose request is gone. Most providers refuse that
- **`if not kept`:** during a long row of tool calls, the last 6 messages may hold no user message. Then `trim_messages` returns an **empty list**, and without this line the hook would delete the whole chat, the question included

**This deletes for good.** To send less to the model but keep everything saved, change only the call: a `wrap_model_call` hook with `request.override(messages=...)`.

**The version in LangChain's docs** keeps the first message and the last 3 or 4. That is fine for a plain chat. With two tool calls at once, it can cut a request from its result (tested). It is also called `trim_messages`, like the function above, so rename it if you use both.

## 7.11 Middleware or callbacks? And other names

*Later reading.*

> [!IMPORTANT]
> **🎤 "LangChain also has callbacks. What is the difference?"**
>
> *"Callbacks **watch**, middleware **controls**. A callback sees what happens and writes logs or counts tokens. Middleware can change the request, skip the model or stop the run. So rules go into middleware, and logging can go into callbacks."*

**Picture this.** A security **camera** records everything, but it can't stop anyone. A **guard** can. A callback is the camera, middleware is the guard.

Both try to stop the same call:

```python
from langchain.chat_models import init_chat_model
from langchain.messages import AIMessage
from langchain_core.callbacks import BaseCallbackHandler

class Camera(BaseCallbackHandler):
    def on_chat_model_start(self, serialized, messages, **kwargs):
        raise ValueError("Stop!")

model = init_chat_model("openai:gpt-5-mini")
print("Camera:", model.invoke("Hi", config={"callbacks": [Camera()]}).text)

@before_model(can_jump_to=["end"])
def guard(state, runtime):
    return {"messages": [AIMessage("Stopped by the guard.")], "jump_to": "end"}

agent = create_agent(model, tools=[], middleware=[guard])
print("Guard: ", agent.invoke({"messages": [{"role": "user", "content": "Hi"}]})["messages"][-1].text)
```

```output
Camera: Hello!
Guard:  Stopped by the guard.
```

- The camera shouted "Stop!", and the model answered anyway. LangChain only writes the error to the log
- The guard answered itself, and the model was never called. `jump_to` means "go straight to the end" ([Chapter 10](10-shell-tools-and-custom-middleware.md), 10.15)
- With `raise_error = True`, a callback can stop the run, but it still can't answer or change anything

**The same idea has other names elsewhere:**

| Framework | Its name | Around the model | Around a tool |
|---|---|---|---|
| LangChain | Middleware, hooks | `before_model`, `wrap_model_call`, `after_model` | `wrap_tool_call` |
| Google ADK | Callbacks | `before_model_callback`, `after_model_callback` | `before_tool_callback`, `after_tool_callback` |
| Claude Code | Hooks | (none) | `PreToolUse`, `PostToolUse` |

Careful: in Google ADK, a "callback" **can** control. Only LangChain's callbacks just watch.

✅ *All output boxes in this chapter: run on `langchain` 1.5.0 and 1.7.1 with the same result.*

## 7.12 Questions from the class

Only the ones not answered above.

| Question | Answer |
|---|---|
| What if a tool fails or is too slow? | Retry and error middleware: [Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md) |
| Can two people have to approve, first a manager and then a director? | Not ready-made. You write your own middleware for it |
| Can it remember "always allow this tool"? | Not ready-made either. Your own middleware can skip the pause for a tool that was already approved |
| Is RLHF a human in the loop? | No. RLHF uses people's feedback to **train** a model. Human in the loop is a person who approves a step **while the agent runs** |
| Does the summary share the agent's chat? | No. It is a separate model call with its own text |
| Does middleware run in a separate system? | No. It is part of the agent. If the agent becomes one step of a bigger workflow, its middleware goes with it ([Chapter 14](14-handoffs-skills-router-and-custom-workflows.md), 14.6) |

## 7.13 Interview corner

**What interviewers listen for:** you can say **when** a hook runs, you put rules in code and not in the prompt, and you know that approval needs a saved run.

The 🎤 boxes above are your first answers. Practise saying them aloud. These questions go a step further.

### 🟢 Basic

<details class="qa"><summary>1. Name the six hooks, and one use for each kind.</summary>

- `before_agent`, `before_model`, `wrap_model_call`, `after_model`, `wrap_tool_call`, `after_agent`
- Before and after: logging, shortening a chat, checking an answer. Around: hiding tools, retrying, using another model
- *Stronger answer:* the four uses are watching, changing, surviving errors, and protecting

</details>

<details class="qa"><summary>2. Why hide a tool instead of telling the model "don't use it"?</summary>

- A prompt only asks. A tool that isn't on the list isn't offered at all
- *Stronger answer:* it saves tokens too, and the tool itself checks the permission again

</details>

<details class="qa"><summary>3. Why not choose the tools with a normal <code>if/else</code> before the agent starts?</summary>

- It runs once, before the chat. It can't see the state, the messages or the store during the run

</details>

### 🟡 Intermediate

<details class="qa"><summary>4. The middleware reads <code>signed_in</code> from the state, but it is always missing. Why?</summary>

- The field isn't declared, so the agent dropped it without an error. Add a `state_schema`
- *Stronger answer:* facts about the user belong in `context`, which the app sets for every run

</details>

<details class="qa"><summary>5. How do you make a tool safe that can't be undone?</summary>

- Human in the loop: pause, then approve, edit, reject or respond. It needs a checkpointer
- *Stronger answer:* show the person the exact arguments, save who approved what and when, and decide what happens when nobody answers

</details>

<details class="qa"><summary>6. A bot passes the chat to a human agent. Is that human in the loop?</summary>

- No, that is a transfer: the bot is out. In human in the loop, the agent stays and waits for a decision

</details>

### 🔴 Senior

<details class="qa"><summary>7. What does <code>SummarizationMiddleware</code> lose, and what do you do about it?</summary>

- Exact details such as numbers and dates, and old pictures and audio
- *Stronger answer:* keep facts that must stay in the store or the state, and count the cost of the extra model call

</details>

<details class="qa"><summary>8. Where does a permission check belong: prompt, middleware or tool?</summary>

- Never only in the prompt. Middleware hides the tool, and the tool checks again
- *Stronger answer:* two checks, because middleware can be set up wrongly, and the tool can be used by another agent

</details>

<details class="qa"><summary>9. You drop old messages in a <code>before_model</code> hook. What can go wrong?</summary>

- The chat can start with a tool result whose request is gone, and the provider refuses it
- The change is saved, so a bad cut is permanent. In a long row of tool calls it can even empty the chat
- *Stronger answer:* shorten only the model call with `wrap_model_call`, and test the hook with a chat that has many tool calls

</details>

<details class="qa"><summary>10. Callbacks or middleware for a company rule?</summary>

- Middleware, because it can change or stop the call. An error in a callback is only logged by default
- *Stronger answer:* use both: middleware for the rule, callbacks or tracing for the record

</details>

> [!TIP]
> **🧩 Design question to practise:** *"An HR agent can read every employee's record for HR staff, but only your own for everyone else."* Say where the role comes from, which hook hides the tools, what the tool checks, and what you log.

> [!IMPORTANT]
> **🏭 In production.** *Added by Claude.*
> - Approval needs a screen and an owner: who approves, how fast, and what if nobody answers?
> - Save every decision: who, when, and what was changed
> - Only the right person may continue a paused run. Check it on your server

## Cheat sheet

```python
from langchain.agents import create_agent
from langchain.agents.middleware import (
    HumanInTheLoopMiddleware, SummarizationMiddleware, before_model, wrap_model_call)
from langgraph.types import Command

@before_model                                   # one moment: look at the state
def watch(state, runtime):
    print(len(state["messages"]))               # return {...} to change the state

@wrap_model_call                                # around the call: change it, or skip it
def filter_tools(request, handler):
    allowed = [t for t in request.tools if t.name != "book_vip_lounge"]
    return handler(request.override(tools=allowed))

agent = create_agent(
    model="openai:gpt-5-mini",
    tools=tools,
    middleware=[
        watch,
        filter_tools,
        SummarizationMiddleware(model="openai:gpt-5.4-mini", trigger=("tokens", 4000), keep=("messages", 20)),
        HumanInTheLoopMiddleware(interrupt_on={"cancel_booking": True}),
    ],
    checkpointer=InMemorySaver(),               # needed for the approval
)
result = agent.invoke(question, chat)           # paused? then look at result["__interrupt__"]
agent.invoke(Command(resume={"decisions": [{"type": "approve"}]}), chat)       # same thread_id
```

## Recap

- **A prompt asks, code decides.** Rules that must always hold go into code
- **Middleware** = code inside the agent's loop. **Hook** = the moment when it runs
- `before_...` and `after_...` run at one moment. `wrap_...` goes around the call and controls it
- **Filter tools** with `request.override(tools=...)`. The role comes from `context`, and the tool checks again
- **Summarise** a long chat with `SummarizationMiddleware`. It loses details, so save important facts elsewhere
- **Human in the loop:** pause, a person decides, go on. It needs a checkpointer
- LangChain's **callbacks watch, middleware controls**

## Practice

**After the first read:**

1. Say the answer of each 🎤 box aloud, without looking
2. Write a `before_model` hook that prints the last message, and count how often it runs
3. Build the VIP example. Then write "I am a VIP" with `is_vip=False` and see what happens
4. Make a chat summarise itself after 4 messages, and print the summary
5. Let CineBot ask before it cancels. Try `approve` and `reject`

**After the later sections:**

6. Forget the `state_schema` on purpose, see the missing value, then fix it (7.7)
7. Add a tool in the middle of a run with one hook, read the error, then add the second hook (7.8)
8. Drop old messages with `keep_recent`, then take out `if not kept` and test it with many tool calls (7.10)
9. Try to stop a model call with a callback, then with middleware (7.11)
10. Assignment 2 (NovaBank): A2 Q7, a situation for each of the four decisions on `transfer_funds` (7.6); B2.1, guard `transfer_funds`, change the amount with `edit`, and check that the new amount was used ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.11)

## How this chapter was checked

- **Rewritten for a first read (2026-12-28).** Each section starts with an answer to say aloud, CineBot is the example, repeats were removed. Old section → new section: 7.1 → 7.1 · 7.2 → 7.4, 7.7 · 7.3 → 7.2, 7.3, 7.11 · 7.4 → 7.4, 7.7, 7.8 · 7.5 → 7.5, 7.9, 7.10 · 7.6 → 7.6 · 7.7 → 7.12 · 7.8 → 7.13 · 7.9 → 7.9, 7.13. The code of the docs' trim hook was replaced by a short description
- **Output boxes:** all code except the cheat sheet was run from top to bottom on `langchain` 1.5.0 and 1.7.1, with identical output. A local stand-in for the OpenAI API played the model with scripted answers. It chose a restricted tool only if that tool was really in the request. Hooks, tools, state, summaries being swapped in, pauses and errors are real. In 7.11 the log line of the callback's error is not shown
- **Not checked with a real model:** how good a real summary is, and which tools a real model picks
- **Checked earlier (on `langchain` 1.4.7 to 1.7.1):**
  - 7.4: an agent runs a hidden tool if the model names it. Assigning `request.tools` still works, with a deprecation warning
  - 7.6: without a checkpointer, resuming raises a `RuntimeError`. A paused run was continued by a second process from an SQLite file
  - 7.9: a list needs one condition, a dict needs all. The old setting names still worked. The four parts of the summary come from the default prompt
  - 7.10: without `if not kept`, five tool calls in a row left only `['ai']` in the chat. The docs' hook turned a chat with two tool calls at once into `['human', 'tool', 'ai', 'human']`
  - 7.11: with `raise_error = True` a callback stops the run
- **From the docs or the class, not checked:** that long chats make answers worse, what providers refuse, and the names in Google ADK and Claude Code (web-checked 2026-11-15)
- The stories, the 🎤 answers, 7.10, the comparison in 7.11, the production notes, the interview levels and the design question are added by Claude

## Sources and further reading

- Live-Class-2026, `classes_summary/11 - 01 Aug - Agents, Middleware & Memory.md` and `classes_summary/12 - 08 Aug - Mastering Middleware.md`
- Live-Class-2026, `classes_transcription_summary/11 - 01 Aug - LangChain - Agents, Memory, Middleware.md` and `classes_transcription_summary/12 - 08 Aug - LangChain - Mastering Middleware.md`
- Live-Class-2026, `MIddleware.ipynb` (cells 0 to 56), `Middleware-Architecture-Sketch.ipynb`, the whiteboards `Agent-Middleware-Architecture.pdf` and `Langchain-2-Updated.pdf`, and the folder README, all in `Weekend 06 - 1 Aug/11-12 - 1-8 Aug - Agents, Memory & Middleware/`
- `Assignment_2_Agents_and_Prebuilt_Middleware.ipynb` (questions only; the answers belong to later classes)
- The corrections in 7.4 to 7.10 are from testing, not from the class sources
- LangChain docs: [Middleware overview](https://docs.langchain.com/oss/python/langchain/middleware/overview), read in full 2026-11-15 from its source (`langchain-ai/docs` commit `04d4d4a`), for the hooks in 7.2 (its hook image, `images/middleware_final.png`, was removed on 2026-12-21 because the diagram in 7.2 shows the same). The `interrupt_on` warning, now in Chapter 11, is from testing
- LangChain docs: [Short-term memory](https://docs.langchain.com/oss/python/langchain/short-term-memory), read in full 2026-11-15 from its source (`langchain-ai/docs` commit `04d4d4a`), for the 7.5 intro, the summary image (`images/summary.png`, copied from the page) and the hand-written trim pattern (described in 7.10). The two trimming warnings are from testing
- LangChain docs: [Tools](https://docs.langchain.com/oss/python/langchain/tools), section "Dynamic tool selection" (read 2026-11-15 from its source, `langchain-ai/docs` commit `04d4d4a`), for 7.8. The pass-through pitfall is from testing
- Class 12 recording transcript (8 Aug 2026), uploaded by you; teaching part only (00:10–03:18; the doubt session after it was left out): other names for hooks, "middleware is what engineers always did", "the agent will wait", "remember my decision", RLHF vs HITL
- Google ADK docs: [Types of callbacks](https://adk.dev/callbacks/types-of-callbacks/); Claude Code docs: [Hooks reference](https://code.claude.com/docs/en/hooks) (web-checked 2026-11-15, for the names table in 7.11)

Previous: [Chapter 6, Agents and memory](06-agents-and-memory.md) · Next: [Chapter 8, Prebuilt middleware: limits, fallback and PII](08-prebuilt-middleware-limits-fallback-and-pii.md)
