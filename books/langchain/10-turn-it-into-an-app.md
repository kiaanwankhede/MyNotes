# Chapter 10: How do I turn it into an app? (streaming and deployment)

*Until now, your agent ran on your own computer, for one user. This chapter puts it behind a web page: the words appear at once, many people can ask at the same time, a click on Stop really stops, long jobs run in the background, and a new version doesn't break the open chats.*

*Short on time? Read the eight 🎤 answers, the picture in 10.4, the first table in 10.5, and "What to remember".*

> [!NOTE]
> You need the context from 4.7, the checkpointer from Chapter 6, the list of open runs from 8.5, and the approval from 9.6. The answers of the model come from a small practice server on my computer, as before. `Context` and `my_leave_days` come from 4.7, `chat("chat-1")` from 6.2, and `book_day` from 8.4. Asha is employee E17. For the web part I use **FastAPI**, a common Python package for web servers. You don't need to know it.
>
> **Only skimming the code?** In 10.5 to 10.8, read the text, the tables and the diagrams, and skip the long code. At the end of 10.8 there is a table of the whole app.

## 10.1 Why does the user stare at an empty page?

> [!IMPORTANT]
> **🎤 "How do you show the answer while it is being written?"**
>
> With streaming.
>
> - Instead of `invoke` I call `stream`, and I choose what I want to get: the words of the model, the finished steps, or my own progress messages from a tool.
> - The whole answer doesn't come faster, but the user sees something at once.
> - One thing is important: a check at the end comes too late, because the user has already read the text. So for risky topics I check sentence by sentence, or I show only the steps, and then the checked text.

**The problem.** Asha asks how many days she has left. The agent calls the model, then a tool, then the model again. That takes eight seconds, and the page shows nothing. Asha thinks that it is broken and clicks again. Why does she see nothing? **Because `invoke` gives the answer back only when everything is finished.** With `stream`, each piece comes as soon as it is there.

**An everyday example.** You are waiting for a parcel. Without tracking, you only know "it will come some day", and after a while you call and ask. With tracking you read "packed", "in Berlin", "on the way to you". The parcel doesn't come faster. But you know that it is coming.

**Now the technical part.** You can ask for three kinds of pieces. LangChain calls them **stream modes**:

| Mode | What comes? | What is it good for? |
|---|---|---|
| `messages` | The words of the model, piece by piece | The answer appears like typing |
| `updates` | Each finished step, and open approvals | "It has called a tool" |
| `custom` | What you send yourself | "I am looking up your days" |

Let's begin with the words:

```python
question = {"messages": [
    HumanMessage("How many days?")
]}

for part in agent.stream(
    question,
    chat("chat-1"),
    context=Context(employee_id="E17"),
    stream_mode="messages",
    version="v2",
):
    message, info = part["data"]
    if info["langgraph_node"] == "model":
        print(message.text, end="|")
```

```output
||||||You |have |3 |days |left.|||
```

- **`agent.stream`** takes the same inputs as `invoke`. You go through the pieces with a `for` loop
- **`version="v2"`** makes each piece a dictionary with `type` and `data`. Without it, you get the older form, a tuple
- **`part["data"]`** has two things in this mode: a piece of the message, and information about it
- **`langgraph_node`** says which step of the agent made the piece. `"model"` is the normal model call. The result of a tool comes in this mode, too, under the name `"tools"`, and we don't want to show it
- **The empty pieces** at the beginning are the tool call. It has no text. So your page must be able to handle empty pieces

### How do I tell the user what it is doing?

**Your tool sends a short message itself.** While a tool works, the model writes nothing. Exactly then, the page is silent. So the tool gets a writer from `runtime`:

```python
@tool
def my_leave_days(
    runtime: ToolRuntime[Context],
) -> str:
    """Days of leave that are left."""
    runtime.stream_writer(
        "I am looking up your days."
    )
    return "3 days left."
```

If you give a list as `stream_mode`, you get several kinds in one stream. `type` says what it is:

```python
for part in agent.stream(
    question,
    chat("chat-2"),
    context=Context(employee_id="E17"),
    stream_mode=["custom", "updates"],
    version="v2",
):
    if part["type"] == "custom":
        print("tool says:", part["data"])
    else:
        step = list(part["data"])[0]
        print("finished:", step)
```

```output
finished: model
tool says: I am looking up your days.
finished: tools
finished: model
```

Three steps, as you know them from Chapter 4: the model wants a tool, the tool runs, the model answers. (If your agent has middleware, its `before` and `after` hooks appear as steps of their own.) Write the progress messages for the user, not for yourself. "I am looking up your days" is good. "Calling my_leave_days with E17" belongs in the log.

### Why does my page suddenly show "YES"?

**Because the words of each model are in the stream, also of a small checking model.** In 9.3, a second model decides at the door whether a question is allowed. I built such a check, and the stream began with its answer. Asha would have read "YES allowed", and then the real text.

Give the call of the small model a tag that means "not into the stream":

```python
checker.invoke(
    "Is this allowed? ...",
    config={"tags": ["nostream"]},
)
```

Doesn't the filter on `"model"` from above do the same? **Only if the check is a step of its own,** as at the door in 9.3. If you call the small model in a `wrap_model_call` hook, its words also carry the name `"model"`. So the tag is the safe way.

### My check at the exit comes too late. What now?

**Hold back the text until it is checked, sentence by sentence or as a whole.** First, why is it too late? Because the words go out while the model is writing, and the check at the exit runs only after that.

- I tried the check from 9.3 with `stream`: first came the whole bad text, word by word, and only after that did the check run.
- In the saved chat was the good answer, but Asha had already read the other one.

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant M as Model
    participant A as Your app
    participant U as Asha
    M->>A: word by word
    A->>U: word by word
    Note over U: reads the bad text
    M->>A: finished
    Note over A: check: bad!
    Note over A: saves a better text
```

You have three ways out. Choose by the damage that one bad sentence can do:

| Way | What does the user see? | For what? |
|---|---|---|
| Show only the steps, then the checked text | "I am looking…", then everything at once | Promises, money, law |
| Check each sentence before it goes out | The text comes sentence by sentence | Personal data, bad words |
| Stream at once, check afterwards | Everything, perhaps also something bad | Harmless topics |

The middle way is a small function. It collects words until a sentence is finished:

```python
import re

def by_sentence(words):
    text = ""
    for word in words:
        text += word
        *done, text = re.split(
            r"(?<=[.!?]\s)", text
        )
        yield from done
    if text:
        yield text

words = ["You have ", "3", ".", "5",
         " days", ".", " Have", " fun!"]
for sentence in by_sentence(words):
    print(repr(sentence))
```

```output
'You have 3.5 days. '
'Have fun!'
```

- **`re.split(...)`** cuts behind a full stop, an exclamation mark or a question mark, but only if a space or a new line follows. So "3.5" stays whole, even if it arrives in three pieces
- **`*done, text = ...`** puts all finished sentences into `done`, and the unfinished rest back into `text`

`yield` gives back one piece and then goes on, so the caller gets sentence after sentence.

- Before you send one to the page, you check it.
- (At "Dr. Rao" it cuts too early. For a check, that does no harm.)
- Such a check sees only one sentence. "Your leave is approved" it can find. A mistake that needs the whole text, it can't.
- In 10.3 you see how the check gets into the stream, and what happens if a sentence fails.

And the ready-made part for personal data from 9.5? With `PIIMiddleware("email", apply_to_output=True)` the address was already hidden in the stream in my test. But the answer came in **one piece at the end**, and no longer word by word. So it is safe, but the page is silent again. Show the steps in the meantime.

> [!NOTE]
> In older examples you find `stream_events(version="v3")`. LangChain now marks it as outdated and will remove it. Take `stream` with a stream mode.

**The limit.** Streaming makes nothing faster. If the agent needs a minute because of 12 rounds, you must fix the rounds (8.6). And when nobody is watching, for example at night, `invoke` is simpler.

## 10.2 Why does everything wait for one slow user?

> [!IMPORTANT]
> **🎤 "When do you use `invoke`, and when `ainvoke`?"**
>
> - In a script, `invoke` is fine.
> - In a web server I use the async version, `ainvoke` or `astream`. An agent mostly waits for the model, and async lets the server work for others during this time.
> - The worst mistake is a normal `invoke` inside an async function: then the whole server stands still for everybody.
> - If I switch to async, my `wrap` hooks and the checkpointer need async versions, too.

**The problem.** With one user, your server is fine. With twenty, everybody waits, although the computer is hardly doing anything. Why? **Because the program stands still while it waits for the model.** With async it does something else in the meantime.

**An everyday example.** A waiter takes an order, stands in the kitchen until the food is ready, and only then goes to the next table. With ten tables, the last one waits an hour. A good waiter takes the next order while the kitchen is cooking. The kitchen isn't faster. Only the waiting is used.

**Now the technical part.** In Python, a function with `async def` can take a break at each `await`. During this break, other functions go on. The part of Python that goes from one to the next is called the **event loop**. It is the waiter, and there is only one of them in each process, which means in each running copy of your program.

An agent is made for that, because it spends nearly all its time waiting. I let ten users ask at the same moment. Each run had two model calls of 0.3 seconds and a tool of 0.5 seconds, so 1.1 seconds of waiting:

| How? | Ten users |
|---|---|
| `invoke` inside an async function | 11.2 seconds |
| `ainvoke`, but the tool stands still | 5.7 seconds |
| `ainvoke`, normal tool | 1.7 seconds |
| `ainvoke`, async tool | 1.2 seconds |

**The first line is the mistake that happens most easily.** The ten users were served one after the other. In a web server it is even worse: *all* pages stand still, also those without an agent. In another test, a simple "are you alive?" needed six seconds while 20 users asked. Such a server looks dead from the outside, and may be restarted for that reason (10.4).

The second line is the same mistake in a tool. It was an `async def` with `time.sleep` inside. In real life, it is an `async def` that uses a normal package for the database or for web requests. **Inside `async def`, each wait needs an `await`.**

The third line surprises many people: **a normal tool with `def` is allowed in `ainvoke`.** LangChain puts it into a thread, a second line of work beside the event loop.

- It was a little slower only because there are not many threads. Python normally takes the number of processor cores plus 4, and at most 32.
- My computer has 4 cores, so 8 tools ran at the same time, and the other two had to wait.

What must fit if you switch to async?

| Part | What do you need? |
|---|---|
| Call | `await agent.ainvoke(...)` or `async for part in agent.astream(...)` |
| Tools with `def` | Nothing. They run in threads |
| Tools with `async def` | Only work with `ainvoke` and `astream` |
| `wrap` hooks | Their own async version (5.3) |
| `PostgresSaver` | `AsyncPostgresSaver` (6.3) |

If you mix them up, you mostly notice it at the first call.

- I tried an async tool with `invoke`, a normal `wrap` hook with `ainvoke`, and `PostgresSaver` with `ainvoke`. Each time came a `NotImplementedError`.
- But a tool that blocks inside `async def` gives no error. It is only slow.
- To find it, start your app once with the environment variable `PYTHONASYNCIODEBUG=1`. Then Python writes each place into the log that holds up the event loop for longer than 0.1 seconds.

**Do I have to do that?** No, there is a simpler way for a small app.

- If you write an endpoint of FastAPI with a normal `def`, FastAPI puts it into a thread by itself. Inside it, `agent.invoke` is fine.
- These are other threads than those for the tools above, and there are 40 of them. So 40 users can wait for an answer at the same time, and the 41st has to wait for a free thread.
- If an answer takes half a second, nobody notices that: with 100 users at once, both ways were about equally fast in my test. If it takes 30 seconds, they do notice.

So for a small app inside the company, `def` is enough, and for long answers and many users, take async.

**The limit.** Async helps only with waiting. If your tool *calculates* for ten seconds, for example with a large Excel file, the event loop stands still in spite of `async`. Such work belongs in a thread or in a job of its own (10.6).

## 10.3 How do I build a web API around it?

> [!IMPORTANT]
> **🎤 "How do you connect your agent to a web page?"**
>
> I put a small web server in between, for example with FastAPI.
>
> - The page sends the text and the ID of the chat.
> - The server finds out from the login who it is, and checks whether this chat belongs to them.
> - Then it starts the agent and sends each piece to the page at once, as server-sent events.
> - If the agent needs an approval, the first answer ends with the question, and the yes comes in a second request.

**The problem.** Your agent is a Python object. Asha's page runs in her browser. How do they talk? **Through a web server of your own, which stands between them.** And the page mustn't talk to OpenAI directly, because then your API key would be in the browser, and everybody could read it.

**An everyday example.** In a bank, you don't walk into the vault yourself. You go to the counter. There, somebody looks at your ID, checks whether the account is yours, and then fetches what you want. The web server is this counter.

**Now the technical part.** Let's begin with the smallest possible server, a file called `app.py`:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/health")
async def health():
    return {"ok": True}
```

- **`app`** is the web server as a Python object
- **`@app.get("/health")`** says: when somebody asks for the address `/health`, call the function below. What it returns goes back as JSON. Such an address with its function is called an **endpoint**
- **`GET` and `POST`** are two kinds of requests. With `GET`, the page only wants to read something. With `POST`, it sends something, for example a question

In the terminal, you start it with `uvicorn app:app`. Then it answers at `http://127.0.0.1:8000/health`. This is the whole idea, and now we need four endpoints for the agent:

| Endpoint | What does it do? |
|---|---|
| `POST /chats` | Starts a new chat |
| `POST /chats/{chat_id}/ask` | Takes a question, sends the answer as a stream |
| `POST /chats/{chat_id}/decide` | Takes a yes or no for an approval |
| `GET /chats/{chat_id}` | Shows the saved chat, for example after a reload |

`{chat_id}` is a gap. The page puts the ID of the chat there, and FastAPI hands it to your function.

### Who is asking?

**Your server finds that out from the login, before the agent does anything.** With each request, the page sends a *login token*, a long text that it got when Asha logged in. (It has nothing to do with the tokens of the model.)

```python
from typing import Annotated
from fastapi import (
    Depends, Header, HTTPException,
)

def who(
    authorization: Annotated[
        str, Header()
    ] = "",
):
    me = employee_of(authorization)
    if me is None:
        raise HTTPException(401)
    return me

Me = Annotated[str, Depends(who)]
```

- **`Annotated[type, note]`** is a type with a note for FastAPI. Here the type is text, and the note `Header()` says where it comes from: from the field `Authorization` in the head of the request
- **`employee_of`** stands for your company's login. It checks the token and returns the employee ID, or `None`
- **`HTTPException(401)`** ends the request with the number 401, "please log in"
- **`Depends(who)`** means: before you start my function, call `who`, and give me what it returns. So each endpoint that asks for a `Me` has the check inside

### Is this their chat?

**Your server looks it up in a table of yours, with two columns: chat and employee.** When a new chat begins, it writes a line there:

```python
from uuid import uuid4

@app.post("/chats")
def new_chat(me: Me):
    chat_id = str(uuid4())
    save_owner(chat_id, me)
    return {"chat_id": chat_id}

def my_chat(chat_id: str, me: Me):
    if owner_of(chat_id) != me:
        raise HTTPException(404)
    return chat_id

MyChat = Annotated[str, Depends(my_chat)]
```

`uuid4` makes a long random ID. `save_owner` and `owner_of` stand for an `INSERT` and a `SELECT` on this table. **Don't leave the check out.** The checkpointer doesn't ask who is reading. Whoever knows the ID of a chat could otherwise read it and write in it. 404 means "not found". So a stranger doesn't even learn that the chat exists.

In my test, a request without a token got 401, and Ben got 404 for Asha's chat.

### How does the agent become a stream?

**One function turns the pieces of LangChain into simple events for the page.** For now there are four kinds: text, a step, a question, and the end. `async for` is the `for` loop for pieces that you have to wait for:

```python
async def events(start, chat_id, me):
    async for part in agent.astream(
        start,
        chat(chat_id),
        context=Context(employee_id=me),
        stream_mode=[
            "messages",
            "custom",
            "updates",
        ],
        version="v2",
    ):
        data = part["data"]
        if part["type"] == "messages":
            message, info = data
            node = info["langgraph_node"]
            if node == "model" and (
                message.text
            ):
                yield "text", message.text
        elif part["type"] == "custom":
            yield "step", data
        elif "__interrupt__" in data:
            todo = data["__interrupt__"]
            for q in todo:
                ask = q.value
                yield "question", {
                    "id": q.id,
                    "tool": ask["name"],
                    "input": ask["args"],
                }
    yield "end", ""
```

You know most of it from 10.1. New is the part with `__interrupt__`. If the agent waits for an approval (9.6), the question comes in the mode `updates` under this name. Then the stream ends, and the run is saved in the checkpointer. **`me` comes from the login, never from the page.** The page sends only the text.

### How does the check get into the stream?

**A second function stands between the agent and the page, and lets only checked sentences through.** `events` sends each word without a check, which is fine for harmless topics. For the others, put this around it. It is `by_sentence` from 10.1, but for a stream:

```python
async def checked(pieces):
    text = ""
    async for kind, data in pieces:
        if kind == "text":
            *done, text = re.split(
                r"(?<=[.!?]\s)",
                text + data,
            )
        else:
            done, text = [text], ""
        for sentence in done:
            if not allowed(sentence):
                yield "blocked", ""
                return
            if sentence:
                yield "text", sentence
        if kind != "text":
            yield kind, data
```

`allowed` is your check. You then write `checked(events(...))` instead of `events(...)`. Before each other event, for example `end`, the rest of the text goes out first.

**And if a sentence fails?** Then the page gets the event `blocked`, and the run is over. The page deletes the unfinished text and shows a sentence of yours, for example "I can't answer that. Please ask the HR team." I tried it: the bad sentence never went out, and the unfinished answer wasn't in the saved chat either. So it doesn't come back after a reload.

### What does the endpoint look like?

**It takes the question and sends each event on to the page:**

```python
from fastapi.sse import (
    EventSourceResponse,
    ServerSentEvent,
)
from pydantic import BaseModel

class Ask(BaseModel):
    text: str

@app.post(
    "/chats/{chat_id}/ask",
    response_class=EventSourceResponse,
)
async def ask(
    body: Ask, chat_id: MyChat, me: Me
):
    start = {"messages": [
        HumanMessage(body.text)
    ]}
    async for kind, data in events(
        start, chat_id, me
    ):
        yield ServerSentEvent(
            event=kind, data=data
        )
```

- **`Ask`** describes what the page must send. If `text` is missing, FastAPI refuses the request by itself with the number 422
- **`EventSourceResponse`** says: this answer is a stream. The format is called **server-sent events**, short SSE. It is plain text, sent over one normal web request that stays open. In interviews you are often asked why not *WebSockets*. They are a connection on which both sides can send at any time. You need that for speech, for example. For a chat, one direction is enough, and SSE is simpler
- **`yield`** sends each event at once. `data` is packed as JSON, so the page unpacks it again

I asked Asha's question with `curl`, a program that sends web requests. This came back, piece by piece:

```output
event: step
data: "I am looking up your days."

event: text
data: "You "

event: text
data: "have "
...
event: end
data: ""
```

On the page, JavaScript reads these events. The browser has a ready-made reader for them, `EventSource`, but it can only make `GET` requests without a header of your own. We send a text and a token. So the page uses `fetch`, reads the answer piece by piece, and cuts it at each empty line. 10.5 has a table of what the page does with each event.

**It streams on my computer, but online everything comes at once. Why?** Mostly, something between your server and the browser collects the answer first, for example a *proxy*, a server that stands in front of yours and passes everything on.

- FastAPI already sends a header that asks nginx, a common proxy, not to do that.
- With others, you have to switch it off in their settings.
- FastAPI also sends a tiny sign every 15 seconds when nothing is happening, so that the connection isn't closed for being quiet.

### How does the yes come back?

**In a second request.** The stream with the question is already finished. Asha can think as long as she wants, and no connection has to stay open:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant U as Asha's page
    participant S as Your server
    participant A as Agent
    U->>S: ask: book 5 March
    S->>A: start
    A-->>S: question
    S-->>U: Book 5 March?
    Note over U,S: stream closed
    Note over A: saved, waits
    U->>S: decide: yes
    S->>A: continue
    A-->>S: Booked
    S-->>U: Booked. Have fun!
```

The page sends the ID of the question and a yes or no. Your server turns that into the `Command(resume=...)` that you know from 9.6, and passes it to `events` as `start`. Everything else is the same as with a question. I show the code in 10.5, because there we rebuild both endpoints anyway.

If the agent asks two questions at once, two events `question` come. Each gets its own yes or no, one after the other. And all this is for a yes from Asha herself. If her manager must agree, you need the table from 9.7.

### What does the page show after a reload?

**The saved chat, and also a question that is still open.** Both are in the checkpointer:

```python
@app.get("/chats/{chat_id}")
async def show(chat_id: MyChat):
    saved = await agent.aget_state(
        chat(chat_id)
    )
    messages = saved.values.get(
        "messages", []
    )
    return {
        "messages": [
            {"who": m.type,
             "text": m.text}
            for m in messages
            if m.type in ("human", "ai")
            and m.text
        ],
        "questions": [
            {"id": q.id,
             "tool": q.value["name"],
             "input": q.value["args"]}
            for q in saved.interrupts
        ],
    }
```

The results of the tools don't go to the page. They can contain more than Asha should see.

**Do you summarize long chats? Then don't take the messages from here.** After a summary, the old messages are gone from the saved chat, and the summary stands there as if Asha had written it (6.4). Then save the messages for the page in a table of your own, and take only the open questions from the checkpointer.

### What if it fails in the middle?

**Then the page gets no error number, because the answer has already begun.** A web server sends the number 200, "all is well", *before* the first piece. If the model fails after the third word, it can't take that back. In my test, the connection simply broke off.

So two things belong together: your server sends an event `error` (10.5 shows it), and **your page trusts only an answer that ends with `end`.** If that is missing, the page loads the saved chat and shows what is really there. It mustn't simply send the question again, because the booking may already be made (8.4).

**How the example fits.** The look at your ID is `who`, the question "is this your account?" is `my_chat`, and what is handed out at the counter bit by bit is the stream.

**The limit.** This version has a weak point: the run hangs on the open page. If Asha closes it during a booking, the day is booked, but nobody saves the result and nobody goes on. I tried it. So the chat knows nothing about the booking. 10.5 changes that.

## 10.4 Where does it run?

> [!IMPORTANT]
> **🎤 "How do you deploy an agent?"** (That means: how do you put it online?)
>
> There are two ways.
>
> - Either I build my own web server, pack it into a Docker image, and run it where our other services run.
> - Or I take LangChain's Agent Server, which already brings streaming, background runs, stopping and saving.
> - For short answers, my own server is enough.
> - For long runs, approvals and timed jobs, the ready-made one saves a lot of work, but it costs money and is one more system to run.

**The problem.** On your computer, you start the app with one command. When you close the laptop, it is gone. Where should it run so that it is always there? **On a server that restarts it by itself, and there you have two ways: build it yourself, or take LangChain's ready-made server.**

**An everyday example.** You move to a new city. You can rent an empty flat and buy each piece of furniture yourself. Or you take a furnished one. Then you can sleep there on the first night, but you pay more, and the sofa is the one that stands there.

**Now the technical part.** These are the two ways next to each other:

| | Your own server | LangChain's Agent Server |
|---|---|---|
| What do you write? | The web server and the agent | The agent, and the check of the login |
| Streaming, stopping, two messages at once | You build it (10.3, 10.5) | Ready |
| Long jobs, timed jobs | You build it (10.6) | Ready |
| Saving the chats | You choose the checkpointer | It does that itself, with PostgreSQL |
| What else has to run? | Your database | PostgreSQL and Redis |
| What does it cost? | Only your servers | A plan with LangChain, and more with more use |

**Redis** is a very fast store in memory. The Agent Server uses it to pass on the words and the signal for "stop".

### How does the Agent Server work?

**It separates taking a question from working on it.** One part talks to the page, the other runs the agents:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant P as Page
    participant A as API server
    participant W as Worker
    P->>A: question
    Note over A: saves the run
    A->>W: new run
    Note over W: runs the agent
    W-->>A: words
    A-->>P: words
    Note over P: page closed
    Note over W: goes on, saves
```

The API server writes down the run and answers at once. A **worker** is a process that takes the next run from the list and carries it out.

- The words go back to the page through Redis.
- The big advantage: if the page is closed, the worker goes on.
- And if a worker dies, the run can be continued from the last saved step.

Keep this picture in mind. It is the same plan that you would build yourself in 10.6.

You need a small file that says where your agent is, `langgraph.json`:

```json
{
  "dependencies": ["."],
  "graphs": {
    "leave": "./my_agent.py:agent"
  },
  "env": ".env"
}
```

With `langgraph dev` you start it on your own computer, only for trying out. There it needs no PostgreSQL and no Redis. Your page then talks to this server, for example with `useStream`, LangChain's ready-made part for pages in React.

What changes in your agent?

- **Give it no checkpointer.** LangChain's page says so clearly: the server puts in its own
- **You still have to write the check of the login.** In LangChain's cloud, the server by itself checks only an API key. That is *your* key, and not Asha's login. On your own servers, it checks nothing at all by itself. So you write two small functions, as `who` and `my_chat` in 10.3: one for the login, and one that says who may see which chat
- **Take the employee ID from this login, and not from `context`.** With this server, the page can send a `context` of its own with each question. I tried it: the page sent E99, and the tool worked for E99. LangChain's page on sign-in shows how the tool gets the checked user

Where can this server run?

| Where? | What does it need? (January 2027) |
|---|---|
| In LangChain's cloud | The plan "Plus" ($39 per person and month) or "Enterprise". In Plus, one small server is included that sleeps when nobody uses it. Everything more costs by use |
| In your own network | A license key. Self-hosting belongs to the Enterprise plan |

Prices change. Look at the page before you plan with them.

There is also something in between: the big clouds rent out ready places for agents. At Amazon it is called Bedrock AgentCore Runtime, and its page names LangGraph as one of the frameworks that run there. I haven't tried it. If your company is already with one of these clouds, look there, too.

### And if I build my own?

**Then you pack your app into an image.** A **Docker image** is a package with your code, Python and all packages in it. It runs the same way everywhere. The recipe is a file called `Dockerfile`:

```dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir \
    -r requirements.txt
COPY . .
CMD ["uvicorn", "app:app", \
     "--host", "0.0.0.0", \
     "--port", "8000", \
     "--timeout-graceful-shutdown", "5"]
```

**`uvicorn`** is the program that runs a FastAPI app. `app:app` means: the file `app.py`, and in it the object `app`. The last option is important for restarts (10.8). Write the exact versions into `requirements.txt`, such as `langchain==1.7.1`. Otherwise you get another version with the next build, without having changed anything.

**Where do the keys go? Into the secret store of your platform.** That is a safe place for passwords.

- From there, the program gets them only at the start, as environment variables, which are values from outside that it can read. So they are not in the image and not in the code, where everybody could read them who gets the image.
- Take a separate key for testing and for the real app. Then you can block one without the other.

### How does the platform know that it is alive?

**It asks an endpoint every few seconds.** (The *platform* is the system that starts and watches your copies. In many companies it is called Kubernetes.) There are two different questions, and many people mix them up:

| Question | Endpoint | What happens with "no"? |
|---|---|---|
| Is the process still alive? | `/health` | It is restarted |
| Can it take requests now? | `/ready` | It gets no new requests for a while |

`/health` is already in our first `app.py` (10.3). This is the other one:

```python
@app.get("/ready")
async def ready():
    try:
        await database_answers()
    except Exception:
        raise HTTPException(503)
    return {"ok": True}
```

`database_answers` sends a `SELECT 1` to your database. **Why isn't the database checked in `/health`?** Because a restart doesn't repair a database. If it is down for a minute, your platform would restart all your servers, and all open runs would be interrupted. And never call the model in one of these checks. That costs money with each question, and if the provider is down, a restart doesn't help either (8.2).

**The limit.** Don't run agents on a platform that stops your program as soon as no request is open. Background runs are lost there. LangChain's page warns about exactly that for its own server. And many platforms end a request after a fixed time, for example after one minute. Look this up before you build long answers.

## 10.5 The user clicks Stop, or sends two messages. What now?

> [!IMPORTANT]
> **🎤 "What happens if the user closes the page, clicks Stop, or writes again while the agent is working?"**
>
> I separate the run from the page.
>
> - The run is a task of its own on the server, and the page only listens. If the page is closed, the run goes on.
> - If the user clicks Stop, I cancel the task, but that doesn't undo anything: a tool may already have booked something.
> - And in one chat, only one run works at a time. Otherwise a message can get lost.

**The problem.** In 10.3, the run hangs on the open page. Asha goes into the lift, and her phone loses the connection. Then the run should go on. But if she clicks Stop, it really should stop.

How does the server tell the two apart? **It can't, as long as both are simply a closed connection.** So you make two things out of it: a closed page means nothing, and Stop is a request of its own.

And if she sends a second message while the first is still running? Then the server says "not now".

**An everyday example.** You order a pizza by phone, and the call breaks off. The pizza still comes. If you don't want it any more, you must call and say so. And if it is already in the oven, it may be too late.

**Now the technical part.** What happens when you cancel a run? **It depends on what it is just doing,** and a tool may still do its work. I tried it at three moments:

| Where was the run? | What happened? | What is saved? |
|---|---|---|
| The model was writing | It stopped at once, also at the provider | The question, but not the half answer |
| In an async tool | The tool was stopped in the middle | The tool call without a result |
| In a normal tool | **The tool ran to its end,** nobody waited for it | The tool call without a result |

Look at the last two lines. In both cases, the chat says "I wanted to book", and not whether it worked. And in the third case, the day *is* booked, although Asha clicked Stop. Python can't stop a thread from the outside. So Stop means "don't go on", and not "undo it".

What do you do with that?

- **Each tool that changes something needs a key** (8.4). I approved a booking and clicked Stop while the tool was working. The tool booked, but in the chat the question was *still open*. So the page showed it again, and a second yes books a second time if there is no key
- **`fill_gaps` from 6.3 belongs in each agent with a Stop button.** With the next question, it tells the model: "No result. It may have worked. Check first"
- **Your page says it honestly:** "Stopped. Please check your bookings", and not "Cancelled". A normal tool may even still be working at this moment

### How do I separate the run from the page?

**The run becomes its own task and puts its events into a queue. The page reads from this queue.** A **queue** is a line: one side puts something in at the back, the other takes it out at the front.

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A["Agent"] --> W["work"]
    W -->|events| Q["Queue"]
    Q --> L["listen"]
    L -->|stream| P["Page"]
```

If the page goes away, nobody reads any more, and that doesn't matter to the run. Here is the left side, the run:

```python
import asyncio
import logging

log = logging.getLogger("app")
running = {}

async def work(start, chat_id, me, out):
    try:
        async for event in events(
            start, chat_id, me
        ):
            out.put_nowait(event)
    except asyncio.CancelledError:
        out.put_nowait(("stopped", ""))
        raise
    except Exception:
        log.exception("run failed")
        out.put_nowait(("error", ""))
```

- **`put_nowait`** puts an event into the queue and doesn't wait for anybody to fetch it
- **`CancelledError`** is what Python raises in a task when somebody cancels it. You may still do something, but then you pass it on with `raise`
- **`("error", "")`** is the event that was missing in 10.3. The details go into your log, and not to the page

`begin` starts such a run and returns its queue:

```python
def begin(start, chat_id, me):
    if chat_id in running:
        raise HTTPException(409)
    out = asyncio.Queue()
    task = asyncio.create_task(
        work(start, chat_id, me, out)
    )
    running[chat_id] = task

    def clean_up(_):
        if running[chat_id] is task:
            del running[chat_id]
        out.put_nowait(("closed", ""))

    task.add_done_callback(clean_up)
    return out
```

- **`running`** is the list of the runs that are working now. It also keeps the second message out: if the chat is already in it, the answer is 409, "not now"
- **`create_task`** starts `work` and doesn't wait for it. From now on, it lives on its own
- **`add_done_callback`** says what Python should do when the task is over, no matter how. `clean_up` takes the chat off the list and puts a last event into the queue, so that the page's side knows that nothing more comes

And this is the right side, the page's side:

```python
async def listen(out):
    while True:
        kind, data = await out.get()
        if kind == "closed":
            return
        yield ServerSentEvent(
            event=kind, data=data
        )
```

### How do the two endpoints look now?

**Each has two parts: one starts the run, the other only listens.** Why two? Because "not now", the number 409, must come *before* the first piece. Once the stream has begun, the number 200 is already sent (10.3). So the first part stands in `Depends`, which runs before the stream. They replace `ask` from 10.3. First the question:

```python
async def open_ids(chat_id):
    saved = await agent.aget_state(
        chat(chat_id)
    )
    return [
        q.id for q in saved.interrupts
    ]

async def start_ask(
    body: Ask, chat_id: MyChat, me: Me
):
    if await open_ids(chat_id):
        raise HTTPException(409)
    start = {"messages": [
        HumanMessage(body.text)
    ]}
    return begin(start, chat_id, me)

AskQueue = Annotated[
    asyncio.Queue, Depends(start_ask)
]

@app.post(
    "/chats/{chat_id}/ask",
    response_class=EventSourceResponse,
)
async def ask(out: AskQueue):
    async for event in listen(out):
        yield event
```

- **`open_ids`** gives the IDs of the questions that are still open. If there is one, Asha must answer it first. Without this check, her new message would push the open question aside, and her later yes would do nothing, without an error (9.7)
- **`start_ask` must be an `async def`,** because `create_task` needs the event loop

And the yes or no:

```python
from langgraph.types import Command

class Decision(BaseModel):
    question_id: str
    yes: bool

async def start_decide(
    body: Decision,
    chat_id: MyChat, me: Me,
):
    id = body.question_id
    if id not in await open_ids(chat_id):
        raise HTTPException(409)
    answer = {"type": "approve"}
    if not body.yes:
        answer = {
            "type": "reject",
            "message": "User said no.",
        }
    start = Command(resume={id: answer})
    return begin(start, chat_id, me)

DecideQueue = Annotated[
    asyncio.Queue, Depends(start_decide)
]

@app.post(
    "/chats/{chat_id}/decide",
    response_class=EventSourceResponse,
)
async def decide(out: DecideQueue):
    async for event in listen(out):
        yield event
```

If Asha clicks "Yes" twice, the second click gets 409: either the run is still working, or the question is no longer open.

The Stop button is short:

```python
@app.post("/chats/{chat_id}/stop")
async def stop(chat_id: MyChat):
    task = running.get(chat_id)
    if task:
        task.cancel()
    return {"stopped": bool(task)}
```

I tried all of it. With a closed page, the booking was finished, and the answer was in the saved chat. With Stop in the middle of the text, the last event was `stopped`. And a second question during the run got 409.

### What does the page do with all that?

**For each event and each number, it does one fixed thing.** If you don't build the page yourself, give this table to your colleague:

| What comes? | What does the page do? |
|---|---|
| `text` | Add the words |
| `step` | Show the line, for example "I am looking up your days." |
| `question` | Show the tool, the input, and the buttons Yes and No |
| `end` | Load the saved chat, and show it instead of the pieces. Switch the send button on again |
| `blocked` | Delete the unfinished text, show your own sentence (10.3) |
| `stopped` | "Stopped. Please check your bookings" |
| `error`, or no `end` at all | Load the saved chat and show it. Don't send the question again by itself |
| 401 | To the login |
| 404 | "This chat doesn't exist" |
| 409 | "I am still working", or "Please answer the question first" |
| 429 | "Too many questions. Please wait a little" (10.7) |

**Why load the saved chat after `end`?** Because the pieces can contain something that isn't in the answer. If the model breaks off after two words, and your retry (8.1) asks again, the stream shows "You have You have 3 days." I tried that. In the saved chat is only the good answer.

**When Asha comes back,** the page loads the chat with `GET /chats/{id}`. Add a field `"busy": chat_id in running` there. As long as it is true, the page shows "I am still working" and asks again every two seconds. She doesn't see the words appear any more, but she gets the whole answer. LangChain's server can do more here: the page can join a running stream again.

### Why not simply let two runs work in one chat?

**Because one message can get lost.** I sent two questions at the same moment into the same chat, four times.

- On the page, both always got an answer.
- But in the *saved* chat, something was missing each time. Once it was the whole second question with its answer. Three times, one of the two answers was gone.
- There was no error.
- Both runs read the same old chat, and then both write their own version of it.

So you must decide what happens with the second message. LangChain's server knows four ways. It calls this **double texting**, and I tried each of them with a run that was just booking:

| Setting | What happens with the first run? | The second message |
|---|---|---|
| `enqueue` (normal) | Is finished | Waits, then runs |
| `reject` | Is finished | Error 409 |
| `interrupt` | Is stopped, its steps stay | Starts at once |
| `rollback` | Is stopped, and **all its steps are deleted from the chat** | Starts at once |

Be careful with the last one. The chat looks as if the first question had never been asked. But what the tool has done outside, it can't take back. If the day was booked, it stays booked, and the agent no longer knows about it. **For an agent that books something, take `enqueue` or `reject`.** With the plain LangChain library you don't have these settings. There you build it yourself, as above with 409.

**How the example fits.** The call that breaks off is the closed page. Calling again is the endpoint `stop`. And the pizza in the oven is the tool that is already running.

**The limit.** `running` is a dictionary in the memory of *one* process. If your server crashes, it is empty, and nobody goes on with the interrupted runs. And if you have two copies of your server, each one has its own. 10.7 solves the second problem, and 10.8 the first.

## 10.6 The job takes ten minutes, or nobody is waiting. What now?

> [!IMPORTANT]
> **🎤 "How do you run an agent in the background?"**
>
> I don't keep a web request open for ten minutes.
>
> - The request only writes a job into a table and answers at once.
> - A separate program, the worker, takes the next job, runs the agent, saves the result, and sends the user a message.
> - If a worker dies, another one takes over. So a job can run twice in a bad moment, and each tool that changes something needs a key.

**The problem.** The HR team wants a report about the leave of 300 employees. That takes ten minutes. Or: every Monday at eight, each manager should get a summary, and no browser is open at all. Is a stream the right thing here? **No. Such work belongs in the background, and the result comes later.**

**An everyday example.** You take a suit to the cleaner's. You don't stand at the counter until it is clean. You get a slip with a number, and at the back somebody takes the next suit from the rail. When it is ready, you get a text message.

**Now the technical part.** The rail is a table, and the slip is the number of the job:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant U as HR team
    participant T as Table
    participant W as Worker
    U->>T: make the report
    T-->>U: job 17, open
    W->>T: next job?
    T-->>W: job 17
    Note over W: 10 minutes
    W->>T: done
    W->>U: report is ready
```

Who can hang something on the rail?

| Start | Example | What writes the job? |
|---|---|---|
| A person | "Make the report" | Your endpoint, which then answers at once |
| A clock | Every Monday at eight | A timer of your platform, often called *cron* |
| An event | A sick note arrives in the HR system | The other system calls an endpoint of yours, a *webhook* |

Here is the table. It looks like the one from 8.5, with three more columns:

```sql
CREATE TABLE jobs (
  number text PRIMARY KEY,
  thread_id text,
  employee_id text,
  task text,
  status text DEFAULT 'open',
  created timestamptz DEFAULT now(),
  seen timestamptz,
  tries int DEFAULT 0
);
```

### How does a worker take a job?

**With one single command that finds a job and marks it at the same moment.** Otherwise two workers could see the same open job and both start it:

`DB` is the address of your database, as in 8.5.

```python
import psycopg

TAKE = """
UPDATE jobs
SET status = 'working',
  seen = now(), tries = tries + 1
WHERE number = (
  SELECT number FROM jobs
  WHERE status = 'open'
  OR (status = 'working'
      AND tries < 3 AND seen
      < now() - interval '2 minutes')
  ORDER BY created
  LIMIT 1
  FOR UPDATE SKIP LOCKED
)
RETURNING number, thread_id,
  employee_id, task, tries
"""

def take_one():
    with psycopg.connect(DB) as db:
        return db.execute(TAKE).fetchone()
```

- **`FOR UPDATE`** holds the line, so that nobody else can take it. **`SKIP LOCKED`** means: if somebody is already holding a line, don't wait, take the next one
- **`seen`** is a sign of life. While the worker is working, it writes the current time there. If the time is older than two minutes, the worker is probably dead, and another one may take the job
- **`tries`** counts how often the job was taken. After three times, nobody takes it any more. Otherwise a job that kills its worker each time would run forever. Look at such jobs once a day, or let a small program report them
- **`RETURNING`** gives back the line that was found, or nothing

I let five workers take 21 jobs at the same time. Each job was taken exactly once. And I killed a worker in the middle of a tool: the first step, which was already saved, didn't run again. The interrupted tool did run again, and then the report was finished.

And this is what the worker does with a job:

```python
import threading

def update(number, tries, status):
    with psycopg.connect(DB) as db:
        result = db.execute(
            "UPDATE jobs "
            "SET status = %s, "
            "seen = now() "
            "WHERE number = %s "
            "AND tries = %s "
            "AND status = 'working'",
            (status, number, tries),
        )
        return result.rowcount == 1

def show_life(number, tries, done):
    while not done.wait(30):
        try:
            update(
                number, tries, "working"
            )
        except Exception:
            log.exception("no sign")

def do(job):
    number, chat_id, me, task, tries = job
    done = threading.Event()
    threading.Thread(
        target=show_life,
        args=(number, tries, done),
        daemon=True,
    ).start()
    status = "failed"
    try:
        finish(number, chat_id, me, task)
        status = "done"
    except Exception:
        log.exception("job %s", number)
    finally:
        done.set()
    if update(number, tries, status):
        tell(me, f"Your job is {status}.")
```

In simple steps:

1. **`show_life`** runs beside it in a thread and writes the time every 30 seconds. `done.wait(30)` waits for 30 seconds, or until the job is finished. If the database is away for a moment, it only writes that into the log and goes on. Otherwise the sign of life would be gone although the worker is still working
2. **`finish`** comes from 8.5. It looks at the saved chat and starts the run, or continues it from the last saved step if another worker had begun it. So a job that was interrupted doesn't start from zero
3. **`update`** writes only if the line still has the same number of tries. If another worker has taken over the job in the meantime, the first one can't write over it any more, and it sends no message either
4. **`tell`** sends the user a message, for example an e-mail with a link to the chat

**What if the provider is down for a few minutes?** Then this version writes "failed" at once. If time can fix the error (8.1), write "open" instead, and the next worker tries again later. But then also count the tries for open jobs. Otherwise it never ends.

**Can a job still run twice?** Yes, in a bad moment: if a worker hangs for three minutes and then goes on, two are working on it. No job system can rule that out completely. So the same rule holds as always: each tool that changes something has a key (8.4).

The worker itself is only a loop: take a job, do it, and if there is none, wait a second. It is a program of its own, and you start as many of them as you need.

**Do you have to build that yourself?** Often not.

- Many companies already have a job system, for example Celery or the queue of their cloud. Then use it, and only call `finish` in it.
- LangChain's server has it built in: `client.runs.create(...)` came back after 0.01 seconds in my test, and the run worked on in the background. There, `client` comes from LangChain's package `langgraph-sdk`.
- With `webhook=` it calls an address of yours at the end, and with `client.crons` you start runs by the clock. The times are in UTC if you don't give a time zone.

FastAPI also has `BackgroundTasks`. They run in the same process, after the answer. That is fine for a short mail. For a run of ten minutes it isn't, because it is lost with the next restart.

### What is different if nobody is watching?

**Nobody can answer, and nobody complains.** So think of three things:

- **For whom does the agent work?** At eight on Monday, nobody has logged in. So the job must say whose rights count. Write the employee into the line, as above. Don't use one account that may do everything
- **Who says yes?** There is nobody there for an approval. So give this agent only tools that read, or let it write a proposal that a person looks at later (9.7)
- **Who notices that it is stuck?** In a chat, the user complains. Here, nobody does. So set limits for rounds and time (8.3), and let somebody know when a job fails or when jobs wait for too long

And for the event from outside: **the same call can come twice.** Many systems send again if they don't get an answer quickly. So first write the job, with the number of the event as `number`, and answer at once. The second one is then already there (8.4).

**How the example fits.** The suit on the rail is the line in the table, the person at the back is the worker, and the text message is `tell`.

**The limit.** A background job is cheaper to wait for, but not cheaper to run. If 300 employees are 300 agent runs, first ask whether a normal program can do it, with one model call for the text at the end.

## 10.7 What breaks when 1,000 people use it?

> [!IMPORTANT]
> **🎤 "How do you scale an agent?"**
>
> The first limit is mostly not my server, but the provider: it allows only so many requests and tokens per minute. So I calculate that first.
>
> - Then I limit how many runs work at the same time, and the rest waits.
> - I start several copies of my server, and everything that they share is in the database: the chats, the open runs and the limits.
> - And each user gets a limit, so that one person can't use up everything.

**The problem.** Your agent worked well with 20 testers. On Monday, the whole company gets the link, 1,000 people. What breaks first? **Usually not your server, because it mostly only waits. First you hit the limit of the model provider.**

**An everyday example.** A supermarket builds a bigger car park. That doesn't help if only two tills are open. Then more people stand in the queue. So you first count the tills, and then the parking places.

**Now the technical part.** Let's count the tills. Providers measure **RPM**, requests per minute, and **TPM**, tokens per minute. The smaller one decides. Here is an example with invented numbers for the use, and with real limits of OpenAI for a middle model in the lowest paid level (January 2027):

| | Calculation | Limit |
|---|---|---|
| Questions per minute | 1,000 people, each one every 5 minutes: 200 | |
| Requests | 200 × 3 model calls = 600 RPM | 5,000 RPM |
| Tokens | 600 × 6,000 tokens = 3.6 million TPM | **1 million TPM** |

With the requests, you are far below the limit. With the tokens, you are more than three times above it. One question costs 3 × 6,000 = 18,000 tokens, so 1 million is enough for only about 55 questions per minute, and not for 200. **For agents, tokens are mostly the problem,** because with each call the whole chat and all tools are sent again (2.9). What helps?

- **Send less.** Shorter tool results (7.4), fewer tools (7.3), and summarize long chats (6.4). This helps most, and it also saves money
- **Use the prompt cache** (8.7). At Anthropic, tokens that are read from the cache don't count towards the normal limit for input tokens. That is another good reason for a fixed beginning
- **Get a higher level.** With most providers, the limits rise with what you have paid, or you can ask for more
- **Separate the background.** The report for 300 employees can run at night. Otherwise it takes the tokens away from the chats

The limits count for your whole organization, or for a part of it. So a colleague with a test script can slow down your real app. Keep the two apart, for example with projects or workspaces that have limits of their own.

### How do I keep the number of runs small enough?

**With a fixed number of places. Whoever finds no place waits.** In Python, that is a *semaphore*:

```python
places = asyncio.Semaphore(7)
```

And in `work`, this comes around the loop:

```python
        if places.locked():
            out.put_nowait(
                ("step", "One moment.")
            )
        async with places:
            async for event in events(
                start, chat_id, me
            ):
                out.put_nowait(event)
```

`places.locked()` asks whether all places are taken. So Asha sees that she has to wait, and doesn't think that it is broken. I tried it with 5 places and 20 questions: at no moment were there more than five calls at the provider.

**Why seven?** You calculate it from the limit. 55 questions per minute are possible, and one run takes 8 seconds:

> places = questions per minute × seconds per run ÷ 60 = 55 × 8 ÷ 60 ≈ 7

That is only a first number. Some questions need more tokens than others, so errors with the number 429 still come now and then. For them you have the repeats from 8.1. And if more people ask than the provider allows, the queue only gets longer. So from a certain length on, refuse politely: "Very busy just now. Please try again in a few minutes."

### Why is one copy not enough, and what changes with two?

**One copy is one process. If it fails, nobody can work. But with two, the memory of one copy is no longer enough.** In front of them stands a *load balancer*, which sends each request to one of the copies. So Asha's question can land on copy 1 and her Stop on copy 2:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant U as Asha
    participant A as Copy 1
    participant B as Copy 2
    U->>A: question
    Note over A: running
    U->>B: Stop
    Note over B: knows no run
    B-->>U: stopped: false
    Note over A: still running
```

Everything that several requests must know has to go out of the memory:

| Until now in memory | With several copies |
|---|---|
| The chats (`InMemorySaver`) | PostgreSQL as the checkpointer (6.3) |
| One run per chat | The table `jobs` from 10.6 |
| `busy` after a reload | Ask the same table whether the chat has a line with "working" or "open" |
| Stop | Copy 2 writes the wish into the line of the run. Copy 1 looks there every two seconds |
| 7 places for each copy | With 5 copies, that is 35 at the provider. So divide, or count in one place |

This is exactly the work that LangChain's server takes off your hands. If you need all these lines, calculate honestly whether building it yourself is still cheaper.

### How do all copies know which runs are working?

**Each run in a chat gets a line in the table `jobs` from 10.6, just like a background job.** The difference: the web server takes this job itself at once, because Asha is waiting. Two small additions to the table:

```sql
ALTER TABLE jobs
  ADD COLUMN stop bool DEFAULT false;

CREATE UNIQUE INDEX one_run
  ON jobs (thread_id)
  WHERE status IN ('open', 'working');
```

The second command is a rule for the database: each chat has at most one line that is open or working (8.5). It doesn't matter which copy is asked. Before a run starts, this function writes the line:

```python
LIMIT = 30

def new_run(number, chat_id, me, text):
    with psycopg.connect(DB) as db:
        count = db.execute(
            "SELECT count(*) FROM jobs "
            "WHERE employee_id = %s "
            "AND task <> '' "
            "AND created > now() "
            "- interval '1 hour'",
            (me,),
        ).fetchone()[0]
        if count >= LIMIT:
            raise HTTPException(429)
        new = db.execute(
            "INSERT INTO jobs (number, "
            "thread_id, employee_id, "
            "task, status, seen, tries) "
            "VALUES (%s, %s, %s, %s, "
            "'working', now(), 1) "
            "ON CONFLICT DO NOTHING",
            (number, chat_id, me, text),
        )
        if new.rowcount == 0:
            raise HTTPException(409)
```

- **`count`** is the limit for each person. Otherwise one user with a script can use up the tokens of all the others, and the money, too. 429 means "too many requests"
- **`number`** is the ID that the page gives to each message (8.4). So `Ask` and `Decision` get one more field, `number: str`
- **`rowcount == 0`** means: no line was written. Either the number is already there, because Asha clicked twice, or the chat still has a run

Where do you call it? **In `start_ask`, after the check for open questions and directly before `begin`:**

```python
async def start_ask(
    body: Ask, chat_id: MyChat, me: Me
):
    if await open_ids(chat_id):
        raise HTTPException(409)
    await asyncio.to_thread(
        new_run, body.number,
        chat_id, me, body.text,
    )
    start = {"messages": [
        HumanMessage(body.text)
    ]}
    return begin(
        start, chat_id, me, body.number
    )
```

`to_thread` puts a normal function into a thread. `new_run` uses `psycopg` without `await`. Called directly, it would stop all users while it waits for the database (10.2). `start_decide` does the same, with an empty text, so a yes or no doesn't count towards the limit.

### How does Stop reach the right copy?

**Through the line in the table.** The endpoint only writes down the wish, no matter on which copy it lands:

```python
@app.post("/chats/{chat_id}/stop")
def stop(chat_id: MyChat):
    with psycopg.connect(DB) as db:
        found = db.execute(
            "UPDATE jobs SET stop = true "
            "WHERE thread_id = %s "
            "AND status = 'working'",
            (chat_id,),
        )
        done = found.rowcount == 1
    return {"stopped": done}
```

And each copy looks every two seconds at the lines of its own runs. At the same time it writes the sign of life, as the worker in 10.6 does:

```python
def look(chats):
    with psycopg.connect(DB) as db:
        rows = db.execute(
            "UPDATE jobs "
            "SET seen = now() "
            "WHERE thread_id = ANY(%s) "
            "AND status = 'working' "
            "RETURNING thread_id, stop",
            (chats,),
        ).fetchall()
    return [
        id for id, stop in rows if stop
    ]

async def watch():
    while True:
        await asyncio.sleep(2)
        try:
            ids = await asyncio.to_thread(
                look, list(running)
            )
            for id in ids:
                if id in running:
                    running[id].cancel()
        except Exception:
            log.exception("watch")
```

So `running` stays. It holds the tasks of this one copy, because only this copy can cancel them. I tried it with two copies: the question went to the first, Stop to the second, and the run ended within two seconds.

### How many connections does the database allow?

**PostgreSQL normally allows only about 100 at the same time, so each copy gets a fixed number.** That is a **pool** (6.3), for example with 10 connections.

- Is that enough for 40 runs? Yes. In my test, 40 chats shared only 3 connections, and nobody had to wait noticeably.
- The agent needs the connection only for the short moment when it saves.
- But that isn't true if you hold a connection during the whole run, as with the lock in 9.7.

**The limit.** Calculations are only a beginning. Before the big Monday, let a program play 100 users, with real questions and a small budget. Watch three numbers: how long until the first word, how many errors 429, and how many open connections. Chapter 12 shows how you measure what happens in the runs.

## 10.8 How do I ship a new version while chats are open?

> [!IMPORTANT]
> **🎤 "How do you deploy a new version without breaking running chats?"**
>
> The saved chats are old, but the new code runs on them.
>
> - So I first add and only later remove: a new input gets a default, and an old tool stays until no open run needs it.
> - Before I take out an approval, I finish the open ones, because otherwise a booking can run even after a no.
> - And I do a graceful shutdown: no new requests, each run finishes its current step and saves, and a worker continues it.

**The problem.** On Tuesday you improve a tool and put the new version online. In the database are 5,000 chats, and 12 of them wait for an approval. Which version do they use? **The new one, at once.** LangGraph saves the state of a chat, but not the code.

**An everyday example.** A company gets a new form for holiday requests. In the tray there are still twelve old ones. If the new form has one more box, everybody can still work with the old ones. But if nobody knows the old form any more, they are left lying there.

**Now the technical part.** I let a run stop at an approval for `book_day`. Then I changed the code, and only then came the answer:

| Change | What happened after the answer? |
|---|---|
| The tool has a new input with a default | Works |
| A new hook or a new state field | Works |
| The tool has a new name | The yes came to nothing. The model got "not a valid tool" |
| An input has a new name | The yes came to nothing. The model got an error |
| **The approval was taken out** | **The day was booked, even after a "no"** |

The last line is dangerous. The waiting tool call was saved. In the new code, nothing stopped it any more, and nobody read the "no". There was no error. **So before you take out or change an approval, finish all open ones,** or refuse them while the old code is still running (9.7).

For everything else, there is a simple rule: **first add, later remove.** You want to call `book_day` by the name `book_leave`? During the change, old and new copies run side by side for a few minutes. So a yes can land on an old copy, which doesn't know the new name. That is why you need three small steps:

1. **The new version knows both names,** but the model still sees only the old one. You hide the new one with a `wrap` hook (9.8)
2. **When all copies have it,** the next version shows the model the new name and hides the old one. If something goes wrong, you can go back to step 1, because it knows both
3. **When no open run uses the old name any more,** you delete it

A finished chat in which an old tool was used is no problem. That is only text for the model.

Be careful with prompts, too. A new prompt also counts at once for all old chats. That is mostly what you want. But if a rule is only meant for new chats, write into the state at the beginning which version a chat has, and ask for it in the code.

### How does the old server stop cleanly?

**It takes no new requests, lets each run finish its current step, saves, and only then ends.** This is called a **graceful shutdown**. Three parts work together here, and the order is important:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant P as Platform
    participant V as uvicorn
    participant A as Your app
    P->>V: please end
    Note over V: nothing new
    Note over V: streams: 5 s
    V->>A: your turn
    Note over A: no new steps
    Note over A: step ends, saved
    A-->>V: finished
    V-->>P: ended
```

The signal is called `SIGTERM` (8.5). Look at the boxes of uvicorn: it takes nothing new, but it gives the open streams their time. **uvicorn first waits until all open streams are finished, and only then does it call your code.** If Asha is just watching a long answer, your code would come much too late. That is what the option `--timeout-graceful-shutdown 5` in the `Dockerfile` is for: after five seconds, uvicorn closes the streams.

Now your code. `RunControl` is the switch from 8.5 that says to all runs "no new steps":

```python
from contextlib import asynccontextmanager
from langgraph.runtime import RunControl

control = RunControl()

@asynccontextmanager
async def life(app):
    watcher = asyncio.create_task(watch())
    yield
    control.request_drain("restart")
    await asyncio.gather(
        *running.values(),
        return_exceptions=True,
    )
    watcher.cancel()

app = FastAPI(lifespan=life)
```

- **`life`** is called by FastAPI at the start and at the end. Before the `yield` stands what should happen at the start. Here, `watch` from 10.7 begins. After the `yield` stands what happens at the end. `@asynccontextmanager` is the form that FastAPI wants for that
- **`gather`** waits until all runs of this copy have stopped
- **The last line** replaces `app = FastAPI()` from 10.3

### What do the three main functions look like in the end?

**They get the number of the run, and the switch.** Here they are in their last version. In `events`, only the beginning changes:

```python
async def events(
    start, chat_id, me, number
):
    async for part in agent.astream(
        start,
        {**chat(chat_id),
         "metadata": {"number": number}},
        control=control,
        durability="sync",
        # the rest stays as in 10.3
```

`metadata` is the small note from 8.5: it says which question a saved step belongs to. `durability="sync"` saves each step before the next one begins (8.5). `begin` loses its check with `running`, because the database does that now:

```python
def begin(start, chat_id, me, number):
    out = asyncio.Queue()
    task = asyncio.create_task(work(
        start, chat_id, me, out, number
    ))
    running[chat_id] = task

    def clean_up(_):
        if running[chat_id] is task:
            del running[chat_id]
        out.put_nowait(("closed", ""))

    task.add_done_callback(clean_up)
    return out
```

And `work` now also writes down how the run ended:

```python
from langgraph.errors import GraphDrained

async def work(
    start, chat_id, me, out, number
):
    status = "done"
    try:
        if places.locked():
            out.put_nowait(
                ("step", "One moment.")
            )
        async with places:
            async for event in events(
                start, chat_id, me, number
            ):
                out.put_nowait(event)
    except GraphDrained:
        status = "open"
    except asyncio.CancelledError:
        status = "stopped"
        out.put_nowait(("stopped", ""))
        raise
    except Exception:
        status = "failed"
        log.exception("run failed")
        out.put_nowait(("error", ""))
    finally:
        await asyncio.to_thread(
            update, number, 1, status
        )
```

`GraphDrained` comes when the switch has stopped a run. Then the line gets the status "open" again. That is the whole trick, as you see in a moment. `update` is the function from 10.6, and 1 is the first try.

### Who continues the run?

**The worker from 10.6. For it, this is simply an open job.** It takes the line, and `finish` continues the run with `None` from the last saved step. That works in both cases:

| How did the server end? | The line in `jobs` | When does the worker take it? |
|---|---|---|
| Cleanly | "open" | At once |
| Crash, or killed by the platform | "working", but without a new sign of life | After two minutes |

One line is new in `finish`. A yes or no has an empty text, and it must never start as a new question:

```python
    if last != number:
        if not text:
            return
        # the rest stays as in 8.5
```

Then the line is closed and the question is still open in the chat. So the page shows it again, and Asha decides again. (So for a chat, let `tell` say "There is news in your chat", and not "Your job is done".)

I tried both with real processes and PostgreSQL.

- After a normal stop signal, the worker continued at once, and the finished tool didn't run again.
- After a hard kill in the middle of a tool, it took the line when the sign of life was old enough, and this tool ran a second time. So here, too, it needs a key.
- Asha's page saw only a stream without `end`. It loads the saved chat, sees `busy`, and waits for the answer, as in 10.5.

One rare case is left out: Asha clicks Stop, and the server crashes before it has looked. Then the worker should only close the line, and not continue.

**The workers need the switch, too.** Otherwise each new version interrupts their long jobs, and each time costs one of the three tries.

Everything together must be quicker than your platform. Kubernetes, for example, normally waits 30 seconds after the signal, and then it kills the process. So: five seconds for the streams, and the rest for the current step. If a step takes longer, that is the second line in the table above.

**And start the new copy before you stop the old one.** As soon as the new one says yes at `/ready` (10.4), it gets the new questions, and then the old one may go.

### The whole app at a glance

| Part | What does it do? | Where? |
|---|---|---|
| `who`, `my_chat` | Login, own chat | 10.3 |
| `start_ask`, `start_decide` | Check open questions, prepare the input | 10.5, 10.7 |
| `new_run` | Limit, one run per chat, line in the table | 10.7 |
| `begin`, `work` | Start the run, write down how it ended | 10.8 |
| `events`, `checked` | Turn the agent's pieces into events, check them | 10.3, 10.8 |
| `ask`, `decide` | Only listen and send | 10.5 |
| `show` | The saved chat | 10.3 |
| `stop`, `watch` | Write down the wish, and carry it out | 10.7 |
| `take_one`, `do` | The worker: long jobs and interrupted chats | 10.6 |
| `life` | Clean end | 10.8 |

**The limit.** That a chat continues without an error doesn't mean that the answers are still good. A new prompt or a new model can change a lot. How you check that *before* you ship it is in Chapter 12.

## What to remember

- Streaming makes nothing faster, but the user sees something at once. `messages` gives words, `updates` gives steps, `custom` gives your own messages
- A check at the exit comes too late for a stream. Check each sentence, or show only the steps and then the checked text
- In a web server with many users, take `ainvoke` or `astream`. A normal `invoke` inside an async function stops the server for everybody
- Before the agent starts, two questions: who is it, and is this their chat? Both are answered by your server, never by the page
- An approval needs two requests. In between, no connection stays open
- The run is a task of its own, and the page only listens. A closed page changes nothing. Stop is a request of its own, and it takes nothing back
- While a question from the agent is open, no new message goes to the agent
- In one chat, only one run at a time. Otherwise messages get lost without an error
- Long work goes into a table, and workers fetch it. The same workers also continue chats that a restart has interrupted
- Count the tokens per minute first, and calculate the number of places from that. With several copies, nothing important may be only in memory
- New code runs on old chats. First add, later remove. And never take out an approval while one is open

## Check yourself

<details>
<summary>1. Your check at the exit replaces bad answers, and all tests with invoke are fine. Online, a user still sees a bad sentence. Why?</summary>

Online the answer is streamed. The words go out while the model is writing, and the check runs only after that. In the saved chat is the good text, but the user has already read the other one. Check sentence by sentence before you send, or show only the steps and then the checked text.

</details>

<details>
<summary>2. Your server answers nobody for 20 seconds as soon as one user asks a long question. The endpoint is an async def. Where do you look first?</summary>

For something that waits without `await`: `agent.invoke` instead of `await agent.ainvoke`, or an async tool with a normal database or web call in it. Then the event loop stands still, and with it all users.

</details>

<details>
<summary>3. Asha clicks Stop while the agent is booking. Your page says "Cancelled". What is wrong with that?</summary>

The booking may have gone through. A normal tool even runs to its end. In the chat there is only a tool call without a result. So the page should say "Stopped. Please check your bookings", the tool needs a key, and with the next question the model must look first. If it was after an approval, the question may even still be open.

</details>

<details>
<summary>4. You start a second copy of your server. Suddenly, Stop works only sometimes. Why?</summary>

The list of running tasks is in the memory of one copy. If the Stop request lands on the other copy, it finds nothing there. The wish to stop must go to a place that both can see, for example into the line of the run in the database.

</details>

<details>
<summary>5. You have 5,000 requests per minute and need only 600. Still you get the error 429. What can it be?</summary>

The tokens per minute. An agent sends the whole chat and all tools with each call. 600 calls with 6,000 tokens are 3.6 million per minute. Send less, use the prompt cache, limit the runs at the same time, or ask for a higher limit.

</details>

<details>
<summary>6. The team decides that bookings no longer need an approval. What do you do before the new version goes online?</summary>

Finish or refuse all open approvals with the old code. Otherwise the saved tool calls simply run in the new version, even if somebody answers "no".

</details>

## How this chapter was checked

**Run on 1 January 2027** with LangChain 1.7.1, `langchain-core` 1.9.8, `langchain-openai` 1.8.11, LangGraph 1.3.6, `langgraph-checkpoint-postgres` 3.3.1, FastAPI 0.170.9, uvicorn 0.58.0, PostgreSQL 16 and Python 3.13. For LangChain's server: `langgraph-cli` 0.5.2 and `langgraph-api` 0.20.7 with `langgraph dev`. A small practice server on my own computer played OpenAI, word by word. **No request went to a real provider.** So the answers of the model were prepared. Real were:

- all Python code of this chapter, and the pieces that came in each stream mode
- the small checking model in the stream, the check that came too late, and the personal data
- the times with ten, 20 and 100 users. They were measured on one computer with 4 cores and short answers. Yours will be different, but the order will be the same
- the web app: without a login, with a strange chat, with an approval in a second request, with an error in the middle, with a sentence that the check stops, and with a model that breaks off and is asked again
- stopping at three moments, the closed page (in the version of 10.3 and of 10.5), a yes with Stop afterwards, a new message while a question is open, two questions from the agent at once, two questions at the same moment, and all four settings of LangChain's server
- five workers with 21 jobs, a worker that was killed in the middle, a short error in the sign of life, 40 chats with 3 connections, and the five places
- the table of changes in 10.8
- two copies of the whole app as real processes with PostgreSQL: Stop on the other copy, a normal restart, and a hard kill, each time with the worker afterwards. Here the page was closed after one second instead of five, and I made the sign of life older by hand instead of waiting two minutes

What I could **not** test: LangChain's cloud and its server with PostgreSQL and Redis, the webhook at the end of a run (the test server refuses addresses on the same computer), the `Dockerfile`, Kubernetes, Amazon's AgentCore, a proxy, a real load with 1,000 users, and the real limits of a provider.

**Read in the official sources:** the stream modes and that event streaming is outdated, how LangChain's server is built and what it needs, the four settings for two messages, the sign-in there, the prices, FastAPI's threads and events, the number of threads, `SKIP LOCKED`, the 100 connections, Python's debug mode for async, Amazon's page on AgentCore, the limits of OpenAI and Anthropic, and the two health checks.

**My own advice, not an official rule:** the three ways for checking a stream, the four kinds of events, the run as a task with a queue, the table `jobs` with its two minutes and three tries, the formula for the places, the three steps for a new name, the choice of `enqueue` or `reject` for bookings, the order of the limits, and "first add, later remove" for tools. For steps and state fields, LangChain's page says the same.

**This gets old quickly:** the prices and plans, the limits of the providers, and the settings of LangChain's server. Look at their pages before you build.

## Sources

- LangChain: [Streaming](https://docs.langchain.com/oss/python/langchain/streaming) · [Event streaming (outdated)](https://docs.langchain.com/oss/python/langchain/event-streaming) · [Rate limits for models](https://docs.langchain.com/oss/python/langchain/models) · [Chat pages](https://docs.langchain.com/oss/python/langchain/ui) · [Join a stream again](https://docs.langchain.com/oss/python/langchain/frontend/join-rejoin)
- LangGraph: [Streaming](https://docs.langchain.com/oss/python/langgraph/streaming) · [New code with old chats](https://docs.langchain.com/oss/python/langgraph/backward-compatibility) · [Stopping cleanly](https://docs.langchain.com/oss/python/langgraph/fault-tolerance)
- LangChain's server: [How it works](https://docs.langchain.com/langsmith/agent-server) · [Where it runs](https://docs.langchain.com/langsmith/deploy-overview) · [On your own servers](https://docs.langchain.com/langsmith/deploy-standalone-server) · [Two messages](https://docs.langchain.com/langsmith/double-texting) · [Stopping a run](https://docs.langchain.com/langsmith/cancel-run) · [Background](https://docs.langchain.com/langsmith/background-run) · [Timed runs](https://docs.langchain.com/langsmith/cron-jobs) · [Webhooks](https://docs.langchain.com/langsmith/use-webhooks) · [Sign-in](https://docs.langchain.com/langsmith/custom-auth) · [Prices](https://www.langchain.com/pricing)
- FastAPI and Python: [Server-sent events](https://fastapi.tiangolo.com/tutorial/server-sent-events/) · [Async](https://fastapi.tiangolo.com/async/) · [Background tasks](https://fastapi.tiangolo.com/tutorial/background-tasks/) · [Docker](https://fastapi.tiangolo.com/deployment/docker/) · [Threads in Starlette](https://starlette.dev/threadpool/) · [Debug mode for async](https://docs.python.org/3/library/asyncio-dev.html) · [Threads in Python](https://docs.python.org/3/library/concurrent.futures.html) · [uvicorn settings](https://uvicorn.dev/settings/) · [EventSource](https://developer.mozilla.org/en-US/docs/Web/API/EventSource)
- Limits and operation: [Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html) · [OpenAI](https://developers.openai.com/api/docs/guides/rate-limits) · [Anthropic](https://platform.claude.com/docs/en/api/rate-limits) · [PostgreSQL connections](https://www.postgresql.org/docs/current/runtime-config-connection.html) · [PostgreSQL SKIP LOCKED](https://www.postgresql.org/docs/current/sql-select.html) · [Kubernetes probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/) · [Kubernetes, ending a pod](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
