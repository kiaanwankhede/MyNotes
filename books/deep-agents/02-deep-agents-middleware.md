# Chapter 2: Deep Agents middleware: files, subagents and rubrics

*Take only the parts of the Deep Agents harness you need, and add them to a plain `create_agent`.*

> [!NOTE]
> **📍 At a glance**
> - **You will learn:** what `create_deep_agent` includes, and how to use its pieces one by one: files, memory, skills, subagents and rubric grading
> - **You will build:** an agent that keeps a user's preferences in a file, one that hands work to a subagent, and one that revises its answer until a grader accepts it
> - **Level:** 🟡 intermediate · **Time:** about 40 minutes
> - **Builds on:** middleware ([Langchain, Chapter 7](../langchain/07-middleware.md)), the store ([Chapter 6](../langchain/06-agents-and-memory.md), 6.5) and subagents ([Chapter 13](../langchain/13-multi-agent-systems-and-subagents.md))

**After this chapter you can:**

- choose between `create_deep_agent` and a smaller stack of your own
- give an agent files that last for one chat, or across chats for each user
- hand work to a subagent without filling the main agent's context
- make an agent check its own answer against a rubric, and know what happens when it gives up

## 2.1 The whole harness, or only the pieces you need

- `create_deep_agent(...)` gives you a ready-made stack. Each piece is also an ordinary middleware that works in `create_agent` (`uv add deepagents`)
- Build the stack by hand only when you want a **smaller** harness: fewer tools and a shorter prompt ([Langchain, Chapter 2](../langchain/02-langchain-family-and-harness-engineering.md), 2.1)

| Piece | In `create_deep_agent`? |
|---|---|
| `FilesystemMiddleware`: a virtual file system | always |
| `SubAgentMiddleware`: a `task` tool, with a default `general-purpose` subagent | always |
| Summarizing old history, prompt caching (Anthropic) | always |
| `SkillsMiddleware`, `MemoryMiddleware` | only if you pass `skills=[...]` or `memory=[...]` |
| `TodoListMiddleware`: a to-do list ([Langchain, Chapter 9](../langchain/09-guardrails-to-do-lists-and-tool-resilience.md), 9.10) | **not since 0.7**: add it to `middleware=[...]` |
| `RubricMiddleware`: grade and revise | no, add it yourself |

```mermaid
flowchart LR
    U([User message]) --> M[Main agent]
    M -->|write, read| F[(Virtual files)]
    F --> S1[State: this chat only]
    F --> S2["Store: /memories/, every chat"]
    M -->|task| SA[Subagent, own context]
    SA -->|only its final answer| M
    M --> D[Draft answer]
    D --> G{Rubric grader}
    G -->|needs revision| M
    G -->|satisfied| O([Answer])
```

## 2.2 All the pieces in one plain `create_agent`

A virtual file system, memory from an `AGENTS.md` file, skills from a folder, a to-do list and a subagent. `show_request` prints what the model gets:

```python
from deepagents.backends import StateBackend
from deepagents.backends.utils import create_file_data
from deepagents.middleware import FilesystemMiddleware, MemoryMiddleware, SkillsMiddleware
from deepagents.middleware.subagents import SubAgentMiddleware
from langchain.agents import create_agent
from langchain.agents.middleware import TodoListMiddleware, wrap_model_call
from langchain.tools import tool

@tool
def search(query: str) -> str:
    """Search the web."""
    return "Sales grew 40% in Q3."

@wrap_model_call
def show_request(request, handler):
    prompt = request.system_message.text
    print("tools:", [t.name for t in request.tools])
    print("memory file in the prompt:", "Answer in one sentence." in prompt)
    print("skill listed:", "How refunds work" in prompt, "| skill text:", "2 hours" in prompt)
    return handler(request)

backend = StateBackend()                       # files live in the agent's state
agent = create_agent(
    model="openai:gpt-5-mini",
    tools=[search],
    middleware=[
        FilesystemMiddleware(backend=backend),                       # ls, read_file, write_file, edit_file, glob, grep...
        MemoryMiddleware(backend=backend, sources=["/AGENTS.md"]),   # lasting instructions at startup
        SkillsMiddleware(backend=backend, sources=["/skills/"]),     # domain know-how, loaded on demand
        TodoListMiddleware(),                                        # planning
        SubAgentMiddleware(backend=backend, subagents=[{
            "name": "researcher",
            "description": "Searches and returns a structured summary.",
            "system_prompt": "Use the search tool to research the question and summarize key points.",
            "model": "openai:gpt-5-mini",                            # required here
            "tools": [search],
        }]),
        show_request,
    ],
)
files = {
    "/AGENTS.md": create_file_data("Answer in one sentence."),
    "/skills/refunds/SKILL.md": create_file_data(
        "---\nname: refunds\ndescription: How refunds work\n---\nFull refund up to 2 hours before the show."),
}
result = agent.invoke({"messages": [("user", "Hi")], "files": files})
```

```output
tools: ['ls', 'read_file', 'write_file', 'edit_file', 'delete', 'glob', 'grep', 'write_todos', 'task', 'search']
memory file in the prompt: True
skill listed: True | skill text: False
```

- The first seven tools come from the file system, `write_todos` from the to-do list, `task` from the subagents. `search` is your own
- The **memory** file is in the system prompt on every call. For a **skill** only the name and description are there; the model opens the file when it needs it
- Each subagent runs in its **own context**, so the main agent's window stays clean and work can run in parallel

> [!WARNING]
> **The docs' `./AGENTS.md` and `./skills/` load nothing with `StateBackend`, and no error tells you.**
> - Files in the agent's state have absolute paths, so write `/AGENTS.md` and `/skills/`, and pass the files in as above (checked: both forms)
> - To load them from your disk, use `FilesystemBackend(root_dir="...", virtual_mode=True)`. The agent then reads **and writes** real files in that folder (checked; `../` is refused)

> [!WARNING]
> **Two classes called `SummarizationMiddleware`.** `deepagents.middleware.SummarizationMiddleware` needs a `backend` and offloads old history into it. `langchain.agents.middleware.SummarizationMiddleware` ([Langchain, Chapter 7](../langchain/07-middleware.md), 7.5) does not. Check the import line before copying an example.

✅ *Output: run on `deepagents` 0.7.38 and 0.7.55 (identical output) against a local stand-in for the OpenAI API, which plays the model.*

## 2.3 `FilesystemMiddleware`: a file system for context and memory

- Tools for the agent's own scratch files: `ls`, `read_file`, `write_file`, `edit_file` (plus `delete`, `glob` and `grep` in this version)
- Why: long tool results (web search, RAG) fill the context. The agent can park them in a file and read back only what it needs
- `tools=[...]` is an **allowlist**. *Checked:* `tools=["read_file", "ls", "glob", "grep"]` exposed exactly those four
- **Short-term vs long-term:** files live in the graph state by default (this thread only). Route a path prefix to the store to keep it across threads:

```python
from dataclasses import dataclass
from deepagents.backends import CompositeBackend, StateBackend, StoreBackend
from deepagents.middleware import FilesystemMiddleware
from langchain.agents import create_agent
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.store.memory import InMemoryStore

@dataclass
class Context:
    user_id: str

agent = create_agent(
    model="openai:gpt-5-mini",
    store=InMemoryStore(),
    checkpointer=InMemorySaver(),
    context_schema=Context,
    middleware=[FilesystemMiddleware(
        backend=CompositeBackend(
            default=StateBackend(),                                       # this thread only
            routes={"/memories/": StoreBackend(                           # kept across threads...
                namespace=lambda rt: ("files", rt.context.user_id))},     # ...separately for each user
        ),
    )],
)
for thread, user, text in [("1", "priya", "Remember that I like aisle seats."),
                           ("2", "priya", "Which seats do I like?"),
                           ("3", "arjun", "Which seats do I like?")]:
    print(f"thread {thread}, {user}: {text}")
    result = agent.invoke({"messages": [("user", text)]}, {"configurable": {"thread_id": thread}}, context=Context(user))
    for m in result["messages"]:
        for call in getattr(m, "tool_calls", []):
            print("  call:  ", call["name"], call["args"]["file_path"])
        if m.type == "tool":
            print("  result:", m.text)
```

```output
thread 1, priya: Remember that I like aisle seats.
  call:   write_file /memories/prefs.md
  call:   write_file /scratch.md
  result: Updated file /memories/prefs.md
  result: Updated file /scratch.md
thread 2, priya: Which seats do I like?
  call:   read_file /memories/prefs.md
  call:   read_file /scratch.md
  result: @@ lines 1-1 of 1 @@
Likes aisle seats
  result: Error: File '/scratch.md' not found
thread 3, arjun: Which seats do I like?
  call:   read_file /memories/prefs.md
  call:   read_file /scratch.md
  result: Error: File '/prefs.md' not found
  result: Error: File '/scratch.md' not found
```

- Thread 2 could read `/memories/prefs.md`, written in thread 1. `/scratch.md` stayed behind in thread 1
- **Arjun got "not found" because the user's id is in the `namespace`.** With a fixed one, `("files",)`, Arjun could read Priya's file (checked)
- `StoreBackend()` without a `namespace` raises `TypeError`. The docs now pass `rt.server_info.user.identity`: that exists on LangGraph's Agent Server, but a local run raised `AttributeError` (checked). Your own context, as above, works in a local run

> [!CAUTION]
> **A memory file is input for later chats.**
> - Text saved from a web page or a pasted message comes back as trusted memory next time. Let the agent save only what the user said about themselves, and show users what is stored
> - Take `user_id` from your login code, never from the chat
> - *Added by Claude.*

✅ *Output: run on `deepagents` 0.7.38 and 0.7.55 (identical output) against a local stand-in for the OpenAI API, which plays the model (its tool calls are scripted; the files and the store are real).*

## 2.4 `SubAgentMiddleware`: a `task` tool that hands work to subagents

- Keeps the main agent's context clean while a subagent goes deep ([Langchain, Chapter 13](../langchain/13-multi-agent-systems-and-subagents.md))

```python
from deepagents.backends import StateBackend
from deepagents.middleware.subagents import SubAgentMiddleware
from langchain.agents import create_agent
from langchain.tools import tool

@tool
def get_weather(city: str) -> str:
    """Get the weather in a city."""
    print(f"  (inside the subagent) get_weather({city!r})")
    return f"{city}: 31 C, humidity 22%, wind 9 km/h, no rain"

weather_spec = {                                   # name, description, model and tools are required
    "name": "weather",
    "description": "This subagent can get weather in cities.",
    "system_prompt": "Use the get_weather tool to get the weather in a city.",
    "tools": [get_weather],
    "model": "openai:gpt-5-mini",
    "middleware": [],                              # optional, e.g. to add a shared state key
}
agent = create_agent("openai:gpt-5-mini", middleware=[SubAgentMiddleware(backend=StateBackend(), subagents=[weather_spec])])
result = agent.invoke({"messages": [("user", "What's the weather in Pune?")]})
for m in result["messages"]:
    print(f"{m.type}:", m.text or [(c["name"], c["args"]) for c in m.tool_calls])
```

```output
  (inside the subagent) get_weather('Pune')
human: What's the weather in Pune?
ai: [('task', {'description': 'Find the weather in Pune', 'subagent_type': 'weather'})]
tool: Pune: 31 C and dry.
ai: It is 31 C and dry in Pune.
```

- The main agent wrote one task and got one answer. The subagent's own tool call, with the humidity and the wind, never entered the main chat
- **In a plain `create_agent`, a spec must name its `model` and `tools`.** Without `model`: `ValueError: SubAgent 'weather' must specify 'model'`. With `create_deep_agent` both default to the main agent's (checked)
- It exposes **only** the subagents you list. `create_deep_agent` also adds a default `general-purpose` one
  - *Checked:* asking for `general-purpose` here returned "We cannot invoke subagent general-purpose because it does not exist..."
- Any compiled LangGraph graph can be a subagent too (checked):

```python
from deepagents import CompiledSubAgent

weather_graph_spec = CompiledSubAgent(name="weather", description="This subagent can get weather in cities.",
                                      runnable=weather_graph)        # your own compiled graph
```

✅ *Output: run on `deepagents` 0.7.38 and 0.7.55 (identical output) against a local stand-in for the OpenAI API, which plays the model, both the main one and the subagent's.*

## 2.5 `RubricMiddleware`: grade, revise, repeat

- Needs `deepagents>=0.6.5`. You state what "done" looks like as a **rubric**. A grader model checks the answer; if a criterion fails, the agent revises, up to `max_iterations`
- It does nothing unless the input has a `rubric` key, so it is safe to leave in the stack

```python
from deepagents import RubricMiddleware
from langchain.agents import create_agent
from langgraph.checkpoint.memory import InMemorySaver

agent = create_agent("openai:gpt-5-mini", tools=[], checkpointer=InMemorySaver(),
                     middleware=[RubricMiddleware(model="openai:gpt-5-nano", max_iterations=3)])
config = {"configurable": {"thread_id": "sales"}}
result = agent.invoke({"messages": [("user", "Summarise sales")],
                       "rubric": "Cite a source for every statistic."}, config)
for m in result["messages"]:
    print(f"{m.type}: {m.text}")
print("status:", agent.get_state(config).values["_rubric_status"])
```

```output
human: Summarise sales
ai: Sales grew 40%.
human: A grader reviewed your work against the rubric and asked for revisions before we can finish.

Grader feedback: The 40% figure has no source.

Criteria that still need work:
- sources: Add a source for the 40% figure

Address every failing criterion without regressing any criterion that already passes, then respond when you believe the rubric is satisfied.
ai: Sales grew 40% (source: Q3 report).
status: satisfied
```

- The grader's feedback joins the chat as a **human** message your user never wrote. Its `name` is `rubric_grader` (checked), so your app can leave it out of what it shows
- **If it gives up, the answer is not changed.** The last draft goes out as it is, so check `_rubric_status` before you use it:

| `_rubric_status` | Meaning |
|---|---|
| `satisfied` | every criterion passed |
| `max_iterations_reached` | still failing after `max_iterations` |
| `failed` | the grader could not apply the rubric (malformed, or impossible to judge) |
| `grader_error` | the grader itself crashed (timeout, bad key, malformed reply) |
| `needs_revision` | a criterion failed and the agent is trying again (between rounds) |

- *Checked:* with a broken grader, the unsourced draft came back as a normal answer with status `grader_error`
- Every round is one draft and one grader call: a rubric that never passed made 4 model calls with `max_iterations=2` and 6 with 3, instead of 1 (checked)
- To follow it live, use the `on_evaluation` callback or the `rubric_evaluation_start` / `rubric_evaluation_end` stream events (docs)

✅ *Output: run on `deepagents` 0.7.38 and 0.7.55 (identical output) against a local stand-in for the OpenAI API, which plays the model and the grader (drafts and verdicts are scripted).*

## 2.6 Added by Claude, not from the sources

- **`deepagents` is still 0.x.** Defaults change between minor versions: the to-do list left the default stack in 0.7. Pin the version, and print the tool list (as in 2.2) in a test
- **Use a database-backed store in production.** `InMemoryStore` loses every `/memories/` file on restart
- **A rubric works best with criteria anyone could check** ("every number has a source"), not taste ("well written"). Test the grader on a few answers you have graded yourself

## 2.7 Interview corner

**What interviewers listen for:** you know what each piece of a harness costs, and what happens when it fails.

### 🟢 Basic

<details class="qa"><summary>1. Why give an agent a file system?</summary>

- Long tool results fill the context. The agent parks them in a file and reads back only what it needs
- *Stronger answer:* route one folder to a store and it also becomes long-term memory, separate for each user

</details>

### 🟡 Intermediate

<details class="qa"><summary>2. <code>create_deep_agent</code> or <code>create_agent</code> plus Deep Agents middleware?</summary>

- `create_deep_agent`: the stack pre-assembled (filesystem, summarization, subagents, prompt caching)
- Hand-built: pick only the pieces you need, for a smaller prompt and fewer tools
- *Stronger answer:* start hand-built for focused agents, since every extra tool and prompt section costs tokens and confuses tool choice; reach for the full stack for long, open-ended research or coding work

</details>

<details class="qa"><summary>3. What does the main agent see of a subagent's work?</summary>

- Only the final answer, as the result of the `task` tool. The subagent's tool calls and raw results stay in its own context
- *Stronger answer:* so the task description must carry everything the subagent needs, and the subagent's prompt must say what to report back

</details>

### 🔴 Senior

<details class="qa"><summary>4. Two customers can read each other's saved preferences. Where do you look first?</summary>

- At the store `namespace`: a fixed one, such as `("files",)`, gives all users the same folder (2.3)
- Then at where the user id comes from: it must come from the login, not from the chat
- *Stronger answer:* write a test with two users that expects "not found", and delete the notes already mixed up

</details>

<details class="qa"><summary>5. You added a rubric, but an answer without sources still reached a user. Why?</summary>

- The loop gives up quietly: after `max_iterations`, or when the grader crashes, the last draft is returned unchanged
- *Stronger answer:* check `_rubric_status`, send anything but `satisfied` to a fallback or a person, and alert on `grader_error`

</details>

> [!TIP]
> **🧩 Design question to practise:** *"A research assistant reads 50 long PDFs and writes a two-page report with sources."* Cover what goes into files, which work goes to subagents, what each one reports back, the rubric, and what you do when it is not satisfied.

## Cheat sheet

```python
from langchain.agents import create_agent
from deepagents.backends import CompositeBackend, StateBackend, StoreBackend
from deepagents.middleware import FilesystemMiddleware
from deepagents.middleware.subagents import SubAgentMiddleware
from deepagents import RubricMiddleware

backend = CompositeBackend(default=StateBackend(),                               # this chat
    routes={"/memories/": StoreBackend(namespace=lambda rt: ("files", rt.context.user_id))})   # every chat, per user
FilesystemMiddleware(backend=backend, tools=["read_file", "write_file", "ls"])   # allowlist
SubAgentMiddleware(backend=backend, subagents=[{"name": ..., "description": ..., "system_prompt": ..., "model": ..., "tools": [...]}])
RubricMiddleware(model="openai:gpt-5.4-mini", max_iterations=3)                  # invoke with "rubric": "..."
agent.get_state(config).values["_rubric_status"]                                 # anything but "satisfied" needs a plan
```

## Recap

- `create_deep_agent` = files + subagents + summarization + prompt caching. Skills and memory only if you pass them, a to-do list only if you add it (since 0.7)
- Files live in the state (one chat). Route `/memories/` to the store to keep them, with the user's id in the `namespace`
- With `StateBackend`, use absolute paths: `/AGENTS.md`, not `./AGENTS.md`
- A subagent returns only its final answer. In a plain `create_agent` its spec needs `model` and `tools`
- A rubric loop that gives up returns the last draft unchanged. Check `_rubric_status`

## Practice

1. Print the tools and the system prompt length of `create_deep_agent`, then of `create_agent` with only the pieces you need. How much smaller is yours?
2. Save a preference under `/memories/` as one user, and read it as another. Then take the user id out of the `namespace` and watch it leak
3. Give the main agent a tool that returns 5,000 words. Then move that tool to a subagent and compare the size of the main chat
4. Write a rubric with one criterion the agent can never meet. What does your app show the user?

## How this chapter was checked

- **2026-12-22:** the middleware sections moved here from [Langchain, Chapter 9](../langchain/09-guardrails-to-do-lists-and-tool-resilience.md) (old 9.9 and its interview question 11), rewritten with output, and extended with the table in 2.1
- **Run on** `deepagents` 0.7.38 with `langchain` 1.5.0, and `deepagents` 0.7.55 with `langchain` 1.7.1; `langgraph` 1.2.25 and 1.3.5. A local stand-in for the OpenAI API scripts the model's tool calls, drafts and grader verdicts. Files, the store, subagents and the grading loop are the real code. No real provider was called
- **Corrected while running them:**
  - our copy of the full stack had lost the subagent's `model` line, so it failed with a `ValueError`
  - it said `create_deep_agent` includes the whole stack; the to-do list is opt-in since 0.7
  - the docs' `./AGENTS.md` and `./skills/` find nothing with `StateBackend` (the docs' agents page still shows them, 2026-12-22)
  - the docs no longer write `StoreBackend()` without arguments; the warning about it is now about `server_info` in a local run
- **Earlier run (2026-11-15, `deepagents` 0.7.38, scripted models):** the `FilesystemMiddleware` allowlist; `CompositeBackend` with `StoreBackend(namespace=...)` across two threads; `SubAgentMiddleware` with a dict spec and with `CompiledSubAgent`; `RubricMiddleware` (`needs_revision`, then `satisfied`); with no `rubric` the middleware did nothing
- **Not run:** Agent Server's `server_info`, prompt caching, a real grader

## Sources and further reading

- LangChain docs, live pages read 2026-12-22: [Built-in middleware](https://docs.langchain.com/oss/python/langchain/middleware/built-in) (filesystem, subagent, rubric), [Deep Agents overview](https://docs.langchain.com/oss/python/deepagents/overview) ("Task planning": opt-in since v0.7), [Agents](https://docs.langchain.com/oss/python/langchain/agents) (the memory and skills example)
- Read in part: [Subagents](https://docs.langchain.com/oss/python/deepagents/subagents) (the spec fields), [Grading rubrics](https://docs.langchain.com/oss/python/deepagents/rubric) (options and verdicts)
- The `deepagents` package itself: the `create_deep_agent` docstring lists the default stack (2.1)

Previous: [Chapter 1, Retrieval and RAG](01-retrieval-and-rag.md) · Next: more chapters as Deep Agents pages are added
