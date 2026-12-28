# Chapter 15: Testing agents and tracing

## 15.1 Three layers of testing

```mermaid
flowchart TB
    E["Evals<br/>trajectory, LLM judge<br/>few, slow, run nightly or before release"]
    I["Integration tests<br/>real model, structure checks<br/>some, run on demand"]
    U["Unit tests<br/>fake model, exact asserts<br/>many, fast, every commit"]
    E --- I --- U
```

- A model decides its own next step, so exact outputs change between runs
- **Unit tests:** small, deterministic pieces, with an in-memory fake instead of the model
- **Integration tests:** real network calls, to check keys, schemas and wiring
- **Evals:** score the **trajectory** (the sequence of messages and tool calls), by matching or by an LLM judge
- Agent apps lean on integration tests more, since many parts are chained and flaky
- **Use the cheapest layer that can catch the bug.** A tool that isn't connected shows up with a fake model. A badly chosen tool shows up only with a real one
- Test each tool on its own first, without an agent ([Chapter 5](05-tools.md), 5.2)

### The agent we will test

- One small cinema agent, used in every layer of this chapter:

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

- **The model is an argument.** The app passes a real model, a test passes a fake one. With the model fixed inside the function, every test would need an API key
- `**options` lets a test add a checkpointer or middleware
- **All model replies in this chapter are scripted,** later also those of `gpt-5-mini`. They show how the code works, not how well a model chooses

## 15.2 Unit tests with a fake model

- Swap the real LLM for an in-memory **fake** (a fixture) and script its exact replies: text and tool calls
- Fast, free and repeatable. No API keys, no network
- **Test the plumbing offline first.** A scripted model proves your tools, state and middleware work. It does not prove a real model chooses well

### The scripted model: `GenericFakeChatModel`

- `GenericFakeChatModel` takes an **iterator** of replies, one per call
- Each reply is an `AIMessage` or a plain string. It works with `invoke` and with streaming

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

- It ignores the question and gives the next reply. A plain string becomes an `AIMessage`
- **When the replies run out, it fails.** A third call raises `StopIteration`. Inside an agent you see `RuntimeError: generator raised StopIteration`
- **Plain text only:** `FakeListChatModel(responses=["Yes", "No"])` takes a **list of strings** and **cycles** back to the first when it runs out: Yes, No, Yes, ...

### Test a tool-calling loop

- To script a tool loop, give two replies: a tool call, then the final answer
- `GenericFakeChatModel` has **no `bind_tools`**, and `create_agent` calls it when tools are passed. Subclass it, once for all tests:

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

- Now a whole agent run needs no API key:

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

- These four messages are the **trajectory**: question, tool call, tool result, answer
- Only the two `ai` lines are scripted. The agent and the tool really ran

### Share fake models with pytest fixtures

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

- The first test checks **exactly one** tool call, and the **tool name**. The second checks the **final answer**
- The fake returns fixed text, so here an exact-text assert is safe. With a real model it is not (15.3)
- An iterator is used up. Build a **new fake per test** (a pytest fixture that returns a fresh one)
- *Shown here and below: only the summary and `FAILED` lines of pytest*

> [!NOTE]
> **Keep the fixture at the default `function` scope.** It then builds a fresh model for each test. A `module` or `session` scope shares one iterator, so later tests fail once it runs out.

- The same file with `@pytest.fixture(scope="module")`:

```output
FAILED test_unit.py::test_answer - RuntimeError: generator raised StopIteration
1 failed, 1 passed in 0.73s
```

### Several turns with `InMemorySaver`

- For several turns, add `checkpointer=InMemorySaver()` and reuse one `thread_id`
- `seen` holds what the model was given. Here the second turn, with and without memory:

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

- **Check what the model was shown, not the scripted answer.** The answer looks right both times, even though the second agent has no memory
- The same check works for middleware: a summary, a shortened history, masked personal data, a prompt that changes per user
- To check which **tools** were offered, store `[t.name for t in tools]` in `bind_tools` the same way

### Test that a risky tool waits for approval (*added by Claude*)

- The agent must stop and ask before it books ([Chapter 7](07-middleware.md), 7.6). The test checks both halves: it asked, and nothing was booked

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

- **See a new test fail once.** A safety test that can't fail protects nothing. First as it is, then with the `middleware=` line removed:

```output
1 passed in 0.59s
FAILED test_approval.py::test_booking_waits - AssertionError: the agent did not ask
1 failed in 0.77s
```

## 15.3 Integration tests

- Real network calls: the components work together, credentials are valid, latency is acceptable

### Assert on structure, not content

- **Assert on structure, not content:** the right tool was called, the last message is an `AIMessage`, it is not empty
- Check message types, tool-call names, argument shapes and message count. Never an exact answer string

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

### Separate unit and integration tests

- Integration tests are slower and need credentials. Run unit tests on every change; keep integration tests for CI or pre-deploy checks
- **Keep them apart** with a marker, and exclude it by default:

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

- In `pyproject.toml` the same two settings go under `[tool.pytest.ini_options]`, with `markers` as a list
- **A test that forgot its fake calls the real API,** slowly and for money. The option `--block-network` makes it fail instead (`uv add --dev pytest-recording`). Here on the test with the real model:

```bash
pytest -q -m integration --block-network
```

```output
FAILED test_real.py::test_seats - RuntimeError: Network is disabled for host '162.159.140.245'
1 failed, 3 deselected in 1.76s
```

- Use it for the unit tests in CI: `pytest --block-network`

### Manage API keys

- **Keys:** read from environment variables, so they stay out of source control
  - Locally from `.env`, with `load_dotenv()` in `conftest.py` ([Chapter 1](01-introduction-to-langchain.md), 1.4). In CI from your provider's secret store, for example GitHub Actions secrets
- A `conftest.py` fixture checks the key and skips the integration tests when it is missing:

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

- The version in the docs has no marker check. `pytest -q` without a key, first with the docs' version, then with this one:

```output
3 skipped, 1 deselected in 0.85s
3 passed, 1 deselected in 0.47s
```

> [!WARNING]
> **Two traps (both checked)**
> - **`autouse=True` runs the fixture for every test.** With the docs' version, a laptop without a key silently tests nothing
> - **If `.env` turns tracing on, unit tests send traces too** (15.5). Run them with `LANGSMITH_TRACING=false pytest`. `load_dotenv()` leaves a variable alone that is already set

### Reduce cost and latency

- **Smaller models,** when the test only checks tool calling and response shape
- **Cap output tokens** on the chat model, so no test pays for a long answer: `init_chat_model("openai:gpt-5-mini", max_tokens=2000)`
  - A reasoning model's hidden thinking counts too. With a small cap the answer can come back **empty**, and you still pay
- **One behaviour per test.** Avoid long multi-call scenarios when a single turn proves the point
- **Run selectively:** only in CI or before deploy, using the marker above
- A tool that is slow, costs money or doesn't exist yet can be played by a model: `LLMToolEmulator` ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.11)

### Record and replay HTTP calls

- `vcrpy` records each HTTP request and response into a YAML **cassette**. The `pytest-recording` plugin wires it into pytest
- First run: real calls, cassette saved. Later runs: replayed from the file, with no network and no cost

```mermaid
flowchart TD
    T[Test run] --> Q{Cassette for<br/>this test?}
    Q -->|"no, record mode once"| R[Real API call<br/>save the cassette]
    Q -->|yes| M{Request matches<br/>a recorded one?}
    M -->|yes| P[Replay the saved response<br/>no network, no cost]
    M -->|no| F[Test fails<br/>delete the cassette, re-record]
```

- `conftest.py`: replace secrets in the cassettes before they are written, and say what must match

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

- An eval scores the agent's **trajectory**: the messages and tool calls it produced
- Integration tests check basic correctness. Evals score behaviour against a **reference** or a **rubric**, which catches regressions when prompts, tools or models change
- **Offline evals** run before a release, on questions you chose, with the expected result. This section is about them
- **Online evals** score real traffic after the release, where nobody knows the expected result. LangSmith runs them on your traces (15.5)

### Your first eval set, with no extra library (*added by Claude*)

- Start here before adopting `agentevals` or LangSmith datasets: a list of real questions, the tools each **should** use, and one fact the answer must contain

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

- **Two checks per case:** the trajectory (right tools, or no tool) and the outcome (key fact present). Most regressions show up in one of them
  - "Book 2 for Dune" got the right answer five times. Twice the agent booked without checking the seats, and only the tool check saw it
- **Run each case several times.** A real model can be right once and wrong the next time. One run says 0% or 100%, five runs say 60%
- Grow `CASES` from real traces: every bug report becomes a case
- Run it before every prompt, model or tool change; a falling pass rate blocks the change

### Ready-made evaluators with `agentevals`

- An evaluator is a function: it takes the outputs (and maybe a reference) and returns a score. Your own one: `def same_tools(*, outputs, reference_outputs)`, returning `{"key": "same_tools", "score": True}`
- The `agentevals` package has ready-made trajectory evaluators: `uv add --dev agentevals`. Two approaches:

| Approach | Needs a reference? | Cost | When to use |
|---|---|---|---|
| Trajectory match | Yes | Free, deterministic, fast | You know the expected tool calls |
| LLM as judge | Optional | One model call per eval | You want overall quality and reasoning without a fixed path |

### Trajectory match: four modes

| Mode | What it checks | Use case |
|---|---|---|
| **strict** | Same messages and tool calls, same order (the text may differ) | A required sequence, such as a policy lookup before authorising |
| **unordered** | Same tool calls, any order | Information gathering where order does not matter |
| **subset** | The agent calls **no tool outside** the reference | The agent must not exceed its expected scope |
| **superset** | The agent calls **at least** the reference tools (extras allowed) | Minimum required actions were taken |

- One reference (check, then book), five runs, all four modes:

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
- **Pick the mode to match the risk.** `subset` when an extra call is dangerous (a payment tool), `superset` when a missing step is the risk
- **A trajectory score of `True` does not mean a good answer.** Add a check on the final message, or a judge

> [!WARNING]
> **`subset` passes an agent that did nothing.** Calling no tool is "no tool outside the reference". Pair `subset` with `superset`, or with a check on the final answer. *(Found in testing; the docs do not say this.)*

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
> - An LLM judge sends its own runs too. In a dry run, call it inside `tracing_context(enabled=False)` as well

> [!IMPORTANT]
> **🏭 In production**
> - Turn real failures from traces into eval cases; your eval set should grow with every incident
> - Run evals in CI before a prompt, model or tool change ships, and block the merge if the score drops
> - Track cost and latency per eval run next to accuracy, so a "better" prompt that doubles cost is visible
> - *Added by Claude.*

## 15.5 Tracing with LangSmith

- Why an agent needs traces: [Chapter 2](02-langchain-family-and-harness-engineering.md), 2.2. This section is the how
- Agents built with `create_agent` support tracing through **LangSmith** out of the box. A trace records every step: model calls, tool calls, inputs and outputs

### What a trace looks like, without an account (*added by Claude*)

- A small callback handler prints the tree of one run on your own machine:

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

- One root run per `invoke`, named `LangGraph`, or the `name=` given to `create_agent`
- A `model` or `tools` child per step, and under each the LLM call or the tool run
- LangSmith shows the same tree, with the inputs, outputs and time of every line, and the tokens of every model call

### Turn it on

- **No code change.** Set environment variables and run the agent as usual:

```bash
# .env
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=<your-api-key>
LANGSMITH_AGENT_ID=cinema-agent
LANGSMITH_AGENT_ENVIRONMENT=local
```

- **Create the agent in LangSmith once, before the first trace.** Click "+ New agent", then "Connect an existing agent"
  - You choose its id: lowercase letters, digits and hyphens. It can't be changed later
  - In code: `ls.Client().agents.create(id="cinema-agent", name="Cinema agent")`, with a personal or service key. A tracing key can't do it
- The environment is `local`, `development`, `staging` or `production`
- Older workspaces are organised by project. There you set `LANGSMITH_PROJECT` instead of the two agent variables
- **A settings mistake drops traces silently.** The agent answers as if nothing happened, and only the log knows (all checked):

| Mistake | What the log says |
|---|---|
| A wrong environment name, such as `prod` | `Address environment must be one of local, development, staging, production` |
| `LANGSMITH_AGENT_ENVIRONMENT` is missing | `An address needs LANGSMITH_AGENT_ENVIRONMENT as well` |
| `LANGSMITH_PROJECT` next to the agent variables | `... are both set in the environment ... Unset one of them` |
| A wrong API key | `LangSmithAuthError: Authentication failed` |
| LangSmith can't be reached | `Failed to multipart ingest runs: Connection error` |
| The program is killed right after the answer. A normal exit waits for the upload | Nothing. The trace is missing, or never finished |

- After any settings change, check that one trace actually arrives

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

- An **anonymizer** replaces what matches a pattern, before a trace leaves your machine:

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

- None in the class material for this chapter. It comes from the LangChain docs only

## 15.7 Interview corner

**What interviewers listen for:** you test the **plumbing offline**, assert on structure not words, and have an eval set that gates releases.

### 🟢 Basic

<details class="qa"><summary>1. Why test agents differently from ordinary code?</summary>

- The model chooses the next step, so output text varies. Test structure and trajectory, not exact strings
- *Stronger answer:* push as much as possible down to deterministic unit tests with a fake model

</details>

<details class="qa"><summary>2. How do you unit test an agent with no API?</summary>

- Script a fake chat model that returns a tool call and then an answer, and subclass it to add `bind_tools`
- *Stronger answer:* a fresh fake per test, since the iterator runs out. And assert on what the model was **shown**, because its answers are scripted

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. How do you keep paid tests out of the normal run?</summary>

- A pytest marker plus `addopts = -m "not integration"`; run them with `-m integration`
- *Stronger answer:* run the unit tests with `--block-network`, so a test that forgot its fake fails instead of paying

</details>

<details class="qa"><summary>4. What is a trajectory evaluator?</summary>

- It compares the sequence of messages and tool calls to a reference, in strict, unordered, subset or superset mode
- *Stronger answer:* `subset` checks nothing extra was called; `superset` checks nothing required was missed

</details>

### 🔴 Senior

<details class="qa"><summary>5. When would you use an LLM judge?</summary>

- When there is no fixed expected path and you want a quality score
- *Stronger answer:* it costs tokens and varies, so keep it for evals, not every commit. Before you trust it, compare its scores with your own on about 20 runs

</details>

<details class="qa"><summary>6. You change the system prompt. How do you know nothing broke?</summary>

- Re-run unit tests, then the eval set (trajectory match and an LLM judge), comparing against the last release
- *Stronger answer:* the eval set is built from real traces, runs in CI, runs each case several times, and tracks cost and latency too; ship behind a flag and watch production traces

</details>

<details class="qa"><summary>7. Your integration suite is slow, costs money and fails at random. What do you change?</summary>

- Assert on structure (tool names, message types), never exact text
- Small model, capped `max_tokens`, one behaviour per test, marker so it runs only in CI
- Record and replay with `vcrpy` cassettes for the tests that run often
- *Stronger answer:* match cassettes on the request **body**, or a prompt change replays the old answer and still passes; filter every provider's key header and review cassettes before committing

</details>

<details class="qa"><summary>8. A refund agent must look up the policy before it refunds, and must never call <code>send_payment</code> on its own. Which trajectory checks?</summary>

- `strict` for the required order: policy lookup, then refund
- `subset` so no tool outside the reference is called
- *Stronger answer:* `subset` alone passes an agent that called nothing, so pair it with `superset` or a final-answer check; loosen only noisy arguments with `tool_args_match_overrides`

</details>

<details class="qa"><summary>9. Tracing is "on", but no traces show up. What do you check?</summary>

- `LANGSMITH_TRACING=true` and a valid `LANGSMITH_API_KEY`, and the server reachable
- Both `LANGSMITH_AGENT_ID` and `LANGSMITH_AGENT_ENVIRONMENT` set, with the environment one of `local`, `development`, `staging`, `production`
- Not `LANGSMITH_PROJECT` and the agent variables together
- A process that is killed right after the answer loses its trace without any warning
- *Stronger answer:* with each of these mistakes the agent still answers, and only a warning in the log tells you. So send one trace at startup and check that it arrives

</details>

<details class="qa"><summary>10. LangSmith Engine proposes a fix as a PR. Would you let it ship?</summary>

- Not unreviewed. It never merges on its own, and its diagnosis is only as good as the traces and repo access it has
- Check the fix against the eval set, plus the dataset examples Engine builds from the failing traces
- *Stronger answer:* treat it as a triage assistant. The win is turning silent failures into tracked recommendations with examples; keep humans on the merge, and cap its LSU spend

</details>

<details class="qa"><summary>11. A booking agent may spend money only after a person says yes. How do you prove it?</summary>

- A unit test with a fake model that asks for the booking tool: the run must pause (`__interrupt__`), and nothing is booked yet
- Then resume with "reject" and check again that nothing was booked
- *Stronger answer:* remove the approval once and see the test fail. In evals, run the same request against the real model, because the unit test never shows whether it tries another way

</details>

<details class="qa"><summary>12. All evals pass before the release, but users complain. What is missing?</summary>

- **Offline evals** test only the questions you thought of. **Online evals** score real traffic, where no expected answer exists
- Read the traces behind the complaints, and turn each one into a new offline case
- *Stronger answer:* it is a loop. Online evals find the problem, an offline case reproduces it and proves the fix, and online evals confirm it in production

</details>

> [!TIP]
> **🧩 Design question to practise:** *"Set up quality checks for a support agent that 5 engineers change every week."* Cover unit, integration and eval layers, where each runs, the dataset, and the release gate.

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

- Three layers: unit (fake model), integration (real model, marked and excluded by default), evals (trajectory)
- Make the model an argument of the function that builds the agent, so tests can pass a fake
- `GenericFakeChatModel` needs a `bind_tools` subclass for agents; a fresh fake per test
- The fake's answers are scripted, so check which tools ran, what the model was shown, and what was **not** done
- Assert structure, not words; cap tokens; use small models
- Keys: skip only integration tests when a key is missing, never the whole suite
- Cassettes replay model calls for free; match on the body so a prompt change fails, and filter every key header
- An eval case has two checks, the tools and the answer, and runs several times
- `agentevals` modes: strict, unordered, subset, superset; or an LLM judge. `subset` passes an agent that called nothing
- A test with a judge needs an `assert`. `evaluate` needs a dict with `messages`
- One trace per `invoke`: a root run, then a `model` or `tools` child per step. Tags and metadata reach every run
- Tracing is on with environment variables, no code change. A wrong one loses the traces with only a warning in the log

## Practice

1. Write a fake-model test that proves your agent calls a tool once. Run it twice with a reused fake and read the error
2. Test that `book_seats` waits for approval. Then remove the middleware and see the test fail
3. Add the `integration` marker and `pytest.ini`. Show that the default run skips it
4. Run the whole suite with no key set. Does your unit test still run? Use the docs' fixture first, then the one from 15.3
5. Record a cassette, change the prompt and re-run. Then take `"body"` out of `match_on` and re-run again
6. Write three eval cases for your own agent and run each five times. Which check fails more often, the tools or the answer?
7. Build a reference trajectory and score a run in all four modes. Add an extra tool call and see which modes fail
8. Print a trace with `TreeTracer`. Then trace one call with `tracing_context(enabled=True, tags=..., metadata=...)`, find it in LangSmith, and filter by the tag

## How this chapter was checked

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
  - Also the 🔒 and 🏭 boxes, interview questions 7 to 9, 11 and 12, the design question and the cheat sheet

## Sources and further reading

- LangChain docs, read 2026-12-25: [Test](https://docs.langchain.com/oss/python/langchain/test/index), [Unit testing](https://docs.langchain.com/oss/python/langchain/test/unit-testing), [Integration testing](https://docs.langchain.com/oss/python/langchain/test/integration-testing), [Evals](https://docs.langchain.com/oss/python/langchain/test/evals) and [LangSmith Observability](https://docs.langchain.com/oss/python/langchain/observability)
- LangSmith docs, evaluation: [Evaluation concepts](https://docs.langchain.com/langsmith/evaluation-concepts), [Trajectory evals](https://docs.langchain.com/langsmith/trajectory-evals), [pytest](https://docs.langchain.com/langsmith/pytest), [Run an evaluation locally](https://docs.langchain.com/langsmith/local) and [Online evaluators](https://docs.langchain.com/langsmith/online-evaluations-llm-as-judge)
- LangSmith docs, tracing: [Create an agent](https://docs.langchain.com/langsmith/create-an-agent), [Log traces to an agent](https://docs.langchain.com/langsmith/log-traces-to-agent), [Threads](https://docs.langchain.com/langsmith/threads), [Mask inputs and outputs](https://docs.langchain.com/langsmith/mask-inputs-outputs) and [Usage and billing](https://docs.langchain.com/langsmith/usage-and-billing)
- [LangSmith Engine](https://docs.langchain.com/langsmith/engine) and [LangSmith pricing](https://www.langchain.com/pricing)
- [`agentevals`](https://github.com/langchain-ai/agentevals), [`pytest-recording`](https://github.com/kiwicom/pytest-recording) and OpenAI's [reasoning guide](https://developers.openai.com/api/docs/guides/reasoning) (how thinking counts toward the token cap)

Previous: [Chapter 14, Handoffs, skills, router and custom workflows](14-handoffs-skills-router-and-custom-workflows.md) · Next: [Chapter 16, Build-along tutorials](16-tutorials-knowledge-base-sql-and-voice.md)
