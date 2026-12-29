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

| Layer | It answers | When |
|---|---|---|
| **Unit test:** a **fake** model with fixed answers | Is my code connected in the right way? | At every change. Free, takes seconds |
| **Integration test:** the real model | Do key, model and tools work together? | Before a release |
| **Eval:** the real model, many times | How often does it do the right thing? | Before you change a prompt, a model or a tool |

**Why not just compare the answer text?** A model words its answer differently every time. "12 seats are left" and "There are 12 free seats" are both right.

**Which layer do I need?** The cheapest one that can find the mistake. A tool that isn't connected shows up with a fake model. A badly chosen tool shows up only with a real one.

**The agent we will test:**

```python
# cinema.py
from langchain.agents import create_agent
from langchain.tools import tool

SEATS = {"Dune": 12}

@tool
def check_seats(movie: str) -> str:
    """Seats left for a movie tonight."""
    return f"{SEATS[movie]} seats left"

@tool
def book_seats(movie: str, seats: int) -> str:
    """Book seats for a movie tonight."""
    SEATS[movie] -= seats
    return f"Booked {seats} seats"

def build_agent(model, **options):
    return create_agent(
        model, tools=[check_seats, book_seats],
        system_prompt="Check the seats before you book.",
        name="cinema_agent", **options)
```

**The model comes in from outside.** The app passes a real one, a test passes a fake. With the model fixed inside the function, every test would need an API key.

## 15.2 Unit tests with a fake model

> [!IMPORTANT]
> **🎤 "How do you test an agent without calling the API?"**
>
> *"I replace the model by a fake one. I write down its answers in advance: first 'call this tool', then the final text. The agent and the tools really run. So I can check that the right tool ran with the right values. What I can't check is whether a real model would choose well."*

**Picture this.** In a film, the actor picks up the phone and talks. Nobody is on the line. But the actor, the room and the camera are real, so you can practise the whole scene.

**Step 1. A few helpers,** once for all tests. LangChain has a fake model that gives its answers in order. It only lacks `bind_tools`, which every agent with tools needs:

```python
# helpers.py
from langchain.messages import AIMessage
from langchain_core.language_models.fake_chat_models import (
    GenericFakeChatModel)

class FakeModel(GenericFakeChatModel):
    def bind_tools(self, tools, **kwargs):
        return self

def fake(*answers):
    """A model that gives these answers, in this order."""
    return FakeModel(messages=iter(answers))

def call(name, **args):
    """The answer 'please call this tool'."""
    one = {"name": name, "args": args, "id": "1"}
    return AIMessage("", tool_calls=[one])

def ask(agent, question):
    """Run the agent and return all messages."""
    chat = {"messages": [("user", question)]}
    return agent.invoke(chat)["messages"]

def tools_called(messages):
    return [c["name"] for m in messages if m.type == "ai"
            for c in m.tool_calls]
```

**Step 2. Run the whole agent, without an API key:**

```python
from cinema import build_agent
from helpers import ask, call, fake, tools_called

agent = build_agent(fake(call("check_seats", movie="Dune"),
                         "12 seats are left."))
messages = ask(agent, "Seats for Dune tonight?")
for m in messages:
    print(m.type, "|", m.text or tools_called([m]))
```

```output
human | Seats for Dune tonight?
ai | ['check_seats']
tool | 12 seats left
ai | 12 seats are left.
```

**What happened?** Only the two `ai` lines are scripted. The agent and the tool **really ran**. These four messages together (question, tool call, result, answer) are called the **trajectory**.

> [!WARNING]
> **The fake doesn't read the question,** it just gives the next answer. When the answers run out, you see `RuntimeError: generator raised StopIteration`. So build a new fake for every test.

**Step 3. Make a test out of it:**

```python
# test_unit.py
from cinema import build_agent
from helpers import ask, call, fake, tools_called

def test_checks_the_seats():
    agent = build_agent(fake(call("check_seats", movie="Dune"),
                             "12 seats are left."))
    messages = ask(agent, "Seats for Dune?")
    assert tools_called(messages) == ["check_seats"]
    assert "12" in messages[-1].text
```

```bash
pytest -q test_unit.py
```

```output
1 passed
```

The first check looks at the **tool**, the second one at the **answer**. The fake always says the same, so here you may compare text.

> [!NOTE]
> **🛑 First read: stop here** and go on to 15.3. The rest of 15.2 is for later.

### Test that a risky tool waits for approval (*added by Claude*)

The agent must stop and ask before it books ([Chapter 7](07-middleware.md), 7.6). The test checks both: it asked, and nothing was booked.

```python
# test_approval.py
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langgraph.checkpoint.memory import InMemorySaver
from cinema import SEATS, build_agent
from helpers import call, fake

def test_booking_waits():
    guard = HumanInTheLoopMiddleware(
        interrupt_on={"book_seats": True})
    booking = call("book_seats", movie="Dune", seats=2)
    agent = build_agent(fake(booking, "Booked."),
                        middleware=[guard],
                        checkpointer=InMemorySaver())
    question = {"messages": [("user", "Book 2 for Dune")]}
    chat = {"configurable": {"thread_id": "1"}}

    result = agent.invoke(question, chat)
    assert "__interrupt__" in result, "it did not ask"
    assert SEATS["Dune"] == 12          # nothing booked yet
```

**See a new test fail once.** Take out the `middleware=` line, and it must say `AssertionError: it did not ask`. A safety test that can't fail protects nothing.

### Good to know

- **Check what the model was shown, not the scripted answer.** The answer looks right even when the agent has lost its memory. So let the fake save the `messages` it gets, and look at them. The same check works for middleware, such as a summary or masked personal data
- **For plain text only,** without tools, `FakeListChatModel(responses=["Yes", "No"])` is enough. It starts again at the first answer

## 15.3 Integration tests

> [!IMPORTANT]
> **🎤 "How do you test with a real model, when the answer is different every time?"**
>
> *"I don't compare the text. I check the structure: was the right tool called, is the last message an answer, is it not empty. These tests cost money and time, so I mark them and leave them out of the normal run."*

**Picture this.** You ask three people for the way to the station. Each one says it differently. You don't check their words. You check whether you would arrive.

**Step 1. Check the structure, and mark the test:**

```python
# test_real.py
import pytest
from cinema import build_agent
from helpers import ask, tools_called

@pytest.mark.integration
def test_seats():
    agent = build_agent("openai:gpt-5-mini")
    messages = ask(agent, "How many seats are left for Dune?")
    assert "check_seats" in tools_called(messages)
    assert messages[-1].text                # not empty
```

**Step 2. Leave it out of the normal run:**

```ini
# pytest.ini
[pytest]
markers =
    integration: tests that call a real model
addopts = -m "not integration"
```

```bash
pytest -q                  # at every change
pytest -q -m integration   # on purpose
```

```output
2 passed, 1 deselected
1 passed, 2 deselected
```

**What happened?** The first command left out the paid test. The second command ran only the paid one.

> [!WARNING]
> **An API key never belongs into the code or into git.** On your computer it comes from `.env` ([Chapter 1](01-introduction-to-langchain.md), 1.4). On a build server it comes from the secret store, for example GitHub Actions secrets.

> [!NOTE]
> **🛑 First read: stop here** and go on to 15.4. The rest of 15.3 is for later.

### Good to know

- **A test that forgot its fake** calls the real API, slowly and for money. `pytest --block-network` makes it fail instead (package `pytest-recording`)
- **Skip the integration tests when the key is missing,** not all tests. The docs' example skips every test, so a laptop without a key silently tests nothing (checked)
- **If `.env` turns tracing on, unit tests send traces too** (15.5). Run them with `LANGSMITH_TRACING=false pytest`
- **Keep it cheap:** a small model, one behaviour for each test, and a limit for the answer. But a reasoning model's hidden thinking counts too: with a small limit the answer can come back **empty**, and you still pay

### Record and replay

Like a video recorder: the first run makes the real call and saves it in a file, called a **cassette**. Later runs play the file, without network and without cost. Mark the test with `@pytest.mark.vcr` **instead of** `integration`, and record once with `pytest --record-mode=once` (package `pytest-recording`). The replay needs no real key, but the variable must be set. Any text will do.

> [!WARNING]
> **Two traps, both checked**
> - **An old cassette may still pass.** By default, a request is compared by address only, **not by its body**. So you change the prompt, the old answer is played, and the test is green. Add `"body"` to `match_on`. The docs don't say this
> - **Your key can end up in the file.** You must list every key header yourself. The docs' list misses Gemini and Azure

```python
# conftest.py
import pytest

KEYS = ["authorization", "x-api-key",       # OpenAI, Anthropic
        "x-goog-api-key", "api-key"]        # Gemini, Azure

@pytest.fixture(scope="session")
def vcr_config():
    return {"filter_headers": [(name, "XXXX") for name in KEYS],
            "filter_query_parameters": [("key", "XXXX")],
            "match_on": ["method", "scheme", "host", "port",
                         "path", "query", "body"]}
```

Look into a cassette before you commit it: it also holds all prompts and answers, with any personal data in them. *(Added by Claude.)*

## 15.4 Evals: scoring the trajectory

> [!IMPORTANT]
> **🎤 "What is an eval, and why isn't a test enough?"**
>
> *"A test says pass or fail once. An eval says how often. I take a list of real questions, run each one several times with the real model, and check two things: were the right tools called, and is the answer right? So I get a number, like four out of five, and I can compare it before and after a change."*

**Picture this.** A basketball player scores once. Is the player good? You can't tell. Let the player throw twenty times, and you know. A model is the same: right once doesn't mean right always.

**Your first eval set, with no extra library** (*added by Claude*). For each question: which tools **should** be used, and one word that the answer must contain.

```python
from cinema import SEATS, build_agent

CASES = [        # question, tools, word in the answer
    ("Seats for Dune?", ["check_seats"], "12"),
    ("Book 2 for Dune", ["check_seats", "book_seats"], "booked"),
    ("Hi!", [], "hello"),
]
agent = build_agent("openai:gpt-5-mini")

for question, tools, word in CASES:
    tools_ok = answer_ok = 0
    for run in range(5):
        SEATS["Dune"] = 12           # the same start every time
        messages = ask(agent, question)
        tools_ok += tools_called(messages) == tools
        answer_ok += word in messages[-1].text.lower()
    print(question, "| tools", tools_ok, "| answer", answer_ok)
```

```output
Seats for Dune? | tools 5 | answer 5
Book 2 for Dune | tools 3 | answer 5
Hi! | tools 5 | answer 5
```

**What happened?** Look at the second line. The answer was right **five** times. But twice the agent booked **without checking the seats first**. The final answer looked perfect, and only the tool check saw the mistake.

- **So check both:** the path (which tools) and the result (the answer)
- **Run each question several times.** One run says 0% or 100%. Five runs say 60%
- **Let the list grow.** Every complaint from a user becomes a new line
- **Run it before every change** of a prompt, a model or a tool. When the score falls, don't ship the change

**Two words for interviews:** **offline evals** run before a release, on questions that you chose. **Online evals** score real traffic after the release, where nobody knows the right answer.

> [!NOTE]
> **🛑 First read: stop here** and go on to 15.5. The rest of 15.4 is for later.

### Ready-made: compare the path with `agentevals`

You give a reference path, and choose how strict the comparison is:

| Mode | It passes when | Take it for |
|---|---|---|
| **strict** | Same calls in the same order | First read the policy, then pay back |
| **unordered** | Same calls, any order | Collecting information |
| **subset** | **No extra** tool was called | An extra call would be dangerous |
| **superset** | **No tool is missing**, extra ones are allowed | A certain check has to happen |

```python
from agentevals.trajectory.match import (
    create_trajectory_match_evaluator)

check = call("check_seats", movie="Dune")
book = call("book_seats", movie="Dune", seats=2)
good = ask(build_agent(fake(check, book, "Booked.")), "Book 2")
lazy = ask(build_agent(fake("Booked.")), "Book 2")

for mode in ("strict", "unordered", "subset", "superset"):
    compare = create_trajectory_match_evaluator(
        trajectory_match_mode=mode)
    result = compare(outputs=lazy, reference_outputs=good)
    print(mode, "->", result["score"])
```

```output
strict -> False
unordered -> False
subset -> True
superset -> False
```

> [!WARNING]
> **`subset` passes an agent that did nothing.** The lazy agent said "Booked." without calling any tool, and that is also "no extra tool". Combine it with `superset`, or with a check of the answer. *(Found in testing; the docs don't say this.)*

**Arguments must match exactly,** also "dune" and "Dune". `tool_args_match_overrides` takes your own compare function for each tool. Don't use `"ignore"` for amounts: it would pass a booking of 200 seats.

### A model as the judge

When there is no fixed path, or you want to judge quality, a second model gives the score:

```python
from agentevals.trajectory.llm import (
    TRAJECTORY_ACCURACY_PROMPT, create_trajectory_llm_as_judge)

judge = create_trajectory_llm_as_judge(
    model="openai:gpt-5.4-mini",
    prompt=TRAJECTORY_ACCURACY_PROMPT)
```

`judge(outputs=messages)` returns a `score` and the reason as `comment`.

- **Always pass `prompt=`.** It decides what the judge sees. Your own prompt needs `{outputs}` in it, or the judge grades a run that it never saw
- **Test the judge too** (*added by Claude*): grade about 20 runs yourself, and count how often the judge agrees

### Evals in LangSmith

There you save the results and compare them over time. Two ways: `@pytest.mark.langsmith` on a test, or `Client().evaluate(run_agent, data="cinema-cases", evaluators=[...], num_repetitions=3)` on a dataset.

**The docs' examples have three mistakes (all checked):**

- The test has no `assert`, so it passes whatever the judge says. Add `assert result["score"], result["comment"]`
- `run_agent` returns a bare list. Then every score is `None`. It must return `{"messages": [...]}`
- `upload_results=False` is said to record nothing. For a LangChain agent, the traces were still sent, with all questions and answers. Put `with ls.tracing_context(enabled=False):` around the call

> [!IMPORTANT]
> **🏭 In production.** *Added by Claude.* Turn real failures into eval cases. Run the evals before a change is merged, and block it when the score falls. Look at cost and time next to the score.

## 15.5 Tracing with LangSmith

> [!IMPORTANT]
> **🎤 "Your agent gave a wrong answer yesterday. How do you find out why?"**
>
> *"I open the trace. It shows every step of that run: what the model got, which tool it called, what came back, and how long it took. In LangChain I turn it on with environment variables, no code change. Then I see whether the model chose badly, or the tool returned something wrong."*

**Picture this.** A plane has a flight recorder. You don't need it on a good day. When something goes wrong, it tells you what happened, second by second.

**What a trace looks like.** This small tracer prints the tree of one run on your own machine, without an account (*added by Claude*):

```python
from langchain_core.tracers import BaseTracer

class TreeTracer(BaseTracer):
    def _persist_run(self, run):       # called when all is done
        self.show(run, "")

    def show(self, run, space):
        print(space + run.run_type + ":", run.name)
        for child in run.child_runs:
            self.show(child, space + "  ")

question = {"messages": [("user", "Seats for Dune?")]}
result = agent.invoke(question, {"callbacks": [TreeTracer()]})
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

**Turn it on.** No code change. Set these variables and run the agent as usual:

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

### No traces arrive: what to check

| Mistake | What the log says |
|---|---|
| A wrong environment name, such as `prod` | `... must be one of local, development, staging, production` |
| `LANGSMITH_AGENT_ENVIRONMENT` is missing | `An address needs LANGSMITH_AGENT_ENVIRONMENT as well` |
| `LANGSMITH_PROJECT` (the older way) next to the agent variables | `Unset one of them` |
| A wrong API key | `LangSmithAuthError: Authentication failed` |
| The program is killed right after the answer | Nothing. A normal exit waits for the upload |

### Trace one call, and find it again

```python
import langsmith as ls

run_id = ls.uuid7()              # log it next to the answer
with ls.tracing_context(enabled=True, tags=["v1.0"],
                        metadata={"user_id": "u42"}):
    agent.invoke(question, {"run_id": run_id})
```

- **`enabled=False`** switches tracing off for a block
- **One answer:** support opens exactly the trace with this `run_id`
- **One conversation:** LangSmith groups traces by the `thread_id` that you pass for the checkpointer
- **One user:** filter by the `user_id` in the metadata

### Keep personal data out of traces

An **anonymizer** replaces what matches a pattern, before a trace leaves your machine:

```python
import langsmith as ls
from langsmith.anonymizer import create_anonymizer

email = r"[\w.+-]+@[\w-]+\.\w+"
mask = create_anonymizer([{"pattern": email,
                           "replace": "<email>"}])
print(mask({"content": "Write to ana@example.com"}))

# for all traces from now on
ls.configure(client=ls.Client(anonymizer=mask))
```

```output
{'content': 'Write to <email>'}
```

- Without it, one email address was in a single trace **10 times**, because every step stores the messages again (checked)
- **To send no content at all:** `LANGSMITH_HIDE_INPUTS=true` and `LANGSMITH_HIDE_OUTPUTS=true`
- Put ids into the metadata, never names or account numbers

### Plans, and an agent that reads your traces

- **Free plan:** 5,000 traces a month for one person, kept for 14 days. **Plus:** $39 per person a month, with 10,000 traces (pricing page, December 2026; check before you plan a budget)
- **LangSmith Engine** reads your traces, finds patterns that repeat, and proposes a fix as a pull request. It **never merges** by itself. It costs extra, so set a limit. Review its pull requests like those of a junior engineer
- **Insights** sorts your traces into groups, so you see how people use the agent

## 15.6 Questions from the class

- None. This chapter comes from the LangChain docs only

## 15.7 Interview corner

**What interviewers listen for:** you test your own code **without a model**, you check structure and not words, and you have a list of questions that decides whether a change may ship.

The 🎤 boxes above are your first answers. These questions go a step further.

### 🟢 Basic

<details class="qa"><summary>1. What can a test with a fake model not tell you?</summary>

- Whether a real model would pick the right tool. The fake's answers are written by me
- *Stronger answer:* so I use it for my own code: tools, middleware, approvals. How well the model chooses, I measure with evals

</details>

<details class="qa"><summary>2. What is a trajectory?</summary>

- All messages of one run: the question, the tool calls, their results and the answer
- *Stronger answer:* I check the path and not only the last message. An agent can say "booked" and never have checked the seats

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. How do you keep paid tests out of the normal run?</summary>

- A pytest marker plus `addopts = -m "not integration"`. On purpose: `pytest -m integration`
- *Stronger answer:* run the unit tests with `--block-network`, so a test that forgot its fake fails instead of costing money

</details>

<details class="qa"><summary>4. When would you use an LLM judge?</summary>

- When there is no fixed path and you want to judge quality
- *Stronger answer:* it costs tokens and varies, so I use it in evals, not at every commit. Before I trust it, I compare its scores with my own on about 20 runs

</details>

### 🔴 Senior

<details class="qa"><summary>5. You change the system prompt. How do you know that nothing broke?</summary>

- Unit tests first, then the eval set, compared with the last release
- *Stronger answer:* the eval set comes from real traces, runs each case several times, and also shows cost and time. I release to a few users first and watch the production traces

</details>

<details class="qa"><summary>6. Your integration tests are slow, cost money and fail at random. What do you change?</summary>

- Check structure, never exact text. A small model, one behaviour for each test. Record and replay with cassettes
- *Stronger answer:* match cassettes on the request **body**, or a changed prompt replays the old answer and still passes. And filter every provider's key header

</details>

<details class="qa"><summary>7. A refund agent must read the policy before it refunds, and must never call <code>send_payment</code> on its own. Which checks?</summary>

- `strict` alone: the same calls in the same order. A refund before the policy fails, and an extra `send_payment` fails, too
- *Stronger answer:* `subset` isn't enough. It ignores the order, and it passes an agent that did nothing

</details>

<details class="qa"><summary>8. All evals pass before the release, but users complain. What is missing?</summary>

- **Offline evals** test only the questions that you thought of. **Online evals** score real traffic
- *Stronger answer:* it is a loop. Read the traces behind the complaints, make each one a new offline case, fix it, and watch the online score

</details>

> [!TIP]
> **🧩 Design question to practise:** *"Set up quality checks for a support agent that 5 engineers change every week."* Which tests run where, who looks after the list of questions, and what stops a bad release?

## Cheat sheet

```python
# unit test: a fake model with fixed answers (helpers: 15.2)
agent = build_agent(fake(call("check_seats", movie="Dune"),
                         "12 seats are left."))
messages = ask(agent, "Seats for Dune?")
assert tools_called(messages) == ["check_seats"]

# integration test: @pytest.mark.integration, structure only
# pytest.ini:  addopts = -m "not integration"

# eval: many questions, five runs each, tools AND answer

# trace: LANGSMITH_TRACING=true, ..._API_KEY,
#        ..._AGENT_ID, ..._AGENT_ENVIRONMENT
```

## Recap

- **Three layers:** unit tests with a fake model, integration tests with the real one, evals with a score
- **The model comes in from outside,** so a test can pass a fake
- **With a real model, check the structure,** never the exact words. Leave these tests out of the normal run
- **An eval case has two checks:** the tools and the answer. Run it several times
- **A trace** shows every step of one run. It is turned on with environment variables, and it stores everything that the agent saw

## Practice

1. Say the answer of each 🎤 box aloud, without looking
2. Write a test with a fake model that proves that your agent calls a tool once
3. Add the `integration` marker and `pytest.ini`. Show that the normal run skips the paid test
4. Write three eval cases for your own agent and run each five times. Which check fails more often, the tools or the answer?
5. Test that `book_seats` waits for approval. Then remove the middleware and see the test fail
6. Print a trace with `TreeTracer`

## How this chapter was checked

- **Shorter version (2026-12-29):** same topics and section numbers, shorter code. All code and tests were run on `langchain` 1.5.0 and 1.7.1 with the same output (`agentevals` 0.0.9, `pytest` 9.2.0). All model replies are scripted. Of pytest's output only the summary is shown, without the time
- **From an earlier check, not run again:** cassettes and key headers (15.3), the judge and the LangSmith examples (15.4), the settings table, run ids and trace contents (15.5). LangSmith was a local stand-in server that recorded what was sent
- **Not run:** a real model or judge, a real LangSmith account, Engine, Insights and online evals. Prices were read, not tested
- **Different from the docs:** the points marked "checked" in 15.3 and 15.4
- **Added by Claude:** the stories, the 🎤 answers, the interview questions, the approval test, the eval set, `"body"` in `match_on` and `TreeTracer`

## Sources and further reading

- LangChain docs: [Test](https://docs.langchain.com/oss/python/langchain/test/index), [Unit testing](https://docs.langchain.com/oss/python/langchain/test/unit-testing), [Integration testing](https://docs.langchain.com/oss/python/langchain/test/integration-testing), [Evals](https://docs.langchain.com/oss/python/langchain/test/evals), [LangSmith Observability](https://docs.langchain.com/oss/python/langchain/observability)
- LangSmith docs: [Evaluation concepts](https://docs.langchain.com/langsmith/evaluation-concepts), [Trajectory evals](https://docs.langchain.com/langsmith/trajectory-evals), [pytest](https://docs.langchain.com/langsmith/pytest), [Create an agent](https://docs.langchain.com/langsmith/create-an-agent), [Mask inputs and outputs](https://docs.langchain.com/langsmith/mask-inputs-outputs), [Engine](https://docs.langchain.com/langsmith/engine), [pricing](https://www.langchain.com/pricing)
- [`agentevals`](https://github.com/langchain-ai/agentevals), [`pytest-recording`](https://github.com/kiwicom/pytest-recording)

Previous: [Chapter 14, Handoffs, skills, router and custom workflows](14-handoffs-skills-router-and-custom-workflows.md) · Next: [Chapter 16, Build-along tutorials](16-tutorials-knowledge-base-sql-and-voice.md)
