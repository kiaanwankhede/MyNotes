# Chapter 15: Testing agents and tracing

**Running example:** one small cinema agent. It looks up free seats and books them.

> [!NOTE]
> **How to read this chapter**
> - **Read 15.1 to 15.5.** Each one is a question that comes up in a real project. The most important ones are 15.4 and 15.5
> - **15.6 is only a list,** for the day you need something special
> - **Each section starts with 🎤 what to say** when someone asks you about it
> - **In the output boxes,** all model answers are scripted. They show how the code works, not how well a model chooses. The agents, tools and tests are real

## 15.1 How do I test something that answers differently every time?

> [!IMPORTANT]
> **🎤 "How do you test an agent?"**
>
> *"In three layers. Unit tests use a fake model with fixed answers: fast, free, and they check my own code. A few integration tests use the real model, and check only the structure, for example 'did it call the right tool'. And evals run real questions several times and give a score, so I see whether a change made the agent better or worse."*

**The problem.** You change one sentence in the prompt. The answer to your test question still looks good. Did you break something else? With normal code, a test tells you. But "12 seats are left" and "There are 12 free seats" are both right, so you can't just compare text.

**Picture this.** You test a new car. First every part alone, on the workbench. Then one short drive. Then many drives in rain, at night and in the city, and you give marks. Nobody drives a hundred kilometres to find out that a screw is missing.

| Layer | It answers | When |
|---|---|---|
| **Unit test** (15.2): a **fake** model | Is my code connected in the right way? | At every change. Free, takes seconds |
| **Integration test** (15.3): the real model, once | Do key, model and tools work together? | Before a release |
| **Eval** (15.4): the real model, many times | How often does it do the right thing? | Before you change a prompt, a model or a tool |

**What companies report:** 87% of the teams in LangChain's survey run evals. But only **12%** are very confident that they would quickly notice when their live agent gets worse. That is why this chapter doesn't stop at the release (15.5).

**The agent we will test:**

```python
# cinema.py
from langchain.agents import create_agent
from langchain.tools import tool

SEATS = {"Dune": 12}
PROMPT = "Check the seats before you book."

@tool
def check_seats(movie: str) -> str:
    """Seats left for a movie tonight."""
    return f"{SEATS[movie]} seats left"

@tool
def book_seats(movie: str, seats: int) -> str:
    """Book seats for a movie tonight."""
    SEATS[movie] -= seats
    return f"Booked {seats} seats"

def build_agent(model, prompt=PROMPT, **options):
    return create_agent(
        model, tools=[check_seats, book_seats],
        system_prompt=prompt, name="cinema_agent", **options)
```

**The model and the prompt come in from outside.** So a test can pass a fake model, and an eval can try a new prompt. With both fixed inside the function, you could test nothing without an API key.

## 15.2 Does my own code work? Tests without a model

> [!IMPORTANT]
> **🎤 "How do you test an agent without calling the API?"**
>
> *"I replace the model by a fake one. I write down its answers in advance: first 'call this tool', then the final text. The agent, the tools and the middleware really run. So I can check, for example, that nothing is booked without an approval. What I can't check is whether a real model would choose well."*

**The problem.** Somebody on your team tidies up the code and removes one line. Now the agent books without asking. No error, no warning. A test must notice it, at every change and for free.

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

**What happened?** Only the two `ai` lines are scripted. The agent and the tool **really ran**. All messages of one run together are called the **trajectory**.

**Step 3. Test the rule that must never break** (*added by Claude*): the agent asks before it books ([Chapter 7](07-middleware.md), 7.6). The test checks both, that it asked, and that nothing was booked:

```python
# test_unit.py
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langgraph.checkpoint.memory import InMemorySaver
from cinema import SEATS, build_agent
from helpers import ask, call, fake, tools_called

def test_checks_the_seats():
    agent = build_agent(fake(call("check_seats", movie="Dune"),
                             "12 seats are left."))
    messages = ask(agent, "Seats for Dune?")
    assert tools_called(messages) == ["check_seats"]
    assert "12" in messages[-1].text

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

```bash
pytest -q test_unit.py
```

```output
2 passed
```

**See a new test fail once.** Take out the `middleware=` line, and it must say `AssertionError: it did not ask`. A safety test that can't fail protects nothing.

> [!WARNING]
> - **The fake doesn't read the question,** it just gives the next answer. When the answers run out, you see `RuntimeError: generator raised StopIteration`. So build a new fake for every test
> - **Test your code, not the scripted answer.** The answer looks right even when a rule is broken. So look at what the tools did, as in the second test

**What is worth a unit test?** Everything that would hurt: approvals, limits, who may see which tool, a tool that fails, personal data that must be masked.

## 15.3 Does it still work with the real model?

> [!IMPORTANT]
> **🎤 "How do you test with a real model, when the answer is different every time?"**
>
> *"I don't compare the text. I check the structure: was the right tool called, is the last message an answer, is it not empty. These tests cost money and time, so I have only a few, I mark them, and I leave them out of the normal run."*

**The problem.** All unit tests are green, and in production nothing works: the API key is wrong, or the model's name has changed. A fake can't see that.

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
> - **An API key never belongs into the code or into git.** On your computer it comes from `.env` ([Chapter 1](01-introduction-to-langchain.md), 1.4). On a build server it comes from the secret store, for example GitHub Actions secrets
> - **Don't set the limit for the answer too low** to save money. A reasoning model's hidden thinking counts too, so the answer can come back empty, and you still pay

## 15.4 Is the new prompt better or worse?

> [!IMPORTANT]
> **🎤 "What is an eval, and why isn't a test enough?"**
>
> *"A test says pass or fail once. An eval says how often. I take a list of real questions, run each one several times with the real model, and check two things: were the right tools called, and is the answer right? So I get a number for the old version and one for the new version. If the number falls, the change doesn't go live."*

**The problem.** Customers find the agent too stiff. So you want to change the prompt to "Be quick and friendly". You try it twice, and it looks great. Can it go live?

**Picture this.** A basketball player scores once. Is the player good? You can't tell. Let the player throw twenty times, and you know. A model is the same: right once doesn't mean right always.

**Step 1. The list of questions.** For each one: which tools **should** be used, and one word that the answer must contain. No extra library needed (*added by Claude*):

```python
from cinema import PROMPT, SEATS, build_agent

CASES = [        # question, tools, word in the answer
    ("Seats for Dune?", ["check_seats"], "12"),
    ("Book 2 for Dune", ["check_seats", "book_seats"], "booked"),
    ("Hi!", [], "hello"),
]

def evaluate(prompt, runs=5):
    agent = build_agent("openai:gpt-5-mini", prompt)
    for question, tools, word in CASES:
        tools_ok = answer_ok = 0
        for _ in range(runs):
            SEATS["Dune"] = 12       # the same start every time
            messages = ask(agent, question)
            tools_ok += tools_called(messages) == tools
            answer_ok += word in messages[-1].text.lower()
        print(f"{question:16} tools {tools_ok}/{runs}"
              f"  answer {answer_ok}/{runs}")
```

**Step 2. Compare the old prompt with the new one:**

```python
print("OLD")
evaluate(PROMPT)
print("NEW")
evaluate("Be quick and friendly.")
```

```output
OLD
Seats for Dune?  tools 5/5  answer 5/5
Book 2 for Dune  tools 5/5  answer 5/5
Hi!              tools 5/5  answer 5/5
NEW
Seats for Dune?  tools 5/5  answer 5/5
Book 2 for Dune  tools 2/5  answer 5/5
Hi!              tools 5/5  answer 5/5
```

**What happened?** Look at the booking line of the new prompt. The answer was right **five** times: "booked". But three times the agent booked **without checking the seats first**. Reading the answers, you would never see it. So the new prompt doesn't go live. You put the old rule back in and measure again.

- **Check the path and the result:** the tools and the answer
- **Run each question several times.** One run says 0% or 100%. Five runs say 40%
- **Start with 20 questions.** Take them from real chats, and ask the people who know the job, not only developers
- **Let the list grow.** Every complaint becomes a new line
- **Make it a gate:** the evals run before a change is merged, and block it when the score falls. Look at cost and time next to the score

### When one word isn't enough: a model as the judge

"Is this answer polite and helpful?" You can't check that with `in`. So a second model gives the grade. In LangChain's survey, 70% of the companies do this:

```python
from langchain.chat_models import init_chat_model
from pydantic import BaseModel, Field

class Grade(BaseModel):
    """Grade the answer of a cinema assistant."""
    reason: str = Field(description="One short sentence")
    good: bool = Field(description="True only if it is polite "
                                   "and answers the question")

judge = (init_chat_model("openai:gpt-5.4-mini")
         .with_structured_output(Grade))

for answer in ("12 seats are left. Shall I book some for you?",
               "12. Anything else?!"):
    grade = judge.invoke("Question: Seats for Dune?\n"
                         f"Answer: {answer}")
    print(grade.good, "|", grade.reason)
```

```output
True | Polite, with the number and a helpful offer.
False | The number is there, but the tone is rude.
```

- **Ask yes or no, one question at a time.** "Give 1 to 10 points" gives a different number every day *(added by Claude)*
- **Let it write the reason first.** Then you can check the judge
- **Test the judge too:** grade about 20 answers yourself, and count how often it agrees with you *(added by Claude)*
- **Does the answer match the facts?** That judge is in [Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.7

## 15.5 A customer complains: what did the agent do?

> [!IMPORTANT]
> **🎤 "Your agent gave a wrong answer yesterday. How do you find out why?"**
>
> *"I open the trace. It shows every step of that run: what the model got, which tool it called, what came back, how long it took and what it cost. I find it by the run id or the user id, which I save with every answer. Then I see whether the model chose badly, or the tool returned something wrong. And the question becomes a new case in my evals."*

**The problem.** "Your bot told me there are seats, and there were none!" The chat is over. The model won't give the same answer again. What now?

**Picture this.** A plane has a flight recorder. You don't need it on a good day. When something goes wrong, it tells you what happened, second by second.

**What a trace looks like.** This small tracer prints one run on your own machine, without an account (*added by Claude*). We also give the run an id and the user's id:

```python
from langchain_core.tracers import BaseTracer
from langsmith import uuid7

class TreeTracer(BaseTracer):
    def _persist_run(self, run):       # called when all is done
        print("run", run.id == run_id, run.metadata["user_id"])
        self.show(run, "")

    def show(self, run, space):
        print(space + run.run_type + ":", run.name)
        for child in run.child_runs:
            self.show(child, space + "  ")

run_id = uuid7()                 # save it next to the answer
config = {"run_id": run_id, "metadata": {"user_id": "u42"},
          "callbacks": [TreeTracer()]}
question = {"messages": [("user", "Seats for Dune?")]}
agent = build_agent("openai:gpt-5-mini")
result = agent.invoke(question, config)
```

```output
run True u42
chain: cinema_agent
  chain: model
    llm: ChatOpenAI
  chain: tools
    tool: check_seats
  chain: model
    llm: ChatOpenAI
```

**What happened?** Read it from top to bottom: the model was asked, a tool ran, the model was asked again. That is the agent loop from [Chapter 6](06-agents-and-memory.md). **LangSmith** shows the same tree in the browser, with the inputs, outputs, tokens and time of every line. There you search for the `run_id` or the `user_id`.

**Turn on LangSmith.** No code change. Set these variables and run the agent as usual:

```bash
# .env
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=<your-api-key>
LANGSMITH_AGENT_ID=cinema-agent
LANGSMITH_AGENT_ENVIRONMENT=local
```

Before the first trace, create the agent in LangSmith once: "+ New agent", then "Connect an existing agent".

> [!WARNING]
> **A mistake in these settings loses the traces silently.** The agent still answers, and only the log says something. So after every change, check that one trace really arrives. The usual mistakes are in 15.6.

### Keep personal data out of traces

**A trace stores everything that the agent saw,** also names and email addresses. An **anonymizer** replaces them before a trace leaves your machine:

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

- Without it, the email address from one single question was in the trace **6 times**, because every step stores the messages again (checked)
- **To send no content at all:** `LANGSMITH_HIDE_INPUTS=true` and `LANGSMITH_HIDE_OUTPUTS=true`
- Put ids into the metadata, never names

### After the release: look every week

```mermaid
flowchart TD
    A[Live agent] --> B["Traces and<br/>thumbs down"]
    B --> C[New eval case]
    C --> D["Fix, and compare<br/>old and new"]
    D --> A
```

| Look at | Because |
|---|---|
| Thumbs down, and chats handed to a person | Here the agent failed |
| Cost and time for each chat | One loop can make a chat ten times as expensive |
| Tools that fail | Often the tool is wrong, not the model |
| 20 random traces, read by a person | You find mistakes that nobody reported |

*(The table is added by Claude.)*

**Two words for interviews:** **offline evals** run before a release, on questions that you chose (15.4). **Online evals** score real traffic after the release, usually with a judge, because nobody knows the right answer.

## 15.6 Also exists

You don't have to learn these. Know that they are there, and look them up when you need one.

| You want to | Use | Good to know |
|---|---|---|
| Make a test fail when it calls the real API by mistake | `pytest --block-network` (package `pytest-recording`) | Good for all unit tests |
| Save real API answers and play them again in tests | `@pytest.mark.vcr`, then `pytest --record-mode=once` (same package) | By default a changed **prompt** still gets the old answer. Add `"body"` to `match_on`. And your API key can end up in the saved file: list every key header in `filter_headers` |
| Compare tool calls with a library | `agentevals`, with the modes `strict`, `unordered`, `subset` and `superset` | `subset` ("no extra tool") also passes an agent that did nothing. Combine it with `superset` |
| Save eval results and compare them over months | LangSmith: `@pytest.mark.langsmith`, or `Client().evaluate(...)` | The test needs its own `assert`, or it passes whatever the judge says. The function must return `{"messages": [...]}`, not a list |
| Save the user's thumbs down | `Client().create_feedback(run_id, key="thumbs", score=0)` | That is why you save the `run_id` |
| Switch tracing off for one part | `with ls.tracing_context(enabled=False):` | If `.env` turns tracing on, unit tests send traces too |
| Let an agent read your traces and propose fixes | **LangSmith Engine** | It opens a pull request and never merges by itself. It costs extra |
| Sort traces into groups, to see how people use the agent | **Insights** in LangSmith | |

**What does LangSmith cost?** Free: 5,000 traces a month for one person, kept for 14 days. Plus: $39 per person a month, with 10,000 traces (pricing page, December 2026; check before you plan a budget).

**No traces arrive?** Look into the log:

| Mistake | What the log says |
|---|---|
| A wrong environment name, such as `prod` | `... must be one of local, development, staging, production` |
| `LANGSMITH_AGENT_ENVIRONMENT` is missing | `An address needs LANGSMITH_AGENT_ENVIRONMENT as well` |
| `LANGSMITH_PROJECT` (the older way) next to the agent variables | `Unset one of them` |
| A wrong API key | `LangSmithAuthError: Authentication failed` |
| The program is killed right after the answer | Nothing. A normal exit waits for the upload |

**From the class:** no questions, because this chapter comes from the LangChain docs only.

## 15.7 Interview corner

**What interviewers listen for:** you test your own code **without a model**, you have a list of questions that decides whether a change may go live, and you can find out what happened yesterday.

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

<details class="qa"><summary>4. When would you use an LLM judge, and how do you trust it?</summary>

- For things that code can't check, such as tone or helpfulness. For tools and numbers, plain code is cheaper and always right
- *Stronger answer:* I ask yes or no, with a reason. Before I trust it, I compare its grades with my own on about 20 answers

</details>

<details class="qa"><summary>5. You have no test data. How do you start with evals?</summary>

- With 20 real questions: from old chats or emails, and from the people who answer customers today
- *Stronger answer:* I include the difficult ones: unclear questions, things the agent must refuse, and one attack. After the release, every complaint becomes a new case

</details>

### 🔴 Senior

<details class="qa"><summary>6. You change the system prompt. How do you know that nothing broke?</summary>

- Unit tests first, then the evals for the old and the new prompt, side by side
- *Stronger answer:* each case runs several times, and I also compare cost and time. I release to a few users first and watch their traces

</details>

<details class="qa"><summary>7. A refund agent must read the policy before it refunds, and must never call <code>send_payment</code> on its own. How do you test it?</summary>

- In every eval run, compare the list of tools with `["read_policy", "refund"]`: same tools, same order. A refund before the policy fails, and an extra `send_payment` fails, too
- *Stronger answer:* an eval only tells me how often. For the payment, I don't give the agent this tool at all, or I put an approval in front, and a unit test proves it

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

# eval: 20 real questions, five runs each, tools AND answer,
#       the old version next to the new one

# trace: LANGSMITH_TRACING=true, ..._API_KEY,
#        ..._AGENT_ID, ..._AGENT_ENVIRONMENT
agent.invoke(question, {"run_id": run_id,
                        "metadata": {"user_id": "u42"}})
```

## Recap

- **Three layers:** unit tests with a fake model, a few integration tests with the real one, evals with a score
- **The model and the prompt come in from outside,** so you can test them
- **Unit-test what would hurt:** approvals, limits, permissions
- **Before every change of a prompt or a model:** compare old and new on the same questions, several runs each. Check the tools and the answer
- **A trace** shows every step of one run. Save the run id with each answer, and keep personal data out
- **It is a loop:** a complaint becomes a trace, the trace becomes an eval case

## Practice

1. Say the answer of each 🎤 box aloud, without looking
2. Test that `book_seats` waits for approval. Then remove the middleware and see the test fail
3. Add the `integration` marker and `pytest.ini`. Show that the normal run skips the paid test
4. Write three eval cases for your own agent and run each five times. Which check fails more often, the tools or the answer?
5. Change one sentence in your prompt, and compare old and new
6. Print a trace with `TreeTracer`

## How this chapter was checked

- All code and all tests were run on `langchain` 1.5.0 and 1.7.1 (`pytest` 9.2) on 2026-12-30, with the same output on both. Of pytest's output only the last line is shown, without the time
- **All model answers are scripted,** also the scores of the new prompt and the judge's grades. So the numbers in 15.4 show what an eval tells you, not how good this prompt is
- **Also run:** a fake without answers, the approval test without its middleware (15.2) · run id, user id and email address in a trace, with and without the mask (15.5) · `--block-network`, the modes of `agentevals`, tracing off, a thumbs down (15.6). LangSmith was a local stand-in that recorded what was sent
- **From earlier checks, not run again:** saved API answers and key headers, the LangSmith examples from the docs, the log texts (15.6), the empty answer of a reasoning model (read in OpenAI's guide)
- **Not run:** a real model or judge, a real LangSmith account, Engine, Insights. Prices were read, not tested
- **Different from the docs:** they don't say that `subset` passes an agent that did nothing, or that a changed prompt gets the old saved answer. Two of their LangSmith examples have the mistakes named in 15.6
- **Rewritten on 2026-12-30 around real problems.** Old section → new section: 15.3 → 15.3 and 15.6 · 15.4 → 15.4, 15.5 and 15.6 · 15.5 → 15.5 and 15.6
- **Added by Claude:** the stories, the 🎤 answers, the interview questions, the approval test, the eval set, the comparison of two prompts, the weekly table and `TreeTracer`

## Sources and further reading

- What companies report: LangChain, [State of Agent Engineering](https://www.langchain.com/state-of-agent-engineering) (1,106 answers, November and December 2026; LangChain sells LangSmith)
- LangChain docs: [Test](https://docs.langchain.com/oss/python/langchain/test/index), [Unit testing](https://docs.langchain.com/oss/python/langchain/test/unit-testing), [Integration testing](https://docs.langchain.com/oss/python/langchain/test/integration-testing), [Evals](https://docs.langchain.com/oss/python/langchain/test/evals), [LangSmith Observability](https://docs.langchain.com/oss/python/langchain/observability)
- LangSmith docs: [Evaluation concepts](https://docs.langchain.com/langsmith/evaluation-concepts), [Trajectory evals](https://docs.langchain.com/langsmith/trajectory-evals), [pytest](https://docs.langchain.com/langsmith/pytest), [Create an agent](https://docs.langchain.com/langsmith/create-an-agent), [Mask inputs and outputs](https://docs.langchain.com/langsmith/mask-inputs-outputs), [Engine](https://docs.langchain.com/langsmith/engine), [pricing](https://www.langchain.com/pricing)
- [`agentevals`](https://github.com/langchain-ai/agentevals), [`pytest-recording`](https://github.com/kiwicom/pytest-recording)

Previous: [Chapter 14, Handoffs, skills, router and custom workflows](14-handoffs-skills-router-and-custom-workflows.md) · Next: [Chapter 16, Build-along tutorials](16-tutorials-knowledge-base-sql-and-voice.md)
