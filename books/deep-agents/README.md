# Deep Agents

Notes on LangChain's Deep Agents: the batteries-included agent harness with planning, file systems, subagents, skills and memory. Built page by page from the LangChain docs, in study order.

## Study path

| Goal | Read | Then build |
|---|---|---|
| Ground an agent in your own knowledge | Ch 1 | a 2-step RAG function, then the same store as an agent tool |
| Build a smaller harness, piece by piece | Ch 2 | an agent with files for each user, one subagent and a rubric |

- **Before this book:** the [Langchain book](../langchain/01-introduction-to-langchain.md), especially tools (Ch 5), agents (Ch 6), middleware (Ch 7 to 10) and multi-agent patterns (Ch 13 to 14)
- **Fast revision:** the 🏭 *In production* and 🔒 *Security* boxes, the Interview corners and the Cheat sheets
- Sections marked *added by Claude* go beyond the docs; ✅ marks show what was run and on which version
- The book grows as pages are added: see the master sheet for what is still to come

## Two ways to run it

| | **Managed Deep Agents** | **Deep Agents SDK** |
|---|---|---|
| Harness | The open-source Deep Agents harness | The same harness |
| Who runs it | LangSmith: a managed Agent Server (threads, runs, streaming, an MCP endpoint) | You: you own the backend, store, checkpointer and server |
| Entry point | `define_deep_agent(...)` returns a **definition**; the `mda` CLI hands it to the runtime | `create_deep_agent(...)` returns a **compiled agent** you run |
| Extras | Sandbox, memory, identity, channels (e.g. Slack), schedules, OAuth connections and evals are **declared in files** | You build and operate each one |
| Status (Nov 2026) | Public beta on LangSmith Cloud and Bring Your Own Cloud (BYOC) | Open source, pre-1.0 (`deepagents` 0.x) |

```bash
uvx --from managed-deepagents mda init research-assistant   # new agent project folder
cd research-assistant && uv sync
uv run mda dev       # local Agent Server + LangSmith Studio
uv run mda deploy    # hosted on LangSmith; prints the dashboard URL
```

- A managed agent is a **project folder**: `agent.py` (required), plus optional `instructions.md`, `skills/`, `tools/`, `middleware/`, `sandbox/`, `memory.py`, `channels/`, `schedules/`, `evals/`
- You still need a model provider key and a LangSmith key in `.env`

> [!WARNING]
> Managed Deep Agents is in **beta**. Its CLI and project layout may change, and your traces and agent run on LangSmith's infrastructure (or your BYOC cloud). Check data-residency rules before you put customer data through it.

<details class="qa"><summary>Managed Deep Agents or the self-hosted Deep Agents SDK?</summary>

- Same harness. Managed: LangSmith runs the server, threads, sandbox, schedules; you write a definition and `mda deploy`
- SDK: `create_deep_agent` gives a compiled agent; you own backend, store, checkpointer and server
- *Stronger answer:* decide on data residency, compliance and the team's ops capacity, not features. Managed is beta, so pin the CLI version and keep the agent code portable to the SDK

</details>

- *Moved here from the Langchain book, Chapter 2, on 2026-12-21. Not run: the `mda` CLI.* Sources: [Managed Deep Agents overview](https://docs.langchain.com/langsmith/managed-deep-agents-overview) and [quickstart](https://docs.langchain.com/langsmith/python/managed-deep-agents-quickstart); [Managed Deep Agents is now in public beta (LangChain blog)](https://langchain.com/blog/managed-deep-agents-is-now-in-public-beta)
