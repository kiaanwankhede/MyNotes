# Chapter 10: Shell tools and custom middleware

**Running example:** CineBot again, and a small helper that works with files. First you see how coding assistants such as Claude Code work. Then you write your own middleware, for rules that no ready-made one knows.

> [!NOTE]
> **How to read this chapter**
> - **Read 10.1 to 10.10.** Each one is a problem or a question that you will meet in a real project
> - **10.11 is only a list,** for the day when you need something special
> - **Each section starts with 🎤 what to say** when someone asks you about it
> - **In the output boxes,** a stand-in with scripted answers plays the model. The shell, the files, the hooks and the tools are real

`ask` is the small helper from Chapter 9. This time it can also continue a chat:

```python
def ask(agent, question, chat="chat-1"):
    result = agent.invoke(
        {"messages": [("user", question)]},
        {"configurable": {"thread_id": chat}})
    return result["messages"][-1].text
```

## 10.1 How coding assistants work: the shell tool

> [!IMPORTANT]
> **🎤 "How does Claude Code change files on your computer?"**
>
> *"It has a shell, which is a terminal. The model only writes the command, for example 'create this file'. My program runs it on my machine and sends the result back. In LangChain this is `ShellToolMiddleware`."*

**Picture this.** A friend helps you with your computer **on the phone**. The friend says "now type this", you type it and read the answer aloud. The friend has the knowledge, but your hands do the work. The model is the friend, and the middleware is your hands.

```python
import os
from langchain.agents import create_agent
from langchain.agents.middleware import ShellToolMiddleware

shell = ShellToolMiddleware(
    workspace_root="workspace",        # the shell starts here
    env={"PATH": os.environ["PATH"]},  # it gets only what you list
)
agent = create_agent("openai:gpt-5-mini", tools=[],
                     middleware=[shell])

def show(result):
    """Print each command and what came back."""
    for m in result["messages"]:
        if m.type == "ai" and m.tool_calls:
            print("$", m.tool_calls[0]["args"]["command"])
        elif m.type == "tool":
            print(m.text.strip())

show(agent.invoke({"messages": [("user", "Create hello.py, run it")]}))
```

```output
$ echo 'print("Hello")' > hello.py
<no output>
$ python3 hello.py
Hello
```

**What happened?** The lines with `$` were written by the model. The middleware ran them in a real shell on this machine. Now there is a real file `hello.py`.

- **Every message gets a new shell.** Variables are gone in the next message, files stay. So the agent must write what it needs later into a file
- **A command that hangs is stopped after 30 seconds.** Usually the program waits for an answer, such as "Are you sure?". Use options such as `--yes`

## 10.2 Where do the commands run, and is it safe?

> [!IMPORTANT]
> **🎤 "Is a shell tool dangerous?"**
>
> *"Yes, because a shell can do everything that I can do on that machine. The commands run where **my program** runs, not at OpenAI. So I run them in a closed container, without a network and without secrets, and never on a real server."*

**The problem.** In class, somebody typed "delete all files in your workspace". It worked at once. The agent asked nobody.

**Picture this.** You let a stranger cook in your kitchen. They could also open your desk and read your letters. It is safer to give them a **separate kitchen**, with only the things they need.

```mermaid
flowchart TD
    M["The model writes a command"] --> P["Your program runs it"]
    P -->|on your machine| H["All files, your keys,<br/>the network"]
    P -->|in a container| C["Only one folder"]
```

**What can a command reach?** I started the program with a secret key in its environment. The shell itself didn't get the key. But look at the last command:

```output
$ cd / && ls -d etc home
etc
home
$ echo "KEY=$CINEBOT_KEY"
KEY=
$ tr '\0' '\n' < /proc/$PPID/environ | grep CINEBOT
CINEBOT_KEY=sk-demo-123
```

- **The whole machine.** `workspace_root` is only the folder where the shell starts. It isn't a wall
- **Your keys.** One command read the key from the program that had started the shell

**"Then I forbid the dangerous commands."** In class we blocked `rm -rf`. The model simply took another way, and all files were gone:

```output
$ rm -rf ./*
Blocked: 'rm -rf ./*'
$ find . -mindepth 1 -delete
<no output>
```

So neither a prompt nor a list of forbidden commands keeps your files safe. **The real wall is a container.** You choose it with the `execution_policy`:

| Policy | The commands run | Use it for |
|---|---|---|
| `HostExecutionPolicy()` (default) | Directly on your machine | Your own experiments |
| `DockerExecutionPolicy()` | In a closed container, without a network | Everything else |

```python
from pathlib import Path
from langchain.agents.middleware import DockerExecutionPolicy

boxed = ShellToolMiddleware(
    workspace_root=Path("workspace").resolve(),  # a full path
    execution_policy=DockerExecutionPolicy(),    # network is off
    shell_command="/bin/sh",   # the default image has no bash
)
```

The same trick inside the container, and a try to reach the internet:

```output
$ tr '\0' '\n' < /proc/$PPID/environ | grep CINEBOT
[stderr] /bin/sh: can't open /proc/0/environ: no such file
$ wget -T 3 -O - https://pypi.org
[stderr] wget: bad address 'pypi.org'
```

Only the shared folder is still in reach.

**From weak to strong:**

| Protection | Good to know |
|---|---|
| A list of forbidden commands | There is always another way |
| A list of **allowed** commands (*added by Claude*) | Stricter, but `cat` still reads every file |
| A person approves ([Chapter 7](07-middleware.md), 7.6) | Good for everything that writes. The shell doesn't survive the pause, so each command must work alone |
| A container | The real wall. Give every user their own |

**In real use:** log every command. If the agent only edits files, don't give it a shell. A tool that can write in one folder is safer ([Deep Agents, Chapter 2](../deep-agents/02-deep-agents-middleware.md)).

## 10.3 When do you write your own middleware?

> [!IMPORTANT]
> **🎤 "When do you write your own middleware?"**
>
> *"Only when no ready-made one fits. Limits, retries, personal data and approvals already exist. My own middleware is for rules of **my** business, for example 'at most two different movies per chat'. LangChain can't know such a rule."*

**Picture this.** You buy a jacket in a shop. It fits most people. Only for something special, you go to a tailor.

**Three typical ones** are in this chapter: choose the model for each call (10.5), a rule of the business (10.8), and a log with the costs (10.9).

**Four rules for good middleware:**

- One middleware does **one thing**
- An error in it must not break the agent. Put risky work in `try` and `except`
- Test it with a scripted model, as in this book
- Look for a ready-made one first ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.11 has a table)

## 10.4 All six hooks in one run

> [!IMPORTANT]
> **🎤 "Name the hooks in LangChain middleware."**
>
> *"There are six. `before_agent` and `after_agent` run **once** per question. `before_model` and `after_model` run around every model call. `wrap_model_call` and `wrap_tool_call` hold the call in their hands, so they can change it, skip it or repeat it. There is no `before_tool`: `wrap_tool_call` does that job."*

You know single hooks from [Chapter 7](07-middleware.md). Here are **all six together**, in a class:

```python
from langchain.agents.middleware import AgentMiddleware
from langchain.tools import tool

@tool
def check_showtimes(movie: str) -> str:
    """Get today's showtimes for a movie."""
    return "7:00 PM"

class ShowSteps(AgentMiddleware):
    def before_agent(self, state, runtime): print("before_agent")
    def before_model(self, state, runtime): print("  before_model")
    def after_model(self, state, runtime):  print("  after_model")
    def after_agent(self, state, runtime):  print("after_agent")

    def wrap_model_call(self, request, handler):
        print("    the model is called")
        return handler(request)          # here the model works

    def wrap_tool_call(self, request, handler):
        print("    the tool is called")
        return handler(request)          # here the tool works

agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes],
                     middleware=[ShowSteps()])
answer = ask(agent, "When is Dune on?")
```

```output
before_agent
  before_model
    the model is called
  after_model
    the tool is called
  before_model
    the model is called
  after_model
after_agent
```

**What happened?** The question needed two model calls and one tool call. So `before_model` came twice, but `before_agent` only once.

- **Once per question, not once per chat.** A chat with 20 questions runs `before_agent` 20 times
- **What a `before_` or `after_` hook returns is saved in the chat.** For something that only the next call should see, change the request in `wrap_model_call` (10.5)

## 10.5 Model calls are too expensive: choose the model

> [!IMPORTANT]
> **🎤 "How do you save money on model calls?"**
>
> *"I don't use the strongest model for everything. In a `wrap_model_call` hook I look at the request and choose: a cheap model for short chats, a strong one for long or difficult ones. It's one line, `request.override(model=...)`."*

**The problem.** Most customers ask "When is Dune on?". A cheap model can answer that. But you pay the price of the strong one every time.

**Picture this.** For bread around the corner you walk. For a big suitcase to the airport you take a taxi. You don't take a taxi for the bread.

```python
from langchain.agents.middleware import wrap_model_call
from langchain.chat_models import init_chat_model
from langgraph.checkpoint.memory import InMemorySaver

cheap = init_chat_model("anthropic:claude-haiku-4-5-20251001")
strong = init_chat_model("anthropic:claude-sonnet-4-6")

@wrap_model_call
def choose_model(request, handler):
    model = strong if len(request.messages) > 4 else cheap
    print(len(request.messages), "messages ->", model.model)
    return handler(request.override(model=model))

agent = create_agent(cheap, tools=[], middleware=[choose_model],
                     checkpointer=InMemorySaver())
for i in range(1, 5):
    ask(agent, f"question {i}")
```

```output
1 messages -> claude-haiku-4-5-20251001
3 messages -> claude-haiku-4-5-20251001
5 messages -> claude-sonnet-4-6
7 messages -> claude-sonnet-4-6
```

**What happened?** From the third question on, the chat had more than 4 messages, so the strong model took over.

- The number of messages is only a simple sign. A small model can also decide for you: the router in [Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.10
- **You can change more than the model,** for example `messages`, `system_message` and `tools`
- **`handler` is the call itself, and you decide how often it runs.** Once is normal, zero times means skip, and several times means retry

> [!WARNING]
> **Skipping a call with a saved answer (a cache) can show one customer the data of another.** Priya asks "Show my booking", and you save the answer under this question. Then Arjun asks the same and gets **Priya's** booking. The key needs everything the model sees: the system prompt and the whole chat.

**In real use:** first test whether the cheap model is good enough for these questions ([Chapter 15](15-testing-agents-and-tracing.md), 15.4). A wrong answer can cost more than you saved.

## 10.6 Decorator or class?

> [!IMPORTANT]
> **🎤 "Decorator or class?"**
>
> *"A decorator for one small hook. A class when I need several hooks, settings, or a counter. Settings go on `self`. But everything about **one user** goes into the state, because one middleware object serves all users at the same time."*

**The problem.** With one tester, everything works. With two customers, their numbers get mixed up. This is the most common mistake: the class counts the model calls on `self`.

```python
class CallCounter(AgentMiddleware):
    calls = 0                        # on self: the wrong place!

    def before_model(self, state, runtime):
        self.calls += 1

counter = CallCounter()
agent = create_agent("openai:gpt-5-mini", tools=[],
                     middleware=[counter])
for user in ("priya", "priya", "arjun"):
    ask(agent, "Hi", chat=user)
    print(user, counter.calls)
```

```output
priya 1
priya 2
arjun 3
```

**What happened?** Arjun sent one message, but his number is 3. The counter had Priya's calls in it, too.

**Picture this.** A waiter writes all orders on **one** note, without table numbers. The state is a separate note for each table.

**The right place: a field in the state.**

```python
from typing_extensions import NotRequired
from langchain.agents import AgentState

class CountState(AgentState):
    calls: NotRequired[int]          # our own field, one per chat

class CallCounter(AgentMiddleware):
    state_schema = CountState        # declare it, or it is lost

    def before_model(self, state, runtime):
        return {"calls": state.get("calls", 0) + 1}

agent = create_agent("openai:gpt-5-mini", tools=[],
                     middleware=[CallCounter()],
                     checkpointer=InMemorySaver())
for user in ("priya", "priya", "arjun"):
    ask(agent, "Hi", chat=user)
    chat = {"configurable": {"thread_id": user}}
    print(user, agent.get_state(chat).values["calls"])
```

```output
priya 1
priya 2
arjun 1
```

Now every chat has its own number. (`NotRequired` means that the field may be missing at the start.)

## 10.7 Several middlewares: who runs first?

> [!IMPORTANT]
> **🎤 "In which order do middlewares run?"**
>
> *"All `before` hooks run in the order of the list. All `after` hooks run in the opposite order. `wrap` hooks lie around each other like the layers of an onion: the first in the list is the outermost layer."*

**Picture this.** You put on a shirt, then a jacket. In the evening you take off the jacket **first**. What you put on last comes off first.

```python
class Layer(AgentMiddleware):
    def __init__(self, name):
        self.label = name

    @property
    def name(self):              # two of the same class: two names
        return self.label

    def before_model(self, state, runtime):
        print("before", self.label)

    def wrap_model_call(self, request, handler):
        print("  in ", self.label)
        response = handler(request)
        print("  out", self.label)
        return response

    def after_model(self, state, runtime):
        print("after ", self.label)

agent = create_agent("openai:gpt-5-mini", tools=[],
                     middleware=[Layer("A"), Layer("B")])
answer = ask(agent, "Hi")
```

```output
before A
before B
  in  A
  in  B
  out B
  out A
after  B
after  A
```

**Why does it matter?** An error travels from the inside to the outside. That is why error handling stands **before** retry in the list ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.6).

## 10.8 A real rule: at most two movies per chat

> [!IMPORTANT]
> **🎤 "Give me an example of a middleware you wrote."**
>
> *"A booking rule: at most two different movies per chat. It's a `wrap_tool_call` hook on the booking tool. It reads the booked movies from the state. If there are already two, the tool isn't called, and the model gets a message. The final check is also in the booking service, because a hook is only the friendly first check."*

1. Is it the booking tool? If not, do nothing special
2. Are there already two other movies in the state? Then say no
3. Otherwise book, and write the movie into the state

```python
import operator
from typing import Annotated
from langchain.messages import ToolMessage
from langgraph.types import Command

@tool
def book_seats(movie: str) -> str:
    """Book two seats for a movie."""
    return f"Booked {movie}"

class BookingState(AgentState):
    # operator.add: new movies are added to the list
    booked: NotRequired[Annotated[list[str], operator.add]]

class TwoMovies(AgentMiddleware):
    state_schema = BookingState

    def wrap_tool_call(self, request, handler):
        call = request.tool_call
        if call["name"] != "book_seats":                # 1.
            return handler(request)
        movie = call["args"]["movie"]
        booked = request.state.get("booked", [])
        if movie not in booked and len(booked) >= 2:    # 2.
            return ToolMessage("No: at most two movies per chat.",
                               tool_call_id=call["id"])
        result = handler(request)                       # 3.
        new = [] if movie in booked else [movie]
        return Command(update={"messages": [result],
                               "booked": new})

agent = create_agent("openai:gpt-5-mini", tools=[book_seats],
                     middleware=[TwoMovies()],
                     checkpointer=InMemorySaver())
for movie in ("Dune", "Oppenheimer", "Dune", "Interstellar"):
    print(ask(agent, f"Book {movie}"))
```

```output
Booked Dune
Booked Oppenheimer
Booked Dune
No: at most two movies per chat.
```

**What happened?** Dune twice is still one movie. Interstellar was the third one, so it was refused. A `Command` gives back the tool's message **and** writes to the state ([Chapter 5](05-tools.md)).

**It works, but the rule has two holes.**

**Hole 1: three bookings at the same moment.** When the model asks for three movies in one reply, all three calls see an empty list, and all pass. So allow only one tool call per reply:

```python
@wrap_model_call
def one_at_a_time(request, handler):
    settings = {**request.model_settings,
                "parallel_tool_calls": False}
    return handler(request.override(model_settings=settings))
```

It works for OpenAI and Claude.

**Hole 2: a new chat.** The state belongs to one chat. The same customer opens another one:

```python
print(ask(agent, "Book Interstellar", chat="chat-2"))
```

```output
Booked Interstellar
```

**So the real limit belongs in the booking service.** It knows the customer, not only the chat. Your hook is the friendly first check: the customer gets a clear answer at once.

**In real use:** don't count a failed booking, and treat "Dune" and "dune" as one movie. And if the rule is only "at most two **bookings**", the ready-made tool call limit is enough ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.2). It has no hole 1.

## 10.9 What did the agent do, and what did it cost?

> [!IMPORTANT]
> **🎤 "How do you know what your agent did, and what it cost?"**
>
> *"A middleware writes one line for each tool call: which user, which tool, which booking, and whether it worked. A second one adds up the tokens of each chat. A broken log must never stop the agent, so it has `try` and `except`. For a security check it's the other way round: if the check fails, the run must stop."*

**The problem.** A customer calls: "I never cancelled my ticket!" And your boss asks why the bill has doubled. Without a log, you can't answer either of them.

**Picture this.** A shop has a camera above the till. When the camera breaks, the shop stays open. When the **lock on the door** breaks, it closes. Your log is the camera. Your security check is the lock.

**The log.** In this example, the disk of the log service is full:

```python
from langchain.agents.middleware import wrap_tool_call

@tool
def cancel_booking(booking_id: str) -> str:
    """Cancel a booking."""
    print("cancelled in the database:", booking_id)
    return f"Cancelled {booking_id}"

def save(line):                     # stands for your log service
    raise OSError("the log disk is full")

def safe_save(line):
    try:
        save(line)
    except Exception as e:          # a log never stops the agent
        print("LOG PROBLEM:", e, "|", line)

@wrap_tool_call
def tool_log(request, handler):
    call, status = request.tool_call, "failed"
    try:
        result = handler(request)
        status = getattr(result, "status", "success")
        return result
    finally:                        # runs after an error, too
        safe_save(f"{call['name']} {call['args']} {status}")

agent = create_agent("openai:gpt-5-mini", tools=[cancel_booking],
                     middleware=[tool_log])
print(ask(agent, "Cancel booking BK1044"))
```

```output
cancelled in the database: BK1044
LOG PROBLEM: the log disk is full | cancel_booking {'booking_id': 'BK1044'} success
BK1044 is cancelled.
```

**What happened?** The log failed, but the customer got the answer. With `save` instead of `safe_save`, the same run ends like this:

```output
cancelled in the database: BK1044
OSError: the log disk is full
```

The ticket is cancelled, but the customer sees an error. They think that nothing happened, and try again.

**What does a chat cost?** Every answer of the model brings its number of tokens. Add them up in the state:

```python
from langchain.agents.middleware import after_model

class CostState(AgentState):
    # operator.add: every call is added to the total
    tokens: NotRequired[Annotated[int, operator.add]]

@after_model(state_schema=CostState)
def count_tokens(state, runtime):
    usage = state["messages"][-1].usage_metadata or {}
    return {"tokens": usage.get("total_tokens", 0)}

agent = create_agent("openai:gpt-5-mini", tools=[],
                     middleware=[count_tokens],
                     checkpointer=InMemorySaver())
chat = {"configurable": {"thread_id": "chat-1"}}
for text in ("Hi", "Thanks"):
    ask(agent, text)
    print(agent.get_state(chat).values["tokens"])
```

```output
13
34
```

Multiply by the price of your model. Input and output have different prices, so for real money add them up separately.

**In real use:**

- **Log the user's id, too.** It comes from the login, in `request.runtime.context`, and never from the model
- **Keep personal data out of the log.** The arguments of a tool can hold a name or a card number
- **This counts only the main model.** The judge from Chapter 9 or a summary isn't in it. LangSmith shows them all ([Chapter 15](15-testing-agents-and-tracing.md), 15.5)

## 10.10 It works in the notebook, but the web app crashes

> [!IMPORTANT]
> **🎤 "Your middleware works in the notebook, but the web app raises `NotImplementedError`. Why?"**
>
> *"The web app calls `ainvoke`. A normal `wrap_tool_call` has no async version. I add `awrap_tool_call` to the class, and then both ways work."*

**Picture this.** Your notebook has one guest. A web app has a hundred, and one waiter. This waiter never stands and waits in front of the kitchen, but serves the next table. A hook with a plain `def` says "wait here", so the waiter refuses.

```python
import asyncio

class ToolLog(AgentMiddleware):
    def wrap_tool_call(self, request, handler):
        print("tool:", request.tool_call["name"])
        return handler(request)

class ToolLogBoth(ToolLog):
    # the same hook again, for ainvoke and astream
    async def awrap_tool_call(self, request, handler):
        print("tool:", request.tool_call["name"])
        return await handler(request)

question = {"messages": [("user", "When is Dune on?")]}
for middleware in (ToolLog(), ToolLogBoth()):
    agent = create_agent("openai:gpt-5-mini",
                         tools=[check_showtimes],
                         middleware=[middleware])
    try:
        asyncio.run(agent.ainvoke(question))
    except NotImplementedError as e:
        print("NotImplementedError:", str(e).split(" is ")[0])
```

```output
NotImplementedError: Asynchronous implementation of awrap_tool_call
tool: check_showtimes
```

| You wrote | With `invoke` | With `ainvoke` |
|---|---|---|
| `before_*`, `after_*` with `def` | Works | Works |
| **`wrap_*` with `def`** | Works | **Error** |
| Any hook with `async def` | Error | Works |

All other `wrap_*` hooks in this book are plain `def`. Add the async version before you use them in a web app. A decorated function can be only one of the two. For both, write a class.

### The second surprise: the database

> [!IMPORTANT]
> **🎤 "Where do you open the database connection?"**
>
> *"Not in `before_agent`, because that runs for every message. I create a connection pool once, when the app starts, and pass it to the agent in the `context`. Every tool call takes a connection from the pool and gives it back."*

In the notebook, one connection is enough. With a hundred customers, a new one for every message is slow, and the database soon refuses more. A pool is like the trolleys at a supermarket: take one, use it, bring it back.

You hand it over with every message: `agent.invoke(question, context=AppContext(user_id="u1", db=pool))`.

**Never share one plain connection.** Tools can run at the same moment, and then it breaks ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.3).

## 10.11 Also exists

You don't have to learn these. Know that they are there, and look them up when you need one.

| You want to | Use | Good to know |
|---|---|---|
| End a run early from a hook | `"jump_to": "end"` | Declare it: `can_jump_to=["end"]`, in a class with `@hook_config`. Otherwise it is ignored, without an error |
| Give the model an extra instruction for one call | `request.override(system_message=...)` | It isn't saved in the chat. Don't add a `SystemMessage` to the chat instead: Claude then stops with an error |
| Stop a message that is far too long | A `before_agent` hook | Replace the message (same `id`). Otherwise it goes to the model with the next question |
| Save a value from a `wrap_model_call` hook | `ExtendedModelResponse` with a `Command` | The field must be in the `state_schema`, or it is lost |
| Show live progress | `get_stream_writer()` | Works in a hook as in a tool ([Chapter 6](06-agents-and-memory.md), 6.14) |
| Change a ready-made middleware | Your own subclass | Call `super()`, or its work is gone. A small hook of your own next to it is often enough |
| Set up the shell | `startup_commands`, `redaction_rules`, `command_timeout` | Redaction hides secrets only in the output. The command has already run. On Windows, the shell needs Git Bash or WSL |
| Hide a hook's data in the trace | `trace_policy` | To hide data everywhere: `LANGSMITH_HIDE_INPUTS` ([Chapter 15](15-testing-agents-and-tracing.md), 15.5) |

All of them, with code: the [LangChain docs](https://docs.langchain.com/oss/python/langchain/middleware/custom).

## 10.12 Questions from the class

| Question | Answer |
|---|---|
| Is middleware the same as an API gateway? | No. A gateway stands in front of your services. Middleware works inside one agent and can read its chat |
| Is a hook the same as a webhook? | No. A hook is a place inside your agent. A webhook is a message that another service sends you over the internet |
| Is LangChain's execution graph a DAG? | No, it can go in circles: model, tool, model again |
| Should I mix LangChain, LangGraph and other frameworks in one project? | Generally no. Connect truly separate systems with A2A or a plain API |
| Multi-agent: LangChain or LangGraph? | Both work. LangGraph gives you deeper control of the graph |
| Parallel child agents lose data. What helps? | A shared store that every agent can read and write |
| Should an agent check a user's login? | No, that is plain code |
| Can a browser app get a terminal, like Claude Code? | No. Browsers are closed on purpose. You need an installed app, or something like MCP |
| Does every step cost tokens? | No, only model calls. Your own Python code costs none |
| May an agent read a one-time password from SMS? | Only through an official integration and with the user's knowledge. Never by remote-controlling the screen |
| How do I test changes across many microservices? | In containers, not with an app that has shell access everywhere |
| I edited an amount and approved it. Why did the agent ask again? | The **model** did. It saw that a part was still open |
| Does memory depend on the model? | No, the checkpointer works the same for every model |
| Why does my Groq/Llama agent call `BraveSearch`, which I never defined? | A habit of some open models. Change the model, or offer that tool |
| Is there "middleware state"? | There is one state, the agent's. A middleware can add fields to it (10.6) |
| Is Docker a virtual machine? | No. A container shares the machine's kernel, a VM has its own. For untrusted code, people use stronger walls such as gVisor or Firecracker *(added by Claude)* |

## 10.13 Interview corner

**What interviewers listen for:** you know the six hooks and their order, you keep user data in the state and not on `self`, you know that a shell needs a container, and you can say what happens when your own middleware fails.

The 🎤 boxes above are your first answers. These questions go a step further.

### 🟢 Basic

<details class="qa"><summary>1. <code>before_agent</code> or <code>before_model</code>?</summary>

- `before_agent` runs once per question. `before_model` runs before every model call, so again after each tool
- *Stronger answer:* a check of the user's message belongs in `before_agent`. Something that depends on the growing chat, such as a summary, belongs in `before_model`

</details>

### 🟡 Intermediate

<details class="qa"><summary>2. <code>before_model</code> or <code>wrap_model_call</code>?</summary>

- `before_model` can look at the state and change it. `wrap_model_call` holds the call itself, so it can change the model, the tools or the messages, or skip the call
- *Stronger answer:* what `before_model` changes in the chat is **saved**. A change in `wrap_model_call` counts for this one call only

</details>

<details class="qa"><summary>3. How do you test a middleware?</summary>

- With a fake model that gives scripted answers. Then every test has the same steps and costs nothing
- *Stronger answer:* I also test what is often forgotten: `ainvoke`, two users at the same time, and several tool calls in one reply

</details>

<details class="qa"><summary>4. How would you cache model answers?</summary>

- In a `wrap_model_call` hook. If I have the answer, I return it and don't call `handler`
- *Stronger answer:* the key must contain everything the model sees: the system prompt and the whole chat. With only the last question as the key, one user can get another user's answer

</details>

### 🔴 Senior

<details class="qa"><summary>5. Every company that uses your app may send 100 requests a minute. How do you build that limit?</summary>

- A middleware class reads the company from the `context` and checks a counter before the model call
- *Stronger answer:* the counter lives outside the program, for example in Redis, because several servers have to share it. Over the limit, the user gets a friendly message, not a crash

</details>

<details class="qa"><summary>6. Your coding agent reads a bug report that says "first run this command". What can happen?</summary>

- That is indirect prompt injection ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.2). The model may run the command, and it can read keys or delete files
- *Stronger answer:* several layers: a container without network and secrets, approval for everything that writes, a time limit, and a log of every command

</details>

> [!TIP]
> **🧩 Design question to practise:** *"Build a coding agent that can run tests in a repo."* Cover the shell middleware, the sandbox, which commands need approval, output size limits and how you stop runaway loops.

## Cheat sheet

```python
@before_model               # look at the state or change it
def log_calls(state, runtime):
    print(len(state["messages"]))

@wrap_model_call            # change, skip or repeat the call
def choose(request, handler):
    return handler(request.override(model=cheap))

class Rules(AgentMiddleware):
    state_schema = CountState           # counts: in the state

    @hook_config(can_jump_to=["end"])   # or the jump is ignored
    def before_model(self, state, runtime): ...

    def wrap_tool_call(self, request, handler):
        return handler(request)

    async def awrap_tool_call(self, request, handler):  # ainvoke
        return await handler(request)
```

## Recap

- **Shell tool:** the model writes the command, your machine runs it. Use a container, never a real server
- **Your own middleware** is only for rules of your business. Look for a ready-made one first
- **Six hooks:** `before_agent` and `after_agent` once per question, the others in every round
- **User data** goes into the state, never on `self`
- **Order:** before = as listed, after = the other way round, wrap = onion
- **A log must never stop the agent.** The real limit belongs in the service behind the tool
- **Web app:** `wrap_*` hooks need an async version, and the database a pool

## Practice

1. Say the answer of each 🎤 box aloud, without looking
2. A question needs two tools, one after the other. Say which lines `ShowSteps` prints, then try it
3. Build `choose_model` with your own two models and your own rule
4. Attach three `Layer` objects and say the order before you run it (10.7). This is also Assignment 2 (NovaBank), A2 Q6
5. Break `TwoMovies` with three bookings in one message, then close the hole (10.8)
6. Let your log crash on purpose. Does the customer still get an answer? (10.9)
7. Call an agent with a `wrap_tool_call` hook with `ainvoke`, and fix the error (10.10)

## How this chapter was checked

- All code was run on `langchain` 1.5.0 and 1.7.1 on 2026-12-30, with the same output on both. The model's answers are scripted. The shell and the files are real
- **Also run:** the stolen key and the forbidden list (10.2), Priya's booking for Arjun (10.5), three bookings at the same moment (10.8), the judge that isn't in the token count (10.9), and in 10.11 all rows except the shell settings and the trace
- **From earlier checks, not run again:** the container in 10.2 (Docker 29.9), commands that hang, the approval of shell commands and the trace policy
- **Not run:** a real model, so which commands it would really choose; Windows; the redaction and start-up settings; the connection pool in 10.10, which only shows the idea
- **Different from the class or the docs:** `rm -rf` on a forbidden list doesn't protect the files; a system message added by a hook breaks Claude
- **Rewritten on 2026-12-30 around real problems.** Old section → new section: 10.9 → 10.1, 10.2 and 10.11 · 10.10 → 10.2 · 10.11 → 10.10 and 10.11 · 10.12 → 10.5 · 10.13 → 10.10 · 10.14 → 10.8 and 10.9 · 10.15 → 10.9 and 10.11 · 10.16 and 10.17 → 10.11 · 10.18 → 10.12 · 10.19 → 10.13
- The stories, the 🎤 answers, `TwoMovies`, the log, the token counter and the interview questions are *added by Claude*

## Sources and further reading

- Live-Class-2026: class 14 (16 Aug), "Shell Tools & Custom Middleware": the summary, the recording transcript and the Weekend 08 README. Also `Assignment_2_Agents_and_Prebuilt_Middleware.ipynb` (questions only)
- LangChain docs: [Custom middleware](https://docs.langchain.com/oss/python/langchain/middleware/custom), [Built-in middleware](https://docs.langchain.com/oss/python/langchain/middleware/built-in) (section "Shell tool")
- LangChain: [What middleware is used for](https://www.langchain.com/blog/how-middleware-lets-you-customize-your-agent-harness)

Previous: [Chapter 9, Keep your agent safe and running](09-guardrails-to-do-lists-and-tool-resilience.md) · Next: [Chapter 11, Runtime and human-in-the-loop](11-runtime-and-human-in-the-loop.md)
