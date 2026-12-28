# Chapter 10: Shell tools and custom middleware

## 10.1 `ShellToolMiddleware`: build your own "Claude Code"

**The question:** how do Claude Code, Cursor or GitHub Copilot create and edit real files on your machine?

- **The trick: access to a terminal.** Anyone who can run shell commands can create, edit and delete files and run scripts
- That is the whole mechanism behind "AI that edits your code": a capable model plus real shell access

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

- The model only wrote the commands. The middleware ran them and sent each result back as a tool message
- `show` is a small helper for this section: each command after a `$`, then what came back
- No terminal window has to be open. The middleware starts its own `/bin/bash`
- Checked: the middleware adds one tool named `shell`, with two arguments, `command` and `restart`

✅ *Output, here and in all of 10.1: run on `langchain` 1.5.0 and 1.7.1 (identical output) against a local stand-in for the OpenAI API, which plays the model (its commands and replies are scripted). The shell, the files and every command result are real.*

**Tool or middleware?** Both, honestly.

- It behaves like a tool: it exposes a **persistent shell session** the agent sends commands through
- LangChain files it under middleware. That is a framework design choice, not a deep distinction

**Where does the agent actually run?**

- **Not on a LangChain server.** On the machine that runs your code
- Google Colab is a real Linux machine, with your files under `/content`. The class used `workspace_root="/content/cinebot_workspace"` there
- The model provider only supplies the **brain**: it decides *which* command to run. Execution happens where your agent's code runs, with whatever shell access you gave it

**The live demos** (each followed the same pattern: the model requests a command, the tool runs it, the result returns as a tool message, the model summarises):

- "Create a reports folder if it does not already exist" → a real folder appeared in the file browser
- "Do research on the NBA and save it in `nba_research.txt`" → the file landed **in the workspace**. Asking a chat product the same thing gives a file that exists only in *its* sandbox and can never reach your machine
  - The "research" came from the model's own memory: the agent had no search tool. Treat such a file as the model's recollection, not research
- "Create `Hello_world.py` with one print line" → the message history showed: the human message, an AI message with the tool call (`cat > Hello_world.py << ...`), a tool message confirming the write, and a final AI message. The same command in a real terminal gave an identical file
- "Write a script that creates two folders, run it, then delete it" → a full write, execute, clean-up cycle in one flow
- "Create and run a simple calculator app" → the same pattern scales to small working programs
  - Running it **timed out**: the calculator waited for keyboard input that never comes, so the tool gave up and restarted the shell ("Commands that hang", below)
- "Delete all files and folders inside your workspace" → it did, at once. That demo was the class's case for the Docker policy, and for the guards at the end of 10.1

### One shell per message

**Why the shell tool has `before_agent` and `after_agent` hooks** (asked in class 14 and left for later; answered from the installed code)

- `before_agent` starts a new `/bin/bash` process and runs `startup_commands`. `after_agent` runs `shutdown_commands` and ends that process
- So the "persistent" session lasts **one `invoke`**, not one chat:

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

- Inside one message, `GREETING` and the folder carried over from command to command. In the next message both were gone, although it is the same chat
- Files survive between messages. Variables, `cd` and running processes do not. Write anything the next message needs to a file
- Without `workspace_root`, each run works in a new temporary folder (`/tmp/langchain-shell-…`) that is deleted when the run ends (tested). Set it whenever files must outlive the run

### Commands that hang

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

- **Programs that wait for input.** The agent cannot type into a running program. It waits until `command_timeout`, then the shell is restarted and its variables are lost
  - So run programs non-interactively: arguments, piped input, `--yes` flags
- **Output without a line break at the end.** The command worked, but the tool did not notice and waited for the timeout
  - The tool prints its own end marker after every command and looks for it at the **start** of a line. `printf`, `curl` on a JSON API and `cat` on some files leave it in the middle of one
  - End such commands with `; echo`, and put that rule in the system prompt

### Settings worth knowing

- **`env`:** the variables the shell gets. Without it the shell started with none of yours: no `HOME`, no keys, and not your `PATH`, so `python3` was the system's, not the one in your virtual environment (checked)
  - The library's own description says the opposite, that the shell inherits your environment. So list what you need, and rely on neither
- `startup_commands` and `shutdown_commands`: run when the shell opens and closes. *Checked:* `startup_commands=["export GREETING=from_startup"]` made `$GREETING` available to the agent's commands
- `tool_name` (default `"shell"`), `shell_command` (default `/bin/bash`), `redaction_rules`
  - *Checked:* `RedactionRule(pii_type="api_key", detector=r"sk-[a-zA-Z0-9-]{8,}")` turned `KEY=sk-demo-12345678` into `KEY=[REDACTED_API_KEY]`
  - **Redaction runs after the command** (docs). It cleans what the model sees, but on the host policy it does **not** stop a command from sending a secret somewhere else
- Policy limits: `command_timeout` (default **30 seconds**), `max_output_lines` (default **100**; the rest is cut, and the model is told). Long jobs need a different approach

**Windows**

- The class: "Windows does not have shell access, so we will have to control that"
- From the installed code: after each command the tool sends `printf '<marker> %s\n' $?` to read the exit code. That is POSIX shell syntax, and the default shell is `/bin/bash`
- So on Windows, point `shell_command` at a POSIX shell (WSL or Git Bash). PowerShell and `cmd` would not understand the marker. *Read from the source; not tested on Windows*

**Remote machines.** Can an agent run commands on a secured remote machine (a Kubernetes cluster you reach by SSH)? Yes. Put the SSH connection in the shell tool's **startup commands**. Once your own machine is connected, the agent inherits that access (class statement, not run here).

**Related tools, in the Deep Agents book:** a filesystem middleware with a few scoped operations (not full shell access), and sub-agent orchestration: [Deep Agents, Chapter 2](../deep-agents/02-deep-agents-middleware.md).

### What a command can reach

`workspace_root` tells the agent where to work. It is the starting folder, **not a jail**. Priya and Arjun use the same agent below. The program was started with `CINEBOT_KEY=sk-demo-123` in its environment, the usual way to pass a key:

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

- **One folder for every user.** One middleware object has one `workspace_root`, so Arjun's chat read Priya's note. Build the middleware per user, each with its own folder or, better, its own container
- **The whole machine.** `cd /` just works. Treat the host policy as full access to the machine and the user it runs as
- **Your keys.** The shell did not get the variable, but one command read it from the program that started the shell. On Linux, a process's starting environment is a file that the same user can read
- **Prompt injection becomes command injection.** If an agent reads untrusted text (a web page, an email) and has a shell, that text can try to make it run commands. Do not combine the two without isolation

### Docker: the same tool in a closed box

| Execution policy | Where commands run | Use it for |
|---|---|---|
| **`HostExecutionPolicy()`** (the default) | directly on this machine, with full access | trusted places such as a personal notebook or a dev sandbox |
| **`DockerExecutionPolicy()`** | in a new container for each run, network off | anything untrusted |
| **`CodexSandboxExecutionPolicy()`** | in an existing Codex CLI sandbox | extra isolation without Docker (not run here) |

Whichever you pick, the mechanism is the same: the agent may run real shell commands somewhere. Here Arjun tries again, inside a container:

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

- The key and the network are out of reach, and so is the rest of the machine
- The workspace is not: Docker shares that one folder with the container, so commands can still read, change and delete what is in it. Share only what the agent needs

> [!WARNING]
> **`DockerExecutionPolicy()` fails with the default settings** (checked with Docker 29.9).
> - The default image is Alpine Linux, which has no `/bin/bash`, and the tool starts `/bin/bash`. Set `shell_command="/bin/sh"` as above, or use an image with bash: `DockerExecutionPolicy(image="python:3.12-slim")` worked
> - A relative `workspace_root` fails too, because Docker needs an absolute path
> - The errors don't name the cause: `Command timed out` for the first, `Shell session is not running` for the second

### Approval before every command

`HumanInTheLoopMiddleware` ([Chapter 7](07-middleware.md), 7.6) can ask a person before the shell runs anything:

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

- At the first pause nothing had run: `step1.txt` did not exist yet
- **But the shell does not survive a pause** (docs: persistent shell sessions do not yet work with interrupts). `GREETING` was lost; the file was not
- So make each command self-contained (`cd /app && VAR=x ./run.sh`) and keep state in files

> [!IMPORTANT]
> **🏭 In production**
> - Never run a shell tool on a real server or laptop: use a throwaway container or sandbox with no secrets and limited network
> - `workspace_root` is a starting folder, not a jail; isolation must come from the sandbox
> - Log every command the agent runs, and require approval for anything that writes outside the workspace
> - *Added by Claude.*

### Stopping dangerous commands (class 14)

The last question of the class: how do you stop the agent deleting folders without permission? The class answer: check the command in `after_model`, when the model proposes it. `wrap_tool_call` works too; the two stop at different points:

| Gate | What it sees | When it blocks |
|---|---|---|
| `after_model` | every command the model proposes in that turn, before any of them runs | the turn ends with your message |
| `wrap_tool_call` | one command, just before it runs | the model gets an error tool message and can try something else |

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

- Without a guard, one command emptied the workspace, as in class
- `block_dangerous_shell` stopped `rm -rf`. The model read "Blocked", tried `find … -delete`, and the files were gone anyway
- `refuse_dangerous_plan` ended the run before any command ran. No command is listed, because the guard replaced the model's message (same `id`)

> [!CAUTION]
> **A blocklist is not a safety boundary.**
> - *Tested:* `find . -mindepth 1 -delete`, a one-line Python script and a plain `rm a.txt b.txt` all passed `block_dangerous_shell`
> - There are endless ways to delete a file, and a refused model may simply try another one: the error message invites it
> - Treat a blocklist as a speed bump, never as the protection

An allowlist is stricter: only named commands, and no shell tricks (*added by Claude*):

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

- **Let `restart` through.** It is the shell tool's own option and carries no command, so an allowlist that only looks at `command` refuses it. A call with both a restart and a command is refused by the tool itself (checked)
- An allowlist narrows what the agent can **ask for**. It cannot limit what an allowed program **does**: `pytest` runs whatever code the tests contain, and `cat` reads any path, because `workspace_root` is not a jail
- The layers, weakest first: blocklist → allowlist → human approval for anything that writes → a sandbox that limits what any command can touch (Docker, network off)
- For edits, give the agent narrow file tools (read, write and edit inside one folder, as Deep Agents' filesystem middleware does) and keep the shell for commands

## 10.2 Why custom middleware

- Every prebuilt middleware is **generic**. It has to be, because LangChain cannot know your business rules
- CineBot examples no prebuilt middleware can know:
  - no customer books more than two movies in one session
  - flag it if the bot ever names a competing cinema chain
  - log every cancellation in a very specific internal audit format
- Custom middleware closes that gap
- Same relationship as Pydantic to plain Python: Python has no field validation built in, so a dedicated layer was added on top
- All three rules are built in 10.10 ("CineBot's three rules, built"). The first one also has a prebuilt answer, if "two movies" means two bookings

## 10.3 Hooks: six points to intercept execution

> Hooks are extension points in custom middleware that let you intercept, inspect or modify agent execution at specific stages of the lifecycle.

You write a small function and tell LangChain **where** in the run it should execute. The diagram and the two kinds of hook (node-style and wrap-style) are in [Chapter 7](07-middleware.md), 7.2. Here all six run in one agent, with one tool call:

```python
from langchain.agents import create_agent
from langchain.agents.middleware import AgentMiddleware
from langchain.tools import tool

@tool
def check_showtimes(movie: str) -> str:
    """Get today's showtimes for a movie."""
    return "7:00 PM"

log = []

class Trace(AgentMiddleware):
    """Writes down each of the six points as the run passes it."""
    def __init__(self, label):
        super().__init__()
        self.label = label

    @property
    def name(self):                                 # each middleware needs its own name (10.6)
        return f"Trace[{self.label}]"

    def before_agent(self, state, runtime): log.append(("before_agent", self.label))
    def before_model(self, state, runtime): log.append(("before_model", self.label))
    def after_model(self, state, runtime):  log.append(("after_model", self.label))
    def after_agent(self, state, runtime):  log.append(("after_agent", self.label))

    def wrap_model_call(self, request, handler):
        log.append(("wrap_model_call: in", self.label))
        response = handler(request)                 # the model runs here
        log.append(("wrap_model_call: out", self.label))
        return response

    def wrap_tool_call(self, request, handler):
        log.append(("wrap_tool_call: in", self.label))
        result = handler(request)                   # the tool runs here
        log.append(("wrap_tool_call: out", self.label))
        return result

agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes], middleware=[Trace("A")])
agent.invoke({"messages": [("user", "When is Dune on?")]})
for step, label in log:
    print(step)
```

```output
before_agent
before_model
wrap_model_call: in
wrap_model_call: out
after_model
wrap_tool_call: in
wrap_tool_call: out
before_model
wrap_model_call: in
wrap_model_call: out
after_model
after_agent
```

- **`before_agent` and `after_agent` run exactly once per invocation**: the very start and the very end
- Everything in between runs once per loop pass. Here that was two model calls and one tool call
- A `wrap_*` hook shows up twice, because it holds the call: your code runs before `handler(request)` and after it
- LangChain builds the execution graph and calls each hook at its declared point. Your code does not decide when
- Restaurant picture: `before_model` is being seated before the meal, you can observe and set a few things. `wrap_model_call` wraps the whole experience: you set the exact order, down to "no onions"

✅ *Output, here and in the rest of the chapter: run on `langchain` 1.5.0 and 1.7.1 (identical output) against local stand-ins for the OpenAI and Anthropic APIs, which play the model (its tool calls and wording are scripted). The hooks, tools, state and streams are real.*

**Two things a hook is not**

- **A hook is not a webhook** (class 14). A hook runs inside your agent's own loop, at a point you choose. A webhook is an HTTP request that another service sends to you when something happens
- **Middleware is not a gateway either** (class question). An API gateway sits in front of services at the network edge: auth, rate limits and routing for every request. Middleware runs inside one agent's loop and can read its state
  - An **LLM gateway**, a proxy in front of the model providers ([Chapter 3](03-models-messages-and-parameters.md), 3.2), can centralise keys, fallbacks and cost logs for every app at once. Keep in middleware what needs the agent's state *(added by Claude)*

**Why no `before_tool` and `after_tool`?**

- A LangChain design choice, not a universal rule. Google's Agent Development Kit does have separate tool callbacks
- LangChain folds that into **`wrap_tool_call`**, which can do the same job
- Frameworks make different trade-offs, like languages: Python needed Pydantic added for validation, while C++ and Java have it built in

## 10.4 Decorator-based middleware

The simplest way to define a hook is a decorator on a function.

```python
from typing import Any
from langchain.agents import create_agent, AgentState
from langchain.agents.middleware import before_model, before_agent, after_agent
from langgraph.runtime import Runtime

@before_model
def log_before_model(state: AgentState, runtime: Runtime) -> dict[str, Any] | None:
    """Log every call about to be made to the model."""
    print(f"[LOG] About to call model with {len(state['messages'])} messages so far")
    return None          # None means "observed, nothing to change"

@before_agent
def connecting_to_DB(state: AgentState, runtime: Runtime) -> dict[str, Any] | None:
    print("I have connected to DB")
    return None

@after_agent
def disconnecting_to_DB(state: AgentState, runtime: Runtime) -> dict[str, Any] | None:
    print("I have disconnected to DB")
    return None

logged_agent = create_agent(
    "openai:gpt-5-mini", tools=[], checkpointer=InMemorySaver(),
    middleware=[connecting_to_DB, log_before_model, disconnecting_to_DB],
)
for text in ("How are you?", "And now?"):
    print("user:", text)
    logged_agent.invoke({"messages": [("user", text)]}, {"configurable": {"thread_id": "chat-1"}})
```

```output
user: How are you?
I have connected to DB
[LOG] About to call model with 1 messages so far
I have disconnected to DB
user: And now?
I have connected to DB
[LOG] About to call model with 3 messages so far
I have disconnected to DB
```

- **Return `None`:** "I observed this, I change nothing". **Return a dict:** it **updates the state**
- **You do not pass `state` and `runtime` yourself.** LangChain calls your function with them. A hook must accept the parameters its type provides. A hook defined with **no parameters** fails with `TypeError: bad() takes 0 positional arguments but 2 were given` (shown live, checked)
- **Decorators take arguments** (docs): `state_schema=` adds the middleware's own state fields (used in 10.10, cost tracking); `can_jump_to=` declares jump targets (10.11)
- **`before_agent` is the natural place to set up** (open a database connection, load what the run needs), because it fires once at the start. **`after_agent` is the natural place to tear down**
- **"Once" means once per `invoke`, and a chat calls `invoke` once per user message.** Two messages opened two connections above

So pass the database in `context` instead *(added by Claude)*:

- **In production:** a connection pool, created once, when the app starts. Each tool call borrows a connection from it
- **Here:** the file name, because SQLite comes without a pool. Each tool call opens its own connection
- Keep `before_agent` for per-run setup, such as loading this user's profile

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

- `BK2000` belongs to another user, so the tool did not show it
- **Never put one plain connection in the context.** Tool calls of one turn run at the same time, and a shared connection can crash or return another booking's row ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.3)
- Typing the argument as `ToolRuntime[AppContext]`, not a bare `ToolRuntime`, also removes the Pydantic serializer warning seen in class 11 ([Chapter 6](06-agents-and-memory.md), 6.12; checked)

**A dict you return is saved in the chat,** so be careful what you add. A system message is the classic mistake:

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

- The new system message landed after the user's message. OpenAI accepts that. `langchain-anthropic` does not accept system messages in two places, so the call failed
- For a fact that should shape the next call only, change the request instead of the chat: `request.override(system_message=...)` in a wrap hook (10.10). That works with both, and nothing is saved (checked)

**Why "before model" is its own hook and not just "before agent"**

- Imagine the user's first message holds personal information: a name, an email, a booking id
- Redact it at `before_agent`, before it enters the system? Or at `before_model`, just before the brain sees it?
- The class point: tools such as `get_booking` or `cancel_booking` might need the **real** id, so stripping too early breaks them. The model does not need the raw value
- Separate hook points exist so you can act at the exact stage you mean
- **A caveat from testing:** the built-in PII middleware writes the masked text **into the state**. Later steps, including the model's own tool arguments, then carry the masked value. If a tool needs the real id, keep it somewhere the tool can read it (the run `context`, the store or a state field), not only in the chat text

## 10.5 `wrap_model_call`: gating and dynamic model selection

`wrap_model_call` was used once already for VIP gating ([Chapter 7](07-middleware.md), 7.4). Here is a second, genuinely new use:

```python
from langchain.chat_models import init_chat_model
from langchain.agents.middleware import wrap_model_call

advanced_model = init_chat_model("anthropic:claude-sonnet-4-6")
basic_model = init_chat_model("anthropic:claude-haiku-4-5-20251001")

@wrap_model_call
def dynamic_model_selection(request, handler):
    """Use a cheap model for short conversations, a capable one once it gets complex."""
    message_count = len(request.state["messages"])
    chosen_model = advanced_model if message_count > 10 else basic_model
    return handler(request.override(model=chosen_model))

cost_aware_agent = create_agent(basic_model, tools=[], middleware=[dynamic_model_selection], checkpointer=InMemorySaver())
for i in range(1, 8):
    messages = cost_aware_agent.invoke({"messages": [("user", f"question {i}")]},
                                       {"configurable": {"thread_id": "chat-1"}})["messages"]
    print(f"question {i}, {len(messages) - 1:2} messages so far -> {messages[-1].response_metadata['model_name']}")
```

```output
question 1,  1 messages so far -> claude-haiku-4-5-20251001
question 2,  3 messages so far -> claude-haiku-4-5-20251001
question 3,  5 messages so far -> claude-haiku-4-5-20251001
question 4,  7 messages so far -> claude-haiku-4-5-20251001
question 5,  9 messages so far -> claude-haiku-4-5-20251001
question 6, 11 messages so far -> claude-sonnet-4-6
question 7, 13 messages so far -> claude-sonnet-4-6
```

- A short, simple exchange does not need the most expensive model. Past a length threshold (here, more than 10 messages) it is upgraded automatically
- It is the same idea as the automatic model routing in chat products
  - **How the products do it** (reported): ChatGPT's GPT-5 used a trained "real-time router" that picks a fast or a reasoning model from the conversation type, its complexity, the tools it needs and explicit intent ("think hard"). Manual Auto, Fast and Thinking modes were added later
  - A message count is a crude stand-in for that. For a model that makes the choice, see `ModelRouterMiddleware` ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.3)
  - *Web-checked 2026-11-15 (Fortune, TechCrunch; secondary reporting, see Sources)*
- `wrap_model_call` is the right hook because it hands you **the exact request object**, so you can override the model before the call goes out. `before_model` cannot do that
- **What you can change on the request:** `model`, `messages`, `system_message`, `tool_choice`, `tools`, `response_format`, `state`, `runtime` and `model_settings`
- **In real client work,** two patterns are what actually gets used: automatic model selection by conversation complexity, and dynamic tool loading (7.4). The class examples are the real thing, not edge cases

**You decide how often the handler runs** (docs): **zero** times to short-circuit, **once** for the normal flow, **several** times to retry.

**Zero times: answer from a cache**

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

- The second "When is Dune on?" cost one model call instead of two: the final answer came from the cache. The first call only asks for a tool, so its reply is never stored
- Priya and Arjun typed the same words, but the system prompt differs, so the key differs too
- Returning your own `ModelResponse` without calling `handler` is one of two ways a middleware can **stop** the model call. The other is a jump (10.11)

> [!WARNING]
> **A cache keyed on the last message alone is wrong twice** (checked; this page used to show one).
> - A question that needed a tool came back **empty** the second time. The stored "answer" was the tool request, which has no text
> - Arjun's "Show my booking" returned **Priya's** booking, because both typed the same words
> - Ready-made caches and their limits are in [Chapter 3](03-models-messages-and-parameters.md), 3.8

**Several times: retry**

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

- For real retries, prefer the built-in `ModelRetryMiddleware` (backoff, jitter, `retry_on`; [Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.8)

## 10.6 Decorator or class?

- **Decorator-based**
  - Best for **one hook** and quick prototyping
  - One implementation only (sync or async)
  - Re-decorate each time you reuse it
- **Class-based**
  - Best for **several hooks**, more complex or reusable configuration
  - Can define **both sync and async** versions of a hook (the base class has `abefore_model`, `awrap_model_call` and so on)
  - Define once, instantiate and reuse across projects

The class's example counts model calls on the object itself:

```python
class CallCounterMiddleware(AgentMiddleware):
    def __init__(self, warn_after: int = 3):
        super().__init__()
        self._num_calls = 0
        self.warn_after = warn_after

    def before_model(self, state, runtime):
        self._num_calls += 1
        if self._num_calls > self.warn_after:
            print("That's a lot of calls. Keep your credit card ready.")
        return None

counter = CallCounterMiddleware()
agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[counter], checkpointer=InMemorySaver())
for user in ("priya", "priya", "arjun", "arjun"):
    agent.invoke({"messages": [("user", "Hi")]}, {"configurable": {"thread_id": user}})
    print(f"{user}: the counter says {counter._num_calls}")
```

```output
priya: the counter says 1
priya: the counter says 2
arjun: the counter says 3
That's a lot of calls. Keep your credit card ready.
arjun: the counter says 4
```

- **Pitfall:** Arjun sent two messages and got the warning meant for four. One middleware object serves every user, chat and agent it is attached to, so a count on `self` mixes them all
- `self` is fine for **settings** that never change, such as `warn_after`. Anything about one user or one run belongs in the agent's **state**

**Your own state field: `state_schema`**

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

    @hook_config(can_jump_to=["end"])                  # needed for a jump (10.11)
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

- The first message kept asking for a tool and was stopped after 3 model calls, with an answer. The next message started again at 0
- `calls_so_far` lives in the agent's state, so it is separate for each chat and saved with it. The agent's state becomes the agent schema **plus** every middleware's `state_schema`
- Undeclared fields are dropped without an error (10.11)

> [!WARNING]
> **The docs' version of this counter goes silent in a saved chat** (checked; this page used to show it).
> - It never sets the count back to 0 and adds no message when it stops. With a checkpointer and a limit of 2, messages 3 and 4 got **no reply**: the last message in the chat was the user's own
> - So reset per message in `before_agent`, and say something whenever you jump to the end
> - For a plain limit use the built-in `ModelCallLimitMiddleware` ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.1)

**More about classes**

- A method with the exact hook name is picked up automatically. You do not need decorator syntax inside a class
  - Call the second parameter `runtime`. With another name the run fails: `TypeError: ... missing 1 required positional argument` (checked). A decorated function may use any names
- Class-based is the usual production choice once a middleware needs more than one hook, internal state, or reuse
- **`tools`:** a class can ship its own tools (`tools = [write_note]`), as `TodoListMiddleware` ships `write_todos`. They are registered on the agent automatically (checked)
- **Each middleware needs a unique name.** By default the name is the **class name**. *Checked:* attaching two instances of one class raises `AssertionError: Please remove duplicate middleware instances`
  - The built-in limit and PII middlewares give each instance its own name (`PIIMiddleware[email]`, `ToolCallLimitMiddleware[cancel_booking]`), which is why you can attach several. For your own class, override `name`, as `Trace` does in 10.3

**Async: `wrap_*` hooks need a second version**

Web apps usually call `ainvoke` or `astream`. A wrap hook written the usual way crashes there:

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

| You wrote | under `invoke`, `stream` | under `ainvoke`, `astream` |
|---|---|---|
| node hook with `def` (`before_model`, `after_agent`, ...) | works | works |
| **wrap hook with `def`** | works | **`NotImplementedError`** |
| node hook with `async def` | `TypeError` | works |
| wrap hook with `async def` | `NotImplementedError` | works |

- Every other wrap hook in this book is a plain `def`, so it needs an `awrap_*` version before you put it in an async app
- A decorated function can only be one of the two. For both, write a class and put the shared work in a normal method that both versions call
- If your app only ever uses `ainvoke` or `astream`, one `async def` is enough

**Do async hooks run at the same time?** In class, an async hook was said to run without waiting for the one before it to finish. They take turns:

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

- Each hook is a step of the graph, and a step finishes before the next one starts. What async buys you is that the server can serve **other** requests while a hook waits on I/O, not overlap inside one run

## 10.7 Extending a prebuilt middleware

Can you extend `PIIMiddleware` instead of replacing it? Yes, with plain Python inheritance.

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

- **Overriding a hook replaces it.** `ReplacedPII` only added a print, and the model got to read the real address. Call `super()` to keep the parent's work
- **Check which hooks the parent has, and again after each upgrade.** The class added a `wrap_model_call` to its `PIIMiddleware` subclass, a hook the parent did not have
  - That is still true on 1.5.0. On 1.7.1 the parent has one, which redacts streamed answers, and the subclass switches it off: with `apply_to_output=True` the raw address went out on the stream (checked)
- **Often you need no subclass.** To add something next to a prebuilt middleware, write a small one of your own and list both: `middleware=[PIIMiddleware("email"), MyLogging()]`

## 10.8 Execution order

```mermaid
flowchart LR
    subgraph Outer["Middleware A (first in list)"]
        subgraph Inner["Middleware B"]
            H[handler: model or tool call]
        end
    end
    In([request]) --> Outer --> Out([response])
```

With several middlewares, each with several hooks, order matters. Cooking analogy: tasting while you cook is one middleware with **two hook points**, once after adding salt and once right before serving.

**The rule:**

- Every **`before_*`** hook runs in the **declared order**
- Every **`after_*`** hook runs in **reverse**: the last middleware's `after_model` and `after_agent` fire first
- **`wrap_*`** hooks **nest**: the first middleware is outermost. It is entered first and exits last
- Why reverse? Whichever connection opens first should close last. It is a **stack** (last in, first out), not a queue

The `Trace` class from 10.3, attached three times:

```python
from itertools import groupby

log.clear()
agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes], middleware=[Trace("A"), Trace("B"), Trace("C")])
agent.invoke({"messages": [("user", "When is Dune on?")]})
for step, group in groupby(log, key=lambda entry: entry[0]):
    print(f"{step:21}", *[label for _, label in group])
```

```output
before_agent          A B C
before_model          A B C
wrap_model_call: in   A B C
wrap_model_call: out  C B A
after_model           C B A
wrap_tool_call: in    A B C
wrap_tool_call: out   C B A
before_model          A B C
wrap_model_call: in   A B C
wrap_model_call: out  C B A
after_model           C B A
after_agent           C B A
```

- One line per step, in the order the run passed them. The model and the tool run between each `in` and `out`
- The class said `wrap_tool_call` does **not** reverse. That is true for **entering**: it starts in the declared order. As a wrapper it still exits in reverse, like every wrap hook
- If the first middleware opens a database connection in `before_agent`, it is also the **last** to close it in `after_agent`
- This is also why the middleware that must see a raw exception sits **inside** ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.6)

**One middleware, two hooks.** A good PII middleware needs two hook points: mask the input at `before_model` so the brain never sees it, **and** check the model's own output at `after_model`, in case the model itself produces something sensitive (such as a made-up Aadhaar number).

## 10.9 Best practices

- Keep each middleware focused on **one thing**
- **Put critical middleware first** in the list (docs): it is the outermost wrapper and sees `before_*` first (10.8)
- **Handle errors inside** the middleware. Its own bug should not be what crashes the agent
  - A hook that raises stops the run. Wrap risky work (a database call) in `try/except` and decide what to return
- Choose the hook deliberately: node-style (`before_model`, ...) to **observe** or validate, wrap-style (`wrap_model_call`, `wrap_tool_call`) when the **request must change** or the call may be skipped or repeated
- **Document** any custom state a middleware relies on or adds
- **Test** middleware on its own where you can, not only inside a full agent run. A scripted stand-in model, as in this book, makes order and state changes easy to assert
- **Default to a prebuilt middleware** whenever one already covers the need. Write your own only for a genuinely business-specific rule

## 10.10 Custom middleware examples

**A system prompt for one call, with prompt caching**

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

- `request.system_message` is a `SystemMessage` even when you passed `system_prompt="text"`. Read it as a list with `.content_blocks`, add blocks, and hand back a new `SystemMessage`
- **It is `None` when the agent has no system prompt.** Without the `if`, the second agent crashed: `AttributeError: 'NoneType' object has no attribute 'content_blocks'` (checked)
- **Prompt caching (Anthropic):** everything up to the block with `"cache_control": {"type": "ephemeral"}` is cached ([Chapter 3](03-models-messages-and-parameters.md), 3.8)
- You may also pass a `SystemMessage` straight to `create_agent(system_prompt=...)`

**Watch every tool call**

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

- Log before, call `handler(request)`, log the result, and **re-raise** on failure: this hook only watches, so the error still reaches whoever handles it
- A tool that returns a `Command` has no `status`, so read it with `getattr`. A logger must not be the thing that crashes
- Wrong arguments are not an exception here: the hook sees a tool message with status `error` (checked)

**Two more you have seen:** a model chosen per call (10.5) and tools chosen per call ([Chapter 7](07-middleware.md), 7.4).

*Source: LangChain docs, [Custom middleware](https://docs.langchain.com/oss/python/langchain/middleware/custom), "Examples". The fixes are from testing.*

### CineBot's three rules, built (class 14)

Class 14 opened custom middleware with three rules no prebuilt middleware can know (10.2). One class covers all three, with two hooks and its own state (*added by Claude*: the class named the rules but did not code them):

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

Six messages in one session:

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

- **Rule 1:** Oppenheimer and Dune were booked, Interstellar was refused. "oppenheimer" in small letters was fine, because `casefold()` makes both spellings one movie. Without it they counted as two (checked)
- **Rule 2** flagged StarScreen. It flags, it does not block. To block, return the reply replaced (same `id`), as `refuse_dangerous_plan` does in 10.1
- **Rule 3** logs in `finally`, so a failed cancellation is logged too, with `"status": "error"` (checked). The user comes from `runtime.context`, never from the model
- **Why one class:** two hooks, its own `state_schema` and a setting (`max_movies`). Those are the cases where 10.6 says to prefer a class
- **The booked list lives in state, not on `self`,** so it is per session and saved with the thread (10.6). The `operator.add` reducer lets updates add up
- **Cancelling does not free a slot:** the list only grows. If it should, ask the booking system which movies are booked now instead of keeping a second list
- **Rule 1 has a prebuilt answer if it means bookings:** `ToolCallLimitMiddleware(tool_name="book_seats", thread_limit=2)` ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.2). "Two **different** movies" needs the custom version

**Several bookings in one turn slip past the rule:**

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

- Every tool call of one turn sees the same state, so none of the three saw the others
- The built-in limit counts in `after_model`, where all calls of the turn are visible together, before any of them runs. A stricter rule 1 belongs there too
  - It refused the third booking, Interstellar. The refusal is listed first because it is written before the tools run

> [!WARNING]
> **Enforce hard limits where the booking is written:** the booking service or a database constraint. The middleware is the early, friendly check.
> - Or allow one tool call per turn with `request.override(model_settings={**request.model_settings, "parallel_tool_calls": False})` in a `wrap_model_call` hook
> - *Checked:* OpenAI got `"parallel_tool_calls": false`, and `langchain-anthropic` turned the same setting into Claude's `disable_parallel_tool_use`

### The "10 million tokens" guard

Class 14's other example: should you process a giant request at all?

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

- The first message was 50,000 words. It got the refusal with 0 model calls, and the next message worked normally
- **Replace the message, don't just answer it.** The input is already in the thread when `before_agent` runs. A guard that only replied sent all 250,000 characters to the model with the next question (checked)
- Replace it with a short placeholder rather than deleting it: some providers reject a history that starts with an AI message ([Chapter 6](06-agents-and-memory.md), 6.9)
- `count_tokens_approximately` is a fast estimate. Use the provider's own counter when the number must be exact

### Cost tracking per conversation (*added by Claude*)

Every model reply carries `usage_metadata`; an `after_model` hook can add it up, so you see cost per user or conversation instead of only the monthly bill.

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

- Each message needed two model calls. The totals grow across both messages, because the state is saved with the chat
- The adding is done by `operator.add`, the reducer. Without it each call would overwrite the one before
- For a total per **user**, log these numbers with a `user_id` from `runtime.context` and sum them in your log tool
- It counts the agent's own model. A second model inside another middleware (a summarizer, a judge) is not included
- Pair it with the call-limit middleware ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md)): tracking shows the cost, limits cap it
- LangSmith shows the same numbers per trace if tracing is on ([Chapter 15](15-testing-agents-and-tracing.md), 15.5)

## 10.11 Agent jumps, tracing and state composition

**Agent jumps**

- A node-style hook can leave the normal flow by returning a dict with `jump_to`. Targets: `'end'` (the end of the run, or the first `after_agent` hook), `'tools'` (the tools node) and `'model'` (the model node, or the first `before_model` hook)
- Declare the targets a hook may use, or the jump is ignored:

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

- Without the declaration the "I stopped" message was added, but the agent carried on: a second tool call and two more model calls. There is no error
- From `after_model` the jump worked either way (checked), but always declare it: the docs' own class example leaves it out, so its limit never triggers
- With a decorator, pass `can_jump_to=`. On a class method, put `@hook_config(can_jump_to=["end"])` above it (10.6)
- `after_agent` hooks still run after a jump to the end. The other `before_model` hooks further down the list do not (checked)

**Configure tracing**

- Hook spans record their inputs and outputs by default. Set `trace_policy = TracePolicy(process_inputs=omit_payload)` on a middleware to leave the input out of its trace (needs `langchain>=1.3.15`)
- `configure_trace_policy(TracePolicy(...))` sets a global default, and `configure_trace_policy(None)` clears it. A middleware's own policy overrides the global one
- **This is not a privacy switch.** It empties that hook's own spans only. The spans of the agent, the model step and the provider call still held the user's message (checked with a local tracer). To hide it everywhere, use `LANGSMITH_HIDE_INPUTS` ([Chapter 15](15-testing-agents-and-tracing.md), 15.5)

**State updates from wrap hooks**

- A node-style hook returns a dict. A wrap hook must return the model's answer, so it packs an update next to it: an `ExtendedModelResponse` with a `Command`
- The field must be declared, and it needs a reducer when more than one layer writes it:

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

- **Not declared** (`AgentState`): the update was dropped without an error. The class's `trace_layer` example ran into this
- **A plain field:** two layers wrote to it in one step, which LangGraph refuses
- **With a reducer:** the commands apply inner first, then outer, so "the last one wins" means the outer one. That is what the docs mean by "the outer one wins"
- **Retry-safe** (docs, checked): when an outer middleware called the handler twice, only the second inner command was kept

**Live progress from a hook**

A hook can send its own messages to whoever is streaming the run ([Chapter 6](06-agents-and-memory.md), 6.14, custom updates):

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

- `get_stream_writer()` works in every hook. Under a plain `invoke` the messages go nowhere, and the hook does no harm (checked)
- This replaces **stream transformers** (`StreamTransformer`, `transformers=`), which this page used to teach. LangChain deprecated them in 1.7.0 and will remove them in 2.0

*Source: LangChain docs, [Custom middleware](https://docs.langchain.com/oss/python/langchain/middleware/custom) (Agent jumps, Configure tracing, State updates).*

## 10.12 Questions from the class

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

## 10.13 Interview corner

**What interviewers listen for:** you know the six hooks and the **onion** order of wrap hooks, when to write a class vs a decorator, and that a shell tool needs a sandbox, not trust.

### 🟢 Basic

<details class="qa"><summary>1. How do coding assistants edit files on your machine?</summary>

- They have access to a terminal. A model decides the command, the shell tool runs it on the machine where the agent runs
- *Stronger answer:* the execution policy decides how much damage a bad command can do (host, Docker, sandbox)

</details>

<details class="qa"><summary>2. Name the six hooks and say which run once.</summary>

- `before_agent`, `before_model`, `wrap_model_call`, `after_model`, `wrap_tool_call`, `after_agent`
- `before_agent` and `after_agent` run once per invocation. The rest run on every loop pass
- *Stronger answer:* there is no `before_tool` or `after_tool`. `wrap_tool_call` does that job

</details>

<details class="qa"><summary>3. <code>before_model</code> vs <code>wrap_model_call</code>?</summary>

- `before_model` gives state and runtime, to observe or update state. `wrap_model_call` gives the whole request, so you can change the model, tools or messages
- *Stronger answer:* use wrap-style when the **request itself** must change, node-style to observe

</details>

### 🟡 Intermediate

<details class="qa"><summary>4. When would you write a class instead of a decorated function?</summary>

- More than one hook, internal state, async support, or reuse across projects
- *Stronger answer:* instance state is shared across runs and agents, so per-run data belongs in agent state

</details>

<details class="qa"><summary>5. In what order do hooks run for three middlewares?</summary>

- `before_*` in declared order, `after_*` in reverse, `wrap_*` nested with the first outermost
- *Stronger answer:* it is stack order: the first to open is the last to close

</details>

### 🔴 Senior

<details class="qa"><summary>6. You override <code>before_model</code> in a <code>PIIMiddleware</code> subclass and PII stops being redacted. Why?</summary>

- Overriding a hook **replaces** the parent's version. Call `super().before_model(state, runtime)` to keep it
- *Stronger answer:* often no subclass is needed: list your own small middleware next to the prebuilt one. A subclass can also break on an upgrade, when the parent gains the hook you added

</details>

<details class="qa"><summary>7. Give two real uses of <code>wrap_model_call</code>.</summary>

- Dynamic model selection by conversation complexity, and dynamic tool loading

</details>

<details class="qa"><summary>8. Design a custom middleware that enforces a per-tenant rate limit.</summary>

- A class middleware with `before_model` (or `wrap_model_call`) that reads the tenant from runtime context and checks a shared counter
- *Stronger answer:* keep the counter outside the process (Redis), return a friendly message or jump to the end instead of raising, and trace the decision

</details>

<details class="qa"><summary>9. Your middleware returns <code>{"jump_to": "end"}</code> from <code>before_model</code>, but the agent keeps going. Why?</summary>

- The hook did not declare its targets: add `@hook_config(can_jump_to=["end"])`, or `@before_model(can_jump_to=["end"])`
- Without it the jump is dropped from `before_model` (10.11), though `after_model` happens to honour `"end"`
- Also check the counter field is declared in the middleware's `state_schema`, or it is never saved
- *Stronger answer:* write a unit test that runs the agent with a scripted model and asserts the number of model calls, because this failure is silent

</details>

<details class="qa"><summary>10. Your coding agent must never delete anything outside its project folder. How do you make sure?</summary>

- Not with the prompt, and not with `workspace_root`: it is a starting folder, not a jail
- A blocklist is easy to get around (`find -delete` and a Python one-liner passed one in testing). An allowlist is stricter but still trusts every allowed program
- Run commands in a sandbox that can only see the project folder (Docker, network off), and require human approval for anything that writes
- *Stronger answer:* layer them: allowlist plus approval plus sandbox, with an audit log of every command and a timeout on each. Remember that text the agent reads (a web page, an issue) can try to inject commands

</details>

<details class="qa"><summary>11. A business rule says "at most two different movies per session". Where does it go, and what can go wrong?</summary>

- A class-based middleware: `wrap_tool_call` on the booking tool, with the booked movies in the middleware's own `state_schema`, saved per thread
- If the rule were "two bookings", `ToolCallLimitMiddleware(thread_limit=2)` already does it. Check for a built-in first
- What goes wrong: parallel tool calls in one turn all see the same state and can pass together; and state on `self` would be shared by every user
- *Stronger answer:* enforce the hard limit in the booking service or database too, switch off parallel tool calls for this agent if needed, and unit test the middleware with a scripted model, including a parallel-call turn

</details>

<details class="qa"><summary>12. The agent ran <code>cd build</code> and set a variable, but in the next message both were gone. Why?</summary>

- `ShellToolMiddleware` starts a new shell in `before_agent` and ends it in `after_agent`, so each `invoke`, each user message, gets a fresh shell
- Files on disk survive; variables, `cd` and running processes do not. A human-approval pause resets the shell too (10.1)
- *Stronger answer:* make each command self-contained (`cd build && make`), keep what must last in files or in the agent's state, and set `workspace_root` so the files are not in a temporary folder that is deleted after the run

</details>

<details class="qa"><summary>13. Your logging middleware works in the notebook, but the web app raises <code>NotImplementedError</code>. Why?</summary>

- The web app calls `ainvoke` or `astream`. A `wrap_tool_call` or `wrap_model_call` written with a plain `def` has no async version
- Write a class with both `wrap_tool_call` and `awrap_tool_call`. Node hooks such as `before_model` work both ways
- *Stronger answer:* test through the same call your app uses, because `invoke` hides this

</details>

> [!TIP]
> **🧩 Design question to practise:** *"Build a coding agent that can run tests in a repo."* Cover the shell middleware, the sandbox, which commands need approval, output size limits and how you stop runaway loops.

## Cheat sheet

```python
from langchain.agents.middleware import AgentMiddleware, before_model, wrap_model_call, hook_config

@before_model                                        # node-style: observe, or return a dict to update the state
def log_calls(state, runtime): print(len(state["messages"]))

@wrap_model_call                                     # wrap-style: change the request, skip the call, repeat it
def one_tool_per_turn(request, handler):
    return handler(request.override(model_settings={**request.model_settings, "parallel_tool_calls": False}))

class Rules(AgentMiddleware[MyState]):               # several hooks, settings on self, counts in the state
    state_schema = MyState
    @hook_config(can_jump_to=["end"])                # without it the jump is ignored
    def before_model(self, state, runtime): return None      # or {"messages": [AIMessage("...")], "jump_to": "end"}
    def wrap_tool_call(self, request, handler): return handler(request)
    async def awrap_tool_call(self, request, handler): return await handler(request)     # for ainvoke and astream

agent = create_agent(model, tools, middleware=[log_calls, one_tool_per_turn, Rules()])
# order: before_* as listed, after_* reversed, wrap_* nested (the first is outermost)
# shell: one bash per invoke. Files stay; variables and cd do not. End the output with a line break
# safety: a blocklist leaks. Allowlist + approval + Docker (shell_command="/bin/sh", absolute workspace_root)
```

## Recap

- Shell access is the trick behind coding assistants. The agent runs commands **where its code runs**. The model only decides which command
- Policies: host (full access), Docker (isolated; its default image needs `shell_command="/bin/sh"`, and the folder an absolute path), Codex sandbox. `workspace_root` is a starting folder, not a jail, and one folder for all users
- The shell tool starts a fresh shell for every `invoke`. Commands that wait for input, or whose output has no line break at the end, time out. It needs a POSIX shell
- Blocklists are easy to get around. Use an allowlist, approval and a sandbox
- Six hooks. `before_agent` and `after_agent` run **once** per `invoke`, so once per user message. The other four run on every loop pass. There is no `before_tool`, use `wrap_tool_call`
- `before_model` observes state and runtime. `wrap_model_call` receives and can rewrite the **request**
- Return `None` to change nothing, or a dict to update state. Never add a system message to the chat that way
- Decorators for one hook, classes for several hooks, state, async and reuse. Settings on `self`, counts in the state
- Under `ainvoke` a plain `def` wrap hook crashes: add the `awrap_*` version. Async hooks still run one after another
- Subclassing: an overridden hook **replaces** the parent's, so call `super()`
- Order: `before_*` declared order, `after_*` reversed, `wrap_*` nested. A stack, last in, first out
- Share a connection pool through `context`, never one plain connection. Declare `can_jump_to`, or the jump is ignored
- Business rules belong in a class-based middleware with its own state, and hard limits also in the system of record

## Practice

1. Recreate the `ShellToolMiddleware` demo: create a file, run a script, clean up. Read the message history and map each step
2. Write a `before_agent` and `after_agent` pair that simulates connecting to and disconnecting from a resource. Confirm the print order
3. Build `dynamic_model_selection` with your own two models and your own threshold
4. Convert a decorator-based middleware into a class-based `AgentMiddleware` and add internal state (a call counter)
5. Subclass `PIIMiddleware` and override `before_model`. Watch what you lose, then get it back with `super()`
6. Attach three middlewares with a `print` in every hook and verify "before in order, after reversed, wrap nested"
7. Put `HumanInTheLoopMiddleware` on the shell tool so every command needs approval
8. Assignment 2 (NovaBank), the part this chapter now lets you answer. The assignment has no answer key:
   - A2 Q6: the exact rule for how `before_*`, `after_*` and `wrap_*` hooks order themselves when combined, and why `before_*` and `after_*` differ (10.8)
   - (A1 Q4 and Q5, Q8, Q9, Q12 to Q15 and the capstone still need later material)
9. Give the shell agent `block_dangerous_shell`, then get around it with `find . -delete`. Replace it with the allowlist and try again
10. Build `CineBotRules`, book three different movies in one session, then book two in a single turn with parallel tool calls. Explain the result
11. Send a 50,000-word message to an agent with `reject_huge_input` and a checkpointer. Print the saved thread
12. Call an agent that has a `@wrap_tool_call` hook with `ainvoke`. Read the error, then fix it

## How this chapter was checked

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
