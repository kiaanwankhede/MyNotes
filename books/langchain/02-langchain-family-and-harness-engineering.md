# Chapter 2: LangChain family and harness engineering

*Four products, one stack: know which layer to reach for, and get any provider running.*

## 2.1 Four products, four jobs

```mermaid
flowchart TB
    subgraph DA["Deep Agents: planning · files · subagents"]
        MDA["Managed Deep Agents<br/>hosted on LangSmith"]
        SDK["Deep Agents SDK<br/>you host it"]
    end
    DA --> LC["LangChain<br/>create_agent + middleware"]
    LC --> LG["LangGraph<br/>graph runtime · checkpoints · interrupts"]
    LG --> M[("Model providers<br/>OpenAI · Anthropic · Google · local")]
    LS["LangSmith<br/>traces · evals · Engine"] -.observes.-> DA
    LS -.observes.-> LC
    LS -.observes.-> LG
```

They are **not competitors**. You use as many as the project needs.

| Layer | What it is | Pick it when |
|---|---|---|
| **Deep Agents** | Batteries-included harness on top of `create_agent`: a virtual file system, context compression and subagents ready-made (planning is opt-in since 0.7) | Long research or coding tasks |
| **LangChain** | `create_agent`: a minimal, highly configurable harness built **on top of** LangGraph. Start from the primitives (model, tools, prompt, middleware) and add only what you need | Most tool-calling agents. **This book is built around it** |
| **LangGraph** | Low-level orchestration: branching, loops, persistence, durable execution. Most agent builders don't touch it at first, because LangChain hides it until needed | You must mix fixed (deterministic) steps with agentic ones, or need durable long runs |
| **LangSmith** | Tracing, debugging and evaluation platform, **not** something you build with. Supports OpenTelemetry, so it can watch almost anything | Always, once you go past a demo. Works with agents from any of the three |

Why LangChain sits on LangGraph: to get durable execution, human-in-the-loop and persistence for free.

**Common mix-up:** LangFuse is **not** part of the LangChain family. It only shares "Lang" in the name. It is an independent open-source observability platform.

- **The class's food analogy:**
  - Deep Agents = ordering on Swiggy: ready fast, but you can't change how it is cooked
  - LangChain = cooking at home: you choose the spice and the ingredients
  - LangGraph = the raw vegetables: you control every step
- **The docs' rule of thumb:** "Use deep agents when you want maximum capability with minimal setup; choose LangChain agents when you need fine-grained control." [Chapter 5](05-tools.md), 5.14 shows the difference on one task (the Gatsby agent)

> [!IMPORTANT]
> **🏭 In production**
> - Since v1.0 (October 2025), `create_agent` runs **on the LangGraph runtime**. Start with `create_agent`, and drop to a LangGraph `StateGraph` only when you need custom branching or durable multi-step control. Most production teams use both.
> - LangChain's v1 announcement names Uber, JPMorgan, BlackRock, Cisco, LinkedIn and Klarna as production users.
> - *Added by Claude; sources at the end of the chapter.*

### What `create_agent` gives you: the four core benefits

| Benefit | What it means for you | Where in this book |
|---|---|---|
| **Standard model interface** | One interface for chat models, embeddings and more, across providers. Switch models with minimal code change | [Ch 3](03-models-messages-and-parameters.md), 2.6 |
| **Highly configurable harness** | Start with `create_agent`, add capabilities through middleware: guardrails, retries, routing, custom tool policies | [Ch 7](07-middleware.md)–[10](10-shell-tools-and-custom-middleware.md) |
| **Built on LangGraph** | Durable execution, human-in-the-loop, persistence | [Ch 6](06-agents-and-memory.md), [Ch 11](11-runtime-and-human-in-the-loop.md) |
| **Debug with LangSmith** | Traces, tool calls, state transitions, latency; evaluate quality | 2.2, [Ch 15](15-testing-agents-and-tracing.md) |

### Deep Agents: two ways to run it

- The same open-source harness comes **self-hosted** (the Deep Agents SDK, `create_deep_agent`) or **managed** (LangSmith runs it; public beta)
- The comparison, the `mda` CLI and the beta caveats: [Deep Agents book](../deep-agents/README.md), "Two ways to run it"

### Inside LangChain: beyond agents

- LangChain also ships the building blocks for RAG: document loaders, text splitters, embedding models, vector stores and retrievers (*source: LangChain docs, `component-architecture.mdx`*)
- **RAG** = a retriever, then a chat model with the found context: [Deep Agents, Chapter 1](../deep-agents/01-retrieval-and-rag.md), and the RAG book to come
- **Agent** = a loop of model and tools (this book). **Multi-agent** = a supervisor plus specialists ([Ch 13](13-multi-agent-systems-and-subagents.md))

## 2.2 Why LangSmith exists

- An ordinary script: when it fails, you read the stack trace and the code
- An agent decides at run time, so the code shows what it **could** do, not what it **did**
- LangSmith records a **trace**: every model call, tool call and decision, timestamped
- It also shows latency and token cost per step
- `print` shows only what you thought to check. A trace shows everything (diary vs flight recorder)
- Turn it on with `LANGSMITH_TRACING=true` and a `LANGSMITH_API_KEY`. Set-up, what a trace contains, plans and limits, and **LangSmith Engine** (it reads your traces and recommends fixes, each with a diagnosis): [Chapter 15](15-testing-agents-and-tracing.md), 15.5 and 15.6

> [!IMPORTANT]
> **🏭 In production**
> - Tracing is not optional once real users arrive: without it you cannot answer "why did the agent do that?"
> - LangSmith is one option; many teams send traces to an OpenTelemetry-based tool they already run. Pick one before launch, not after the first incident
> - Log the trace id next to every user-facing answer so support can jump straight to the run
> - *Added by Claude.*

## 2.3 Harness engineering

- **Agent = Model + Harness** ([Chapter 1](01-introduction-to-langchain.md), 1.2): an agent is a model calling tools in a loop until a task is complete; the harness is everything around that loop
- Memory aid: **model = engine, harness = everything else, agent = the car you can drive**
- `create_agent(model=..., tools=..., system_prompt=...)` configures the harness **around** a model. It never builds a model

**Harness engineering** = how well you wrap a raw model. Parts to design:

- the model
- tools
- system prompt
- memory
- context (earlier messages, documents)
- sub-agents
- guardrails and checkpoints

`create_agent` exposes: model, tools, system prompt, middleware, structured output, invocation and streaming output.

- Middleware is where the harness grows: guardrails, retries, routing between models, custom tool policies ([Ch 7](07-middleware.md))

**The brain sets the ceiling.** A weak model in a good harness is still a weak agent. Choose the model deliberately.

## 2.4 Why start with LangChain, and in what order

- Order: **LangChain → LangGraph → Deep Agents**
- Deep Agents is easy once the other two are solid
- LangChain is taught deeply because later frameworks (LangGraph, ADK, AutoGen, Amazon's agent SDK) get compared against it
- Learn one framework well and the next one is faster, like a second programming language

### What LangChain believes

- *Source: LangChain docs, `philosophy.mdx`. Narrative, so nothing here was run.*
- **Beliefs:**
  - LLMs are powerful, and better with outside data
  - Apps will become more agentic
  - It is still early
  - A prototype is easy, but a **reliable** production agent is hard
- **Two focuses:**
  - Let you use the best models: one standard input and output format across providers, so you avoid lock-in
  - Let models **orchestrate** flows that use data and computation, through tools

## 2.5 A real timeline

- **Oct 2022:** LangChain launches with LLM abstractions and "Chains" (fixed sequences of steps)
- **Dec 2022:** first general-purpose agents, based on the ReAct paper. The model writes JSON and LangChain parses it into a tool call
- **Jan 2023:** chat-completion APIs take a **list of messages**; LangChain moves to message lists. LangChain also gets a JavaScript version
- **Feb 2023:** LangChain Inc. is formed
- **Mar 2023:** function calling in model APIs becomes the preferred way to call tools, instead of parsing JSON
- **Jun 2023:** LangSmith released (closed source) for observability and evals
- **Jan 2024:** LangChain 0.1.0, the first non-0.0.x release, with a focus on stability
- **Feb 2024:** LangGraph released: streaming, durable execution, short-term memory, human-in-the-loop
- **Jun 2024:** over 700 integrations; they move to standalone packages or `langchain-community`
- **Oct 2024:** LangGraph becomes the preferred way to build past a single call. Most old chains and agents deprecated
- **Apr 2025:** multimodal model APIs; the message format changes to carry files, images and video
- **Oct 20, 2025:** LangChain v1.0, one unified agent abstraction on LangGraph, **and** a standard message content format for reasoning blocks, citations and server-side tool calls ([Ch 3](03-models-messages-and-parameters.md), standard content blocks). Old code needs the separate `langchain-classic` package
- **Mar 15, 2026:** Deep Agents released
- **Aug 2026:** Managed Deep Agents in public beta on LangSmith

(The Dec 2022 date is from the class summary. The transcript is vaguer, "late 2022 or 2023". The Mar 2026 date is the class figure. *Web check, 2026-11-15:* news reports of the launch are dated 17–18 Mar 2026. The Python package was still 0.6.x in July 2026 (the class project pins `deepagents>=0.6.12`), so "released" here means launched, not version 1.0.)

Key ideas:

- **Chain** = fixed workflow, for example a RAG chain: retrieve documents, then generate an answer
- **2022 to 2024:** building an agent meant hand-parsing JSON into tool calls (`AgentExecutor`, `initialize_agent`). It did not scale, so LangGraph was built
- **ReAct** (Reason + Act): agents that reason and act. Still the shape of most real apps
- **Low level = more control.** Closer to the machine, less abstraction. That is why LangGraph gives more control than LangChain

### Spotting an outdated tutorial

Pre-v1 code imports things that v1 no longer has:

```python
from langchain.agents import AgentExecutor
```

```output
ImportError: cannot import name 'AgentExecutor' from 'langchain.agents' (.../site-packages/langchain/agents/__init__.py)
```

- This is not your set-up. The code now deliberately lives in `langchain-classic`
- Classic code still runs but is legacy and unmaintained. To keep it running while you migrate: `uv add langchain-classic` and import from `langchain_classic`

✅ *Output: run on `langchain` 1.5.0 and 1.7.1 (same output).*

**Old code → v1, side by side** (*added by Claude*). AI assistants and tutorials still produce pre-v1 code. Translate it like this:

| You see (Classic) | Write instead (v1) |
|---|---|
| `initialize_agent(...)`, `AgentExecutor(agent, tools)` | `create_agent(model, tools, system_prompt=...)` |
| `LLMChain(llm, prompt)` | `prompt \| model` (or call the model directly) |
| `ConversationBufferMemory`, `memory=` | `checkpointer=InMemorySaver()` + `thread_id` |
| `ConversationSummaryMemory` | `SummarizationMiddleware` ([Ch 7](07-middleware.md)) |
| `output_parser=` / `PydanticOutputParser` | `with_structured_output(Model)` or `response_format=` ([Ch 4](04-structured-output.md)) |
| `from langchain.llms import OpenAI` | `init_chat_model("openai:...")` or `from langchain_openai import ChatOpenAI` |
| `from langgraph.prebuilt import create_react_agent` | `from langchain.agents import create_agent` |
| callbacks for logging/limits | middleware ([Ch 7](07-middleware.md)–[10](10-shell-tools-and-custom-middleware.md)) |

## 2.6 Set up and check your environment

**Where to run code**

- **Google Colab:** free, no local set-up, works on weak laptops. Best for learning line by line
- **VS Code:** real projects with several files and a front end
- Colab resets packages every session. Install once per session

**Project set-up:** as in [Chapter 1](01-introduction-to-langchain.md), 1.4. In Colab:

```python
!pip install -q langchain langchain-openai python-dotenv
```

**Loading keys**

```python
import os
from dotenv import load_dotenv
load_dotenv()
key = os.environ.get("OPENAI_API_KEY")
print(key[:5] if key else "missing")      # first five characters only, never the whole key
```

```output
sk-pr
```

- That is a `.env` holding a dummy `OPENAI_API_KEY=sk-proj-...`. With no key set, the same code prints `missing`
- Prefer `.env` + `load_dotenv()` over typing the key into code
- Colab: use the built-in **Secrets** manager (key icon), not a key in a cell
- **Exact names matter.** LangChain looks for each provider's standard variable (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, ...). Rename it or switch provider without its variable and you get an authentication error

**Pick your provider**

- Each provider is its own package. `langchain[openai]` is an **extra** that installs `langchain-openai` for you; the two are the same thing
- The model string is `provider:model-name`. Only the install line and this string change between providers

| Provider | Install | Model string (docs example) |
|---|---|---|
| OpenAI | `pip install -qU langchain "langchain[openai]"` | `openai:gpt-6.1-sol` |
| Anthropic | `pip install -qU langchain "langchain[anthropic]"` | `claude-sonnet-4-6` (prefix inferred) |
| Google Gemini | `pip install -qU langchain "langchain[google-genai]"` | `google_genai:gemini-2.5-flash-lite` |
| AWS Bedrock | `pip install -qU langchain langchain-aws` | `bedrock_converse:us.anthropic.claude-sonnet-4-6` |
| OpenRouter | `pip install -qU langchain langchain-openrouter` | `openrouter:anthropic/claude-sonnet-4-6` |
| Fireworks | `pip install -qU langchain langchain-fireworks` | `fireworks:accounts/fireworks/models/qwen3p5-397b-a17b` |
| Baseten | `pip install -qU langchain langchain-baseten` | `baseten:zai-org/GLM-5.2` |
| Ollama (local) | `pip install -qU langchain langchain-ollama` | `ollama:devstral-2` |
| Hugging Face | `pip install -qU langchain "langchain[huggingface]"` | `huggingface:microsoft/Phi-3-mini-4k-instruct` |

- **Bedrock:** the `us.` prefix routes within the US; use `global.anthropic.claude-sonnet-4-6` for worldwide routing
- **Azure OpenAI** needs your deployment name, so build the model with `init_chat_model` and pass the object:

```python
import os
from langchain.agents import create_agent
from langchain.chat_models import init_chat_model

model = init_chat_model(
    "azure_openai:gpt-6.1-sol",
    azure_deployment=os.environ["AZURE_OPENAI_DEPLOYMENT_NAME"],
)
print(type(model).__name__, model.deployment_name)
agent = create_agent(model=model, tools=[], system_prompt="You are a helpful assistant")
```

```output
AzureChatOpenAI my-gpt-deployment
```

- The deployment name reached the model. The key, endpoint and API version come from `AZURE_OPENAI_API_KEY`, `AZURE_OPENAI_ENDPOINT` and `OPENAI_API_VERSION`: with only the deployment name set, building the model failed with `Missing credentials`

> [!WARNING]
> **Always write the provider prefix.** A bare name is guessed from how it starts: `gpt-` → OpenAI, `claude` → Anthropic. A bare `gemini-...` is guessed as **Vertex AI**, not the Gemini API, with a deprecation warning. If you use an AI Studio key, write `google_genai:` or you get an authentication error.

What a bare name turns into, run as `bare.py` with the OpenAI and Anthropic keys set:

```python
from langchain.chat_models import init_chat_model

for name in ["gpt-5.4-mini", "claude-sonnet-4-6", "gemini-2.5-flash"]:
    try:
        print(f"{name:18} -> {type(init_chat_model(name)).__name__}")
    except ImportError as e:
        print(f"{name:18} -> ImportError: {e}")
```

```output
gpt-5.4-mini       -> ChatOpenAI
claude-sonnet-4-6  -> ChatAnthropic
.../bare.py:5: DeprecationWarning: Inferred `model_provider='google_vertexai'` from 'gemini-2.5-flash'. This default will change to 'google_genai' in the next major release.To keep current behavior, pass `model_provider='google_vertexai'` (or use the prefix form, e.g. 'google_vertexai:gemini-2.5-flash'); for AI Studio / Gemini API, use 'google_genai' instead.
  print(f"{name:18} -> {type(init_chat_model(name)).__name__}")
gemini-2.5-flash   -> ImportError: Initializing ChatVertexAI requires the langchain-google-vertexai package. Please install it with `pip install langchain-google-vertexai`
```

- `gpt-` and `claude` were guessed right. The bare `gemini-...` went to **Vertex AI**, with a warning, and failed because that package isn't installed
- Building a model makes no call, but it does check the key: with no `OPENAI_API_KEY`, the first line fails with `Missing credentials`

**Sanity check:** run the first agent from [Chapter 1](01-introduction-to-langchain.md), 1.5, changing only the model string to your provider's row. If it prints an answer, the environment is right.

- Model names change often. The class used `openai:gpt-5.5`; the docs now show `openai:gpt-6.1-sol`. Use whatever your provider currently lists

✅ *Output: run on `langchain` 1.5.0 and 1.7.1 (same output) with dummy keys and no network call: the Azure model, the bare-name guessing and the key check.*

**If it fails**

- Retired model name: check docs.langchain.com for the current catalogue, change only that string
- Authentication error, usual causes:
  - `.env` is not in the folder you run from
  - `.env` was created after the session started, so **restart the kernel or runtime**
  - Wrong Python kernel in VS Code: pick the project's own `.venv` interpreter
  - Wrong provider guessed from a bare model name: add the prefix

## 2.7 Local, hosted and closed models

- Open vs closed and free vs paid are questions about the model, not about LangChain: [LLM, 4.6](../llm/03-inside-the-model.md) (choosing a model)
- In LangChain the choice is one string:

```python
from langchain.chat_models import init_chat_model

local  = init_chat_model("ollama:llama3.2")               # open weights, your hardware, no API key
hosted = init_chat_model("openrouter:openrouter/free")    # free models someone else hosts, rate-limited
closed = init_chat_model("openai:gpt-5.4-mini")          # closed, paid per token
print(type(local).__name__, type(hosted).__name__, type(closed).__name__)
```

```output
ChatOllama ChatOpenRouter ChatOpenAI
```

- Three different classes, one interface: everything later in this book works with any of them
- Each needs its package (`langchain-ollama`, `langchain-openrouter`, `langchain-openai`). Building them makes no call, but OpenRouter and OpenAI check that their key is set (`OPENROUTER_API_KEY must be set`, `Missing credentials`)

✅ *Output: run on `langchain` 1.5.0 and 1.7.1 (same output) with dummy keys; no model was called.*

## 2.8 FAQs

- **LangChain is built on LangGraph. Why not learn LangGraph directly?**
  - `create_agent` hides LangGraph's complexity until you need it
  - You do not learn assembly before Python. Drop a layer only when the higher one cannot do the job
- **Is LangSmith just logging or `print`?** No. See 2.2
- **Is all this too much just to ask an LLM a question?**
  - One question: call the model directly
  - It pays off with several tool calls, memory across a conversation, or anything you will want to debug
- **Does LangChain cost anything?** No. You only pay your model provider
- **Is it used in production?** Yes
- **Official support if something breaks?** No, as with Python. Open a GitHub issue for a real bug. Support exists only with a company contract
- **Can we use several models and compare outputs?** Yes, common workflow
- **Anthropic or OpenAI? Paid or free?** Depends on use case, budget and needs
- **Does the chat model manage chat history?** No. That is still your job
- **LangSmith needed for the course?** No. The free tier is plenty
- **Is Deep Agents just LangGraph or LangChain with extra steps?** Neither. It is built on `create_agent`, one layer out, with a virtual file system and sub-agents ready-made, and planning if you add it
- **Do I need Managed Deep Agents to use Deep Agents?** No. The SDK is the same harness and you host it yourself; managed only takes the hosting off your hands

Asked in the teaching part of classes 07–08 (18–19 Jul):

- **Is Claude's web app an AI or an agent?** An agent: a model plus memory, tools such as web search, and a system prompt you can't change (class 08)
- **Is Deep Agents related to MCP?** No. Deep Agents is a harness for building agents; MCP is a protocol for connecting tools and data to them. *Added by Claude:* the two meet when an agent loads MCP tools ([Chapter 12](12-mcp-in-langchain.md))
- **A model is a 404 GB download. Disk or RAM?** Both: disk to store it, and about as much RAM or GPU memory to run it ([LLM, 4.6](../llm/03-inside-the-model.md))
- **What is a "base model"?** In class: any bare model before you add a harness. *Added by Claude:* in machine learning "base model" usually means a pretrained model **before** instruction tuning. Say "the bare model" in an interview to avoid the mix-up
- **Do we need a Claude Pro subscription for this course?** No

## 2.9 Self-check

1. Quick agent with lots of customisation? **`create_agent`** (or Deep Agents for batteries included)
2. Agent misbehaved in production, what happened on that run? **LangSmith**
3. An agent is a model calling ___ in a ___ until a task is complete. **Tools, loop**
4. `create_agent(model="gemini-2.5-flash", ...)` fails to authenticate with an AI Studio key. Why? The bare name was guessed as **Vertex AI**. Write `google_genai:gemini-2.5-flash`

## 2.10 Interview corner

**What interviewers listen for:** you know the products are **layers**, you can say when to step down from `create_agent` to LangGraph, and you treat observability as part of the build, not an afterthought.

### 🟢 Basic

<details class="qa"><summary>1. LangChain vs LangGraph vs Deep Agents vs LangSmith?</summary>

- LangGraph: low-level orchestration and durable execution
- LangChain: configurable harness on LangGraph
- Deep Agents: batteries-included layer on `create_agent`
- LangSmith: observability and evaluation
- *Stronger answer:* you combine them. Pick the highest layer that still gives the control you need

</details>

<details class="qa"><summary>2. What is "harness engineering"?</summary>

- Designing everything around the model: prompt, tools, memory, context, middleware, guardrails
- *Stronger answer:* the model sets the ceiling, the harness decides how close you get to it

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. Why trace an agent instead of printing?</summary>

- Agents decide at run time, so code does not show what happened
- A trace records every model and tool call with latency and cost
- *Stronger answer:* traces also feed evaluation and regression tests

</details>

<details class="qa"><summary>4. How do you recognise an outdated LangChain tutorial?</summary>

- Imports like `AgentExecutor` or `initialize_agent` from `langchain` fail on v1.0+ because they moved to `langchain-classic`
- *Stronger answer:* check the date and the package version before copying code

</details>

### 🔴 Senior

<details class="qa"><summary>5. When would you move from <code>create_agent</code> to a LangGraph <code>StateGraph</code>?</summary>

- When the flow needs explicit branches, loops or parallel steps you must control, or durable long-running steps
- *Stronger answer:* keep `create_agent` for the tool loop and embed it as a node inside a `StateGraph`; you do not rewrite, you wrap

</details>

> [!TIP]
> **🧩 Design question to practise:** *"Your bank wants an internal assistant that answers policy questions and drafts emails. Pick the LangChain layers and say why."* Cover the harness, memory, approval for sending, tracing, managed vs self-hosted, and what you would not use yet.

## 2.11 Added by Claude, not from the sources

Not in the course material. Established practice, but check current docs.

- **Traces can contain sensitive data.** Prompts, tool arguments and outputs may include personal or confidential information. Decide what you send to a hosted tracing service, mask fields where you can, and check the retention and data-location terms
- **Pin versions.** This ecosystem moved fast (v1.0 in late 2025). Commit `uv.lock`, and pin a major range such as `langchain>=1,<2`, so a fresh install does not break your project
- **Keep tracing projects separate.** Use a different tracing project (or key) for experiments, staging and production so noise does not bury real runs
- **The Gemini default is changing.** In `langchain` 1.5.0 and 1.7.1 a bare `gemini-...` name maps to Vertex AI, and the warning says the next major release switches it to `google_genai`. Code without a prefix will change behaviour on upgrade, so always write the prefix

## Cheat sheet

| Need | Use |
|---|---|
| A tool-calling agent fast | LangChain `create_agent` |
| Custom branching, durable steps | LangGraph `StateGraph` |
| Long research or coding tasks with planning and files | Deep Agents (SDK: `create_deep_agent`) |
| See and evaluate what happened | LangSmith (or an OpenTelemetry tool): `LANGSMITH_TRACING=true` |
| Switch provider | `uv add langchain-<provider>`, then change the `provider:model` string |
| Azure OpenAI | `init_chat_model("azure_openai:...", azure_deployment=...)` |
| Old `AgentExecutor` code | `langchain-classic`, then migrate |
| Run a model on your own machine | `uv add langchain-ollama`, then `init_chat_model("ollama:llama3.2")` |
| Free models, no card | `init_chat_model("openrouter:openrouter/free")` (rate-limited; check the data policy) |

## Recap

- LangGraph = foundation, LangChain = harness on it, Deep Agents = on top of that, LangSmith = observability
- Agent = model + harness: a model calling tools in a loop, and everything around that loop
- The model sets the ceiling
- Trace with `LANGSMITH_TRACING=true` ([Ch 15](15-testing-agents-and-tracing.md))
- Outdated tutorial? Look for `AgentExecutor`
- Any provider = one install line + one `provider:model` string. Always write the prefix
- Sanity check = the 1.5 agent with your provider's model string. Restart the kernel after creating `.env`
- Local, hosted or closed model: one `provider:model` string, same interface

## Practice

1. Set up a fresh project and run the sanity check in both Colab and VS Code
2. Run the sanity check with a second provider from the table in 2.6, changing only the install and the model string
3. Turn on `LANGSMITH_TRACING=true` and read one trace from start to finish
4. Learn the timeline well enough to spot an outdated tutorial
5. Answer the four self-check questions without looking back

## How this chapter was checked

- **2026-12-22:** planning is no longer a default part of Deep Agents (opt-in since 0.7, [Deep Agents, Chapter 2](../deep-agents/02-deep-agents-middleware.md), 2.1); corrected in the 2.1 table and the class questions
- **Reorganised 2026-12-21** (one home per topic): the 2.1 bullets folded into the table; Managed Deep Agents vs SDK (with interview Q5) moved to the [Deep Agents book](../deep-agents/README.md); the component map cut to RAG pointers; the LangSmith env block, plans and LangSmith Engine (with interview Q8) moved to [Chapter 15](15-testing-agents-and-tracing.md), 15.5; 2.3 renamed "Harness engineering", its definition left to Ch 1.2; the Classic → v1 table moved from 2.11 into 2.5; the 2.6 project set-up and sanity-check agent replaced by pointers to Ch 1.4 and 1.5 (the RAG installs went); open vs closed, free vs open and the DeepSeek sizes (with interview Q6 and Q9) moved to [LLM, 4.6](../llm/03-inside-the-model.md); the FAQ bullet and two self-check questions that repeated other sections were removed. Interview questions are now 1 to 5
- **Output blocks (2026-12-21):** run on `langchain` 1.5.0 and 1.7.1 (`langchain-openai` 1.8.11, `langchain-anthropic` 1.9.2, `langchain-ollama`, `langchain-openrouter`), identical output, with dummy keys and no network calls. Also found: building an OpenAI or OpenRouter model checks the key at once, and Azure fails with only the deployment name set. The old 2.5 import was wrong (`from langchain import AgentExecutor`); the pre-v1 path was `from langchain.agents import AgentExecutor`
- **2026-12-21:** the class's food analogy (class 06 transcript, 12 Jul), the docs' rule of thumb and the production box moved here from Chapter 1, 1.3, unchanged
- Imports and the `create_agent` signature checked on `langchain` 1.4.7; re-checked on `langchain` 1.5.0 (`langgraph` 1.2.22, `langchain-core` 1.8.0) in this update
- **Provider table:** confirmed every prefix (`openai`, `anthropic`, `google_genai`, `bedrock_converse`, `openrouter`, `fireworks`, `baseten`, `ollama`, `huggingface`, `azure_openai`) is in `langchain` 1.5.0's provider list, and that the `langchain[...]` extras install the matching `langchain-<provider>` packages
- **Provider guessing:** ran the guessing function: `claude-sonnet-4-6` → `anthropic`; `gemini-2.5-flash` → `google_vertexai` with a `DeprecationWarning`
- **Azure snippet:** checked that `azure_openai` is a supported prefix and that `init_chat_model` passes extra keyword arguments such as `azure_deployment` on to the provider class; not run (needs `langchain-openai` and an Azure deployment)
- **Not run:** any live model call
- Dates and the class model name are class figures; the timeline's 2023–2025 items come from the docs' philosophy page
- **Class transcripts (18–19 Jul, teaching part), added 2026-11-15:** the fine-tuning claim, free vs open and the DeepSeek-R1 size (now in LLM 4.6) and the new FAQ answers. *Ran on `langchain` 1.5.0:* the three `init_chat_model` lines in 2.7 built `ChatOllama`, `ChatOpenRouter` and `ChatOpenAI` (with `langchain-ollama` and `langchain-openrouter` installed; no calls made). *Web-checked:* the Deep Agents launch reports (17–18 Mar 2026), hosted fine-tuning on Vertex AI and OpenAI's wind-down, the 404 GB DeepSeek-R1 download and its distilled smaller tags
- The 2026 review added the diagrams, 🏭 In production boxes, graded interview layout, extra senior and design questions and the cheat sheet. These are Added by Claude: standard engineering practice
- **Cheat sheet:** it is a table, so there was nothing to run

## Sources and further reading

- Production users and v1 runtime (2.1, moved from Chapter 1): [What is LangChain? A 2026 production engineer's guide (Future AGI)](https://futureagi.com/blog/what-is-langchain/), [LangChain vs LangGraph (Uvik)](https://uvik.net/blog/langchain-vs-langgraph/)
- Live-Class-2026, `classes_summary/07 - 18 Jul - LangChain Family & Harness Engineering.md`
- Live-Class-2026, `classes_transcription_summary/07 - 18 Jul - LangChain Family & Harness Engineering.md`
- Live-Class-2026, notebooks `01_landscape_student_notes.ipynb`, `Revision_Parts_1-4.ipynb` and the `langchain-course` folder (`Common FAQs`, `commands.txt`, `setup_check.ipynb`) in `Weekend 04 - 18-19 Jul/07-08 - .../`
- LangChain docs: [LangChain overview](https://docs.langchain.com/oss/python/langchain/overview) (read 2026-11-15), `philosophy.mdx`, `component-architecture.mdx`
- Class recording transcripts, 18 Jul 2026 (Class 07) and 19 Jul 2026 (Class 08), uploaded by you; teaching part only
- Web check, 2026-11-15: [Deep Agents launch report (Mar 2026)](https://ascii.co.uk/news/article/news-20260317-3e7156d1/langchain-releases-deep-agents-open-source-llm-agent-framewo)
- Section 2.11, the Classic → v1 table and the 🏭 boxes are added by Claude and are not from these sources. So is the "base model" note

Previous: [Chapter 1](01-introduction-to-langchain.md) · Next: [Chapter 3, Models, messages and parameters](03-models-messages-and-parameters.md)
