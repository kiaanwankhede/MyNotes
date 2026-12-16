# The new Joule Studio: intent-based development, agents and extensions

*Describe a goal in plain words, and the new Joule Studio writes the intent, requirements, specification, code and tests for an agent. Here is each phase, and how to extend an agent SAP ships.*

> [!NOTE]
> **📍 At a glance**
> - **You will learn:** where the new Joule Studio lives, the two ways to work in it, what each kind of solution produces, the six phases from intent to a deployed agent, and how to extend an agent SAP ships
> - **You will build:** nothing here; chapters 11 and 12 and the tutorials after them are the hands-on part (see *Try it hands-on*)
> - **Level:** intermediate · **Time:** 75 minutes
> - **Builds on:** the Joule family (chapter 2) and Joule Studio Classic (chapter 3)

**After this chapter you can**
- say what an Agent, an Agent Extension, an n8n workflow and a data product each produce, and where they run
- move a solution through intent, requirements, specification, solution, testing and deployment, and know what to check at each step
- choose between Quick Create and the guided path
- read a generated agent project: its files, its MCP servers, its tests and its model setting
- test, trace, deploy and monitor an agent, and say who may deploy to production
- extend an SAP agent with instructions, MCP tools or hooks, and pick the right one for a change

## 4.1 Where the new Joule Studio lives

- It is not a separate service. It is the **Develop** area of **Joule Work** (chapter 2).
- Joule Work on the web has three areas:

| Area | For whom | What it does |
|---|---|---|
| **Conversations** | Business users | Chat with Joule: one question, one answer |
| **Spaces** | Business users | Pages of cards with live data and a refresh button, like a small dashboard |
| **Develop** | Developers and builders | The new Joule Studio |

- **Your role decides what you see.** A user with only the end-user role sees Conversations and Spaces, not Develop.
- **Who runs it:** Joule Studio Classic is *customer-managed*: you provision Joule, subscribe services and run boosters in your own BTP subaccount (chapters 2 and 3).
  - The new Joule Work and Joule Studio follow an *SAP-managed* model: you provision through SAP for Me, and SAP runs the platform side.
  - Connections to your systems are **formations** you create in SAP for Me; SAP wires the destinations behind them, so a generated workflow reaches the real S/4HANA without the setup Classic needed (trainer, Lecture 18).
  - That is the course's description; SAP was still moving customers over in Nov 2026.
  - **Two Joules per customer (trainer, Lecture 19):** a *preview* tenant for development and test and a *productive* one. Systems a formation can't hold go through SAP Integration Suite and its MCP gateway. The trainer's reading of SAP's motive: customer-managed setups generated more support tickets than revenue.
- **It is still pre-release.** SAP's own tutorials say so: features, screens and terms may change. Date what you learn.
- The **C_JSD** certification tests this new Studio, not the classic one.
- SAP calls it its unified, AI-first development environment for agents, applications and workflows, grounded in your enterprise data, processes and architecture (SAP Learning).
- **Who may do what:** access comes from two groups in SAP Cloud Identity Services, one for developers and one for administrators ([chapter 3, 3.2a](joule-studio-classic.md)).

## 4.2 Two ways to work: the web workspace or the CLI

- SAP: business users may use a guided, web-based experience; professional developers may use their preferred IDE or a command-line interface (SAP Learning).
- Both work on the same project files, and **Git** links them: version control, code reviews and work across tools.

| | Web workspace | Local CLI |
|---|---|---|
| **For** | Business users, analysts and developers | Developers and technical PMs |
| **Where** | Joule Work → **Develop**, in the browser | VS Code on your laptop: the `jl` CLI plus a coding agent |
| **Sign-in** | Your Joule Work user | A sign-in URL from your user icon → *Settings* → *Develop* → **CLI Authorization** |
| **How you drive it** | The chat on the right, and buttons such as **Deploy** | Chat with the coding agent; `jl init`, `jl solution validate`, `jl a2a message` |
| **Example** | Chapters 11 and 12, and most tutorials after them | [Chapter 32](notes-supplier-disruption-response-agent.md) |

**The web workspace at a glance**
- **Top bar:** the **Develop** and **Manage** tabs, **Deploy**, and **Actions** (GitHub sync).
- **Left:** *Solution Progress* (Intent Summary, Requirements, Specifications, Solution Artifacts) and the *File tree*.
- **Middle:** the current document or the **Idea Board**, switchable between *View*, *Design* and *Code*.
- **Right:** the chat, which logs every step the tool takes.
- **Later tabs:** *Try* or *Preview* to chat with the agent, *Testing*, and *Traces* or *Tracing* (4.8).

## 4.3 What you can create, and what each produces

From **Develop**, choose **+** and then a tile:

| Tile | What it builds |
|---|---|
| **Agent** | A new agent, with its own tools, from your intent |
| **Agent Extension** | Changes to an agent that SAP delivers, without touching SAP's code (4.10) |
| **n8n workflow** | A workflow graph; shown as "coming soon" in the course's practice system |

**The create dialog**
- Keep **New Solution** selected, then enter an **agent name** and an **intent statement**: what you want, in plain words.
- **Quick Create** on: the tool skips most clarifying questions and runs through the phases on its own.
- **Quick Create** off: it first asks about goals and how success is measured, and it waits for you after each phase.
- Even with Quick Create it may still ask something. In the course demo it asked which measurable outcomes the agent should deliver.

**As in class** (the course's practice system; text from the practice task is pixelated in every picture)

1. **Develop → + New.** The picker asks *What do you want to create?* and offers **Agent**, **n8n Workflow** (marked *Coming Soon*) and **Extension**, plus a box to describe the solution in your own words.
   - Here the tile read **Extension**, described as covering agent extensions, data model extensions and agent skills.

![What do you want to create?: the tiles Agent ("Create, test, and deploy custom Joule agents tailored to your SAP landscape and business processes"), n8n Workflow (Coming Soon, greyed out) and Extension ("Develop custom solutions, such as agent extensions, data model extensions, and agent skills"), and a box "Describe the solution you want to build with Joule Studio" in Guided mode; the practice user ID and names behind the dialog are pixelated](images/studio2-create-picker.png)

2. **Agent → Create** opens *Create Agent*: **Solution** (*New Solution*), **Name**, **Intent Statement** and the **Quick Create** checkbox, "Skip clarifying questions and start directly building the solution".

![The Create Agent dialog, empty: Solution New Solution, Name ("Agent name"), Intent Statement ("Please create an agent. The agent should…"), the Quick Create checkbox, and Create and Cancel; the left rail shows the Conversations, Spaces and Develop icons](images/studio2-create-agent.png)

**What each choice produces**

| You choose | Joule Studio generates | Where it runs | Worked example |
|---|---|---|---|
| **Agent** | A pro-code **Python agent** (`app/agent.py`) that speaks the **A2A** protocol, one **MCP server** per API it needs, and a test suite (4.7) | SAP's managed runtime (4.9) | [11](tutorial-joule-studio-hr-assistant.md), [28](notes-financial-closing-advisor-agent.md), [32](notes-supplier-disruption-response-agent.md) |
| **Agent Extension** | An **extension** of an agent SAP delivers: `extension.yaml` with your instructions, MCP servers and hooks; each hook is an **n8n workflow** (4.10) | Inside SAP's agent, when users call it in Joule Work | [12](tutorial-joule-studio-agent-extension.md), [36](notes-create-agent-extension.md) |
| **n8n Workflow** | An **n8n workflow** on Joule Studio's built-in canvas: a fixed graph of nodes (4.12) | SAP's managed runtime | [24](tutorial-joule-studio-n8n-workflow-create.md), [37](notes-invoice-exception-agent-n8n.md) |
| **Data Product** | A **data product definition** in SAP Business Data Cloud, from your request | SAP Business Data Cloud | [25](tutorial-joule-studio-bdc-agent-create.md) |
| **Application** | A **CAP application**: a backend with a UI. In [chapter 21](tutorial-joule-studio-fi-collection-workbench.md) it came in one solution with an n8n workflow and an agent | SAP's managed runtime | [21](tutorial-joule-studio-fi-collection-workbench.md) |

- **A solution groups related assets.** In the dialog you pick an existing solution or *New Solution*; `solution.yaml` at the project's root lists the assets in it (SAP Learning; chapter 32).
- **The agent is never n8n.** n8n is either the whole solution (the n8n tile) or a hook inside an extension.
- **The tile names vary** between screens and tenants: *Agent Extension* or *Extension*; *Application* and *Data Product* appear on some. Pick by what you want to produce.

**One intent, several assets** ([chapter 21](tutorial-joule-studio-fi-collection-workbench.md))
- In SAP's FI collection workbench, one intent built a whole solution:
  - a **CAP backend** (Node.js) with a **React UI**: the workbench, with an aging dashboard and a reminder log
  - an **n8n workflow**: the scheduled, tiered payment-reminder sequence
  - a **Python A2A agent**: drafts each collection email through the generative AI hub
- **The CAP backend is the single connection to S/4HANA,** for both the UI and the agent.
- **Test each asset on its own:** in the **Solution** step, pick it in the list at the top and use *View*. Preview the app, run the workflow with **Execute workflow**, and chat with the agent.

![The PRD's Solution Architecture for the collections workbench: a CAP (Node.js) backend proxying S/4HANA Cloud Public Edition APIs, a React frontend (UI5 Web Components), an n8n workflow for the reminder sequence and a Python A2A agent for email drafting, with their integration points and deployment environments; the user's initials are blurred](images/studio2-solution-architecture-several-assets.png)

![Solution step, View mode, with collections-workbench-cap chosen in the asset list: the generated Collections Workbench app with its Aging Dashboard and Reminder Activity tabs, listing SAP's sample customers](images/joule-studio-fi-collection-workbench/103-cap-preview.png)

![Solution step, View mode, with Payment Reminder Sequence chosen: the n8n workflow on its canvas, from Daily Scheduler through Fetch Overdue Accounts, reminder tiers and Send Reminder Email to logging back to CAP, with Execute workflow marked](images/joule-studio-fi-collection-workbench/105-n8n-preview.png)

**Data products** ([chapter 25](tutorial-joule-studio-bdc-agent-create.md))
- Joule maps your request to a formation and the data products already there, then builds the new one directly: it **skips the requirements and specification** phases.
- You get its data product definition, a data preview, and the option to publish it.

## 4.4 From intent to a running agent: six phases

```mermaid
flowchart LR
    I["Intent<br/>fit-gap · intent fit"] --> R["Requirements<br/>PRD"]
    R --> S["Specification<br/>spec files"]
    S --> C["Solution<br/>code · MCP servers"]
    C --> T["Testing<br/>automated suite"]
    T -- "failures" --> C
    T --> D["Deployment<br/>to SAP BTP (optional)"]
    R -. "hand over" .-> H["Another team<br/>or developers"]
    S -. "hand over" .-> H
```

| Phase | What Joule Studio does | What you review |
|---|---|---|
| **1 Intent** | Maps your goal to SAP's Reference Business Architecture, using SAP Knowledge Graph, SAP LeanIX and SAP Domain Models; runs a **fit-gap** analysis | The intent document: goals, success criteria, which needs standard SAP content meets and which are gaps, and the **intent fit** |
| **2 Requirements** | Writes a **product requirements document (PRD)** | Elevator pitch, business need, expected value, objectives, metrics, and requirements in priority order |
| **3 Specification** | Turns the PRD into a technical specification: functions, architecture decisions, constraints, expected behaviour | The `specification.md` files in the Code tab: the low-level design |
| **4 Solution** | Generates the code and works through the tasks in the specification | The code, and the agent in the **Try** tab |
| **5 Testing** | Runs an automated test suite against the agent | Tests passed and failed, code coverage, an overall score |
| **6 Deployment** | Deploys the agent to SAP BTP (optional) | The Deployment tab; *Try now* talks to the deployed agent over the A2A protocol |

- **Intent fit** shows how closely the proposed solution matches what you asked for. In the course demo it was 92%, meaning most needs had standard SAP content.
- Between phases, explore the intent on the **Idea Board**, and edit any document by clicking its text or changing the file in the Code tab.
- Building your intent as a requirements document, then a specification, then code is called **spec-driven development**.

**Quick Create or the guided path**

| | Quick Create | Guided path |
|---|---|---|
| **SAP's names** | *Quick Create*; it adds *Fast Track* to your prompt | *Iterative Track* (SAP's course), *Ideate and Plan* (SAP's tutorials) |
| **Use it when** | The outcome, behaviour and constraints are already clear | The scenario is complex or still vague |
| **Clarifying questions** | Skipped, though it may still ask about goals or measurable outcomes | Asked first, to refine the intent |
| **Between phases** | Runs on by itself, from intent to tested agent | Waits for your go-ahead, such as `Create requirements` or **Build** |
| **Changing things** | Edit any document afterwards, or ask in the chat | The same, phase by phase |

- The commands for each phase on both paths are in [chapter 11, 11.2](tutorial-joule-studio-hr-assistant.md).
- **SAP's phase names differ by page:** *Intent* or *Business Intent Analysis*, and *Solution* or *Code*. They are the same six steps.
- **Another way to start:** on Joule Studio's *What do you want to create?* page, type the intent straight into the box at the bottom, choose *Quick Create* or *Ideate and Plan* in it, and send. No tile or dialog is needed ([chapter 20](tutorial-joule-studio-fi-collection-assistant.md)).

![Joule Studio's What do you want to create? page: the tiles Agent, n8n Workflow, Data Product and Extension, and the box "Describe the solution you want to build with Joule Studio" with Quick Create marked; the user's name and initials are blurred](images/studio2-start-page-quick-create.png)

## 4.5 The intent phase: grounding your goal in SAP's context

- **The intent says what, not how.** SAP: a good intent names the problem, the users who benefit and the expected business value (SAP Learning).
- The tool then refines it with enterprise context and writes the intent document. SAP calls the result "a clear understanding of the business objective before implementation begins".

**Where the context comes from**

| Source | What it adds to your intent |
|---|---|
| **SAP Knowledge Graph** and **SAP Domain Models** | Business objects, data structures, relationships and the APIs that link them, so the design uses real API paths |
| **SAP LeanIX** | Your landscape: applications, dependencies and technology, so the design fits your systems |
| **SAP Signavio** | Your processes and their variants; it can map the intent to a business process, such as *Acquire to Decommission* ([chapter 23](tutorial-joule-studio-scm-equipment-assistant.md)) |
| **SAP's Reference Business Architecture** | The end-to-end process tree the intent is placed in, such as *Recruit to Retire* |

- What each source adds depends on the context and integrations your tenant has (SAP Learning).

**What the tool does in this phase**
- Asks clarifying questions, unless you chose Quick Create (4.4).
- Calls its tools: mapping to the reference architecture, discovering APIs, finding MCP servers, and the fit-gap analysis.
- Writes `intent.md`, shown as the *Intent Summary* and on the **Idea Board** (*Intent* tab).
- Its *intent-analysis* skill produces the proposed solution you see on the Idea Board ([chapter 23](tutorial-joule-studio-scm-equipment-assistant.md)).

**Answering the clarifying questions** (SAP's example for an AR collection-email agent, [chapter 20](tutorial-joule-studio-fi-collection-assistant.md))

| Joule asks | A good answer |
|---|---|
| Who are the primary users? | AR clerks and finance managers |
| What pain points do they face today? | Manual drafting, an inconsistent escalation tone, inaccurate emails that hurt customer relationships |
| What data should the agent use? | Outstanding invoice amounts and due dates, payment history, customer master data |
| How should it handle escalation? | Pick the tone by days overdue or prior reminders (friendly → firm → legal); the clerk approves every draft before it is sent |
| What is the system landscape? | SAP S/4HANA Cloud Public Edition |
| What does success look like? | Lower DSO, less drafting time, a higher collection rate |

- Even with Quick Create, Joule asks for at least one **measurable business goal**, often as options to pick from.
- Answers that name the users, the data, a human approval step and a measurable goal become the PRD's guardrails and success metrics.

![Joule asking for one measurable business goal to complete the intent analysis, with the options Reduce DSO (selected), Reduce manual email drafting time, Increase collection rate on overdue invoices and Other, then Submit Answer; the user's initials are blurred](images/studio2-clarifying-business-goal.png)

- **Intent.** The left panel tracks *Solution Progress*: Intent Summary, Requirements, Specifications, Solution Artifacts. The chat on the right logs each step, such as *Activate Skill* and *Update solution metadata*.

![Generating Intent: the Solution Progress panel (Intent Summary, Requirements, Specifications, Solution Artifacts) and File Tree, "Generating your intent document…", and the chat with the pasted request (pixelated) followed by Thought, Activate Skill and Update solution metadata; Develop, Manage, Deploy and Actions in the header](images/studio2-generating-intent.png)

**The intent document**
- Its parts: intent, problem statement, goals and metrics, business context, business process, recommended solution, intent fit and the fit-gap.
- What each part records, SAP's HR example and why the document matters: [chapter 11, Step 2](tutorial-joule-studio-hr-assistant.md).
- **Review it before you go on.** Change it by asking in the chat; every later phase builds on it (4.11).

![The Idea Board, Intent tab: intent, problem statement, goals and metrics, and the business context mapped to SAP's Acquire to Decommission end-to-end process; below, the recommended solution, a Python A2A agent with an intent fit of 92%; the user's initials are blurred](images/studio2-idea-board-business-context.png)

- **The fit-gap table** in the intent has one row per business requirement. The columns: the standard asset found, its **API ORD ID**, an MCP server ORD ID and version, a webhook API ORD ID, and **Gap?** (yes or no).
  - The chat shows the discovery steps: *Discovering APIs in SAP Knowledge Graph*, then *Finding MCP Server*.
  - *Added by Claude:* ORD is Open Resource Discovery, an open standard SAP uses to describe its APIs and events; these IDs come from it.

![Fit Gap Analysis in the intent: the columns Requirement (business), Standard asset(s) found, API ORD ID, MCP Server ORD ID, MCP Server Version, Webhook API ORD ID and Gap?, two rows answered No; the rows' text and the chat's text are pixelated, leaving the steps Activate Skill, Read File, Discovering APIs in SAP Knowledge Graph, Finding MCP Server and Execute Command](images/studio2-fit-gap.png)

**Fit-gap, in miniature**

```python
# Fit-gap in miniature: which needs are met by standard SAP content, and how good is the fit?
needs = {
    "Read a customer's open sales orders": "API_SALES_ORDER_SRV",
    "Read the customer's contact data": "API_BUSINESS_PARTNER",
    "Rate the risk of a late delivery": None,      # no standard API
    "Draft a status email to the customer": None,
}
weights = {need: (3 if api else 1) for need, api in needs.items()}  # assume standard parts carry more work

fit = sum(w for n, w in weights.items() if needs[n]) / sum(weights.values())
print(f"intent fit: {fit:.0%}")
for need, api in needs.items():
    print(f"{'standard' if api else 'GAP':8}  {need}" + (f"  ({api})" if api else ""))
```

Output:

```text
intent fit: 75%
standard  Read a customer's open sales orders  (API_SALES_ORDER_SRV)
standard  Read the customer's contact data  (API_BUSINESS_PARTNER)
GAP       Rate the risk of a late delivery
GAP       Draft a status email to the customer
```

✅ *Verified: run with Python 3.12 (details at the end).*

- SAP does not publish how Joule Studio computes intent fit. The weights here only show the idea: standard content covers part of the work, and the gaps are what gets built.

### Writing a good intent statement

- **One clear paragraph:** who the agent serves, what it does, which data it uses, and what it returns. SAP's HR example names the users, the tasks, the data and the expected insights.
- **In practice, the course added:**
  - the scope, the expected behaviour and one or two example requests, in the same statement
  - for clarifying questions, measurable outcomes, such as "reduce manual review time per customer"
- You can draft the statement with any AI assistant, then check it yourself before you paste it in.
  - The trainer's routine: attach the task description, ask one assistant for the intent statement, have a second assistant critique it, and paste the corrected version.
- **Keep it in scope.** SAP's tutorial warns that a more complex scenario takes longer to generate and test.
- **For an extension,** name the SAP agent and the extension point you want, as SAP's intents do: "Add a post-hook n8n workflow" ([chapter 12](tutorial-joule-studio-agent-extension.md)), or a critical instruction ([chapter 36](notes-create-agent-extension.md)).
- **Joule Work can draft it for you:** ask it whether an agent already exists, then for a paste-ready intent ([chapter 29](notes-joule-work-financial-close-intent.md)).

## 4.6 Requirements and specification

**The PRD (requirements)**
- It turns the intent into structured requirements for business stakeholders and developers: the business problem, target users, functional requirements and success criteria (SAP Learning).
- In the generated PRD: elevator pitch, business need, expected value, objectives, metrics, and requirements in priority order.
- The PRD's **Solution Architecture** section shows what will be built, before the specification is written ([chapter 19](tutorial-joule-studio-cx-agent-create.md)).
- SAP calls reviewing the PRD required practice: business and developers confirm it before implementation, and it stays the reference point when requirements change.

- **Requirements.** The PRD opens in an editor with headings, lists and a code view, so you can change it before the next phase.

![Requirements: the Product Requirements Document (PRD) in an editor with a toolbar, the section Product Purpose & Value Proposition (its text pixelated), and the chat steps "Now let's write the tests" and "Now run the tests"](images/studio2-prd.png)

![The PRD's Solution Architecture section: a Python A2A agent, two MCP tools wrapping S/4HANA dunning and payment advice APIs, the generative AI hub for the LLM, and read-only S/4HANA access; the user's initials are blurred](images/studio2-prd-solution-architecture.png)

**The specification**
- A blueprint for the build: architecture, required capabilities, integration points, expected behaviour and technical constraints (SAP Learning).
- It sits in the `specification` folder as `specification.md` files, a list of tasks that the tool ticks off while it builds.
- **Check the APIs it names.** The tool can propose catalogue APIs your tenant hasn't registered, the main cause of failed builds ([chapter 32](notes-supplier-disruption-response-agent.md)). Compare the PRD and specification with your allowed list.
- **Stopping here is fine:** you can hand the PRD or the specification to another team (4.11).

### Guideline files: why the code looks the way it does

- The generated project contains **guideline files**: a general `guidelines.md` and specific ones for agents, Python, skills and MCP.
- They hold SAP's rules for how to build, so every generated agent follows the same patterns. You do not write them.
- **In class, the specification opened with them** ("Read all applicable guidelines before executing ANY tasks below"):

| File | Holds |
|---|---|
| `guidelines.md` | Universal execution rules |
| `guidelines-agent.md` | Universal agent patterns |
| `guidelines-agent-python.md` | Python implementation details |
| `guidelines-agent-skills.md` | Runtime skills patterns |
| `guidelines-agent-mcp.md` | MCP integration patterns |

- The spec's *Basic Setup* then reads the PRD and the intent, bootstraps the agent code, installs the dependencies, and checks that the agent responds at `/.well-known/agent.json`.
  - *Added by Claude:* that is the A2A protocol's well-known address for an agent card (newer A2A versions name the file `agent-card.json`), which fits the A2A link in phase 6.

![Specification: the agent's spec in 11 steps, starting with the five guideline files and Basic Setup (read product-requirements-document.md and intent.md, bootstrap the agent code, check /.well-known/agent.json), then Runtime Skills and System Prompt; Solution Artifacts lists the agent and two MCP servers (names pixelated)](images/studio2-spec-guidelines.png)
- **Example from the course demo:** a guideline says not to call an API directly but through an MCP server.
  - So when the intent named two standard APIs, the solution generated two custom MCP servers around them, and the agent used those.
- **No classic skills.** The new Studio does not build classic Joule skills (chapter 3). Tools reach the agent as MCP servers.
  - It can generate **agentic skills** in Anthropic's skill format (a folder with a `SKILL.md`) when you ask for one; a different thing from the classic API wrapper that shared the name (trainer, Lecture 19).
- **Contrast with Classic:** there you build an MCP server outside Joule Studio, deploy it (for example to Cloud Foundry), and attach it to the agent (chapter 3, 3.6).

## 4.7 Creating an agent: what is generated

- SAP: Joule Studio generates the implementation from the specification and SAP's development context, and you review it instead of treating it as a black box (SAP Learning).
- You can change the code in the web workspace or in your own tools, and keep it in Git.

**The project you get** (names vary per run; [chapter 32](notes-supplier-disruption-response-agent.md) and [chapter 28](notes-financial-closing-advisor-agent.md))

| File or folder | What it is |
|---|---|
| `intent.md`, `product-requirements-document.md` | The intent and the PRD (4.5, 4.6) |
| `specification/` | The `specification.md` files; after a deployment, also `deploy_result.json` (4.9) |
| `solution.yaml` | The list of every asset in the solution |
| `assets/<agent>/asset.yaml` | The agent's container settings, such as its port and environment variables |
| `assets/<agent>/app/agent.py` | The agent itself, in Python; its model setting is the function marked `@agent_model` |
| `assets/<agent>/tests/` | A test per tool and an end-to-end test that makes no network calls; the MCP tools are stubbed |
| `assets/<mcp-server>/` | One folder per MCP server, with `mcp-translation/translation.json` and the API's specification |

- **The model** shown as the agent's LLM setting in Joule Studio comes from `@agent_model` in `agent.py`.
- **Tools are MCP servers,** generated around the APIs in the specification. Only APIs registered on your tenant should get a server folder.
- **Mock data first.** Preview and tests run on mock data until the agent is connected to live systems ([chapter 28](notes-financial-closing-advisor-agent.md)). In the CLI, the `IBD_TESTING` variable in `asset.yaml` switches it on.
- **Leave the generated skills alone.** The intent-based development (IBD) skills in the project control how the solution is deployed; don't edit them ([chapter 32](notes-supplier-disruption-response-agent.md)).

![The Code tab: the project's file tree (assets, specification, intent.md, product-requirements-document.md, solution.yaml) and the PRD as Markdown, with its purpose, requirements as user stories with acceptance criteria, and solution architecture; on the right, Joule discovering the APIs in SAP Knowledge Graph and downloading their EDMX specifications; the user's initials are blurred](images/studio2-code-tab-prd-file-tree.png)

### Design patterns from SAP's agent labs

*What SAP's lab agents in chapters 26 to 35 have in common: check your own PRD and specification for these.*

**When a process suits an agent** (SAP's four tests, [chapter 26](notes-balance-confirmation-agent.md))
- It starts from a predictable event, such as a request arriving.
- It needs live SAP data.
- The checking logic is fixed rules, not judgement.
- The output must be professional and traceable.

**The LLM explains; an engine decides** ([26](notes-balance-confirmation-agent.md), [28](notes-financial-closing-advisor-agent.md), [30](notes-cable-roll-optimizer-agent.md))
- Calculations and decisions stay in deterministic code: a reconciliation rule engine, a dependency engine, a cutting-stock optimiser. The LLM classifies, writes and explains.
- The same input then gives the same answer every time, which you can audit.
- **Name the objective exactly** in the intent ("minimise offcut", not "recommend"), so Joule builds an engine instead of letting the LLM choose.

**Writes only after a person approves** ([27](notes-budget-variance-agent.md), [28](notes-financial-closing-advisor-agent.md), [30](notes-cable-roll-optimizer-agent.md))
- Reading runs alone; any write (a revised budget, a stock transfer, a status update) waits for approval, through one write path.
- **Hybrid automation** ([26](notes-balance-confirmation-agent.md)): exact matches run alone; a difference above a threshold, a dispute or an unsure classification goes to a person first.
- Check that the approval gate survived into the PRD and the specification. If not, fix the intent and regenerate.

**Guardrails to look for in the PRD** ([26](notes-balance-confirmation-agent.md), [27](notes-budget-variance-agent.md))
- No change to financial data without approval; when unsure, a person decides.
- If a system is unreachable, queue the work and tell the user; a template check before anything is sent.

**One MCP server per API** ([26](notes-balance-confirmation-agent.md), [34](notes-ai-sales-assistant-agent.md))
- Each server wraps one OData API as tools the LLM can call. With no ready-made server, Joule generates one from the API's specification (EDMX).
- Keep each server read-only unless the PRD needs a write.

**A strong intent names four things** ([27](notes-budget-variance-agent.md))
- What the agent does, which data, which decisions it supports, and which guardrails it keeps.
- The labs aim for an intent fit of 80 to 90% or more. Much lower usually means one of the four is missing: rewrite the intent rather than carry on.

**Agent settings and tests** ([26](notes-balance-confirmation-agent.md), [30](notes-cable-roll-optimizer-agent.md), [33](notes-supplier-performance-assistant-agent.md), [34](notes-ai-sales-assistant-agent.md))
- The agent's low-code view shows its LLM and settings: a circuit breaker, thread time-to-live, when to summarise, and a low creativity setting for repeatable advice.
- *Evaluation → Generate scenarios* creates test scenarios from your intent.
- Expect tests for content safety, prompt-injection resistance, each MCP server's tools and the full path; the intent's milestones become the test groups.
- If a harmless input fails the injection test, narrow the agent's *Custom Injection Resistance Instructions* field.

**When the build stalls or a write fails** ([26](notes-balance-confirmation-agent.md), [27](notes-budget-variance-agent.md), [30](notes-cable-roll-optimizer-agent.md))
- Type `execute specification` or `Build the solution`; ask "What is the status?" and tell it to continue. **Test Solution** runs the tests again.
- A failing write usually means the technical user lacks the S/4HANA authorisation, for example for a stock transfer. Limits such as the number of rolls per order sit in `solution.yaml`.

### The Python behind a generated agent: libraries and the typed-tool pattern

- Intent-based development generates the agent's code. To change, fix or speed it up, you need to read that code, and it leans on a small set of libraries.
- The instructor's library list (based on SAP sample repositories), sorted by depth:

| Depth | Libraries | What they do |
|---|---|---|
| **Must-have** | `pydantic` | Typed schemas for agent inputs, outputs, tools and config |
| | `langchain-core`, `langgraph` | Message types and tools; the stateful agent graph that runs SAP pro-code agents |
| | `sap-ai-sdk-gen` | SAP Cloud SDK for AI: access to the generative AI hub, LangChain wrappers, embeddings |
| | `httpx` / `requests` | HTTP calls to S/4HANA OData, BTP services and other APIs |
| | `python-dotenv` | Local credentials and environment variables |
| **Good-to-have** | `a2a-sdk`, `uvicorn`, `starlette`, `fastapi` | Exposing a Python agent to Joule over the A2A protocol |
| | `litellm`, `langchain-litellm` | One gateway to many models, routed to the generative AI hub |
| | `langgraph-supervisor`, `sap-ai-sdk-base` | Multi-agent supervisors; AI Core deployment client |
| **Awareness** | `crewai`, `deepagents`, `tavily-python`, `sse-starlette`, `markdownify`, `PyYAML` | Agent crews, research agents, web search, streaming, text cleaning, config files |

> [!NOTE]
> **Whose library is `deepagents`?**
> - **The instructor's list:** SAP's deep research SDK wrapping LangGraph.
> - **PyPI (checked 20 Nov 2026):** it is LangChain's **Deep Agents**, a general agent harness built on LangGraph, with sub-agents, planning and a file system for context.

**Typed tool input, the pattern under every pro-code agent**

```python
from pydantic import BaseModel, Field, ValidationError

class CreateGLAccount(BaseModel):
    """Input an agent must supply before calling the S/4HANA API."""
    company_code: str = Field(pattern=r"^\d{4}$")
    gl_account: str = Field(min_length=6, max_length=10)
    description: str = Field(max_length=50)

ok = CreateGLAccount(company_code="1010", gl_account="400100", description="Travel expenses")
print(ok.model_dump())

try:
    CreateGLAccount(company_code="10", gl_account="4", description="x")
except ValidationError as e:
    print(len(e.errors()), "errors")   # the agent must ask the user for the missing details
```

✅ *Verified: run with Python 3 and Pydantic 2 (details at the end).*

- A schema like this is how an agent "knows" it is missing a company code, and asks a follow-up question instead of guessing.
- The guideline files in 4.6 are where SAP's own rules for this code live; the generated project already follows them.

## 4.8 Testing and troubleshooting

- SAP: checking that the code runs is not enough. Test whether the results are right and follow the requirements, across the whole flow with its tools and services (SAP Learning).
- Joule Studio does two kinds of checks: **end-to-end validation** of the flow, and **agent evaluation** of the quality of its answers against the expected outcomes. Component-level results show where a failure sits.

**Where you look**

| Place | What it shows | Use it for |
|---|---|---|
| **Testing** tab (*Overview*) | Total tests, passed and failed, code coverage, an overall score, results per artifact | Release readiness: every test should pass ([chapter 11](tutorial-joule-studio-hr-assistant.md)) |
| **Try** or **Preview** | A chat with the agent before deployment; ask "How can I test this agent?" for example prompts | Behaviour, on mock data |
| **Traces** or **Tracing** | Each step as a span: which tool ran, with which inputs, and how long it took | Finding why a step is missing or wrong ([chapter 32](notes-supplier-disruption-response-agent.md)) |
| `tests/` in the project | The generated tests (4.7) | Adding your own cases |

- **The build summary:** after the build, Joule lists in the chat the files it created (data, engine, tools, `agent.py`, tests) and the test results, for example 50 of 50 passing with 87% code coverage, saved as `test_report.json` ([chapter 22](tutorial-joule-studio-spend-supplier-assistant.md)).
- **Traces has a *Logs* tab** next to it, and each step's details show its input as JSON, such as the agent's name.

![The Try tab of a generated agent: its answer above, the Traces panel below with the Traces and Logs tabs, Agent Run with a tool call and the step's input as JSON; on the right, Joule's build summary with the key files and the test results, 50/50 passing and 87% code coverage](images/joule-studio-spend-supplier-assistant/091-agent-response.png)
- When tests fail, the tool changes the code and tests again until the tests pass, then stops for you to try the agent.
- **Testing before you try it (as in class):** asked to *test the solution*, Joule first ran checks (structure tests 5 of 5 passed, the quota, the MCP translation files), deployed the agent, and then tested it.
- **A good preview answer doesn't prove the live connection.** Preview uses mock data; test once more against the real system after deployment.
- **n8n workflows** get their own automated tests on structure, server availability and the agent logic, with coverage scores (SAP Learning).

## 4.9 Deploying and running

```mermaid
flowchart LR
    B["Built and tested<br/>in Joule Studio"] -- "Deploy" --> R["SAP-managed runtime<br/>(Development)"]
    R --> J["Joule Work:<br/>Joule routes matching<br/>questions to the agent"]
    R --> M["Manage tab:<br/>status, usage,<br/>logs, versions"]
    R -. "risk-based approval,<br/>an owner per agent" .-> P["Production<br/>(not from Joule Studio)"]
    B -- "Actions → GitHub sync" --> G["Git repository"]
```

**Deploy**
- Choose **Deploy** in the top bar, pick the environment, and **Deploy** again. SAP's tutorials deploy to *Development*.
- The agent and its MCP servers go to SAP's managed runtime on the Business AI Platform. `specification/deploy_result.json` then holds the endpoint, the runtime ID and the time ([chapter 28](notes-financial-closing-advisor-agent.md)).
- In the CLI, the coding agent runs `jl solution validate` and deploys in a minute or two.
- **Or type `deploy` in the chat.** Joule then reports the result there: status, version, deployment time, the agent URL and example questions to ask the live agent ([chapter 22](tutorial-joule-studio-spend-supplier-assistant.md)).
- **In SAP's labs you often can't deploy:** the lab user lacks the right, and a deployed extension would change the agent for everyone ([chapter 36](notes-create-agent-extension.md)).

![The Deployment tab after a deployment: Deploy No. 1 to Development, Completed, with the agent still Building; on the right, Joule's summary, Deployment successful, with status, agent, version 1.0.0, deployment time and agent URL (blurred), and example questions for the live agent](images/studio2-deployment-chat-summary.png)

**The runtime**
- SAP: one managed environment runs agents, applications and workflows, with enterprise identity, security and compliance controls. Its diagram names **NVIDIA OpenShell** for secure isolation (SAP Learning).
- You don't provision it: it is part of the SAP-managed model (4.1).

**Reach it**
- **Try now** on the Deployment tab talks to the deployed agent over **A2A**; in the CLI, `jl a2a message "hi" --solution <id> --asset <agent>` does the same.
- **Users** reach it in Joule Work: Joule routes matching questions to it. An extension works when users call the SAP agent it extends.

**Run and govern it**
- The **Manage** tab shows the overview and deployment status, versions, and monitoring: runtime status, deployments, usage and audit logs.
- **Observability:** tracing, metrics and logging, to investigate issues and measure performance and business value (SAP Learning).
- **Production isn't deployed from Joule Studio.** SAP's model is risk-based production approval, with a responsible owner for each agent (SAP Learning).
- **SAP AI Agent Hub** is SAP's central place to discover, govern and manage the life cycle of agents; SAP's governance also covers models and MCP servers (SAP Learning; SAP AI chapter 1).
- **Git:** **Actions → GitHub sync** versions the generated code, so teams can review it like any other code.

## 4.10 Extending an SAP agent

- **Why:** SAP's agents are standard. An extension adds your rules and tools without changing SAP's agent, so SAP can keep updating it.
- **How to start:** Develop → **Agent Extension** → *Create* → *Agent Extension* → pick the SAP agent from the catalog, then give an extension name and intent.
- **Clean core:** an extension is a separate artifact. SAP's agent keeps its code, which you never see; Joule Studio generates the extension's configuration and instructions (SAP Learning).
- Once deployed, the extension works whenever users call the SAP agent in Joule Work.

**Three kinds of extension**
- In *Create Extension* you choose **Agent Extension**, **Agent Skill** or **Custom Data Fields** ([chapter 12](tutorial-joule-studio-agent-extension.md)).
- SAP's tutorials and course only show *Agent Extension*, the subject of the rest of this section.

**Extension points (SAP's tutorial)**

| Extension point | Use it for | Where | Who decides when it runs |
|---|---|---|---|
| **Instructions and context** | Company rules and domain knowledge added to the agent's prompt | Design tab → *Edit* under Instructions and Context | The agent applies them all the time |
| **MCP servers** | Extra tools the agent may call | Design tab → Extensions → MCP Servers → *Add Server* | The agent chooses whether and when to call a tool |
| **Hooks** | Logic that runs before (pre-hook) or after (post-hook) the agent, generated as an n8n workflow | Created from your intent; visible in the Solution tab | Nobody: it runs every time, before or after the agent |

**Hooks: pre and post**
- SAP: "Hooks allow you to introduce custom logic before or after an agent executes." They are the fixed steps around the agent.

| Hook | When it runs | SAP's examples |
|---|---|---|
| **Pre-hook** | Before the agent acts | Flag any journal entry line over €45, so the agent warns the user before the document is created ([chapter 36](notes-create-agent-extension.md)) |
| **Post-hook** | After the agent acts | Create a Task Center task for an unmatched invoice and notify the clerk ([chapter 12](tutorial-joule-studio-agent-extension.md)); write an HTML summary report after posting (chapter 36); add an executive summary to the agent's output (SAP Learning) |

- **Every hook in SAP's material is an n8n workflow;** SAP calls them "n8n hooks". A tenant without n8n can't build them, and Joule then proposes a smaller scope (chapter 36).
- **Not stated by SAP:** whether a pre-hook can stop the agent (its example only flags), or any other kind of hook.
- **Hook, tool or instruction?** A step that must always happen is a hook; an extra capability the agent may use is an MCP tool; a rule for how it decides is an instruction.

**SAP's worked example: the AP Invoice Agent**
- **Post-hook:** when an invoice cannot be matched, create a task in SAP Task Center and notify the responsible AP clerk.
- **Instruction:** always check tax on pending invoices with a tax-validation tool before recommending approval. Errors block approval, warnings allow it with a note.
- **MCP server:** add a server from the list, after checking its tools under *View Details*.
- Which points exist depends on the agent; the extension dialog shows them for the selected agent.

**As in class**

1. **Extension → Create** opens the **Agent Catalog**: SAP's prebuilt agents, each with a product tag (here *S4H PuC*), a version, its extension-point tags and **Add**. Filter by *Line of Business* or *Extension Points*.

![Agent Catalog, "Discover and extend prebuilt SAP AI agents to automate business processes across your enterprise": Search, Filters, A–Z, Line of Business and Extension Points; cards for Accounting Accruals Agent, Analytical Business Insights, Asset Accounting Anomaly, FI Consistency Agent, Financial Closing Assistant and Journal Entry Agent, each with S4H PuC, a version, the tag Instruction and Add](images/studio2-agent-catalog.png)

2. **Add** an agent to see its description and **Extension Points**. The Financial Closing Assistant offered only *Instruction*.
   - **One extension per agent at a time.** The dialog warned: "This agent has an existing extension. Deploying another extension on the same agent is not possible. The current extension solution must be un-deployed first."

![Financial Closing Assistant (Extended, V 1.0.0): the warning that the agent already has an extension and another can't be deployed until it is un-deployed, the Agent Description, and Extension Points with one tag, Instruction; Select Agent and Cancel](images/studio2-extension-points.png)

**The extension's life cycle**
- **What is generated:** `extension.yaml` with your configuration, plus `solution.yaml`, the specification and one workflow per hook. SAP's course example names its post-hook `executive-summary-post-hook`.
- **The Design tab** shows the three points: *Instructions and Context*, *Extensions* (MCP Servers) and *Hooks*.
- **Deploy** from *Manage*. Administrators manage an extension's deployment status and history, and undeploy it when it is no longer needed or must be replaced (SAP Learning).
- **One deployed extension per agent.** Undeploy the current one before deploying another (as in class, above).
- **Review after SAP updates the agent:** its extensions may need a compatibility check (SAP Learning).
- **It changes the agent for everyone** who uses it, so changes need governance and access control.

**Extend or build a new agent?**
- **Extend** when SAP's agent already covers most of the process and you need your rules, tools or follow-up steps. SAP keeps updating the agent underneath.
- **Build new** when no SAP agent covers the process, or the change is bigger than the extension points allow. Classic can't extend SAP's agents at all (4.12).

## 4.11 Business users and developers share the work

- SAP's tutorials: depending on your role, you may stop after the PRD or the specification, and hand it to another team.
- **The course's description of the split:**
  - Business users write the intent, then produce the PRD and the specification.
  - The project goes to a Git repository. A developer clones it into the editor of their choice and finishes it, with or without AI, then pushes it back.
- **SAP's version of the split** (SAP Learning):
  - Business users describe the problem and the outcome, review and refine the PRD, give feedback on previews, and confirm the result.
  - Developers refine the specification, build in Joule Studio, an IDE or the CLI, test, and deploy. Git is their shared base.
- So the most valuable business skill here is describing a process precisely: who does what, with which data, and how success is measured.
- **Who may build is a governance choice (trainer, Lecture 12):** SAP leaves it to the customer. One company lets every domain expert build and deploy after a review; another lets everyone draft up to the specification and a central team builds and deploys. Decide before agents multiply.

> [!WARNING]
> **⚠️ Mistakes travel downstream**
> - Each phase builds on the one before. A wrong goal in the intent becomes a wrong requirement, a wrong specification and wrong code.
> - Read the intent and the PRD before you let the tool continue, especially in Quick Create mode.

## 4.12 MCP servers, n8n workflows and classic skills

| Building block | What it is | When to use it |
|---|---|---|
| **MCP server** | Exposes tools (APIs, calculations) that an agent can choose to call | The agent decides which tool to call and when |
| **n8n workflow** | A fixed graph: do this, then that, branch on a condition | The order must be predictable, as in hooks and approvals |
| **Classic Joule skill** | A low-code flow in Joule Studio Classic | Existing Classic projects (chapter 3) |

- **Building your own MCP server without code:** SAP Integration Suite, step by step in 4.13a.
- n8n plays the same role as other workflow tools, such as SAP Build Process Automation or graph frameworks like LangGraph. MCP plays a different role: it supplies tools. The two work together.
- **Classic skills vs the new Studio** (the trainer's view, Lecture 13, Nov 2026):
  - A classic skill is a low-code wrapper around the API calls of an action project. The new Joule Studio has no such skill: it turns each API into a generated **MCP tool**, and the Python code uses real agent skills.
  - The main reason customers will prefer the new Studio is **extensions**: Classic only lets you use a standard agent as it is or build your own from scratch; the new Studio lets you extend SAP's agent (4.10).
  - SAP had given no migration path from Classic to the new Studio, so companies already live on Classic will run both side by side; new adopters start on the new Studio.
  - **What to learn as a functional consultant:** *context engineering* (the prompt plus the documents, graphs and data you give the agent) and **testing**: probe the generated agent with the edge cases your domain experience knows, and make it correct itself.

**n8n in Joule Studio** ([chapter 24](tutorial-joule-studio-n8n-workflow-create.md))
- **Change a workflow by intent:** describe the change, for example "add an SAP Task Center node to send approvals to the manager", and Joule edits the workflow.
- **SAP nodes on the canvas:** the *SAP Agent* node starts an AI agent from another solution; the *SAP Task Center* node adds a person's approval. Test with **Execute workflow**.

## 4.13 n8n in practice: a local lab with SAP AI Core

*As in class (Lecture 18, 6 Dec 2026). The n8n tile was still "Coming Soon" in the course's practice system (4.3), so the class ran n8n on a laptop, with SAP AI Core's models behind it.*

```mermaid
flowchart LR
    N["n8n<br/>localhost:5678"] -- "REST calls" --> S["Mock S/4HANA API<br/>localhost:4004"]
    N -- "AI nodes:<br/>OpenAI-style calls" --> L["LiteLLM proxy<br/>localhost:4000"]
    L -- "service key<br/>(OAuth)" --> A["SAP AI Core<br/>generative AI hub"]
```

**Why a proxy?**
- n8n's AI nodes want a base URL and an API key. SAP AI Core gives a service key (OAuth client credentials) instead.
- **LiteLLM** bridges the two. Its SAP provider (`sap/…`) signs in with the service key, and its proxy offers the models listed in `litellm.config.yaml` under simple names (LiteLLM docs, read 7 Dec 2026).
- Only listed models work: in class, `gpt-5.2` failed until it was added to the list.

**Set it up (as in class)**

1. Install **Node.js 24 or later** (the course project requires it; in class, 22 failed with a version error) and **Git**. On Windows, `winget install OpenJS.NodeJS.LTS` updates Node.js.
2. Clone the course repository (VS Code: *File → New Window → Clone Git Repository*), then run in the VS Code terminal:

```bash
npm ci                # installs the pinned n8n from package.json, like uv sync
npm run setup         # creates .env and imports the demo workflows
npm run llm:install   # workflow 4 only: a .venv with LiteLLM (needs Python 3.11+ or uv)
npm start             # n8n on localhost:5678 and the mock S/4HANA API on localhost:4004
npm run llm           # second terminal, workflow 4 only: LiteLLM on localhost:4000
```

- **Windows:** run these in *Command Prompt*, not PowerShell; most install errors in class came from PowerShell.
- **Close any other n8n first.** A global install (`npm install -g n8n`, the video's route) runs on the same port, 5678, so `npm start` fails with *port already in use*. The project's own local n8n is the one the scripts wire to LiteLLM and the mock API (trainer).
- You write no JavaScript: Node.js is only the package manager that runs n8n, instead of a Docker setup (trainer).
- **The service key:** save it as `key.json` next to `package.json` (the repo ignores it in Git). In a subfolder it gives *no AI Core credential found*; unsaved, *Unexpected end of JSON input*.
- Open `localhost:5678` and create the local owner account.
- **n8n's own log in class:** its npm package is deprecated since v3, and the 2.x line gets only security fixes; n8n points to its Docker image instead.
- For other errors, paste the message or a screenshot into an AI assistant; that solved most cases in class (trainer).
- **n8n's assistant (Get Started):** it wants an AI provider. Choose the self-hosted, OpenAI-compatible option with LiteLLM's URL plus `/v1`, the key from `.env` and a model from `litellm.config.yaml`; or close the dialog, the workflows don't need it.

![VS Code with the course project (the folders aicore-handson, outbox, scripts and workflows with five JSON files, plus .env, key.json, litellm.config.yaml and package.json) and n8n in its browser pane: Personal → Workflows lists My workflow, 04 - AI agent explains a blocked invoice, 03 - Approve before release (human in the loop), 02 - Invoice exception triage (3-way match), 01 - Blocked invoice report and 00 - Error handler (writes error report), Published (the user name and project ID pixelated)](images/n8n-workflows-overview.png)

**n8n in five points**
- A **workflow** is a graph of **nodes**, stored as JSON: export it, or import JSON that you or an AI wrote. The course repo keeps its workflows as JSON files.
- Every workflow starts with a **trigger**: manual, an app event, a schedule, a webhook, a form, another workflow or a chat message. One workflow can have several.
- After the trigger come AI, app-action, data-transformation, flow, core and human-review nodes.
- **Execute step** runs one node and shows its input and output as a table, JSON or schema.
- Logins live in n8n's **credentials**, never typed into a node (a note in the course workflow).
- The community edition has no SAP nodes, only the general ones (OpenAI, Anthropic, Gemini, Telegram, Slack, Gmail and the rest); Joule Studio's n8n will add SAP nodes (trainer).

![A new workflow, What triggers this workflow?: Trigger manually, On app event, On a schedule, On webhook call, On form submission, When executed by another workflow, On chat message, and Other ways (workflow errors, file changes)](images/n8n-trigger-types.png)

![After a manual trigger, What happens next?: AI, Action in an app, Data transformation, Flow, Core (run code, HTTP requests, webhooks), Human review (approval via Slack or Telegram before tool calls) and Add another trigger](images/n8n-next-node-types.png)

**The four demo workflows**

| Workflow | Trigger | What it does | AI? |
|---|---|---|---|
| 1 Blocked invoice report | Manual; every weekday 07:00 | Reads blocked invoices from S/4HANA, splits them into items, keeps and renames fields, sorts by amount, then writes a CSV and a summary email to an outbox folder | No |
| 2 Invoice exception triage | Manual | Fetches each invoice's PO item and goods receipts, runs a three-way match, routes each cause to an owner and writes a CSV | No |
| 3 Approve before release | Form | Checks the invoice is blocked, emails an approval request, waits, then releases it in S/4HANA or sends a rejection | No |
| 4 AI agent explains a blocked invoice | Chat message | An AI Agent node answers "why is this invoice blocked?" with S/4HANA tools | Yes |

![01 - Blocked invoice report: Run manually and Every weekday 07:00 → Get blocked invoices (S/4) → Split into items → Keep useful fields → Sort by amount, then Build CSV → Save CSV to outbox, and Totals → Write the email → Email to file → Save email to outbox; sticky notes explain the triggers, the S/4HANA call ($filter=PaymentBlockingReason eq 'X', login from a credential), shaping the data and the two outputs](images/n8n-blocked-invoices.png)

- **Three-way match:** the purchase order (what we ordered, at what price), the goods receipt (what arrived) and the invoice (what we are billed). The course's Code node allows a 5% price variance, "like the tolerance key PP in OMR6".
  - In class: PO price 18 against invoice price 19.8 is a 10% variance, so the invoice stays blocked. Price causes go to the buyer; a quantity gap (500 ordered, 400 received) goes to the warehouse.
- SAP's own version, with an SAP agent and SAP Task Center, is in [notes 37](notes-invoice-exception-agent-n8n.md).

![The 3-way match Code node (JavaScript, run once for each item): it reads the invoice, the PO item and the goods receipts, sets PRICE_TOLERANCE_PCT = 5 ("like the tolerance key PP in OMR6") and computes the price variance; input: goods receipts from the mock API; output: 13 rows with Invoice, Supplier, PurchaseOrder, Material, POPrice and InvoicePrice, such as PO price 18 against invoice price 19.8](images/n8n-three-way-match.png)

- **Workflow 1's two branches (trainer):** the CSV and mail go to the person who works the invoices, so the report is in their inbox before they start. The totals branch is for escalation: above one amount notify a manager, above a higher one someone else.
- **Human in the loop (workflow 3):** a *Wait* node pauses the run, for hours or days, until the approver clicks Approve or Reject in the email.

![The test form Request release of a blocked supplier invoice ("Accounts payable will review your request"): Supplier invoice, Your email (pixelated) and Why should it be released? ("the cost of goods have increased, please accept the revised price"), with Submit; behind it, the Release request form node listening for a test submission](images/n8n-release-form.png)

![03 - Approve before release (human in the loop): Release request form → Get invoice (S/4) → Blocked for payment?; if yes, Approval request email → Approval email to file → Save approval email → Wait for approver → Approved? → Release invoice (S/4) → Released email, or Rejected email; if no, Not blocked email; every email goes to a file in the outbox](images/n8n-approval-workflow.png)

**The AI Agent node (workflow 4)**
- **Prompt:** an accounts-payable assistant for S/4HANA that uses its tools, never invents data and says when a tool returns nothing.
- **Chat model:** SAP AI Core through LiteLLM (`gpt-5-mini`). **Memory:** the last 10 messages; more memory keeps context but sends more tokens with every call.
- **Tools:** four HTTP calls to the S/4HANA API: invoice, PO item, goods receipts, supplier. MCP tools attach the same way.
- The class run stopped on a proxy connection error, so no answer was shown.
- **Why AI here (trainer):** workflows 2 and 3 know five causes; an invoice can be blocked for a thousand, and the model reasons over whatever the tools return. This agent only answers. Add nodes after it, say release invoices below an amount when the supplier's reason holds, and it becomes autonomous.

![04 - AI agent explains a blocked invoice: Chat → AP assistant (AI Agent), with the Chat Model SAP AI Core model, Memory, and the tools Get … invoice, Get PO item, Get goods receipts and Get supplier, each an HTTP call to the mock API; the chat panel holds the question "Why is invoice 5105600302 blocked?" (the session ID pixelated)](images/n8n-ai-agent-workflow.png)

![The AP assistant (AI Agent) node: Source for Prompt "Connected Chat Trigger Node", Prompt {{ $json.chatInput }} ("Why is invoice 5105600302 blocked?"), Require Specific Output Format and Enable Fallback Model off, and the end of the System Message: say who should act (buyer, warehouse or AP), draft a short, polite email to the supplier if asked, keep answers short and use the SAP field names in brackets once](images/n8n-ai-agent-settings.png)

**When n8n, when a Joule agent? (trainer)**
- **Plain process automation** (if this, then that) is n8n's job. Most n8n workflows in Joule Studio will be of this kind.
- **AI in the loop on SAP data:** build a Joule agent. An AI node in n8n is mainly for steps outside SAP.
- **You check, you don't draw.** Joule Studio, n8n's assistant or a coding assistant generates the workflow from your intent; the trainer generated the course's workflows that way.
  - Open each node and check its input, output and rules, for example that the 5% tolerance is really there.
- **Data:** a self-hosted n8n keeps data inside the company, except what AI nodes send to a model. Companies run it on their own cloud VM, or use n8n's cloud.
  - A model reached through SAP AI Core counts as inside, under SAP's compliance; a provider's direct API key doesn't (trainer).
- **Citizen developers (trainer):** automate one repetitive task of your own, get colleagues' feedback, then make it productive. Complex workflows stop at the PRD or specification and go to an n8n team (4.11).
- **In the new Joule Studio,** pick the **n8n** tile or say "n8n workflow" in the intent; otherwise it may generate code instead. SAP Build Process Automation stays a separate product.
  - The n8n editor is built into Joule Studio as a visual editor with fewer features than the full product. SAP's only n8n tutorial so far is an IT-ticket triage on developers.sap.com, and some beta tenants don't have n8n enabled yet (trainer, 6 Dec 2026).

## 4.13a An MCP server from SAP Integration Suite (as in class, Lecture 20)

*As in class (Lecture 20, 13 Dec 2026): the trainer turned a purchase-order API into an MCP server in SAP Integration Suite and published it in SAP Developer Hub. Steps checked against SAP's tutorial and SAP Help on 15 Dec 2026.*

**When you build one (trainer)**
- **Standard scenarios:** SAP ships the tools; you build nothing. The trainer expects a registry of SAP's standard MCP servers to appear in Integration Suite.
- **Custom process, low-code:** the new Joule Studio generates and deploys its own MCP servers (4.12).
- **Custom process, pro-code:** build the MCP server in Integration Suite. SAP prefers it to your own Python or JavaScript wrapper, and it needs no code.
- **Data products** in SAP Business Data Cloud need no MCP server: Joule reaches them through the formation and the Delta Sharing protocol.

```mermaid
flowchart LR
    S["API spec<br/>JSON, YAML, EDMX"] --> A["API artifact<br/>on Integration Cell"]
    A --> M["MCP Server artifact<br/>one tool per endpoint"]
    M --> G["Deployed MCP URL<br/>behind the MCP gateway"]
    G --> P["Developer Hub<br/>product"]
    P --> SUB["Subscription<br/>key, secret, token URL"]
    SUB --> C["MCP client: Joule Work,<br/>Joule Studio Classic,<br/>coding agents"]
```

**Before you start**
- **Plan:** an Integration Suite plan with the Integration Cell runtime: Enhanced, Premium, Trial or Free tier (SAP Help). The class said Standard doesn't have it; the BTP trial was down during the course.
- **An API:**
  - SAP's, from SAP Business Accelerator Hub (`api.sap.com`), downloaded as JSON, YAML or EDMX
  - or your own, or a third party's (SAP's tutorials use ServiceNow and Shopify)
- **S/4HANA side (an admin's job):** a communication arrangement for the scenario, here purchase-order integration, with an inbound communication user.
  - The Hub's API reference gives only the paths, such as `/PurchaseOrder`; the base URL is your tenant's.
- **BTP destination** in the Integration Suite subaccount:
  - the S/4HANA base URL only, and basic authentication with the communication user
  - the label `IntegrationCell.Include` = `true` (SAP's tutorial; the trainer called it "integration cell included"). Without it the destination is missing from the API wizard.
- An on-premise backend also needs Cloud Connector.

**Step 1: package and API**
1. **Design → Integrations and APIs →** create a package (class: *test po demo*). A package holds several artifacts: APIs, MCP servers and others.
2. **Artifacts → Add → API.** Runtime profile: **Integration Cell**.
   - The trainer set it against the classic Cloud Integration runtime. SAP Help lists two runtimes for this: Integration Cell (SAP-managed) and Edge Integration Cell (customer-managed, for hybrid setups).
3. **Upload** the spec. Then fill in the target (your destination), the relative URL after the base (for OData usually `/sap/opu/odata/...`), name, ID, service type and API base path.

    ![Integration Suite, Add API, step 3 Provide API Details: an uploaded purchase-order EDMX, Destination as target, service type OData and runtime profile Integration Cell](images/is-add-api-from-spec.png)

4. **Add and Open in API Designer** lists every endpoint in the file, about 96 for purchase orders (GET, POST, PATCH, DELETE). Delete the ones you don't need: each endpoint left becomes a tool.

**Step 2: allow MCP, then deploy the API**
- **Policies → Authorization → Policy Settings → Trust Upstream MCP Authorization** (in edit mode).
  - Off by default. When on, authorization runs once at the MCP layer and the API's own check is skipped (SAP Help).
  - Authorization type stays *OAuth Scope or Developer Key*, scope `API.invoke`.

    ![The API's policy model (Client, Authentication, Authorization, Request Reply, Target) with the Authorization policy settings: OAuth Scope or Developer Key, scope API.invoke, and the Trust Upstream MCP Authorization checkbox (API URL blurred)](images/is-api-policy-trust-upstream-mcp.png)

- **Deploy.** The API URL is the Integration Suite host plus your base path.
- **In class the toast said "deployed" while the status stayed *Not Deployed*.** Check **Monitor → Integrations and APIs**; the trainer found SAP's new AI tools give little feedback when something fails.
- If the integration team already runs the API, reuse it and skip to step 3.

**Step 3: the MCP server**
- **Edit → Artifacts → Add → MCP Server.** Four source types:

| Source type | Use it for |
|---|---|
| **API** | An API managed in your Integration Suite tenant, as above |
| **HTTP Endpoint with OpenAPI Specification** | An API hosted elsewhere, for example ServiceNow's |
| **RFC** | Older ABAP backends: RFC operations become tools |
| **Remote MCP Servers** | A vendor's hosted MCP server; it must use Streamable HTTP (SAP Help) |

![Add MCP Server, Select Source Type: API, HTTP Endpoint with OpenAPI Specification, RFC and Remote MCP Servers](images/is-add-mcp-server-source.png)

- S/4HANA APIs go through the **API** source, not the HTTP one (trainer).
- **Remote servers** from Canva, Figma, Notion or Stripe could go straight into a client. SAP still recommends registering them here, so the company governs every MCP server and API in one place (trainer).
- Give a name, an ID and a path. The overview shows the **MCP URL**: the Integration Suite host plus your path. Deploy it.
- Calling the URL without credentials returns an authentication error. That only proves it is reachable.

![A package holding two artifacts: the purchase-order API (type API, Draft) and its MCP server (type MCP Server, version 1.0.1); a user's email blurred](images/is-package-api-and-mcp-server.png)

**Step 4: publish it in SAP Developer Hub**
- Developer Hub belongs to API Management in Integration Suite; the trainer found it already connected on every tenant he used.
- **Admin Center → Content → Business Systems →** your Integration Suite **→ AI Artifacts →** the MCP server. *Tools* lists one tool per endpoint, with input and output schemas.

    ![Developer Hub, business system integration-suite-ap10, AI Artifacts: the MCP server's Tools tab with 5 tools; get_PurchaseOrder and its input schema (top, skip, filter, count)](images/devhub-mcp-server-tools.png)

- **Create Product:** name, ID, short text, and a description that colleagues will understand. Then **Publish**.

    ![Create Product: name PO Final, ID PO_Final, description editor, one selected AI artifact, and Save as Draft or Publish](images/devhub-create-product.png)

- Published products appear under **Admin Center → Content → Products**, so other teams reuse them instead of rebuilding.

**Step 5: subscribe**
- Find the product → **Subscribe → Create New Subscription**: say what it is for, and whether it is for you or someone else.
- Wait a few minutes and refresh. The **Overview** then shows the **Token URL, Key and Secret**.
- *Associated subscriptions* shows who uses the product, which gives central governance.
- **Developer Hub is the managed way to get credentials (trainer).** Older blogs fetched a token directly; then nobody knows who uses the server.

**Step 6: use it**

| Client | How | Who gets it |
|---|---|---|
| Joule Work desktop | **Extensions → New → Add Connector:** a name, the **MCP URL** (not the token URL; Joule works that out), then the key and secret. A green mark means connected, and the tools are listed. Switch the connector on inside a conversation. | Only that user |
| Joule Studio Classic | A destination in the SAP Build Process Automation subaccount with the MCP URL, token URL, key and secret; then add it as an MCP server under the agent's tools (trainer; not tried in class) | Everyone who gets the agent |
| Coding agents, MCP Inspector | Streamable HTTP, with a Bearer token from the token URL. SAP's tutorial tests this way with MCP Inspector. | The developer |

- SAP Help lists the connector's authentication modes: Bearer Token, API Key, OAuth with Dynamic Client Registration (PKCE), and OAuth Manual (PKCE). The key and secret go into the manual OAuth mode.
- Each connector points at one MCP URL, so dev, test and production each need their own.

**Agent or raw MCP server? (trainer)**
- An MCP server is a utensil; an agent is a dish someone has cooked: tested instructions around a set of tools.
- With only the connector, the user steers step by step: "get the open AR items", then "compare them with the invoices".
  - An agent runs the whole workflow from one line, such as "clear this AR open item".
- The expected path: users start with packaged agents, then add their own connectors and skills.
  - In Joule Work, "Turn this conversation into a reusable skill" saves a personal skill (SAP Help).
  - The trainer said such a skill gets a slash command. SAP Help says it starts automatically or when you name it.

**Behind the scenes (trainer)**
- **MCP gateway:** the entry point that checks the token before the agent may use the server. The runtime itself is the Integration Cell (the trainer corrected himself here).
  - It has no UI of its own; monitor in Integration Suite.
  - SAP Help: the MCP Server capability runs through the MCP gateway, generally available since July 2026.
- **ORD IDs** (Open Resource Discovery): a purchase order can exist as a data product, an API and an MCP server, all described alike. A unique ID per resource keeps the agent from mixing them up.
  - SAP Help (Joule Studio): an MCP server that Joule Studio generates is a description file, not a running server. At runtime the **Agent Gateway** finds it by its ORD ID, turns the tool call into the API call and returns the result.
- **Agent gateway**, in the trainer's picture: one catalogue that Joule consults, holding the MCP servers, tools, data products, the knowledge graph and grounding sources.
- **Joule's built-in rules:** a large system skill tells Joule what to check first (enterprise context, then SAP's knowledge graph, then data products) and to generate a custom MCP server instead of calling an API directly.
  - You see parts of it in Develop's side panel, when Joule copies template `SKILL.md` and instruction files into your project.
  - To learn what Joule did, ask it in Joule Work to explain in technical terms what it called.

## 4.14 Added by Claude, not from the sources

- **Keep intent, PRD and specification in Git and review changes like code.** They are now the real source of the agent; a pull request on the PRD is cheaper than a bug in production.
- **Add your own test cases.** Generated tests check what the tool understood. Add cases from real data, edge cases, and every action that changes data.
- **Review generated MCP servers like any integration.** Check which backend user they call with, what they can change, and how they log.

## 4.15 Interview corner

**What interviewers listen for:** the phase order and what each phase produces, a realistic view of who reviews what, and the right extension point for a change.

### 🟢 Basic

<details class="qa"><summary>1. Where do you build agents in the new Joule Studio?</summary>

- In Joule Work, in the Develop area; you need a developer role to see it
- You choose Agent, Agent Extension or an n8n workflow, and describe the goal in an intent statement
- *Stronger answer:* explain Quick Create, and that the C_JSD exam tests this Studio

</details>

<details class="qa"><summary>2. What are the phases of intent-based development?</summary>

- Intent, requirements (PRD), specification, solution, testing, deployment
- Each phase produces a document or artifact you can review and edit
- *Stronger answer:* mention the fit-gap and intent fit in the intent phase, and that tests loop back to the solution

</details>

<details class="qa"><summary>3. What does intent fit mean?</summary>

- How closely the proposed solution matches your requirement, based on standard SAP content found
- The fit-gap shows which needs standard APIs meet and which must be built
- *Stronger answer:* add that the tool uses SAP Knowledge Graph, SAP LeanIX and SAP Domain Models to find that content

</details>

<details class="qa"><summary>4. What does each choice in Joule Studio produce?</summary>

- Agent: a generated Python agent that speaks A2A, with MCP servers and tests
- Agent Extension: an `extension.yaml` on top of an SAP agent; its hooks are n8n workflows
- n8n Workflow: a workflow graph; Data Product: a data product definition in SAP Business Data Cloud
- *Stronger answer:* add that the agent itself is never n8n, and that a solution groups assets listed in `solution.yaml`

</details>

### 🟡 Intermediate

<details class="qa"><summary>5. When would you extend an SAP agent instead of building a new one?</summary>

- When SAP's agent already covers most of the process and you need your rules, tools or follow-up steps
- Extensions keep SAP's agent intact, so SAP updates still arrive
- *Stronger answer:* name the extension points (instructions and context, MCP servers, pre- and post-hooks) and pick one for an example

</details>

<details class="qa"><summary>6. Why does the generated code use MCP servers instead of calling APIs directly?</summary>

- SAP's guideline files tell the tool to wrap APIs in MCP servers
- The agent then gets clear, described tools, and the same server can serve other agents
- *Stronger answer:* add that this replaces classic Joule skills, and that each server needs a security review

</details>

<details class="qa"><summary>7. How do business users and developers split the work?</summary>

- Business users own the intent, the PRD and often the specification
- Developers take the project from Git and finish, test and harden it
- *Stronger answer:* stress reviewing the intent and PRD early, because errors travel downstream

</details>

<details class="qa"><summary>8. Pre-hook, post-hook, MCP tool or instruction: which do you use when?</summary>

- A step that must always run before the agent acts: pre-hook (for example, flag amounts over a limit)
- A step that must always follow: post-hook (a task, a notification, a report)
- An extra capability the agent may choose to use: MCP tool; a rule for how it decides: instruction
- *Stronger answer:* note that SAP's hooks are n8n workflows, and that which points exist depends on the agent

</details>

### 🔴 Senior

<details class="qa"><summary>9. A customer wants every unmatched invoice to create a task for a clerk. How do you build it?</summary>

- Extend SAP's AP Invoice Agent with a post-hook n8n workflow that creates the SAP Task Center task and notifies the clerk
- Add an instruction for the matching rules, and test with unmatched and borderline invoices
- *Stronger answer:* explain why a hook (fixed order) fits better than a new MCP tool (agent's choice) for a must-happen step

</details>

<details class="qa"><summary>10. How would you govern agents built with intent-based development across a company?</summary>

- Keep intent, PRD and specification in Git; review them like code; require your own test cases
- Review generated MCP servers for permissions and logging; deploy through controlled environments
- *Stronger answer:* register agents in SAP AI Agent Hub (SAP AI chapter 1) and track AI-unit use per agent (chapter 2)

</details>

<details class="qa"><summary>11. The agent answers well in Preview but fails after deployment. Where do you look?</summary>

- Preview runs on mock data, so check the live connection: destinations or formations, and whether the APIs are registered on the tenant
- Open Traces or Tracing to see which tool call failed, with which inputs
- *Stronger answer:* compare the specification's APIs with the allowed list, and add a test against real data before the next deployment

</details>

> [!TIP]
> **🧩 Design question: a delivery-status assistant for sales reps**
> - Write the intent statement: users, tasks, data, outputs and two example requests.
> - Predict the fit-gap: which needs have standard SAP APIs, and which must be built?
> - Which parts belong in an MCP server, and which in an n8n workflow?

## Cheat sheet

| Topic | Key points |
|---|---|
| Where | Joule Work → Develop (developer role); also Conversations and Spaces; or the `jl` CLI |
| Create | Agent · Agent Extension · n8n workflow · Data Product · Application; Quick Create skips most questions |
| What you get | Agent: Python A2A agent, MCP servers, tests · Extension: `extension.yaml`, hooks as n8n · n8n: a workflow |
| Phases | Intent → requirements (PRD) → specification → solution → testing → deployment |
| Intent | Reference Business Architecture, Knowledge Graph, Domain Models, LeanIX, Signavio; fit-gap; intent fit |
| Code | Follows SAP guideline files; APIs wrapped in MCP servers; no classic skills; model via `@agent_model` |
| Test | Testing tab, Try or Preview (mock data), Traces |
| Deploy | Development on SAP's managed runtime; *Try now* via A2A; Manage tab; production through approval, not from Studio |
| Extension points | Instructions and context · MCP servers · pre- and post-hooks (n8n) |

**Create checklist**
1. Intent: problem, users, value, scope and example requests; Quick Create only if it is all clear.
2. Read the intent document: goals, recommended solution, fit-gap.
3. Review the PRD with the business; check the specification's APIs against your tenant.
4. Build, then read the generated project: `solution.yaml`, `agent.py`, the MCP servers, the tests.
5. Test: every test passes, Preview behaves, Traces look right; add your own edge cases.
6. Deploy to Development, try it over A2A, monitor it under Manage; production goes through approval.

**Extend checklist**
1. Find the agent in the Agent Catalog and read its extension points.
2. Intent: name the agent and the point (instruction, MCP tool, pre- or post-hook).
3. Review the PRD: SAP's standard behaviour must stay intact.
4. Check the Design tab: instructions, MCP servers, hooks.
5. Deploy from Manage, if no other extension is deployed on that agent; test with real cases.
6. Re-check the extension whenever SAP updates the agent.

## Recap

- The new Joule Studio is Joule Work's Develop area; it is still pre-release
- You describe intent; it writes requirements, a specification, code and tests, and can deploy to BTP
- An Agent becomes a Python A2A agent with MCP servers; an extension becomes `extension.yaml`, its hooks n8n workflows
- The intent phase finds standard SAP content and reports the gaps and the intent fit
- Testing runs on mock data first; Traces show each tool call
- Deployments go to Development on SAP's managed runtime; production needs approval and an owner
- Business users can stop after the PRD or specification; developers continue from Git
- Extensions add instructions, MCP servers or hooks to SAP's agents without changing them
- MCP servers give an agent tools; n8n workflows fix the order of steps

## 🧪 Try it hands-on

*Added by Claude: SAP's own tutorials in this book that let you try what this chapter teaches.*

- **Start here:** [Build an HR assistant](tutorial-joule-studio-hr-assistant.md), then [Extend SAP's AP Invoice Agent](tutorial-joule-studio-agent-extension.md)
- **Finance:** [FI collection email assistant](tutorial-joule-studio-fi-collection-assistant.md), [FI collection workbench](tutorial-joule-studio-fi-collection-workbench.md), [balance confirmations](notes-balance-confirmation-agent.md), [budget variances](notes-budget-variance-agent.md)
- **Financial close (the C_JSD agent):** [draft the intent in Joule Work](notes-joule-work-financial-close-intent.md) → [closing advisor agent](notes-financial-closing-advisor-agent.md) → [extend a standard agent](notes-create-agent-extension.md)
- **Supply chain and procurement:** [supplier risk](tutorial-joule-studio-spend-supplier-assistant.md), [equipment troubleshooting](tutorial-joule-studio-scm-equipment-assistant.md), [cable rolls](notes-cable-roll-optimizer-agent.md), [demand spikes](notes-demand-spike-agent.md), [supplier disruption (CLI)](notes-supplier-disruption-response-agent.md), [supplier performance](notes-supplier-performance-assistant-agent.md)
- **Sales and HR:** [assistant for sales reps](tutorial-joule-studio-cx-agent-create.md), [discount decisions](notes-ai-sales-assistant-agent.md), [performance and goals](notes-performance-goals-recommendations-agent.md)
- **Workflows and data:** [IT incident triage with n8n](tutorial-joule-studio-n8n-workflow-create.md), [invoice exceptions with n8n](notes-invoice-exception-agent-n8n.md), [billing completeness data product](tutorial-joule-studio-bdc-agent-create.md)
- Pages titled "Tutorial notes" are my own-words notes with screen maps and links to SAP's step screens.

## Practice

1. Write an intent statement for an agent that answers "where is my order?" for sales reps, with two example requests.
2. Add two needs to the fit-gap snippet, one standard and one gap, and see how the score changes.
3. Pick an SAP agent from Discovery Center (chapter 2). Name one change for each extension point.
4. If you have access to a Joule Studio system, follow SAP's *HR Onboarding Assistant* tutorial and note what each phase produced.
5. Pick an SAP agent in the Agent Catalog. For four changes you would want, decide whether each is an instruction, an MCP tool, a pre-hook or a post-hook.

## How this chapter was checked

- **Lecture 19 recording (BT204, 12 Dec 2026):** captions 3:14 to 3:20 read in full: SAP-managed Joule, the two tenants, agentic skills (4.1, 4.6). No frames.
- **Lecture 20 recording (BT205, 13 Dec 2026):** captions 0:00 to 3:25 read in full; the MCP part (0:00 to 0:25 and 2:11 to 3:25) is 4.13a.
  - 6 frames at 1080p: 2:22:20, 2:26:20, 2:29:20, 2:36:20, 2:40:20 and 2:41:20. Cropped to the app below the browser bar; pixelated: the API URL, a user's email and the Developer Hub user ID.
  - Checked on 15 Dec 2026: SAP's tutorials *Create an MCP Server for Enterprise AI Agents* and *MCP gateway* (ServiceNow), and SAP Help on runtime profiles, the authorization policy, MCP server sources, Developer Hub products and subscriptions, the MCP gateway, Joule Work connectors and skills, and ORD IDs.
  - Corrected against SAP: the destination label's name, the two runtimes, and the slash command for personal skills (see the text).
- **Lecture 10 recordings:**
  - Part B (BT022) read in full: the certification, the live build of an agent and an extension in the new Joule Studio, and questions
  - Part A (BT021) read in full; it ends when the hands-on exercise began, which was not recorded
  - **Review (8 Dec 2026), at your request:** Lecture 12 (BT025) captions 2:36 to 2:40 read: the citizen-versus-pro-code governance answer, added to 4.4 (now 4.11).
  - **Review (8 Dec 2026), at your request:** Part B re-read in full against this chapter. Added the trainer's two-assistant routine for the intent (4.7, now in 4.5); the on-premise answer went to SAP AI 1.7. The 8 frames are already 1,300 wide; none recaptured.
- **Read in full on 21 Nov 2026:** SAP Developer Center tutorials *Use Joule Studio to Create an HR Onboarding Assistant* and *Use Joule Studio to Extend the AP Invoice Agent using Agent Extensions*.
- **Not used, by your decision:** the C_JSD practice-task file and the *Early access – Joule Studio 2* document from the course Drive.
- **Screenshots (29 Nov 2026):** 8 frames from the Part B recording at 1080p: 39:52 and 40:12 (now 4.3); 44:35, 47:40 and 55:02 (now 4.5 and 4.6); 52:38 (now 4.6); 1:06:44 and 1:07:00 (now 4.10).
  - The demo ran in the course's C_JSD practice system, so all text from the practice task is pixelated: solution and agent names, the pasted request, generated document text, and task-specific API and MCP names.
  - Also pixelated: the practice user ID, avatars and people's initials.
  - Details taken from the screen: the *Extension* tile's description, the fit-gap columns, the five guideline files, the `/.well-known/agent.json` check, the checks before testing, and the one-extension-per-agent warning.
- **Run with Python 3.12, standard library only:** the fit-gap snippet prints the output shown.
- **Moved here on 8 Dec 2026** (4.5a, now in 4.7), from the SAP AI book's removed chapter *SAP AI certifications, roles and staying current*: the instructor's library list (course Drive, read in full) and the Pydantic snippet. The snippet was run with Python 3 and Pydantic 2.13 and prints the valid record and "2 errors". `deepagents` was web-checked on PyPI.
- **Rewritten on 12 Dec 2026, at your request,** as the one concept chapter for the new Joule Studio, centred on creating and extending:
  - **Renumbered:** 4.2 → 4.3, 4.3 → 4.4 (its intent, fit-gap and PRD parts → 4.5 and 4.6), 4.4 → 4.11, 4.5 → 4.6, 4.5a → 4.7, 4.6 → 4.10, 4.7 → 4.5, 4.8 → 4.12, 4.8a → 4.13, 4.9 → 4.14, 4.10 → 4.15. Pointers in chapters 11 and 12 and the master were updated with it.
  - **New:** 4.2 (web or CLI), *What each choice produces* (4.3), the Quick Create table (4.4), and new parts of 4.5 to 4.10, three interview questions, and the create and extend checklists.
  - **Sources of the new parts:** SAP Learning's seven *Introducing Joule Studio* lessons, read in full on 12 Dec 2026; and this book's chapters 11, 12, 23, 25, 28, 29, 32, 36 and 37, each built from SAP's tutorials.
  - **Your 37 highlights in this chapter** were kept word for word, moved only as whole sentences. One pointer inside a highlighted table row changed from 4.6 to 4.10.
  - **Added on 12 Dec 2026, from chapters 23 to 27, 30 and 34 (which you skip):** *Design patterns from SAP's agent labs* (4.7), data products (4.3), the intent-analysis skill and the Idea Board screenshot (4.5), the Code-tab screenshot (4.7), and n8n by intent and SAP nodes (4.12); both screenshots with the initials blurred.
  - **Added on 12 Dec 2026, from chapter 22 (which you skip):** deploying by typing `deploy`, the build summary with test results, the *Logs* tab, and two of its screenshots (the agent URL blurred), in 4.8 and 4.9.
  - **Added on 12 Dec 2026, from chapter 21 (which you skip):** the corrected *Application* row and *One intent, several assets* in 4.3, with three of its screenshots (initials blurred in one).
  - **Added on 12 Dec 2026, from chapters 19 and 20 (which you skip):** the PRD's *Solution Architecture* section (4.6), starting from the home input box (4.4), SAP's example answers to the clarifying questions (4.5), and three of chapter 20's screenshots, with the demo user's name and initials blurred.
  - **Not confirmed by any SAP source read:** whether hooks can be anything other than n8n, and whether a pre-hook can stop the agent. The text says so where it matters.
- **Not checked:**
  - how SAP computes intent fit
  - the Git hand-over for business users, which the course described as a coming update
- **Lecture 18 recording (BT195, 6 Dec 2026):** captions 0:00 to 3:24 read in full; the break, about 1:20 to 1:48, went on learners' installs. Source of 4.8a (now 4.13).
  - **Review (8 Dec 2026), at your request:** re-read in full against this chapter. Added the trainer's notes on formations (4.1), the port clash and n8n's assistant, the missing SAP nodes, workflow 1's branches, why AI in workflow 4, AI Core as inside, citizen developers and the built-in editor (4.8a, now 4.13). The 9 frames are already 1,300 wide.
  - 9 frames at 1080p: 2:08:30, 2:14:30, 2:16:30, 2:44:30, 2:53:30, 2:56:30, 3:01:30, 3:02:30 and 3:18:40 (4.8a, now 4.13). Pixelated: the trainer's name and email, local project and chat session IDs, and avatars.
  - Not shown: learners' screens during the installs, the AI Core key shared in the class chat, and the trainer's email.
  - Read on 7 Dec 2026: the course repository's `package.json` and README (Node.js 24 or later, n8n 2.50.7, the scripts and ports), and LiteLLM's *SAP Generative AI Hub* provider page.
  - Not run: the lab itself, which needs an AI Core key.

## Sources and further reading

- Mentors Pool course, Lecture 10 Part A (BT021) and Part B (BT022) recordings
- Mentors Pool course, Lecture 19 recording (BT204): SAP-managed Joule and agentic skills
- Mentors Pool course, Lecture 20 recording (BT205): MCP server via Integration Suite and Developer Hub
- SAP Developer Center, *Create an MCP Server for Enterprise AI Agents*: https://developers.sap.com/tutorials/integration-suite-mcp-server.html
- SAP Developer Center, MCP gateway tutorial (ServiceNow): https://developers.sap.com/tutorials/btp-integration-suite-mcp-gateway.html
- SAP Help, Integration Suite runtime profiles: https://help.sap.com/docs/SAP_INTEGRATION_SUITE/9519789d5664487f8b9cd89eba514477/9a3f0e3ab782481b8a10ca97d5efb4fc.html
- SAP Help, Integration Suite authorization policy (Trust Upstream MCP Authorization): https://help.sap.com/docs/SAP_INTEGRATION_SUITE/9519789d5664487f8b9cd89eba514477/6658409a114a4c038572276335bea8b9.html
- SAP Help, Integration Suite MCP server source types: https://help.sap.com/docs/SAP_INTEGRATION_SUITE/9519789d5664487f8b9cd89eba514477/256409f190b44a8fa8afd4834f89db65.html
- SAP Help, *Discover and Publish AI Artifacts* (Developer Hub): https://help.sap.com/docs/SAP_INTEGRATION_SUITE/9519789d5664487f8b9cd89eba514477/a5db1a46119d4406b1c7a4f268c304f5.html
- SAP Help, invoking an MCP server artifact (key, secret, token URL): https://help.sap.com/docs/SAP_INTEGRATION_SUITE/9519789d5664487f8b9cd89eba514477/bffa481f06704bcb8df0bfdad853c4b7.html
- SAP Help, MCP gateway: https://help.sap.com/docs/SAP_INTEGRATION_SUITE/9519789d5664487f8b9cd89eba514477/9eb9239c1b4c458198ca5234d191f8bd.html
- SAP Help, Joule Work desktop connectors: https://help.sap.com/docs/JOULE_WORK_DESKTOP/3fec5cf19c7040baa71e42a88099180e/8c11ae6508de4b9ea9bea100e106ecfd.html
- SAP Help, Joule Work desktop skills: https://help.sap.com/docs/JOULE_WORK_DESKTOP/3fec5cf19c7040baa71e42a88099180e/e823eddad7b640eda07e8dd456351d1b.html
- SAP Help, *MCP Servers* (Joule Studio): https://help.sap.com/docs/joule-studio/joule-studio/mcp-servers
- Open Resource Discovery: https://open-resource-discovery.org
- SAP Developer Center, *Use Joule Studio to Create an HR Onboarding Assistant*: https://developers.sap.com/tutorials/joule-studio-hr-onboarding-assistant.html
- SAP Developer Center, *Use Joule Studio to Extend the AP Invoice Agent using Agent Extensions*: https://developers.sap.com/tutorials/joule-studio-agent-extension.html
- SAP Developer Center, tutorial navigator (search "Joule"): https://developers.sap.com/tutorial-navigator.html
- SAP Learning, *SAP Certified – Joule Studio Developer* (C_JSD): https://learning.sap.com/certifications/sap-certified-joule-studio-developer
- Mentors Pool course, Lecture 18 recording (BT195)
- SAP Learning, *Introducing Joule Studio* (7 lessons): https://learning.sap.com/courses/introducing-joule-studio
  - *Introducing Joule Studio*, *Building Solutions with Joule Studio*, *Creating an AI Agent with Joule Studio*, *Understanding SAP-Delivered Agent Extensions*, *Extending a Standard Agent Using Joule Studio*, *Creating n8n Workflows in Joule Studio*, *What is the SAP Business AI Platform?*
- This book: chapters [11](tutorial-joule-studio-hr-assistant.md), [12](tutorial-joule-studio-agent-extension.md), [19](tutorial-joule-studio-cx-agent-create.md), [20](tutorial-joule-studio-fi-collection-assistant.md), [21](tutorial-joule-studio-fi-collection-workbench.md), [22](tutorial-joule-studio-spend-supplier-assistant.md), [23](tutorial-joule-studio-scm-equipment-assistant.md), [24](tutorial-joule-studio-n8n-workflow-create.md), [25](tutorial-joule-studio-bdc-agent-create.md), [26](notes-balance-confirmation-agent.md), [27](notes-budget-variance-agent.md), [28](notes-financial-closing-advisor-agent.md), [29](notes-joule-work-financial-close-intent.md), [30](notes-cable-roll-optimizer-agent.md), [32](notes-supplier-disruption-response-agent.md), [33](notes-supplier-performance-assistant-agent.md), [34](notes-ai-sales-assistant-agent.md), [36](notes-create-agent-extension.md), [37](notes-invoice-exception-agent-n8n.md)
- Mentors Pool course Drive: *joule_python_libraries* (BT070), the source of the library list in 4.5a
- PyPI, *deepagents*: https://pypi.org/project/deepagents/
- The course's n8n repository (GitHub, link shared in the class chat): `package.json` and README
- LiteLLM, *SAP Generative AI Hub* provider: https://docs.litellm.ai/docs/providers/sap

Previous: [Joule Studio Classic: setup, skills, agents, testing and deployment](joule-studio-classic.md) · Next: [Tutorial: Set up environments and destinations for Joule skills](tutorial-joule-skill-setup.md)
