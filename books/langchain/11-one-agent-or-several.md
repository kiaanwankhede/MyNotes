# Chapter 11: One agent or several? (multi-agent and LangGraph)

*Until now, one agent did everything, and the model chose the order. This chapter shows the two ways beyond that: you fix the order yourself with a graph, or you share the work between several agents. And it shows when you need neither.*

*Short on time? Read the eight 🎤 answers, 11.1, the first table in 11.2, the two pictures in 11.5, and the decision picture in 11.8.*

> [!NOTE]
> You need tools and `create_agent` (Chapter 4), the state with its own fields and the reducer `add` (6.5), and the approval (9.6). The answers of the model come from a small practice server on my computer, as before. `model` is always the same: `init_chat_model("openai:gpt-6.1-sol")`. `Context` comes from 4.7, and `chat("chat-1")` from 6.2. Asha is employee E17, Ben is E21.

## 11.1 Do I need more than one?

> [!IMPORTANT]
> **🎤 "When do you use several agents instead of one?"**
>
> I start with one.
>
> - One agent with good tools is cheaper, and I can find mistakes more easily.
> - I split only for a clear reason: too much text for one chat, different teams that own their parts, or independent work that can run at the same time. Different access rights can be a reason, too.
> - A list of job titles is no reason.
> - Each new agent costs tokens, and facts get lost when one agent hands work to another.

**The problem.** Your leave agent works well. Now payroll wants to join, then IT, then travel. Somebody in the meeting says: "Then we build a multi-agent system!" Do you need that? **Mostly not. One agent with good tools is enough for most tasks.** LangChain's own page says the same: not every complex task needs several agents, and one agent with the right tools and prompt can often reach similar results.

**An everyday example.** You renovate your kitchen. If you paint one wall, you do it yourself. If you hire a painter, an electrician and a plumber, each one is better at their part. But now you must explain everything three times, one of them forgets what you said, and you pay three people. For one wall, that is silly. For a whole house, it is right.

**Now the technical part.** What is "several agents", technically? **Several agent loops, each with its own system prompt, its own tools, and its own list of messages.** The last one is the important one. Two agents don't know what the other one knows. Everything must be handed over as text.

That gives you the real reasons for it:

| Reason | How do you notice it? |
|---|---|
| Too much text in one chat | One part of the work reads 40 pages, and the rest doesn't need them |
| Work at the same time | Three searches that don't need each other |
| Different teams | Payroll wants to change its part without asking you |
| Different rights | One part may see salaries, the other one not |

And these are not good reasons, although you hear them often:

- **"Each job title needs an agent."** A "manager agent", a "planner agent" and a "writer agent" look like a company. But a role is only a sentence in a prompt. If all three need the same information, you only hand the same text around and lose some of it each time. (One exception is a checker with a fresh look, 11.4)
- **"Our agent gives bad answers."** Then find out why first. A bad tool description is still bad when a second agent uses it
- **"There are several steps."** One agent can do several steps. And if the steps are always the same, you need a graph, not more agents (11.2)
- **"We have many tools."** Try the ways from 7.3 first: offer fewer tools for each question, or let the agent search for them

### What does it cost?

**Many more tokens.** Anthropic has measured it in its own systems: several agents typically use three to ten times as many tokens as one agent for the same task. It also reports teams that worked for months on a large multi-agent system, and then reached the same result with a better prompt for one agent.

Why so much? Each agent needs its own instructions and its own background. The results are written once by one agent, and read again by the other. And there are more calls.

The second price is mistakes between the agents. Two agents decide something without knowing about each other: one plans the trip by train, the other one books a car park at the airport. So a simple rule helps:

> **Reading can be shared. Deciding and writing should stay in one place.**

Three agents can search in three places without harming each other. But three agents that each write one part of the same contract will produce a contract that contradicts itself. This rule is my summary.

- Behind it are reports from two companies: Anthropic's search system, which runs well with many agents, and two texts by Cognition, the company behind the coding agent Devin.
- The first one (2025) warns against agents that decide next to each other.
- The second one (2026) says what works by now: several agents think along, but only one writes.

### In which order do I try things?

**From the simple to the complicated, and you stop as soon as it works:**

1. **One agent, better prompt and better tools** (4.5 and 4.6)
2. **A fixed order in code or in a graph,** if the steps are always the same (11.2 and 11.3)
3. **One agent that sees only what it needs:** fewer tools for each question (7.3), or guides that it loads when needed (11.7)
4. **Several agents** (11.4 to 11.6)

Before and after each step, you measure with the same test questions. How you do that is in Chapter 12. Without measuring, you only know that the new version is more complicated.

**The limit.** There is no fixed number like "from 20 tools on, you need two agents". Anthropic mentions 20 tools as a point where many agents begin to choose badly. Take it as a reason to look, not as a rule.

## 11.2 What if the steps are always the same?

> [!IMPORTANT]
> **🎤 "When do you use LangGraph instead of an agent?"**
>
> When I know the steps in advance.
>
> - In a normal agent, the model decides what comes next. In a graph, I decide it: nodes do the work, edges say what comes next, and a shared state carries the data.
> - A node can be normal code, one model call, or a whole agent.
> - Compared with plain Python, a graph also saves its progress. So it can wait for a person or go on after a restart.
> - If I need none of that, plain Python is enough.

**The problem.** Each leave request goes the same way: find the day, check the days left, find a person who covers, book. You could give these steps to an agent as four tools. Nearly always, it does everything in the right order. And once it books without checking. How do you prevent that? **You take the order away from the model and write it down yourself.** That is a graph.

**An everyday example.** An agent is like a taxi driver: you say where you want to go, and the driver chooses the way. A graph is like a tram: the rails are fixed, and there are switches at a few places. The tram can't forget a stop. But it can't drive around a hole in the road either.

**Now the technical part.** **LangGraph** is a Python library from the makers of LangChain. It runs such graphs. You already use it: `create_agent`, the checkpointer and `interrupt` are built on it (1.3). A graph has three parts:

| Part | What is it? | In our example |
|---|---|---|
| State | A dictionary with the data of this run | The day, the days left, the answer |
| Node | A function that does one step | "Check the days" |
| Edge | The arrow to the next step | After "check" comes "find cover" |

This is the plan that we build:

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A([START]) --> B["<b>read</b><br/>which day?"]
    B --> C["<b>check</b><br/>days left?"]
    C -->|yes| D["<b>find_cover</b><br/>an agent"]
    C -->|no| F["<b>refuse</b>"]
    D -->|found| E["<b>book</b>"]
    D -->|nobody| F
    E --> G([END])
    F --> G
```

### First the state

**The state is the form that goes from step to step, and each step fills in something.** You describe it with a `TypedDict`, a dictionary with fixed names, as in 6.5:

```python
from typing import TypedDict

class Request(TypedDict):
    employee_id: str
    text: str
    day: str
    days_left: int
    cover: str | None
    answer: str
```

### Then the nodes

**A node is a normal function. It gets the whole state and gives back only what is new.** Our first node uses the model, because only a model can read "the first Friday in March". It is one single call with a fixed form (3.3). The model doesn't know today's date, so we tell it:

```python
from datetime import date
from pydantic import BaseModel

class Day(BaseModel):
    day: date

def read(state: Request):
    reader = model.with_structured_output(
        Day
    )
    reply = reader.invoke(
        f"Today is {date.today()}. "
        + state["text"]
    )
    return {"day": str(reply.day)}
```

Notice `day: date`, not `str`. Otherwise the model could write "5 March", and a later comparison with "2027-03-05" would fail silently. And if no day is in the text at all? Then you allow `None`, as in 3.2, and add a way that asks Asha for it. I leave it out here, so that the plan stays small.

The second node needs no model at all. It is simple code, so it costs nothing, and it does the same each time. `DAYS` stands for your database here:

```python
DAYS = {"E17": 3, "E21": 0}

def check(state: Request):
    left = DAYS[state["employee_id"]]
    return {"days_left": left}
```

The third node is **a whole agent as one step**. To find a person who covers, you don't know in advance how often you have to look: in the calendar, perhaps in the list of holidays, then again. That is work for an agent.

- But it only gets this one part.
- It answers in a fixed form with `ProviderStrategy` (4.9), and the form allows "nobody".

Otherwise the sentence "Nobody is free" would be booked as a name:

```python
class Cover(BaseModel):
    """name: null if nobody is free."""
    name: str | None

cover_agent = create_agent(
    model,
    tools=[team_calendar],
    system_prompt=(
        "Find one person who can cover."
    ),
    response_format=ProviderStrategy(
        Cover
    ),
)

def find_cover(state: Request):
    result = cover_agent.invoke({
        "messages": [HumanMessage(
            f"Who is free? {state['day']}"
        )]
    })
    reply = result["structured_response"]
    return {"cover": reply.name}
```

(`team_calendar` is a normal tool that says who is there on a day.) The last two are short:

```python
def book(state: Request):
    return {"answer":
        f"Booked: {state['day']}. "
        f"{state['cover']} covers for you."
    }

def refuse(state: Request):
    if state["days_left"] < 1:
        why = "You have no days left."
    else:
        why = "Nobody can cover for you."
    return {"answer": why}
```

In a real system, `book` writes into the database with a key, as in 8.4, so that a repeated step doesn't book twice.

### And now the edges

**With the edges you say what comes next.** A normal edge always goes the same way. A **conditional edge** asks a small function first, and this function returns the name of the next node. We need two of them: are there enough days, and was somebody found?

```python
from typing import Literal
from langgraph.graph import (
    StateGraph, START, END,
)

def enough(
    state: Request,
) -> Literal["find_cover", "refuse"]:
    if state["days_left"] >= 1:
        return "find_cover"
    return "refuse"

def found(
    state: Request,
) -> Literal["book", "refuse"]:
    if state["cover"]:
        return "book"
    return "refuse"

plan = StateGraph(Request)
plan.add_node(read)
plan.add_node(check)
plan.add_node(find_cover)
plan.add_node(book)
plan.add_node(refuse)

plan.add_edge(START, "read")
plan.add_edge("read", "check")
plan.add_conditional_edges("check", enough)
plan.add_conditional_edges(
    "find_cover", found
)
plan.add_edge("book", END)
plan.add_edge("refuse", END)

graph = plan.compile()
```

- **`StateGraph(Request)`** is the empty plan. It knows which fields there are
- **`add_node(read)`** adds a step. Its name is the name of the function
- **`START` and `END`** are the entrance and the exit
- **`compile()`** checks the plan and makes it runnable. After that, the graph has the methods that you know from the agent: `invoke`, `stream`, `ainvoke`. With `print(graph.get_graph().draw_mermaid())` you get it as a drawing

Now we send two requests through it. In the stream you see each step, as in 10.1:

```python
for me in ["E17", "E21"]:
    print(me)
    for part in graph.stream(
        {"employee_id": me,
         "text": "5 March, please"},
        stream_mode="updates",
        version="v2",
    ):
        print(" ", part["data"])
```

```output
E17
  {'read': {'day': '2027-03-05'}}
  {'check': {'days_left': 3}}
  {'find_cover': {'cover': 'Ben Roy'}}
  {'book': {'answer': 'Booked: 2027-03-05. Ben Roy covers for you.'}}
E21
  {'read': {'day': '2027-03-05'}}
  {'check': {'days_left': 0}}
  {'refuse': {'answer': 'You have no days left.'}}
```

For E21, the agent and the booking were never reached. No prompt had to say "please check first". There is simply no way from `read` to `book` that doesn't go through `check`.

Count the model calls, too: for E21 it was one. An agent with four tools would need a call before and after each round of tools.

### Chain, agent, graph or plain Python: when which?

**Ask two questions: who decides the order, and does the run have to wait?**

| What? | Who decides the order? | Take it when |
|---|---|---|
| Plain Python | You | It runs in seconds and never waits |
| Chain (2.7) | You, in a straight line | Prompt, model, parser. No "if" |
| Agent | The model | You don't know the steps in advance |
| Graph | You, with branches | The order is fixed, and the run must wait, save or repeat |

To be honest: our graph up to here doesn't need LangGraph. Five functions and one `if` would do the same. The graph pays off when the run must be *saved*: two days of waiting for the boss, a restart in the middle, a failed step that should run again alone. In plain Python, you would have to build all of this yourself. That comes in 11.3.

And compared with an agent? An agent can wait and be saved, too (9.6). What it can't do is guarantee the order.

### What goes wrong at the beginning?

**Mostly a wrong name, and not every wrong name gives an error.** I tried five mistakes:

| Mistake | What happens? |
|---|---|
| An edge goes to a node that doesn't exist | Clear error in `compile()` |
| No edge from `START` | Clear error in `compile()` |
| A node reads a field that nobody has filled | `KeyError` while it runs |
| A node that no edge leads to | **No error.** It never runs |
| A node returns a field that isn't in the state | **No error.** The value is gone |

The last line costs the most time. You write `{"days": 3}` instead of `{"days_left": 3}`, and the value disappears silently. And the state doesn't check types either: I wrote a text into a field for a number, and it was accepted.

### And the agent itself? Is it a graph, too?

**Yes. `create_agent` builds a graph with two nodes and an arrow back.** You can write it yourself in a few lines. It is a popular task in interviews:

```python
from langgraph.graph import MessagesState
from langgraph.prebuilt import (
    ToolNode, tools_condition,
)

tools = [team_calendar]

def call_model(state: MessagesState):
    ready = model.bind_tools(tools)
    chat = state["messages"]
    answer = ready.invoke(chat)
    return {"messages": [answer]}

loop = StateGraph(MessagesState)
loop.add_node("model", call_model)
loop.add_node("tools", ToolNode(tools))
loop.add_edge(START, "model")
loop.add_conditional_edges(
    "model", tools_condition
)
loop.add_edge("tools", "model")
my_agent = loop.compile()
```

- **`bind_tools`** tells the model which tools there are, as in your own loop in 4.2
- **`MessagesState`** is a ready state with one field, `messages`. Its reducer adds new messages to the list
- **`ToolNode`** runs all tools that the model has asked for, and writes their results
- **`tools_condition`** looks at the last message. Does it contain tool calls? Then go to `"tools"`, otherwise to the end
- **`add_edge("tools", "model")`** is the arrow back. It makes the graph a loop

So why do we use `create_agent`? Because it brings middleware, a fixed form for the answer, and much more with it. Write the loop yourself only if you need a step in it that no middleware can do.

**The limit.** A graph can do only what you have drawn. If Asha writes "book 5 March, and where is my payslip?", our tram has no rails for the second part. For open questions, an agent stays the better choice. Many systems are a mixture, like ours: a graph outside, and an agent inside one step. The other way round works, too: an agent that has a graph as a tool.

## 11.3 What if two steps run at once, or one has to wait?

> [!IMPORTANT]
> **🎤 "How do you build a workflow that waits two days for a person?"**
>
> With LangGraph's `interrupt` and a checkpointer.
>
> - The node calls `interrupt` with the question, the state is saved in the database, and the program is free.
> - Two days later I continue the same thread with `Command(resume=...)`, even from another server.
> - One trap: the node then starts again from its first line.
> - So I send no mail inside the graph. My server sends it as soon as the graph has stopped, and each answer belongs to exactly one question.

**The problem.** The real leave request is longer. Two things must be checked: the days left, and whether there is a software release on that day, because then everybody is needed. Then the boss has to agree, and the boss answers on Thursday. How do you do that? **With three things: two arrows for steps at the same time, a pause that is saved, and an arrow back for "please try again".**

**An everyday example.** You apply for a building permit. The office sends your plan to the fire department and to the water company at the same time. It waits for both answers, and only then the file goes to the boss. The file lies on the boss's desk for two weeks. Nobody stands next to it and waits. Somebody picks it up when the signature is there.

**Now the technical part.** This is the larger plan:

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A["<b>read</b>"] --> B["<b>check_days</b>"]
    A --> C["<b>check_team</b>"]
    B --> D["<b>decide</b>"]
    C --> D
    D -->|problem| R["<b>refuse</b>"]
    D -->|fine| F["<b>find_cover</b>"]
    F -->|nobody| R
    F -->|found| W["<b>ask_boss</b><br/>waits"]
    W -->|other| F
    W -->|yes| K["<b>book</b>"]
    W -->|no| R
```

### How do two steps run at the same time?

**You draw two edges from the same point.** `read` leads to `check_days` and to `check_team`, so both start together. In my test with two steps of half a second each, the two needed 0.5 seconds together, not one.

But now two steps write into the state at the same time. In 6.5 you saw what happens then: an error, because LangGraph can't know which value is right. The way out is the same as there, a reducer. We collect the problems in a list, and `add` joins the lists:

```python
from operator import add
from typing import Annotated

class Request(TypedDict):
    employee_id: str
    text: str
    day: str
    problems: Annotated[list[str], add]
    cover: str | None
    tried: Annotated[list[str], add]
    boss: str
    answer: str
```

(`tried` comes later, in the loop.) The two checks write something only if there is a problem:

```python
RELEASES = ["2027-03-12"]

def check_days(state: Request):
    if DAYS[state["employee_id"]] < 1:
        return {"problems":
            ["You have no days left."]}
    return {}

def check_team(state: Request):
    if state["day"] in RELEASES:
        return {"problems":
            ["There is a release."]}
    return {}
```

In a good case, nobody writes into `problems`. Doesn't that give the `KeyError` from 11.2? **No. A list, a text or a number with a reducer begins empty,** here with an empty list.

After that, one step must wait for both. And it decides where to go:

```python
from langgraph.types import Command

def decide(state: Request) -> Command[
    Literal["find_cover", "refuse"]
]:
    if state["problems"]:
        return Command(goto="refuse")
    return Command(goto="find_cover")
```

Here the node itself says where to go, with **`Command(goto=...)`**.

- You know `Command` from 6.5, where a tool used it to change the state. It can do both: change the state and choose the next node. So you need no conditional edge.
- Both ways are right: take `Command` if the node has to think about the way anyway, and the conditional edge if you only look at a field.
- The `Literal` behind the arrow says which ways are possible. Without it, the run works in the same way, but the drawing of the graph is missing the arrows.

> [!WARNING]
> **Wait for both steps with one edge, not with two.** Write `add_edge(["check_days", "check_team"], "decide")`, with a list. Otherwise `decide` can run twice.

**Why? Because LangGraph works in rounds.** In each round, all steps run that have received something in the round before. Here both checks run in round 2, and `decide` runs in round 3. So far, two single edges would work, too. But then somebody adds a step behind `check_team`, for example a look at the holidays:

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A["<b>read</b><br/>round 1"] --> B["<b>check_days</b><br/>round 2"]
    A --> C["<b>check_team</b><br/>round 2"]
    C --> H["<b>holidays</b><br/>round 3"]
    B --> D["<b>decide</b><br/>round 3, and again 4"]
    H --> D
```

With two single edges, `decide` starts in round 3, because `check_days` is ready, and it knows only half. In round 4, it starts again. In a booking, that would be two bookings. I tried it. With the list, `decide` waits until all are there.

What if one of two steps fails? With a checkpointer, the finished one is saved. I let one step break off with a network error and called `graph.invoke(None, chat("leave-7"))` again. Only the failed step ran a second time. For short network errors, the graph can also try again by itself: `add_node(check_team, retry_policy=RetryPolicy(max_attempts=3))`. Both are good reasons for a graph.

### How does the graph wait for the boss?

**With the function `interrupt`.** It stops the run, saves everything, and gives your question to the outside. In 9.6, the middleware did this for you before a tool. Here you write it yourself:

```python
from langgraph.types import interrupt

def ask_boss(state: Request):
    reply = interrupt({
        "day": state["day"],
        "cover": state["cover"],
    })
    return {"boss": reply}
```

**One thing surprises everybody: after the pause, the node starts again from its first line.** It doesn't continue at the line where it stopped. Only then `interrupt` gives back the answer instead of pausing. The reason: LangGraph saves the *state* between the nodes. It can't save at which line your Python function was.

So what stands before `interrupt` happens twice. I tried it with a mail in this node: the boss got it twice. **That is why there is no mail in our graph.** Your server sends it as soon as the graph has stopped, before the boss answers.

Couldn't the mail have its own node before this one? Then it would go out only once. But at that time, the question doesn't exist yet, so the mail can't contain its ID. You will see in a moment why you need this ID.

For a similar reason, don't put a `try` with `except Exception` around `interrupt`. Inside, the pause is an exception, and you would catch it.

### How does it go back and try again?

**With an edge to an earlier step, and always with a limit.** The boss can answer "yes", "no" or "other". "Other" means: another person should cover. Then we go back to `find_cover`, until three people were suggested:

```python
def after_boss(state: Request) -> Literal[
    "book", "find_cover", "refuse"
]:
    if state["boss"] == "yes":
        return "book"
    again = len(state["tried"]) < 3
    if state["boss"] == "other" and again:
        return "find_cover"
    return "refuse"
```

`find_cover` must know which names were already there. So it writes each name into `tried`, and gives the list to the agent. But "Not: Ben Roy" is only a request to the model. So the code checks the name, too: is it a person from the team, and is it new?

```python
TEAM = ["Ben Roy", "Mia Lang", "Tom Berg"]

def find_cover(state: Request):
    result = cover_agent.invoke({
        "messages": [HumanMessage(
            f"Who is free? {state['day']} "
            f"Not: {state['tried']}"
        )]
    })
    name = result["structured_response"].name
    if (name not in TEAM
            or name in state["tried"]):
        return {"cover": None, "problems":
            ["Nobody can cover for you."]}
    return {"cover": name, "tried": [name]}

def found(
    state: Request,
) -> Literal["ask_boss", "refuse"]:
    if state["cover"]:
        return "ask_boss"
    return "refuse"
```

The last two steps change a little. `refuse` says the real reason. And `book` **checks the days again**, because two days may have passed:

```python
def refuse(state: Request):
    if state["problems"]:
        why = " ".join(state["problems"])
    elif state["boss"] == "other":
        why = "We found no right cover."
    else:
        why = "Your boss said no."
    return {"answer": why}

def book(state: Request):
    if DAYS[state["employee_id"]] < 1:
        return {"answer":
            "Your last day is used."}
    return {"answer":
        f"Booked: {state['day']}. "
        f"{state['cover']} covers for you."
    }
```

Now we put it together. `read` stays as it was:

```python
plan = StateGraph(Request)
for step in [
    read, check_days, check_team, decide,
    find_cover, ask_boss, book, refuse,
]:
    plan.add_node(step)

plan.add_edge(START, "read")
plan.add_edge("read", "check_days")
plan.add_edge("read", "check_team")
plan.add_edge(
    ["check_days", "check_team"], "decide"
)
plan.add_conditional_edges(
    "find_cover", found
)
plan.add_conditional_edges(
    "ask_boss", after_boss
)
plan.add_edge("book", END)
plan.add_edge("refuse", END)
```

From `decide` there is no `add_edge`. It chooses its way itself. And if the boss says "other" three times, the loop ends, and the answer is no. Without the limit, it could go on forever.

### What happens in the two days?

**Nothing runs. The request lies in the database.**

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant S as Your server
    participant D as Database
    participant B as Boss
    S->>D: saves the request
    S->>B: mail with question ID
    Note over S: ends, free
    Note over D: two days
    B->>S: yes, question ID
    S->>D: loads leave-7
    Note over S: checks again
    Note over S: books
```

So the graph needs a checkpointer that survives a restart, for example the one for PostgreSQL from 6.3. `DB` is its address. And each request gets its own thread ID.

We write one function for both days. It gives something to the graph, either the new request or the answer of the boss. Then it looks: did the graph stop with a question, or is it finished?

```python
from langgraph.checkpoint.postgres import (
    PostgresSaver,
)

def go(data, thread):
    with PostgresSaver.from_conn_string(
        DB
    ) as saver:
        graph = plan.compile(
            checkpointer=saver
        )
        result = graph.invoke(
            data, chat(thread)
        )
    asked = result.get("__interrupt__")
    if asked:
        question = asked[0]
        send_mail(
            question.id, question.value
        )
    else:
        print(result["answer"])

go({"employee_id": "E17",
    "text": "5 March, please"}, "leave-7")
```

This is Tuesday:

```output
mail dc41: {'day': '2027-03-05', 'cover': 'Ben Roy'}
```

`__interrupt__` contains the open question, as in 9.6. It has an **ID**, and this ID goes into the link in the mail.

- (`send_mail` only prints here, and I cut the ID to four characters. Your link needs the whole ID. If I answered with a cut one, LangGraph didn't recognize it as an ID, and the request ended wrongly with "no".)
- On Thursday, the boss clicks. Your server looks up in its own table which thread belongs to the ID (9.7).

Then it sends the answer *to this question*:

```python
def boss_answers(
    thread, question_id, reply
):
    go(Command(
        resume={question_id: reply}
    ), thread)
```

The boss clicks "other". So there is a new suggestion, a new question and a second mail:

```output
mail 3556: {'day': '2027-03-05', 'cover': 'Mia Lang'}
```

Now the boss has two mails. What happens if they click "yes" in the *old* one, with Ben's name? **Nothing is approved. The graph goes on waiting, because this question is no longer open.** Here is the old ID with "yes", and then the new one:

```output
mail 3556: {'day': '2027-03-05', 'cover': 'Mia Lang'}
Booked: 2027-03-05. Mia Lang covers for you.
```

After the click in the old mail, the open question comes back once more, so our small program sends the mail again. With a simple `Command(resume="yes")`, without an ID, this click would have approved Mia. So always send the ID along.

I ran each step as a program of its own, which ended afterwards. Between two steps, nothing was in memory.

Four things are your job. The first two are ready in 9.7:

- **Check who answers.** LangGraph doesn't do it. So the link only opens a page with a login and a button. It doesn't approve by itself, because some mail programs open links on their own to check them
- **Accept each question only once.** If the boss clicks "yes" twice quickly, two programs could continue the same request. So the first click saves the decision in your table, and the second one finds the question closed. In this table you also note whether the mail is out. If the server dies in between, a mail can be missing. So a small job looks for requests that wait without a mail
- **Look again before you book.** Our `book` checks only the days. The release and the cover can have changed, too. And checking and booking belong in one transaction of the database. Otherwise two requests take the same last day
- **Set a deadline.** If the boss never answers, the request waits forever. A small job looks into your table each night, reminds the boss, or asks the deputy

**The limit.** A graph with 30 nodes is as hard to read as a program with 30 jumps. If you can't draw it on one page any more, pack a part of it into a graph of its own and use this one as a single node. And changes are harder than in an agent: while requests are waiting, you can't simply rename a node (10.8).

## 11.4 How does one agent give work to another?

> [!IMPORTANT]
> **🎤 "How do you build a subagent in LangChain?"**
>
> I build a second agent and put it into a tool. The main agent calls this tool like any other one.
>
> - It sees only the description, sends a question, and gets one text back.
> - All the searching in between stays with the subagent, so the main chat stays short.
> - The weak point is the handover: the subagent doesn't see the chat. So I decide exactly what goes in, and I tell it exactly what must come back.

**The problem.** Your agent answers questions about leave. For some of them it has to read the handbook, and then there are 20 pages in the chat. They are sent again with each later call, and the model finds the important things less easily (7.1). How do you get the answer without the 20 pages? **You let a second agent read them, and it returns only the result.** Such a helper is called a **subagent**.

**An everyday example.** You ask a colleague: "Please find out what our contract says about cancelling." The colleague reads for two hours and comes back with three sentences. You don't get the whole pile of paper. But they only know what you told them. If you forgot to say that it is about the contract from *last* year, you get three correct sentences about the wrong contract.

**Now the technical part.** For a subagent, LangChain has no class of its own, and you don't need one. **It is an agent inside a tool.** First the helper:

```python
leave_expert = create_agent(
    model,
    tools=[read_handbook],
    system_prompt=(
        "You know all the rules on leave. "
        "Answer in two sentences. "
        "Name the page."
    ),
)
```

Then the tool around it, and the main agent:

```python
@tool
def ask_leave_expert(question: str) -> str:
    """Answer questions on leave rules."""
    result = leave_expert.invoke({
        "messages": [
            HumanMessage(question)
        ]
    })
    return result["messages"][-1].text

main_agent = create_agent(
    model,
    tools=[
        ask_leave_expert, ask_it_expert
    ],
    system_prompt="You help employees.",
)
```

(`ask_it_expert` is built in the same way for questions about computers.) The main agent doesn't know that an agent is behind the tool. It sees a name and a description, as always.

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant U as Asha
    participant M as Main agent
    participant E as Leave expert
    U->>M: question
    M->>E: short question
    Note over E: reads 20 pages
    E-->>M: two sentences
    M-->>U: answer
```

### What does the subagent get?

**Only the question that the main agent writes.** Nothing else from the chat. Let's look at where that goes wrong. Asha writes: "I work three days a week. How many days of leave do I get?" I printed what reached the expert:

```output
How many days of leave per year?
```

The three days a week are gone. The main agent had shortened the question, and the expert answers correctly for a full-time job: 30 days. For Asha, it is wrong. And nobody notices it, because each of the two did a good job. **This is the most common mistake with several agents.**

You have three ways to hand over more:

| Way | Good | Bad |
|---|---|---|
| A field `facts` in the tool | The chat stays short | The model can still forget something |
| Your code adds fixed data | Always right | Only for data that you know in advance |
| Hand over the whole chat | Nothing gets lost | The expert pays for all of it, too |

Take the first two together. The tool gets a second field, and its description says why. And your code adds what is in your database, here a small table:

```python
STAFF = {"E17": "Germany, permanent"}

@tool
def ask_leave_expert(
    question: str,
    facts: str,
    runtime: ToolRuntime[Context],
) -> str:
    """Answer questions on leave rules.

    The expert can't see the chat.
    facts: all that the user has said
    about their work, for example
    part-time, start date."""
    me = runtime.context.employee_id
    result = leave_expert.invoke({
        "messages": [HumanMessage(
            f"{question}\n"
            f"Our system: {STAFF[me]}\n"
            f"From the chat: {facts}"
        )]
    })
    return result["messages"][-1].text

main_agent = create_agent(
    model,
    tools=[
        ask_leave_expert, ask_it_expert
    ],
    system_prompt="You help employees.",
    context_schema=Context,
)
```

As in 4.7, you call it with `context=Context("E17")`. Now this arrives:

```output
How many days of leave per year?
Our system: Germany, permanent
From the chat: works three days a week
```

With that, the expert can calculate correctly: three fifths of 30, so 18 days.

And what about the ID of the user itself? **It goes along without your help.** The `context` of the main agent was also there in the tools of the subagent in my test, although I didn't pass it on. So the checks in your tools (9.8) work there, too. And you need them there as well, because nobody else checks what a subagent does.

### What comes back?

**Only the last message of the subagent.** What it read, which tools it called, what it wasn't sure about: all of that is gone, unless it is in this last text. So write into the system prompt of the subagent what must be in it: the answer, where it is from, and what is still open. If you need it exactly, give the subagent a fixed form with `response_format` (4.9), and return it as JSON.

### What works differently in a subagent?

**Its limits, its memory, its stream and its costs are separate from the main agent.** I tried it:

| Question | What happens? |
|---|---|
| Does the `recursion_limit` of the main agent count (4.3)? | **No,** not with `create_agent`. It was 12. The subagent made more than 60 model calls, until I stopped it |
| Does it remember the last question? | Normally not. Each call starts empty |
| Do its words appear in the stream? | No, only if you ask for it: `stream(..., subgraphs=True)` |
| Are its tokens in the messages of the main agent? | **No.** The messages showed 60 tokens, but 120 were used |
| Can two run at the same time? | Yes, if the model calls both tools at once |

**The first one is dangerous.** You set a limit for the main agent and think that you are safe. But the subagent can run in circles and cost money. So each subagent gets its own brake. Take `ModelCallLimitMiddleware` from 8.3:

```python
leave_expert = create_agent(
    model,
    tools=[read_handbook],
    system_prompt="You know all the...",
    middleware=[
        ModelCallLimitMiddleware(
            run_limit=6
        )
    ],
)
```

If it reaches the limit, it stops, and your tool returns the sentence "Model call limits exceeded: run limit (6/6)". The main agent reads that and can go on.

- But notice: **the limit counts for each call of the subagent.** In my test, the main agent called it twice, and so it made 12 calls.
- So give the main agent a limit, too. The most that one question can cost is then the main limit, plus the number of calls to the expert times 6.

**The tokens** you count with `get_usage_metadata_callback` from 8.6. It also saw the calls of the subagent in my test. If you add up only the messages, your bill looks half as high as it is.

**That it is quiet in the stream** is mostly good. The user shouldn't see what the experts say to each other. But the page is silent for a long time. So let the tool send a short message with `runtime.stream_writer` (10.1): "I am asking the leave expert."

**If the subagent fails,** the error comes out of your tool, and then the whole agent stops (5.1). Catch the errors that you know, and return a sentence: "The leave expert can't be reached at the moment."

### What if the subagent needs an approval?

**It works, also through two levels.** I gave a subagent the tool `book_day` with an approval from 9.6. The question appeared at the main agent, and after the yes the booking was made once. Only the main agent needs a checkpointer for it.

But the rule from 11.3 also applies here: **your tool starts again from its first line.** What stands in `ask_leave_expert` before the `invoke`, runs twice. In the subagent, the finished steps aren't repeated. Only the step that was waiting starts again. So the model calls before it aren't paid twice. They were saved together with the run of the main agent.

### Can a second agent check the work of the first?

**Yes, and it is one of the best uses of a second agent.** One agent writes an offer, and another one only reads it and looks for mistakes.

- Let the checker start without the chat of the first one. It gets only the result and the rules.
- That sounds wrong after all that you have read about lost facts, but here it helps: the checker doesn't know the excuses, so it looks at what is really written there.

The company Cognition reports this from its own coding agent. Its checker finds two mistakes per change on average, although the same model wrote the code. The one who wrote it then decides what to correct, because only it knows the whole chat. So there is still only one that writes.

If a rule can be checked in code, take code (9.3). It is cheaper and always looks.

### And if I have very many experts?

**Then take one tool for all of them, `task(agent_name, description)`.** With fewer than ten experts, you can put the list of names into the prompt. With more, LangChain's page recommends a second tool with which the main agent looks for the right expert, for example `search_agents`. Deep Agents has the tool `task` ready-made. This is LangChain's package for long tasks with files and subagents (1.3).

**How the example fits.** The colleague is the subagent, and the three sentences are its last message. "The contract from last year" is the `facts` field. The pile of paper stays on the colleague's desk.

**The limit.** The user never talks to the subagent, only to the main agent. If the expert has a question, it has to go back through the main agent. If the expert should talk to the user for a while, you need a handoff.

## 11.5 How does the chat move to a specialist?

> [!IMPORTANT]
> **🎤 "What is the difference between a subagent and a handoff?"**
>
> The difference is who talks to the user.
>
> - With a subagent, the main agent asks and stays in charge.
> - With a handoff, the chat moves: from now on the specialist answers, also the next question.
> - I mostly build it with one agent. A tool changes a field in the state, and a middleware picks the prompt and the tools for it. Really separate agents in a graph I use only when they are built very differently.

**The problem.** Asha has a question about her payslip. That takes ten messages: which month, which line, what does the abbreviation mean. With a subagent, each message goes through the main agent, back and forth, and each time something can get lost. How does she talk to the specialist directly? **The chat is handed over, and the specialist stays until the topic changes.** This is called a **handoff**.

**An everyday example.** You call your bank. The first person asks what it is about and says: "I'll connect you with the card department." From now on, you talk to the card department, not through the first person. And hopefully the card department already knows your name.

**Now the technical part.** Here are both side by side. This is the subagent: each question goes through the main agent.

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant U as Asha
    participant M as Main agent
    participant E as Payroll
    U->>M: my payslip?
    M->>E: asks
    E-->>M: answer
    M-->>U: answer
    U->>M: and January?
    M->>E: asks
    E-->>M: answer
    M-->>U: answer
```

And this is the handoff: after the move, the specialist answers directly.

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant U as Asha
    participant M as Front desk
    participant E as Payroll
    U->>M: my payslip?
    M->>E: move_to
    E-->>U: answer
    U->>E: and January?
    E-->>U: answer
```

### How do I build it with one agent?

**You don't switch the agent, you switch its instructions and its tools.** A field in the state says which desk is open at the moment. LangChain recommends this way for most cases. We need four parts. First the field (`NotRequired` means: it may be missing at the start):

```python
from typing import Annotated, NotRequired
from langchain.agents import AgentState

def newest(old, new):
    return new

class Desk(AgentState):
    desk: NotRequired[
        Annotated[str, newest]
    ]
```

Second, the tool that moves the chat. It returns a `Command`, as in 6.5, with the new desk and the message that each tool call needs:

```python
@tool
def move_to(
    desk: Literal["leave", "payroll"],
    runtime: ToolRuntime,
) -> Command:
    """Move the chat to another desk."""
    note = ToolMessage(
        f"You are now the {desk} desk.",
        tool_call_id=runtime.tool_call_id,
    )
    return Command(update={
        "desk": desk,
        "messages": [note],
    })
```

Third, a table: which desk has which instructions and which tools?

```python
DESKS = {
    "front": (
        "Find out the topic, then move.",
        [move_to],
    ),
    "leave": (
        "You are the leave desk.",
        [book_day, move_to],
    ),
    "payroll": (
        "You are the payroll desk.",
        [payslip, move_to],
    ),
}
```

And fourth, a middleware that looks into the table before each model call (7.2):

```python
from langchain.agents.middleware import (
    wrap_model_call,
)

@wrap_model_call
def at_desk(request, handler):
    desk = request.state.get("desk")
    text, tools = DESKS[desk or "front"]
    return handler(request.override(
        system_message=SystemMessage(text),
        tools=tools,
    ))

agent = create_agent(
    model,
    tools=[move_to, book_day, payslip],
    state_schema=Desk,
    middleware=[at_desk],
    checkpointer=InMemorySaver(),
)
```

Asha asks: "Where is my payslip?" and then: "And the one for January?" I printed what the model got with each call:

```output
Find out the topic, then move. ['move_to']
You are the payroll desk. ['payslip', 'move_to']
You are the payroll desk. ['payslip', 'move_to']
--- second question ---
You are the payroll desk. ['payslip', 'move_to']
You are the payroll desk. ['payslip', 'move_to']
```

- **First call:** the front desk. It only has the tool for moving
- **Second call, still the same question:** now it is the payroll desk, with the payslip tool
- **The second question** begins directly at the payroll desk, because the checkpointer has saved the field `desk`. That saves one call

Each desk keeps `move_to`. Otherwise Asha could never get away from payroll again.

**What is `newest` for?** It decides which value wins if the model calls `move_to` twice at once: the last one. Without it, the run breaks off in this case with an `InvalidUpdateError`.

But you know the side effect from 11.3: **with a reducer, it begins empty,** here as an empty text. So `state.get("desk", "front")` doesn't give you `"front"`, but `""`, and the table breaks off with a `KeyError`. That is why the code says `desk or "front"`.

### How do I make sure that a step isn't skipped?

**The tool itself checks a fact that your code has written, not the model.** Handoffs are often used for an order: first check who it is, then change something important. Two things look like a lock and aren't one:

- **The table.** It hides `book_day` from the front desk. But hidden isn't locked (5.4). My practice model called it at the front desk anyway, and the booking was made
- **The field `desk`.** You could check in the tool whether the right desk is open. But the model sets this field itself, with `move_to`. It can simply move

So take a field that only *your code* sets, after a real check. Example: Asha wants a new bank account for her salary. That is exactly what somebody would try who sits at her open computer. So she gets a code on her phone, and a tool compares it:

```python
from langchain.agents.middleware.types \
    import OmitFromInput

class Desk(AgentState):
    desk: NotRequired[
        Annotated[str, newest]
    ]
    verified: NotRequired[Annotated[
        bool, OmitFromInput, newest
    ]]

@tool
def check_code(
    code: str,
    runtime: ToolRuntime[Context],
) -> Command:
    """Check the code from the phone."""
    me = runtime.context.employee_id
    ok = code == code_sent_to(me)
    note = ToolMessage(
        "Right." if ok else "Wrong.",
        tool_call_id=runtime.tool_call_id,
    )
    return Command(update={
        "verified": ok,
        "messages": [note],
    })

@tool
def change_account(
    iban: str,
    runtime: ToolRuntime[Context],
) -> str:
    """Change the account for the salary."""
    if not runtime.state.get("verified"):
        return "Check the code first."
    me = runtime.context.employee_id
    return save_account(me, iban)
```

Both tools go into the table at the payroll desk and into the list `tools`, and the agent gets `context_schema=Context`. Now the model can move and call as it likes. Without the right code, the account stays as it is. Three details make it a real lock:

- **Whose account?** The ID comes from the context. The model can't choose another person
- **`OmitFromInput`** means: nobody can send this field in from outside. Without it, a request with `verified: true` opened the lock in my test. With it, the value was ignored
- **Count the wrong codes** and stop after a few, otherwise somebody tries all of them. And let the yes expire, for example after ten minutes

If a login in your app is enough, you don't need all this. Then the ID in the context and the check of the rights (9.8) are the lock.

### And with really separate agents?

**Then each agent is a node in a graph, and a tool jumps from one to the other.** You need this only if the agents are built very differently. In interviews, you will hear the command for it: `Command(goto="payroll", graph=Command.PARENT)`. `PARENT` means: jump in the graph *around* this agent, in which both agents are nodes.

I built it, and it works, but it has a trap. If the model calls the handoff and another tool at the same time, the jump is faster. In my test, a booking was made, but its result never arrived in the chat. A real provider refuses such a chat, because each tool call needs a result. So the way with one agent is shorter and also safer.

**How the example fits.** "I'll connect you" is the tool `move_to`. The department that is on the phone now is the field `desk`. And that the card department knows your name is the chat, which all desks share.

**The limit.** **All desks share one chat.** So the leave desk can read what the payroll desk has answered.

- If a part must not see certain data, a handoff is the wrong way. Take a subagent that returns only what everybody may see.
- And only one desk works at a time. "Compare my leave and my payslip" makes the chat jump back and forth.
- And two desks can send each other the same question again and again. So you need the limit from 8.3 here, too.
- And each move changes the prompt and the tools, so the saved beginning of the chat is no longer cheap (8.7).

## 11.6 How do I send a question to the right place?

> [!IMPORTANT]
> **🎤 "What is a router, and how is it different from a main agent?"**
>
> A router sorts once and then sends the question on. It is one cheap model call, or just a rule in code.
>
> - Several places can work at the same time, and at the end one step puts the answers together.
> - A main agent with subagents decides again after each answer, and it knows the chat.
> - So I take a router for clear topics and single questions, and a main agent when one step depends on the one before.

**The problem.** Asha writes: "How much leave do I have left, and will it be paid out if I quit?" The first part is in the leave system, the second one in the handbook. Both can be looked up at once. Do you need an agent that thinks about it in several rounds? **No. One step sorts, the sources work at the same time, and one step writes the answer.**

**An everyday example.** In a hospital, a nurse at the entrance decides in one minute: broken arm to X-ray, and at the same time blood to the lab. The nurse doesn't treat anybody and doesn't come along. At the end, one doctor looks at both results.

**Now the technical part.** A router is a small graph:

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    Q["Question"] --> S["<b>sort</b>"]
    S -->|rules| H["<b>handbook</b>"]
    S -->|days| L["<b>leave</b>"]
    S -->|nothing fits| N["<b>nobody</b>"]
    H --> W["<b>write</b>"]
    L --> W
```

The state has a list `found`, in which all sources write. So it needs the reducer `add` again:

```python
class Part(BaseModel):
    source: Literal["handbook", "leave"]
    question: str

class Plan(BaseModel):
    parts: list[Part]

class Ask(TypedDict):
    question: str
    parts: list[Part]
    found: Annotated[list[str], add]
    answer: str
```

**The sorting** is a model call with a fixed form, as in 3.5. A small, cheap model is often enough. Notice that it doesn't only choose the source. It also writes for each source the part of the question that belongs there:

```python
def sort(state: Ask):
    sorter = model.with_structured_output(
        Plan
    )
    split = sorter.invoke(
        "Split by source. "
        "handbook: rules. "
        "leave: days of this person. "
        "No source fits: empty list.\n"
        + state["question"]
    )
    return {"parts": split.parts}
```

**The sending** is new. In 11.3, you knew while writing the code that there are two checks. Here you only know it while the program runs: sometimes one source, sometimes two, sometimes none. For that there is **`Send`**: "start this node with this input". A list of them starts all at the same time:

```python
from langgraph.types import Send

def spread(state: Ask):
    if not state["parts"]:
        return "nobody"
    return [
        Send(part.source,
             {"question": part.question})
        for part in state["parts"]
    ]
```

The node that is started gets exactly this small dictionary, not the whole state. What it returns goes into the common state as usual.

But whose days should `leave` look up? **The ID comes from the context, never from the text of the model.** In a node, you get it with `Runtime`. This is the same idea as `ToolRuntime` in a tool. Later, `context_schema=Context` tells the graph which form the context has:

```python
from langgraph.runtime import Runtime

def handbook(state):
    text = search_handbook(
        state["question"]
    )
    return {"found": [f"handbook: {text}"]}

def leave(
    state, runtime: Runtime[Context]
):
    me = runtime.context.employee_id
    try:
        text = leave_system(me)
    except ConnectionError:
        text = "can't be reached now"
    return {"found": [f"leave: {text}"]}
```

(`search_handbook` is the search from 7.5, and `leave_system` asks the other system for the days of this person.) Here a source is a simple function. It can just as well be a whole agent, as in 11.2. Then the last two nodes and the edges:

```python
def write(state: Ask):
    answer = model.invoke(
        "Answer only from these results. "
        "Say what is missing.\n"
        f"Question: {state['question']}\n"
        f"Results: {state['found']}"
    )
    return {"answer": answer.text}

def nobody(state: Ask):
    return {"answer":
        "I can help with leave and rules."}

plan = StateGraph(
    Ask, context_schema=Context
)
for step in [
    sort, handbook, leave, write, nobody
]:
    plan.add_node(step)
plan.add_edge(START, "sort")
plan.add_conditional_edges(
    "sort", spread,
    ["handbook", "leave", "nobody"],
)
plan.add_edge("handbook", "write")
plan.add_edge("leave", "write")
plan.add_edge("write", END)
plan.add_edge("nobody", END)
router = plan.compile()
```

The list at `add_conditional_edges` names all possible targets, so that the drawing is right.

And why are there two single edges to `write` here, although 11.3 warns about that? **Because sometimes only one source is started.** An edge with a list would wait for the other one forever, and `write` would never run. I tried it. Here, two single edges are right: both sources need exactly one step, so they are ready in the same round, and `write` runs once.

And if one source later needs two steps? Then write `plan.add_node(write, defer=True)`. It means: run this step only when nothing else is left to do. So it waits for all sources that were *started*.

I asked Asha's question with `router.invoke({"question": ...}, context=Context("E17"))`, and let each source need half a second. `found` contained this, after 0.5 seconds for both together:

```output
leave: 3 days left
handbook: Open days are paid out.
```

### What goes wrong with a router?

**It can find no topic, lose a source, or sort wrongly:**

- **No topic fits.** The model chooses something anyway if you don't allow "nothing". So the prompt says "empty list", and `nobody` answers
- **One source fails.** Without the `try`, the whole question breaks off in my test, although the other source had an answer. With it, the user gets half an answer and knows that something is missing. (`handbook` needs the same. I left it out to keep it short)
- **It was sorted wrongly.** Then the wrong source answers, and it sounds convincing. So collect real questions with the right source and measure how often the sorting is right (Chapter 12)

Do you always need a model for sorting? **No.** If Asha clicks on "Payroll" on the page, the topic is clear. A rule in code costs nothing and does the same each time. Take the model only for free text.

### And if the user asks further?

**Put the router into a tool and give it to a normal agent.** The router itself knows no chat. With "And in 2028?", it doesn't know what it is about. The agent keeps the chat and writes a complete question, and the router searches:

```python
@tool
def search_all(
    question: str,
    runtime: ToolRuntime[Context],
) -> str:
    """Search handbook and leave system.

    Write a complete question."""
    result = router.invoke(
        {"question": question},
        context=runtime.context,
    )
    return result["answer"]
```

**How the example fits.** The nurse is `sort`, and "X-ray and blood at the same time" is the list of `Send`. The doctor is `write`. And the nurse doesn't remember you tomorrow either.

**The limit.** A router decides only once, at the beginning. If the answer from the handbook shows that you need a second source, it can't go back. That is what a main agent with subagents is for (11.4).

## 11.7 What if one agent only needs more knowledge?

> [!IMPORTANT]
> **🎤 "What are skills, and when do you use them instead of a subagent?"**
>
> A skill is a folder with instructions for one kind of task.
>
> - The agent always sees only the name and one sentence. When the task comes up, it loads the full text with a tool.
> - So 50 instructions don't fill the prompt.
> - It stays one agent with one chat, so nothing gets lost between agents.
> - I take a subagent instead if the work brings a lot of text with it, or if it needs its own tools and rights.

**The problem.** Payroll has written two pages on how to check a travel expense report. Personnel has three pages on parental leave. There are 30 such guides. In the system prompt, they would be sent with every single question. Do you need 30 subagents? **No. The agent needs only the right guide at the right moment.** That is a **skill**.

**An everyday example.** A cook doesn't know all the recipes by heart. There is a shelf with cookbooks, and on the back of each book you see what it is about. If somebody orders a paella, the cook takes the right book and opens it. It is still the same cook in the same kitchen.

**Now the technical part.** A skill is a folder with a file `SKILL.md`. For this, there is an open standard, Agent Skills. At the top there are two lines for the back of the book, and below are the instructions:

```text
---
name: expense-report
description: Check a travel expense
  report. Use it for hotel, train, meals.
---
1. Hotel: at most 140 euros per night.
2. Meals: the flat rate, no receipts.
3. Over 1,000 euros: a person decides.
```

It is loaded in two steps. **At the start** the agent gets only the names and descriptions. **When needed,** it gets the whole text. We read the folder once at the start of the program. `split` separates the head from the text, and `yaml` turns the head into a dictionary:

```python
from pathlib import Path
import yaml

SKILLS = {}
for file in Path("skills").glob(
    "*/SKILL.md"
):
    _, head, text = file.read_text().split(
        "---", 2
    )
    info = yaml.safe_load(head)
    SKILLS[info["name"]] = {
        "about": info["description"],
        "text": text.strip(),
    }
```

Then a tool that gives back the text, and the list in the system prompt:

```python
@tool
def load_skill(name: str) -> str:
    """Load the guide for a task.

    Do it before you start the task."""
    if name not in SKILLS:
        names = ", ".join(SKILLS)
        return f"Unknown. We have: {names}"
    return SKILLS[name]["text"]

shelf = "\n".join(
    f"- {name}: {skill['about']}"
    for name, skill in SKILLS.items()
)
agent = create_agent(
    model,
    tools=[load_skill],
    system_prompt=(
        "You help employees. Guides:\n"
        + shelf
    ),
)
```

Asha asks: "Can I hand in a hotel for 180 euros?" The chat looks like this:

```output
human: Can I hand in a hotel for 180 euros?
wants: load_skill {'name': 'expense-report'}
tool: 1. Hotel: at most 140 euros [...]
ai: No, at most 140 euros per night.
```

The tool looks into the dictionary and never builds a file path from the text of the model. Otherwise a name like `../../secrets` would read other files.

You don't have to write it yourself. Deep Agents (11.4) has skills built in, and there the folders can also contain more files and small scripts.

### Skill, document search or subagent?

**A skill says *how* something is done. A document search finds *what* is written somewhere.** With a subagent, somebody else does the work:

| You need | Take |
|---|---|
| Steps and rules for a kind of task | A skill |
| One fact out of 5,000 pages | Document search (7.5) |
| The result of a long search, without the search | A subagent (11.4) |

The division of labour is pleasant: each department writes its own guide in normal text, and a change needs no new code.

**The limit.** Three things.

- **First, a loaded skill stays in the chat.** It is sent again with each further call. With three skills in one chat, you pay for all three each time.
- **Second, a skill is an instruction, not a lock.** "Over 1,000 euros: a person decides" can be overlooked by the model. What must never happen belongs in the code of the tool.
- **Third, a skill from a stranger is a strange instruction.** Your agent follows it like your own prompt (9.2). So read each one before you use it, and its scripts, too.

## 11.8 Which one do I choose, and what does it cost?

> [!IMPORTANT]
> **🎤 "Which multi-agent patterns do you know, and how do you choose?"**
>
> Four.
>
> - Subagents: a main agent asks specialists and stays in charge.
> - Handoff: the chat moves to the specialist.
> - Router: sort once, then ask one or more sources.
> - Skills: one agent loads guides.
> - I begin with one agent, and for a fixed order I take code or a graph.
> - If a part needs its own rights or reads a lot, I take a subagent. If only knowledge is missing, a skill. If the specialist should talk to the user, a handoff.

**The problem.** You know the graph and four ways to divide the work now, and each of them works in a demo. Which one do you take? **The first one in this picture that fits.**

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A["Is one agent with good tools enough?<br/><b>yes → One agent</b>"] -->|no| B["Is the order always the same?<br/><b>yes → Python code, or a graph if it must wait</b>"]
    B -->|no| S["Must a part stay apart? Other rights, very much text, another team<br/><b>yes → Subagent</b>"]
    S -->|no| C["Is only knowledge missing?<br/><b>yes → Skills</b>"]
    C -->|no| D["Should the specialist talk to the user?<br/><b>yes → Handoff</b>"]
    D -->|no| E["Is it enough to sort once?<br/><b>yes → Router</b>"]
    E -->|no| F["<b>Subagents</b>"]
```

Read it from top to bottom, and stop at the first "yes". The third question stands so early for a reason: with skills and with a handoff, everything is in *one* chat. So they can't keep anything apart, neither salaries nor 40 long pages. A subagent can, because it has its own tools and its own messages, and you decide what comes back. It is also the way if another team builds its part alone.

If speed is important: independent parts can run at the same time with subagents, with a router, or with two edges in a graph. With a handoff, they can't.

In practice, you mix them: a graph with an agent in one step, a main agent with a router as a tool, a subagent that loads skills.

### How many calls does each one need?

**For one simple question, it is 2 to 4. The difference comes with the second question and with several topics.** I built all of them in small and counted the model calls. "One" means: the specialist must call one tool and then answer. "Again" is the same task a second time in the same chat. "Three" are three topics in one question.

| Way | One | Again | Three |
|---|---|---|---|
| One agent | 2 | 2 | 2 |
| Subagents | 4 | 4 | 8 |
| Router | 3 | 3 | 8 |
| Skills | 3 | 2 | 3 |
| Handoff | 3 | 2 | 7 |

You can work out each number yourself:

- **One agent, 2:** it calls the tool, and it answers
- **Subagent, 4:** the main agent asks, the expert calls the tool, the expert answers, and the main agent answers the user. The last step is the price for staying in charge. With three topics: 1 + 3 × 2 + 1 = 8
- **Router, 3:** it sorts, the expert calls the tool, the expert answers. With only one source, there is nothing to put together, so its answer goes directly to the user. With three topics, one call is added for that: 1 + 3 × 2 + 1 = 8. (Our router in 11.6 needs only 2, because its sources are functions without a model: sort and write)
- **Skill, 3, then 2:** load the guide, call the tool, answer. The second time, the guide is already in the chat. With three topics, it loads three guides at once, then calls three tools at once
- **Handoff, 3, then 2:** move, call the tool, answer. The second time, the specialist is already there. With three topics, it must go to one desk after the other: 3 × 2 + 1 = 7

For "One" and "Again", LangChain's table has the same numbers. For three topics, it has 5 instead of 8 for subagents and router. The reason: in its example, each expert answers directly, without calling a tool. So 1 + 3 + 1 = 5.

### And how many tokens?

**With several topics, skills need the most, although they need few calls.** LangChain's page calculates its example with about 2,000 tokens of background for each topic:

| Way | Tokens, about |
|---|---|
| Subagents, router | 9,000 |
| Handoff | more than 14,000 |
| Skills | 15,000 |

You can see roughly where it comes from. With subagents, each expert reads only its own 2,000, so 6,000 in all, and a little for the rest. With skills, all three guides are in the same chat, and the 6,000 are sent again with each further call. With two more calls, that is already 12,000.

Doesn't that contradict 11.1, where several agents cost three to ten times as much? **No. It compares something else.** There, one agent with a short prompt did the same work. Here, one agent must carry three long guides. So several agents are expensive if the background is short, and they can save tokens if it is long and each one needs only its own part.

Calls one after the other cost *time*, and tokens cost *money*. So calculate both with your own case.

### Which words will I hear?

**Mostly three: supervisor, swarm and A2A.**

**Supervisor** is another word for the main agent with subagents. There is an old package for it, `langgraph-supervisor`. It is no longer actively maintained, and LangChain recommends the way from 11.4: agents in tools.

**Swarm** means several agents that hand the chat to each other, without a boss. Technically, these are handoffs between separate agents, as at the end of 11.5. For this, too, there is a package, `langgraph-swarm`. Some people also say swarm when they only mean many subagents at the same time. So ask what is meant.

**A2A** (Agent2Agent) is an open standard for agents that *don't* run in the same program: your agent asks an agent of another company, over the network. The other one shows an **agent card**. This is a small file that says what it can do, where it is, and how you sign in. Inside, it stays a black box.

Isn't MCP the same? **No. MCP connects an agent with tools. A2A connects an agent with another agent.** You need A2A if the other agent runs somewhere else and belongs to another team or another company. If both are in your own program, a function call is enough. LangChain's Agent Server (10.4) can offer your agents over A2A.

### Which mistakes are typical?

**Lost facts, decisions that contradict each other, and missing limits.** Researchers looked at more than 1,600 runs of multi-agent systems and sorted the mistakes into three groups: the system was badly planned, the agents worked past each other, or nobody checked the result. These are typical ones, and what helps:

| Mistake | What helps? |
|---|---|
| Facts get lost at the handover | A `facts` field, or your code adds the data (11.4) |
| Two agents decide differently | Only one place decides and writes (11.1) |
| A subagent runs in circles | Its own limit in each agent (11.4) |
| Nobody knows who was wrong | LangSmith shows all agents in one picture (4.4) |
| The result sounds good and is wrong | A check at the end: rules in code (9.3), or a second agent that only checks (11.4) |
| The user waits for a minute | Progress messages (10.1), and work at the same time |

And one about planning: **two agents with nearly the same description.** Then the main agent sometimes takes one and sometimes the other. If you yourself can't say in one sentence who is responsible, the model can't either.

**The limit.** The numbers above count calls, not quality. Whether your system with three agents answers better than the one with a single agent, no table can tell you. You see it only with your own test questions. That is the topic of Chapter 12.

## What to remember

- Begin with one agent. Good reasons for more: too much text in one chat, work at the same time, different teams, different rights. A job title is no reason
- Several agents typically use three to ten times as many tokens, says Anthropic
- Reading can be shared. Deciding and writing should stay in one place
- If the steps are always the same, draw them as a graph: state, nodes, edges. A node can be code, a model call, or a whole agent
- A wrong field name in a node gives no error. The value is simply gone
- If two steps always run both, wait for them with *one* edge that has a list. Otherwise the next step can run twice. If only some of them are started, take `defer=True`
- `interrupt` can wait for days. After that, the node starts again from its first line. So no mail before it. The server sends it as soon as the graph has stopped, and the answer comes back with the ID of the question
- A subagent is an agent in a tool. It sees only what you hand over, and only its last message comes back. It needs its own limit, and this limit counts for each call
- Subagent: the main agent talks to the user. Handoff: the specialist does, and all share one chat
- A lock checks a fact that your code has written, never a field that the model sets itself
- A router sorts once. It needs a way out for "no topic fits" and for a source that fails
- A skill is a guide that the agent loads when it needs it. It is an instruction, not a lock

## Check yourself

<details>
<summary>1. Your agent for leave questions often takes the wrong tool. A colleague suggests three agents: one plans, one works, one checks. What do you say?</summary>

First find out why it takes the wrong tool. Mostly, two descriptions are too similar, or there are too many tools at once. Better descriptions, or fewer tools for each question, cost nothing. A planner and a worker need the same information, would hand it around, and would use the same bad descriptions. A separate checker can make sense later, but it doesn't repair the wrong choice of tool.

</details>

<details>
<summary>2. Each invoice is read, compared with the order, and then approved by a person. Agent or graph?</summary>

A graph. The steps and their order are always the same, no step may be skipped, and the run has to wait for a person. Reading the invoice can be one model call. If comparing it needs a search with an open number of steps, this one node can be an agent.

</details>

<details>
<summary>3. In your graph, the boss gets each mail twice. Where do you look?</summary>

At the node with the interrupt. After the answer, it starts again from its first line. If the mail is sent before the interrupt in the same node, it is sent again. Let your server send it as soon as the graph has stopped, and give it the ID of the question.

</details>

<details>
<summary>4. Your subagent gives correct answers, but they don't fit the user. What is the most likely reason?</summary>

It didn't get what the user had said. A subagent doesn't see the chat, only the question that the main agent writes. Give the tool a field for the facts, and let your code add what is in the database. To check it, print what really arrives at the subagent.

</details>

<details>
<summary>5. A customer asks about an invoice, and then ten more questions about the same invoice. Subagent or handoff?</summary>

A handoff. The specialist stays and answers directly. After the move, that saves two of four model calls for each question, and nothing is lost on the way through a main agent. But give the specialist a way to move the chat on when the topic changes. And remember that all desks see the same chat.

</details>

<details>
<summary>6. You have set a limit of 10 model calls for your main agent. At the end of the month, one single question has cost 200 calls. How is that possible?</summary>

The calls were in a subagent. The limit of the main agent doesn't count there. And if you add up the tokens only from the messages of the main agent, you don't even see it. Each subagent needs its own limit, and you count with the callback or in LangSmith.

</details>

## How this chapter was checked

**Run on 1 January 2027** with LangChain 1.7.1, `langchain-core` 1.9.8, `langchain-openai` 1.8.11, LangGraph 1.3.6, `langgraph-checkpoint-postgres` 3.3.1, PostgreSQL 16 and Python 3.13. A small practice server on my own computer played OpenAI. Functions such as `send_mail`, `pay` and `leave_system` were small replacements. **No request went to a real provider.** So the answers of the model were prepared, also which tool it chooses, how it shortens a question, and how it sorts. Real were:

- all Python code of this chapter, taken directly from this text
- the waiting request: four separate programs with PostgreSQL between them, also the "yes" in the old mail. And in one program: "no", three times "other", a name that was already there, nobody free, and a last day that was used in the meantime
- the five mistakes in a graph, the step that ran twice behind two single edges, the automatic retry of one step, the failed step that ran again alone, a mail before the pause that was sent twice, and the pause that a `try` caught
- what arrived at the subagent, with and without `facts`, and with the line from the table. Also the surprises: the step limit, the memory, the stream, the tokens, and two at the same time
- the approval in a subagent, and the tool that began again
- the handoff with one agent and with separate agents, two moves at once, the hidden tool that ran anyway, the lost result, and the lock with a wrong code, a right code, and a `verified` sent in from outside
- the router with two sources, with one, with none, and with a source that fails, the ID from the context, and the waiting with a list, with single edges and with `defer`
- the skill, and a wrong name
- the number of calls for one agent and the four ways, with one task, with the same task again, and with three topics

What I could **not** test: whether several agents give *better* answers than one. For that you need a real model and your own test questions. I also didn't run Deep Agents, the two packages for supervisor and swarm, and A2A. I only read about them.

**Read in the official sources:** the reasons for several agents, the four ways, and the tokens for three topics (LangChain), three to ten times as many tokens, the 20 tools, and the teams that went back to one agent (Anthropic), the warning against agents that decide next to each other, and the checker with a fresh look (Cognition), the three groups of mistakes (a research paper from 2025), the rules for `interrupt`, `Send` and `Command`, the memory of subagents, the standard for skills, and A2A.

**My own advice, not an official rule:** the sentence "Reading can be shared, deciding and writing should stay in one place", the order from cheap to expensive, the mail from the server after the pause, the `facts` field, the table of when to use what, and the decision picture.

**This gets old quickly:** the two packages for supervisor and swarm, A2A, and the number of tools that a model can handle. New models can handle more.

## Sources

- LangChain, several agents: [Overview and comparison](https://docs.langchain.com/oss/python/langchain/multi-agent) · [Subagents](https://docs.langchain.com/oss/python/langchain/multi-agent/subagents) · [Handoffs](https://docs.langchain.com/oss/python/langchain/multi-agent/handoffs) · [Router](https://docs.langchain.com/oss/python/langchain/multi-agent/router) · [Skills](https://docs.langchain.com/oss/python/langchain/multi-agent/skills) · [Own workflow](https://docs.langchain.com/oss/python/langchain/multi-agent/custom-workflow)
- LangGraph: [Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Branches and loops](https://docs.langchain.com/oss/python/langgraph/graph-api-control-flow) · [Send and Command](https://docs.langchain.com/oss/python/langgraph/graph-api-send-command) · [Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) · [Graphs in graphs](https://docs.langchain.com/oss/python/langgraph/use-subgraphs) · [LangChain, LangGraph or Deep Agents](https://docs.langchain.com/oss/python/concepts/products)
- Packages and Deep Agents: [Away from langgraph-supervisor](https://docs.langchain.com/oss/python/migrate/langgraph-supervisor) · [langgraph-swarm](https://github.com/langchain-ai/langgraph-swarm-py) · [Subagents in Deep Agents](https://docs.langchain.com/oss/python/deepagents/subagents) · [Skills in Deep Agents](https://docs.langchain.com/oss/python/deepagents/skills)
- Experience: [Anthropic: when several agents](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them) · [Anthropic: the search system](https://www.anthropic.com/engineering/multi-agent-research-system) · [Cognition: don't build multi-agents](https://cognition.ai/blog/dont-build-multi-agents) · [Cognition: what works by now](https://cognition.com/blog/multi-agents-working) · [Microsoft: patterns](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns) · [Why do multi-agent systems fail?](https://arxiv.org/abs/2503.13657)
- Standards: [Agent Skills](https://agentskills.io/specification) · [A2A](https://a2a-protocol.org/latest/) · [A2A and MCP](https://a2a-protocol.org/latest/topics/a2a-and-mcp/) · [A2A in LangChain's server](https://docs.langchain.com/langsmith/server-a2a)
