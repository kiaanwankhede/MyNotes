# The new Joule Studio: intent-based development, agents and extensions

*Describe a goal in plain words, and the new Joule Studio writes the intent, requirements, specification, code and tests for an agent. Here is each phase, and how to extend an agent SAP ships.*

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
- **It is still pre-release.** SAP's own tutorials say so: features, screens and terms may change. Date what you learn.
- The **C_JSD** certification tests this new Studio, not the classic one.

## 4.2 What you can create

From **Develop**, choose **+** and then a tile:

| Tile | What it builds |
|---|---|
| **Agent** | A new agent, with its own tools, from your intent |
| **Agent Extension** | Changes to an agent that SAP delivers, without touching SAP's code (4.6) |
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

## 4.3 From intent to a running agent: six phases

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
- When tests fail, the tool changes the code and tests again until the tests pass, then stops for you to try the agent.
- Building your intent as a requirements document, then a specification, then code is called **spec-driven development**.
- **Testing before you try it (as in class):** asked to *test the solution*, Joule first ran checks (structure tests 5 of 5 passed, the quota, the MCP translation files), deployed the agent, and then tested it.

**What the phases looked like in class**

- **Intent.** The left panel tracks *Solution Progress*: Intent Summary, Requirements, Specifications, Solution Artifacts. The chat on the right logs each step, such as *Activate Skill* and *Update solution metadata*.

![Generating Intent: the Solution Progress panel (Intent Summary, Requirements, Specifications, Solution Artifacts) and File Tree, "Generating your intent document…", and the chat with the pasted request (pixelated) followed by Thought, Activate Skill and Update solution metadata; Develop, Manage, Deploy and Actions in the header](images/studio2-generating-intent.png)

- **The fit-gap table** in the intent has one row per business requirement. The columns: the standard asset found, its **API ORD ID**, an MCP server ORD ID and version, a webhook API ORD ID, and **Gap?** (yes or no).
  - The chat shows the discovery steps: *Discovering APIs in SAP Knowledge Graph*, then *Finding MCP Server*.
  - *Added by Claude:* ORD is Open Resource Discovery, an open standard SAP uses to describe its APIs and events; these IDs come from it.

![Fit Gap Analysis in the intent: the columns Requirement (business), Standard asset(s) found, API ORD ID, MCP Server ORD ID, MCP Server Version, Webhook API ORD ID and Gap?, two rows answered No; the rows' text and the chat's text are pixelated, leaving the steps Activate Skill, Read File, Discovering APIs in SAP Knowledge Graph, Finding MCP Server and Execute Command](images/studio2-fit-gap.png)

- **Requirements.** The PRD opens in an editor with headings, lists and a code view, so you can change it before the next phase.

![Requirements: the Product Requirements Document (PRD) in an editor with a toolbar, the section Product Purpose & Value Proposition (its text pixelated), and the chat steps "Now let's write the tests" and "Now run the tests"](images/studio2-prd.png)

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

## 4.4 Business users and developers share the work

- SAP's tutorials: depending on your role, you may stop after the PRD or the specification, and hand it to another team.
- **The course's description of the split:**
  - Business users write the intent, then produce the PRD and the specification.
  - The project goes to a Git repository. A developer clones it into the editor of their choice and finishes it, with or without AI, then pushes it back.
- So the most valuable business skill here is describing a process precisely: who does what, with which data, and how success is measured.
- **Who may build is a governance choice (trainer, Lecture 12):** SAP leaves it to the customer. One company lets every domain expert build and deploy after a review; another lets everyone draft up to the specification and a central team builds and deploys. Decide before agents multiply.

> [!WARNING]
> **⚠️ Mistakes travel downstream**
> - Each phase builds on the one before. A wrong goal in the intent becomes a wrong requirement, a wrong specification and wrong code.
> - Read the intent and the PRD before you let the tool continue, especially in Quick Create mode.

## 4.5 Guideline files: why the code looks the way it does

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
- **Contrast with Classic:** there you build an MCP server outside Joule Studio, deploy it (for example to Cloud Foundry), and attach it to the agent (chapter 3, 3.6).

## 4.5a The Python behind a generated agent: libraries and the typed-tool pattern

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
- The guideline files in 4.5 are where SAP's own rules for this code live; the generated project already follows them.

## 4.6 Extending an SAP agent

- **Why:** SAP's agents are standard. An extension adds your rules and tools without changing SAP's agent, so SAP can keep updating it.
- **How to start:** Develop → **Agent Extension** → *Create* → *Agent Extension* → pick the SAP agent from the catalog, then give an extension name and intent.

**Extension points (SAP's tutorial)**

| Extension point | Use it for | Where |
|---|---|---|
| **Instructions and context** | Company rules and domain knowledge added to the agent's prompt | Design tab → *Edit* under Instructions and Context |
| **MCP servers** | Extra tools the agent may call | Design tab → Extensions → MCP Servers → *Add Server* |
| **Hooks** | Logic that runs before (pre-hook) or after (post-hook) the agent, generated as an n8n workflow | Created from your intent; visible in the Solution tab |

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

## 4.7 Writing a good intent statement

- **One clear paragraph:** who the agent serves, what it does, which data it uses, and what it returns. SAP's HR example names the users, the tasks, the data and the expected insights.
- **In practice, the course added:**
  - the scope, the expected behaviour and one or two example requests, in the same statement
  - for clarifying questions, measurable outcomes, such as "reduce manual review time per customer"
- You can draft the statement with any AI assistant, then check it yourself before you paste it in.
  - The trainer's routine: attach the task description, ask one assistant for the intent statement, have a second assistant critique it, and paste the corrected version.
- **Keep it in scope.** SAP's tutorial warns that a more complex scenario takes longer to generate and test.

## 4.8 MCP servers, n8n workflows and classic skills

| Building block | What it is | When to use it |
|---|---|---|
| **MCP server** | Exposes tools (APIs, calculations) that an agent can choose to call | The agent decides which tool to call and when |
| **n8n workflow** | A fixed graph: do this, then that, branch on a condition | The order must be predictable, as in hooks and approvals |
| **Classic Joule skill** | A low-code flow in Joule Studio Classic | Existing Classic projects (chapter 3) |

- n8n plays the same role as other workflow tools, such as SAP Build Process Automation or graph frameworks like LangGraph. MCP plays a different role: it supplies tools. The two work together.
- **Classic skills vs the new Studio** (the trainer's view, Lecture 13, Nov 2026):
  - A classic skill is a low-code wrapper around the API calls of an action project. The new Joule Studio has no such skill: it turns each API into a generated **MCP tool**, and the Python code uses real agent skills.
  - The main reason customers will prefer the new Studio is **extensions**: Classic only lets you use a standard agent as it is or build your own from scratch; the new Studio lets you extend SAP's agent (4.6).
  - SAP had given no migration path from Classic to the new Studio, so companies already live on Classic will run both side by side; new adopters start on the new Studio.
  - **What to learn as a functional consultant:** *context engineering* (the prompt plus the documents, graphs and data you give the agent) and **testing**: probe the generated agent with the edge cases your domain experience knows, and make it correct itself.

## 4.8a n8n in practice: a local lab with SAP AI Core

*As in class (Lecture 18, 6 Dec 2026). The n8n tile was still "Coming Soon" in the course's practice system (4.2), so the class ran n8n on a laptop, with SAP AI Core's models behind it.*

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
- **Citizen developers (trainer):** automate one repetitive task of your own, get colleagues' feedback, then make it productive. Complex workflows stop at the PRD or specification and go to an n8n team (4.4).
- **In the new Joule Studio,** pick the **n8n** tile or say "n8n workflow" in the intent; otherwise it may generate code instead. SAP Build Process Automation stays a separate product.
  - The n8n editor is built into Joule Studio as a visual editor with fewer features than the full product. SAP's only n8n tutorial so far is an IT-ticket triage on developers.sap.com, and some beta tenants don't have n8n enabled yet (trainer, 6 Dec 2026).

## 4.9 Added by Claude, not from the sources

- **Keep intent, PRD and specification in Git and review changes like code.** They are now the real source of the agent; a pull request on the PRD is cheaper than a bug in production.
- **Add your own test cases.** Generated tests check what the tool understood. Add cases from real data, edge cases, and every action that changes data.
- **Review generated MCP servers like any integration.** Check which backend user they call with, what they can change, and how they log.

## 4.10 Interview corner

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

### 🟡 Intermediate

<details class="qa"><summary>4. When would you extend an SAP agent instead of building a new one?</summary>

- When SAP's agent already covers most of the process and you need your rules, tools or follow-up steps
- Extensions keep SAP's agent intact, so SAP updates still arrive
- *Stronger answer:* name the extension points (instructions and context, MCP servers, pre- and post-hooks) and pick one for an example

</details>

<details class="qa"><summary>5. Why does the generated code use MCP servers instead of calling APIs directly?</summary>

- SAP's guideline files tell the tool to wrap APIs in MCP servers
- The agent then gets clear, described tools, and the same server can serve other agents
- *Stronger answer:* add that this replaces classic Joule skills, and that each server needs a security review

</details>

<details class="qa"><summary>6. How do business users and developers split the work?</summary>

- Business users own the intent, the PRD and often the specification
- Developers take the project from Git and finish, test and harden it
- *Stronger answer:* stress reviewing the intent and PRD early, because errors travel downstream

</details>

### 🔴 Senior

<details class="qa"><summary>7. A customer wants every unmatched invoice to create a task for a clerk. How do you build it?</summary>

- Extend SAP's AP Invoice Agent with a post-hook n8n workflow that creates the SAP Task Center task and notifies the clerk
- Add an instruction for the matching rules, and test with unmatched and borderline invoices
- *Stronger answer:* explain why a hook (fixed order) fits better than a new MCP tool (agent's choice) for a must-happen step

</details>

<details class="qa"><summary>8. How would you govern agents built with intent-based development across a company?</summary>

- Keep intent, PRD and specification in Git; review them like code; require your own test cases
- Review generated MCP servers for permissions and logging; deploy through controlled environments
- *Stronger answer:* register agents in SAP AI Agent Hub (SAP AI chapter 1) and track AI-unit use per agent (chapter 2)

</details>

> [!TIP]
> **🧩 Design question: a delivery-status assistant for sales reps**
> - Write the intent statement: users, tasks, data, outputs and two example requests.
> - Predict the fit-gap: which needs have standard SAP APIs, and which must be built?
> - Which parts belong in an MCP server, and which in an n8n workflow?

## Cheat sheet

| Topic | Key points |
|---|---|
| Where | Joule Work → Develop (developer role); also Conversations and Spaces |
| Create | Agent · Agent Extension · n8n workflow; Quick Create skips most questions |
| Phases | Intent → requirements (PRD) → specification → solution → testing → deployment |
| Intent | Reference Business Architecture, Knowledge Graph, LeanIX, Domain Models; fit-gap; intent fit |
| Code | Follows SAP guideline files; APIs wrapped in MCP servers; no classic skills |
| Extension points | Instructions and context · MCP servers · pre- and post-hooks (n8n) |
| Deploy | To SAP BTP; *Try now* via A2A |

## Recap

- The new Joule Studio is Joule Work's Develop area; it is still pre-release
- You describe intent; it writes requirements, a specification, code and tests, and can deploy to BTP
- The intent phase finds standard SAP content and reports the gaps and the intent fit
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

## How this chapter was checked

- **Lecture 10 recordings:**
  - Part B (BT022) read in full: the certification, the live build of an agent and an extension in the new Joule Studio, and questions
  - Part A (BT021) read in full; it ends when the hands-on exercise began, which was not recorded
  - **Review (8 Dec 2026), at your request:** Lecture 12 (BT025) captions 2:36 to 2:40 read: the citizen-versus-pro-code governance answer, added to 4.4.
  - **Review (8 Dec 2026), at your request:** Part B re-read in full against this chapter. Added the trainer's two-assistant routine for the intent (4.7); the on-premise answer went to SAP AI 1.7. The 8 frames are already 1,300 wide; none recaptured.
- **Read in full on 21 Nov 2026:** SAP Developer Center tutorials *Use Joule Studio to Create an HR Onboarding Assistant* and *Use Joule Studio to Extend the AP Invoice Agent using Agent Extensions*.
- **Not used, by your decision:** the C_JSD practice-task file and the *Early access – Joule Studio 2* document from the course Drive.
- **Screenshots (29 Nov 2026):** 8 frames from the Part B recording at 1080p: 39:52 and 40:12 (4.2); 44:35, 47:40 and 55:02 (4.3); 52:38 (4.5); 1:06:44 and 1:07:00 (4.6).
  - The demo ran in the course's C_JSD practice system, so all text from the practice task is pixelated: solution and agent names, the pasted request, generated document text, and task-specific API and MCP names.
  - Also pixelated: the practice user ID, avatars and people's initials.
  - Details taken from the screen: the *Extension* tile's description, the fit-gap columns, the five guideline files, the `/.well-known/agent.json` check, the checks before testing, and the one-extension-per-agent warning.
- **Run with Python 3.12, standard library only:** the fit-gap snippet prints the output shown.
- **Moved here on 8 Dec 2026** (4.5a), from the SAP AI book's removed chapter *SAP AI certifications, roles and staying current*: the instructor's library list (course Drive, read in full) and the Pydantic snippet. The snippet was run with Python 3 and Pydantic 2.13 and prints the valid record and "2 errors". `deepagents` was web-checked on PyPI.
- **Not checked:**
  - how SAP computes intent fit
  - the Git hand-over for business users, which the course described as a coming update
- **Lecture 18 recording (BT195, 6 Dec 2026):** captions 0:00 to 3:24 read in full; the break, about 1:20 to 1:48, went on learners' installs. Source of 4.8a.
  - **Review (8 Dec 2026), at your request:** re-read in full against this chapter. Added the trainer's notes on formations (4.1), the port clash and n8n's assistant, the missing SAP nodes, workflow 1's branches, why AI in workflow 4, AI Core as inside, citizen developers and the built-in editor (4.8a). The 9 frames are already 1,300 wide.
  - 9 frames at 1080p: 2:08:30, 2:14:30, 2:16:30, 2:44:30, 2:53:30, 2:56:30, 3:01:30, 3:02:30 and 3:18:40 (4.8a). Pixelated: the trainer's name and email, local project and chat session IDs, and avatars.
  - Not shown: learners' screens during the installs, the AI Core key shared in the class chat, and the trainer's email.
  - Read on 7 Dec 2026: the course repository's `package.json` and README (Node.js 24 or later, n8n 2.50.7, the scripts and ports), and LiteLLM's *SAP Generative AI Hub* provider page.
  - Not run: the lab itself, which needs an AI Core key.

## Sources and further reading

- Mentors Pool course, Lecture 10 Part A (BT021) and Part B (BT022) recordings
- SAP Developer Center, *Use Joule Studio to Create an HR Onboarding Assistant*: https://developers.sap.com/tutorials/joule-studio-hr-onboarding-assistant.html
- SAP Developer Center, *Use Joule Studio to Extend the AP Invoice Agent using Agent Extensions*: https://developers.sap.com/tutorials/joule-studio-agent-extension.html
- SAP Developer Center, tutorial navigator (search "Joule"): https://developers.sap.com/tutorial-navigator.html
- SAP Learning, *SAP Certified – Joule Studio Developer* (C_JSD): https://learning.sap.com/certifications/sap-certified-joule-studio-developer
- Mentors Pool course, Lecture 18 recording (BT195)
- Mentors Pool course Drive: *joule_python_libraries* (BT070), the source of the library list in 4.5a
- PyPI, *deepagents*: https://pypi.org/project/deepagents/
- The course's n8n repository (GitHub, link shared in the class chat): `package.json` and README
- LiteLLM, *SAP Generative AI Hub* provider: https://docs.litellm.ai/docs/providers/sap

Previous: [Joule Studio Classic: setup, skills, agents, testing and deployment](joule-studio-classic.md) · Next: [Tutorial: Set up environments and destinations for Joule skills](tutorial-joule-skill-setup.md)
