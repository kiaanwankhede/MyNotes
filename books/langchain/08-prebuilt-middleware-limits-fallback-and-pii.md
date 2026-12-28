# Chapter 8: Prebuilt middleware: limits, fallback and PII

**Running example:** CineBot, the movie-ticket assistant. In [Chapter 7](07-middleware.md) you learned what middleware is. Here you use four ready-made ones. You don't write a hook, you only choose the settings.

> [!NOTE]
> **How to read this chapter**
> - **First read: 8.1 to 8.6.** That is all you need for everyday work
> - **Later: 8.7 to 8.12.** Special cases. Come back when you need one
> - **Each section starts with 🎤 what to say** when someone asks you about it
> - **In the output boxes,** a stand-in with scripted answers plays the model. The middleware, the tools and the errors are real

## 8.1 Stop a run that costs too much: model call limit

> [!IMPORTANT]
> **🎤 "How do you stop an agent from running up a big bill?"**
>
> *"With a limit in code, because the model can ignore a limit in the prompt. `ModelCallLimitMiddleware` counts the model calls. `run_limit` is for **one** request, and `thread_limit` is for the **whole chat**. When a limit is reached, the run ends with a message. The thread limit needs a checkpointer, because it must remember the count."*

An agent works in a loop ([Chapter 6](06-agents-and-memory.md), 6.3). If the model never stops asking for tools, every round costs money.

**Picture this.** Your doctor gives you two rules: at most **2 chapatis per meal**, and at most **5 per day**. The first count starts again at every meal. The second one doesn't.

| The rule | In LangChain | Starts again |
|---|---|---|
| Per meal | `run_limit` | With every `invoke` |
| Per day | `thread_limit` | Never, in the same chat |

**Step 1. Add the limits.** They are very low here, so that you can see them work. `check_showtimes` is the tool from [Chapter 5](05-tools.md):

```python
from langchain.agents import create_agent
from langchain.agents.middleware import ModelCallLimitMiddleware
from langgraph.checkpoint.memory import InMemorySaver

cinebot = create_agent(
    model="openai:gpt-5-mini",
    tools=[check_showtimes],
    middleware=[ModelCallLimitMiddleware(run_limit=2, thread_limit=5)],
    checkpointer=InMemorySaver(),               # needed to remember the thread count
)
```

**Step 2. Three questions in one chat.** The model in this example is stuck: it always asks for the same tool.

```python
chat = {"configurable": {"thread_id": "chat-1"}}
for number in (1, 2, 3):
    result = cinebot.invoke({"messages": [{"role": "user", "content": "Any shows for Dune?"}]}, chat)
    print(f"question {number}:", result["messages"][-1].text)
```

```output
question 1: Model call limits exceeded: run limit (2/2)
question 2: Model call limits exceeded: run limit (2/2)
question 3: Model call limits exceeded: thread limit (5/5)
```

**What happened?**

| Question | Model calls | Calls in the chat | Stopped by |
|---|---|---|---|
| 1 | 2 | 2 | The run limit |
| 2 | 2 (it started again) | 4 | The run limit |
| 3 | 1 | 5 | The thread limit |

> [!WARNING]
> **A full thread limit blocks this chat for good.** Every later message gets the same refusal, also tomorrow. The customer must start a new chat. So set `thread_limit` high.

**The customer shouldn't read "Model call limits exceeded".** Let the limit raise an error, and write your own sentence:

```python
from langchain.agents.middleware.model_call_limit import ModelCallLimitExceededError

cinebot = create_agent(
    model="openai:gpt-5-mini",
    tools=[check_showtimes],
    middleware=[ModelCallLimitMiddleware(run_limit=2, thread_limit=5, exit_behavior="error")],
    checkpointer=InMemorySaver(),
)
try:
    result = cinebot.invoke({"messages": [{"role": "user", "content": "Any shows for Dune?"}]}, chat)
    print(result["messages"][-1].text)
except ModelCallLimitExceededError:
    print("Sorry, I got stuck. Please start a new chat and ask me again.")
```

```output
Sorry, I got stuck. Please start a new chat and ask me again.
```

**Which number is right?** Think of a normal task and add some room. A question about showtimes needs 2 or 3 calls, so 10 is a safe `run_limit`. If a run reaches the limit, look at it: something is usually wrong.

## 8.2 Limit one risky tool: tool call limit

> [!IMPORTANT]
> **🎤 "How do you limit how often an agent uses a tool?"**
>
> *"With `ToolCallLimitMiddleware`. I can limit all tools together, or one tool by name. When the limit is reached, that tool doesn't run any more. The model gets an error message and can explain it to the user. I use a loose limit for everything and a tight one for a risky tool."*

**Picture this.** Your bank card allows many payments a day, but only **two cash withdrawals**. The card still works. Only that one thing is blocked.

```python
from langchain.agents.middleware import ToolCallLimitMiddleware

cinebot = create_agent(
    model="openai:gpt-5-mini",
    tools=[check_showtimes, cancel_booking],
    middleware=[
        ToolCallLimitMiddleware(run_limit=8),                                  # all tools together
        ToolCallLimitMiddleware(tool_name="cancel_booking", thread_limit=2),   # this one: 2 per chat
    ],
    checkpointer=InMemorySaver(),
)

for code in ("B100", "B101", "B102"):
    result = cinebot.invoke({"messages": [{"role": "user", "content": f"Cancel booking {code}"}]}, chat)
    print("tool:   ", result["messages"][-2].text)
    print("CineBot:", result["messages"][-1].text)
```

```output
tool:    Cancelled B100
CineBot: Done.
tool:    Cancelled B101
CineBot: Done.
tool:    Tool call limit exceeded. Do not call 'cancel_booking' again.
CineBot: I can't cancel more bookings in this chat. Please call us.
```

**What happened?** Two cancellations went through. The third one never reached the tool. The model read the error and told the customer. The rest of the chat still works, but in **this** chat nothing can be cancelled any more. (`cancel_booking` is the tool from [Chapter 7](07-middleware.md), 7.6.)

**A limit or an approval?** A limit only says no. If a **person** should decide, use human in the loop ([Chapter 7](07-middleware.md), 7.6).

## 8.3 The model is down: use a fallback

> [!IMPORTANT]
> **🎤 "What happens to your app when OpenAI is down?"**
>
> *"I use `ModelFallbackMiddleware`. If the main model fails with an error, the same request goes to a backup model, best from another provider. It isn't for saving money or for choosing the best model. And I log it, because the switch is silent: even a wrong model name would be hidden."*

**Picture this.** A car has a **spare wheel**. You don't use it because it is better. You use it when the normal one is flat. And you want to **know** that you are driving on it.

```python
from langchain.agents.middleware import ModelFallbackMiddleware

cinebot = create_agent(
    model="openai:gpt-5-mini",                                               # the main model
    tools=[],
    middleware=[ModelFallbackMiddleware("anthropic:claude-sonnet-4-6")],     # the spare wheel
)

def ask():
    reply = cinebot.invoke({"messages": [{"role": "user", "content": "When is Dune on?"}]})["messages"][-1]
    print(reply.text, "| answered by:", reply.response_metadata["model_name"])

ask()
```

```output
Dune is at 7:00 PM. | answered by: gpt-5-mini
```

Now the main model is down (the stand-in answers with error 503, "overloaded"):

```python
ask()
```

```output
Dune is at 7:00 PM. | answered by: claude-sonnet-4-6
```

The customer noticed nothing. **You** can see it only in `response_metadata["model_name"]`.

> [!WARNING]
> **It also hides your own mistakes.** A typo in the model name or an expired key is an error too, so the backup answers, without a warning. In class the main model's name was misspelled, and nobody got an error. Compare the model name in your logs, or fall back only for real outages (8.8).

**Good to know:**

- You can give several backups. They are tried in order. One or two are enough
- The backup gets the whole chat, but it may follow your prompt differently. **Test your agent on it too**

## 8.4 Keep personal data away from the model

> [!IMPORTANT]
> **🎤 "How do you protect personal data in an agent?"**
>
> *"With `PIIMiddleware`. It finds data such as emails and card numbers in code, **before** the text goes to the model. I can remove the value, hide part of it, replace it with a code, or stop the run. PII means personally identifiable information. It's only one layer: my logs, traces and database need protection too."*

Why? The model usually runs at **another company**. What you send there has left your app, and a customer may ask why.

**Picture this.** Before you give a letter to a stranger to translate, you take a **black pen** and cover the names and numbers.

**There are four ways to use the pen:**

```python
from langchain.agents.middleware import PIIDetectionError, PIIMiddleware

message = {"messages": [{"role": "user", "content": "Mail the tickets to priya@example.com"}]}
for strategy in ("redact", "mask", "hash", "block"):
    agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[PIIMiddleware("email", strategy=strategy)])
    try:
        print(f"{strategy:6} ->", agent.invoke(message)["messages"][0].text)
    except PIIDetectionError as e:
        print(f"{strategy:6} -> the run stopped:", e)
```

```output
redact -> Mail the tickets to [REDACTED_EMAIL]
mask   -> Mail the tickets to priya@****.com
hash   -> Mail the tickets to <email_hash:6bdb7e96>
block  -> the run stopped: Detected 1 instance(s) of email in text content
```

| `strategy` | What it does | Use it when |
|---|---|---|
| `"redact"` | Removes the value | The model doesn't need it. The best default |
| `"mask"` | Hides a part of it | "Your card ending in 1111" should still work |
| `"hash"` | Always the same code for the same value | You want to see in logs that it is the same person |
| `"block"` | Stops the run with an error | It must never be sent at all |

**What it finds:** `email`, `credit_card`, `ip`, `mac_address` and `url`. For anything else you give a pattern, for example CineBot's booking codes:

```python
booking_code = PIIMiddleware("booking_code", detector=r"BK\d{4}", strategy="redact")
agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[booking_code])
print(agent.invoke({"messages": [{"role": "user", "content": "Where is booking BK1044?"}]})["messages"][0].text)
```

```output
Where is booking [REDACTED_BOOKING_CODE]?
```

**Where does it look?** By default only at what the user writes. Three switches:

| Switch | Default | Cleans |
|---|---|---|
| `apply_to_input` | On | The user's message |
| `apply_to_output` | **Off** | The model's answer |
| `apply_to_tool_results` | **Off** | What a tool returns, for example a customer record |

**Good to know:**

- **A hidden value is hidden from your tools too.** The tool gets `[REDACTED_BOOKING_CODE]` instead of `BK1044`. The solution is in 8.12
- **Patterns miss things.** A name or an address has no fixed form
- **Test with a valid card number,** such as `4111-1111-1111-1111`. Made-up digits fail the card check, so they aren't hidden (8.11)
- **Never take a payment through the chat.** Send the customer to a payment page

## 8.5 Guardrail or middleware?

> [!IMPORTANT]
> **🎤 "What is the difference between a guardrail and middleware?"**
>
> *"A guardrail is the **goal**: keep the agent from doing something unwanted. Middleware is one **tool** to reach it. For example, 'no card numbers reach the model' is a guardrail, and `PIIMiddleware` is how I build it. A limit in a tool or a good prompt can be a guardrail too."*

This is a common interview question.

**Picture this.** On a mountain road, a **barrier** keeps cars from going over the edge. "Nobody goes over the edge" is the goal. Steel, concrete or a wall is how you build it.

| The guardrail (the goal) | How you can build it |
|---|---|
| No card numbers go to the model | `PIIMiddleware` (8.4) |
| No run costs more than 10 model calls | `ModelCallLimitMiddleware` (8.1) |
| No cancellation without a person | `HumanInTheLoopMiddleware` ([Chapter 7](07-middleware.md), 7.6) |
| Only VIPs book the lounge | Hide the tool, and check inside it ([Chapter 7](07-middleware.md), 7.4) |
| No forbidden topics | Your own check ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.1) |

**In real companies:** banks check every payment tool, hospitals must hide patient data by law, support bots ask a person before a refund. *Which* rules you need doesn't come from LangChain. It comes from your company and the law, for example GDPR or HIPAA.

## 8.6 Put them together

> [!IMPORTANT]
> **🎤 "Which middleware does a production agent need?"**
>
> *"I start with a small set: hide personal data, limit model and tool calls, retry short errors, fall back when the provider is down, summarise long chats, and ask a person before risky tools. The order in the list matters, because the first one is the outermost layer."*

You give several middlewares in **one list**. A good first set (*added by Claude*):

```python
from langchain.agents.middleware import (
    HumanInTheLoopMiddleware, ModelRetryMiddleware, SummarizationMiddleware, ToolRetryMiddleware)

agent = create_agent(
    model="openai:gpt-5-mini",
    tools=[check_showtimes, cancel_booking],
    checkpointer=InMemorySaver(),
    middleware=[
        PIIMiddleware("email", strategy="redact"),
        ModelCallLimitMiddleware(run_limit=10, thread_limit=50),
        ToolCallLimitMiddleware(run_limit=20),
        ModelFallbackMiddleware("anthropic:claude-sonnet-4-6"),
        ModelRetryMiddleware(max_retries=2, on_failure="error"),
        ToolRetryMiddleware(max_retries=2, tools=["check_showtimes"]),     # never repeat a cancellation
        SummarizationMiddleware(model="openai:gpt-5.4-mini", trigger=("tokens", 8000), keep=("messages", 20)),
        HumanInTheLoopMiddleware(interrupt_on={"cancel_booking": True}),
    ],
)
print(agent.invoke({"messages": [{"role": "user", "content": "I am priya@example.com"}]}, chat)["messages"][0].text)
```

```output
I am [REDACTED_EMAIL]
```

| Layer | Protects you from |
|---|---|
| Hide personal data | Data that leaves your app |
| Limits | Endless loops and big bills |
| Retry, then fallback | Short errors, then real outages |
| Summary | Long, slow and expensive chats |
| Approval | Actions that can't be undone |

- **Order matters:** the fallback stands **before** the retry. So the main model is tried again first, and only then the backup answers. Why: [Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.8. All order rules: [Chapter 10](10-shell-tools-and-custom-middleware.md), 10.7
- **A hidden value is hidden from the tools too.** An agent with this list and a `send_email` tool would send to `[REDACTED_EMAIL]` (tested). Take the address from the customer's login instead ([Chapter 7](07-middleware.md), 7.4), or use a vault (8.12)
- **The two retries** are explained in [Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.5 and 9.8
- **Is it slow?** Checks in plain code cost almost no time. Only a middleware that calls a model, such as the summary, does
- Start with this list, and take out what you don't need

> [!TIP]
> **First read done.** You can limit costs, survive an outage and protect personal data. Go on to [Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), and come back to the rest when you need it.

## 8.7 Limits in detail

*Later reading.*

> [!IMPORTANT]
> **🎤 "What can happen when a limit is reached?"**
>
> *"I choose it with `exit_behavior`. `end` stops the run with a normal message. `error` raises an exception that my code must catch. For tools there is also `continue`: only the extra call is refused, and the model carries on. That is the default for tools."*

**Model calls:** `"end"` is the default, and 8.1 shows `"error"`. Here is a thread limit **without** a checkpointer:

```python
no_saver = create_agent("openai:gpt-5-mini", tools=[], middleware=[ModelCallLimitMiddleware(thread_limit=1)])
for number in (1, 2):
    result = no_saver.invoke({"messages": [("user", "Any shows for Dune?")]}, chat)
    print(f"question {number}:", result["messages"][-1].text)
```

```output
question 1: Dune is at 7 PM.
question 2: Dune is at 7 PM.
```

- The thread limit of 1 did nothing: without a checkpointer, every `invoke` starts counting from zero
- The two error classes aren't in `langchain.agents.middleware`. Import them from their own modules, as in 8.1 and below

**Tool calls:** the three ways side by side. The model asks for the tool twice, and only one call is allowed:

```python
from langchain.agents.middleware.tool_call_limit import ToolCallLimitExceededError   # not exported from langchain.agents.middleware

for behaviour in ("continue", "end", "error"):
    agent = create_agent("openai:gpt-5-mini", tools=[check_showtimes], middleware=[
        ToolCallLimitMiddleware(tool_name="check_showtimes", run_limit=1, exit_behavior=behaviour)])
    try:
        result = agent.invoke({"messages": [("user", "Any shows for Dune?")]})
        print(f"{behaviour:8} -> last message: {result['messages'][-1].content!r}")
    except ToolCallLimitExceededError as e:
        print(f"{behaviour:8} -> {type(e).__name__}: {e}")
```

```output
continue -> last message: 'Here are the shows.'
end      -> last message: "'check_showtimes' tool call limit reached: run limit exceeded (2/1 calls)."
error    -> ToolCallLimitExceededError: 'check_showtimes' tool call limit reached: run limit exceeded (2/1 calls).
```

- `continue`: the second call was refused, and the model still answered
- `end`: the run stopped with the limit message. `error`: the same text, as an exception

> [!IMPORTANT]
> **🏭 In production.** *Added by Claude.*
> - Set a run limit and a thread limit on every agent that talks to users
> - Send an alert when a limit is reached. It usually means a loop or a confusing tool
> - Add a time limit too, and use a database checkpointer, or the thread count is lost at a restart

## 8.8 A fallback that hides your mistakes

*Later reading.*

> [!IMPORTANT]
> **🎤 "Your backup model has been answering for a week, and nobody noticed. How?"**
>
> *"The fallback catches **every** error and writes nothing to the log. So a typo or an expired key looks like success. I fall back only for real outages, I log every switch, and I test each model once when I deploy."*

**The problem.** This model name doesn't exist, as in the class demo:

```python
agent = create_agent("openai:gpt-5.5-haiku", tools=[],                       # this model does not exist
                     middleware=[ModelFallbackMiddleware("openai:gpt-5-mini")])
reply = agent.invoke({"messages": [("user", "When is Dune showing?")]})["messages"][-1]
print("answer:      ", reply.text)
print("answered by: ", reply.response_metadata["model_name"])
```

```output
answer:       Dune is at 7:00 PM.
answered by:  gpt-5-mini
```

- The backup answered, and **no log line at any level** mentions it
- An expired key (error 401) is hidden in the same way

**The fix: fall back only for real outages** (*added by Claude*):

```python
import logging
from langchain.agents import create_agent
from langchain.agents.middleware import wrap_model_call
from langchain.chat_models import init_chat_model
from langchain_core.exceptions import ModelAPIError, ModelConnectionError, ModelRateLimitError, ModelTimeoutError

log = logging.getLogger("llm.fallback")
OUTAGE = (ModelRateLimitError, ModelAPIError, ModelConnectionError, ModelTimeoutError)   # 429, 5xx, network, timeout

def fallback_on_outage(backup):
    @wrap_model_call
    def fallback(request, handler):
        try:
            return handler(request)
        except OUTAGE as e:                      # a real outage: switch, and say so
            log.warning("primary model failed (%s); using the backup", type(e).__name__)
            return handler(request.override(model=backup))
        # ModelNotFoundError (typo) and ModelAuthenticationError (bad key) are not caught: the run fails loudly
    return fallback

def check_models(*models):
    """Run at startup or deploy: a typo or a bad key fails here, not behind a fallback."""
    for m in models:
        m.invoke("Reply with OK")

primary = init_chat_model("openai:gpt-5-mini")
backup = init_chat_model("anthropic:claude-sonnet-4-6")    # another provider, so it survives an OpenAI outage
check_models(primary, backup)
agent = create_agent(model=primary, tools=[check_showtimes], middleware=[fallback_on_outage(backup)])
```

Now the main model fails in three ways. `standin` is our test server that plays the model, not a part of LangChain:

```python
import sys
logging.basicConfig(stream=sys.stdout, format="%(levelname)s %(name)s: %(message)s")
for status in (429, 503, 404):            # the stand-in answers the primary with this error
    standin.primary_error = status
    try:
        reply = agent.invoke({"messages": [("user", "When is Dune showing?")]})["messages"][-1]
        print(f"{status} -> answered by {reply.response_metadata['model_name']}")
    except Exception as e:
        print(f"{status} -> {type(e).__name__}")
```

```output
WARNING llm.fallback: primary model failed (OpenAIRateLimitError); using the backup
429 -> answered by claude-sonnet-4-6
WARNING llm.fallback: primary model failed (OpenAIAPIError); using the backup
503 -> answered by claude-sonnet-4-6
404 -> OpenAIModelNotFoundError
```

- 429 (too many requests) and 503 (overloaded) are the provider's problem: the backup answered, with a warning in the log
- 404 (the model doesn't exist) is **your** mistake, so it fails loudly
- `check_models` finds such a mistake when you deploy. It also fails while a provider is down, so don't run it for every request
- The error classes are explained in [Chapter 3](03-models-messages-and-parameters.md), 3.8
- Give the backup **by position**, `ModelFallbackMiddleware("openai:gpt-5-mini")`. With `model=` you get a `TypeError`

## 8.9 The model says no: refusals

*Later reading.*

> [!IMPORTANT]
> **🎤 "What does your agent do when the model refuses a request?"**
>
> *"By default nothing: the refusal looks like a normal, successful answer. `ModelRefusalMiddleware` turns it into an error. Then the fallback can try another model, or I show my own polite message."*

It needs `langchain` 1.4.9 or later. As in 8.8, `standin` is our test server: here it plays two models that can refuse.

```python
from langchain.agents import create_agent
from langchain.agents.middleware import (
    ModelFallbackMiddleware, ModelRefusalMiddleware, ModelResponse, wrap_model_call,
)
from langchain.messages import AIMessage
from langchain_core.exceptions import ModelRefusalError

@wrap_model_call
def reply_on_refusal(request, handler):
    try:
        return handler(request)
    except ModelRefusalError:                          # every model refused
        return ModelResponse(result=[AIMessage("I cannot help with that request.")])

agent = create_agent(
    model="claude-sonnet-5-5",
    tools=[],
    middleware=[
        reply_on_refusal,                              # outermost: the last resort
        ModelFallbackMiddleware("gpt-6.1-sol"),        # a refusal moves on to the next model
        ModelRefusalMiddleware(),                      # innermost: turns a refusal into an error
    ],
)
```

```python
for refusing in (["claude-sonnet-5-5"], ["claude-sonnet-5-5", "gpt-6.1-sol"]):   # scripted in the stand-in
    standin.refusing = refusing
    print(f"refused by {refusing}:\n  ->", agent.invoke({"messages": [("user", "Help me with this")]})["messages"][-1].text)
```

```output
refused by ['claude-sonnet-5-5']:
  -> Here is how. (answered by gpt-6.1-sol)
refused by ['claude-sonnet-5-5', 'gpt-6.1-sol']:
  -> I cannot help with that request.
```

- **Order matters:** the refusal middleware stands **after** the fallback. In the other order the error reached the user's code (checked)
- **Retrying doesn't help:** the same request gets the same answer, so `ModelRetryMiddleware` skips refusals (checked)
- It finds only refusals that the provider marks as such. "I'd rather not" as normal text isn't found
- **While streaming,** words that were sent before the refusal are already on the screen
- Without an agent (`with_structured_output`): [Chapter 4](04-structured-output.md), 4.10

## 8.10 Choose a model for each question: the router (beta)

*Later reading.*

> [!IMPORTANT]
> **🎤 "Fallback or router?"**
>
> *"A fallback reacts when a model **fails**. A router chooses **before** the run: a small model reads the question and picks a cheap or a strong model for it."*

**Picture this.** At a hospital, the reception decides: a cold goes to the general doctor, a broken leg to the surgeon.

```python
from langchain.agents import create_agent
from langchain.agents.middleware import ModelChoice, ModelRouterMiddleware
from langchain_openai.decisions import OpenAIClassifier  # in place of the docs' TypeSafeClassifier

router = ModelRouterMiddleware(
    classifier=OpenAIClassifier(model="gpt-6-luna"),
    choices={
        "fast": ModelChoice(
            model="openai:gpt-6-luna",
            criteria="Direct lookups, extraction, and localized changes with explicit targets.",
        ),
        "powerful": ModelChoice(
            model="openai:gpt-6.1-sol",
            criteria="Architecture, novel root-cause reasoning, and high-stakes decisions.",
        ),
    },
    instructions="Choose the least costly model that can complete the task safely.",
)
agent = create_agent("openai:gpt-6-luna", middleware=[router])
```

```python
for question in ("What time is Dune showing?", "Find the root cause of last night's double bookings."):
    result = agent.invoke({"messages": [("user", question)]})
    print(f"{result['model_route'].choice:8} {result['messages'][-1].content}  <- {question!r}")
```

```output
fast     (answered by gpt-6-luna)  <- 'What time is Dune showing?'
powerful (answered by gpt-6.1-sol)  <- "Find the root cause of last night's double bookings."
```

- The simple question went to the cheap model, the hard one to the strong model
- The choice holds for the whole run. You find it in `result["model_route"]`
- **It costs one extra small call per question,** before the run starts. So it is worth it only when you have a mix of easy and hard questions. If a simple rule can decide, such as "long chat → strong model", use the rule: it costs no extra call ([Chapter 10](10-shell-tools-and-custom-middleware.md), 10.5)
- **If this small call fails, the whole run stops** (read in the source, not tested)
- It is **beta**, so the names may change. The docs use another classifier (`TypeSafeClassifier`), which is not installed here

## 8.11 More about finding personal data

*Later reading.*

> [!IMPORTANT]
> **🎤 "Can personal data still reach the user when you hide it in the answer?"**
>
> *"Yes, when the answer is streamed. The words go out while the model is still writing. LangChain 1.7 solves this: it holds the answer back and sends one clean message. In older versions the address is visible."*

**Your own detector as a function,** when a pattern isn't enough:

```python
import re
from langchain.agents import create_agent
from langchain.agents.middleware import PIIMiddleware

def detect_booking_code(content: str) -> list[dict]:
    """Detect CineBot's own booking code format: BK followed by 4 digits."""
    return [
        {"text": m.group(0), "start": m.start(), "end": m.end()}
        for m in re.finditer(r"BK\d{4}", content)
    ]

custom_pii_agent = create_agent(
    model="openai:gpt-5-mini",
    tools=[check_showtimes],
    middleware=[
        PIIMiddleware("booking_code", detector=detect_booking_code, strategy="mask"),
        PIIMiddleware("aadhaar", detector=r"\b\d{12}\b", strategy="mask"),     # regex as a STRING
    ],
)
for text in ("my booking BK1044", "aadhaar 123456789012"):
    print(custom_pii_agent.invoke({"messages": [("user", text)]})["messages"][0].content)
```

```output
my booking ****1044
aadhaar ****9012
```

- The function returns a list with one entry per find: the text, where it starts and where it ends
- **Give the pattern as text,** not as `re.compile(...)`. The compiled one is accepted, but the first run fails with `TypeError: 're.Pattern' object is not callable`. The docs show it, too
- **A 12-digit pattern finds every 12-digit number,** and misses one with spaces. Make patterns as exact as you can. An Indian PAN is `\b[A-Z]{5}[0-9]{4}[A-Z]\b`

**The card number from class** wasn't hidden. The detector checks the last digit, as real card numbers have a fixed rule for it (the Luhn check):

```python
for card in ("4111-1111-1111-1234", "4111-1111-1111-1111"):         # the class's number, then a valid test number
    agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[PIIMiddleware("credit_card", strategy="mask")])
    print(agent.invoke({"messages": [{"role": "user", "content": f"My card is {card}"}]})["messages"][0].text)
```

```output
My card is 4111-1111-1111-1234
My card is ****-****-****-1111
```

**Hiding data in a streamed answer:**

```python
from langchain.agents.middleware import PIIMiddleware
from langchain.messages import AIMessage

for flag in (False, True):
    agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[
        PIIMiddleware("email", strategy="redact", apply_to_output=flag)])
    pieces = []
    for part in agent.stream({"messages": [("user", "How do I reach you?")]}, stream_mode="messages", version="v2"):
        token, metadata = part["data"]
        if isinstance(token, AIMessage) and token.text:
            pieces.append(token.text)                      # what the reader gets, piece by piece
    print(f"apply_to_output={flag!s:5}", pieces)
```

```output
apply_to_output=False ['Contact', ' me', ' at', ' bob@example.com', ' today']
apply_to_output=True  ['Contact me at [REDACTED_EMAIL] today']
```

- `False`: the reader sees the address while the model writes. `True`: one clean message, but nothing appears until it is finished
- This is `langchain` 1.7.1. **On 1.5.0 the address goes out in both cases.** Upgrade, or don't stream
- The arguments of a tool call aren't covered: an address there still goes out

## 8.12 When a tool needs the real value: a vault

*Later reading.*

> [!IMPORTANT]
> **🎤 "The model must not see the booking code, but a tool needs it. How?"**
>
> *"I use a vault. My middleware replaces the real value with a random token before the model sees it. When the model calls the tool, the middleware puts the real value back, only for the tool. A hash can't do this, because you can't turn a hash back."*

**Picture this.** At the theatre you give your coat to the **cloakroom** and get a number. The number says nothing about your coat. Only the cloakroom can turn it back into the coat.

**Why isn't a hash enough?** Two reasons:

- **You can't turn it back.** The tool gets `<booking_code_hash:94be15f9>` and finds no booking
- **Others can guess it.** There are only 10,000 possible booking codes, so you just try them all:

```python
import hashlib, time
from langchain.agents.middleware import PIIMiddleware

agent = create_agent("openai:gpt-5-mini", tools=[], middleware=[        # detect_booking_code: the custom detector above
    PIIMiddleware("booking_code", detector=detect_booking_code, strategy="hash")])
seen = agent.invoke({"messages": [("user", "Please check booking BK1044")]})["messages"][0].content
print("the model saw:", seen)

target = seen.split(":")[1].rstrip(">")                         # 94be15f9
start = time.perf_counter()
found = [code for code in (f"BK{i:04d}" for i in range(10_000))
         if hashlib.sha256(code.encode()).hexdigest()[:8] == target]
print(f"tried BK0000-BK9999 in {(time.perf_counter() - start) * 1000:.0f} ms, found: {found}")
```

```output
the model saw: Please check booking <booking_code_hash:94be15f9>
tried BK0000-BK9999 in 6 ms, found: ['BK1044']
```

So a hash is good for telling records apart in a log. It doesn't hide a value that someone can guess.

**The vault** (*added by Claude*):

```mermaid
flowchart TD
    U["User: check BK1044"] --> H[Vault: BK1044 → random token]
    H --> M[Model sees only the token]
    M -->|tool call with the token| R[Vault: token → BK1044]
    R --> T[Tool runs with BK1044]
    T -->|result, BK1044 hidden again| M
```

```python
import re, secrets
from langchain.agents.middleware import AgentMiddleware
from langchain.messages import HumanMessage, ToolMessage

BOOKING = re.compile(r"\bBK\d{4}\b")
TOKEN = re.compile(r"<booking:[0-9a-f]{8}>")

class BookingVault(AgentMiddleware):
    """Real booking codes never reach the model. Random tokens go in; tools get the real value back."""

    def __init__(self):
        super().__init__()
        self.real, self.token_of = {}, {}   # token -> value, value -> token. Production: encrypted, per user, with a TTL

    def hide(self, text: str) -> str:
        def swap(m):
            if m.group() not in self.token_of:                   # same code, same token
                token = f"<booking:{secrets.token_hex(4)}>"      # random: nothing to reverse
                self.token_of[m.group()], self.real[token] = token, m.group()
            return self.token_of[m.group()]
        return BOOKING.sub(swap, text)

    def reveal(self, text: str) -> str:
        return TOKEN.sub(lambda m: self.real.get(m.group(), m.group()), text)

    def before_model(self, state, runtime):
        last = state["messages"][-1]
        if isinstance(last, HumanMessage) and BOOKING.search(last.text):
            return {"messages": [HumanMessage(content=self.hide(last.text), id=last.id)]}  # same id: replaces it
        return None

    def wrap_tool_call(self, request, handler):
        args = {k: self.reveal(v) if isinstance(v, str) else v for k, v in request.tool_call["args"].items()}
        result = handler(request.override(tool_call={**request.tool_call, "args": args}))   # the tool sees BK1044
        if isinstance(result, ToolMessage) and isinstance(result.content, str):
            result.content = self.hide(result.content)                                    # the model does not
        return result
```

```python
from langchain.agents import create_agent
from langchain.tools import tool
from langgraph.checkpoint.memory import InMemorySaver

@tool
def lookup_booking(code: str) -> str:
    """Look up a booking by its code."""
    bookings = {"BK1044": "Interstellar, 2 seats, 7 pm"}          # stands in for your database
    return f"Booking {code}: {bookings[code]}" if code in bookings else f"No booking found for {code}."

vault = BookingVault()
agent = create_agent(model="openai:gpt-5-mini", tools=[lookup_booking], middleware=[vault],
                     checkpointer=InMemorySaver())
config = {"configurable": {"thread_id": "t1"}}
result = agent.invoke({"messages": [("user", "Please check booking BK1044")]}, config)
for m in result["messages"]:
    print(f"{m.type:5} {m.content or m.tool_calls[0]['args']}")      # the saved thread: tokens only
print("shown to the user:", vault.reveal(result["messages"][-1].content))     # reveal only when you show the reply
```

```output
human Please check booking <booking:cad048e5>
ai    {'code': '<booking:cad048e5>'}
tool  Booking <booking:cad048e5>: Interstellar, 2 seats, 7 pm
ai    Booking <booking:cad048e5>: Interstellar, 2 seats, 7 pm is confirmed.
shown to the user: Booking BK1044: Interstellar, 2 seats, 7 pm is confirmed.
```

- **The tokens are random,** so nobody can guess the value from them
- **Show the real value only at the very end,** when you print the answer. If it goes back into the chat, the model sees it with the next message
- **In production:** keep the vault in your own database, encrypted, with an expiry date, and **one vault per user**. The tool must still check that the booking belongs to this user

## 8.13 Questions from the class

Only the ones not answered above.

| Question | Answer |
|---|---|
| Should every agent have a backup model? | The mentor: yes, every provider has outages. But a silent change to a weaker model is a risk of its own, so log it (8.8) |
| How many backups? | More than five is a sign that something is wrong. One from another provider is usually enough |
| Can a hashed value be "unhashed"? | No, that was a slip in class. You need your own record, a vault (8.12) |
| Do middlewares run in a random order? | No: [Chapter 10](10-shell-tools-and-custom-middleware.md), 10.7 |
| LangChain with middleware, or LangGraph? | [Chapter 2](02-langchain-family-and-harness-engineering.md), 2.1 |

## 8.14 Interview corner

**What interviewers listen for:** you limit costs in code, you know that a fallback can hide mistakes, and you remember that logs hold personal data too.

The 🎤 boxes above are your first answers. These questions go a step further.

### 🟡 Intermediate

<details class="qa"><summary>1. How do you choose between redact, mask, hash and block?</summary>

- **Redact** removes the value, **mask** hides a part of it, **hash** replaces it with a code that is always the same, **block** stops the run
- *Stronger answer:* I choose for each kind of data. If a tool needs a booking code, a masked one breaks the tool call

</details>

### 🔴 Senior

<details class="qa"><summary>2. Your model provider is down. How does your system keep working?</summary>

- A short problem: try again after a moment. A longer one: `ModelFallbackMiddleware` switches to a model from another provider ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.8)
- *Stronger answer:* I test the backup regularly, check that my prompts work with it too, and get an alert when it answers too often

</details>

<details class="qa"><summary>3. The model refuses a request. What does your agent do, and how do you change that?</summary>

- By default nothing special: the refusal looks like a normal answer. `ModelRefusalMiddleware` turns it into an error
- It stands **after** the fallback in the list, so another model gets a chance. If all of them refuse, my own hook catches the error and answers politely
- *Stronger answer:* asking the same model again doesn't help. I count refusals, and I know the gaps: a "no" in normal text, and words that were already streamed

</details>

<details class="qa"><summary>4. Fallback, refusal handling and router: what is the difference?</summary>

- **Fallback:** a model **failed**, so the next one gets the same request
- **Refusal handling:** a model said **no**, so the next one gets a chance
- **Router:** chooses the model **before** the run, by looking at the question (beta)
- *Stronger answer:* they work together. The router saves money, the fallback covers outages, and I log which model answered

</details>

<details class="qa"><summary>5. A tool needs the customer's real booking code, but the model provider must never see it. How?</summary>

- Not with a hash: you can't turn it back, and a short code can be guessed by trying all of them
- With a vault: the model sees a random token, my side keeps the real value, and `wrap_tool_call` puts it back only for the tool. The tool's result is hidden again
- *Stronger answer:* one vault for each user, encrypted and with an expiry date. The tool still checks whose booking it is, and logs and traces see only tokens

</details>

> [!TIP]
> **🧩 Design question to practise:** *"A health-insurance chatbot must never send member identifiers to the model provider."* Cover PII detection and strategy, inputs vs outputs vs tool results, logging, and a fallback that respects the same rule.

## Cheat sheet

```python
from langchain.agents.middleware import (
    ModelCallLimitMiddleware, ModelFallbackMiddleware, PIIMiddleware, ToolCallLimitMiddleware)

middleware = [
    PIIMiddleware("email", strategy="redact"),                              # also: mask, hash, block
    PIIMiddleware("booking_code", detector=r"BK\d{4}", strategy="redact"),  # your own pattern, as text
    ModelCallLimitMiddleware(run_limit=10, thread_limit=50),                # thread_limit needs a checkpointer
    ToolCallLimitMiddleware(tool_name="cancel_booking", thread_limit=2),    # without tool_name: all tools
    ModelFallbackMiddleware("anthropic:claude-sonnet-4-6"),                 # by position, not model=
]
reply.response_metadata["model_name"]                                       # who really answered?
```

## Recap

- **Model call limit:** `run_limit` for one request, `thread_limit` for the whole chat (needs a checkpointer)
- **Tool call limit:** for all tools or for one. The model gets an error message and can explain it
- **Fallback:** a backup model when the main one fails. It is silent, so check who answered
- **Personal data:** redact, mask, hash or block, before the model sees it. Off by default for answers and tool results
- **A guardrail is the goal, middleware is one way to build it**
- Several middlewares go in one list, and the order matters

## Practice

**After the first read:**

1. Say the answer of each 🎤 box aloud, without looking
2. Set a `run_limit` and a `thread_limit`, and make each of them stop the agent
3. Misspell the main model's name and add a fallback. Who answered? How would you notice?
4. Try all four strategies on your own phone number, with your own pattern
5. Explain guardrail and middleware with an example from your work

**After the later sections:**

6. Replace the fallback with `fallback_on_outage`, and see the typo fail (8.8)
7. Hash `BK1044`, then find it again by trying all codes. Then build the vault (8.12)
8. Assignment 2 (NovaBank): A2 Q10, a tight tool limit with a loose model limit (8.1, 8.2); B2.2, a detector for `NB-` and 8 digits with `mask` (8.4); B3.1, summary and both limits in one agent (8.6)

## How this chapter was checked

- **Rewritten for a first read (2026-12-28).** 8.1 to 8.6 are new. Old section → new section: 8.1 → 8.1, 8.7 · 8.2 → 8.2, 8.7 · 8.3 → 8.3, 8.8 (hidden mistakes), 8.9 (refusals), 8.10 (router) · 8.4 → 8.4, 8.11, 8.12 (hash and vault) · 8.5 → 8.5 · 8.6 → 8.6 · 8.7 → 8.13 · 8.8 → 8.14 · 8.9 → 8.7, 8.11
- **Corrected after a review (2026-12-28):** a full thread limit blocks the chat, and a friendly message for it (8.1). The list in 8.6 hid emails and also had a tool that sends emails; now it has `cancel_booking`, and the tool retry repeats only `check_showtimes`
- **Output boxes in 8.1 to 8.7 and the card example in 8.11 (2026-12-28):** run on `langchain` 1.5.0 and 1.7.1 with identical output, against a local stand-in for the OpenAI and Anthropic APIs with scripted answers and errors
- **The boxes in 8.9, 8.10 and 8.12 and the stream in 8.11** are unchanged from 2026-12-22 (below). Cheat sheet: not run in its new form
- The stories, the 🎤 answers, the list in 8.6 and the production notes are added by Claude

**Earlier checks.** The section numbers in this list, and in the sources below, are the old ones:

- **2026-12-22, one home per topic:** the run/thread analogy now lives only in 8.1 and the tool-limit exit behaviours only once in 8.2; "LangChain or LangGraph" points to Chapter 2 (2.1), with the interview question that repeated Chapter 2's removed (questions renumbered 1-9); middleware order points to Chapter 10 (10.8); the error-class bullet points to Chapter 3 (3.8); the other-framework names (Chapter 7, 7.11) and two 8.9 bullets that repeated 8.3 and 8.4 removed. The payment advice no longer sends you to headless tools, which are not in the Python package (Chapter 6, 6.7). `gpt-4o-mini` replaced by `gpt-5.4-mini`
- **Output blocks (2026-12-22):** run on `langchain` 1.5.0 and 1.7.1 (`langgraph` 1.2.25 and 1.3.5, `langchain-openai` 1.8.11), identical output apart from the vault's random tokens and the brute-force time, against local stand-ins for the OpenAI chat API, the Anthropic Messages API and OpenAI's Decisions API. The stand-ins script the model's tool calls, wording, refusals and HTTP errors (404, 429, 503 with OpenAI's error body)
- **Starter stack corrected (2026-12-22):** it listed the retry before the fallback, so the backup took over on the first error and nothing was retried. With the fallback first and `on_failure="error"` on the retry, a main model that was down got 3 tries, then the backup answered (why: [Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.8)
- **Found while running them:**
  - `ModelCallLimitExceededError` and `ToolCallLimitExceededError` are not exported from `langchain.agents.middleware`; the imports now name their modules
  - `apply_to_output` with the classic `stream(stream_mode="messages")`: on 1.5.0 the raw email streamed out token by token; on 1.7.1 the provider still streamed, but the reader got one redacted `AIMessage`. The example used the deprecated v3 event streaming until later that day ([Chapter 6](06-agents-and-memory.md), 6.14); it now uses `stream()`
  - `langchain-openai` 1.8.11 ships a beta `OpenAIClassifier` (`langchain_openai.decisions`), so the router example now runs; the docs' `TypeSafeClassifier` is still not installed
- Run offline with a stand-in model on `langchain` 1.4.7:
  - model call limit: run limit, thread limit, `"end"` and `"error"`, and no thread limit without a checkpointer
  - tool call limit: global plus per tool, the blocked third cancel
  - model fallback: a failing primary, the fallback seeing the same message, and the keyword `model=` `TypeError`
  - PII: redact, mask, hash and block, the card checksum, the function detector with `hash`, the regex string, the compiled-regex `TypeError`, the PAN pattern, and declaration order of two hooks
- **Not run against a live model:** a real provider outage and real tool-call choices. Class output was read from the notebook (cells 57 to 101)
- The middlewares for to-do lists, tool selection, tool errors, tool retry and tool emulation are in [Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md)
- **Details by section** (moved here from the ✅ markers):
  - *8.4 `apply_to_output` on the stream (2026-12-22):* on 1.7.1, with `apply_to_tool_results=True` as well, the tool's result was redacted on the stream and the arguments of the tool call were not. On 1.5.0 the reply, the result and the arguments all went out raw
  - *Built-in middleware page merge (2026-11-15), `langchain` 1.5.0, `langchain-core` 1.8.0, scripted models (no keys, no network):*
    - Refusals: a fake model replied with `[{'type': 'refusal', 'refusal': "I can't help with that."}]`. Without the middleware that was the final answer. With it: `ModelRefusalError` ("Model refused to produce the requested output: ..."); the thread then held only the user message, and the next turn worked. `[fallback, refusal]` gave the backup's answer; `[refusal, fallback]` raised. `reply_on_refusal` + fallback + refusal, both models refusing: `I cannot help with that request.`. `ModelRetryMiddleware(max_retries=2)` + refusal: 1 model call
    - Router: a scripted `BaseDecisionModel` subclass answering the `model_route` choice with `powerful`; a spy middleware saw only the `powerful` model; `result["model_route"].choice` was `powerful`; `LangChainBetaWarning` on construction. The docs' `TypeSafeClassifier` was not installed, so the docs' snippet itself was not run
    - PII: `re.compile(...)` detector built fine and raised `TypeError: 're.Pattern' object is not callable` on the first `invoke`; function detectors returning `value` or `text` both redacted `123-45-6789`.
  - *`ToolCallLimitMiddleware`: the exit behaviours and the error:* Checked* with `tool_name="t1"`, `run_limit=1` and a model that asked twice: `continue` gave a final model answer; `end` ended with the message `'t1' tool call limit reached: run limit exceeded (2/1 calls).`; `error` raised `ToolCallLimitExceededError` with the same text
  - *Class 12 and 13 recordings (8–9 Aug), added 2026-11-15, `langchain` 1.5.0, `langchain-core` 1.8.0, `langchain-openai` 1.8.0, with a local stand-in for the OpenAI API (404 for `gpt-5.5-haiku`, 401 for a bad key, 429 and 503 for outages, every request body logged):*
    - 8.3 typo: no fallback raised `OpenAIModelNotFoundError` (404, `model_not_found`). With `ModelFallbackMiddleware(gpt-5-mini)` the run answered `answer from gpt-5-mini`, `response_metadata["model_name"]` `gpt-5-mini-2025-08-07`, 0 warnings, 0 log lines at WARNING or above and none mentioning a fallback at any level. A 401 primary also fell back silently. The source: `model_fallback.py` catches `Exception` (re-raising only `GraphBubbleUp`) and has no log call on the switch
    - 8.3 `fallback_on_outage` (the 8.3 block, `ChatOpenAI` objects swapped in for `init_chat_model`): 429 and 503 fell back with one `WARNING llm.fallback` line each; 404 raised `OpenAIModelNotFoundError`, 401 `OpenAIAuthenticationError`; `check_models` raised the 404 at once, and also the 429 and 503. The `langchain-openai` error classes subclass both the `openai` ones and `langchain_core.exceptions` ones (`OpenAIRateLimitError` → `ModelRateLimitError`, `OpenAIAPIError` → `ModelAPIError` for 5xx). `langchain-anthropic` 1.7.10 references all six classes used here; `langchain-google-genai` 4.5.0 references four (not connection or timeout). Only OpenAI was run
    - 8.4 hash: the middleware's attributes were `_resolved_rule, apply_to_input, apply_to_output, apply_to_tool_results, detector, pii_type, strategy`; the user message became `Please check booking <booking_code_hash:94be15f9>`; the tool received the hash and answered `No booking found for <booking_code_hash:94be15f9>.`. The source keeps `sha256(value).hexdigest()[:8]`. Brute force over `BK0000`–`BK9999`: `['BK1044']` in 9 ms. Speed: 2.2 million SHA-256 per second in one Python process
    - 8.4 vault: the 8.4 blocks run as written with the stand-in model; results in the ✅ line, 2 model calls, vault size 1 (one token reused for the same code)
    - **Not run:** a real provider's 404, 401, 429 or 503 (the error classes come from the installed packages); Anthropic or Google models
- The 2026 review added the diagrams, 🏭 In production boxes, graded interview layout, extra senior and design questions and the cheat sheet. These are Added by Claude: standard engineering practice. Cheat-sheet APIs were checked against the installed `langchain` 1.4.7 signatures
- **Cheat sheet:** ran all four middleware in one agent; the email address was redacted from the stored input; the call limits and the model fallback were constructed but not triggered. Ran on `langchain` 1.4.7 with a scripted fake chat model (no API keys, no network), so no real model call was made.

## Sources and further reading

- Live-Class-2026, `classes_summary/12 - 08 Aug - Mastering Middleware.md` and `classes_summary/13 - 09 Aug - Guardrails, Todo Lists & Tool Resilience.md` (tool call limit, guardrails and PII parts)
- Live-Class-2026, `classes_transcription_summary/12 - 08 Aug - LangChain - Mastering Middleware.md` and `classes_transcription_summary/13 - 09 Aug - LangChain - Middlware & Tools.md` (the same parts)
- Live-Class-2026, `MIddleware.ipynb` (cells 57 to 97), the whiteboard `Agent-Middleware-Architecture.pdf` and the folder README in `Weekend 06 - 1 Aug/11-12 - 1-8 Aug - Agents, Memory & Middleware/`
- Live-Class-2026, `Weekend 07 - 8-9 Aug/README.md` (the other files in that folder are copies of Weekend 06 files)
- Section 8.9 and the corrections in 8.3 and 8.4 are from testing, not from the class sources
- LangChain docs: [Built-in middleware](https://docs.langchain.com/oss/python/langchain/middleware/built-in), read in full 2026-11-15 from its source (`langchain-ai/docs` commit `04d4d4a`, `src/oss/langchain/middleware/built-in.mdx`; docs.langchain.com was blocked from this environment). Used for "Refusals" and "Choosing the model per run" in 8.3 and the PII additions in 8.4
- LangChain docs: [Move from event streaming to `stream()`](https://docs.langchain.com/oss/python/migrate/event-streaming) (read 2026-12-22), for what `PIIMiddleware` redacts on a live stream in 8.4
- Class recording transcripts, 8 Aug 2026 (class 12, teaching part 00:10–03:18) and 9 Aug 2026 (class 13, teaching part 00:00–03:11), uploaded by you; the doubt sessions after them were left out: the misspelled fallback demo, "more than five fallbacks", "every agent should have a fallback", the hash strategy and "I can unhash it"
- Added by Claude: `fallback_on_outage`, `check_models` and the bullets around them in 8.3 (except the class's five-fallbacks rule), the token vault in 8.4, and interview questions 8–9

Previous: [Chapter 7, Middleware basics](07-middleware.md) · Next: [Chapter 9, Guardrails, to-do lists and tool resilience](09-guardrails-to-do-lists-and-tool-resilience.md)
