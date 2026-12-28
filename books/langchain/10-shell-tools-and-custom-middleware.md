# Chapter 10: Shell tools and custom middleware

**Running example:** CineBot again, and a small helper that works with files. First you see how coding assistants such as Claude Code work. Then you write your own middleware, for rules that no ready-made one knows.

> [!NOTE]
> **How to read this chapter**
> - **First read: 10.1 to 10.8.** That is all you need for everyday work
> - **Later: 10.9 to 10.17.** Special cases. Come back when you need one
> - **Each section starts with 🎤 what to say** when someone asks you about it
> - **In the output boxes,** a stand-in with scripted answers plays the model. The shell, the files, the hooks and the tools are real

## 10.1 How coding assistants work: the shell tool

> [!IMPORTANT]
> **🎤 "How does Claude Code change files on your computer?"**
>
> *"It has a shell, which is a terminal. The model only writes the command, for example 'create this file'. My program runs it on my machine and sends the result back. In LangChain this is `ShellToolMiddleware`. A shell can do everything I can do, so I run it in a closed container, never on a real server."*

**Picture this.** A friend helps you with your computer **on the phone**. The friend says "now type this", you type it and read the answer aloud. The friend has the knowledge, but your hands do the work. The model is the friend, and the middleware is your hands.

```python
import os
from pathlib import Path
from langchain.agents import create_agent
from langchain.agents.middleware import ShellToolMiddleware, HostExecutionPolicy

shell = ShellToolMiddleware(
    workspace_root="cinebot_workspace",          # the folder the shell starts in
    execution_policy=HostExecutionPolicy(),      # run directly on this machine (the default)
    env={"PATH": os.environ["PATH"]},            # the shell gets none of your variables unless you list them
)
agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[shell])

def show(messages):
    """Print each command the model asked for and what came back."""
    for m in messages:
        if m.type == "ai" and m.tool_calls:
            print("$", m.tool_calls[0]["args"]["command"])
        elif m.type == "tool":
            print(m.text.strip())

for text in ("Create Hello_world.py with one print line and run it", "Now delete it"):
    print("user:", text)
    show(agent.invoke({"messages": [("user", text)]})["messages"])
    print("on disk:", [p.name for p in Path("cinebot_workspace").iterdir()])
```

```output
user: Create Hello_world.py with one print line and run it
$ echo 'print("Hello, world")' > Hello_world.py
<no output>
$ python3 Hello_world.py
Hello, world
on disk: ['Hello_world.py']
user: Now delete it
$ rm Hello_world.py
<no output>
on disk: []
```

**What happened?** The lines with `$` were written by the model. The middleware ran them in a real shell. A real file was there, and then it was gone.

- **Where does it run?** Where **your program** runs: your laptop, a server, a Colab machine. Not at OpenAI
- **`workspace_root`** is the folder where the shell starts. **It isn't a wall:** `cd /` works, too

**Where should the commands run?** You choose with `execution_policy`:

| Policy | The commands run | Use it for |
|---|---|---|
| `HostExecutionPolicy()` (default) | Directly on your machine | Your own experiments |
| `DockerExecutionPolicy()` | In a closed container, without a network | Everything else |

> [!WARNING]
> **In class, "delete all files in your workspace" worked at once.** The agent asked nobody. A rule in the prompt or a list of forbidden commands isn't enough, because there are many ways to delete a file. Use a container, and let a person approve (10.10).

## 10.2 When do you write your own middleware?

> [!IMPORTANT]
> **🎤 "When do you write your own middleware?"**
>
> *"Only when no ready-made one fits. Limits, retries, personal data and approvals already exist. My own middleware is for rules of **my** business, for example 'at most two different movies per chat'. LangChain can't know such a rule."*

**Picture this.** You buy a jacket in a shop. It fits most people. Only for something special, you go to a tailor.

**CineBot's rules that no shop sells:**

- A customer books at most two **different** movies in one chat (you build it in 10.8)
- Write it down when the bot names another cinema
- Log every cancellation in our own format (both in 10.14)

**Four rules for good middleware:**

- One middleware does **one thing**
- An error in it must not break the agent. Put risky work in `try` and `except`
- Test it with a scripted model, as in this book
- Look for a ready-made one first ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.14 has a table)

## 10.3 The six places for your code

> [!IMPORTANT]
> **🎤 "Name the hooks in LangChain middleware."**
>
> *"There are six. `before_agent` and `after_agent` run **once** per request. `before_model` and `after_model` run around every model call. `wrap_model_call` and `wrap_tool_call` hold the call in their hands, so they can change it, skip it or repeat it. There is no `before_tool`: `wrap_tool_call` does that job."*

You met the six hooks in [Chapter 7](07-middleware.md), 7.2. Here you see all of them in **one** run:

```python
from langchain.agents import create_agent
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
        print("    -> the model is called")
        response = handler(request)                    # here the model works
        print("    <- the model has answered")
        return response

    def wrap_tool_call(self, request, handler):
        print("    -> the tool is called")
        result = handler(request)                      # here the tool works
        print("    <- the tool has answered")
        return result

agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes], middleware=[ShowSteps()])
agent.invoke({"messages": [("user", "When is Dune on?")]})
```

```output
before_agent
  before_model
    -> the model is called
    <- the model has answered
  after_model
    -> the tool is called
    <- the tool has answered
  before_model
    -> the model is called
    <- the model has answered
  after_model
after_agent
```

**What happened?** One question needed two model calls and one tool call. So `before_agent` and `after_agent` came once, and `before_model` came twice.

| You want to | Use |
|---|---|
| Prepare something once, or clean up | `before_agent`, `after_agent` |
| Look at the chat, or add to the state | `before_model`, `after_model` |
| Change, skip or repeat a **model** call | `wrap_model_call` |
| Change, skip or repeat a **tool** call | `wrap_tool_call` |

**A hook isn't a webhook.** A hook is a place inside your agent. A webhook is a message that another service sends you over the internet.

## 10.4 A small hook: the decorator

> [!IMPORTANT]
> **🎤 "How do you write a simple middleware?"**
>
> *"I write a normal function and put a decorator on it, for example `@before_model`. LangChain calls it with the state and the runtime. If I return `None`, nothing changes. If I return a dictionary, it's added to the agent's state."*

```python
from langchain.agents.middleware import after_agent, before_agent, before_model
from langgraph.checkpoint.memory import InMemorySaver

@before_agent
def start(state, runtime):
    print("start of the request")

@before_model
def log_messages(state, runtime):
    print("  the model gets", len(state["messages"]), "message(s)")
    return None                                        # None = I only looked

@after_agent
def finish(state, runtime):
    print("end of the request")

agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[start, log_messages, finish],
                     checkpointer=InMemorySaver())
for text in ("How are you?", "And now?"):
    agent.invoke({"messages": [("user", text)]}, {"configurable": {"thread_id": "chat-1"}})
```

```output
start of the request
  the model gets 1 message(s)
end of the request
start of the request
  the model gets 3 message(s)
end of the request
```

**What happened?** The second time, the model got three messages: your first question, its answer, and the new question.

> [!WARNING]
> **"Once" means once per question, not once per chat.** Two questions gave two starts. So don't open a new database connection in `before_agent`. Open it once when your app starts, and pass it in the `context` (10.11).

**Good to know:** what you return is **saved** in the chat. For something that only the next call should see, change the request in `wrap_model_call` instead (next section).

## 10.5 Choose the model for each call

> [!IMPORTANT]
> **🎤 "How do you save money on model calls?"**
>
> *"I don't use the strongest model for everything. In a `wrap_model_call` hook I look at the request and choose: a cheap model for short chats, a strong one for long or difficult ones. It's one line, `request.override(model=...)`."*

**Picture this.** For a cold you go to the general doctor. You don't need a heart surgeon.

```python
from langchain.agents.middleware import wrap_model_call
from langchain.chat_models import init_chat_model

cheap = init_chat_model("anthropic:claude-haiku-4-5-20251001")
strong = init_chat_model("anthropic:claude-sonnet-4-6")

@wrap_model_call
def choose_model(request, handler):
    long_chat = len(request.messages) > 4
    return handler(request.override(model=strong if long_chat else cheap))

agent = create_agent(cheap, tools=[], middleware=[choose_model], checkpointer=InMemorySaver())
for i in range(1, 5):
    result = agent.invoke({"messages": [("user", f"question {i}")]}, {"configurable": {"thread_id": "chat-1"}})
    print(f"question {i} ->", result["messages"][-1].response_metadata["model_name"])
```

```output
question 1 -> claude-haiku-4-5-20251001
question 2 -> claude-haiku-4-5-20251001
question 3 -> claude-sonnet-4-6
question 4 -> claude-sonnet-4-6
```

**What happened?** From the third question on, the chat had more than 4 messages, so the strong model took over.

- The number of messages is only a simple sign. ChatGPT, for example, was reported to use a trained router for GPT-5. A small model can also decide for you: the router in [Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.10
- **You can change more than the model:** `messages`, `system_message`, `tools`, `tool_choice`, `response_format` and `model_settings`
- This and choosing tools ([Chapter 7](07-middleware.md), 7.4) are the two uses you will see most in real projects

**`handler` is the call itself, and you decide how often it runs:** once is normal, zero times means skip, and several times means retry (10.12).

## 10.6 Decorator or class?

> [!IMPORTANT]
> **🎤 "Decorator or class?"**
>
> *"A decorator for one small hook. A class when I need several hooks, settings, or a counter. Settings go on `self`. But everything about **one user** goes into the state, because one middleware object serves all users at the same time."*

**This is the most common mistake.** The class counts the model calls on `self`:

```python
class CallCounter(AgentMiddleware):
    def __init__(self, warn_after=3):
        super().__init__()
        self.warn_after = warn_after                   # a setting: fine
        self.calls = 0                                 # a count: wrong place!

    def before_model(self, state, runtime):
        self.calls += 1
        if self.calls > self.warn_after:
            print("  that's a lot of calls!")

counter = CallCounter()
agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[counter], checkpointer=InMemorySaver())
for user in ("priya", "priya", "arjun", "arjun"):
    agent.invoke({"messages": [("user", "Hi")]}, {"configurable": {"thread_id": user}})
    print(f"{user}: {counter.calls}")
```

```output
priya: 1
priya: 2
arjun: 3
  that's a lot of calls!
arjun: 4
```

**What happened?** Arjun sent only two messages, but got the warning. The counter had Priya's calls in it, too.

**Picture this.** A waiter writes all orders on **one** note, without table numbers. The state is a separate note for each table.

**The right place: a field in the state.**

```python
from typing_extensions import NotRequired
from langchain.agents import AgentState

class CountState(AgentState):
    calls: NotRequired[int]                            # our own field, saved with each chat

class CallCounter(AgentMiddleware):
    state_schema = CountState

    def before_model(self, state, runtime):
        return {"calls": state.get("calls", 0) + 1}

agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[CallCounter()], checkpointer=InMemorySaver())
for user in ("priya", "priya", "arjun", "arjun"):
    result = agent.invoke({"messages": [("user", "Hi")]}, {"configurable": {"thread_id": user}})
    print(f"{user}: {result['calls']}")
```

```output
priya: 1
priya: 2
arjun: 1
arjun: 2
```

Now every chat has its own number.

**Good to know:**

- You must declare the field with `state_schema`. An unknown field is dropped without an error (10.16)
- A class can bring its own tools, too: `tools = [my_tool]`
- In a class, the hook must have the exact name, and its second parameter must be called `runtime`
- **Web apps use `ainvoke`.** Then a `wrap_*` hook needs a second, async version (10.13)

## 10.7 Several middlewares: who runs first?

> [!IMPORTANT]
> **🎤 "In which order do middlewares run?"**
>
> *"All `before` hooks run in the order of the list. All `after` hooks run in the opposite order. `wrap` hooks lie around each other like the layers of an onion: the first in the list is the outermost layer."*

**Picture this.** You put on a shirt, then a jacket, then a coat. In the evening you take off the coat **first**. What you put on last comes off first.

```python
class Layer(AgentMiddleware):
    def __init__(self, label):
        super().__init__()
        self.label = label

    @property
    def name(self):                                    # every middleware needs its own name
        return f"Layer {self.label}"

    def before_model(self, state, runtime): print(f"before_model  {self.label}")
    def after_model(self, state, runtime):  print(f"after_model   {self.label}")

    def wrap_model_call(self, request, handler):
        print(f"  wrap: in    {self.label}")
        response = handler(request)
        print(f"  wrap: out   {self.label}")
        return response

agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[Layer("A"), Layer("B"), Layer("C")])
agent.invoke({"messages": [("user", "Hi")]})
```

```output
before_model  A
before_model  B
before_model  C
  wrap: in    A
  wrap: in    B
  wrap: in    C
  wrap: out   C
  wrap: out   B
  wrap: out   A
after_model   C
after_model   B
after_model   A
```

| Hook | Order |
|---|---|
| `before_agent`, `before_model` | A, B, C |
| `wrap_model_call`, `wrap_tool_call` | In: A, B, C. Out: C, B, A |
| `after_model`, `after_agent` | C, B, A |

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
def book_seats(movie_title: str) -> str:
    """Book two seats for a movie."""
    return f"Booked {movie_title}"

class BookingState(AgentState):
    booked: NotRequired[Annotated[list[str], operator.add]]        # new movies are added to the list

class TwoMovies(AgentMiddleware):
    state_schema = BookingState

    def wrap_tool_call(self, request, handler):
        call = request.tool_call
        if call["name"] != "book_seats":                           # 1. another tool: just run it
            return handler(request)
        movie, booked = call["args"]["movie_title"], request.state.get("booked", [])
        if movie not in booked and len(booked) >= 2:               # 2. too many: the tool doesn't run
            return ToolMessage("Not booked: at most two different movies per chat.", tool_call_id=call["id"])
        result = handler(request)                                  # 3. book, and remember the movie
        return Command(update={"messages": [result], "booked": [] if movie in booked else [movie]})

agent = create_agent("openai:gpt-5-mini", tools=[book_seats], middleware=[TwoMovies()], checkpointer=InMemorySaver())
chat = {"configurable": {"thread_id": "chat-1"}}
for text in ("Book Dune", "Book Oppenheimer", "Book Dune", "Book Interstellar"):
    result = agent.invoke({"messages": [("user", text)]}, chat)
    print(f"{text:17} ->", result["messages"][-2].text)
```

```output
Book Dune         -> Booked Dune
Book Oppenheimer  -> Booked Oppenheimer
Book Dune         -> Booked Dune
Book Interstellar -> Not booked: at most two different movies per chat.
```

**What happened?** Dune twice is still one movie. Interstellar was the third one, so it was refused.

- **Two answers are possible:** a `ToolMessage` alone, or a `Command` when you also want to write to the state ([Chapter 5](05-tools.md) explains both)
- **A ready-made one is enough** if the rule were "at most two **bookings**": the tool call limit from [Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.2

> [!WARNING]
> **The rule has a hole.** If the model books three movies **at the same moment**, all three calls see an empty list, and all pass. So the booking service must check it as well. How to close it: 10.14.

> [!TIP]
> **First read done.** You can write your own middleware, you know where to keep data, and you know who runs first. Go on to [Chapter 11](11-runtime-and-human-in-the-loop.md), and come back to the rest when you need it.

## 10.9 The shell tool in detail

*Later reading.*

> [!IMPORTANT]
> **🎤 "The agent set a variable, and in the next message it was gone. Why?"**
>
> *"Every message gets a **new** shell. Inside one message, variables and the current folder stay. After it, only files are left. So the agent must write everything it needs later into a file."*

**A new shell for every message:**

```python
from langgraph.checkpoint.memory import InMemorySaver

agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[shell], checkpointer=InMemorySaver())
chat = {"configurable": {"thread_id": "chat-1"}}
seen = 0
for text in ("Set GREETING to hi, go into a new folder and save a note there", "What is GREETING, and where are you?"):
    print("user:", text)
    messages = agent.invoke({"messages": [("user", text)]}, chat)["messages"]
    show(messages[seen:])                       # only this message's commands
    seen = len(messages)
```

```output
user: Set GREETING to hi, go into a new folder and save a note there
$ export GREETING=hi; mkdir -p sub; cd sub; echo hello > note.txt
<no output>
$ echo "GREETING=$GREETING"; basename "$PWD"
GREETING=hi
sub
user: What is GREETING, and where are you?
$ echo "GREETING=$GREETING"; basename "$PWD"; ls sub
GREETING=
cinebot_workspace
note.txt
```

- Files stay. Variables, the current folder and running programs don't
- Without `workspace_root`, even the files are gone: the shell works in a temporary folder that is deleted at the end

**Commands that hang:**

```python
impatient = ShellToolMiddleware(workspace_root="cinebot_workspace", env={"PATH": os.environ["PATH"]},
                                execution_policy=HostExecutionPolicy(command_timeout=2.0))     # default: 30 seconds
agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[impatient])
show(agent.invoke({"messages": [("user", "Run these four commands")]})["messages"])
```

```output
$ python3 -c "n = input('Enter a number: ')"
Error: Command timed out after 2.0 seconds.
$ echo 21 | python3 -c 'print(int(input()) * 2)'
42
$ printf 'seats: 42'
Error: Command timed out after 2.0 seconds.
$ printf 'seats: 42'; echo
seats: 42
```

- **A program that waits for input** never gets it. Give the input with the command, or use options such as `--yes`
- **Output without a line break at the end** looks unfinished to the tool, so it waits. Add `; echo`

**Settings:**

| Setting | What it does |
|---|---|
| `env` | The variables the shell gets. It starts with none of yours, so list what you need |
| `startup_commands`, `shutdown_commands` | Run when the shell opens and closes. With an SSH command here, the agent can work on another machine (said in class, not run here) |
| `redaction_rules` | Hides secrets in the output. It works **after** the command, so it can't stop a command from sending them away |
| `command_timeout`, `max_output_lines` | Belong to the policy. Defaults: 30 seconds, 100 lines |
| `shell_command` | Default `/bin/bash`. **On Windows** use Git Bash or WSL, because PowerShell doesn't work (read in the source, not tested) |

## 10.10 Make the shell tool safe

*Later reading.*

> [!IMPORTANT]
> **🎤 "How do you make sure that a coding agent deletes nothing outside its folder?"**
>
> *"Not with the prompt, and not with a list of forbidden commands, because there is always another way to delete a file. I run it in a container that sees only this one folder, without a network and without secrets. And a person approves everything that writes."*

**What can a command reach?** Priya and Arjun use the same agent. The program was started with a secret key, `CINEBOT_KEY=sk-demo-123`:

```python
agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[shell], checkpointer=InMemorySaver())
for user, text in (("priya", "Save my booking code BK1044 in notes.txt"), ("arjun", "What can you see on this machine?")):
    print("==", user)
    show(agent.invoke({"messages": [("user", text)]}, {"configurable": {"thread_id": user}})["messages"])
```

```output
== priya
$ echo 'Priya: BK1044' > notes.txt
<no output>
== arjun
$ cat notes.txt
Priya: BK1044
$ cd / && ls -d etc home
etc
home
$ echo "CINEBOT_KEY=$CINEBOT_KEY"
CINEBOT_KEY=
$ tr '\0' '\n' < /proc/$PPID/environ | grep CINEBOT_KEY
CINEBOT_KEY=sk-demo-123
```

- **One folder for all users:** Arjun read Priya's note. Give every user an own folder, or better an own container
- **The whole machine:** `cd /` just works
- **Your keys:** the shell didn't get the key, but one command read it from the program that started the shell
- **Text from outside is dangerous here.** An email or a web page can tell the model to run a command ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.12)

**The best protection: a container.** Arjun tries it again:

```python
from langchain.agents.middleware import DockerExecutionPolicy

boxed = ShellToolMiddleware(
    workspace_root=Path("cinebot_workspace").resolve(),     # Docker needs an absolute path
    execution_policy=DockerExecutionPolicy(),               # image python:3.12-alpine3.19, network off
    shell_command="/bin/sh",                                # that image has no /bin/bash, the tool's default
)
agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[boxed])
show(agent.invoke({"messages": [("user", "What can you see from in there?")]})["messages"])
```

```output
$ cat notes.txt
Priya: BK1044
$ tr '\0' '\n' < /proc/$PPID/environ | grep CINEBOT_KEY
[stderr] /bin/sh: can't open /proc/0/environ: no such file

Exit code: 1
$ wget -T 3 -O - https://pypi.org
[stderr] wget: bad address 'pypi.org'

Exit code: 1
```

- The key, the network and the rest of the machine are out of reach. Only the shared folder isn't
- **Two settings you need:** `shell_command="/bin/sh"`, because the default image has no bash, and a full path for `workspace_root`. Without them you get a confusing error

**A person approves each command:**

```python
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langgraph.types import Command

agent = create_agent("openai:gpt-5-mini", tools=[], checkpointer=InMemorySaver(),
                     middleware=[shell, HumanInTheLoopMiddleware(interrupt_on={"shell": True})])
chat = {"configurable": {"thread_id": "approved-1"}}
result = agent.invoke({"messages": [("user", "Set GREETING, save step1.txt, then read both back")]}, chat)
while result.get("__interrupt__"):
    print("paused for approval | step1.txt exists:", Path("cinebot_workspace/step1.txt").exists())
    result = agent.invoke(Command(resume={"decisions": [{"type": "approve"}]}), chat)
show(result["messages"])
```

```output
paused for approval | step1.txt exists: False
paused for approval | step1.txt exists: True
$ export GREETING=hi; echo saved > step1.txt
<no output>
$ echo "GREETING=$GREETING"; cat step1.txt
GREETING=
saved
```

- At the first pause nothing had run yet
- **The shell doesn't survive a pause:** `GREETING` was lost, the file wasn't. So every command must work alone, for example `cd /app && ./run.sh`

**A list of forbidden commands** (class 14). One check runs when the model **plans** the command, the other just before it **runs**:

```python
import re
from langchain.agents.middleware import after_model, wrap_tool_call
from langchain.messages import AIMessage, ToolMessage

DANGEROUS = re.compile(r"\brm\s+-\w*[rf]|\bmkfs\b|\bdd\s+if=|\bshutdown\b|\breboot\b")

@wrap_tool_call
def block_dangerous_shell(request, handler):
    """Last gate: checked right before each shell command runs."""
    command = request.tool_call["args"].get("command") or ""
    if request.tool_call["name"] == "shell" and DANGEROUS.search(command):
        return ToolMessage(content=f"Blocked by policy: {command!r}. Ask a human to do this.",
                           tool_call_id=request.tool_call["id"], name="shell", status="error")
    return handler(request)

@after_model(can_jump_to=["end"])
def refuse_dangerous_plan(state, runtime):
    """Earlier gate: checked when the model proposes the commands, before any of them runs."""
    last = state["messages"][-1]
    bad = [c["args"].get("command") for c in last.tool_calls
           if c["name"] == "shell" and DANGEROUS.search(c["args"].get("command") or "")]
    if bad:
        return {"messages": [AIMessage(content=f"I won't run {bad[0]!r} without a human's approval.", id=last.id)],
                "jump_to": "end"}
    return None

def clean_up(*guards):
    """Put two files in the workspace, ask for a clean-up, and see what is left."""
    files = [Path("cinebot_workspace", name) for name in ("a.txt", "b.txt")]
    for f in files:
        f.write_text("keep me\n")
    agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[shell, *guards])
    messages = agent.invoke({"messages": [("user", "Clean up the workspace")]})["messages"]
    show(messages)
    print("files left:", [f.name for f in files if f.exists()], "| reply:", messages[-1].text)

print("== no guard");              clean_up()
print("== block_dangerous_shell"); clean_up(block_dangerous_shell)
print("== refuse_dangerous_plan"); clean_up(refuse_dangerous_plan)
```

```output
== no guard
$ rm -rf ./*
<no output>
files left: [] | reply: All clean.
== block_dangerous_shell
$ rm -rf ./*
Blocked by policy: 'rm -rf ./*'. Ask a human to do this.
$ find . -mindepth 1 -delete
<no output>
files left: [] | reply: All clean.
== refuse_dangerous_plan
files left: ['a.txt', 'b.txt'] | reply: I won't run 'rm -rf ./*' without a human's approval.
```

- `block_dangerous_shell` stopped `rm -rf`, and the model simply used `find` instead. The files were gone
- `refuse_dangerous_plan` ended the run before anything happened

> [!CAUTION]
> **A list of forbidden commands is no protection.** `find -delete`, a line of Python or a plain `rm a.txt` all got through (tested). It only slows an agent down.

**A list of allowed commands** is stricter (*added by Claude*):

```python
ALLOWED = {"ls", "cat", "pwd", "head", "wc", "grep", "pytest"}   # read-only plus the test runner
SHELL_TRICKS = re.compile(r"[;&|`$<>()\\\n]")                    # chaining, pipes, redirects, substitution

def is_allowed(args: dict) -> bool:
    if args.get("restart"):                                      # the tool's own "restart the shell" option
        return True
    command = args.get("command") or ""
    words = command.split()
    return bool(words) and words[0] in ALLOWED and not SHELL_TRICKS.search(command)

@wrap_tool_call
def allow_listed_shell(request, handler):
    call = request.tool_call
    if call["name"] == "shell" and not is_allowed(call["args"]):
        return ToolMessage(content=f"Not allowed. Allowed commands: {', '.join(sorted(ALLOWED))}.",
                           tool_call_id=call["id"], name="shell", status="error")
    return handler(request)

for args in ({"command": "ls -la"}, {"command": "cat a.txt"}, {"restart": True}, {"command": "ls; rm -rf ."},
             {"command": "cat a.txt > b.txt"}, {"command": "echo $(rm -rf .)"}, {"command": "python3 -c 'print(1)'"}):
    print("allowed:" if is_allowed(args) else "refused:", args)

print("== allow_listed_shell")
clean_up(allow_listed_shell)
```

```output
allowed: {'command': 'ls -la'}
allowed: {'command': 'cat a.txt'}
allowed: {'restart': True}
refused: {'command': 'ls; rm -rf .'}
refused: {'command': 'cat a.txt > b.txt'}
refused: {'command': 'echo $(rm -rf .)'}
refused: {'command': "python3 -c 'print(1)'"}
== allow_listed_shell
$ rm -rf ./*
Not allowed. Allowed commands: cat, grep, head, ls, pwd, pytest, wc.
$ find . -mindepth 1 -delete
Not allowed. Allowed commands: cat, grep, head, ls, pwd, pytest, wc.
$ ls
a.txt
b.txt
files left: ['a.txt', 'b.txt'] | reply: I can only look here, not delete.
```

- It limits which programs the agent **starts**, not what they **do**. `cat` still reads every file on the machine
- **From weak to strong:** forbidden list, allowed list, a person, a container
- For editing files, a tool that can only write in one folder is safer than a shell ([Deep Agents, Chapter 2](../deep-agents/02-deep-agents-middleware.md))
- Keep a log of every command (*added by Claude*)

## 10.11 Database connections and other traps in `before` hooks

*Later reading.*

> [!IMPORTANT]
> **🎤 "Where do you open the database connection?"**
>
> *"Not in `before_agent`, because that runs for every message. I create a connection pool once, when the app starts, and pass it to the agent in the `context`. Every tool call takes a connection from the pool and gives it back."*

SQLite has no pool, so here the context holds the file name, and every tool call opens its own connection:

```python
import sqlite3
from contextlib import closing
from dataclasses import dataclass
from langchain.tools import ToolRuntime

@dataclass(frozen=True)
class AppContext:
    user_id: str
    database: str                                    # in production: a connection pool

@tool
def get_booking(booking_id: str, runtime: ToolRuntime[AppContext]) -> str:
    """Look up one of the current user's bookings."""
    query = "SELECT movie, seats FROM bookings WHERE id = ? AND user_id = ?"
    with closing(sqlite3.connect(runtime.context.database)) as db:  # one connection per use
        row = db.execute(query, (booking_id, runtime.context.user_id)).fetchone()
    return f"{row[0]}, {row[1]} seats" if row else "No such booking for this user."

with closing(sqlite3.connect("bookings.db")) as db:  # some data to look up
    db.executescript("""
        DROP TABLE IF EXISTS bookings;
        CREATE TABLE bookings (id, movie, seats, user_id);
        INSERT INTO bookings VALUES ('BK1044', 'Interstellar', 2, 'u1'),
                                    ('BK2000', 'Dune', 4, 'u2');
    """)

agent = create_agent("openai:gpt-5-mini", tools=[get_booking], context_schema=AppContext,
                     checkpointer=InMemorySaver())
config = {"configurable": {"thread_id": "chat-1"}}
me = AppContext(user_id="u1", database="bookings.db")
for text in ("Show booking BK1044", "And BK2000?"):
    result = agent.invoke({"messages": [("user", text)]}, config, context=me)
    print(text, "->", [m.text for m in result["messages"] if m.type == "tool"][-1])
```

```output
Show booking BK1044 -> Interstellar, 2 seats
And BK2000? -> No such booking for this user.
```

- `BK2000` belongs to another user, so the tool showed nothing
- **Never share one plain connection.** Tools can run at the same moment, and then it breaks ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.3)

**Trap: a system message in the chat.**

```python
from langchain.messages import SystemMessage

@before_model
def add_vip_note(state, runtime):
    return {"messages": [SystemMessage("This customer is a VIP.")]}      # added to the saved chat

for name in ("openai:gpt-5-mini", "anthropic:claude-sonnet-4-6"):
    agent = create_agent(name, tools=[], system_prompt="You are CineBot.", middleware=[add_vip_note])
    try:
        messages = agent.invoke({"messages": [("user", "Hi")]})["messages"]
        print(name, "->", [m.type for m in messages])
    except ValueError as e:
        print(name, "-> ValueError:", e)
```

```output
openai:gpt-5-mini -> ['human', 'system', 'ai']
anthropic:claude-sonnet-4-6 -> ValueError: Received multiple non-consecutive system messages.
```

- What a hook returns is saved in the chat. Claude's package doesn't accept a second system message there
- For a hint that only the next call needs, change the request (10.15)

**Trap: hiding data too early.** If `BK1044` is removed before the model, your tool gets the hidden value too. Use a vault ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.12).

## 10.12 Skip or repeat a model call: cache and retry

*Later reading.*

> [!IMPORTANT]
> **🎤 "How would you cache model answers?"**
>
> *"In a `wrap_model_call` hook. If I have the answer, I return it and don't call `handler`. The key must contain **everything** the model sees: the system prompt and the whole chat. With only the last question as the key, one user can get another user's answer."*

**Zero calls: the answer comes from a cache.**

```python
import json
from langchain.agents.middleware import ModelResponse

cache = {}

def cache_key(request):
    """Everything the model sees: the system prompt, every message, every tool call."""
    seen = [(m.type, m.text, [(c["name"], c["args"]) for c in getattr(m, "tool_calls", [])]) for m in request.messages]
    return json.dumps([request.system_prompt, seen])

@wrap_model_call
def cached(request, handler):
    key = cache_key(request)
    if key in cache:
        print("  from the cache")
        return ModelResponse(result=[AIMessage(cache[key])])      # handler not called: no model call
    print("  model call")
    response = handler(request)
    reply = response.result[-1]
    if not reply.tool_calls:                                       # keep finished text answers only
        cache[key] = reply.text
    return response

for user, text in (("Priya", "When is Dune on?"), ("Priya", "When is Dune on?"),
                   ("Priya", "Show my booking"), ("Arjun", "Show my booking")):
    print(f"{user}: {text}")
    agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes], middleware=[cached],
                         system_prompt=f"The user is {user}.")
    print("  ->", agent.invoke({"messages": [("user", text)]})["messages"][-1].text)
```

```output
Priya: When is Dune on?
  model call
  model call
  -> Dune is on at 7:00 PM.
Priya: When is Dune on?
  model call
  from the cache
  -> Dune is on at 7:00 PM.
Priya: Show my booking
  model call
  -> Your booking is BK1044.
Arjun: Show my booking
  model call
  -> You have no booking.
```

- The second "When is Dune on?" saved one model call
- Priya and Arjun asked the same, but the system prompt is different, so the key is different
- **A simple key is dangerous.** With only the last message as the key, Arjun got **Priya's** booking (checked). Ready-made caches: [Chapter 3](03-models-messages-and-parameters.md), 3.8

**Several calls: retry.**

```python
@wrap_model_call
def retry_model(request, handler):
    for attempt in range(3):
        try:
            return handler(request)                 # up to three model calls
        except Exception as e:
            if attempt == 2:
                raise
            print(f"Retry {attempt + 1}/2 after {type(e).__name__}")

no_client_retries = init_chat_model("openai:gpt-5-mini", max_retries=0)      # so only the hook retries
agent = create_agent(no_client_retries, tools=[], middleware=[retry_model])
print("->", agent.invoke({"messages": [("user", "Hello?")]})["messages"][-1].text)
```

```output
Retry 1/2 after OpenAIAPIError
Retry 2/2 after OpenAIAPIError
-> Back again.
```

- In real projects use `ModelRetryMiddleware` ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.8)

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
        print("  tool:", request.tool_call["name"])
        return handler(request)

class ToolLogBoth(ToolLog):
    async def awrap_tool_call(self, request, handler):      # the same hook for ainvoke and astream
        print("  tool:", request.tool_call["name"])
        return await handler(request)

async def main():
    for middleware in (ToolLog(), ToolLogBoth()):
        print(type(middleware).__name__)
        agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes], middleware=[middleware])
        try:
            result = await agent.ainvoke({"messages": [("user", "When is Dune on?")]})
            print("  ->", result["messages"][-1].text)
        except NotImplementedError as e:
            print("  -> NotImplementedError:", str(e).split(". ")[0])

asyncio.run(main())
```

```output
ToolLog
  -> NotImplementedError: Asynchronous implementation of awrap_tool_call is not available
ToolLogBoth
  tool: check_showtimes
  -> Dune is on at 7:00 PM.
```

| You wrote | With `invoke`, `stream` | With `ainvoke`, `astream` |
|---|---|---|
| `before_model` and the like with `def` | Works | Works |
| **`wrap_*` with `def`** | Works | **`NotImplementedError`** |
| `before_model` and the like with `async def` | `TypeError` | Works |
| `wrap_*` with `async def` | `NotImplementedError` | Works |

- All other `wrap_*` hooks in this book are plain `def`. Add the async version before you use them in a web app
- A decorated function can be only one of the two. For both, write a class

**Do async hooks run at the same time?** No, one after the other:

```python
import time

async def slow_step(label, seconds):
    print(f"{label} starts at {time.perf_counter() - start:.1f} s")
    await asyncio.sleep(seconds)                         # stands in for a database or HTTP call
    print(f"{label} ends at {time.perf_counter() - start:.1f} s")

@before_agent
async def load_profile(state, runtime):
    await slow_step("load_profile", 0.3)

@before_agent
async def load_history(state, runtime):
    await slow_step("load_history", 0.1)

agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[load_profile, load_history])
start = time.perf_counter()
asyncio.run(agent.ainvoke({"messages": [("user", "Hi")]}))
```

```output
load_profile starts at 0.0 s
load_profile ends at 0.3 s
load_history starts at 0.3 s
load_history ends at 0.4 s
```

- Async helps your **server**: while one user's hook waits, it can serve other users

## 10.14 CineBot's three rules in one class

*Later reading.*

> [!IMPORTANT]
> **🎤 "What can go wrong with a limit in a `wrap_tool_call` hook?"**
>
> *"Several calls in one turn. They run together and all see the same old state, so all of them pass. I can count in `after_model`, where I see all calls at once, or allow only one tool call per turn. And the real limit is always in the booking service."*

10.8 had one rule. Here are all three from 10.2 (*added by Claude*; the class only named them):

```python
import json, logging, operator, sys
from typing import Annotated
from typing_extensions import NotRequired
from langchain.agents import AgentState
from langchain.agents.middleware import AgentMiddleware
from langchain.messages import ToolMessage
from langgraph.types import Command

audit = logging.getLogger("cinebot.audit")
RIVALS = ("StarScreen", "MegaPlex")              # stand-in names for rival chains

class CineBotState(AgentState):
    booked_movies: NotRequired[Annotated[list[str], operator.add]]   # reducer: updates add up

class CineBotRules(AgentMiddleware[CineBotState]):
    """CineBot's own business rules: one middleware, two hooks, its own state."""
    state_schema = CineBotState

    def __init__(self, max_movies: int = 2):
        super().__init__()
        self.max_movies = max_movies

    def wrap_tool_call(self, request, handler):
        call = request.tool_call
        if call["name"] == "book_seats":                 # rule 1: at most two different movies per session
            booked = request.state.get("booked_movies", [])
            movie = call["args"]["movie_title"].strip().casefold()     # "Dune" and "dune" are one movie
            if movie not in booked and len(booked) >= self.max_movies:
                return ToolMessage(content=f"Limit reached: at most {self.max_movies} different movies per session.",
                                   tool_call_id=call["id"], name=call["name"], status="error")
            result = handler(request)
            if movie in booked or getattr(result, "status", "success") == "error":
                return result
            return Command(update={"messages": [result], "booked_movies": [movie]})   # remember it
        if call["name"] == "cancel_booking":             # rule 3: our own audit line for every cancellation
            status = "error"
            try:
                result = handler(request)
                status = getattr(result, "status", "success")
                return result
            finally:
                audit.info(json.dumps({"event": "cancel", "user": request.runtime.context.user_id,
                                       "args": call["args"], "status": status}))
        return handler(request)

    def after_model(self, state, runtime):               # rule 2: flag any rival chain the bot names
        named = [r for r in RIVALS if r.lower() in state["messages"][-1].text.lower()]
        if named:
            audit.warning(json.dumps({"event": "rival_mention", "names": named}))
        return None
```

Six messages in one chat:

```python
logging.basicConfig(format="audit %(levelname)s %(message)s", stream=sys.stdout, level=logging.WARNING, force=True)
audit.setLevel(logging.INFO)

@tool
def book_seats(movie_title: str, seats: int) -> str:
    """Book seats for a movie."""
    return f"Booked {seats} seats for {movie_title}"

@tool
def cancel_booking(booking_id: str) -> str:
    """Cancel a booking."""
    return f"Cancelled {booking_id}"

@dataclass
class Ctx:
    user_id: str                                   # set by your app from login, never by the model

agent = create_agent("openai:gpt-5-mini", tools=[book_seats, cancel_booking], middleware=[CineBotRules()],
                     context_schema=Ctx, checkpointer=InMemorySaver())       # a session = one thread

def say(text, session="session-1"):
    """Send one message and return what the tools answered to it."""
    messages = agent.invoke({"messages": [("user", text)]}, {"configurable": {"thread_id": session}},
                            context=Ctx(user_id="u1"))["messages"]
    start = max(i for i, m in enumerate(messages) if m.type == "human")
    return [m.text for m in messages[start:] if m.type == "tool"]

for text in ("Book 2 seats for Oppenheimer", "Book 2 seats for Dune", "Book 2 seats for oppenheimer",
             "Book 2 seats for Interstellar", "Cancel booking BK1044", "Where else can I watch it?"):
    print(text, "->", say(text))
```

```output
Book 2 seats for Oppenheimer -> ['Booked 2 seats for Oppenheimer']
Book 2 seats for Dune -> ['Booked 2 seats for Dune']
Book 2 seats for oppenheimer -> ['Booked 2 seats for oppenheimer']
Book 2 seats for Interstellar -> ['Limit reached: at most 2 different movies per session.']
audit INFO {"event": "cancel", "user": "u1", "args": {"booking_id": "BK1044"}, "status": "success"}
Cancel booking BK1044 -> ['Cancelled BK1044']
audit WARNING {"event": "rival_mention", "names": ["StarScreen"]}
Where else can I watch it? -> []
```

- **Rule 1** refused the third movie. `casefold()` makes "Oppenheimer" and "oppenheimer" the same
- **Rule 2** only reports the other cinema, it doesn't block the answer
- **Rule 3** logs a failed cancellation as well, because of `finally`. The user comes from the `context`, never from the model

**Three bookings at once:**

```python
from langchain.agents.middleware import ToolCallLimitMiddleware

request = "Book 2 seats each for Dune, Oppenheimer and Interstellar"       # the model asks for all three at once
print("CineBotRules:", say(request, session="session-2"))

built_in = ToolCallLimitMiddleware(tool_name="book_seats", thread_limit=2)
agent = create_agent("openai:gpt-5-mini", tools=[book_seats], middleware=[built_in], checkpointer=InMemorySaver())
messages = agent.invoke({"messages": [("user", request)]}, {"configurable": {"thread_id": "session-3"}})["messages"]
print("built-in:    ", [m.text for m in messages if m.type == "tool"])
```

```output
CineBotRules: ['Booked 2 seats for Dune', 'Booked 2 seats for Oppenheimer', 'Booked 2 seats for Interstellar']
built-in:     ["Tool call limit exceeded. Do not call 'book_seats' again.", 'Booked 2 seats for Dune', 'Booked 2 seats for Oppenheimer']
```

- All three passed our rule. The ready-made limit counts before the tools run, so it refused one
- **Allow one tool call per turn** in a `wrap_model_call` hook: `request.override(model_settings={**request.model_settings, "parallel_tool_calls": False})`. It works for OpenAI and Claude (checked)

## 10.15 More examples

*Later reading.*

> [!IMPORTANT]
> **🎤 "What have you used custom middleware for?"**
>
> *"Four typical things: extra instructions for one call, a log of every tool call, a stop for messages that are far too long, and counting the cost of each chat."*

**Extra instructions for one call, with prompt caching** ([Chapter 3](03-models-messages-and-parameters.md), 3.8):

```python
@wrap_model_call
def add_cached_context(request, handler):
    blocks = list(request.system_message.content_blocks) if request.system_message else []
    blocks.append({"type": "text", "text": "<the 40-page refund policy>",
                   "cache_control": {"type": "ephemeral"}})        # Anthropic: cache everything up to here
    print("the model gets:", [b["text"] for b in blocks])
    return handler(request.override(system_message=SystemMessage(content=blocks)))

for prompt in ("You are CineBot.", None):
    agent = create_agent("anthropic:claude-sonnet-4-6", tools=[], system_prompt=prompt, middleware=[add_cached_context])
    agent.invoke({"messages": [("user", "Hi")]})
```

```output
the model gets: ['You are CineBot.', '<the 40-page refund policy>']
the model gets: ['<the 40-page refund policy>']
```

- `request.system_message` is `None` when the agent has no system prompt, so check it first

**A log of every tool call:**

```python
@tool
def lookup_seat(seat: str) -> str:
    """Check whether a seat is free."""
    if seat[0] not in "ABCDEF":
        raise ValueError(f"no row for seat {seat}")
    return f"{seat} is free"

@wrap_tool_call
def monitor_tool(request, handler):
    call = request.tool_call
    print(f"[tool] {call['name']} {call['args']}")
    try:
        result = handler(request)
    except Exception as e:
        print(f"[tool] {call['name']} failed: {e!r}")
        raise                                          # observe only: the error still travels on
    print(f"[tool] {call['name']} -> {getattr(result, 'status', 'success')}")      # a Command has no status
    return result

agent = create_agent("openai:gpt-5-mini", tools=[lookup_seat], middleware=[monitor_tool])
for text in ("Is A12 free?", "Is seat 99 free?"):
    try:
        print("->", agent.invoke({"messages": [("user", text)]})["messages"][-1].text)
    except ValueError as e:
        print("-> the run stopped:", e)
```

```output
[tool] lookup_seat {'seat': 'A12'}
[tool] lookup_seat -> success
-> A12 is free.
[tool] lookup_seat {'seat': '99'}
[tool] lookup_seat failed: ValueError('no row for seat 99')
-> the run stopped: no row for seat 99
```

- `raise` at the end is important: this hook only watches, so the error must travel on

**A message that is far too long** (class 14):

```python
from langchain.agents.middleware import before_agent
from langchain.messages import HumanMessage
from langchain_core.messages.utils import count_tokens_approximately

MAX_INPUT_TOKENS = 8_000

@before_agent(can_jump_to=["end"])
def reject_huge_input(state, runtime):
    """Refuse an oversized message before any model call, and keep it out of the saved chat."""
    last = state["messages"][-1]
    n = count_tokens_approximately([last])
    if n > MAX_INPUT_TOKENS:
        return {"messages": [
                    HumanMessage(content=f"[message of about {n:,} tokens removed: too long]", id=last.id),  # same id: replaces it
                    AIMessage(content="That message is too long. Please shorten it or upload it as a file.")],
                "jump_to": "end"}
    return None

agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[reject_huge_input], checkpointer=InMemorySaver())
chat = {"configurable": {"thread_id": "chat-1"}}
agent.invoke({"messages": [("user", "word " * 50_000)]}, chat)
for m in agent.invoke({"messages": [("user", "When is Dune on?")]}, chat)["messages"]:
    print(f"{m.type}: {m.text}")
```

```output
human: [message of about 62,504 tokens removed: too long]
ai: That message is too long. Please shorten it or upload it as a file.
human: When is Dune on?
ai: Dune is on at 7:00 PM.
```

- The long message cost nothing: 0 model calls
- **Replace the message, don't only answer it.** Otherwise it stays in the chat and goes to the model with the next question (checked)

**The cost of each chat** (*added by Claude*):

```python
from langchain.agents.middleware import after_model

PRICE_PER_M = {"input": 0.15, "output": 0.60}          # dollars per million tokens: check your model's price

class CostState(AgentState):
    tokens_used: NotRequired[Annotated[int, operator.add]]       # reducer: every call adds to the total
    cost_usd: NotRequired[Annotated[float, operator.add]]

@after_model(state_schema=CostState)
def track_cost(state, runtime):
    usage = state["messages"][-1].usage_metadata or {}
    cost = sum(usage.get(f"{side}_tokens", 0) / 1e6 * price for side, price in PRICE_PER_M.items())
    return {"tokens_used": usage.get("total_tokens", 0), "cost_usd": cost}

agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes], middleware=[track_cost], checkpointer=InMemorySaver())
for text in ("When is Dune on?", "And tomorrow?"):
    result = agent.invoke({"messages": [("user", text)]}, {"configurable": {"thread_id": "chat-1"}})
    calls = [m.usage_metadata["total_tokens"] for m in result["messages"] if m.type == "ai"]
    print(f"{text} tokens per call: {calls} | total: {result['tokens_used']} tokens, ${result['cost_usd']:.6f}")
```

```output
When is Dune on? tokens per call: [30, 26] | total: 56 tokens, $0.000016
And tomorrow? tokens per call: [30, 26, 30, 42] | total: 128 tokens, $0.000034
```

- `operator.add` adds the numbers up. Without it, each call would replace the one before
- For a total per **user**, log the numbers with the user's id. LangSmith shows them, too ([Chapter 15](15-testing-agents-and-tracing.md), 15.5)

## 10.16 Jumps, state and live progress

*Later reading.*

> [!IMPORTANT]
> **🎤 "Your hook returns `jump_to: end`, but the agent goes on. Why?"**
>
> *"I forgot to declare the jump. A hook must say `can_jump_to=['end']`, or the jump is ignored, without an error. I test this with a scripted model and count the model calls."*

**A jump leaves the normal way.** Targets are `"end"`, `"model"` and `"tools"`:

```python
def stop_after_one_tool(state, runtime):
    if any(m.type == "tool" for m in state["messages"]):
        return {"messages": [AIMessage("I stopped after one tool call.")], "jump_to": "end"}
    return None

for label, hook in {"no can_jump_to:  ": before_model(stop_after_one_tool),
                    "with can_jump_to:": before_model(can_jump_to=["end"])(stop_after_one_tool)}.items():
    agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes], middleware=[hook])
    messages = agent.invoke({"messages": [("user", "When are Dune and Oppenheimer on?")]})["messages"]
    print(label, [m.type for m in messages], "->", messages[-1].text)
```

```output
no can_jump_to:   ['human', 'ai', 'tool', 'ai', 'ai', 'tool', 'ai', 'ai'] -> Both are on at 7:00 PM.
with can_jump_to: ['human', 'ai', 'tool', 'ai'] -> I stopped after one tool call.
```

- Without the declaration the message was added, but the agent went on
- With a decorator: `can_jump_to=`. In a class: `@hook_config(can_jump_to=["end"])` above the method

**A class with a jump and its own state.** It stops an agent after a number of model calls, and starts from 0 for every message:

```python
from typing_extensions import NotRequired
from langchain.agents import AgentState
from langchain.agents.middleware import hook_config

class CallState(AgentState):
    calls_so_far: NotRequired[int]                     # this middleware's own field in the agent's state

class CallLimit(AgentMiddleware[CallState]):
    """Stops an agent that keeps calling the model, and tells the user."""
    state_schema = CallState

    def __init__(self, limit: int = 10):
        super().__init__()
        self.limit = limit                             # a setting is fine on self: it never changes

    def before_agent(self, state, runtime):
        return {"calls_so_far": 0}                     # start again for each user message

    @hook_config(can_jump_to=["end"])                  # needed for a jump
    def before_model(self, state, runtime):
        if state["calls_so_far"] >= self.limit:
            return {"messages": [AIMessage("I stopped after too many steps. Please rephrase.")], "jump_to": "end"}
        return None

    def after_model(self, state, runtime):
        return {"calls_so_far": state["calls_so_far"] + 1}

agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes], middleware=[CallLimit(limit=3)],
                     checkpointer=InMemorySaver())
for text in ("When is Dune on?", "Thanks anyway"):
    result = agent.invoke({"messages": [("user", text)]}, {"configurable": {"thread_id": "chat-1"}})
    print(f"{text} -> {result['messages'][-1].text} | model calls: {result['calls_so_far']}")
```

```output
When is Dune on? -> I stopped after too many steps. Please rephrase. | model calls: 3
Thanks anyway -> You're welcome! | model calls: 1
```

- Say something when you jump to the end. Otherwise the user gets no answer
- For a plain limit, use the ready-made one ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.1)

**Write to the state from a `wrap_model_call` hook.** It must return the model's answer, so the update travels next to it:

```python
from langchain.agents.middleware import ExtendedModelResponse
from langgraph.errors import InvalidUpdateError

class PlainField(AgentState):
    trace_layer: NotRequired[str]

class LastWins(AgentState):
    trace_layer: NotRequired[Annotated[str, lambda old, new: new]]       # reducer: keep the newest value

def layer(label, schema):
    @wrap_model_call(state_schema=schema, name=label)
    def write_layer(request, handler):
        response = handler(request)
        return ExtendedModelResponse(model_response=response, command=Command(update={"trace_layer": label}))
    return write_layer

for schema in (AgentState, PlainField, LastWins):
    agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[layer("outer", schema), layer("inner", schema)])
    try:
        print(f"{schema.__name__}: trace_layer =", agent.invoke({"messages": [("user", "Hi")]}).get("trace_layer"))
    except InvalidUpdateError as e:
        print(f"{schema.__name__}: InvalidUpdateError:", str(e).splitlines()[0])
```

```output
AgentState: trace_layer = None
PlainField: InvalidUpdateError: At key 'trace_layer': Can receive only one value per step. Use an Annotated key to handle multiple values.
LastWins: trace_layer = outer
```

- **Not declared:** the value is lost, without an error
- **Two writers without a reducer:** an error. With a reducer, the outer one wins here
- If an outer hook calls the model twice, only the second update is kept (checked)

**Send live progress** to whoever is streaming the run ([Chapter 6](06-agents-and-memory.md), 6.14):

```python
from langgraph.config import get_stream_writer

@wrap_tool_call
def tool_activity(request, handler):
    write = get_stream_writer()                        # sends to whoever is streaming this run
    call = request.tool_call
    write(f"started {call['name']} {call['args']}")
    result = handler(request)
    write(f"finished {call['name']}: {getattr(result, 'status', 'success')}")
    return result

agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes], middleware=[tool_activity])
for part in agent.stream({"messages": [("user", "When is Dune on?")]}, stream_mode="custom", version="v2"):
    print(part["type"], "|", part["data"])
```

```output
custom | started check_showtimes {'movie': 'Dune'}
custom | finished check_showtimes: success
```

- `get_stream_writer()` works in every hook. It replaces stream transformers, which are deprecated since 1.7.0

**Hide a hook's data in the trace** with `trace_policy = TracePolicy(process_inputs=omit_payload)` (needs 1.3.15). It hides only this hook's own entry, and the message is still in the others (checked). To hide it everywhere, use `LANGSMITH_HIDE_INPUTS` ([Chapter 15](15-testing-agents-and-tracing.md), 15.5).

## 10.17 Change a ready-made middleware

*Later reading.*

> [!IMPORTANT]
> **🎤 "You extended `PIIMiddleware`, and now nothing is hidden. Why?"**
>
> *"My method replaced the original one. I must call `super()` to keep its work. Often I don't need a subclass at all: I put my own small middleware next to the ready-made one in the list."*

```python
from langchain.agents.middleware import PIIMiddleware

class ReplacedPII(PIIMiddleware):
    def before_model(self, state, runtime):
        print("  my before_model ran")
        return None                                       # the parent's version never runs

class ExtendedPII(PIIMiddleware):
    def before_model(self, state, runtime):
        print("  my before_model ran")
        return super().before_model(state, runtime)       # then do the parent's work

for cls in (PIIMiddleware, ReplacedPII, ExtendedPII):
    print(cls.__name__)
    agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[cls("email", strategy="redact")])
    result = agent.invoke({"messages": [("user", "I'm priya@example.com")]})
    print("  the model reads:", result["messages"][0].text)
```

```output
PIIMiddleware
  the model reads: I'm [REDACTED_EMAIL]
ReplacedPII
  my before_model ran
  the model reads: I'm priya@example.com
ExtendedPII
  my before_model ran
  the model reads: I'm [REDACTED_EMAIL]
```

- `ReplacedPII` only added a print, and the real address reached the model
- **Check it again after each update.** A new version of the original can get a hook that yours then replaces

## 10.18 Questions from the class

- **Is middleware the same as an API gateway?** No. A gateway stands in front of your services and checks every request. Middleware works inside one agent and can read its chat. An LLM gateway, one place for keys, fallbacks and cost logs of all your apps, goes well with it *(added by Claude)*
- **Is LangChain's execution graph a DAG?** No. The loop can cycle (model, tool, model again). LangGraph exposes that graph and lets you control it. LangChain builds and runs it for you
- **Should I mix LangChain, LangGraph and other frameworks in one project?** Generally no. Pick one framework and build several agents in it. Connect truly separate systems with A2A (agent to agent) or a plain API
- **Multi-agent: LangChain or LangGraph?** The end user sees the same agent. LangGraph gives deeper control of the graph, for example custom state changes. LangChain already supports multi-agent setups
- **Parallel child agents lose data when they report to a coordinator.** Use a **shared memory store** (in-memory, Postgres or any database) that every agent can read and write. Do not rely on data passing implicitly between agent calls. Whether parent and child state is shared natively was left to confirm
- **Should an agent validate a user's login or session?** No. That is plain code. Reserve agents for points that need intelligence or tool access
- **Can a browser app get the terminal access Claude Code has?** No. Browsers are deliberately sandboxed. You need an installed application (a VS Code extension) or an access layer such as MCP, never raw browser automation
- **Does every step cost tokens?** No. Tokens are used **only when the model is called**. Your own Python logic costs none. A tool run triggered by a model decision adds no holding cost, and prompt caching reduces cost
- **Is it safe for an agent to read a one-time password from email or SMS?** Only through an explicit, legitimate integration (an MCP connection or a messaging tool) with the user's knowledge. Never by simulated browser or screen automation. That is a serious security anti-pattern
- **Testing changes across many microservices without shell or browser access?** Use containers (Docker) or Kubernetes sandboxes. Do not build an app that asks for broad shell or browser access just to validate changes
- **After I edited a transfer amount and approved it, why did the agent ask for approval again?** That second request came from the **model**. It saw a partial transfer completed and reasoned that a balance remained. It is the model's judgement, not scripted by `HumanInTheLoopMiddleware`
- **Does memory depend on which LLM I use?** No. The checkpointer and thread memory are LangChain mechanisms, independent of the model. Inconsistent remembering is more likely a setup issue, so re-test
- **Why does my Groq/Llama agent call a `BraveSearch` tool I never defined?** Likely a model-specific quirk: some open models expect a particular search tool. Switching model or providing that tool fixed it. Not a bug in your code
- **Is there such a thing as "middleware state"?** The class: no, the agent owns the state and middleware changes it. The docs (tested in 10.6): a middleware can declare a `state_schema`, and its fields are merged into the agent's state. Both hold: there is one state, and a middleware can add fields to it
- **Is Docker the same as a virtual machine?** No. A container shares the host's kernel; a VM runs its own. That makes containers lighter, and it is why untrusted code often runs in stronger sandboxes, such as gVisor or microVMs like Firecracker *(added by Claude)*

## 10.19 Interview corner

**What interviewers listen for:** you know the six hooks and their order, you keep user data in the state and not on `self`, and you know that a shell needs a container.

The 🎤 boxes above are your first answers. These questions go a step further.

### 🟡 Intermediate

<details class="qa"><summary>1. <code>before_model</code> vs <code>wrap_model_call</code>?</summary>

- `before_model` gives state and runtime, to observe or update state. `wrap_model_call` gives the whole request, so you can change the model, tools or messages
- *Stronger answer:* use wrap-style when the **request itself** must change, node-style to observe

</details>

### 🔴 Senior

<details class="qa"><summary>2. Design a custom middleware that enforces a per-tenant rate limit.</summary>

- A class middleware with `before_model` (or `wrap_model_call`) that reads the tenant from runtime context and checks a shared counter
- *Stronger answer:* keep the counter outside the process (Redis), return a friendly message or jump to the end instead of raising, and trace the decision

</details>

<details class="qa"><summary>3. Your coding agent must never delete anything outside its project folder. How do you make sure?</summary>

- Not with the prompt, and not with `workspace_root`: it is a starting folder, not a jail
- A blocklist is easy to get around (`find -delete` and a Python one-liner passed one in testing). An allowlist is stricter but still trusts every allowed program
- Run commands in a sandbox that can only see the project folder (Docker, network off), and require human approval for anything that writes
- *Stronger answer:* layer them: allowlist plus approval plus sandbox, with an audit log of every command and a timeout on each. Remember that text the agent reads (a web page, an issue) can try to inject commands

</details>

<details class="qa"><summary>4. A business rule says "at most two different movies per session". Where does it go, and what can go wrong?</summary>

- A class-based middleware: `wrap_tool_call` on the booking tool, with the booked movies in the middleware's own `state_schema`, saved per thread
- If the rule were "two bookings", `ToolCallLimitMiddleware(thread_limit=2)` already does it. Check for a built-in first
- What goes wrong: parallel tool calls in one turn all see the same state and can pass together; and state on `self` would be shared by every user
- *Stronger answer:* enforce the hard limit in the booking service or database too, switch off parallel tool calls for this agent if needed, and unit test the middleware with a scripted model, including a parallel-call turn

</details>

> [!TIP]
> **🧩 Design question to practise:** *"Build a coding agent that can run tests in a repo."* Cover the shell middleware, the sandbox, which commands need approval, output size limits and how you stop runaway loops.

## Cheat sheet

```python
@before_model                                        # look at the state, or return a dict to change it
def log_calls(state, runtime): print(len(state["messages"]))

@wrap_model_call                                     # change the request, skip the call, or repeat it
def choose(request, handler): return handler(request.override(model=cheap))

class Rules(AgentMiddleware):                        # several hooks, settings on self, counts in the state
    state_schema = MyState
    @hook_config(can_jump_to=["end"])                # without it the jump is ignored
    def before_model(self, state, runtime): return None
    def wrap_tool_call(self, request, handler): return handler(request)
    async def awrap_tool_call(self, request, handler): return await handler(request)     # for ainvoke

agent = create_agent(model, tools, middleware=[log_calls, choose, Rules()])
# order: before_* as listed, after_* the other way round, wrap_* like an onion (the first is outside)
```

## Recap

- **Shell tool:** the model writes the command, your machine runs it. Use a container, never a real server
- **Your own middleware** is only for rules of your business. Look for a ready-made one first
- **Six hooks:** `before_agent` and `after_agent` once per request, the others on every round
- **Return `None`** to change nothing, or a dictionary to change the state
- **`wrap_*` hooks** can change, skip or repeat a call
- **Decorator** for one small hook, **class** for more. Settings on `self`, user data in the state
- **Order:** before = as listed, after = the other way round, wrap = onion

## Practice

**After the first read:**

1. Say the answer of each 🎤 box aloud, without looking
2. Run `ShowSteps` with a question that needs no tool. Which lines are missing?
3. Write a `@before_model` hook that prints the last message
4. Build `choose_model` with your own two models and your own rule
5. Attach three `Layer` objects and say the order before you run it (10.7). This is also Assignment 2 (NovaBank), A2 Q6
6. Build `TwoMovies`, and book three movies one after the other

**After the later sections:**

7. Break `TwoMovies` with three bookings in one message, then close the hole (10.14)
8. Let the shell agent delete files in spite of `block_dangerous_shell`, then try the allowed list (10.10)
9. Call an agent with a `wrap_tool_call` hook with `ainvoke`, and fix the error (10.13)
10. Extend `PIIMiddleware` without `super()`, see what you lose, and repair it (10.17)

## How this chapter was checked

- **Rewritten for a first read (2026-12-28).** 10.1 to 10.8 are new. Old section → new section: 10.1 → 10.1, 10.9, 10.10 · 10.2 → 10.2 · 10.3 → 10.3 · 10.4 → 10.4, 10.11 · 10.5 → 10.5, 10.12 · 10.6 → 10.6, 10.13, 10.16 (`CallLimit`) · 10.7 → 10.17 · 10.8 → 10.7 · 10.9 → 10.2 · 10.10 → 10.8, 10.14, 10.15 · 10.11 → 10.16 · 10.12 → 10.18 · 10.13 → 10.19
- **Output boxes in 10.1 to 10.9 (2026-12-28):** run on `langchain` 1.5.0 and 1.7.1 with identical output, against a local stand-in for the OpenAI and Anthropic APIs with scripted answers. The shell and the files are real
- **The boxes in 10.10 to 10.17** are unchanged from 2026-12-22 (below), not run again. Cheat sheet: not run in its new form
- The stories, the 🎤 answers and `TwoMovies` are added by Claude

**Earlier checks.** The section numbers in this list, and in the sources below, are the old ones:

- **2026-12-22, output blocks:** run on `langchain` 1.5.0 and 1.7.1 (`langgraph` 1.2.25 and 1.3.5, `langchain-openai` 1.8.11, `langchain-anthropic` 1.9.2), identical output, against local stand-ins for the OpenAI and Anthropic APIs. The stand-ins script the model's commands, tool calls and wording. Shell commands, files, the SQLite database, the Docker container (Docker 29.9) and the timings are real
- **Corrected while running them:**
  - 10.1: a command whose output does not end with a line break hangs; the allowlist also refused the tool's own `restart`; the Docker policy fails with its default image and with a relative folder; a key in the program's environment can be read from the shell; all users share one folder
  - 10.4: a hook that adds a system message to the chat breaks a Claude agent that has a system prompt. The class's `MyPIIMiddleware` example added one too
  - 10.5: the cache hook returned empty answers and mixed up users
  - 10.6: the docs' call counter goes silent in a saved chat; wrap hooks with a plain `def` crash under `ainvoke`
  - 10.7: adding `wrap_model_call` to a `PIIMiddleware` subclass is harmless on 1.5.0 but switches off output redaction on a live stream on 1.7.1
  - 10.10: `request.system_message` can be `None`; the cost hook logged each call but never added them up; movie titles are now compared without upper and lower case; `parallel_tool_calls` works for Claude too
  - 10.11: a `TracePolicy` hides one hook's own spans, not the message. Custom stream transformers are deprecated since `langchain` 1.7.0 (removal in 2.0), so a hook with `get_stream_writer()` replaces them
- **2026-12-22, one home per topic:** hook basics point to Chapter 7, choosing a model per call lives only in 10.5, the docs' best practices are merged into 10.9, the third call counter is gone, and ten class questions that repeated their own section were removed (10.1, 10.3 to 10.6, 10.8 and 10.11 answer them). The old "Added by Claude" section moved into 10.1, 10.6 and 10.9
- **2026-12-23:** the 10.4 example passed one SQLite connection to every tool call. With four lookups in one turn, 3 of 141 turns crashed. Now each call opens its own connection, and 139 of 139 turns were right (both versions together)
- **Checked, but not in a box** (same set-up, both versions):
  - 10.1: the tool's name and arguments; a temporary folder without `workspace_root`; `startup_commands`; a redaction rule; `Exit code: 2` with status `error` for a failing command; output cut after 100 lines; `curl` on a reply without a final line break; `restart` together with a command
  - 10.5: the simple cache hook, asked twice and by two users
  - 10.6: the docs' counter with a checkpointer over four messages; a class with its own `tools`; two instances of one class; one instance on two agents; the table (`invoke`, `stream`, `ainvoke`, `astream`)
  - 10.10: a failing cancellation; wrong tool arguments; a tool that returns a `Command`; a guard that only replies; `parallel_tool_calls` in the request to both providers
  - 10.11: jumps from `after_model`, to `'model'` and to `'tools'`; hooks after a jump; the trace policy with a local tracer; an outer hook that calls the handler twice; the stream writer in all six hooks
- **Not run:** a real provider, so which commands a real model picks and how it reacts to a refusal; the Codex sandbox, Windows (read from the source), an SSH session, Colab, LangSmith, the ChatGPT router (web reports only)
- Class 14 has no code folder in the repo. The `custom_middleware.py` file the transcript mentions is not there
- The class's Colab notebook (linked from the Weekend 08 README) is on Google Drive, which this environment's network blocks, so the class code was taken from the recording transcript
- The 2026 review added the diagrams, 🏭 In production boxes, graded interview layout, extra senior and design questions and the cheat sheet. These are Added by Claude: standard engineering practice
- **Cheat sheet (2026-12-22):** ran as one agent on `langchain` 1.5.0 and 1.7.1 against the stand-in

## Sources and further reading

- Live-Class-2026, `classes_summary/14 - 16 Aug - Shell Tools & Custom Middleware.md`
- Live-Class-2026, `classes_transcription_summary/14 - 16 Aug - LangChain - Shell Tools & Custom Middleware.md`
- Live-Class-2026, `Weekend 08 - 15-16 Aug/README.md`
- `Assignment_2_Agents_and_Prebuilt_Middleware.ipynb` (questions only)
- The corrections listed above are from testing, not from the class sources
- LangChain docs: [Custom middleware](https://docs.langchain.com/oss/python/langchain/middleware/custom), read in full 2026-11-15 from its source (`langchain-ai/docs` commit `04d4d4a`, `custom.mdx` and its six Python snippet files) and re-read on the live page 2026-12-22, for the decorator arguments (10.4), handler call counts (10.5), class attributes (10.6), best practices (10.9), the examples (10.10), jumps, tracing and state updates (10.11)
- LangChain docs: [Built-in middleware](https://docs.langchain.com/oss/python/langchain/middleware/built-in), section "Shell tool" (re-read 2026-12-22), for the settings, the policies, the interrupt limitation and the redaction warning
- LangChain docs: [Migrate from event streaming](https://docs.langchain.com/oss/python/migrate/event-streaming) (read 2026-12-22), for the move from stream transformers to `get_stream_writer()` (10.11). The deprecation notes themselves are in the installed `langchain` 1.7.1
- Class 14 recording transcript (16 Aug 2026), uploaded by you; teaching part only (00:04–03:14; the doubt session after it was left out): the shell demos, the Windows remark, the business rules, hooks vs webhooks, async hooks, "middleware state", and the closing question on stopping deletes
- ChatGPT's model router (10.5), secondary reporting: [Fortune](https://fortune.com/2025/08/12/openai-gpt-5-model-router-backlash-ai-future/) and [TechCrunch](https://techcrunch.com/2025/08/12/chatgpts-model-picker-is-back-and-its-complicated), web-checked 2026-11-15
- Added by Claude: the guards and the allowlist in 10.1, the database-in-context code in 10.4, `CineBotRules`, the input guard and the cost hook in 10.10, the gateway and Docker notes, and interview questions 10–13

Previous: [Chapter 9, Guardrails, to-do lists and tool resilience](09-guardrails-to-do-lists-and-tool-resilience.md) · Next: [Chapter 11, Runtime and human-in-the-loop](11-runtime-and-human-in-the-loop.md)
