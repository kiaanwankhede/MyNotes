# Chapter 10: Shell tools and custom middleware

**Running example:** CineBot again, and a small helper that works with files. First you see how coding assistants such as Claude Code work. Then you write your own middleware, for rules that no ready-made one knows.

> [!NOTE]
> **How to read this chapter**
> - **First read: 10.1 to 10.8.** That is all you need for everyday work
> - **Later: 10.9 to 10.17.** Special cases. Come back when you need one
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

## 10.2 Where do the commands run?

> [!IMPORTANT]
> **🎤 "Is a shell tool dangerous?"**
>
> *"Yes, because a shell can do everything that I can do on that machine. The commands run where **my program** runs, not at OpenAI. So I run them in a closed container, without a network and without secrets, and never on a real server."*

**Picture this.** You let a stranger cook in your kitchen. They could also open your desk and read your letters. It is safer to give them a **separate kitchen**, with only the things they need.

**`workspace_root` is only the folder where the shell starts.** It isn't a wall: `cd /` works, too. The real wall is the `execution_policy`:

| Policy | The commands run | Use it for |
|---|---|---|
| `HostExecutionPolicy()` (default) | Directly on your machine | Your own experiments |
| `DockerExecutionPolicy()` | In a closed container, without a network | Everything else |

> [!WARNING]
> **In class, "delete all files in your workspace" worked at once.** The agent asked nobody. Use a container, and let a person approve (10.10).

## 10.3 When do you write your own middleware?

> [!IMPORTANT]
> **🎤 "When do you write your own middleware?"**
>
> *"Only when no ready-made one fits. Limits, retries, personal data and approvals already exist. My own middleware is for rules of **my** business, for example 'at most two different movies per chat'. LangChain can't know such a rule."*

**Picture this.** You buy a jacket in a shop. It fits most people. Only for something special, you go to a tailor.

**CineBot's rules that no shop sells:** at most two **different** movies per chat (10.8), a note when the bot names another cinema, and a log of every cancellation (both in 10.14).

**Four rules for good middleware:**

- One middleware does **one thing**
- An error in it must not break the agent. Put risky work in `try` and `except`
- Test it with a scripted model, as in this book
- Look for a ready-made one first ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.14 has a table)

## 10.4 All six hooks in one run

> [!IMPORTANT]
> **🎤 "Name the hooks in LangChain middleware."**
>
> *"There are six. `before_agent` and `after_agent` run **once** per question. `before_model` and `after_model` run around every model call. `wrap_model_call` and `wrap_tool_call` hold the call in their hands, so they can change it, skip it or repeat it. There is no `before_tool`: `wrap_tool_call` does that job."*

You wrote your first hooks in [Chapter 7](07-middleware.md), 7.3 and 7.4. New here: **all six together**, in a class:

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
- **A hook isn't a webhook.** A hook is a place inside your agent. A webhook is a message that another service sends you over the internet

## 10.5 Choose the model for each call

> [!IMPORTANT]
> **🎤 "How do you save money on model calls?"**
>
> *"I don't use the strongest model for everything. In a `wrap_model_call` hook I look at the request and choose: a cheap model for short chats, a strong one for long or difficult ones. It's one line, `request.override(model=...)`."*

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
- **You can change more than the model:** `messages`, `system_message`, `tools`, `tool_choice`, `response_format` and `model_settings`

**`handler` is the call itself, and you decide how often it runs:** once is normal, zero times means skip, and several times means retry (10.12).

## 10.6 Decorator or class?

> [!IMPORTANT]
> **🎤 "Decorator or class?"**
>
> *"A decorator for one small hook. A class when I need several hooks, settings, or a counter. Settings go on `self`. But everything about **one user** goes into the state, because one middleware object serves all users at the same time."*

**This is the most common mistake.** The class counts the model calls on `self`:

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

Now every chat has its own number.

- A class can bring its own tools, too: `tools = [my_tool]`
- In a class, the hook must have the exact name, and its second parameter must be called `runtime`
- **Web apps use `ainvoke`.** Then a `wrap_*` hook needs a second, async version (10.13)
- `NotRequired` means that the field may be missing at the start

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

**The plan in words:**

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

**What happened?** Dune twice is still one movie. Interstellar was the third one, so it was refused.

- **In a real app,** don't count a failed booking, and treat "Dune" and "dune" as one movie
- **Two answers are possible:** a `ToolMessage` alone, or a `Command` when you also want to write to the state ([Chapter 5](05-tools.md) explains both)
- **A ready-made one is enough** if the rule were "at most two **bookings**": the tool call limit from [Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.2

> [!WARNING]
> **The rule has a hole.** If the model books three movies **at the same moment**, all three calls see an empty list, and all pass. How to close it: 10.14.

> [!TIP]
> **First read done.** You can write your own middleware, you know where to keep data, and you know who runs first. Go on to [Chapter 11](11-runtime-and-human-in-the-loop.md), and come back to the rest when you need it.

## 10.9 The shell tool in detail

*Later reading.*

> [!IMPORTANT]
> **🎤 "The agent set a variable, and in the next message it was gone. Why?"**
>
> *"Every message gets a **new** shell. Inside one message, variables and the current folder stay. After it, only files are left. So the agent must write everything it needs later into a file."*

The agent from 10.1, with two messages. The first one sets a variable and writes a file:

```python
for text in ("Set NAME, write a note", "What is NAME now?"):
    print("user:", text)
    show(agent.invoke({"messages": [("user", text)]}))
```

```output
user: Set NAME, write a note
$ export NAME=Dune; echo hi > note.txt
<no output>
$ echo "NAME=$NAME"
NAME=Dune
user: What is NAME now?
$ echo "NAME=$NAME"; cat note.txt
NAME=
hi
```

The file is still there. The variable isn't. Without `workspace_root`, even the files are gone afterwards.

**When a command hangs,** the tool stops it after 30 seconds:

- **A program waits for input,** for example "Are you sure?". Give the input with the command, or use options such as `--yes`
- **The output has no line break at the end.** The tool thinks that more is coming. Add `; echo`

**Settings:**

| Setting | What it does |
|---|---|
| `env` | The variables the shell gets. It starts with none of yours |
| `startup_commands`, `shutdown_commands` | Run when the shell opens and closes |
| `redaction_rules` | Hides secrets in the output. It works **after** the command, so it can't stop a command from sending them away |
| `command_timeout`, `max_output_lines` | Belong to the policy. Defaults: 30 seconds, 100 lines |
| `shell_command` | Default `/bin/bash`. **On Windows** use Git Bash or WSL, because PowerShell doesn't work (read in the source, not tested) |

## 10.10 Make the shell tool safe

*Later reading.*

> [!IMPORTANT]
> **🎤 "How do you make sure that a coding agent deletes nothing outside its folder?"**
>
> *"Not with the prompt, and not with a list of forbidden commands, because there is always another way to delete a file. I run it in a container that sees only this one folder, without a network and without secrets. And a person approves everything that writes."*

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

- **The whole machine:** `cd /` just works
- **Your keys:** one command read the key from the program that had started the shell
- **Other users' files:** all users of this agent share one folder. Give every user an own container
- **Text from outside is dangerous here.** An email or a web page can tell the model to run a command ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.12)

**The best protection is a container:**

```python
from pathlib import Path
from langchain.agents.middleware import DockerExecutionPolicy

boxed = ShellToolMiddleware(
    workspace_root=Path("workspace").resolve(),  # a full path
    execution_policy=DockerExecutionPolicy(),    # network is off
    shell_command="/bin/sh",   # the default image has no bash
)
```

The same commands inside the container:

```output
$ tr '\0' '\n' < /proc/$PPID/environ | grep CINEBOT
[stderr] /bin/sh: can't open /proc/0/environ: no such file
$ wget -T 3 -O - https://pypi.org
[stderr] wget: bad address 'pypi.org'
```

The key, the network and the rest of the machine are out of reach. Only the shared folder isn't. Without the full path and `/bin/sh` you get a confusing error.

**A person can approve each command** with `HumanInTheLoopMiddleware(interrupt_on={"shell": True})`. But the shell doesn't survive a pause: variables are lost, files aren't. So every command must work alone, for example `cd /app && ./run.sh`.

**What about a list of forbidden commands?** In class we blocked `rm -rf`. The model simply took another way:

```output
$ rm -rf ./*
Blocked: 'rm -rf ./*'
$ find . -mindepth 1 -delete
<no output>
```

All files were gone. So this is no protection. It only slows an agent down.

**From weak to strong:**

| Protection | Good to know |
|---|---|
| A list of forbidden commands | There is always another way |
| A list of **allowed** commands (*added by Claude*) | Stricter: only `ls`, `cat`, `pytest`…, and no `;`, `\|`, `>` or `$(...)`. But `cat` still reads every file |
| A person approves | Good for everything that writes |
| A container | The real wall |

Keep a log of every command (*added by Claude*). For editing files, a tool that can only write in one folder is safer than a shell ([Deep Agents, Chapter 2](../deep-agents/02-deep-agents-middleware.md)).

## 10.11 Database connections and other traps in `before` hooks

*Later reading.*

> [!IMPORTANT]
> **🎤 "Where do you open the database connection?"**
>
> *"Not in `before_agent`, because that runs for every message. I create a connection pool once, when the app starts, and pass it to the agent in the `context`. Every tool call takes a connection from the pool and gives it back."*

```python
# once, when the app starts
pool = create_pool(...)

# with every message
agent.invoke(question, context=AppContext(user_id="u1", db=pool))
```

A whole example with a context and a database is in [Chapter 11](11-runtime-and-human-in-the-loop.md), 11.12.

**Never share one plain connection.** Tools can run at the same moment, and then it breaks ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.3).

**Trap: a system message in the chat.** This hook adds a hint for the model:

```python
from langchain.agents.middleware import before_model
from langchain.messages import SystemMessage

@before_model
def add_note(state, runtime):
    return {"messages": [SystemMessage("This is a VIP.")]}

agent = create_agent("anthropic:claude-sonnet-4-6", tools=[],
                     system_prompt="You are CineBot.",
                     middleware=[add_note])
try:
    ask(agent, "Hi")
except ValueError as e:
    print(e)
```

```output
Received multiple non-consecutive system messages.
```

With OpenAI it works, with Claude it doesn't. And the hint stays in the saved chat. For a hint that only the next call needs, change the request (10.15).

**Trap: hiding data too early.** If `BK1044` is removed before the model, your tool gets the hidden value too. Use a vault ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.12).

## 10.12 Skip or repeat a model call: cache and retry

*Later reading.*

> [!IMPORTANT]
> **🎤 "How would you cache model answers?"**
>
> *"In a `wrap_model_call` hook. If I have the answer, I return it and don't call `handler`. The key must contain **everything** the model sees: the system prompt and the whole chat. With only the last question as the key, one user can get another user's answer."*

```python
from langchain.agents.middleware import ModelResponse
from langchain.messages import AIMessage

cache = {}

@wrap_model_call
def cached(request, handler):
    chat = tuple((m.type, m.text) for m in request.messages)
    key = (request.system_prompt, chat)
    if key in cache:
        print("  from the cache")      # handler isn't called
        return ModelResponse(result=[AIMessage(cache[key])])
    response = handler(request)
    cache[key] = response.result[-1].text
    return response

for user in ("Priya", "Priya", "Arjun"):
    agent = create_agent("openai:gpt-5-mini", tools=[],
                         system_prompt=f"The user is {user}.",
                         middleware=[cached])
    print(user, "->", ask(agent, "Show my booking"))
```

```output
Priya -> Your booking is BK1044.
  from the cache
Priya -> Your booking is BK1044.
Arjun -> You have no booking.
```

**What happened?** Priya's second question cost nothing. Arjun asked the same, but his system prompt is different, so the key is different.

- **With only the last message as the key,** Arjun got **Priya's** booking (checked)
- **With tools,** put the tool calls into the key too, and keep only finished answers
- Ready-made caches: [Chapter 3](03-models-messages-and-parameters.md), 3.8

**Retry** is the opposite: call `handler` several times. In real projects use `ModelRetryMiddleware` ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.8).

## 10.13 Async: your hook crashes in the web app

*Later reading.*

> [!IMPORTANT]
> **🎤 "Your middleware works in the notebook, but the web app raises `NotImplementedError`. Why?"**
>
> *"The web app calls `ainvoke`. A normal `wrap_tool_call` has no async version. I add `awrap_tool_call` to the class, and then both ways work."*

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

- All other `wrap_*` hooks in this book are plain `def`. Add the async version before you use them in a web app
- A decorated function can be only one of the two. For both, write a class
- **Async hooks don't run at the same time.** They still run one after the other. Async helps your **server**: while one user's hook waits, it can serve others

## 10.14 CineBot's three rules in one class

*Later reading.*

> [!IMPORTANT]
> **🎤 "What can go wrong with a limit in a `wrap_tool_call` hook?"**
>
> *"Several calls in one turn. They run together and all see the same old state, so all of them pass. I can count in `after_model`, where I see all calls at once, or allow only one tool call per turn. And the real limit is always in the booking service."*

**Rule 1** is `TwoMovies` from 10.8. Now we close its hole: only one tool call per turn. It works for OpenAI and Claude:

```python
@wrap_model_call
def one_at_a_time(request, handler):
    settings = {**request.model_settings,
                "parallel_tool_calls": False}
    return handler(request.override(model_settings=settings))
```

The ready-made `ToolCallLimitMiddleware` doesn't have the hole. It counts **before** the tools run.

**Rules 2 and 3** (*added by Claude*): report when the bot names another cinema, and log every cancellation, also a failed one:

```python
class CineBotLog(AgentMiddleware):
    def after_model(self, state, runtime):              # rule 2
        if "StarScreen" in state["messages"][-1].text:
            print("LOG: the bot named StarScreen")

    def wrap_tool_call(self, request, handler):         # rule 3
        call = request.tool_call
        status = "failed"
        try:
            result = handler(request)
            status = result.status
            return result
        finally:                       # runs after an error, too
            if call["name"] == "cancel_booking":
                print("LOG:", call["args"]["booking_id"], status)

@tool
def cancel_booking(booking_id: str) -> str:
    """Cancel a booking."""
    return f"Cancelled {booking_id}"

agent = create_agent("openai:gpt-5-mini", tools=[cancel_booking],
                     middleware=[CineBotLog()])
answer = ask(agent, "Cancel booking BK1044")
answer = ask(agent, "Where else can I watch it?")
```

```output
LOG: BK1044 success
LOG: the bot named StarScreen
```

- In a real app, use `logging` and add the user's id. It comes from `request.runtime.context`, never from the model
- Rule 2 only reports. It doesn't block the answer
- If a tool returns a `Command`, there is no `.status`. Then use `getattr(result, "status", "success")`

## 10.15 More examples

*Later reading.*

> [!IMPORTANT]
> **🎤 "What have you used custom middleware for?"**
>
> *"Four typical things: extra instructions for one call, a log of every tool call, a stop for messages that are far too long, and counting the cost of each chat."*

The log is in 10.14. Here are the other three.

**Extra instructions for one call.** They aren't saved in the chat:

```python
@wrap_model_call
def add_policy(request, handler):
    old = request.system_prompt or ""     # None without a prompt
    new = SystemMessage(old + "\nRefunds: up to 2 hours before.")
    return handler(request.override(system_message=new))
```

A long text that is the same every time is cheaper with prompt caching ([Chapter 3](03-models-messages-and-parameters.md), 3.8).

**A message that is far too long** (class 14):

```python
from langchain.agents.middleware import before_agent
from langchain.messages import HumanMessage

@before_agent(can_jump_to=["end"])
def not_too_long(state, runtime):
    last = state["messages"][-1]
    if len(last.text) > 30_000:            # about 8,000 tokens
        # the same id replaces the long message in the chat
        short = HumanMessage("[too long, removed]", id=last.id)
        reply = AIMessage("Too long. Please shorten it.")
        return {"messages": [short, reply], "jump_to": "end"}

agent = create_agent("openai:gpt-5-mini", tools=[],
                     middleware=[not_too_long],
                     checkpointer=InMemorySaver())
print(ask(agent, "word " * 50_000))
```

```output
Too long. Please shorten it.
```

**Replace the message, don't only answer it.** Otherwise it stays in the chat and goes to the model with the next question (checked).

**The cost of each chat** (*added by Claude*):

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
for text in ("Hi", "Thanks"):
    ask(agent, text)
    print(agent.get_state(
        {"configurable": {"thread_id": "chat-1"}}).values["tokens"])
```

```output
13
34
```

Multiply by your model's price. For a total per **user**, log the number with the user's id. LangSmith shows it, too ([Chapter 15](15-testing-agents-and-tracing.md), 15.5).

## 10.16 Jumps, state and live progress

*Later reading.*

> [!IMPORTANT]
> **🎤 "Your hook returns `jump_to: end`, but the agent goes on. Why?"**
>
> *"I forgot to declare the jump. A hook must say `can_jump_to=['end']`, or the jump is ignored, without an error. I test this with a scripted model and count the model calls."*

**A jump leaves the normal way.** Targets are `"end"`, `"model"` and `"tools"`. You saw the decorator in 10.15. In a class it looks like this:

```python
from langchain.agents.middleware import hook_config

class StopAfterTool(AgentMiddleware):
    @hook_config(can_jump_to=["end"])        # needed for the jump
    def before_model(self, state, runtime):
        if state["messages"][-1].type == "tool":
            stop = AIMessage("I stopped after one tool call.")
            return {"messages": [stop], "jump_to": "end"}

agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes],
                     middleware=[StopAfterTool()])
print(ask(agent, "When is Dune on?"))
```

```output
I stopped after one tool call.
```

Without `hook_config` the message was added, but the agent went on to the model. And always say something when you jump to the end. Otherwise the user gets no answer.

**Write to the state from a `wrap_model_call` hook.** It must return the model's answer, so the update travels next to it:

```python
from langchain.agents.middleware import ExtendedModelResponse

class LayerState(AgentState):
    used: NotRequired[str]

@wrap_model_call(state_schema=LayerState)
def remember_model(request, handler):
    response = handler(request)
    update = Command(update={"used": request.model.model_name})
    return ExtendedModelResponse(model_response=response,
                                 command=update)

agent = create_agent("openai:gpt-5-mini", tools=[],
                     middleware=[remember_model])
print(agent.invoke({"messages": [("user", "Hi")]})["used"])
```

```output
gpt-5-mini
```

- **Forgot the `state_schema`?** The value is lost, without an error
- **Two hooks write the same field?** An error, until you add a reducer such as `operator.add` in 10.15

**Send live progress** to whoever is streaming the run ([Chapter 6](06-agents-and-memory.md), 6.14):

```python
from langchain.agents.middleware import wrap_tool_call
from langgraph.config import get_stream_writer

@wrap_tool_call
def progress(request, handler):
    write = get_stream_writer()
    write(f"started {request.tool_call['name']}")
    result = handler(request)
    write("finished")
    return result

agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes],
                     middleware=[progress])
for part in agent.stream(question, stream_mode="custom"):
    print(part)
```

```output
started check_showtimes
finished
```

**Hide a hook's data in the trace** with `trace_policy = TracePolicy(process_inputs=omit_payload)`. It hides only this hook's own entry. To hide the data everywhere, use `LANGSMITH_HIDE_INPUTS` ([Chapter 15](15-testing-agents-and-tracing.md), 15.5).

## 10.17 Change a ready-made middleware

*Later reading.*

> [!IMPORTANT]
> **🎤 "You extended `PIIMiddleware`, and now nothing is hidden. Why?"**
>
> *"My method replaced the original one. I must call `super()` to keep its work. Often I don't need a subclass at all: I put my own small middleware next to the ready-made one in the list."*

```python
from langchain.agents.middleware import PIIMiddleware

class Broken(PIIMiddleware):
    def before_model(self, state, runtime):
        return None                  # the original never runs

class Works(PIIMiddleware):
    def before_model(self, state, runtime):
        # your own work here, then the original's work
        return super().before_model(state, runtime)

mail = {"messages": [("user", "I'm priya@example.com")]}
for cls in (Broken, Works):
    agent = create_agent("openai:gpt-5-mini", tools=[],
                         middleware=[cls("email")])
    print(cls.__name__, "->", agent.invoke(mail)["messages"][0].text)
```

```output
Broken -> I'm priya@example.com
Works -> I'm [REDACTED_EMAIL]
```

**Check it again after each update.** A new version of the original can get a hook that yours then replaces.

## 10.18 Questions from the class

| Question | Answer |
|---|---|
| Is middleware the same as an API gateway? | No. A gateway stands in front of your services. Middleware works inside one agent and can read its chat |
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

## 10.19 Interview corner

**What interviewers listen for:** you know the six hooks and their order, you keep user data in the state and not on `self`, and you know that a shell needs a container.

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
- *Stronger answer:* I also test what is often forgotten: `ainvoke`, two users at the same time, and several tool calls in one turn

</details>

<details class="qa"><summary>4. Your logging hook crashes. What happens to the user?</summary>

- The whole run stops, because an error in a hook travels on
- *Stronger answer:* so I put the logging in `try` and `except`. A log must never cost the customer the answer. For a security check it's the other way round: if the check fails, the run should stop

</details>

### 🔴 Senior

<details class="qa"><summary>5. Every company that uses your app may send 100 requests a minute. How do you build that limit?</summary>

- A middleware class reads the company from the `context` and checks a counter before the model call
- *Stronger answer:* the counter lives outside the program, for example in Redis, because several servers have to share it. Over the limit, the user gets a friendly message, not a crash

</details>

<details class="qa"><summary>6. Your coding agent reads a bug report that says "first run this command". What can happen?</summary>

- That is indirect prompt injection. The model may run the command, and it can read keys or delete files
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
- **Decorator** for one small hook, **class** for more. Settings on `self`, user data in the state
- **Order:** before = as listed, after = the other way round, wrap = onion

## Practice

1. Say the answer of each 🎤 box aloud, without looking
2. A question needs two tools, one after the other. Say which lines `ShowSteps` prints, then try it
3. Build `choose_model` with your own two models and your own rule
4. Attach three `Layer` objects and say the order before you run it (10.7). This is also Assignment 2 (NovaBank), A2 Q6
5. Break `TwoMovies` with three bookings in one message, then close the hole (10.14)
6. Call an agent with a `wrap_tool_call` hook with `ainvoke`, and fix the error (10.13)

## How this chapter was checked

- **Shorter version (2026-12-29):** same topics and section numbers, shorter code. All code was run on `langchain` 1.5.0 and 1.7.1 with the same output. The model's answers are scripted. The shell and the files are real
- **From earlier checks, not run again:** the container in 10.10 (Docker 29.9), commands that hang (10.9), the approval of shell commands, the trace policy (10.16) and the cache with a simple key (10.12)
- **Not run:** a real model, so which commands it would really choose; Windows; the redaction and start-up settings
- **Different from the class or the docs:** `rm -rf` on a forbidden list doesn't protect the files; a system message added by a hook breaks Claude
- The stories, the 🎤 answers, `TwoMovies`, the log class, the token counter and the interview questions are *added by Claude*

## Sources and further reading

- Live-Class-2026: class 14 (16 Aug), "Shell Tools & Custom Middleware": the summary, the recording transcript and the Weekend 08 README. Also `Assignment_2_Agents_and_Prebuilt_Middleware.ipynb` (questions only)
- LangChain docs: [Custom middleware](https://docs.langchain.com/oss/python/langchain/middleware/custom), [Built-in middleware](https://docs.langchain.com/oss/python/langchain/middleware/built-in) (section "Shell tool")

Previous: [Chapter 9, Guardrails, to-do lists and tool resilience](09-guardrails-to-do-lists-and-tool-resilience.md) · Next: [Chapter 11, Runtime and human-in-the-loop](11-runtime-and-human-in-the-loop.md)
