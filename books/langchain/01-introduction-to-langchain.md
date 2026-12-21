# Chapter 1: Introduction to LangChain

*From a plain model to a working, remembering agent in about 20 lines.*

## 1.1 Why a framework

- **Agent** = a model that decides the next step, calls tools, and loops until it has an answer
- The raw loop is easy to write **once**. Repeating it in every project is the pain:

| You must handle | Without a framework | With LangChain |
|---|---|---|
| Different providers | One SDK each, different message shapes | Change one string |
| Tool schemas | Hand-written JSON | Built from your function |
| Memory | Your own storage | Checkpointer + `thread_id` |
| Retries, approvals, limits | Your own code | Middleware ([Ch7](07-middleware.md)) |
| Tracing | Print statements | LangSmith ([Ch15](15-testing-agents-and-tracing.md)) |

- **LangChain** supplies that plumbing. You choose the model, tools and instructions. It runs the loop
- **Quick test:** if an AI tells *you* to search the web and paste results back, it is not acting as an agent. An agent calls the tool **itself**

## 1.2 Agent = model + harness

```mermaid
flowchart LR
    U([User question]) --> M[Model]
    M -->|asks for a tool| T[Run the tool]
    T -->|result| M
    M -->|no tool needed| A([Final answer])
    subgraph H[Harness: create_agent]
        M
        T
    end
```

- **Model:** text in, text out. No memory, no tools, no actions
- **Harness:** everything around the model:
  - system prompt (role and rules)
  - tools (actions the model can request)
  - the loop (call model → run tools → feed results back → repeat)
  - memory (stored conversation)
  - middleware (hooks on the loop, from [Chapter 7](07-middleware.md))
- `create_agent()` is LangChain's harness: minimal, but highly configurable

> [!TIP]
> Say it this way in an interview: **"The model is stateless and can't act. Almost everything useful in an agent comes from the harness."**

## 1.3 The LangChain family

- Four layers, not rivals: **Deep Agents** (batteries included) → **LangChain** (`create_agent`, this book) → **LangGraph** (low-level graph) → **LangSmith** (tracing and evals)
- Code with `AgentExecutor` or `LLMChain` is pre-v1 **LangChain Classic** (`langchain-classic`). Mismatched code usually means a version difference
- The full comparison, the class's food analogy and when to pick each: [Chapter 2](02-langchain-family-and-harness-engineering.md), 2.1

## 1.4 Set up a project

```bash
uv init
uv add langchain langchain-openai langchain-anthropic
uv sync
```

```output
Initialized project `langchain-demo`
Using CPython 3.13.18 interpreter at: /usr/local/bin/python3.13
Creating virtual environment at: .venv
Resolved 50 packages in 894ms
Prepared 48 packages in 872ms
Installed 48 packages in 62ms
 + annotated-types==0.8.0
 + anthropic==2.23.0
 ...
 + langchain==1.7.1
 + langchain-anthropic==1.9.2
 + langchain-core==1.9.6
 + langchain-openai==1.8.11
 + langgraph==1.3.5
 ...
Resolved 50 packages in 2ms
Checked 48 packages in 0.52ms
```

- `uv add` creates `.venv`, installs everything and writes `uv.lock`. `uv sync` then only checks that `.venv` matches the lock
- **`langgraph` comes in with `langchain`**: `create_agent` runs on it
- *Run on 21 Dec 2026. The download lines and most of the 48 package lines are cut (`...`)*

Create three files:

| File | Holds | Commit it? |
|---|---|---|
| `.env` | Your real provider keys | ❌ Never |
| `.gitignore` | Must list `.env` and `.venv` | ✅ Yes |
| `.env.example` | Key names with empty values | ✅ Yes |

```bash
# .env.example
OPENAI_API_KEY=
ANTHROPIC_API_KEY=
```

- Three installs pull in many dependencies: the class saw 45; on 21 Dec 2026 it was 48, with `langchain` 1.7.1. That is normal, and `uv.lock` pins every one of them
- `pyproject.toml` already does the job of `requirements.txt`
- You need **your own key** for each provider. LangChain is only the harness: it needs no key of its own
- `uv init` writes a `.gitignore` that lists `.venv` but **not `.env`**. Add `.env` yourself before the first commit

```bash
echo ".env" >> .gitignore
tail -3 .gitignore
```

```output
# Virtual environments
.venv
.env
```

**Run your files with `uv run`.** A two-line check file, `check.py`:

```python
from langchain.agents import create_agent
print("ok")
```

With a Python whose LangChain is pre-v1 (0.3.27 here):

```bash
python check.py
```

```output
Traceback (most recent call last):
  File ".../check.py", line 1, in <module>
    from langchain.agents import create_agent
ImportError: cannot import name 'create_agent' from 'langchain.agents' (.../site-packages/langchain/agents/__init__.py)
```

With the project's `.venv`, which `uv run` always uses:

```bash
uv run python check.py
```

```output
ok
```

> [!WARNING]
> **`ImportError: cannot import name 'create_agent'` means the wrong Python ran your file.**
> - In class, a plain `python langchain_agents.py` picked up a Python that had an old, pre-v1 LangChain installed. The class's message also suggested `create_react_agent`, an older API.
> - The mentor fixed it by activating the venv: `source .venv/bin/activate` on Mac and Linux, `.venv\Scripts\activate` on Windows.
> - `uv run python file.py` avoids the problem, with no "activate" needed.

> [!CAUTION]
> **🔒 Keys and git**
> - A key pushed to a public repo is found by bots within minutes. Deleting the commit is **not** enough: **revoke the key** and create a new one. See [Chapter 3](03-models-messages-and-parameters.md), section 3.2.
> - It happened in class 05. The mentor's own push was blocked because an OpenAI key sat in a committed `.env`; he then deleted the key. The screenshot below is from the class whiteboard.

![Class whiteboard: GitHub Desktop's "Push Blocked: Secret Detected" dialog. Secret Scanning found an OpenAI API key in a .env file at line 3 of the class repo, with Bypass and Ok buttons](images/whiteboard-github-push-blocked-secret-detected.png)

- **What blocked it:** GitHub's **push protection**. Since 2024 it is on by default for pushes to public repositories. It checks each push against known key formats (OpenAI, AWS, Stripe and many more) **before** the commit lands
- **It is a safety net, not a plan:**
  - it only knows provider key patterns. A database password or an internal token can slip through
  - **Bypass** lets the push through anyway
- *Added by Claude:* when a key leaks, act in this order:
  1. Revoke the key at the provider and create a new one
  2. Check the provider's usage page for calls you did not make
  3. If the repo matters, remove the file from git history (`git filter-repo`)
  4. Add a pre-commit secret scanner (for example `gitleaks`) so it can't happen again

## 1.5 Your first agent

**Step 1: build the agent and ask one question**

```python
from langchain.agents import create_agent

def get_weather(city: str) -> str:
    """Get weather for a given city."""
    return f"It's always sunny in {city}!"

agent = create_agent(
    model="openai:gpt-5.4-mini",     # "provider:model-name"
    tools=[get_weather],
    system_prompt="You are a helpful weather assistant.",
)

result = agent.invoke(
    {"messages": [{"role": "user", "content": "Weather in San Francisco?"}]}
)
print(result["messages"][-1].content)
print(result["messages"][-1].content_blocks)
```

```output
It's currently sunny in San Francisco.
[{'type': 'text', 'text': "It's currently sunny in San Francisco."}]
```

- `.content` is the answer as plain text. `.content_blocks` is the same answer as typed blocks, the docs' choice

| Argument | What it does | Watch out for |
|---|---|---|
| `model` | `provider:model-name` string. Switch provider by changing the prefix | Model names change often. Check the provider's current list. The class used `openai:gpt-5.5`, the docs now show `openai:gpt-6.1-sol`, and this book uses the cheaper `gpt-5.4-mini`. `gpt-4o-mini`, used here before, is reported to leave OpenAI's API on 14 Jan 2027 |
| `tools` | Plain Python functions. The JSON schema is built from **name, type hints and docstring** | A vague docstring = wrong tool choice |
| `system_prompt` | Role and rules | Keep it specific and actionable |
| `agent.invoke(...)` | Runs the whole loop, returns when the model stops asking for tools | It can loop. Set a step limit (1.8) |

> [!WARNING]
> **The model never sees your code.** It only sees the tool's name, parameters and docstring. A vague docstring is the top reason for wrong tool choices.

`@tool` makes the tool explicit ([Chapter 5](05-tools.md)):

```python
from langchain.tools import tool

@tool
def get_weather(city: str) -> str:
    """Get the current weather for a city. Use for any weather question."""
    return f"It's always sunny in {city}!"
```

### What comes back

**Step 2: look at every message the run produced**

```python
for m in result["messages"]:
    m.pretty_print()
```

```output
================================ Human Message =================================

Weather in San Francisco?
================================== Ai Message ==================================
Tool Calls:
  get_weather (call_Xy12)
 Call ID: call_Xy12
  Args:
    city: San Francisco
================================= Tool Message =================================
Name: get_weather

It's always sunny in San Francisco!
================================== Ai Message ==================================

It's currently sunny in San Francisco.
```

```mermaid
sequenceDiagram
    participant U as HumanMessage
    participant M as Model
    participant T as Tool
    U->>M: "Weather in San Francisco?"
    M->>T: AIMessage: tool call get_weather(city="San Francisco"), id=abc
    T->>M: ToolMessage: "It's always sunny...", id=abc
    M->>U: AIMessage: final answer
```

1. **`HumanMessage`:** the question
2. **`AIMessage`:** empty text plus a **tool call** (`get_weather`, `city: San Francisco`, id `call_Xy12`)
3. **`ToolMessage`:** the function's return value, with the **same id** as step 2. LangChain also stores the tool's `name`, which helps when you read logs
4. **`AIMessage`:** the final answer

- The model was called **twice**: once to ask for the tool, once to answer. **Every tool round trip is another paid model call**

**Step 3: the ids, the stop reason and the tokens**

```python
ai, tool_msg = result["messages"][1], result["messages"][2]
print("id from the provider:", ai.tool_calls[0]["id"])
print("id copied by harness:", tool_msg.tool_call_id)
print("finish_reason:       ", ai.response_metadata["finish_reason"])
print("usage, 1st call:     ", ai.usage_metadata)
print("usage, 2nd call:     ", result["messages"][3].usage_metadata)
```

```output
id from the provider: call_Xy12
id copied by harness: call_Xy12
finish_reason:        tool_calls
usage, 1st call:      {'input_tokens': 141, 'output_tokens': 18, 'total_tokens': 159, 'input_token_details': {}, 'output_token_details': {}}
usage, 2nd call:      {'input_tokens': 177, 'output_tokens': 11, 'total_tokens': 188, 'input_token_details': {}, 'output_token_details': {}}
```

- **The two ids match.** The provider writes the id inside its reply; the harness only copies it into the `ToolMessage`. That is how the model knows which result answers which call, which matters when it asks for several tools at once
- The id is **new on every call**: in class, asking about Tokyo a second time produced a fresh id and a second tool call
- **`finish_reason`** is `tool_calls` on the first reply and `stop` on the final answer
- **Token counts:** OpenAI calls them `prompt_tokens` and `completion_tokens`. LangChain puts them in `usage_metadata` as `input_tokens` and `output_tokens`, with the **same keys for every provider**
- **Input grew from 141 to 177 tokens:** the whole history, now including the tool result, is sent again on the second call

> [!NOTE]
> **"Why is it slow?"** In class the agent took a while to answer.
> - **The mentor's view:** LangChain adds work (ids, message objects, bookkeeping).
> - **Measured, added by Claude:** with a fake model, a whole run with one tool round trip took about **3 ms** of LangChain time (median of 200 runs on `langchain` 1.5.0). The seconds you wait are the **two model calls**: network plus generation, and reasoning models such as `gpt-5.5` think before they answer.
> - **So cut latency by:** making fewer model calls, picking a faster model, letting the model request tools in parallel, caching tool results ([Chapter 5](05-tools.md), 5.4) and streaming (1.8). Dropping the framework saves milliseconds, not seconds.

✅ *Output: run on `langchain` 1.5.0 and 1.7.1 (same output) against a local stand-in for the OpenAI API, serving the class's token numbers. A real model's wording and ids will differ.*

## 1.6 Memory

- Each `invoke` sees **only the messages you pass in**
- So "Hi, I am Mayank" in one call and "Who am I?" in the next: the agent does not know
- Fix: a **checkpointer** (stores state) plus a **thread_id** (picks the conversation)

```python
from langgraph.checkpoint.memory import InMemorySaver

agent = create_agent(
    model="openai:gpt-5.4-mini",
    tools=[get_weather],
    system_prompt="You are a helpful assistant.",
    checkpointer=InMemorySaver(),
)

config = {"configurable": {"thread_id": "chat-1"}}
agent.invoke({"messages": [{"role": "user", "content": "Hi, I am Mayank"}]}, config)
reply = agent.invoke({"messages": [{"role": "user", "content": "Who am I?"}]}, config)
for m in reply["messages"]:
    print(f"{type(m).__name__:13} {m.content!r}")
```

```output
HumanMessage  'Hi, I am Mayank'
AIMessage     'Nice to meet you, Mayank!'
HumanMessage  'Who am I?'
AIMessage     'You are Mayank.'
```

- The second call sent only "Who am I?", yet the result holds **all four messages**: the checkpointer loaded the first turn from thread `chat-1`

Now the same agent with a new `thread_id`:

```python
other = agent.invoke({"messages": [{"role": "user", "content": "Hello"}]},
                     {"configurable": {"thread_id": "chat-2"}})
print("messages in chat-1:", len(reply["messages"]))
print("messages in chat-2:", len(other["messages"]))
```

```output
messages in chat-1: 4
messages in chat-2: 2
```

- Same `thread_id` → remembers. New `thread_id` → fresh start: `chat-2` holds only its own question and answer
- `InMemorySaver` is lost when the process ends. Durable savers, long-term memory and one thread per conversation: [Chapter 6](06-agents-and-memory.md). Keeping a long thread small: [Chapter 7](07-middleware.md)

✅ *Output: run on `langchain` 1.5.0 and 1.7.1 (same output) against a local stand-in for the OpenAI API. The model's replies are scripted; the message lists are what the checkpointer really stored.*

## 1.7 Trade-offs, and when not to use LangChain

| You gain | You give up |
|---|---|
| A working agent in a few lines | Some visibility: the tool schema is inferred |
| Provider swap by changing a string | Some speed: message objects, ids, bookkeeping |
| Memory, structured output, middleware, tracing on tap | Fine control, unless you step down to LangGraph |
| A large integration ecosystem | One more fast-moving dependency to upgrade |

- **Career angle:** depth in the fundamentals (the raw loop) lasts longer than a list of framework names. Clients care about control and speed, not how many frameworks you know
- **The mentor's practice:** for some client work he writes his own agent, or uses no agent at all. If the framework's run time can't be improved, the client won't accept the software

### Agent, or a single model call?

- **The mentor, class 05:** "I don't create agents in real world in my real problems. This is a lot time saving and token saving." Often one model call that picks the tool, followed by plain code, is enough:

```python
from langchain.chat_models import init_chat_model

TOOLS = {t.name: t for t in [get_weather]}   # the @tool version from 1.5
model = init_chat_model("openai:gpt-5.4-mini").bind_tools(list(TOOLS.values()))

msg = model.invoke("Weather in Tokyo?")          # one model call
print("tool_calls:", msg.tool_calls)
for call in msg.tool_calls:                       # your code runs the tool. No loop, no second call
    print("result:    ", TOOLS[call["name"]].invoke(call["args"]))
```

```output
tool_calls: [{'name': 'get_weather', 'args': {'city': 'Tokyo'}, 'id': 'call_Tk01', 'type': 'tool_call'}]
result:     It's always sunny in Tokyo!
```

- The model only **chose** the tool and its arguments. Your code ran it, and nobody sent the result back, so there was **one** model call and no loop

- *Added by Claude:* how to choose
  - **The steps are known in advance** (classify, then look up, then format) → a **workflow**: your code calls the model at fixed points. It is cheaper, faster and easier to test
  - **The model must decide the next step** from what it just learned → an **agent loop** (`create_agent`)
  - Interview line: **"Use the least autonomy that solves the problem."**

✅ *Output: run on `langchain` 1.5.0 and 1.7.1 (same output) against a local stand-in for the OpenAI API: the stand-in counted exactly one model request.*

> [!IMPORTANT]
> **🏭 In production: the landscape you will be asked about**
>
> | If the team… | They often pick |
> |---|---|
> | Wants a cross-provider Python agent with middleware | LangChain `create_agent` (+ LangGraph when flows get custom) |
> | Cares most about typed, validated outputs | Pydantic AI |
> | Is committed to one model vendor | That vendor's SDK: OpenAI Agents SDK, Claude Agent SDK, Google ADK |
> | Builds a TypeScript web app | Vercel AI SDK or Mastra |
>
> - **Don't reach for a framework** for a single model call or a fixed two-step pipeline: the plain provider SDK is simpler.
> - The framework is free; **the real running cost is model API spend**, so count model calls per task.
> - *Added by Claude; sources at the end of the chapter.*

## Questions from the class (classes 05–06)

Asked during the teaching part of the classes on 11 and 12 Jul. The after-class doubt sessions are not included, and neither is the pure-Python agent build.

| Question | Answer |
|---|---|
| Is the system message sent only the first time? | No, on every call: the model is stateless. *Tested:* `create_agent` put the `system_prompt` first in **both** model requests of a one-tool run, so you pay for its tokens on every step |
| Is the tool schema part of the context? | Yes. Every tool's name, description and parameters go with every model call. More tools = more input tokens per step |
| Do we need an API key for LangChain itself? | No. LangChain is the harness. You need a key for the model provider you call |
| Can it run with Groq? | Yes. `uv add langchain-groq`, set `GROQ_API_KEY`, then `init_chat_model("groq:llama-3.3-70b-versatile")`. *Tested:* that returned a `ChatGroq`. Gemini, OpenRouter, Ollama, Azure and Bedrock work the same way |
| Does every provider return the same response shape? | No. *Added by Claude:* LangChain maps them all into the same `AIMessage` fields (`tool_calls`, `usage_metadata`, `content_blocks`), so your code doesn't change |
| Is `max_tokens` the output limit? | Yes: it caps the completion (output) tokens. That also caps what one call can cost, even if someone abuses a leaked key |
| Will the tool-call id be the same if I ask the same question again? | No. The provider writes a new id every time (1.5) |
| If the description is optional, how does the model know when to call the tool? | It guesses from the name, and may guess wrong. Write the docstring (1.5) |
| Can we use Pydantic for the tool schema? | The mentor: yes, but then you must dump it to JSON yourself. *Added by Claude:* in LangChain, `@tool(args_schema=CityArgs)` takes a Pydantic model directly, field descriptions included ([Chapter 5](05-tools.md)) |
| What if the model asks for a tool that doesn't exist? | The class: you get an error. *Tested in LangChain:* the harness answers with an error `ToolMessage` and the loop goes on (1.8) |
| Can the model ask for several tools at once? | Yes, each with its own id. Claude searched FIFA and NBA results as two separate tool calls in the class demo |
| Why a max-turns limit, and what is LangChain's default? | It stops runaway loops and made-up repeat calls; the mentor picked 4–5 by trying. LangChain's default is 9,999 steps, so set your own (1.8) |
| Is there a TTL option on the `@tool` decorator? | No. Cache inside the tool, or in Redis ([Chapter 5](05-tools.md), 5.4) |
| What is `config` doing in `invoke`? Is it always needed? | Only with a checkpointer: `thread_id` picks the conversation (1.6). It also carries `recursion_limit` |
| How many messages can memory hold without a database? | A Python list holds as many as RAM allows, but the context window doesn't. Long threads must be trimmed or summarised ([Chapter 7](07-middleware.md)) |
| Why learn the raw loop if the industry uses LangChain? | The mentor: companies pay for people who can control what happens inside an agent. Frameworks are quick to learn once the basics are clear |

## 1.8 Added by Claude, not from the sources

Not in the course material. Well-established practice, but check current docs before relying on it.

- **Prompt injection**
  - A fetched web page can contain text written to look like instructions. Treat tool output as **data**, never as instructions
  - Do not give an agent that reads the open web tools that can also send, delete or spend, without a human approval step ([Chapter 11](11-runtime-and-human-in-the-loop.md)). A guardrail for it: [Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.1
- **SSRF** (the model steered to internal URLs) and the allow-list fix: [Chapter 5](05-tools.md), 5.4
- **Set your own step limit**
  - On `langchain` 1.5.0, `create_agent` sets `recursion_limit=9999` (LangGraph's own default is 10007)
  - One step is one node run, so a model call plus its tool run uses two steps
  - *Tested:* a fake model that always asked for a tool made **5,000 model calls** before `GraphRecursionError`. With a real model, every one of them is paid
  - A looping agent can run, and cost money, for a long time

```python
from langgraph.errors import GraphRecursionError

try:
    agent.invoke(
        {"messages": [{"role": "user", "content": "Weather in Tokyo?"}]},
        config={"recursion_limit": 25},
    )
except GraphRecursionError as e:
    print(f"{type(e).__name__}: {e}")
```

```output
GraphRecursionError: Recursion limit of 25 reached without hitting a stop condition. You can increase the limit by setting the `recursion_limit` config key.
For troubleshooting, visit: https://docs.langchain.com/oss/python/langgraph/errors/GRAPH_RECURSION_LIMIT
```

- With a model that asks for a tool every time, the run stopped after **13 model calls** instead of thousands

- In production, prefer `ModelCallLimitMiddleware` and `ToolCallLimitMiddleware` ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md)). They count model and tool calls directly, and can end the run gracefully instead of raising
- **A tool name the model invents**
  - *Tested:* the model asked for `get_wether`. The harness did not crash. It answered with a `ToolMessage` whose `status` was `"error"`:
    `Error: get_wether is not a valid tool, try one of [get_weather].`
  - The model reads that and usually retries with the right name
  - Log these errors: frequent ones mean tool names or descriptions are unclear

- **Tools with side effects can run more than once**
  - Loops, retries or a model asking twice can repeat a call
  - Make write, send and charge tools **idempotent** (safe to repeat), or guard them with approval
- **`create_agent` is the current way to build agents in LangChain v1.** Older tutorials use other helpers

✅ *Verified on `langchain` 1.5.0, and the limit re-checked on 1.7.1: `agent.config` showed `recursion_limit: 9999`; the runaway counts above; the unknown-tool `ToolMessage`.*

### Watch the agent work: streaming

- `invoke` waits for the whole loop. `agent.stream(..., stream_mode="updates")` yields each step as it finishes: a one-tool run gives `model` → `tools` → `model`
- Token streaming, the other stream modes and async (`astream`, `ainvoke`): [Chapter 3](03-models-messages-and-parameters.md), 3.6 and [Chapter 6](06-agents-and-memory.md), 6.8

✅ *Verified on `langchain` 1.5.0 with a scripted fake model: the `updates` stream produced `model`, `tools`, `model`.*

### First errors you will hit, and the fix

| Symptom | Cause | Fix |
|---|---|---|
| `ValueError: Checkpointer requires ... thread_id` | Agent has a checkpointer, call has no config | Pass `config={"configurable": {"thread_id": "..."}}` on **every** call |
| Agent "forgets" between calls | No checkpointer, or a new `thread_id` each call | Add a checkpointer; reuse the same `thread_id` |
| Model answers from memory instead of calling the tool | Vague tool name or docstring | Say *when* to use it in the docstring and in the system prompt |
| Wrong tool chosen | Two tools with overlapping descriptions | Make descriptions mutually exclusive |
| `GraphRecursionError` | Hit `recursion_limit` (model keeps calling tools) | Read the trace: usually a tool returns something the model can't use; fix it, don't just raise the limit |
| Authentication error on the first call | Key missing from `.env` or not loaded | `load_dotenv()` before creating the agent; check the variable name the provider expects |
| Run crashes inside a tool | Tool raised an exception | Return an error string, or use tool-error middleware ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md)) |
| `ImportError: cannot import name 'create_agent'` | The Python that ran the file has an old, pre-v1 LangChain | `uv run python file.py` (1.4) |
| `ToolMessage`: `Error: get_wether is not a valid tool` | The model misspelled or invented a tool name | Clear, distinct tool names; check the prompt doesn't mention a tool you removed |
| "Prompt is too long" / context-length error | A tool returned a whole document, or the thread grew too long | Return small results from tools ([Chapter 5](05-tools.md), 5.4); trim history ([Chapter 7](07-middleware.md)) |

✅ *Verified: the missing-`thread_id` message above is the exact text raised on `langchain` 1.5.0.*

> [!TIP]
> **Debugging habit:** when an agent misbehaves, print `result["messages"]` with `pretty_print()` (or open the LangSmith trace) **before** changing the prompt. The messages show whether the model asked for the wrong tool, the tool returned junk, or the model ignored a good result. Each needs a different fix.

## 1.9 Interview corner

**What interviewers listen for:** you separate the **model** from the **harness**, you know the loop's stop condition, and you raise **cost, limits and security** without being asked.

### 🟢 Basic

<details class="qa"><summary>1. What is an agent in LangChain?</summary>

- A model plus a harness: instructions, tools, loop, memory, middleware
- `create_agent()` is the minimal configurable harness
- *Stronger answer:* the model alone is stateless and cannot act, so almost everything useful comes from the harness

</details>

<details class="qa"><summary>2. When does the agent loop stop?</summary>

- When the model replies **without** requesting a tool
- *Stronger answer:* you still need a safety limit in case it keeps calling tools. `create_agent`'s default is 9,999 steps, so set `recursion_limit` or the call-limit middleware yourself

</details>

<details class="qa"><summary>3. How does LangChain describe your function to the model?</summary>

- From its name, type hints and docstring. `@tool` gives explicit control
- *Stronger answer:* the docstring is effectively part of the prompt, so write it for the model

</details>

### 🟡 Intermediate

<details class="qa"><summary>4. Why use a framework instead of writing the loop yourself?</summary>

- The loop is easy. The plumbing is not: providers, tool schemas, structured output, memory, retries, approvals, tracing
- *Stronger answer:* name the costs (less visibility, overhead, one more dependency) and say you can still write the loop by hand

</details>

<details class="qa"><summary>5. Why does an agent forget between runs, and how do you fix it?</summary>

- Each `invoke` sees only what you pass in. Fix: checkpointer + `thread_id`
- *Stronger answer:* the in-memory saver dies with the process, so production uses a database-backed one, with one thread per conversation

</details>

<details class="qa"><summary>6. What is <code>tool_call_id</code> for, and who creates it?</summary>

- The provider writes it into the model's tool request. The harness copies it into the `ToolMessage` that carries the result
- It tells the model which result answers which request, which matters when it asks for several tools at once
- *Stronger answer:* it is new on every call, even for an identical question, so never use it as a cache key. Cache on the tool name plus normalised arguments

</details>

<details class="qa"><summary>7. The model asks for a tool that doesn't exist. What happens in <code>create_agent</code>?</summary>

- No crash. The harness returns an error `ToolMessage` ("… is not a valid tool, try one of [...]") and the loop continues, so the model can correct itself
- *Stronger answer:* treat a rising rate of these errors as a signal: unclear tool names, overlapping descriptions, or a prompt that mentions a tool you removed. Track it in traces

</details>

### 🔴 Senior

<details class="qa"><summary>8. Your agent answers correctly but costs 3x the estimate. Where do you look?</summary>

- Count model calls per task: every tool round trip is another call, and the whole history is resent each time
- *Stronger answer:* check for repeated tool calls (loops), a growing thread, oversized tool outputs, and a too-large model; then cap steps, trim history, and route easy steps to a cheaper model ([Ch8](08-prebuilt-middleware-limits-fallback-and-pii.md), [Ch10](10-shell-tools-and-custom-middleware.md))

</details>

<details class="qa"><summary>9. Users say the agent is slow. Where does the time go, and what do you change?</summary>

- Almost all of it is model calls. LangChain itself took about 3 ms per run in a test with a fake model
- Count the model calls per answer: each tool round trip adds one, and reasoning models also think before they answer
- *Stronger answer:* fewer round trips (one tool that does more, parallel tool calls), a faster model for easy steps, cached tool results, and streaming so the user sees progress. Measure in traces before and after each change

</details>

<details class="qa"><summary>10. When would you not build an agent at all?</summary>

- When the steps are known in advance: a workflow with fixed model calls is cheaper, faster and easier to test
- One model call with `bind_tools` can pick the tool, and plain code runs it. No loop
- *Stronger answer:* "Use the least autonomy that solves the problem." Move to an agent only when the next step depends on what the model just learned

</details>

<details class="qa"><summary>11. A teammate pushed an API key to GitHub. What do you do, in order?</summary>

- Revoke the key and issue a new one first; deleting the file or commit doesn't help, because bots scan pushes within minutes
- Check the provider's usage for calls you didn't make, then remove the secret from history if the repo matters
- *Stronger answer:* prevent the next one. Keep `.env` in `.gitignore` (`uv init` doesn't add it), add a pre-commit secret scanner, and keep GitHub push protection on. It only knows provider key formats, and "Bypass" exists

</details>

> [!TIP]
> **🧩 Design question to practise:** *"Design a support agent that looks up orders and can issue refunds."* Cover the tools, which ones need approval, memory per conversation, a step limit, and how you would trace a bad refund.

## Cheat sheet

```python
agent = create_agent(model="provider:model", tools=[fn], system_prompt="...",
                     checkpointer=InMemorySaver())        # memory (dev only)
agent.invoke({"messages": [{"role": "user", "content": "..."}]},
             config={"configurable": {"thread_id": "t1"}, "recursion_limit": 25})
# result["messages"]: Human → AI(tool call, id) → Tool(same id) → AI(answer)
ai.usage_metadata                     # input_tokens / output_tokens, same keys for every provider
```

```bash
echo ".env" >> .gitignore      # uv init doesn't add it
uv run python app.py           # always the project's .venv
```

## Recap

- Agent = **model + harness**. `create_agent()` is the harness
- You give `model`, `tools`, `system_prompt`. `invoke` runs the loop
- Result = human → AI (tool call) → tool result (same id) → final AI. The provider writes the id, new every call
- Tool descriptions come from name, type hints, **docstring**
- Memory = **checkpointer + thread_id**. In-memory is lost when the process ends
- `create_agent` defaults to 9,999 steps: set your own limit
- Frameworks trade some visibility for a lot of plumbing. The latency and cost are in the model calls, so count them
- Keys: `.env` in `.gitignore`, push protection is only a safety net, a leaked key is revoked first

## Practice

1. New project with `uv add langchain langchain-openai langchain-anthropic`, plus `.env`, `.gitignore`, `.env.example`. Check whether `uv init`'s `.gitignore` already lists `.env`
2. Build the weather agent. Print the messages and match each to a step of the hand-built loop
3. Add `InMemorySaver` and `thread_id`. Show it remembers within a thread and forgets across threads
4. Write a tool with a clear docstring, then make it vague and watch tool choice get worse
5. Set `recursion_limit=3` and give the agent a task that needs more steps. Read the error
6. Ask the same question twice and compare the tool-call ids

## How this chapter was checked

- **Output blocks (added 2026-12-21):** every `output` block comes from running its code. Python snippets ran on `langchain` 1.5.0 and on 1.7.1 (`langgraph` 1.3.5, `langchain-openai` 1.8.11, Python 3.13) with identical output, against a local stand-in for the OpenAI Chat Completions API that counted requests and served scripted replies (the 1.5 token numbers are the class's). The `uv` output is from a real `uv init` / `uv add` / `uv sync` on 21 Dec 2026, which installed `langchain` 1.7.1. The `ImportError` came from a venv with `langchain` 0.3.27
- **Run offline on `langchain` 1.5.0** (`langgraph` 1.2.22, `langchain-openai` 1.8.0, Python 3.13), with scripted fake chat models and a local stand-in for the OpenAI Chat Completions API (`OPENAI_BASE_URL` pointed at it). No API keys, no real model calls
- **1.4:** a fresh `uv init` plus the three `uv add`s locked 49 packages, and `uv init`'s `.gitignore` listed `.venv` but not `.env`. A venv with `langchain` 0.3.27 raised the `create_agent` `ImportError`; `uv run` in the project printed `ok`
- **1.5:** the printed trace (the token numbers are the class's, served by the stand-in), matching ids, `ToolMessage.name`, `finish_reason`, `usage_metadata`, `content_blocks`. Framework time: 200 runs with a fake model, median 3.3–3.7 ms
- **1.7:** the single-call router made one model request and ran the tool from code
- **1.8:** `agent.config` showed `recursion_limit: 9999`; a runaway fake model made 5,000 model calls before `GraphRecursionError` (13 with `recursion_limit=25`); the unknown-tool `ToolMessage` text
- **Questions from the class:** the system prompt in both requests, `@tool(args_schema=...)`, and `init_chat_model("groq:...")` returning `ChatGroq` (`langchain-groq` 1.1.3)
- **Every other code block** re-run on 1.5.0: memory per `thread_id`, streaming steps, the missing-`thread_id` error text, the cheat sheet
- **Web-checked on 2026-11-15:** GitHub push protection defaults; the `gpt-4o-mini` API retirement date (14 Jan 2027) comes from third-party trackers, because OpenAI's deprecations page couldn't be reached from here
- **Class transcripts** (11 and 12 Jul, teaching part only): the providers, `tool_call_id`, max turns, caching TTLs, the food analogy, the import error, "why is it slow", the career advice and the class questions. The pure-Python agent build and the doubt sessions were left out by your choice
- The diagrams, tables and "In production" boxes were added in the 2026 book review; the framework landscape comes from the web sources below
- **Reorganised 2026-12-21**, so later chapters are not previewed here: old 1.7 (the Gatsby agent and `find_lines`) and 1.8 (caching tool results) moved to [Chapter 5](05-tools.md), 5.4, with their tests, interview questions and practice items. 1.3 was cut to a pointer; its food analogy, rule of thumb and production box moved to [Chapter 2](02-langchain-family-and-harness-engineering.md), 2.1. The 1.6 boxes (covered in Ch 6 and 7) and the streaming example (Ch 3.6, 6.8) were cut to pointers. Old 1.9 to 1.11 are now 1.7 to 1.9. Interview Q5 was removed as a duplicate of Ch 2 Q1. The 1.7 single-call snippet now uses only `get_weather`, since `get_fx_rate` moved

## Sources and further reading

- Live-Class-2026, `classes_summary/06 - 12 Jul - Introduction to LangChain.md`
- Live-Class-2026, `classes_transcription_summary/06 - 12 Jul - Introduction to LangChain.md`
- Live-Class-2026, code folder `Weekend 03 - 11-12 Jul/06 - 12 Jul - Introduction to LangChain/` (re-read in full 2026-11-15), including the `Agentic-Python.pdf` whiteboard (the push-protection screenshot in `images/`)
- Class recording transcripts, 11 Jul 2026 (Class 05) and 12 Jul 2026 (Class 06), uploaded by you; teaching part only
- LangChain docs, [Quickstart](https://docs.langchain.com/oss/python/langchain/quickstart): read in full from its source in the `langchain-ai/docs` GitHub repo on 2026-11-15 (the first agent in 1.5; its Gatsby example is now in [Chapter 5](05-tools.md), 5.4)
- GitHub: [Push protection](https://docs.github.com/en/code-security/concepts/secret-security/push-protection), [push protection on by default for public repositories (2024)](https://github.blog/news-insights/product-news/keeping-secrets-out-of-public-repositories/)
- `gpt-4o-mini` retirement: [GPT-4o and GPT-4.1 leave OpenAI's API on January 14, 2027 (DEV Community)](https://dev.to/gabrielanhaia/gpt-4o-and-gpt-41-leave-openais-api-on-january-14-2027-you-have-92-days-2n9b), [OpenAI API deprecations 2026–2027 (DEV Community)](https://dev.to/max_bob/openai-api-deprecations-2026-2027-every-shutdown-date-and-recommended-replacement-gpt-4o-2ffm). Confirm on [OpenAI's deprecations page](https://developers.openai.com/api/docs/deprecations)
- Framework landscape: [Choosing an agent framework in late 2026 (Developers Digest)](https://www.developersdigest.tech/blog/choosing-an-agent-framework-late-2026), [Python AI agent frameworks: the 2026 comparison (Uvik)](https://uvik.net/python-ai-agent-frameworks/)
- Section 1.8, the "In production" box and the senior interview questions are added by Claude and are not from the course sources. So are: the key-leak steps in 1.4, the measured framework time in 1.5, the workflow-or-agent rule in 1.7, and interview questions 6, 7 and 9 to 11

Previous: [LLM, Chapter 6](../llm/02-the-agentic-loop-in-pure-python.md) · Next: [Chapter 2, LangChain family and harness engineering](02-langchain-family-and-harness-engineering.md)
