# Chapter 17: Interview questions

This chapter teaches nothing new. It is for **practising aloud**.

> [!NOTE]
> **How to use this chapter**
> 1. Read the question. **Answer aloud before you open it.** Reading the answer feels like knowing it, but it isn't the same
> 2. Mark what you missed, and read only that section again
> 3. The 🎤 boxes at the start of each section in Chapters 7 to 16 are your answers for "what is ...?" and "how does ... work?"
>
> **17.1** repeats the basics. **17.2** has questions that no other chapter answers. **17.3** and **17.4** are for senior roles

## How to answer well

| Step | Example: "What does a checkpointer do?" |
|---|---|
| **1. One sentence: what it is** | "It saves the chat, so the agent remembers earlier messages" |
| **2. Why you need it** | "Without it, every message starts from zero" |
| **3. A small example** | "In our support bot, one `thread_id` belongs to one customer chat" |
| **4. One thing that goes wrong** | "The one in memory is empty after a restart, so in production I use a database" |

Then **stop talking**. The next question comes by itself, and you chose the direction.

> [!TIP]
> **What interviewers listen for**
> - **Versions:** "on version X I tested Y" is a strong answer, because LangChain changes fast
> - **One real story for each topic:** a retry that saved a run, a limit that stopped a loop, a filter that blocked a bad request
> - **Honesty:** "I did not test that with a real model, and this is how I would" beats a guess. So does leaving out numbers that you can't prove
> - **A pen:** be ready to draw the agent loop ([Chapter 1](01-introduction-to-langchain.md)), the hook order ([Chapter 10](10-shell-tools-and-custom-middleware.md)) and a router ([Chapter 14](14-handoffs-skills-router-and-custom-workflows.md))

## 17.1 Quick round

**How to use it:** read the question, answer aloud in one or two sentences, then open it. If you missed it, read only the section that it names.

### The basics

<details class="qa"><summary>1. What is LangChain, and what problem does it solve?</summary>

- One interface for models, tools and memory, so you don't write the tool loop or each provider's code yourself
- *Taught in* [Chapter 1](01-introduction-to-langchain.md), 1.1

</details>

<details class="qa"><summary>2. The four Lang products, and which differs in kind?</summary>

- LangGraph runs agents, LangChain builds them, Deep Agents is a ready-made one. LangSmith differs: it only watches
- *Taught in* [Chapter 2](02-langchain-family-and-harness-engineering.md), 2.1

</details>

<details class="qa"><summary>3. "An agent is a model calling tools in a loop until done. A harness is everything around that loop." What is in the harness?</summary>

- The system prompt, the tools and the middleware
- *Taught in* [Chapter 2](02-langchain-family-and-harness-engineering.md), 2.3

</details>

<details class="qa"><summary>4. What is <code>AgentExecutor</code>, and why might an interviewer ask?</summary>

- The agent loop from before v1.0 (October 2025). They check whether you moved on to `create_agent`
- *Taught in* [Chapter 2](02-langchain-family-and-harness-engineering.md), 2.5

</details>

<details class="qa"><summary>5. A 2026 tutorial uses <code>AgentExecutor</code> or <code>initialize_agent</code>.</summary>

- It is outdated. Both now live in `langchain-classic`
- *Taught in* [Chapter 2](02-langchain-family-and-harness-engineering.md), 2.5

</details>

<details class="qa"><summary>6. What is LangSmith, and what does tracing give you that print statements do not?</summary>

- Every model call, tool call and hook of a run. A print shows only what you thought to check
- *Taught in* [Chapter 15](15-testing-agents-and-tracing.md), 15.5

</details>

<details class="qa"><summary>7. Why a <code>.env</code> file?</summary>

- The key stays out of the code you commit or share
- *Taught in* [Chapter 1](01-introduction-to-langchain.md), 1.4

</details>

### Models and messages

<details class="qa"><summary>8. Why does <code>init_chat_model("provider:model")</code> matter?</summary>

- Same call and same reply type for every provider, so switching means changing a string
- *Taught in* [Chapter 3](03-models-messages-and-parameters.md), 3.1

</details>

<details class="qa"><summary>9. <code>.invoke()</code>, <code>.stream()</code>, <code>.batch()</code>?</summary>

- One whole reply, a reply in pieces, many inputs at once
- *Taught in* [Chapter 3](03-models-messages-and-parameters.md), 3.5 and 3.6

</details>

<details class="qa"><summary>10. Four things an <code>AIMessage</code> carries besides <code>.content</code>.</summary>

- `.tool_calls`, `.usage_metadata` (token counts), `.id` and `.response_metadata` (for example the exact model)
- *Taught in* [Chapter 3](03-models-messages-and-parameters.md), 3.4

</details>

<details class="qa"><summary>11. A literal <code>{"status": "ok"}</code> in a <code>ChatPromptTemplate</code>.</summary>

- The call fails, because braces mark variables. Write them twice: `{{` and `}}`
- *Taught in* [Chapter 3](03-models-messages-and-parameters.md), 3.7

</details>

### Structured output

<details class="qa"><summary>12. Why is <code>with_structured_output()</code> more reliable than "please reply in JSON"?</summary>

- A prompt only asks. A schema is checked before the result reaches your code
- *Taught in* [Chapter 4](04-structured-output.md), 4.1

</details>

<details class="qa"><summary>13. <code>BaseModel</code> or <code>TypedDict</code>? Why <code>TypedDict</code> over <code>BaseModel</code>?</summary>

- Only `BaseModel` checks the values. `TypedDict` is lighter, for data you trust
- *Taught in* [Chapter 4](04-structured-output.md), 4.5

</details>

<details class="qa"><summary>14. <code>ToolStrategy</code> or <code>ProviderStrategy</code>?</summary>

- `ProviderStrategy` uses the provider's own feature. `ToolStrategy` uses a made-up tool call and works with any model that can call tools
- *Taught in* [Chapter 4](04-structured-output.md), 4.7

</details>

<details class="qa"><summary>15. <code>with_structured_output</code> against <code>create_agent(response_format=...)</code>?</summary>

- The first has no tool loop. The second works with tools and returns `result["structured_response"]`
- *Taught in* [Chapter 4](04-structured-output.md), 4.4

</details>

<details class="qa"><summary>16. What happens when the output breaks a constraint such as a number range?</summary>

- With `ToolStrategy`, the error goes back to the model, which tries again. With `ProviderStrategy` or a plain model, your code gets the error. A corrected number can still be one the user never asked for, so check business limits in code and ask
- *Taught in* [Chapter 4](04-structured-output.md), 4.9

</details>

<details class="qa"><summary>17. How do you design for one of several intents (book, cancel, modify)?</summary>

- `ToolStrategy` with a `Union` of schemas, then `isinstance()` in your code
- *Taught in* [Chapter 4](04-structured-output.md), 4.8

</details>

### Tools

<details class="qa"><summary>18. What makes a good tool docstring?</summary>

- The model chooses by it. So say what the tool does and when to use it
- *Taught in* [Chapter 5](05-tools.md), 5.5

</details>

<details class="qa"><summary>19. Binding a tool against executing it?</summary>

- `bind_tools` only lets the model *ask*. Your code or the agent runs the tool
- *Taught in* [Chapter 5](05-tools.md), 5.4

</details>

<details class="qa"><summary>20. <code>ToolMessage</code> <code>.content</code> versus <code>.artifact</code>. What can <code>.artifact</code> carry that <code>.content</code> should not?</summary>

- The model reads `.content`. `.artifact` is for your app: ids, page numbers, an image
- *Taught in* [Chapter 5](05-tools.md), 5.11

</details>

<details class="qa"><summary>21. What does <code>ToolRuntime</code> give a tool, and why is it hidden from the model?</summary>

- State, context, store and more, such as the tool call id. Hidden, so the model can't fill it in
- *Taught in* [Chapter 5](05-tools.md), 5.9

</details>

<details class="qa"><summary>22. How do you restrict a tool to certain users, and why is a system-prompt instruction not enough?</summary>

- A prompt can be talked round. Remove the tool in `wrap_model_call`, and check again in the tool
- *Taught in* [Chapter 7](07-middleware.md), 7.4

</details>

<details class="qa"><summary>23. What is a multi-tool agent, and what is the risk of too many tools?</summary>

- It picks a tool per question. With too many it picks badly, so filter them or split the agent
- *Taught in* [Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.3

</details>

<details class="qa"><summary>24. <code>LLMToolSelectorMiddleware</code> versus <code>ProviderToolSearchMiddleware</code> (15 tools).</summary>

- The selector works everywhere but costs a model call. Provider search needs Anthropic or OpenAI
- *Taught in* [Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.3

</details>

<details class="qa"><summary>25. What does <code>.as_retriever()</code> do?</summary>

- It turns any vector store into a retriever, so the code stays the same when the store changes
- *Taught in* [Chapter 16](16-tutorials-knowledge-base-sql-and-voice.md), 16.1

</details>

<details class="qa"><summary>26. Two retriever <code>search_type</code> options?</summary>

- There are three: `"similarity"`, `"mmr"` and `"similarity_score_threshold"`
- *Taught in* [Chapter 16](16-tutorials-knowledge-base-sql-and-voice.md), 16.1

</details>

### Memory and middleware

<details class="qa"><summary>27. Short-term against long-term memory?</summary>

- The chat itself, saved per `thread_id`, against a store that all chats of a user share
- *Taught in* [Chapter 6](06-agents-and-memory.md), 6.5

</details>

<details class="qa"><summary>28. What does a checkpointer do, and what breaks without one?</summary>

- It saves the chat. Without it the agent forgets, and a run waiting for approval can't go on
- *Taught in* [Chapter 6](06-agents-and-memory.md), 6.4

</details>

<details class="qa"><summary>29. <code>thread_id</code> against <code>context</code>?</summary>

- `thread_id` finds the saved chat. `context` is data for this one run, such as the user id, and you pass it every time
- *Taught in* [Chapter 6](06-agents-and-memory.md), 6.6

</details>

<details class="qa"><summary>30. Three distinct "retry" mechanisms, and when each.</summary>

- `ToolRetryMiddleware` for a tool, `ModelRetryMiddleware` for the model, `ModelFallbackMiddleware` for another model
- *Taught in* [Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.8

</details>

<details class="qa"><summary>31. The <code>LLMToolEmulator</code> <code>model</code> discrepancy.</summary>

- The signature says `None`, the docstring names a Claude model. Relying on that is deprecated, so pass `model`
- *Taught in* [Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.10

</details>

## 17.2 Only in this chapter

No other chapter answers these. The *stronger answer* is what you add when they ask for more.

### 🟢 Basic

<details class="qa"><summary>1. Chain or agent?</summary>

- **Chain:** you fix the steps before the run. It takes the same path every time
- **Agent:** the model chooses the next step during the run, until it decides it is done
- *Stronger answer:* take a chain when you know the steps. An agent also needs a limit, because it may not stop ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.1)

</details>

<details class="qa"><summary>2. What is the ReAct pattern?</summary>

- **Reason and act:** the model thinks, calls a tool, reads the result, and repeats until it can answer
- *Stronger answer:* in 2022 the model wrote its actions as text, and code had to parse them. Today it returns `tool_calls`, but the loop is the same ([Chapter 2](02-langchain-family-and-harness-engineering.md), 2.5)

</details>

<details class="qa"><summary>3. Plain text, message objects, dictionaries: when each?</summary>

- **Plain text:** one request, no history
- **Message objects:** a chat with several turns, a system message, images
- **Dictionaries:** the same as message objects, handy when the chat comes from a database or JSON ([Chapter 3](03-models-messages-and-parameters.md), 3.3)

</details>

<details class="qa"><summary>4. Why <code>AIMessageChunk</code> and not string pieces?</summary>

- Chunks can be added with `+`. The sum is the full message
- They also carry pieces of tool calls and the token counts. A string can't ([Chapter 3](03-models-messages-and-parameters.md), 3.5)

</details>

<details class="qa"><summary>5. <code>.batch()</code> versus <code>.batch_as_completed()</code>.</summary>

- `.batch()` waits for all replies and keeps the input order
- `.batch_as_completed()` gives you each reply when it is ready, with the number of its input ([Chapter 3](03-models-messages-and-parameters.md), 3.6)

</details>

<details class="qa"><summary>6. What does <code>MessagesPlaceholder</code> do?</summary>

- It puts a whole **list** of messages, such as the chat so far, into a prompt template
- A normal variable can only hold text, so the roles would be lost ([Chapter 3](03-models-messages-and-parameters.md), 3.7)

</details>

### 🟡 Intermediate

<details class="qa"><summary>7. The practical <code>stream_mode</code> options.</summary>

- `messages`: the words as they arrive, for a chat window. `updates`: what each step changed. `values`: the whole state after each step
- `custom`: your own progress messages from a slow tool. `tools`: when a tool starts and ends
- *Stronger answer:* you can ask for several in one list, such as `["messages", "updates"]` ([Chapter 6](06-agents-and-memory.md), 6.14)

</details>

<details class="qa"><summary>8. Why does naming an agent (<code>name=</code>) cost nothing now but matter later?</summary>

- When the agent becomes part of a bigger system, its name is the name of its step in the graph
- It also tells you who is speaking, in the stream and in the traces ([Chapter 13](13-multi-agent-systems-and-subagents.md), 13.6)

</details>

<details class="qa"><summary>9. <code>SummarizationMiddleware</code> or <code>ContextEditingMiddleware</code> for very long, chatty conversations with few simple tools?</summary>

- `SummarizationMiddleware`: here the **chat** is long, and it shortens the chat ([Chapter 7](07-middleware.md), 7.5)
- `ContextEditingMiddleware` clears old **tool results**. It helps when tools return a lot ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.10)

</details>

<details class="qa"><summary>10. Three PII <code>apply_to</code> flags for account numbers.</summary>

- `apply_to_input`: the customer types the number. This is the only one that is on by default
- `apply_to_tool_results`: a balance tool returns it
- `apply_to_output`: the model repeats it in its reply
- *Stronger answer:* set all three, and know the gap: before `langchain` 1.7, the live stream still showed the number ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.11)

</details>

<details class="qa"><summary>11. When would you not reach for LangChain?</summary>

- One simple model call, with no tools and no memory: the provider's own SDK is enough
- Every millisecond counts
- A small special model does the job better, for example to sort reviews into good and bad, or to find names in a text
- *Stronger answer:* name what you would use instead, and when you would come back ([Chapter 1](01-introduction-to-langchain.md), 1.6)

</details>

<details class="qa"><summary>12. What is RAGAS?</summary>

- A Python library that scores RAG answers. The usual four scores:
  - **Faithfulness:** is every claim backed by the text that was found?
  - **Response relevancy:** does the answer fit the question?
  - **Context precision and context recall:** did the search find the right text, and all of it?
- *Stronger answer:* several scores, because RAG can fail in the search or in the answer. The hit rate in [Chapter 16](16-tutorials-knowledge-base-sql-and-voice.md), 16.1 is the first step

</details>

### 🔴 Senior

<details class="qa"><summary>13. There is a real disclosed vulnerability in <code>langchain-core</code>. Do you know it?</summary>

- **CVE-2025-68664, "LangGrinch":** published on 23 December 2025, critical (9.3 of 10)
- **The hole:** LangChain marks its own saved objects with the key `lc`. `dumps()` didn't check whether a user or a tricked model had written that key. Loading such data could read your secret keys
- **The fix:** `langchain-core` 1.2.5 or 0.3.81. **Today that is not enough:** CVE-2026-44843 (high, May 2026) is a hole in the same place, fixed in 1.3.3 and 0.3.85
- *Checked in December 2026 with `pip-audit`:* 1.2.5 has four known holes, 1.3.3 and 1.9.6 have none
- *Stronger answer:* you don't learn CVE numbers, you run `pip-audit` on every build. After such a hole, also replace the keys the app could read

</details>

<details class="qa"><summary>14. How do you debug a production agent that seems to hang?</summary>

- **Open the trace.** Which step finished last? The next one is stuck
- **Usual causes:** a tool waits for a slow service with no timeout, or the agent runs in circles. By itself it stops only after 9,999 steps ([Chapter 1](01-introduction-to-langchain.md), 1.7)
- **Prevent it:** a timeout for the model and in every tool, plus call limits ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.1 and 8.2)
- *Stronger answer:* count the retries too. Three tries of 60 seconds each are three minutes of silence for the user

</details>

<details class="qa"><summary>15. A production NovaBank stack from built-ins (no single right answer).</summary>

NovaBank is the class's bank assistant: it looks up balances and moves money. My stack, in list order:

1. `PIIMiddleware` for account numbers, with all three flags
2. `SummarizationMiddleware` for long chats
3. `ModelCallLimitMiddleware`, and a tight `ToolCallLimitMiddleware` on `transfer_funds`
4. `ModelFallbackMiddleware`, then `ModelRetryMiddleware(on_failure="error")`
5. `HumanInTheLoopMiddleware` on `transfer_funds`
6. `ToolErrorMiddleware`, then `ToolRetryMiddleware(on_failure="error", tools=["get_balance"])`

*Stronger answer:* explain the order. I ran the stack, and changed it to see what breaks:

- **Approval before retry.** With the retry first and `per_call` approval, one failing payment asked the reviewer **twice**
- **Retry only the lookup.** With a retry on every tool, the failing payment ran **twice**. If the first try did arrive, the customer pays double
- **The account comes from `context`.** The model only sees `****5678`, so it can't pass the real number to a tool

</details>

### The two class projects

- **GreenPlate (restaurant bookings):** a booking schema with limits, two tools, food preferences in the store, and private dining only for premium members. Weak spots: memory is lost on a restart, and nobody approves a booking
- **NovaBank:** choose six of eight features. A good choice is a schema with a limit, three tools, approval for transfers, hidden account numbers, a retry for the lookup, and call limits

## 17.3 System design round

> [!IMPORTANT]
> **🎤 How to start any design question**
>
> *"Before I draw anything, I have three questions. Who uses it, and how many? Which data does it touch? And what is the worst that can happen if it is wrong?" Then: "I start with the simplest version, one agent, and I tell you what would make me change it."*

One open problem, 30 to 45 minutes. Go through the same five steps every time:

```mermaid
flowchart TB
    R[Requirements<br/>users, data, risk] --> A[Architecture<br/>the simplest pattern that works]
    A --> S[Safety<br/>identity, approval, private data]
    S --> Q[Quality<br/>evals, traces]
    Q --> C[Cost and speed<br/>limits, smaller models, caching]
```

> [!WARNING]
> **The most common mistake:** starting with five agents. Start with one, and name the problem that makes you add another ([Chapter 14](14-handoffs-skills-router-and-custom-workflows.md), 14.7).

<details class="qa"><summary>1. Customer-support agent that can look up orders and issue refunds</summary>

- One agent with two tools: `get_order` (read) and `issue_refund` (write, approval above a limit)
- The user id comes from `context`, the amount from the order in your database, never from the model ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.12)
- `ToolCallLimitMiddleware(tool_name="issue_refund", run_limit=1)`, a limit on model calls, and one saved thread per chat ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md))
- Evals: no tool outside the expected ones, and none missing: `subset` with `superset` ([Chapter 15](15-testing-agents-and-tracing.md), 15.4)

</details>

<details class="qa"><summary>2. Policy Q&A over 2,000 internal PDFs with citations</summary>

- Load, split, embed, store. Keep file and page with every chunk, and use fixed ids so that a second load makes no duplicates
- Every answer names file and page. Below a measured score, the agent says that it doesn't know
- Measure the hit rate first. Then try keyword search next to vectors, or a re-ranker, before a bigger model ([Chapter 16](16-tutorials-knowledge-base-sql-and-voice.md), 16.1)
- Who may read which document? Filter by the user's groups in the search, not in the prompt

</details>

<details class="qa"><summary>3. Analytics assistant that answers questions from a SQL database</summary>

- Three tools: list the tables, show a table's columns, run a query
- **The limits are in the code:** a read-only user who sees only the tables it needs, limited time and limited rows ([Chapter 16](16-tutorials-knowledge-base-sql-and-voice.md), 16.2)
- Errors go back as text, so the model can repair its query
- Approval only for sensitive tables. Log every query with the user and the question

</details>

<details class="qa"><summary>4. Internal assistant across GitHub, Notion and Slack</summary>

- A **router:** it picks the sources, asks them at the same time and joins the answers. If one is down, the answer says so ([Chapter 14](14-handoffs-skills-router-and-custom-workflows.md), 14.5)
- One MCP server per source, with the user's own token ([Chapter 12](12-mcp-in-langchain.md), 12.9)
- For follow-up questions, make the router a tool of a chat agent with memory

</details>

<details class="qa"><summary>5. Coding agent that edits a repo and runs tests</summary>

- Shell and file tools inside a container, with no secrets and little network ([Chapter 10](10-shell-tools-and-custom-middleware.md), 10.10)
- A to-do list for planning, approval for anything outside the project folder, a cap on long outputs
- Call limits against loops, and evals on a fixed set of tasks

</details>

<details class="qa"><summary>6. The provider is down and costs doubled last month: harden the platform</summary>

- **Outage:** retry for short errors, a second provider as fallback, and an alert when the fallback answers too often ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.8)
- **Cost:** count the calls per task, shorten long chats, give easy steps to a smaller model, cache what doesn't change
- **Watch:** cost and waiting time per chat, from the traces

</details>

## 17.4 Debugging round

> [!IMPORTANT]
> **🎤 How to start any debugging question**
>
> *"First I open the trace of one bad run and look for the first step that is wrong. Then I know which part it is: the model, a tool, the memory or a middleware. I fix that part, and I add the case to my tests, so that it doesn't come back."*

You get a symptom, and they watch **how you search**. A guess that is right by luck counts less than a clear way.

<details class="qa"><summary>1. The agent never calls the search tool; it answers from memory.</summary>

- In the trace: no `tool_calls`
- Causes: a vague tool description, no rule in the prompt, or a model that is weak with tools
- Fix: say in the description when to use the tool ([Chapter 5](05-tools.md), 5.5), add a rule to the prompt, and add the case to your evals

</details>

<details class="qa"><summary>2. Runs hit <code>GraphRecursionError</code> after many tool calls.</summary>

- In the trace: the same tool, again and again
- Causes: it returns an error or nothing, and the model doesn't know what to do then
- Fix: a clear message from the tool ("not found, ask the user"), and call limits. Don't just raise the limit
- With the default of 9,999 steps you see the bill long before the error ([Chapter 1](01-introduction-to-langchain.md), 1.7)

</details>

<details class="qa"><summary>3. Users say the bot "forgot" what they said two messages ago.</summary>

- Is there a checkpointer, and does every message send the **same** `thread_id`? ([Chapter 6](06-agents-and-memory.md), 6.4)
- Did a summary drop it? Then keep more messages with `keep` ([Chapter 7](07-middleware.md), 7.5)
- Facts that must stay belong in the store

</details>

<details class="qa"><summary>4. Cost per conversation doubled after a release.</summary>

- Compare the tokens per step before and after, in the traces
- Usual causes: a longer prompt, more tools in every call, extra rounds, retries, a more expensive model, summaries that no longer start
- Add the cost to your evals, so that the next jump shows before the release

</details>

<details class="qa"><summary>5. Structured output fails 10% of the time in production.</summary>

- Log the raw reply and the field that failed
- Causes: a required field that the text often doesn't contain, a deeply nested schema, a model without this feature
- Fix: optional fields ("null if missing"), fixed choices with `Literal`, a flatter schema, `ToolStrategy` with its retry ([Chapter 4](04-structured-output.md), 4.9)

</details>

<details class="qa"><summary>6. One user saw another user's data.</summary>

- Stop it first. Then check three places: thread ids that can be guessed or are shared, a store without the user id in its key, one shared account for a tool or MCP server ([Chapter 12](12-mcp-in-langchain.md), 12.9)
- Fix: the user id comes only from your login, through `context`. Add a test in which one user asks for another's data

</details>

## Recap: one line per chapter

| Ch | Remember this |
|---|---|
| 1 | Agent = model + harness. Human → AI (tool call) → Tool (same id) → AI |
| 2 | Layers, not rivals. LangGraph for your own flows. Trace everything |
| 3 | `init_chat_model`, with a timeout and `max_tokens`. Retry only errors that can go away |
| 4 | A schema is a contract. A broken rule goes back to the model |
| 5 | The model asks, your code runs. The docstring is a prompt |
| 6 | Checkpointer for the chat, store for the user |
| 7 | Six hooks. Security belongs in the code, not in the prompt |
| 8 | Limits cap the cost. A fallback covers an outage. Hide private data in logs too |
| 9 | Retry only what may run twice. Error handling outside, retry inside |
| 10 | Wrap hooks nest like an onion. A shell needs a sandbox |
| 11 | Context is fixed, state changes. Approvals need a checkpointer |
| 12 | MCP only changes where tools come from. Ask first unless a tool is marked read-only. One login for each user |
| 13 | Start with one agent. A subagent is a tool, and only its last message comes back |
| 14 | Name the problem, then the pattern. Often one agent or a fixed workflow is enough |
| 15 | Fake model for unit tests, real one for a few, evals before every release |
| 16 | Measure the search first. SQL limits in the code. Test "stop" in a voice agent |

## Practice

1. Do the quick round aloud. Mark what you missed and read only those sections
2. Take five questions from 17.1 and answer each in the four steps of "How to answer well"
3. Take one design problem, set a timer to 30 minutes and draw it
4. Run `pip-audit` on one of your own projects
5. Write a two-sentence answer to "when would you not use LangChain?" from your own work

## How this chapter was checked

- **Rewritten for practice (2026-12-28).** The quick round is a list of cards now, so you see the question before the answer. "How to answer well" and the two 🎤 boxes are new, *added by Claude*. The questions and the facts did not change, so the check below still holds

- **Run on 2026-12-25** (`langchain` 1.5.0 and 1.7.1, same results, with a scripted model):
  - the NovaBank stack: the lookup failed twice and worked the third time, the backup model took over after three model errors, and the model never saw the account number
  - the refund limit, the `handle_errors` settings, the `Union`, the tool filter, the four ways to hide an account number, the list of stream modes and search types
- **Corrected on 2026-12-25:** the refund limit crashed (`tool_name=` was missing), version 1.2.5 was called safe, and the MCP rule was the weaker one. The question file speaks of four search types, there are three
- **Read, not run:** the two security advisories and the list of RAGAS scores
- **Not tested:** any real model, RAGAS, LangSmith. The design and debugging answers are advice. The debugging round and most of the design round are *added by Claude*

## Sources and further reading

- Class material (Live-Class-2026): the researched question file (21 questions and a quick round), assignment 1 with its solutions (GreenPlate) and assignment 2 without (NovaBank). My answers to assignment 2 come from the library
- Security advisories: [CVE-2025-68664](https://github.com/langchain-ai/langchain/security/advisories/GHSA-c67j-w6g6-q2cm) and [CVE-2026-44843](https://github.com/langchain-ai/langchain/security/advisories/GHSA-pjwx-r37v-7724), read through the [OSV database](https://osv.dev/)
- [RAGAS: available metrics](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/)

Previous: [Chapter 16, Build-along tutorials](16-tutorials-knowledge-base-sql-and-voice.md)
