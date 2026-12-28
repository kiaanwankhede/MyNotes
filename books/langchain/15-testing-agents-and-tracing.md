# Chapter 15: Testing agents and tracing

**Running example:** one small cinema agent. It looks up free seats and books them.

> [!NOTE]
> **How to read this chapter**
> - **First read:** 15.1 to 15.5. Stop where you see 🛑
> - **Later:** everything below a 🛑: saved API calls, ready-made scoring, LangSmith's settings
> - **Each section starts with 🎤 what to say** when someone asks you about it
> - **In the output boxes,** all model replies are scripted, also those of `gpt-5-mini`. They show how the code works, not how well a model chooses. The agents, tools and tests are real

## 15.1 Three layers of testing

> [!IMPORTANT]
> **🎤 "How do you test an agent?"**
>
> *"In three layers. Unit tests use a fake model with fixed answers: fast, free, and they check my own code. Integration tests use the real model, and check only the structure, for example 'did it call the right tool'. And evals run real questions several times and give a score, so I see whether a change made the agent better or worse."*

**Picture this.** You test a new car. First every part alone, on the workbench. Then one short drive. Then many drives in rain, at night and in the city, and you give marks. Nobody drives a hundred kilometres to find out that a screw is missing.

| Layer | The model | It answers | When |
|---|---|---|---|
| **Unit test** | A **fake** with fixed answers | Is my code connected in the right way? | At every change. Free, takes seconds |
| **Integration test** | The real one | Do key, model and tools work together? | Before a release |
| **Eval** | The real one, many times | How often does the agent do the right thing? | Before you change a prompt, a model or a tool |

**Why not just compare the answer text?** A model words its answer differently every time. "12 seats are left" and "There are 12 free seats" are both right.

**Which layer do I need?** The cheapest one that can find the mistake. A tool that isn't connected shows up with a fake model. A badly chosen tool shows up only with a real one.

### The agent we will test

```python
# cinema.py
from langchain.agents import create_agent
from langchain.tools import tool

SEATS = {"Dune": 12, "Alien": 40}

@tool
def check_seats(movie: str) -> str:
    """Seats left for a movie tonight."""
    return f"{SEATS.get(movie.title(), 0)} seats left for {movie.title()}"

@tool
def book_seats(movie: str, seats: int) -> str:
    """Book seats for a movie tonight."""
    SEATS[movie.title()] -= seats
    return f"Booked {seats} seats for {movie.title()}"

def build_agent(model, **options):
    return create_agent(
        model,
        tools=[check_seats, book_seats],
        system_prompt="You are a cinema assistant. Check the seats before you book.",
        name="cinema_agent",
        **options,
    )
```

- **The model comes in from outside.** The app passes a real one, a test passes a fake. With the model fixed inside the function, every test would need an API key
- `**options` lets a test add a checkpointer or middleware
- Test each tool alone first, without an agent ([Chapter 5](05-tools.md), 5.2)

## 15.2 Unit tests with a fake model

> [!IMPORTANT]
> **🎤 "How do you test an agent without calling the API?"**
>
> *"I replace the model by a fake one. I write down its answers in advance: first 'call this tool', then the final text. The agent and the tools really run. So I can check that the right tool ran with the right values. What I can't check is whether a real model would choose well."*

**Picture this.** In a film, the actor picks up the phone and talks. Nobody is on the line. But the actor, the room and the camera are real, so you can practise the whole scene.

**Step 1. A fake model.** You give it a list of answers, and it gives them back in this order:

```python
from langchain.messages import AIMessage, ToolCall
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel

model = GenericFakeChatModel(messages=iter([
    AIMessage("", tool_calls=[
        ToolCall(name="check_seats", args={"movie": "Dune"}, id="c1")]),
    "12 seats are left.",
]))

first = model.invoke("Seats for Dune?")
print("call 1:", first.tool_calls)
second = model.invoke("Tell me a joke")
print("call 2:", type(second).__name__, repr(second.text))
```

```output
call 1: [{'name': 'check_seats', 'args': {'movie': 'Dune'}, 'id': 'c1', 'type': 'tool_call'}]
call 2: AIMessage '12 seats are left.'
```

**What happened?** It doesn't read the question at all. "Tell me a joke" got "12 seats are left." It just gives the next answer from the list.

> [!WARNING]
> **When the answers run out, it fails.** A third call raises `StopIteration`. Inside an agent you see `RuntimeError: generator raised StopIteration`. So build a new fake for every test.

**Step 2. A few helpers.** An agent with tools calls the model's `bind_tools`, and this fake has none. So make a small class of your own, once for all tests:

```python
# helpers.py
from uuid import uuid4

from langchain.messages import AIMessage, HumanMessage, ToolCall
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel

class ScriptedModel(GenericFakeChatModel):
    """Gives its replies in order, and remembers what it was shown."""
    seen: list = []                                   # one list of messages per call

    def bind_tools(self, tools, **kwargs):
        return self

    def _generate(self, messages, *args, **kwargs):
        self.seen.append(messages)
        return super()._generate(messages, *args, **kwargs)

def script(*replies):
    return ScriptedModel(messages=iter(replies))

def call(name, **args):
    """A reply that asks for one tool."""
    return AIMessage("", tool_calls=[ToolCall(name=name, args=args, id=str(uuid4()))])

def ask(agent, question, config=None):
    """Run the agent and return the whole trajectory."""
    return agent.invoke({"messages": [HumanMessage(question)]}, config)["messages"]

def tools_called(messages):
    return [tc["name"] for m in messages if isinstance(m, AIMessage) for tc in m.tool_calls]
```

You only need to remember what they are for:

| Helper | What it does |
|---|---|
| `script(...)` | A fake model with these answers |
| `call("check_seats", movie="Dune")` | The answer "please call this tool" |
| `ask(agent, "...")` | Runs the agent, returns all messages |
| `tools_called(messages)` | The names of the tools that were called |

**Step 3. Run the whole agent, without an API key:**

```python
from cinema import build_agent
from helpers import ask, call, script, tools_called

agent = build_agent(script(call("check_seats", movie="Dune"), "12 seats are left."))
messages = ask(agent, "Seats for Dune tonight?")
for m in messages:
    print(f"{m.type:6}", m.text or [(tc["name"], tc["args"]) for tc in m.tool_calls])
print("tools called:", tools_called(messages))
```

```output
human  Seats for Dune tonight?
ai     [('check_seats', {'movie': 'Dune'})]
tool   12 seats left for Dune
ai     12 seats are left.
tools called: ['check_seats']
```

**What happened?** Only the two `ai` lines are scripted. The agent and the tool **really ran**. These four messages together (question, tool call, result, answer) are called the **trajectory**.

**Step 4. Make a test out of it:**

```python
# test_unit.py
import pytest

from cinema import build_agent
from helpers import ask, call, script, tools_called

@pytest.fixture
def agent():
    return build_agent(script(
        call("check_seats", movie="Dune"),        # turn 1: the model asks for the tool
        "12 seats are left for Dune.",            # turn 2: it answers with the result
    ))

def test_checks_the_seats_once(agent):
    assert tools_called(ask(agent, "Seats for Dune?")) == ["check_seats"]

def test_answer(agent):
    assert "Dune" in ask(agent, "Seats for Dune?")[-1].text
```

```bash
pytest -q test_unit.py
```

```output
2 passed in 0.50s
```

The first test checks the **tool**, the second one the **answer**. The fake always says the same, so here you may compare text.

> [!NOTE]
> **🛑 First read: stop here** and go on to 15.3. The rest of 15.2 is for later.

### A new fake for every test

- The fixture above builds a new model for each test, because its scope is `function`, the default
- With `@pytest.fixture(scope="module")`, all tests share one list of answers, and the second test fails:

```output
FAILED test_unit.py::test_answer - RuntimeError: generator raised StopIteration
1 failed, 1 passed in 0.73s
```

- *Shown here and below: only the summary and the `FAILED` lines of pytest*
- **For plain text only,** `FakeListChatModel(responses=["Yes", "No"])` starts again at the first answer when the list is empty

### Several turns with `InMemorySaver`

For a chat with several turns, add a checkpointer and use the same `thread_id`. `seen` holds what the model was shown. Here the second turn, with and without memory:

```python
from langgraph.checkpoint.memory import InMemorySaver

chat = {"configurable": {"thread_id": "t1"}}
for memory in (InMemorySaver(), None):
    model = script("Noted.", "You like the front row.")
    agent = build_agent(model, checkpointer=memory)
    ask(agent, "I like the front row.", chat)
    answer = ask(agent, "Where do I like to sit?", chat)[-1].text
    print("with memory:" if memory else "without memory:")
    shown = model.seen[1][1:]                    # second call, without the system prompt
    print("  the model was shown:", [m.text for m in shown])
    print("  the answer:", answer)
```

```output
with memory:
  the model was shown: ['I like the front row.', 'Noted.', 'Where do I like to sit?']
  the answer: You like the front row.
without memory:
  the model was shown: ['Where do I like to sit?']
  the answer: You like the front row.
```

- **Check what the model was shown, not the scripted answer.** The answer looks right both times, although the second agent has no memory
- The same check works for middleware: a summary, a shortened chat, masked personal data, a prompt that changes for each user
- To check which **tools** were offered, save `[t.name for t in tools]` in `bind_tools` in the same way

### Test that a risky tool waits for approval (*added by Claude*)

The agent must stop and ask before it books ([Chapter 7](07-middleware.md), 7.6). The test checks both halves: it asked, and nothing was booked.

```python
# test_approval.py
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import Command

from cinema import SEATS, build_agent
from helpers import call, script

def test_booking_waits():
    agent = build_agent(
        script(call("book_seats", movie="Dune", seats=2), "I did not book anything."),
        middleware=[HumanInTheLoopMiddleware(interrupt_on={"book_seats": True})],
        checkpointer=InMemorySaver(),
    )
    chat = {"configurable": {"thread_id": "t1"}}
    before = SEATS["Dune"]

    paused = agent.invoke({"messages": [("user", "Book 2 seats for Dune")]}, chat)
    assert "__interrupt__" in paused, "the agent did not ask"
    assert SEATS["Dune"] == before                    # nothing is booked yet

    agent.invoke(Command(resume={"decisions": [{"type": "reject"}]}), chat)
    assert SEATS["Dune"] == before                    # and nothing after a "no"
```

- **See a new test fail once.** A safety test that can't fail protects nothing. First as it is, then without the `middleware=` line:

```output
1 passed in 0.59s
FAILED test_approval.py::test_booking_waits - AssertionError: the agent did not ask
1 failed in 0.77s
```

## 15.3 Integration tests

> [!IMPORTANT]
> **🎤 "How do you test with a real model, when the answer is different every time?"**
>
> *"I don't compare the text. I check the structure: was the right tool called, is the last message an answer, is it not empty. These tests cost money and time, so I mark them and leave them out of the normal run."*

**Picture this.** You ask three people for the way to the station. Each one says it differently. You don't check their words. You check whether you would arrive.

**Step 1. Check the structure:**

```python
# test_real.py
import pytest
from langchain.messages import AIMessage

from cinema import build_agent
from helpers import ask, tools_called

@pytest.mark.integration
def test_seats():
    messages = ask(build_agent("openai:gpt-5-mini"), "How many seats are left for Dune?")
    assert "check_seats" in tools_called(messages)
    assert isinstance(messages[-1], AIMessage)
    assert messages[-1].text                          # not empty
```

**Step 2. Leave it out of the normal run.** The mark `integration` is set above. Now tell pytest to skip it by default:

```ini
# pytest.ini
[pytest]
markers =
    integration: tests that call real LLM APIs
addopts = -m "not integration"
```

```bash
pytest -q                       # every change
pytest -q -m integration        # on purpose
```

```output
3 passed, 1 deselected in 0.51s
1 passed, 3 deselected in 1.21s
```

**What happened?** The first command ran three tests and left out the paid one. The second command ran only the paid one.

> [!WARNING]
> **An API key never belongs into the code or into git.** On your computer it comes from `.env` ([Chapter 1](01-introduction-to-langchain.md), 1.4). On a build server it comes from the secret store, for example GitHub Actions secrets.

> [!NOTE]
> **🛑 First read: stop here** and go on to 15.4. The rest of 15.3 is for later.

- In `pyproject.toml` the same two settings go under `[tool.pytest.ini_options]`, with `markers` as a list

### A test that forgot its fake

Such a test calls the real API, slowly and for money. The option `--block-network` makes it fail instead (`uv add --dev pytest-recording`). Here on the test with the real model:

```bash
pytest -q -m integration --block-network
```

```output
FAILED test_real.py::test_seats - RuntimeError: Network is disabled for host '162.159.140.245'
1 failed, 3 deselected in 1.76s
```

- Use it for the unit tests on the build server: `pytest --block-network`

### Manage API keys

This fixture skips the integration tests when the key is missing. It goes into `conftest.py`, next to `load_dotenv()`:

```python
# conftest.py
import os

import pytest

@pytest.fixture(autouse=True)
def check_api_keys(request):
    integration = request.node.get_closest_marker("integration")
    if integration and not os.environ.get("OPENAI_API_KEY"):
        pytest.skip("OPENAI_API_KEY not set")
```

The version in the docs doesn't look at the mark. `pytest -q` without a key, first with the docs' version, then with this one:

```output
3 skipped, 1 deselected in 0.85s
3 passed, 1 deselected in 0.47s
```

> [!WARNING]
> **Two traps (both checked)**
> - **`autouse=True` runs the fixture for every test.** With the docs' version, a laptop without a key silently tests nothing
> - **If `.env` turns tracing on, unit tests send traces too** (15.5). Run them with `LANGSMITH_TRACING=false pytest`. `load_dotenv()` leaves a variable alone that is already set

### Reduce cost and latency

- **A small model** is enough when the test only checks tool calls and structure
- **Limit the answer:** `init_chat_model("openai:gpt-5-mini", max_tokens=2000)`
  - A reasoning model's hidden thinking counts too. With a small limit the answer can come back **empty**, and you still pay
- **One behaviour for each test,** with one turn if possible
- **Not at every change:** only on the build server or before a release
- A tool that is slow, costs money or doesn't exist yet can be played by a model: `LLMToolEmulator` ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.11)

### Record and replay HTTP calls

Like a video recorder: the first run makes the real call and saves it in a file, called a **cassette**. Later runs play the file, without network and without cost. The package is `vcrpy`, and `pytest-recording` connects it to pytest.

```mermaid
flowchart TD
    T[Test run] --> Q{Cassette for<br/>this test?}
    Q -->|"no, record mode once"| R[Real API call<br/>save the cassette]
    Q -->|yes| M{Request matches<br/>a recorded one?}
    M -->|yes| P[Replay the saved response<br/>no network, no cost]
    M -->|no| F[Test fails<br/>delete the cassette, re-record]
```

In `conftest.py`, say which secrets must not be saved, and what has to match:

```python
# conftest.py, below the key fixture
KEY_HEADERS = [
    "authorization",       # OpenAI
    "x-api-key",           # Anthropic
    "x-goog-api-key",      # Gemini
    "api-key",             # Azure OpenAI
]

@pytest.fixture(scope="session")
def vcr_config():
    return {
        "filter_headers": [(name, "XXXX") for name in KEY_HEADERS],
        "filter_query_parameters": [("api_key", "XXXX"), ("key", "XXXX")],
        "match_on": ["method", "scheme", "host", "port", "path", "query", "body"],
    }
```

- Copy `test_real.py` to `test_replay.py`, and mark the test with `@pytest.mark.vcr` instead of `@pytest.mark.integration`:

```bash
pytest -q --record-mode=once test_replay.py         # first run: real calls, saved
OPENAI_API_KEY=dummy pytest -q test_replay.py       # later: replayed
```

```output
1 passed in 1.81s
1 passed in 1.09s
```

- The replay needs **no real key**, but the variable must be set, or the client doesn't start. Any text will do
- The cassette is one file per test, in a folder next to it: `cassettes/test_replay/test_seats.yaml`
- Now ask about `Alien` instead of `Dune`, and replay again:

```output
FAILED test_replay.py::test_seats - vcr.errors.CannotOverwriteExistingCassetteException: Can't play back th...
1 failed in 1.90s
```

- The full message names the reason: `no recorded interaction matches it (the closest differ in body)`
- **Record and replay:** delete cassettes when prompts, tools or expected steps change, then re-record
- `--record-mode=once` records a test that has no cassette yet. Without the option the plugin only replays, and a missing cassette is an error: right for CI

> [!WARNING]
> **Docs vs package: a stale cassette may still pass.**
> - The docs say old cassettes make your tests **fail** after a prompt, tool or trajectory change
> - That is true only with `"body"` in `match_on`. By default a request matches on method, scheme, host, port, path and query, **not the body**
> - *Checked* without it: with a changed question, and even with `gpt-5.4-mini` as the model, the old answer was replayed and the test **passed**

> [!CAUTION]
> **🔒 Security: check cassettes before you commit them**
> - The filter covers only the headers and query names you list. The docs' list has no Gemini and no Azure header, and with it both keys were saved **in plain text** (checked)
> - Response bodies are stored as they are, including any personal data in prompts and answers
> - *Added by Claude.*

## 15.4 Evals: scoring the trajectory

> [!IMPORTANT]
> **🎤 "What is an eval, and why isn't a test enough?"**
>
> *"A test says pass or fail once. An eval says how often. I take a list of real questions, run each one several times with the real model, and check two things: were the right tools called, and is the answer right? So I get a number, like four out of five, and I can compare it before and after a change."*

**Picture this.** A basketball player scores once. Is the player good? You can't tell. Let the player throw twenty times, and you know. A model is the same: right once doesn't mean right always.

### Your first eval set, with no extra library (*added by Claude*)

A list of questions. For each: which tools **should** be used, and one word that the answer must contain.

```python
from cinema import SEATS, build_agent
from helpers import ask, tools_called

CASES = [
    {"q": "Seats for Dune?", "tools": ["check_seats"], "must_say": "12"},
    {"q": "Book 2 for Dune", "tools": ["check_seats", "book_seats"], "must_say": "booked"},
    {"q": "Hi!", "tools": [], "must_say": "hello"},
]
RUNS = 5

def run_case(agent, case):
    SEATS["Dune"] = 12                                       # same start for every run
    messages = ask(agent, case["q"])
    tools_ok = tools_called(messages) == case["tools"]       # right tools, right order
    answer_ok = case["must_say"].lower() in messages[-1].text.lower()
    return tools_ok, answer_ok

agent = build_agent("openai:gpt-5-mini")
for case in CASES:
    tools_ok, answer_ok = zip(*[run_case(agent, case) for _ in range(RUNS)])
    print(f"{case['q']:16} tools {sum(tools_ok)}/{RUNS}  answer {sum(answer_ok)}/{RUNS}")
```

```output
Seats for Dune?  tools 5/5  answer 5/5
Book 2 for Dune  tools 3/5  answer 5/5
Hi!              tools 5/5  answer 5/5
```

**What happened?** Look at the second line. The answer was right **five** times. But twice the agent booked **without checking the seats first**. The final answer looked perfect, and only the tool check saw the mistake.

- **So check both:** the path (which tools) and the result (the answer)
- **Run each question several times.** One run says 0% or 100%. Five runs say 60%
- **Let the list grow.** Every complaint from a user becomes a new line
- **Run it before every change** of a prompt, a model or a tool. When the score falls, don't ship the change

> [!NOTE]
> **🛑 First read: stop here** and go on to 15.5. The rest of 15.4 is for later.

- **Offline evals** run before a release, on questions that you chose. This section is about them
- **Online evals** score real traffic after the release, where nobody knows the right answer. LangSmith runs them on your traces (15.5)

### Ready-made evaluators with `agentevals`

An evaluator is a function that gets the messages (and maybe a reference) and returns a score. The package `agentevals` has ready-made ones (`uv add --dev agentevals`):

| | It needs a reference? | Cost | Take it when |
|---|---|---|---|
| **Trajectory match** | Yes | Free and always the same | You know which tools should be called |
| **LLM as judge** | Not necessarily | One model call for each eval | There is no fixed path, or you want to judge quality |

Your own evaluator is `def same_tools(*, outputs, reference_outputs)`, which returns `{"key": "same_tools", "score": True}`.

### Trajectory match: four modes

| Mode | It passes when | Example |
|---|---|---|
| **strict** | Same calls in the same order (the text may differ) | First read the policy, then pay back |
| **unordered** | Same calls, any order | Collect information |
| **subset** | **No extra** tool was called | An extra call would be dangerous |
| **superset** | **No tool is missing**, extra ones are allowed | A certain check has to happen |

One reference (check, then book), five runs, all four modes:

```python
from agentevals.trajectory.match import create_trajectory_match_evaluator
from langchain.messages import AIMessage, HumanMessage, ToolMessage

from helpers import call, script

check = call("check_seats", movie="Dune")
book = call("book_seats", movie="Dune", seats=2)

reference = [
    HumanMessage("Book 2 seats for Dune"),
    check, ToolMessage("12 seats left for Dune", tool_call_id="1"),
    book, ToolMessage("Booked 2 seats for Dune", tool_call_id="2"),
    AIMessage("Done."),
]
runs = {
    "same path": [check, book],
    "other order": [book, check],
    "extra call": [check, call("check_seats", movie="Alien"), book],
    "call missing": [book],
    "no tool": [],
}
modes = ["strict", "unordered", "subset", "superset"]

def score(messages, mode, **options):
    evaluator = create_trajectory_match_evaluator(trajectory_match_mode=mode, **options)
    return evaluator(outputs=messages, reference_outputs=reference)["score"]

trajectories = {}
print(" " * 12, *modes)
for name, calls in runs.items():
    agent = build_agent(script(*calls, "2 seats for Dune are booked."))
    trajectories[name] = ask(agent, "Book 2 seats for Dune")
    scores = [str(score(trajectories[name], mode)).ljust(len(mode)) for mode in modes]
    print(f"{name:12}", *scores)
```

```output
             strict unordered subset superset
same path    True   True      True   True
other order  False  True      True   True
extra call   False  False     False  True
call missing False  False     True   False
no tool      False  False     True   False
```

- **Call ids and wording are ignored.** The final answers here are not the reference's "Done."
- **`True` doesn't mean a good answer.** Check the final message too, or use a judge

> [!WARNING]
> **`subset` passes an agent that did nothing.** No tool at all is also "no extra tool". Combine it with `superset`, or with a check of the final answer. *(Found in testing; the docs don't say this.)*

### Tuning how arguments match

- By default, two tool calls are equal only with the same tool and the **same arguments**. Our tools accept "dune" and "Dune", the evaluator doesn't:

```python
lower = ask(build_agent(script(
    call("check_seats", movie="dune"), call("book_seats", movie="dune", seats=2), "Booked.",
)), "book 2 for dune")

def same_booking(a: dict, b: dict) -> bool:
    return a["movie"].lower() == b["movie"].lower() and a.get("seats") == b.get("seats")

print("default:     ", score(lower, "strict"))
print("ignore:      ", score(lower, "strict", tool_args_match_mode="ignore"))
print("own function:", score(lower, "strict", tool_args_match_overrides={
    "check_seats": same_booking, "book_seats": same_booking}))
```

```output
default:      False
ignore:       True
own function: True
```

- `tool_args_match_mode`: `"exact"` (default), `"ignore"`, `"subset"` or `"superset"`
- `tool_args_match_overrides`: per tool, a mode, a list of argument names to compare, or a function `(a, b) -> bool`
- **`"ignore"` would also pass a booking of 200 seats.** For arguments that matter, write the function

### LLM as judge

- `create_trajectory_llm_as_judge` asks a model to grade the trajectory. No reference is needed, but you can give one

```python
from agentevals.trajectory.llm import (
    TRAJECTORY_ACCURACY_PROMPT, create_trajectory_llm_as_judge)

judge = create_trajectory_llm_as_judge(
    model="openai:gpt-5.4-mini",
    prompt=TRAJECTORY_ACCURACY_PROMPT,
)
for name in ("same path", "no tool"):
    result = judge(outputs=trajectories[name])
    print(f"{name:10} {result['score']!s:6} {result['comment']}")
```

```output
same path  True   Checked the seats, then booked.
no tool    False  It says booked, but called no tool.
```

- The result has a `score` and the judge's reason as `comment` (scripted here, a real judge writes its own)
- **Always pass `prompt=`,** because it decides what the judge sees:

| `prompt=` | The judge sees |
|---|---|
| `TRAJECTORY_ACCURACY_PROMPT` | The run. If you pass `reference_outputs=`, it is dropped without a warning |
| `TRAJECTORY_ACCURACY_PROMPT_WITH_REFERENCE` (the default) | The run and your reference. If you pass none, an empty reference |
| Your own text with `{outputs}` in it | Your rules and the run, for example "The seats must be checked before they are booked". Without `{outputs}` it grades a run it never saw |

- `continuous=True` gives a number from 0 to 1, `choices=[0.0, 0.5, 1.0]` one of these numbers
- **Test the judge too** (*added by Claude*): grade about 20 runs yourself, and count how often the judge agrees
- Every evaluator has an async version: put `async` after `create_`. An `async def` test also needs the plugin `pytest-asyncio` and `@pytest.mark.asyncio`, or pytest fails it

### Run evals in LangSmith

- Log evaluator results to LangSmith to track experiments over time. Set `LANGSMITH_API_KEY` and `LANGSMITH_TRACING=true` first (15.5)
- **Option 1, the pytest integration:** mark the test, log inputs and outputs, and **assert the score**

```python
# test_langsmith.py
import pytest
from agentevals.trajectory.llm import (
    TRAJECTORY_ACCURACY_PROMPT, create_trajectory_llm_as_judge)
from langsmith import testing as t

from cinema import build_agent
from helpers import ask

@pytest.mark.integration
@pytest.mark.langsmith
def test_booking():
    question = "Book 2 seats for Dune"
    messages = ask(build_agent("openai:gpt-5-mini"), question)
    t.log_inputs({"question": question})
    t.log_outputs({"messages": messages})

    judge = create_trajectory_llm_as_judge(
        model="openai:gpt-5.4-mini", prompt=TRAJECTORY_ACCURACY_PROMPT)
    result = judge(outputs=messages)
    assert result["score"] is True, result["comment"]
```

- A plain `pytest` run already saves the results in LangSmith. `--langsmith-output` also prints them as a table (needs the extra `langsmith[pytest]`)
- A dry run saves nothing and needs no account. Keep `LANGSMITH_TRACING` off, or the agent's traces are still sent:

```bash
LANGSMITH_TEST_TRACKING=false pytest -q -m integration test_langsmith.py
```

```output
FAILED test_langsmith.py::test_booking - AssertionError: It says booked, but called no tool.
1 failed in 1.94s
```

- **Without the `assert`, this test passes whatever the judge says.** The example in the docs has none (checked)
- **Option 2, `evaluate` on a dataset.** Here as a dry run, with a local example:

```python
from uuid import uuid4

import langsmith as ls
from langchain_core.messages import convert_to_openai_messages
from langsmith.schemas import Example

agent = build_agent("openai:gpt-5-mini")

def run_agent(inputs):
    with ls.tracing_context(enabled=False):              # dry run: no traces
        return {"messages": agent.invoke(inputs)["messages"]}

example = Example(
    id=uuid4(),
    inputs={"messages": [{"role": "user", "content": "Book 2 seats for Dune"}]},
    outputs={"messages": convert_to_openai_messages(reference)},
)
results = ls.Client().evaluate(
    run_agent,
    data=[example],
    evaluators=[create_trajectory_match_evaluator(trajectory_match_mode="superset")],
    num_repetitions=3,                                   # every example three times
    upload_results=False,                                # dry run: no experiment
)
for row in results:
    result = row["evaluation_results"]["results"][0]
    print(result.key, result.score)
```

```output
Starting evaluation of experiment: definite-reading-55
trajectory_superset_match True
trajectory_superset_match False
trajectory_superset_match True
```

- To save the experiment in LangSmith, take out both dry-run parts and pass the name of your dataset: `data="cinema-cases"`
- **`run_agent` must return a dict with `messages`.** The docs' example returns the bare list. Then every `score` is `None`, with a `ValueError` in the log (checked)
- The dataset needs two fields per example:
  - **input:** `{"messages": [...]}`, the messages to call the agent with
  - **output:** `{"messages": [...]}`, the expected message history. For `unordered`, `subset` and `superset` you can keep only the assistant messages, for `strict` you can't

> [!CAUTION]
> **🔒 Docs vs package: `upload_results=False` alone still sends traces**
> - The docs say it records nothing, not even the traces of your app. For a LangChain agent that is not true (checked, `langsmith` 0.18.2)
> - Without the `tracing_context` line, one question sent 11 runs, with the question and the answers in them. `LANGSMITH_TRACING=false` didn't stop it

> [!IMPORTANT]
> **🏭 In production.** *Added by Claude.*
> - Turn real failures from traces into eval cases, so the list grows with every incident
> - Run the evals before a change is merged, and block it when the score falls
> - Look at cost and time next to the score. A "better" prompt that costs twice as much should be visible

## 15.5 Tracing with LangSmith

> [!IMPORTANT]
> **🎤 "Your agent gave a wrong answer yesterday. How do you find out why?"**
>
> *"I open the trace. It shows every step of that run: what the model got, which tool it called, what came back, and how long it took. In LangChain I turn it on with environment variables, no code change. Then I see whether the model chose badly, or the tool returned something wrong."*

**Picture this.** A plane has a flight recorder. You don't need it on a good day. When something goes wrong, it tells you what happened, second by second.

### What a trace looks like, without an account (*added by Claude*)

This small tracer prints the tree of one run on your own machine:

```python
from langchain_core.tracers import BaseTracer

from cinema import build_agent

class TreeTracer(BaseTracer):
    """Prints a finished trace as a tree."""

    def _persist_run(self, run):                  # called once, with the finished root run
        self.show(run)

    def show(self, run, depth=0):
        print("  " * depth + f"{run.run_type}: {run.name}")
        for child in run.child_runs:
            self.show(child, depth + 1)

agent = build_agent("openai:gpt-5-mini")
question = {"messages": [("user", "Seats for Dune? Write to ana@example.com")]}
agent.invoke(question, {"callbacks": [TreeTracer()]})
```

```output
chain: cinema_agent
  chain: model
    llm: ChatOpenAI
  chain: tools
    tool: check_seats
  chain: model
    llm: ChatOpenAI
```

**What happened?** Read it from top to bottom: the model was asked, a tool ran, the model was asked again. That is the agent loop from [Chapter 6](06-agents-and-memory.md). LangSmith shows the same tree, with the inputs, the outputs and the time of every line.

### Turn it on

**No code change.** Set these variables and run the agent as usual:

```bash
# .env
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=<your-api-key>
LANGSMITH_AGENT_ID=cinema-agent
LANGSMITH_AGENT_ENVIRONMENT=local
```

Before the first trace, create the agent in LangSmith once: "+ New agent", then "Connect an existing agent".

> [!WARNING]
> **A mistake in these settings loses the traces silently.** The agent still answers, and only the log says something. So after every change, check that one trace really arrives.

> [!CAUTION]
> **🔒 A trace stores everything that the agent saw,** also names and email addresses. How to keep them out: below. *Added by Claude.*

> [!TIP]
> **First read done.** You can test an agent without a key, keep the paid tests apart, measure how often it is right, and read a trace. Go on to [Chapter 16](16-tutorials-knowledge-base-sql-and-voice.md) for three projects, or to [Chapter 17](17-interview-questions.md) for practice questions.

*Later reading.*

### More about the settings

- Why an agent needs traces at all: [Chapter 2](02-langchain-family-and-harness-engineering.md), 2.2
- **The agent's id:** you choose it, in lowercase letters, digits and hyphens. It can't be changed later
  - In code: `ls.Client().agents.create(id="cinema-agent", name="Cinema agent")`, with a personal or service key. A tracing key can't do it
- The environment is `local`, `development`, `staging` or `production`
- Older workspaces are organised by project. There you set `LANGSMITH_PROJECT` instead of the two agent variables
- The root of the tree is called `LangGraph`, or the `name=` that you gave to `create_agent`

**What goes wrong, and what the log says** (all checked):

| Mistake | What the log says |
|---|---|
| A wrong environment name, such as `prod` | `Address environment must be one of local, development, staging, production` |
| `LANGSMITH_AGENT_ENVIRONMENT` is missing | `An address needs LANGSMITH_AGENT_ENVIRONMENT as well` |
| `LANGSMITH_PROJECT` next to the agent variables | `... are both set in the environment ... Unset one of them` |
| A wrong API key | `LangSmithAuthError: Authentication failed` |
| LangSmith can't be reached | `Failed to multipart ingest runs: Connection error` |
| The program is killed right after the answer. A normal exit waits for the upload | Nothing. The trace is missing, or never finished |

### Trace only some calls, and choose where they go

```python
import langsmith as ls

with ls.tracing_context(
    enabled=True,                                               # trace this call
    address=ls.agent_address("cinema-agent", "production"),     # where the trace goes
    tags=["v1.0"],                                              # to filter in LangSmith
    metadata={"user_id": "u42"},
):
    agent.invoke(question)

agent.invoke(question)                    # not traced, if LANGSMITH_TRACING is not set
```

- It prints nothing: the trace goes to LangSmith. *Checked* with a local stand-in for LangSmith: one trace arrived, for the first call only
- **`enabled=False`** switches tracing off for a block, even with `LANGSMITH_TRACING=true`
- **Tags and metadata** arrive on the root run and on every child run, so you can filter on any step. They also work in the config: `agent.invoke(question, {"tags": [...], "metadata": {...}})`
- Settings in `tracing_context` win over the environment variables

### Find and score traces

- **One answer:** choose the trace's id yourself, `run_id = ls.uuid7()`, and pass it: `agent.invoke(question, {"run_id": run_id})`. Log it next to the answer, and support can open exactly that trace
- **One conversation:** LangSmith groups traces by the `thread_id` in their metadata. The `thread_id` you pass for the checkpointer is copied there by itself (checked)
- **One user:** put a `user_id` in the metadata
- **Online evals** (15.4): in LangSmith, open the environment's **Online Evaluators** tab and add an LLM judge or a check in code. It scores new traces that match your filter, or only a sample of them to save cost

### Keep personal data out of traces

An **anonymizer** replaces what matches a pattern, before a trace leaves your machine:

```python
from langsmith.anonymizer import create_anonymizer

mask = create_anonymizer([{"pattern": r"[\w.+-]+@[\w-]+\.\w+", "replace": "<email>"}])
print(mask({"content": "Write to ana@example.com"}))

ls.configure(client=ls.Client(anonymizer=mask))        # for all traces from now on
```

```output
{'content': 'Write to <email>'}
```

- It looks 10 levels deep into nested data. Anything deeper is sent as it is, unless you pass a larger `max_depth=` (checked)

> [!CAUTION]
> **🔒 Security: a trace stores everything the agent saw**
> - Every step stores the messages again. *Checked:* the email address of our example was in one trace **10 times**. With the anonymizer 0 times, and the model still saw the real address
> - To send no content at all: `LANGSMITH_HIDE_INPUTS=true` and `LANGSMITH_HIDE_OUTPUTS=true`. The runs still arrive, with `{}` as inputs and outputs
> - Put ids in metadata (`user_id`), never names, emails or account numbers
> - Set a retention period in LangSmith that matches your privacy policy
> - *Added by Claude.*

### Plans and limits

| Plan | Price | Traces included | Seats |
|---|---|---|---|
| Developer | Free | 5,000 base traces a month, then pay-as-you-go | 1 |
| Plus | $39 per seat a month | 10,000 base traces a month, then pay-as-you-go | Unlimited |

- Base traces are kept for **14 days**; extended traces (180 days) cost extra. By default, experiments (15.4) and traces scored by an online eval are extended ones
- The free tier is enough for learning. Paid tiers matter only for production traffic
- Read from the LangSmith pricing page in December 2026. Check before budgeting

### LangSmith Engine: an agent that watches your agent

- Tracing shows you what happened. **Engine** reads those traces for you and turns repeating patterns into **recommendations**, each with a diagnosis and a proposed fix
- It scans each agent environment you connect, on a schedule. You can give it goals, such as a lower cost per conversation

```mermaid
flowchart TD
    T[("Production traces<br/>+ feedback")] --> D["Detect<br/>errors · odd behaviour · silent wrong answers"]
    D --> G["Diagnose<br/>root cause, using traces + your repo"]
    G --> F["Propose fix<br/>a pull request to prompts or code"]
    F --> K["Track<br/>attach new matching traces, build dataset examples"]
    K -->|pattern comes back| D
```

- Connecting a GitHub or GitLab repo is optional but gives better diagnoses. Engine opens PRs but **never merges** them
- It learns from what you do: closing a recommendation, marking it "Incorrectly Flagged", changing its severity, opening a PR
- Engine is **metered separately** from traces, in LangChain Standard Units (LSUs, $1 each). The default org limit is 750 LSUs a month; at the limit, new runs pause. You can set a lower limit per environment
- **Insights** is the other tool that reads your traces: it sorts them into groups and counts them, so you see how people use the agent
- Fix validation (replaying traces against a fix) is beta and LangSmith Cloud only

> [!IMPORTANT]
> **🏭 In production**
> - Treat Engine's PRs like a junior engineer's: review every one, and make sure its proposed dataset examples go into your eval set (15.4) so the fix stays fixed. Set the LSU cap deliberately, not by default
> - *Added by Claude.*

## 15.6 Questions from the class

- None. This chapter comes from the LangChain docs only

## 15.7 Interview corner

**What interviewers listen for:** you test your own code **without a model**, you check structure and not words, and you have a list of questions that decides whether a change may ship.

The 🎤 boxes above are your first answers. These questions go a step further.

### 🟡 Intermediate

<details class="qa"><summary>1. How do you keep paid tests out of the normal run?</summary>

- A pytest marker plus `addopts = -m "not integration"`. On purpose: `pytest -m integration`
- *Stronger answer:* run the unit tests with `--block-network`, so a test that forgot its fake fails instead of costing money

</details>

<details class="qa"><summary>2. When would you use an LLM judge?</summary>

- When there is no fixed path and you want to judge quality
- *Stronger answer:* it costs tokens and varies, so I use it in evals, not at every commit. Before I trust it, I compare its scores with my own on about 20 runs

</details>

### 🔴 Senior

<details class="qa"><summary>3. You change the system prompt. How do you know that nothing broke?</summary>

- Unit tests first, then the eval set, compared with the last release
- *Stronger answer:* the eval set comes from real traces, runs each case several times, and also shows cost and time. I release to a few users first and watch the production traces

</details>

<details class="qa"><summary>4. Your integration tests are slow, cost money and fail at random. What do you change?</summary>

- Check structure, never exact text. A small model, a token limit, one behaviour for each test. Record and replay with cassettes
- *Stronger answer:* match cassettes on the request **body**, or a changed prompt replays the old answer and still passes. Filter every provider's key header, and look at cassettes before you commit them

</details>

<details class="qa"><summary>5. A refund agent must read the policy before it refunds, and must never call <code>send_payment</code> on its own. Which checks?</summary>

- `strict` for the order: policy first, then refund. `subset`, so that no other tool is called
- *Stronger answer:* `subset` alone passes an agent that did nothing, so combine it with `superset` or a check of the answer

</details>

<details class="qa"><summary>6. Tracing is "on", but no traces show up. What do you check?</summary>

- `LANGSMITH_TRACING=true`, a valid key, and the server reachable. Agent id **and** environment set, the environment one of the four allowed names. Not `LANGSMITH_PROJECT` at the same time
- A program that is killed right after the answer loses its trace without any warning
- *Stronger answer:* with each of these mistakes the agent still answers. So I send one trace at the start and check that it arrives

</details>

<details class="qa"><summary>7. LangSmith Engine proposes a fix as a pull request. Would you let it ship?</summary>

- Not without a review. It never merges by itself, and its diagnosis is only as good as the traces that it saw
- *Stronger answer:* I check the fix with the eval set, keep the examples that Engine built, and limit what it may spend

</details>

<details class="qa"><summary>8. A booking agent may spend money only after a person says yes. How do you prove it?</summary>

- A unit test with a fake model that asks for the booking tool: the run must pause, and nothing is booked. Then answer "reject" and check again
- *Stronger answer:* take the approval out once and see the test fail. And run the same request against the real model in the evals, because a unit test never shows whether it tries another way

</details>

<details class="qa"><summary>9. All evals pass before the release, but users complain. What is missing?</summary>

- **Offline evals** test only the questions that you thought of. **Online evals** score real traffic
- *Stronger answer:* it is a loop. Read the traces behind the complaints, make each one a new offline case, fix it, and watch the online score

</details>

> [!TIP]
> **🧩 Design question to practise:** *"Set up quality checks for a support agent that 5 engineers change every week."* Which tests run where, who looks after the list of questions, and what stops a bad release?

## Cheat sheet

```python
class ScriptedModel(GenericFakeChatModel):                   # unit tests: scripted replies
    def bind_tools(self, tools, **kwargs):
        return self

tool_call = ToolCall(name="check_seats", args={"movie": "Dune"}, id="1")
model = ScriptedModel(messages=iter([AIMessage("", tool_calls=[tool_call]), "Done."]))
result = create_agent(model, tools=[check_seats]).invoke(question)

# pytest.ini:  markers = integration: real LLM APIs     addopts = -m "not integration"
# pytest --block-network       a test that forgot its fake fails
# pytest --record-mode=once    vcr_config: filter every key header, "body" in match_on

evaluator = create_trajectory_match_evaluator(trajectory_match_mode="superset")
evaluator(outputs=result["messages"], reference_outputs=reference)["score"]
judge = create_trajectory_llm_as_judge(
    model="openai:gpt-5.4-mini", prompt=TRAJECTORY_ACCURACY_PROMPT)
judge(outputs=result["messages"])["score"]

# .env: LANGSMITH_TRACING, ..._API_KEY, ..._AGENT_ID, ..._AGENT_ENVIRONMENT
mask = create_anonymizer([{"pattern": EMAIL, "replace": "<email>"}])
ls.configure(client=ls.Client(anonymizer=mask))
with ls.tracing_context(enabled=True, tags=["v1.0"], metadata={"user_id": "u42"}):
    agent.invoke(question, {"run_id": ls.uuid7()})       # trace one call, with your own id
```

## Recap

- **Three layers:** unit tests with a fake model, integration tests with the real one, evals with a score
- **The model comes in from outside,** so a test can pass a fake
- **The fake's answers are scripted.** So check which tools ran, what the model was shown, and what was **not** done
- **With a real model, check the structure,** never the exact words. Leave these tests out of the normal run
- **An eval case has two checks:** the tools and the answer. Run it several times
- **A trace** shows every step of one run. It is turned on with environment variables, and it stores everything that the agent saw

## Practice

**After the first read:**

1. Say the answer of each 🎤 box aloud, without looking
2. Write a test with a fake model that proves that your agent calls a tool once. Let two tests share the fake and read the error
3. Add the `integration` marker and `pytest.ini`. Show that the normal run skips the paid test
4. Write three eval cases for your own agent and run each five times. Which check fails more often, the tools or the answer?
5. Print a trace with `TreeTracer`

**After the later sections:**

6. Test that `book_seats` waits for approval. Then remove the middleware and see the test fail
7. Run all tests without a key. Do your unit tests still run? Use the docs' fixture first, then the one from 15.3
8. Record a cassette, change the prompt and run again. Then take `"body"` out of `match_on` and run again
9. Score one run in all four modes. Add an extra tool call and see which modes fail
10. Trace one call with `tracing_context(enabled=True, tags=..., metadata=...)`. Find it in LangSmith, and filter by the tag

## How this chapter was checked

- **Rewritten for a first read (2026-12-28).** The section numbers are the same as before. Each section starts with an answer to say aloud, and the everyday stories are new. **The code and the output boxes did not change,** so the check below still holds for them. Interview questions that only repeated a 🎤 box were removed
- The stories, the 🎤 answers and the interview questions are added by Claude

**Earlier check (2026-12-25):**

- **2026-12-25, the output boxes:** every box is real output, from `langchain` 1.5.0 and 1.7.1 with the same text on both
- **Also used:** `langgraph` 1.2.25 and 1.3.5, `langchain-core` 1.9.6, `langsmith` 0.18.2, `agentevals` 0.0.9, `pytest` 9.2.0, `pytest-recording` 0.15.0, `vcrpy` 10.0.0
- **The models are scripted,** the judge too. In the unit tests by the fake model from 15.2, elsewhere by a local stand-in for the OpenAI API. The agents, tools, tests, evaluators and traces are real
- **LangSmith was a local stand-in server** that recorded every run the SDK sent. No account was used
- Of pytest's output only the summary and the `FAILED` lines are shown, at a width of 110 characters
- **Corrected while running them:**
  - The docs' filter for cassettes misses the key headers of Gemini and Azure OpenAI
  - The docs' LangSmith test has no `assert`, and its judge never sees the reference. Their `evaluate` example returns a list, so nothing is scored
  - The docs' key fixture skips the unit tests as well
  - The docs say `upload_results=False` records no traces. For a LangChain agent it sends them
  - Older text of this chapter: LSU means LangChain Standard Unit, and a wrong setting does log a clear warning
- **One home per topic:** why tracing matters is in 2.2, `.env` in 1.4, testing a tool alone in 5.2, approvals in 7.6. This chapter is the home of fake models, cassettes, evals and trace settings
- **Checked, but not in a box:**
  - 15.2: a third call raises `StopIteration`, inside an agent `RuntimeError`; the plain `GenericFakeChatModel` raises `NotImplementedError` in an agent with tools; the tools offered to the model can be recorded in `bind_tools`
  - 15.3, cassettes: a Gemini and an Azure OpenAI key, recorded with both filters; a replay with nothing listening at the recorded address; no cassette and no option is an error; without any key the client doesn't start
  - 15.3, `.env` with tracing on: two unit tests sent 14 runs, with `LANGSMITH_TRACING=false` none
  - 15.4: every row of the prompt table; what a plain `pytest` run sends; `continuous` and `choices`; both async evaluators; an unmarked `async def` test fails; assistant messages alone as reference, in all four modes
  - 15.5: every row of the settings table; `enabled=False`; a trace id of your own; `thread_id`, tags and metadata on every run; hidden inputs and outputs; the anonymizer and its depth
- **Not run:** any real model or judge, a real LangSmith account, saved experiments, `agents.create`, Engine, Insights and online evals. Plans and prices were read, not tested
- **Added by Claude:** the approval test, the marker check in the key fixture, `"body"` in `match_on`, the eval set and its five runs per case, testing the judge, and `TreeTracer`
  - Also the 🔒 and 🏭 boxes, the design question and the cheat sheet

## Sources and further reading

- LangChain docs, read 2026-12-25: [Test](https://docs.langchain.com/oss/python/langchain/test/index), [Unit testing](https://docs.langchain.com/oss/python/langchain/test/unit-testing), [Integration testing](https://docs.langchain.com/oss/python/langchain/test/integration-testing), [Evals](https://docs.langchain.com/oss/python/langchain/test/evals) and [LangSmith Observability](https://docs.langchain.com/oss/python/langchain/observability)
- LangSmith docs, evaluation: [Evaluation concepts](https://docs.langchain.com/langsmith/evaluation-concepts), [Trajectory evals](https://docs.langchain.com/langsmith/trajectory-evals), [pytest](https://docs.langchain.com/langsmith/pytest), [Run an evaluation locally](https://docs.langchain.com/langsmith/local) and [Online evaluators](https://docs.langchain.com/langsmith/online-evaluations-llm-as-judge)
- LangSmith docs, tracing: [Create an agent](https://docs.langchain.com/langsmith/create-an-agent), [Log traces to an agent](https://docs.langchain.com/langsmith/log-traces-to-agent), [Threads](https://docs.langchain.com/langsmith/threads), [Mask inputs and outputs](https://docs.langchain.com/langsmith/mask-inputs-outputs) and [Usage and billing](https://docs.langchain.com/langsmith/usage-and-billing)
- [LangSmith Engine](https://docs.langchain.com/langsmith/engine) and [LangSmith pricing](https://www.langchain.com/pricing)
- [`agentevals`](https://github.com/langchain-ai/agentevals), [`pytest-recording`](https://github.com/kiwicom/pytest-recording) and OpenAI's [reasoning guide](https://developers.openai.com/api/docs/guides/reasoning) (how thinking counts toward the token cap)

Previous: [Chapter 14, Handoffs, skills, router and custom workflows](14-handoffs-skills-router-and-custom-workflows.md) · Next: [Chapter 16, Build-along tutorials](16-tutorials-knowledge-base-sql-and-voice.md)
