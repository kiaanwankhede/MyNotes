# Chapter 5: How do I step into the loop? (middleware)

*In Chapter 4, `create_agent` took over the loop. That is comfortable, but now the loop is closed: you can't write a line into it any more. At work you need exactly that: catch an error, log each call, stop a question that is too long. This chapter shows the official way in. It is called middleware.*

*Short on time? Read the four 🎤 answers, the picture of the loop in 5.2, the table "Mistakes that nobody reports" in 5.4, and "What to remember".*

> [!NOTE]
> You need the agent and its tools from Chapter 4. As there, no request went to a real provider. A small practice server on my computer gave prepared answers. Everything that the middleware does is real. The end of the chapter says it exactly.

## 5.1 A tool fails, and the whole agent stops. What now?

> [!IMPORTANT]
> **🎤 "What is middleware in LangChain?"**
>
> Middleware is my own code at fixed points of the agent loop, for example before each model call or around each tool call.
>
> - I give a list of such parts to `create_agent`, and I don't touch the tools or the loop.
> - I use it for rules that count for the whole agent: errors, logging, limits, or asking a person first.
> - LangChain has many ready parts.
> - One example: if a tool raises an error, the run normally stops. With `ToolErrorMiddleware`, the model gets a short text and can go on.

**The problem.** Your agent has ten tools, and all of them ask the leave system. For a moment it doesn't answer. In 4.3 you saw what happens: one error inside a tool, and the whole run stops. You could write `try` and `except` into all ten tools. Is there a way to write it only once? **Yes, with middleware: one piece of code around all tools.**

**An everyday example.** In a restaurant kitchen there is one counter between the cooks and the guests. Each plate goes over it. A person stands there, looks at each plate and wipes the edge. If a steak is burnt, they don't serve it. They tell the guest: "Sorry, no steak today." The cooks don't cook differently because of that. But nothing gets past this counter.

**Now the technical part.** First a tool without any protection. It asks the leave system over the network:

```python
import httpx
from langchain.tools import tool

LEAVE_API = "https://leave.example.com"

@tool
def leave_days(year: int) -> str:
    """Days of leave the user has left
    in one year."""
    r = httpx.get(
        f"{LEAVE_API}/days/{year}",
        timeout=5,
    )
    r.raise_for_status()
    left = r.json()["days_left"]
    return f"{left} days left"
```

For the test I used an address on my own computer where nobody answers. So the agent stops, and the employee gets nothing:

```output
httpx.ConnectError: [Errno 111]
Connection refused
```

(`raise_for_status()` makes an error out of an answer such as 404 or 500.)

Before we catch anything: which errors mean "the system is down, try later"? **No connection, no answer in time, too many requests, and errors inside the other server.** A wrong path (404) or a wrong key (401) doesn't belong there. That is a mistake on our side, and waiting doesn't help. We write this down in a small function:

```python
def is_down(error):
    if isinstance(
        error, httpx.HTTPStatusError
    ):
        code = error.response.status_code
        return code == 429 or code >= 500
    return isinstance(
        error, httpx.TransportError
    )
```

`isinstance(x, Y)` asks: is `x` of the kind `Y`? `TransportError` is the common name for "no connection" and "no answer in time". (One weak point: a typing mistake in the name of the server also looks like "no connection". Your log shows it.) 429 means "too many requests", and numbers from 500 on are errors of the other server (2.6).

Now the function for the middleware. LangChain calls it with two things, the error and the request for the tool:

```python
import logging
from langchain.agents.middleware import (
    ToolErrorMiddleware,
)

READ_ONLY = {"leave_days"}

def on_error(error, request):
    if not is_down(error):
        return None
    name = request.tool_call["name"]
    logging.error(
        "%s: %s", name,
        type(error).__name__,
    )
    if name in READ_ONLY:
        return (
            "The system doesn't answer. "
            "Tell the user to try again "
            "later. Don't guess."
        )
    return (
        "It is not clear whether this "
        "worked. Don't try again. Tell "
        "the user to check with HR."
    )
```

Read it from top to bottom:

- **`return None`** means: I don't handle this error. Then the run stops as before
- **Your log gets the name of the tool and the kind of error,** for example `leave_days: ConnectError`. We leave out the full text of the error, because it can contain an address or an employee number. The model doesn't see it either
- **Then the text for the model.** Reading again is harmless, booking again isn't (4.5). So only the tools in `READ_ONLY`, a set of names, get "try again later". All others get the careful text, also a new `cancel_leave` that a colleague adds next month. That is sometimes too careful, but nobody books twice

You give it to the agent in the list `middleware`:

```python
from langchain.agents import create_agent

agent = create_agent(
    model=model,
    tools=[leave_days],
    middleware=[
        ToolErrorMiddleware(on_error)
    ],
)
result = agent.invoke({"messages": [
    HumanMessage(
        "How many days do I have in 2027?"
    )
]})
show(result["messages"])
```

(`model` and the helper `show` come from Chapter 4.)

```output
human: How many days do I have in 2027?
model wants: leave_days {'year': 2027}
tool: The system doesn't answer. Tell
      the user to try again later.
      Don't guess.
ai: The leave system doesn't answer
    right now. Please try again later.
```

The tool is the same as before. Only the list `middleware` is new, and it protects all tools of this agent. This is what happened:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant M as Model
    participant W as Middleware
    participant T as Tool
    M->>W: leave_days
    W->>T: leave_days
    T--xW: ConnectError
    Note over W: log, then text
    W-->>M: "doesn't answer"
```

The error never reached the loop. The middleware turned it into a normal tool message, with `status="error"`, so your program can still see that something went wrong.

### Should I catch every error?

**No. Catch what you expect, and let the rest stop the run.** If the leave system is down, the model can say something useful. But if your code contains a mistake, for example a field name that doesn't exist, a polite text only hides it. In my test, the run stopped with a `KeyError` and with a 404, and that is right.

The employee still shouldn't see an empty page then. So catch the rest in your app, around the whole call:

```python
def answer(question):
    try:
        result = agent.invoke({
            "messages": [
                HumanMessage(question)
            ]
        })
    except Exception:
        logging.exception("agent")
        return ("Something went wrong. "
                "We are looking into it.")
    return result["messages"][-1].text
```

(`logging.exception` writes the full error. You need it to find the mistake, so only a few people should be able to read this log.)

Wrong inputs never arrive in `on_error`. If the model writes "Friday" for a year, LangChain sends that back to the model by itself, as in 4.3. I tried it: my function wasn't called.

### `try` in the tool, or middleware?

**Take `try` for something that concerns one tool, and middleware for a rule that counts for all of them.**

| Case | Better |
|---|---|
| One tool needs its own text | `try` in the tool |
| The same rule for many tools | Middleware |
| Tools that you didn't write | Middleware |
| A rule such as "not more days than left" | The code of the tool (4.5) |

The last line is important. A business rule must hold even when somebody calls the tool from another program. Middleware exists only inside *this* agent.

**How the example fits.** The cooks are the tools, and the guests are the model. The person at the counter is the middleware. The burnt steak is the error, and "Sorry, no steak today" is the text for the model.

**The limit.** This part doesn't try again. It only turns the error into a text. Trying again is a separate part, and 5.2 shows how both work together.

## 5.2 Where can I step in, and in which order?

> [!IMPORTANT]
> **🎤 "Which hooks does middleware have, and in which order do they run?"**
>
> A hook is a place where my code can step in. There are two kinds.
>
> - Four of them run before or after something: `before_agent`, `before_model`, `after_model` and `after_agent`.
> - The other two, `wrap_model_call` and `wrap_tool_call`, hold one call, so they can change it, repeat it or skip it.
> - The order in the list matters: 'before' runs forwards, 'after' backwards, and with 'wrap' the first one is outside.
> - So error handling comes before the retry. Otherwise the retry never sees the error.

**The problem.** You want to do three things: check the question once, log each model call, and repeat a tool that failed. Do all three go into the same place? **No, each one needs its own place.** You check the question with `before_agent`, you log with `wrap_model_call`, and you repeat with `wrap_tool_call`. There are six such places, and one is called a **hook**.

**Now the technical part.** Here is the loop from Chapter 4 with the six places:

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    Q["Question"] --> A["before_agent"]
    A --> B["before_model"]
    B --> M["wrap_model_call<br/>around the <b>model</b>"]
    M --> C["after_model"]
    C --> D{"Wants<br/>a tool?"}
    D -->|yes| T["wrap_tool_call<br/>around the <b>tool</b>"]
    T --> B
    D -->|no| E["after_agent"]
    E --> F["Answer"]
```

*The boxes "model" and "tool" are the loop that you know. Everything else is a place for your code.*

| Hook | How often? | Typical use |
|---|---|---|
| `before_agent` | Once, at the start | Check the question |
| `before_model` | In each round | Check a limit |
| `wrap_model_call` | Around each model call | Other model, other prompt, log |
| `after_model` | In each round | Check the answer |
| `wrap_tool_call` | Around each tool call | Errors, retries, log |
| `after_agent` | Once, at the end of a run without an error | Add up, tidy up |

There are **two kinds**:

1. **The four with "before" and "after" are stations** on the way. They see the **state**, which is the dictionary with `messages` that the agent carries through the run (4.3). They can look at it, add something or replace a message. They can also end the whole run
2. **The two with "wrap" hold one single call in their hands.** They get a function called `handler`. The model or the tool runs only when they call it. So they decide: once, several times, or not at all

How do you choose? **If it is about one call, take `wrap`. If it is about the chat or the whole run, take a station.** Measuring time is a good example for `wrap`: you need the moment before *and* after the call.

Don't put anything into `after_agent` that must always happen. If the run stops with an error, it isn't called. I tried it.

### Several parts at once

You give a list, and it can contain many parts. Who comes first? **Before the model, the first in the list. After the model, the last in the list.**

**An everyday example.** In the morning you put on socks first, then shoes. In the evening it goes the other way round: shoes first, then socks. What you put on last is taken off first.

I built two parts, A and B, that print their name at each place, and gave them to the agent with `middleware=[A, B]`. One question, one tool. This is the first round:

```output
A before agent
B before agent
A before model
B before model
A model >
B model >
B model <
A model <
B after model
A after model
A tool >
B tool >
B tool <
A tool <
```

(`>` is before the call, and `<` is after it.) After that came the second round with the answer, and at the very end `B after agent`, `A after agent`.

**There are three rules, and you can read them in the output:**

1. **"before":** from first to last, A then B
2. **"after":** backwards, B then A
3. **"wrap":** A is outside, B is inside, and the model is in the middle. Think of a box in a box

The third rule as a picture:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant A as A (outside)
    participant B as B (inside)
    participant M as Model
    A->>B: handler
    B->>M: handler
    M-->>B: response
    B-->>A: response
```

### Why does the order matter?

**Because the outer part sees only what the inner one lets through.** Here is a case that you will have at work. You want to try a failed tool again, and only if it still fails should the model get a text. LangChain has a ready part for each: `ToolRetryMiddleware` tries again, and `ToolErrorMiddleware` writes the text.

```python
from langchain.agents.middleware import (
    ToolRetryMiddleware,
)

retry = ToolRetryMiddleware(
    max_retries=2,
    retry_on=is_down,
    tools=list(READ_ONLY),
    on_failure="error",
)
agent = create_agent(
    model=model,
    tools=[leave_days],
    middleware=[
        ToolErrorMiddleware(on_error),
        retry,
    ],
)
```

- **`max_retries=2`** means two more tries after the first one, with a pause of about 1 and then 2 seconds. Remember that a person is waiting: three tries with a `timeout` of 5 seconds can take 18 seconds
- **`retry_on`** says which errors are worth another try. Here we use our `is_down` again. Without this line, almost every error is repeated. In my test, a plain mistake in the code ran three times, and a 404, too
- **`tools`** names the tools that may be repeated. Here we take the same names as in 5.1, as a list. Never put a booking there (8.4)
- **`on_failure="error"`** means: if the last try fails, too, pass the error on. Then the outer part can write the text

I used a tool that fails twice and works the third time, and tried both orders:

| Order in the list | Tool ran | The model got |
|---|---|---|
| error, retry | 3 times | `3 days left` |
| retry, error | **1 time** | "doesn't answer" |

What happened in the second row? The error part was inside. It turned the first error into a normal text at once. The retry part outside saw a fine result, and had nothing to repeat. **No error, no warning. Your retries simply don't exist.**

How do you find the right order? My advice: say in simple sentences what should happen. "If the tool fails, try again. If it still fails, write a text."

- Then turn it round: **the last step stands first in the list.** And test it once with a tool that fails.
- The same question helps with a log: outside the retry it writes one line with the whole time, and inside it writes one line for each try.
- 9.10 has an order for all the ready-made parts.

One small trap: LangChain doesn't accept two parts with the same name in the list (`Please remove duplicate middleware instances`), and normally the name is the name of the class. If you need two retries with different settings, write a small class of your own for the second one: `class SlowRetry(ToolRetryMiddleware): pass`.

### Does it cost steps?

**Stations yes, `wrap` no.** A `before_model` needs one step in each round. That matters only if you set a low `recursion_limit` yourself (4.3). If such an agent suddenly stops with a `GraphRecursionError`, first look whether it goes round in circles. If not, set the limit higher.

**How the example fits.** A is the sock and B is the shoe. "before" is the morning, and "after" is the evening. For "wrap", the box in the box is the better picture: whatever goes in or out passes the outer box, too.

**The limit.** You can step in only at these six places. You can end the loop early, but you can't build a new way through it, for example "first search, then check, then write". For that you build your own graph (Chapter 11).

## 5.3 How do I write my own?

> [!IMPORTANT]
> **🎤 "Have you written your own middleware? How does it work?"**
>
> Yes, for example a log for each model call.
>
> - For one hook I write a function with a decorator such as `@wrap_model_call`.
> - It gets the request and a handler. I call the handler, measure the time and return the response.
> - If I need settings or several hooks, I write a class that inherits from `AgentMiddleware`.
> - Two things are important: in a web app, a wrap hook needs an async version, and I never keep data of one run on `self`, because all users share this object.

(Say "yes" only if you have done it. If not, say: "Not yet in a project, but I know how it works", and go on in the same way.)

**The problem.** Your boss asks: "Why does an answer take 12 seconds, and what does it cost?" LangSmith shows you that (4.4). But you want the numbers in your own log, next to those of your other programs. How do you get them there? **With a middleware of your own, and it needs about ten lines.**

**Now the technical part.** We start with the smallest version, a function:

```python
import time
from langchain.agents.middleware import (
    wrap_model_call,
)

@wrap_model_call
def log_model(request, handler):
    start = time.perf_counter()
    response = handler(request)
    sec = time.perf_counter() - start
    answer = response.result[0]
    usage = answer.usage_metadata or {}
    print(f"model {sec:.1f} s,",
          usage.get("input_tokens"),
          "in,",
          usage.get("output_tokens"),
          "out")
    return response
```

- **`@wrap_model_call`** makes a middleware out of the function. Such a line with `@` above a function is called a **decorator**, and you know it from `@tool`. For each of the six hooks there is one with the same name
- **`request`** contains everything that will be sent to the model
- **`handler(request)`** is the real call. The line before it runs before the model, and the line after it runs after the model
- **`response.result[0]`** is the `AIMessage`, and `usage_metadata` has the tokens (2.3). Input and output have different prices, so you log both. `or {}` is important: some providers send no numbers, and a log must never stop the agent
- **`return response`** hands the answer on. Without this line the agent gets nothing, and I got an `AttributeError`

You put the name of the function into the list, without `()`:

```python
agent = create_agent(
    model=model,
    tools=[my_days],
    middleware=[log_model],
)
agent.invoke({"messages": [
    HumanMessage("How many days?")
]})
```

(`my_days` is a small tool that needs 2 seconds here and returns "3 days left".)

```output
model 0.5 s, 21 in, 9 out
model 0.5 s, 21 in, 9 out
```

Two lines, because one question with one tool means two model calls.

- For the cost, multiply the tokens with the prices of your model (2.3).
- (Time and tokens come from my practice server. With a real model, the second call has more input, because the whole list is sent again, 2.2.)
- And where are the 2 seconds of the tool? **Not in this log, because it lies only around the model.** For the tools you need the second hook.

What you find in `request`:

| `wrap_model_call` | `wrap_tool_call` |
|---|---|
| `request.messages` | `request.tool_call` with `name`, `args`, `id` |
| `request.system_message` | `request.tool` |
| `request.tools`, `request.model` | |
| `request.state` | `request.state` |
| `request.runtime.context` | `request.runtime.context` |

`runtime.context` is the context from 4.7. So your log can also write *which* user it was.

### As a class: several hooks and settings

When is a function not enough? **When you need two hooks together, a setting, or both versions, normal and async.** Then you write a class. Three things about classes, in case you rarely write them:

- **`class Log(AgentMiddleware)`** means: `Log` can do everything that `AgentMiddleware` can, and we add or change something. One says "it inherits"
- **`__init__`** runs when you create the object. `super().__init__()` first does what the class above does
- **`self`** is the object itself. What you put into `self.slow` is there in all its methods

The methods have exactly the names of the hooks:

```python
from langchain.agents.middleware import (
    AgentMiddleware,
)

class Log(AgentMiddleware):
    def __init__(self, slow=10):
        super().__init__()
        self.slow = slow

    def note(self, what, start):
        sec = time.perf_counter() - start
        mark = ""
        if sec > self.slow:
            mark = "SLOW"
        print(f"{what} {sec:.1f} s", mark)

    def wrap_model_call(
        self, request, handler
    ):
        start = time.perf_counter()
        try:
            return handler(request)
        finally:
            self.note("model", start)

    def wrap_tool_call(
        self, request, handler
    ):
        start = time.perf_counter()
        try:
            return handler(request)
        finally:
            call = request.tool_call
            self.note(call["name"], start)
```

- **`slow`** is a setting: everything above it gets a mark
- **`note`** is a normal helper and not a hook
- **The tokens** are missing here, only to keep the code short. In a real log you add the lines from `log_model`
- **`try` and `finally`:** the code in `finally` always runs, after the `return` and also when the call fails. So a call that broke down after 30 seconds is in the log, too. In the function above it was missing

Now you put an *object* into the list, so with `()`:

```python
agent = create_agent(
    model=model,
    tools=[my_days],
    middleware=[Log(slow=1)],
)
```

```output
model 0.5 s 
my_days 2.0 s SLOW
model 0.5 s 
```

Now you can answer the first question of your boss: the tool is the slow part, and not the model.

Three things to know about such a log.

- In real life, also write whether the call worked, and a number for the run. Otherwise you can't tell the lines of two users apart.
- LangChain's own repeats after a 429 (2.6) happen *inside* the handler. In my test three attempts were one line in the log, only with a longer time.
- And write only names and numbers into the log, not the messages. They contain private data (4.4).

### And in a web app?

There you call the agent with `ainvoke` (2.9). Does your middleware still work? **The stations yes, the `wrap` hooks no.** With `log_model` or `Log`, the run stops:

```output
NotImplementedError: Asynchronous
implementation of awrap_model_call is
not available. [...]
```

**A `wrap` hook needs its own async version.** For a function, you write `async` in front, and `await` before the handler:

```python
@wrap_model_call
async def log_model(request, handler):
    start = time.perf_counter()
    response = await handler(request)
    sec = time.perf_counter() - start
    print(f"model {sec:.1f} s")
    return response
```

Such a function can do only *one* of the two, `invoke` or `ainvoke`. A class can have both. Its async methods have an `a` in front of the name, and you need one for **each** `wrap` hook of the class:

```python
class WebLog(Log):
    async def awrap_model_call(
        self, request, handler
    ):
        start = time.perf_counter()
        try:
            return await handler(request)
        finally:
            self.note("model", start)
```

The second method, `awrap_tool_call`, looks the same, with the name of the tool. Don't forget it. Without it, the run stops at the first tool call, with the same error.

`WebLog` inherits the rest from `Log`, so it works with `invoke`, too, and you put `WebLog(slow=1)` into the list. What works with `ainvoke`:

| Part | With `ainvoke` |
|---|---|
| Ready parts such as `ToolErrorMiddleware` | Yes, they have both |
| Your stations, such as `before_model` | Yes, also as a normal function |
| Your `wrap` hooks | Only with an async version |

### The trap: numbers in `self`

Now your boss wants the tokens for each *question*, not for each call. So you add them up in `self.sum`, and set it to 0 in `before_agent`. What can go wrong? **The number is wrong as soon as two users ask at the same time.** This is the code:

```python
class WrongCount(AgentMiddleware):
    def __init__(self):
        super().__init__()
        self.sum = 0

    def before_agent(self, state, runtime):
        self.sum = 0

    def after_model(self, state, runtime):
        last = state["messages"][-1]
        usage = last.usage_metadata or {}
        self.sum += usage.get(
            "total_tokens", 0
        )

    def after_agent(self, state, runtime):
        print(self.sum)
```

It looks right. But you create the agent once, when the app starts, and so there is **one object for all users**. It is like one notepad on a counter where two waiters add up two bills. Asha and Ben ask at the same moment, and both runs write into the same number:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant A as Asha's run
    participant S as self.sum
    participant B as Ben's run
    A->>S: set to 0
    B->>S: set to 0
    A->>S: + 30
    B->>S: + 30
    A->>S: + 30
    S-->>A: 90 (right: 60)
    B->>S: + 30
    S-->>B: 120 (right: 60)
```

I tried it. Each of the two questions used 60 tokens. This is what the log said:

| | Asha | Ben |
|---|---|---|
| One after the other | 60 | 60 |
| At the same time | **90** | **120** |

In your own test everything is right, because you are alone. In production the numbers are wrong, and nobody notices. It can even happen with one user: if the model wants two tools at once, `wrap_tool_call` runs for both at the same time.

So where do numbers of one run belong? **Into the state, because each run has its own.** A middleware can add a field of its own to it:

```python
from typing_extensions import NotRequired
from langchain.agents import AgentState

class TokenState(AgentState):
    tokens: NotRequired[int]

class CountTokens(AgentMiddleware):
    state_schema = TokenState

    def before_agent(self, state, runtime):
        return {"tokens": 0}

    def after_model(self, state, runtime):
        last = state["messages"][-1]
        usage = last.usage_metadata or {}
        new = usage.get("total_tokens", 0)
        old = state["tokens"]
        return {"tokens": old + new}
```

- **`TokenState`** is the old state plus one field. `NotRequired` means that it may be missing at the start
- **`state_schema`** tells the agent about this field
- **`return {"tokens": ...}`** writes the new number into the state, in place of the old one. Change the state only like this. If you write directly into an old message, `last.content = "..."`, the chat changes, too, but nobody sees in the code that this was meant
- **`before_agent`** sets it to 0 for each question. You need that as soon as you save the chat (Chapter 6), because then the field is saved, too
- **`runtime`** is always handed over, even if you don't need it. It contains the context from 4.7

After the run you find it in the result:

```python
agent = create_agent(
    model=model,
    tools=[my_days],
    middleware=[CountTokens()],
)
result = agent.invoke({"messages": [
    HumanMessage("How many days?")
]})
print(result["tokens"])
```

```output
60
```

With two questions at the same time, it was 60 for each. What is fixed, such as `slow`, may stay in `self`. Only what changes during a run must not. (A `wrap` hook can write into the state as well, but in another way. That comes in 6.5.)

**The limit.** Middleware of your own is code that runs in each round. If it raises an error, the whole run stops, as with a tool. So keep it small, one task for each part, and first look whether LangChain already has it (9.10).

## 5.4 How can middleware change or stop the run?

> [!IMPORTANT]
> **🎤 "How can you stop an agent before it calls the model?"**
>
> - I check in `before_agent`, before the first model call.
> - If the question isn't allowed, I return my own answer and a jump to the end.
> - I must allow this jump in the decorator, with `can_jump_to`. Otherwise LangChain ignores it without an error.
> - If I want to stop only one tool, I use `wrap_tool_call` and return my own tool message.
> - Only hiding the tool from the model isn't enough, because it can still ask for it.

**The problem.** Errors and logs are done. But tonight the leave system is being repaired, and nobody may book. And somebody pastes a whole contract into the chat, which costs a lot of money. How do you step in? **There are four ways: change the request, skip a call, end the run, or replace a message.**

**An everyday example.** A boss has an assistant who opens the mail.

- To one letter they attach a note, and then it goes to the boss: that is *changing*.
- Another one they answer themselves, and the boss never sees it: that is *skipping*.
- On the last day before the holidays they write "We are closed" and go home: that is *ending*.
- And if the boss has written something wrong, they correct the letter before it goes out: that is *replacing*.

**Now the technical part.** We take one after the other.

### 1. Change the request

During the repair, the model shouldn't see the tool `book_leave` at all. So you take it out of the list before each call:

```python
CLOSED = {"book_leave"}

@wrap_model_call
def hide_closed(request, handler):
    tools = [
        t for t in request.tools
        if t.name not in CLOSED
    ]
    return handler(
        request.override(tools=tools)
    )
```

(`book_leave` is the tool from Chapter 4. In real life, `CLOSED` comes from a setting that you can change while the app runs.)

The part in square brackets builds a new list: all tools whose name isn't in `CLOSED`.

- `request.override(...)` makes a **copy** of the request with other values, and you give this copy to the handler. I looked at what was sent: only `leave_days`.
- In the same way you can change the model, the system message or the messages for this one call. The saved chat stays as it was.
- Chapter 7 uses that for the prompt and for 60 tools.

Is the booking really closed now? **No. Hidden isn't locked.** I let the practice model ask for `book_leave` anyway, as if it remembered the tool from earlier in the chat. The tool ran, and the day was booked. LangChain only took the name out of the list, and the function is still there.

### 2. Skip a call

The lock belongs in front of the tool. You don't call the handler. You return the answer yourself:

```python
from langchain.agents.middleware import (
    wrap_tool_call,
)
from langchain.messages import ToolMessage

@wrap_tool_call
def lock_closed(request, handler):
    call = request.tool_call
    if call["name"] in CLOSED:
        return ToolMessage(
            "Not booked: booking is "
            "closed today. Tell the "
            "user.",
            tool_call_id=call["id"],
            name=call["name"],
        )
    return handler(request)
```

Now both parts go into the list:

```python
agent = create_agent(
    model=model,
    tools=[leave_days, book_leave],
    middleware=[
        hide_closed, lock_closed
    ],
)
```

Again the practice model asks for the hidden tool, and now the lock answers:

```output
human: Take Friday off for me.
model wants: book_leave
             {'day': '2027-03-05'}
tool: Not booked: booking is closed
      today. Tell the user.
ai: Booking is closed today.
```

The tool never ran:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant M as Model
    participant W as lock_closed
    participant T as book_leave
    M->>W: book Friday
    Note over W: closed today
    W-->>M: Not booked
    Note over T: never called
```

**For a web app,** both functions need their async version, as in 5.3. Only two lines change: `async def lock_closed(request, handler):` and at the end `return await handler(request)`.

Remember `tool_call_id`. Each request needs its result, with the same `id` (4.1). This is also the place for a cache (return an old result) or for a check by a person (9.6).

My advice: use both together. Hiding avoids useless attempts, and the lock is the protection. But if the leave system is really down for repair, the best lock is in the system itself, because other programs book there, too.

### 3. End the run

The third case is the pasted contract. It shouldn't reach the model at all. So you check once, at the start:

```python
from langchain.agents.middleware import (
    before_agent,
)
from langchain.messages import (
    AIMessage, HumanMessage,
)

@before_agent(can_jump_to=["end"])
def too_long(state, runtime):
    last = state["messages"][-1]
    if len(last.text) <= 5000:
        return None
    return {
        "messages": [
            HumanMessage(
                "(The text was too long.)",
                id=last.id,
            ),
            AIMessage(
                "Your text is too long. "
                "Please send only the "
                "question."
            ),
        ],
        "jump_to": "end",
    }
```

- **`return None`** means: everything is fine, go on
- **The `AIMessage`** is the answer that the user will see. You write it, not the model
- **`jump_to: "end"`** jumps to the end. Hooks with `after_agent` still run
- **`can_jump_to=["end"]`** allows this jump. In a class you write `@hook_config(can_jump_to=["end"])` above the method, and you import `hook_config` from the same place
- **The `HumanMessage` with `id=last.id`** takes the place of the long text. Why? Without it, the contract stays in the saved chat. In my test the next short question passed the check, and the model got the 9,000 characters after all

With a long text, the agent sent no request and returned:

```output
human: (The text was too long.)
ai: Your text is too long. Please send
    only the question.
```

Besides `"end"` there are two other targets, `"model"` and `"tools"`. You rarely need them. LangChain's ready-made limits for the number of calls end a run in a similar way (8.3).

### 4. Replace a message

The model has already answered, and the answer is bad. Then you replace it in `after_model`, with the same trick: **a message with the same `id` takes the place of the old one.**

```python
from langchain.agents.middleware import (
    after_model,
)

@after_model
def check(state, runtime):
    last = state["messages"][-1]
    if last.tool_calls:
        return None
    if "salary" not in last.text:
        return None
    return {"messages": [AIMessage(
        "Please ask HR about that.",
        id=last.id,
    )]}
```

- **Without the `id`,** the bad answer stays in the chat, and yours stands below it
- **`if last.tool_calls`** lets messages through that want a tool. If you replace such a message, its request disappears, and the run ends
- **It doesn't protect data from the provider.** The model has already seen everything. What the provider must not get, you take out *before* the call, or you don't load it at all (9.5)
- **A single word is a poor check.** Chapter 9 shows better ones. Here only the `id` matters
- **If your page shows the answer word by word,** the user has already read the bad text before your check runs (10.1)

### Mistakes that nobody reports

Most mistakes in middleware give you an error at once. **These don't. Everything seems to work, but your code does nothing, or something wrong.** I tried each one with LangChain 1.7.1:

| You did | What happens |
|---|---|
| `jump_to` without `can_jump_to` in `before_agent` or `before_model` | Your message is added, and then the model is called anyway |
| `request.override(...)` without passing on the result | The old request is sent |
| `before_model` returns a shorter list of messages | The chat stays as long as before |
| A number of one run in `self` (5.3) | Wrong as soon as two users ask at once |
| A typing mistake in a method name of a class, `before_modell` | It never runs |
| Retry outside, error handling inside (5.2) | It is never tried again |
| `[CountTokens(), check]` | The count is 0 |
| `except Exception` in your own `wrap_tool_call` | The pause for a person's approval is lost, too (9.6) |

**The order matters for stations, too.** That explains the row with the count 0. After the model, the list runs backwards. So `check` comes first and replaces the message, and the new message has no token numbers. With `[check, CountTokens()]` the count was right.

`too_long` belongs *behind* the count. A jump to the end skips every `before_agent` that comes later in the list. So with `[too_long, CountTokens()]`, the counter wasn't set to 0, and a blocked question showed the number of the question before. All three together worked as `[check, CountTokens(), too_long]`.

**The last row** happens because LangGraph uses an exception to pause a run. If you catch everything, you catch the pause. So catch only errors that you know, or take `ToolErrorMiddleware`, which lets the pause through.

The row with the shorter list surprises most people. Why doesn't a shorter list shorten the chat? **Because the returned messages are added, and not exchanged.** Those with a known `id` replace the old ones, and the rest goes to the end. So nothing disappears. How you really shorten a chat comes in 6.4.

**How do you protect yourself?** Write one small test for each part, and look at the effect, not at the code: was the model called, did the tool run, how often? 12.2 shows how that works without a real model.

**How the example fits.** The note on the letter is `override`. The letter that the assistant answers is the tool call without `handler`. "We are closed" is `jump_to`, and the corrected letter is the message with the same `id`. And the boss can still know a phone number that isn't on the list any more: that is the hidden tool.

**The limit.** Middleware is strong, and so it is easy to hide too much in it. If a colleague can't find out why the agent doesn't answer, look at the list `middleware` first. A rule of the business belongs in the tool. A fixed order of steps belongs in a graph (Chapter 11).

## What to remember

- Middleware is your own code at fixed places of the loop. You give a list to `create_agent`, and the tools stay as they are
- If a tool raises an error, the run stops. `ToolErrorMiddleware` turns the errors that you name into a text for the model. Name only outages. Let the rest stop the run, and catch it in your app
- Six places: `before_agent`, `before_model`, `wrap_model_call`, `after_model`, `wrap_tool_call`, `after_agent`
- "before" and "after" are stations: they look at the state, add or replace a message, or end the run. "wrap" holds one single call: it can change, repeat, measure or skip it
- Order: "before" forwards, "after" backwards, "wrap" from outside to inside. The last step stands first in the list: error text, then retry. Give the retry a `retry_on`
- One hook: a function with a decorator. Several hooks or settings: a class. For `ainvoke`, a `wrap` hook needs its async version
- Never store numbers of a run in `self`. All users share the object. Use the state
- Change with `request.override`, skip by not calling the handler, end with `jump_to` **and** `can_jump_to`, replace with the same `id`
- A hidden tool can still run. Lock it in `wrap_tool_call`, and check rights in the tool

## Check yourself

<details>
<summary>1. What is the difference between before_model and wrap_model_call?</summary>

`before_model` is a station: it runs before each model call and sees the state. It can add or replace a message, or end the whole run. `wrap_model_call` holds this one call: it gets the request and a handler, and it decides whether, how often and with which request the model is called. To measure the time, you need `wrap_model_call`.

</details>

<details>
<summary>2. Your tool fails sometimes. You added a retry part, but it is never tried again. What do you check first?</summary>

The order in the list. If the part for error texts stands after the retry, it is inside. It turns the error into a normal result, and the retry sees no error. Put the error part first. Also check `tools` and `retry_on` of the retry.

</details>

<details>
<summary>3. You return jump_to with the value end, and the model still answers. Why?</summary>

The jump isn't allowed. The decorator needs `can_jump_to=["end"]`. Without it, LangChain ignores the jump and reports nothing.

</details>

<details>
<summary>4. The token count per question is right in your test and too high in production. What is the likely reason?</summary>

The count is stored in `self`. There is one object for all users, so questions at the same time write into the same number. Put it into the state with a field of your own.

</details>

<details>
<summary>5. A colleague takes a dangerous tool out of the list with request.override. Is the tool safe now?</summary>

No. The model doesn't see it any more, but if it asks for it anyway, the tool runs. Stop the call in `wrap_tool_call`, and check the rights in the tool itself (9.8). If the agent never needs the tool, don't give it to `create_agent` at all.

</details>

<details>
<summary>6. Should "nobody may book more days than they have" be a middleware?</summary>

No. It is a rule of the business and belongs in the tool, or better in the leave system. Then it also holds when another program books. Middleware is for things around the loop: errors, logs, limits, approvals.

</details>

## How this chapter was checked

**Run on 1 January 2027** with LangChain 1.7.1, `langchain-core` 1.9.8, LangGraph 1.3.6, `langchain-openai` 1.8.11 and Python 3.13. A small practice server on my own computer played OpenAI. **No request went to a real provider.** Prepared were the answers of the model, their time and the number of tokens. For the error in 5.1 I used an address on my own computer where nobody answers. Real were:

- all code of this chapter, and that the run stops without the middleware
- that wrong inputs don't reach `on_error`, and that an unknown error still stops the run
- that by default a retry also repeats a mistake in the code, and with `retry_on` only the outages (tested with a mistake in the code, no connection, 401, 404, 429 and 500)
- the order with two parts, the two orders of error and retry, and that `after_agent` doesn't run after an error
- the error with `ainvoke` and the table about it, the wrong numbers with two questions at the same time, and the right ones with the state
- the hidden tool that ran anyway, the jump with and without `can_jump_to`, the long text that came back with the next question, the orders of `check`, `CountTokens` and `too_long`, and each line in the table of mistakes

Long outputs are broken into lines here.

**Read in the official sources:** the six hooks and their order, the two styles, when to take a function and when a class, the targets for a jump, `override`, and that errors which you don't handle go on.

**My own advice, not an official rule:** which errors count as an outage, the careful text for tools that aren't named, the table "`try` in the tool, or middleware?", saying the order in simple sentences, hiding and locking together, and no messages in the log.

**This gets old quickly:** new ready-made parts appear often. `ToolErrorMiddleware` needs at least LangChain 1.3.14.

## Sources

- LangChain: [Middleware, overview](https://docs.langchain.com/oss/python/langchain/middleware/overview) · [Custom middleware](https://docs.langchain.com/oss/python/langchain/middleware/custom) · [Ready-made middleware](https://docs.langchain.com/oss/python/langchain/middleware/built-in) · [Agents](https://docs.langchain.com/oss/python/langchain/agents) · [Moving to v1](https://docs.langchain.com/oss/python/migrate/langchain-v1)
