# Chapter 8: How do I keep it running? (retries, limits, caching)

*On your computer, the agent works. Then real life begins: the provider is down for ten minutes, the server restarts in the middle of a booking, and one question makes the agent run in circles until somebody sees the bill. This chapter shows what helps: trying again only where it helps, a second model, limits, bookings that can't happen twice, and a smaller bill.*

*Short on time? Read the seven 🎤 answers, the first table in 8.1, the table of keys in 8.4, and "What to remember".*

> [!NOTE]
> You need the errors from 2.6, middleware from Chapter 5, and the checkpointer from Chapter 6. The answers and the failures of the model come from a small practice server on my computer, as before. `Context`, `ToolRuntime` and `my_leave_days` come from 4.7, `chat("chat-1")` from 6.2, and `reason` and `NO_CREDIT` (the codes for "no money left") from 2.6. `find_cover` is a tool that looks for a colleague who can stand in. Also known: `create_agent`, `HumanMessage` and `@tool`.

## 8.1 What do I try again, and what not?

> [!IMPORTANT]
> **🎤 "How do you design retries for an agent?"**
>
> First I ask who can fix the error.
>
> - If time fixes it, such as an overloaded server, I try again with exponential backoff and jitter, so with growing, slightly random pauses.
> - If the model can fix it, for example a wrong input, I give it the error as text.
> - If only a person can fix it, I ask the user or raise an alarm.
> - And only one layer retries. Three attempts inside three attempts are already nine requests.

**The problem.** The model provider is overloaded for two minutes. Your agent tries again, LangChain tries again, and the program that started the agent tries again, too. Does more trying help more? **No. Each layer multiplies the requests, and the server is already too busy.** So you decide two things: which errors are worth another try, and which *one* place does it.

**An everyday example.** The lift doesn't come. Pressing the button again is fine if the lift was only busy. If the power is off, a hundred presses don't help, and you need the caretaker. And if ten people press ten buttons, it doesn't come faster.

**Now the technical part.** For each error, ask: who can fix it?

| Who can fix it? | Example | What do you do? |
|---|---|---|
| **Time** | 429, 500, timeout | Try again, with pauses |
| **The model** | "Friday" instead of a date, no days left | Give it the error as text (4.5, 5.1) |
| **The user** | Which Friday? | Ask |
| **You** | Wrong key, no credit, a mistake in the code | Stop and raise an alarm. With no credit, you can also switch (8.2) |

LangGraph's page on errors sorts them in nearly the same way. Only the first row is a case for repeating.

### Who repeats in an agent?

**Up to three places, and you should use only one of them for the same call.**

1. **LangChain's model object.** It has `max_retries=2` for OpenAI and Anthropic. So it tries up to three times (2.6)
2. **A middleware.** `ModelRetryMiddleware` repeats the model call, `ToolRetryMiddleware` the tool (5.2)
3. **The program around it.** For example a job queue: a list of tasks for the background, where a failed task is started again

I put the first two together and let the practice server always answer with 500:

| What repeats? | Requests | Time |
|---|---|---|
| Only the model object | 3 | 1.4 s |
| Model object + middleware | 9 | About 7 s |

Add a job queue with three attempts, and one question sends 27 requests. OpenAI says the same in its rules for an overloaded model: use *one* loop for repeats, with a limit for attempts and for time. If your app does it, switch off the repeats in the library.

Which place is the best for the model? **Normally the model object, because it listens to the provider.** If the answer says how long to wait (`Retry-After`), it waits that long (at OpenAI up to 120 seconds, see 2.6). `ModelRetryMiddleware` doesn't read this field. It only makes its own pauses.

When do you need the middleware then? **When you want your own rule.** An example is the trap from 2.6: no credit is also a 429, and repeating doesn't bring money. Then switch off the repeats in the model, and write down what is worth another try:

```python
from langchain.agents.middleware import (
    ModelRetryMiddleware,
)
from langchain.chat_models import (
    init_chat_model,
)
from langchain_core.exceptions import (
    ModelError,
)

model = init_chat_model(
    "openai:gpt-6.1-sol",
    timeout=20,
    max_retries=0,
)

def worth_it(e):
    return (
        isinstance(e, ModelError)
        and e.is_retryable
        and reason(e) not in NO_CREDIT
    )

retry = ModelRetryMiddleware(
    max_retries=2,
    retry_on=worth_it,
    on_failure="error",
)
agent = create_agent(
    model=model,
    tools=[my_leave_days],
    context_schema=Context,
    middleware=[retry],
)
```

- **`max_retries=0`** in the model: now only the middleware repeats
- **`worth_it`** asks three questions: is it an error of the model provider, does LangChain think that a repeat makes sense, and is there still credit?
- **The pauses** are about 1 and then 2 seconds. Growing pauses are called **exponential backoff** (2.6). Each one is a bit longer or shorter by chance, and this chance is called **jitter**. Without it, a hundred waiting users would all come back in the same moment

I tried it with two kinds of 429. With "too many requests", there were three attempts. With "no credit", there was one.

### Why `on_failure="error"`?

**Because the normal setting turns the error into an answer of the model.** Without this line, the run ends without an error, and this is the last message:

```output
ai: Model call failed after 3 attempts
    with OpenAIAPIError: Error code:
    500 - x
```

Your user reads that. And it stays in the saved chat, where the model takes it for its own words. So let the error through, catch it in your app, and show a friendly sentence there.

### How long can all this take?

**With these settings, more than 60 seconds for a single model call:** three attempts with `timeout=20`, plus the pauses.

- An agent with five model calls can wait over five minutes.
- So for a chat, take few repeats and a `timeout` that is not too long.
- But measure first how long a normal answer takes. A model that thinks for 25 seconds would always be cut off at 20, and repeated for nothing.
- For a night job, allow more repeats and a longer `timeout`.

### And if we get a 429 all day?

**Then you send too much yourself, and repeating doesn't help.** The limit counts for all your users together. So let only a certain number of runs work at the same time, and let the others wait in a queue. Write a friendly "one moment, please". And ask the provider for a higher limit.

### And tools?

**Ask the same question: who can fix it?** For repeating, there is `ToolRetryMiddleware` with its own `retry_on` (5.2). You can use it for tools that only **read**. Put a tool that books or sends into this list only if a second call does no harm. How you reach that is the topic of 8.4.

### How do I test this, when the provider works?

**With a broken provider of your own.** It is a small server on your computer that always answers with an error, and it counts:

```python
from http.server import (
    BaseHTTPRequestHandler, HTTPServer,
)
from threading import Thread

seen = []

class Broken(BaseHTTPRequestHandler):
    def do_POST(self):
        seen.append(self.path)
        size = self.headers[
            "Content-Length"
        ]
        self.rfile.read(int(size))
        self.send_response(500)
        self.end_headers()

server = HTTPServer(
    ("127.0.0.1", 9000), Broken
)
Thread(
    target=server.serve_forever,
    daemon=True,
).start()
test_model = init_chat_model(
    "openai:gpt-6.1-sol",
    base_url="http://127.0.0.1:9000/v1",
)
```

`base_url` sends the requests to your own server instead of to OpenAI. Now ask the agent a question with `test_model` and look at `len(seen)`. With the normal settings, I got 3. All numbers of this chapter come from such a server, only a larger one. In the same way you can test the limits of 8.3: let it ask for the same tool each time.

**The limit.** Repeating helps with short problems. If the provider is down for an hour, you need a second model.

## 8.2 The provider is down. What now?

> [!IMPORTANT]
> **🎤 "Your model provider has an outage. How does your agent survive it?"**
>
> With a second model, if possible from another provider.
>
> - LangChain has a ready middleware for that, the `ModelFallbackMiddleware`.
> - I switch only for errors that are the provider's problem. A wrong key should still stop the agent, or nobody notices it.
> - After some errors, a circuit breaker skips the broken provider for a minute, so that nobody waits for it.
> - And I test the second model before I need it, because it can behave differently with the same prompt.
> - I also check that we may send our data there.

**The problem.** On Tuesday at ten, OpenAI answers only with errors. Your repeats don't help, because it has been like that for half an hour. Does your agent have to stand still, too? **No. A second model can take over, but you must prepare it on a quiet day.**

**An everyday example.** A hospital has a generator in case the power fails. It must fit the same plugs, and somebody tests it each month. Nobody should buy the generator when the lights are already out.

**Now the technical part.** You put the second model into the list as a middleware:

```python
from langchain.agents.middleware import (
    ModelFallbackMiddleware,
)

def provider_problem(e):
    return (
        isinstance(e, ModelError)
        and e.is_retryable
    )

backup = ModelFallbackMiddleware(
    "anthropic:claude-sonnet-5-6",
    fallback_on=provider_problem,
)
agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[my_leave_days],
    context_schema=Context,
    middleware=[backup],
)
```

You can name several models, and they are tried in this order. (`fallback_on` needs LangChain 1.6 or newer.) I let OpenAI fail with a 503 (the server is overloaded). Then this happens:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant A as Agent
    participant O as OpenAI
    participant C as Claude
    A->>O: question
    O-->>A: 503, three times
    A->>C: same question
    C-->>A: answer
```

The user notices only a short delay. And which model answered? **The message tells you:**

```python
last = result["messages"][-1]
info = last.response_metadata
print(info["model_name"])
```

```output
claude-sonnet-5-6
```

Write this into your log, and raise an alarm when it happens. That means a message that reaches a person, for example in the chat of your team. (In the code of this chapter, a `print` stands for it.) A second model that works silently for three weeks is an expensive surprise.

### When should it switch?

**Only when the provider has the problem, and not when you have it.** That is the reason for `fallback_on`. Without it, each error makes it switch:

| Error | Without `fallback_on` | With `provider_problem` |
|---|---|---|
| 429, 500, 503, timeout | Second model | Second model |
| 401, wrong key | Second model | Error |
| 400, wrong request | Second model | Error |

With a wrong key, the left column looks better. But your key has expired, nobody notices it, and the whole traffic runs over the second model.

What about "no credit", which is also a 429? Here the switch is a good idea, because the other provider has its own account. But raise the alarm.

### Why does each step take so long in an outage?

**Because the agent starts with the broken model in each step again.** It remembers nothing. In my test, each model call first lost 1.2 to 1.5 seconds with three failed attempts. If the provider doesn't answer at all, it is the whole `timeout`, three times (8.1).

The first help: give the first model only `max_retries=0` or `1`, when there is a second one. The second help is a small memory: **if a provider was just down, don't ask it for a minute.** This is called a **circuit breaker**, like the fuse at home that switches off the power. Here is a simple one:

```python
import time
from langchain.agents.middleware import (
    wrap_model_call,
)

first = init_chat_model(
    "openai:gpt-6.1-sol",
    timeout=20,
    max_retries=0,
)
second = init_chat_model(
    "anthropic:claude-sonnet-5-6"
)
DOWN = {"until": 0}

@wrap_model_call
def with_breaker(request, handler):
    if time.time() >= DOWN["until"]:
        try:
            return handler(request)
        except ModelError as e:
            if not e.is_retryable:
                raise
            print("ALARM: second model")
            DOWN["until"] = (
                time.time() + 60
            )
    return handler(
        request.override(model=second)
    )

agent = create_agent(
    model=first,
    tools=[my_leave_days],
    context_schema=Context,
    middleware=[with_breaker],
)
```

1. Before the time in `DOWN["until"]`, nobody asks the first model. 0 means: no pause. (It is a dictionary because a function can change what is *in* it. For a plain number outside the function, you would need `global`.)
2. If there is no pause, the first model is asked. If it answers, everything is as always. If your own request is the problem, `raise` passes the error on
3. If it has a problem that time can fix, we skip this model for one minute
4. In the pause, and right after the error, the second model answers

I asked this agent two questions in a row, while the first model was down. The first question cost one failed attempt. The second one went directly to the second model. When the minute was over, the first model was asked again. This part replaces the `ModelFallbackMiddleware`, you don't need both.

It is simple on purpose: a single failed call is enough to switch for a minute. At work, people usually switch only after several errors in a short time. And `DOWN` lives in one running program. If you run four copies of your server, each one learns it alone. Usually that is fine. If not, keep the time in a place that all four can read, such as Redis.

(For `ainvoke`, a middleware of your own needs its async version, see 5.3. That also counts for `last_answer` in 8.3.)

### And if I want to repeat *and* switch?

**Our first example already does both.** The model object tries three times (8.1), and then `backup` switches. You need more only if you want your own rule for repeating. Then both middlewares come into the list, and no model repeats by itself:

```python
backup = ModelFallbackMiddleware(
    init_chat_model(
        "anthropic:claude-sonnet-5-6",
        max_retries=0,
    ),
    fallback_on=provider_problem,
)
agent = create_agent(
    model=first,
    tools=[my_leave_days],
    context_schema=Context,
    middleware=[backup, retry],
)
```

`first` has `max_retries=0`, too. Otherwise you are back at nine requests. And the order is important. First in the list means outside (5.2). So `retry` tries the first model three times, and only then `backup` switches. I tried both orders:

| Order | What was asked |
|---|---|
| `[backup, retry]` | First, first, first, second |
| `[retry, backup]` | First, second |

And here `on_failure="error"` from 8.1 is important once more. Without it, the retry turns the error into an answer. Then `backup` sees no error at all, and never switches. In my test, the user got the sentence "Model call failed after 3 attempts".

### What can break with the second model?

- **The prompt.** It was written and tested with the first model. Run your test questions with the second one, too (Chapter 12)
- **Tools of the provider,** such as OpenAI's own web search. The other provider doesn't know them. Your own tools work with both
- **The length.** If the second model has a smaller context window, long chats don't fit
- **The limits.** All your requests suddenly go to an account that you hardly used before. Look up how much it allows
- **The data.** May you send the data of your employees to this provider? Clear that up with your data protection people before the outage
- **The price for the chat so far.** The discount of 8.7 belongs to one model. The second one reads everything at the full price

And the chat itself? LangChain translates the messages and tool calls. Only the thoughts of one model aren't understood by the other. In my test, LangChain left them out when I changed from Claude to OpenAI, and the other way round.

Must it be another provider? **Not always.** If only one model is overloaded, a second model of the same provider is enough, and nearly nothing changes. If the whole provider is down, or your key is blocked, you need another one.

**The limit.** A second model helps against outages. It doesn't help when your own tool or database is down.

## 8.3 The agent runs in circles. How do I stop it?

> [!IMPORTANT]
> **🎤 "How do you stop an agent that never finishes?"**
>
> With limits in several layers.
>
> - I limit the model calls per question, and the calls of single expensive tools. I also limit the time.
> - Before the hard limit, I have a soft one: then the model gets no more tools and has to answer with what it knows. So the user gets a useful answer, and not an error.
> - And afterwards I look at the trace, because running in circles is usually a sign of a bad tool or a missing piece of information.

**The problem.** Asha asks for a colleague who can stand in for her in March. The tool finds nobody. So the model searches again, with other words. And again.

Who says stop? **Nobody, unless you set a limit: the built-in brake, `recursion_limit`, comes only after about 5,000 model calls (4.3).** You can set it lower, but then the run ends with an error, and the user gets nothing.

While I was writing this chapter, one of my own test agents ran like that, until I stopped it by hand two minutes later.

**An everyday example.** You ask somebody to find a certain book in the library. Without a word about time, they may still be there in the evening. Say: "Look for half an hour, then come back and tell me what you found, also if it is nothing." That is a limit with a useful end.

**Now the technical part.** There are two ready limits, and one that you write yourself.

### 1. A limit for model calls

```python
from langchain.agents.middleware import (
    ModelCallLimitMiddleware,
)

brake = ModelCallLimitMiddleware(
    run_limit=10
)
```

`run_limit` counts for one question. `thread_limit` counts for the whole chat and needs a checkpointer. Be careful with it: when it is reached, the chat is dead. In my test, each further question ended at once.

How does it end? **Normally and without an error, but with a sentence that no user understands.** I set `run_limit=3`:

```output
ai: Model call limits exceeded: run
    limit (3/3)
```

With `exit_behavior="error"` you get a `ModelCallLimitExceededError` instead, and can show your own text.

### 2. A limit for a tool

```python
from langchain.agents.middleware import (
    ToolCallLimitMiddleware,
)

few_searches = ToolCallLimitMiddleware(
    tool_name="find_cover",
    run_limit=3,
)
```

This is for tools that are slow or cost money. From the fourth call on, the tool doesn't run, and the model gets this as the result:

```output
tool: Tool call limit exceeded. Do not
      call 'find_cover' again.
```

Does that stop the agent? **No, it only stops the tool.** My practice model didn't listen and asked for the tool again and again, and each time was one more model call. So this limit never stands alone. You need the limit for model calls, too.

### 3. A useful last answer

Both limits end hard. Much better for the user: **shortly before the end, the model must answer with what it has.** So before each model call, a middleware asks: was this enough?

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    Q["Question"] --> E{"Enough?"}
    E -->|no| M["Model<br/>with tools"]
    M --> T["Tool"]
    T --> E
    E -->|yes| L["Model<br/>without tools"]
    L --> A["Useful<br/>last answer"]
```

I found no ready part for this, so you write a small one. First the question "enough?":

```python
from typing import NotRequired
from langchain.agents.middleware import (
    AgentState, before_agent,
)

class Run(AgentState):
    started: NotRequired[float]

@before_agent(state_schema=Run)
def start_clock(state, runtime):
    return {"started": time.time()}

def rounds(messages):
    count = 0
    for m in reversed(messages):
        if m.type == "human":
            break
        if m.type == "ai":
            count += 1
    return count

def enough(request):
    started = request.state["started"]
    return (
        rounds(request.messages) >= 5
        or time.time() - started > 60
    )
```

- **`start_clock`** writes the time of the start into the state, once for each question. `Run` adds the field for it (6.5), and `NotRequired` means: the field may be missing at the beginning
- **`rounds`** goes backwards through the messages until it finds the question, and counts the answers of the model on the way
- **`enough`** is your rule: five model calls or 60 seconds. Here you can add more, for example money (8.6)

And now the part that uses it:

```python
NOTE = (
    "Stop. You can't use tools any "
    "more. Answer now with what you "
    "know, and say what is missing."
)

@wrap_model_call
def last_answer(request, handler):
    if not enough(request):
        return handler(request)
    return handler(request.override(
        tool_choice="none",
        messages=[
            *request.messages,
            HumanMessage(NOTE),
        ],
    ))
```

With `tool_choice="none"`, the model can't ask for a tool in this call. The note is added only to this one request and isn't saved in the chat (5.4).

Here both parts are together. The hard limit comes a little after the soft one:

```python
agent = create_agent(
    model=model,
    tools=[find_cover],
    middleware=[
        start_clock,
        last_answer,
        ModelCallLimitMiddleware(
            run_limit=8
        ),
    ],
)
```

My practice model would search forever. (`few_searches` belongs into the same list if the tool is expensive.) After five searches, the sixth call came without tools, and this was the end:

```output
ai: I found nobody who is free in
    March. I searched five times. I
    could not see the team in Berlin.
```

(The text is prepared. What the middleware sent is real.)

> [!WARNING]
> With `langchain-anthropic` 1.9.3, the word `"none"` is misunderstood: it was sent as "use the tool with the name none". There you need `tool_choice={"type": "none"}`. I looked at what was sent in both cases. This also matters if Claude is your second model from 8.2. Then put `last_answer` *behind* `backup` in the list, and choose the right form with `isinstance(request.model, ChatAnthropic)`.

### And a tool that hangs?

**It needs its own `timeout` (4.3), and so does the model (2.4).** `enough` is only asked between two steps. If a tool waits for ten minutes, your 60 seconds don't help. Also a model call that starts at second 59 still gets its whole time. So the longest wait for a question is 60 seconds *plus* one step with all its repeats.

### Why does it run in circles at all?

**Mostly because nothing new comes back.** The model asks, gets "nothing found", and tries once more.

- So say in the result of the tool what it can do now: "Nobody is free in March. Searching again gives the same result. Tell the user."
- Also typical: two tools where A says "use B" and B says "use A", or a question that no tool can answer.
- You find it in the trace (4.4): the same tool with nearly the same inputs, several times.

**The limit.** A good number for the limit depends on your task. Look at how many rounds normal questions need, and take about double.

## 8.4 Why was the request sent twice?

> [!IMPORTANT]
> **🎤 "How do you make sure that an agent doesn't book twice?"**
>
> I assume that each call can happen twice, and make the second one harmless.
>
> - Each booking gets an idempotency key. With a known key, the other system doesn't book again.
> - What matters is where the key comes from. A random one made in the tool is useless.
> - It must come from data that stays the same, for example the employee and the day, or an ID that the app gives to this message. Then a second click sends the same ID.

**The problem.** Asha's Friday was booked twice, and two days are gone. In the code, there is only one call. How can that be? **Somebody repeated it, because nobody knew whether the first try had worked.** You know this case from 4.5: the booking went through, but the answer got lost. There you saw the solution: a key. This section shows who sends twice, and where a good key comes from.

**An everyday example.** You order a taxi by phone, and the line breaks off. Was it ordered? You call again and say: "Taxi for Shah, 8 o'clock, Main Street 5." The office looks at the list and says: "I already have that." Name, time and address are the key. If you said only "a taxi, please", two would come.

**Now the technical part.** In an agent, five things can repeat a call:

- your retry, if a tool that books is on its list (8.1)
- the user, who clicks "Send" twice
- a run that continues after an error or a restart (8.5)
- a program around the agent that starts the whole job again
- **the model itself.** It reads "It isn't clear whether it worked" and simply calls the tool once more

The last one surprises many people. So the key must be the same in all these cases.

### Where does the key come from?

**From the content of the request, or from your app.** Two other ideas look good and aren't:

| Key | When is it new by mistake? |
|---|---|
| Random, made in the tool | Always ❌ |
| `runtime.tool_call_id` | The model asks again, the user clicks twice, the whole job starts again ❌ |
| From the content: who and which day | Never ✅ |
| ID of the message from your app, plus the day | Never, if the app sends the same ID again ✅ |

- **The ID of the tool call** comes from the model provider. In my test, it was the same in the retry and also after continuing with `None` (6.3). But each new answer of the model brings new IDs
- **From the content** is the simplest way if nobody can want the same thing twice. Asha can take one Friday off only once
- **An ID from your app** is needed if two equal orders can be right, such as two coffees. Your page creates it when the user writes the message, and you pass it on in the context. A second click sends the same ID. The day comes behind it, because one message can ask for two days

Put only the facts into the key that define the request. For an e-mail, that is the receiver and the reason, for example `reminder:E17:2027-03`. Never the text of the mail: the model writes it a bit differently each time.

Here is a tool with a key from the content. `send_booking` stands for the leave system, here with a small table in PostgreSQL:

```python
import psycopg
from datetime import date

def send_booking(key, me, day):
    with psycopg.connect(DB) as db:
        result = db.execute(
            "INSERT INTO booking "
            "(key, employee_id, day) "
            "VALUES (%s, %s, %s) "
            "ON CONFLICT (key) "
            "DO NOTHING",
            (key, me, day),
        )
        return result.rowcount == 1

@tool
def book_day(
    day: date,
    runtime: ToolRuntime[Context],
) -> str:
    """Book one day of annual leave."""
    me = runtime.context.employee_id
    key = f"leave:{me}:{day}"
    if send_booking(key, me, day):
        return f"Booked: {day}."
    return f"{day} was already booked."
```

- **`key`** is a `PRIMARY KEY` in the table. So the database itself guarantees that each key exists only once, also when two calls come in the same moment
- **`ON CONFLICT (key) DO NOTHING`** means: if the key is already there, do nothing. Without it, there would be an error
- **`%s`** are places for the values. psycopg fills them in safely
- **`rowcount`** says how many lines were written, 1 or 0
- **`DB`** is the address of your database, and psycopg is the package for PostgreSQL (6.3)

I let the model book the same day twice, as if it hadn't believed the first answer:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant M as Model
    participant T as Tool
    participant L as System
    M->>T: book 5 March
    T->>L: E17, 5 March
    Note over L: books
    T-->>M: Booked
    M->>T: book 5 March
    T->>L: E17, 5 March
    Note over L: knows it
    T-->>M: was booked
```

```output
tool: Booked: 2027-03-05.
tool: 2027-03-05 was already booked.
```

One line is in the table. Look at the second text: it isn't an error. For the user, everything is as it should be, and the model can say so.

Such a key is called an **idempotency key**. *Idempotent* means: doing it twice has the same effect as doing it once. And now `book_day` may also be in the list of the `ToolRetryMiddleware` from 8.1, because a second call does no harm.

### And if the other system has no keys?

**Then you have to remember it yourself.** First read its documentation: payment providers and other large services often have a field for an idempotency key. See whether they really check it, and how long they remember it. If there is none, you have two ways:

- **Look first, then book.** Ask for the bookings of this day before you write. This catches most cases. It can still go wrong if two calls look at the same moment
- **Keep your own list.** Write the key into your table *before* you send the e-mail. If the key is there, don't send. Then a mail can get lost if the server dies in between, but it never goes out twice. Decide which of the two is worse

> [!WARNING]
> "No answer" doesn't mean "not booked". It means "I don't know". So the text for the model is: "It isn't clear whether it worked. Look at the bookings first." And never "please try again".

**The limit.** A key from the content needs a rule for "cancelled".

- If Asha cancels the Friday and books it again later, the old key is still there, and your tool says "already booked".
- Don't simply delete the key: if an old repeat arrives late, it would book the day again.
- It is safer to keep the line, mark it as cancelled, and make the key for the new booking with the ID of the new message.

## 8.5 The server restarts in the middle of a run. What now?

> [!IMPORTANT]
> **🎤 "What happens to a running agent when the server dies?"**
>
> - With a checkpointer in a database, the finished steps are saved.
> - I call the agent again with the same thread ID and `None` as the input, and it goes on after the last finished step.
> - But two things don't happen by themselves. Nobody starts this second call, so I need a list of the open runs.
> - And a tool that was just running starts again from the beginning. So each tool that changes something needs a key that makes the second call harmless.

**The problem.** You put a new version online, and the server restarts. That means: the running program, the **process**, is stopped, and a new one starts with an empty memory. At this moment, 30 agents are working. Some of them started three minutes ago. Is everything lost? **Not with a database as the checkpointer (6.3). The finished steps are there. But you must start the rest yourself.**

**An everyday example.** A cook follows a recipe and ticks off each finished step. Then the fire alarm rings. Another cook can go on from the list. But one step isn't ticked off. Is the salt already in? Nobody knows, so this is the step where the second cook must be careful.

**Now the technical part.** I let a real server process die. The agent had asked for Asha's days. Then, in the next step, it asked for two tools at the same time: `find_cover` was finished, and in the middle of `book_day` the process was killed. Then I started a new process with the same database and called the agent with `None`:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant A as Agent
    participant T as Tools
    participant S as Saved
    A->>T: days left?
    T->>S: 3 days
    A->>T: cover? book
    T->>S: Ben is free
    Note over A,T: server dies
    Note over A,S: new server, None
    S-->>A: finished steps
    A->>T: only: book
    T->>S: already booked
```

What ran again? **Only the tool that wasn't finished.**

- The first model call, `my_leave_days` and also `find_cover` stayed done, because LangGraph saves the result of each finished tool, also when its neighbour is still running.
- But `book_day` started from the beginning. In my test, it had already written the booking before the process was killed.
- So the same booking was sent twice, and the key from 8.4 caught it.
- (If a *model call* is interrupted, it is also made again, and you pay for it again.)

### Who starts the second call?

**With the plain library, nobody but you.** LangGraph saves the steps, but it has no list of what is still open. (Ready-made servers for agents and job queues can do this part for you.) The plan is short: **write down each question before you start, mark it at the end, and after a restart continue everything that has no mark.**

| When? | What happens? |
|---|---|
| A question comes | `ask` → `add_run` → `work` → `finish` |
| After a restart | `continue_open` → `work` → `finish` |

This is the list, a table in your database:

```sql
CREATE TABLE runs (
  number text PRIMARY KEY,
  thread_id text,
  employee_id text,
  question text,
  status text
);
CREATE UNIQUE INDEX one_open
  ON runs (thread_id)
  WHERE status = 'open';
```

The second command is a rule for the database: **each chat can have only one open run.** You know the reason from 6.3: two runs in the same chat get in each other's way.

Two small helpers write into it:

```python
def add_run(row):
    with psycopg.connect(DB) as db:
        result = db.execute(
            "INSERT INTO runs VALUES "
            "(%s, %s, %s, %s, 'open') "
            "ON CONFLICT DO NOTHING",
            row,
        )
        return result.rowcount == 1

def mark(number, status):
    with psycopg.connect(DB) as db:
        db.execute(
            "UPDATE runs SET status = %s "
            "WHERE number = %s",
            (status, number),
        )
```

`number` is the ID that your page gave to the message (8.4). If the user clicks twice, the number is already there, and `add_run` returns `False`. The same happens if the chat still has an open run.

The agent has a checkpointer in the database, as in 6.3:

```python
agent = create_agent(
    model=model,
    tools=[
        my_leave_days, find_cover,
        book_day,
    ],
    context_schema=Context,
    middleware=[fill_gaps],
    checkpointer=checkpointer,
)
```

`fill_gaps` is the middleware from 6.3. If a run fails in the middle of a tool, a tool call without a result stays in the chat. With `fill_gaps`, the next question works anyway.

Now the most important part. This function finishes one question, wherever it stopped:

```python
def finish(number, thread_id, me, text):
    where = {
        **chat(thread_id),
        "metadata": {"number": number},
    }
    saved = agent.get_state(where)
    last = (saved.metadata or {}).get(
        "number"
    )
    if last != number:
        start = {"messages": [
            HumanMessage(text)
        ]}
    elif saved.next:
        start = None
    else:
        return
    agent.invoke(
        start, where,
        context=Context(employee_id=me),
        durability="sync",
    )
```

`metadata` is a small note that LangGraph saves with each step. We write the number of the question on it. So we can see later which question the last saved step belongs to. There are three cases:

1. **The last step belongs to another question, or nothing is saved.** Then our run never really began, and we start it
2. **It is our question, and `saved.next` names an open step** (6.2). Then we continue with `None`
3. **It is our question, and nothing is open.** Then the run was already finished, and there is nothing to do

(My first version looked for the question in the saved messages. That went wrong as soon as a long chat was summarized, because then the question was gone, and a finished run started again.)

`context=` must be passed in each time. It isn't saved (6.2). `durability="sync"` comes in a moment.

Around it, we write down how it ended:

```python
def work(number, thread_id, me, text):
    try:
        finish(
            number, thread_id, me, text
        )
    except Exception:
        mark(number, "failed")
        raise
    mark(number, "done")

def ask(number, thread_id, me, text):
    row = (number, thread_id, me, text)
    if add_run(row):
        work(*row)
```

`ask` is what your app calls for a new question. The star in `work(*row)` hands over the four values one by one. The answer is in the saved chat, as the last message, and from there your page reads it (`agent.get_state(...)`, 6.2). If `add_run` says `False`, show "I am still working on it".

Why the extra "failed"? **So that two things stay apart:** a run that ended with an error, and a run that was interrupted. After an error, the user is told at once, and the run is over. Only an interrupted run stays "open", because the process had no time to write anything. Without this difference, an old failed booking would suddenly start again at the next restart, days later.

And what do you tell the user after an error? Look first at which tools were already finished in the saved chat. "Something went wrong" is not enough if the day is booked. Better: "Your Friday is booked, but I couldn't finish the rest."

And this is for the start of your app:

```python
def continue_open():
    with psycopg.connect(DB) as db:
        rows = db.execute(
            "SELECT number, thread_id, "
            "employee_id, question "
            "FROM runs "
            "WHERE status = 'open'"
        ).fetchall()
    for row in rows:
        try:
            work(*row)
        except Exception as e:
            print("failed:", row[0], e)

Thread(target=continue_open).start()
```

- **`fetchall()`** gives all lines that were found
- **The `try`** is there so that one bad run doesn't stop all the others
- **`Thread`** lets it work in the background. Otherwise your app waits until all 30 runs are finished, before it takes the first new question

I tested all three cases of `finish`: an interrupted run, a question that was never begun, and a run that was finished but still marked as "open", also after the chat was summarized. The first two got their answer, and in the third the model wasn't even called. The user isn't waiting at the page any more. So show the answer when they open the chat again, or send a message.

For real work, this is still missing:

- **Several servers.** While the new one starts, the old one may still be working. So a server first marks a run as its own, and updates a time in that line every few seconds. Only when this time is old may another server take the run
- **The provider is down at the restart.** Then all open runs would end as "failed". Leave a run "open" if time can fix the error (8.1), try later, and give up after three attempts
- **A run that waits for a person,** for example for an approval (Chapter 9). It also comes back without an error, but it isn't "done". Give it a mark of its own, such as "waiting"
- **The clock from 8.3.** It still has the old start time when you continue. So after a long break, the model gives its last answer at once. Then count the time differently, or only count the rounds

### What is `durability="sync"`?

**"Save each step before the next one starts."** It is one of three settings:

| Setting | When does it save? | After a crash |
|---|---|---|
| `"async"` (normal) | While the next step already runs | Almost everything is there |
| `"sync"` | Before the next step starts | Each finished step is there |
| `"exit"` | Only at the end | Nothing of this run |

With `"sync"`, each step takes a tiny bit longer. For an agent that books something, that is worth it. I also tried `"exit"`: after the crash, nothing was saved, and continuing with `None` gave an `EmptyInputError`.

### Can I avoid the crash?

**A planned restart, yes.** Before the operating system stops a program, it usually sends a signal called `SIGTERM`, which means "please finish". Then your agents can finish their current step and stop cleanly, and after that your program can end. LangGraph has a switch for this:

```python
import signal
from langgraph.runtime import RunControl

control = RunControl()

def stop_soon(*_):
    control.request_drain("restart")

signal.signal(signal.SIGTERM, stop_soon)
```

- **`RunControl`** is the switch. You give it to each run, with the additional line `control=control` in the `agent.invoke` of `finish`
- **`request_drain`** turns it: "no new steps, please". (*To drain* means to let something run empty.)
- **`stop_soon`** is called by Python when the signal comes. Python passes in two values that we don't need, so `*_` takes them

A run that stops in this way raises `GraphDrained`. That is no failure. So two lines come into `work`, before `except Exception`:

```python
    except GraphDrained:
        return
```

(You import it with `from langgraph.errors import GraphDrained`.) The line in the table stays "open", and the new process goes on with it. I tried it with three runs at the same time and one `control`. All three finished their tool, stopped, and could be continued. No tool ran twice.

But the system waits only for a limited time before it kills the program. So this helps with short steps, and for the rest you still need `continue_open`.

- And know what the switch doesn't do: it stops the agents, but not your program. With your own function for `SIGTERM`, Python no longer ends by itself, so you must end it.
- A web server usually listens to `SIGTERM` itself. There you call `request_drain` in the place that it offers for shutting down, and it does the rest.

**The limit.** Continuing means: the same code goes on. If the new version has other tools or other steps, an old open run may not fit any more. Before a large change, let the open runs finish first.

## 8.6 How do I make it cheaper and faster?

> [!IMPORTANT]
> **🎤 "Your agent is too slow and too expensive. What do you do?"**
>
> - First I measure: tokens, cost and seconds for each question, and for each user.
> - Then I check that prompt caching works, because each round sends the whole chat again.
> - Next I save rounds, with better tools and tools that run at the same time. That helps most with the waiting time.
> - Then I shorten the tool results and the answers, and lower the reasoning effort for easy questions.
> - Simple questions can go to a smaller model.
> - And after each change I check whether the answers are still good.

**The problem.** The bill for December is 880 dollars. Your boss asks: for what? **You can only answer that if you have measured it for each question.** And you may be surprised: the answer that the user sees is often only a small part of it. The rest are the steps before.

**An everyday example.** The power bill is high. You can switch off the light in the hall each evening and save nothing. Or you measure once and see: it is the old fridge. Measure first, and then begin with the largest part.

**Now the technical part.** First we measure, then we save.

### What does one question cost?

**Add up all model calls of the run, each with the price of its model.** LangChain collects the tokens for you:

```python
from langchain_core.callbacks import (
    get_usage_metadata_callback,
)

with get_usage_metadata_callback() as c:
    result = agent.invoke({"messages": [
        HumanMessage("Who can stand in?")
    ]})
used = c.usage_metadata
```

`used` has one entry for each model, and it also counts models that you call inside a tool. If the run ends with an error, the tokens until then are still in `c.usage_metadata`. Save them, too. Otherwise failed runs look free.

Now the prices. They stand on the page of the provider, in dollars for a million tokens (here from 1 January 2027):

```python
PRICE = {
    "gpt-6.1-sol": {
        "in": 2.00, "out": 10.00,
    },
    "claude-sonnet-5-6": {
        "in": 2.00, "out": 10.00,
    },
}

def cost(name, use):
    if name not in PRICE:
        print("ALARM: no price for", name)
        return 0
    p = PRICE[name]
    return (
        use["input_tokens"] * p["in"]
        + use["output_tokens"] * p["out"]
    ) / 1_000_000

dollars = sum(
    cost(name, use)
    for name, use in used.items()
)
print(f"${dollars:.3f}")
```

```output
$0.060
```

So this question cost at most 6 cents. At most, because text that the provider has just seen is much cheaper. That is the topic of 8.7, and there `cost` gets the missing lines. A model without a price raises an alarm, but not an error: the user should get the answer, even if your bookkeeping has a gap.

(If you use LangSmith, it calculates the cost of each run for you.)

Save a line for each question: who, when, how many dollars, how many tokens and seconds, which model. Here the table is called `spending`. Then you can also set a limit for each user:

```python
def may_ask(me):
    with psycopg.connect(DB) as db:
        spent = db.execute(
            "SELECT coalesce("
            "sum(dollars), 0) "
            "FROM spending "
            "WHERE employee_id = %s "
            "AND day = current_date",
            (me,),
        ).fetchone()[0]
    return spent < 1
```

`coalesce(..., 0)` gives 0 when this user has no line yet, and `fetchone()[0]` is the first value of the first line. If `may_ask` says no, don't call the agent, and tell the user when they can ask again. Also look in your account at the provider, whether you can set a monthly limit there. Check whether it really stops the requests or only sends you a message.

### Where does the money go?

**In this example, mostly into new text and into the answers of the model.** For the 6 cents, the agent had looked up four things, one after the other:

| Call | Sent | Answer |
|---|---|---|
| 1 | 3,000 | 200 |
| 2 | 4,000 | 200 |
| 3 | 5,000 | 200 |
| 4 | 6,000 | 200 |
| 5 | 7,000 | 200 |
| **Together** | **25,000** | **1,000** |

The last request is only 7,000 tokens long. But together you sent 25,000, because each call sends everything from the beginning. So 18,000 tokens were only repeated. What do they cost? **Nearly nothing, if the cheap price for repeated text works. Otherwise, more than half of the bill:**

| | With the cheap price | Without |
|---|---|---|
| New text, 7,000 | $0.0175 | $0.014 |
| Repeated text, 18,000 | $0.0018 | $0.036 |
| Answers, 1,000 | $0.0100 | $0.010 |
| **One question** | **$0.029** | **$0.060** |
| **30,000 questions** | **$880** | **$1,800** |

(New text costs a bit more on the left, because the provider also writes it into its memory.)

So the first step is always: make sure that the cheap price works (8.7). That halves this bill, and no answer changes. After that, what remains is new text, which is mostly the results of your tools, and what the model writes, including its thoughts. And then there is the time. There, each round counts.

### Way 1: fewer rounds

**This is the strongest way against waiting, and it also saves some money.** If the model needs three facts that have nothing to do with each other, it can ask for all three in one answer. `create_agent` then runs the tools at the same time (4.3):

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant M as Model
    participant T as Tools
    M->>T: days? cover? holidays?
    Note over T: all three run together
    T-->>M: three results
    Note over M: answer
```

I measured both with a practice model that takes 0.3 seconds and tools that take 0.5 seconds:

| | Model calls | Time |
|---|---|---|
| One tool after the other | 4 | 2.7 s |
| All three together | 2 | 1.1 s |

Whether it asks for several tools at once is the decision of the model. You can help in three ways:

- **Build larger tools.** One tool `leave_overview` that returns the days left, the bookings and the public holidays replaces three
- **Take lists.** `days_left(employee_ids)` for the whole team, and not one call for each person
- **Say it in the prompt:** "If you need several facts, ask for them in the same step"

Tools that build on each other still need their own rounds. And be careful with tools that change something: several at once can get in each other's way (4.5, 6.5).

### Way 2: less text

You know the tools for this: shorter results (7.4), a shorter chat (6.4), fewer tool descriptions (7.3).

- Do this once at the start, or rarely. Don't change a little in each call. Otherwise you save 500 tokens and lose the cheap price for the other 6,000 (8.7).
- And with this model, a token of the answer costs five times as much as a token that you send. So ask for short answers, and let it think less where that is enough (`reasoning_effort`, 2.4). The thoughts are paid like an answer.

### Way 3: a smaller model

On 1 January 2027, `gpt-5.4-mini` costs less than half of `gpt-6.1-sol` for new text and for answers.

- Which questions can it answer? **Those with one clear step, such as "How many days do I have left?"** But don't guess. Let it answer your test questions (Chapter 12) and compare.
- Then sort with the first question of a chat, as in 3.5: simple ones go to an agent with the small model, the others to the large one.

Two warnings:

- **Don't change the model with each question.** With each change, you lose the cheap price for the chat so far (8.7). If a simple chat becomes difficult, change once to the large model and stay there
- **Count the whole question, not the single call.** A cheap model saves nothing if it needs eight rounds instead of three

### Way 4: no model at all

"How many days do I have left?" has an answer in your database. If that is a button on the page, it costs nothing, is there at once and is never wrong. OpenAI also recommends this on its page about speed: don't take a language model for everything.

### And if it is only slow?

Then show something early. The user waits more patiently when words appear, or at least a line such as "I am looking up your bookings". The time stays the same, but it feels shorter. How that works is in Chapter 10. And if nobody is waiting, for example at night, the batch service of the provider does it for half the price (2.9).

**The limit.** Each way of saving can make the answers worse. So you need test questions before you change something (Chapter 12). Otherwise you only see that it became cheaper.

## 8.7 Why do I pay for the same text again and again?

> [!IMPORTANT]
> **🎤 "What is prompt caching, and what destroys it?"**
>
> - In each call, the agent sends the same beginning: tools, system prompt and the chat so far.
> - The provider can remember this beginning for a while, and then reading it again costs only a tenth or even less.
> - It works only if the beginning is exactly the same. So a timestamp in the system prompt, a changing list of tools, or a shortened chat destroys it.
> - I check it in the usage data, where I see how many tokens came from the cache.

**The problem.** Your agent sends 6,000 tokens of rules and tools with each call, and they are always the same. Do you have to pay for them in full each time?

**No. The provider gives a large discount for a beginning that it has just seen.** This is called **prompt caching**. (A *cache* is a fast memory for things that you will need again soon.)

But one changing character at the wrong place is enough, and the discount is gone.

**An everyday example.** A teacher corrects a long essay, and the next day gets the same essay with one more page at the end. They read only the new page. But if somebody changed a word on page one, they have to read everything again, because everything after it may have changed, too.

**Now the technical part.** The provider keeps the work that the model did for the beginning of your request. If the next request begins in *exactly* the same way, it goes on from there. The answers don't change through that. Only the price and the waiting time get smaller. These are the rules of the two providers on 1 January 2027:

| | OpenAI (GPT-5.6 and newer) | Anthropic |
|---|---|---|
| How do you start it? | It works by itself | You switch it on |
| Smallest beginning | 1,024 tokens | 512 to 4,096, depending on the model |
| How long? | 30 minutes or more | 5 minutes. Each use starts them again |
| And longer? | 12 hours, writing then costs 2.5 times | 1 hour, writing then costs 2 times |
| Writing | 1.25 times the price | 1.25 times the price |
| Reading | 0.1 times, `gpt-6.1-sol` 0.05 | 0.1 times, `claude-sonnet-5-6` 0.05 |

The first call costs a bit more, because the beginning is written into the memory. Each further call is much cheaper. So you already save money from the second call on.

### What does it bring?

**In this example, the input costs 80 percent less.** Take a chat with ten model calls: 6,000 tokens of rules and tools, and 500 new tokens in each call. With the prices of `gpt-6.1-sol`, the input costs:

| | Input together |
|---|---|
| Without the discount | $0.175 |
| With the discount | $0.035 |
| The beginning changes each time | $0.219 |

Look at the last line. If the beginning is new each time, you don't pay the normal price, but **more**: each call pays for writing, and nobody ever reads.

### How do I switch it on?

**With OpenAI you do nothing. With Anthropic you put a middleware into the list:**

```python
from langchain_anthropic.middleware import (
    AnthropicPromptCachingMiddleware,
)

agent = create_agent(
    model="anthropic:claude-sonnet-5-6",
    tools=[my_leave_days],
    system_prompt=RULES,
    context_schema=Context,
    middleware=[
        AnthropicPromptCachingMiddleware()
    ],
)
```

`RULES` is your long system prompt.

- The middleware sets three marks: after the tools, after the system prompt, and at the end of the chat. Up to each mark, Anthropic keeps the beginning. I looked at the request, and all three were there.
- With another provider, the middleware does nothing and warns you.
- With `ttl="1h"`, the beginning is kept for one hour, and writing then costs double. That is good for users who take long breaks.

Does it work? **Only the numbers in the answer tell you:**

```python
last = result["messages"][-1]
use = last.usage_metadata
print(use["input_token_details"])
```

```output
{'cache_read': 6500,
 'cache_creation': 0,
 'ephemeral_5m_input_tokens': 500,
 'ephemeral_1h_input_tokens': 0}
```

(The numbers are prepared, as they would look in the second call.) 6,500 tokens were read from the memory, and 500 were written for five minutes.

- With OpenAI, the written tokens stand in `cache_creation`. (The word *ephemeral* means "for a short time", and `5m` is five minutes.)
- If `cache_read` is 0 in the second call of a chat, something at the beginning is changing, or it is too short. There is no error message for that.

With these numbers, you can now make `cost` from 8.6 exact. There are three kinds of input: `read` from the memory, `write` into it, and the rest at the normal price:

```python
PRICE = {
    "gpt-6.1-sol": {
        "in": 2.00, "read": 0.10,
        "write": 2.50, "out": 10.00,
    },
    "claude-sonnet-5-6": {
        "in": 2.00, "read": 0.10,
        "write": 2.50, "out": 10.00,
    },
}
FIVE = "ephemeral_5m_input_tokens"

def cost(name, use):
    p = PRICE[name]
    d = use.get("input_token_details", {})
    read = d.get("cache_read") or 0
    write = d.get("cache_creation") or 0
    write += d.get(FIVE) or 0
    rest = use["input_tokens"]
    rest = rest - read - write
    return (
        rest * p["in"]
        + read * p["read"]
        + write * p["write"]
        + use["output_tokens"] * p["out"]
    ) / 1_000_000
```

- **`input_tokens`** counts all three kinds together in LangChain. So you subtract two of them to get the rest
- **`or 0`** is there because a field can be missing or `None`
- **`FIVE`:** for Claude, the written tokens stand in this field. I nearly missed that

(Left out here: the alarm for a model without a price, and the other price for one hour.) For the question from 8.6, this version gives $0.029 and not $0.060.

### What destroys it?

**Each change destroys everything behind it.** The request has a fixed order:

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    T["1. Tools"] --> S["2. System prompt"]
    S --> C["3. Chat so far"]
    C --> N["4. New message"]
```

| What changes? | What gets lost? |
|---|---|
| The list of tools (7.3) | Everything |
| The model (8.2, 8.6) | Everything |
| The time with seconds in the system prompt | The system prompt and the whole chat. With OpenAI also the tools |
| The chat is shortened or summarized (6.4) | The chat from there on |
| `tool_choice`, with Claude | The whole chat |
| A new message at the end | Nothing |

Two lines need a word. Why do the tools get lost at OpenAI, although they come first? Because there, a beginning can only be kept up to the *end of a message*. Between the tools and the system prompt there is no such place. And `tool_choice` isn't in the picture, because it is a setting and not a text. But Anthropic says that the chat is not found again if you change it.

Many people get the third line wrong. They put the time at the *end* of the system prompt and think that this is enough. But behind the system prompt comes the whole chat, and that is the part that grows. So where does the time belong? **Into the new message, and there it stays:**

```python
from datetime import datetime

def with_time(text):
    now = datetime.now()
    return HumanMessage(
        f"{text}\n\n(Sent: "
        f"{now:%d %B %Y, %H:%M})"
    )
```

Each message carries its own time and is saved with it. In the next call, the old messages are still exactly the same. If the day is enough for you, it may stand in the system prompt: it changes only once a day.

And facts about the user, such as the name and the country (7.2)? In the chat of one user they don't change, so there is no problem. But Asha and Ben then have different system prompts, and can't share the expensive rules. If your rules are long and the chats are short, put these facts into the first message of the chat.

And if the model should use no tools in one call, as in 8.3? Then leave the list as it is, and forbid them with `tool_choice`. That is also what OpenAI recommends. With Claude, this one call costs you the cheap price for the chat, but the tools and the system prompt stay cheap.

### Can I also keep finished answers?

**Yes, and then you pay nothing at all. But it is easy to give the wrong answer to the wrong person.** LangChain has a ready store for single model calls (`cache=InMemoryCache()` in the model). It only helps if exactly the same request comes again. In my test, one more space at the end was already a new request. In a chat, it almost never helps, because each chat is different. It is good for tests.

More useful is a store of your own, for questions that many people ask: "Until when can I use old days?" But think about what belongs to the key. Here is the same store with three different keys:

| Key | What goes wrong? |
|---|---|
| The question | "How many days do I have?": Ben gets Asha's number |
| Question + country | The handbook changes, but users still get the old rule |
| Question + country + version of the handbook | Good for general rules |

So only keep answers that are the same for everybody with the same key, and never answers with personal data. And take care with stores that also accept *similar* questions. "Can I carry over days?" and "Can't I carry over days?" are very similar for an embedding model (7.5).

**The limit.** Only the repeated beginning gets cheaper. The answer of the model always costs the full price. And at OpenAI, the discounted tokens still count for your limit per minute. At Anthropic, normally not.

## What to remember

- Ask who can fix the error: time, the model, the user or you. Only the first is a case for repeating
- Only one layer repeats, with growing pauses (exponential backoff) and jitter. 3 attempts inside 3 attempts are 9 requests
- `on_failure="error"`, otherwise the error lands in the chat as an answer
- A second model for outages: only for problems of the provider, with an alarm, and tested before. It stands *before* the retry in the list
- Limits in layers: a soft one with a last answer, a hard one behind it, and a `timeout` in each tool
- The limit for a tool doesn't stop the agent. You always need the limit for model calls, too
- Each call can come twice. An idempotency key from the content or from your app makes the second one harmless. A random key in the tool is useless
- After a crash, finished steps stay done, and the interrupted one runs again. You start the second call yourself, from your list of open runs. A failed run is not an open run
- Measure dollars and seconds for each question and each user. First make sure that prompt caching works, then save rounds
- Prompt caching needs exactly the same beginning. The time belongs into the new message, not into the system prompt
- Keep finished answers only if they are the same for everybody with the same key

## Check yourself

<details>
<summary>1. The provider has problems, and your log shows nine requests for one question. Why?</summary>

Two places repeat. The model object tries three times, and a retry middleware around it also tries three times. Switch one of them off. Normally the model object should do it, because it follows the waiting time that the provider names.

</details>

<details>
<summary>2. You have a second model, and for three weeks nobody noticed that the key of the first one had expired. What was wrong?</summary>

The switch happened for every error, also for a 401. It should only happen for problems of the provider. And there was no alarm. Write down which model answered, and report each switch.

</details>

<details>
<summary>3. You set a limit of three calls for the search tool, and the agent still makes 40 model calls. How?</summary>

The limit only stops the tool. The model gets a message that the limit is reached, and can ask again each time. You also need a limit for the model calls. Better still: a last call without tools, in which it must answer.

</details>

<details>
<summary>4. Your tool creates a random key for each booking. A colleague says that it is useless. Is that right?</summary>

Yes. If the tool runs again, it creates a new key, and the other system sees a new booking. The key must be the same for the same wish: made from the employee and the day, or an ID that your app created before.

</details>

<details>
<summary>5. The server died while a tool was booking. You continue the run. What happens to the tool?</summary>

It runs again from the beginning, because its result wasn't saved. Maybe the first booking had already gone through. So the tool needs a key. Tools that were already finished don't run again.

</details>

<details>
<summary>6. Your system prompt ends with "It is 10:32:07". The chat is long, and none of it comes from the cache. Why?</summary>

The chat comes after the system prompt. When the seconds change, the beginning is different from there on, and the whole chat is read and written again, at a little more than the normal price. Put the time into the new message. It is saved there and doesn't change any more.

</details>

## How this chapter was checked

**Run on 1 January 2027** with LangChain 1.7.1, `langchain-core` 1.9.8, `langchain-openai` 1.8.11, `langchain-anthropic` 1.9.3, LangGraph 1.3.6, `langgraph-checkpoint-postgres` 3.3.1, PostgreSQL 16 and Python 3.13. A small practice server on my own computer played OpenAI and Anthropic, with errors when I wanted them. **No request went to a real provider.** Its answers, tool calls and token numbers were prepared. Real were:

- all code of this chapter, and what was sent each time
- the 3 and 9 requests with their times, and the broken server from 8.1
- the two kinds of 429, and the error that became an answer
- the two orders of retry and second model
- the switch to the second model with and without `fallback_on` for 429, 500, 503, 401 and 400, the pause of the circuit breaker and its end, and the thoughts that are left out
- both ready limits, a tool limit that doesn't stop the model, the last call without tools, and the wrong `"none"` with Anthropic
- that `tool_call_id` stays the same in a retry and after continuing, and the same booking twice in PostgreSQL
- the crash: a real process that was killed in the middle of `book_day`, and a second one that went on, with all three settings of `durability`. Also the code with the list of runs, in PostgreSQL and with a process that I killed: the three cases of `finish`, a summarized chat, a failed run, a second click, and the clean stop with three runs
- the times with tools one after the other and together, the three marks in the request to Claude, and the fields in which the tokens of the cache are reported

The discount itself I could not test without a real provider. The same goes for the error that a real provider gives for a tool call without a result. The prices, times and smallest lengths are from the official pages, and the table with ten calls is calculated from them.

**Read in the official sources:** who fixes which error, the rule with one loop for repeats, `Retry-After`, the meaning of `on_failure`, `fallback_on`, `run_limit`, `thread_limit` and `exit_behavior`, the key that must exist before the call, the three settings of `durability`, the clean stop, the ways to more speed, and all rules for prompt caching.

**My own advice, not an official rule:** the pause of one minute for a broken provider, the numbers 5, 8 and 60 seconds in 8.3, double the normal number of rounds as the limit, the list of open runs with its code, the table with four kinds of keys, the time in the new message as the best place, and keeping a cancelled line in 8.4, and the order of the ways to save money.

**This gets old quickly:** prices and the rules for prompt caching. Look at the page of your provider before you calculate. `fallback_on` and the clean stop are rather new, too.

## Sources

- LangChain: [Ready-made middleware](https://docs.langchain.com/oss/python/langchain/middleware/built-in) · [Models](https://docs.langchain.com/oss/python/langchain/models) · [Anthropic middleware](https://docs.langchain.com/oss/python/integrations/middleware/anthropic) · [Cost tracking in LangSmith](https://docs.langchain.com/langsmith/cost-tracking)
- LangGraph: [Fault tolerance](https://docs.langchain.com/oss/python/langgraph/fault-tolerance) · [Checkpointers](https://docs.langchain.com/oss/python/langgraph/checkpointers)
- OpenAI: [Error codes](https://developers.openai.com/api/docs/guides/error-codes) · [Rate limits](https://developers.openai.com/api/docs/guides/rate-limits) · [Latency optimization](https://developers.openai.com/api/docs/guides/latency-optimization) · [Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching) · [Prices](https://developers.openai.com/api/docs/pricing)
- Anthropic: [Errors](https://platform.claude.com/docs/en/api/errors) · [Rate limits](https://platform.claude.com/docs/en/api/rate-limits) · [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
