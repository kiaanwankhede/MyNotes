# SAP Pro-Code AI

*Your highlights in the SAP Pro-Code AI book, only the words you highlighted, under section headings. Added one chapter at a time.*

## 1. The SAP GenAI developer role

### 1.1 Five platform rules every SAP AI developer must know

1. **The LLM is never the security check.** The system of record (S/4HANA, SuccessFactors…) enforces authorisation on every call the agent makes.
2. **Agents act as a principal.** On behalf of a user, the user's context and permissions travel with the call (principal propagation)
3. **Read from data products, write through APIs.** Business Data Cloud data products serve reading and analytics (with their own authorisation rules); changes go through the application's APIs, exposed to agents as MCP tools through SAP Integration Suite's MCP gateway.
4. **One gateway for agents.** The Agent Gateway is the central entry for agents: authentication, principal propagation, tenancy and policy. External agents reach Joule agents over A2A.
5. **Not "agents everywhere".** Deterministic logic burns no tokens. SAP expects rules where rules work, and shows AI cost per agent.

> [!CAUTION]
> **🔒 Never let an agent read SAP tables directly or hold a powerful technical user.**
> It bypasses the authorisation the system of record would enforce and makes the agent's permissions impossible to audit.

### 1.2 The first judgement: rules, ML, an LLM or an agent?

| Approach | Use when |
|---|---|
| Relational foundation model | Structured data, classification or regression |
| Classic ML | Time series, anomalies, clustering; or RPT doesn't fit (latency, data locality) |
| LLM, with or without RAG | Unstructured text; one LLM call (plus a retrieval step) is enough |
| Agent | Several steps, planning, tool use, memory, acting over time |

- **Two paths to an agent:** prompt-driven path in Joule Studio, or a pro-code path in your IDE for complex custom logic
- **Pro-code agents, SAP's stack:** the SAP Cloud SDK for AI (Python, Java, TypeScript), a framework such as LangGraph, AG2, CrewAI, Smolagents, Google ADK or Pydantic AI, the generative AI hub, HANA Cloud, and Cloud Foundry or Kyma.

## 2. Low-code and pro-code

### 2.1 Who builds what

| Term | Who | At SAP |
|---|---|---|
| **No-code** | Business user who never writes code | Work Zone sites, forms and approvals in SAP Build Process Automation |
| **Low-code** | *Citizen developer*: a domain expert who builds visually | SAP Build Process Automation, Joule Studio in the browser |
| **Pro-code** | *Professional developer* who writes and owns code | SAP Build Code (CAP, SAPUI5), ABAP Development Tools, Python with the SAP Cloud SDK for AI, the Joule Studio CLI |
| **Fusion team** | Both, on one project | |

- **SAP Build** is SAP's umbrella for all three

### 2.2 SAP's builder tools

| Tool | Style | For | Status |
|---|---|---|---|
| **SAP Build Process Automation** | Low-code | | |
| **SAP Build Apps** | Low-code | Web and mobile apps without code | **Deprecated** |
| **SAP Build Code** | Pro-code | Full-stack CAP apps, SAP Fiori and SAPUI5, mobile apps, with Joule generating code | |
| **SAP Business Application Studio** | Pro-code | | |
| **ABAP Development Tools** | | | |

**Joule Studio classic: deprecated or not?**
- SAP's best-practices site labels it *Deprecated*. SAP Help still documents it as part of SAP Build, with no deprecation notice.
- SAP Learning (*Exploring Development Tools*) gives the practical answer: build **new** agent use cases in the new Joule Studio; existing classic ones keep running and can be migrated later.

### 2.3 Your job in a fusion team

- The pro-code developer rarely competes with low-code; they build its building blocks.

| You build | So that | Watch out for |
|---|---|---|
| An API with a clean OpenAPI 3.0 spec | Business users can add it as an *action* to processes and skills | |
| A destination | Low-code tools and agents reach the system without credentials in their logic | |
| An MCP server | Joule Studio agents can use your API as tools through the Agent Gateway | In the new Joule Studio, an *MCP server asset* maps an existing API and contains no server code |
| Your own agent | Joule can route requests to it over A2A | |

### 2.4 Joule Studio from the code side

**Two paths, one result**
- **Web UI** (Joule Studio inside Joule Work) for business users and citizen developers; **pro-code** (the `jl` CLI with an AI coding agent) for professional developers.
- Both follow the same six steps (intent, requirements, specification, solution, testing, deployment), "produce the same artifacts" and deploy to the same managed runtime.

| | Web UI | Pro-code (`jl` CLI) |
|---|---|---|
| Where | Browser | Terminal and IDE |
| You describe intent to | The Joule chat | Your AI coding agent (or plain CLI commands) |
| CI/CD | Limited | Full |
| What you can build | Agents | Agents, plus MCP servers, frontend apps, plugins, domain model extensions |
| Skip the questions | *Quick Create* | Add "Fast track." to the prompt |

**Setting up the pro-code path**

```bash
npm install -g @sap/joule-studio-cli      # Node.js 24 or later; replaces the retired early-adopter package
jl v                                      # check the version (the package also has `joule` for the classic edition)
jl login "<sign-in URL>"                  # from Joule Studio: user icon > Settings > Develop > CLI Authentication Setup
mkdir my-solution && cd my-solution
jl init claude                            # or: opencode, cline, copilot; fetches SAP's skills and MCP config
jl mcp tools <server>                     # list an MCP server's tools; `jl mcp call` runs one
# Without an AI coding agent (no AI-driven discovery):
jl solution create --name my-solution && jl asset create agent --name my-agent
jl solution validate && jl solution build && jl solution deploy ./build/my-solution-1.0.0.zip
```

**Bringing your own agent**
- Code-based agents built with any framework are called by Joule over **A2A 0.3.0** (`message/send`), from a skill's dialog function (`type: agent-request`), from DTA schema version 3.28.0.
- Text messages only; a synchronous reply must arrive within **60 seconds**; longer work uses push notifications to Joule, which needs an IAS App2App trust.
- Joule does not validate the agent's reply: that is your code's job.

### 2.5 When to stay low-code and when to write code

| Signal | Stay low-code | Write code |
|---|---|---|
| Logic | Fixed steps, forms, approvals, decision tables | Anything over 150 ms or 10,000 characters of script, or needing libraries |
| Data | Small records, IDs | More than 100 KB per process or 64 KB per trigger; files and documents |
| APIs | Existing APIs with simple OpenAPI 3.0 specs | New APIs; OpenAPI 3.1; multipart; batch calls |
| Speed | Minutes are fine | Users wait for an answer: no latency guarantee in workflows |
| AI | One Joule agent with standard tools (web UI) | MCP servers, several agents, your own models, front ends (pro-code only) |
| Ownership | A business team maintains it | A development team, with Git, tests and full CI/CD |
