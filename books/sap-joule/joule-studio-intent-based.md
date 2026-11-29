# The new Joule Studio: intent-based development, agents and extensions

*Describe a goal in plain words, and the new Joule Studio writes the intent, requirements, specification, code and tests for an agent. Here is each phase, and how to extend an agent SAP ships.*

> [!NOTE]
> **📍 At a glance**
> - **You will learn:**
>   - where the new Joule Studio lives in Joule Work, and what you can create there
>   - the six phases from intent to a deployed agent, and what each one produces
>   - how business users and developers share the work
>   - how to extend an SAP-delivered agent with instructions, MCP servers and hooks
>   - how MCP servers, n8n workflows and classic skills differ
> - **You will build:** a small fit-gap check that sorts needs into standard SAP content and gaps, and scores the fit
> - **Level:** beginner to intermediate · **Time:** about 40 minutes
> - **Builds on:** [The Joule family](joule-family.md) and [Joule Studio Classic](joule-studio-classic.md)
> - **Last checked:** 21 Nov 2026; screenshots from the Lecture 10 Part B recording added 29 Nov 2026 (practice-task text pixelated)

**After this chapter you can:**

- Start an agent or an agent extension from Joule Work's Develop area, with or without Quick Create
- Explain intent, requirements (PRD), specification, solution, testing and deployment, and review each one
- Read a fit-gap analysis and an intent-fit score
- Choose the right extension point for a change to an SAP agent
- Tell an MCP server, an n8n workflow and a classic Joule skill apart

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
  - That is the course's description; SAP was still moving customers over in Nov 2026.
- **It is still pre-release.** SAP's own tutorials say so: features, screens and terms may change. Date what you learn.
- The **C_JSD** certification (SAP AI chapter 2) tests this new Studio, not the classic one.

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
- **Read in full on 21 Nov 2026:** SAP Developer Center tutorials *Use Joule Studio to Create an HR Onboarding Assistant* and *Use Joule Studio to Extend the AP Invoice Agent using Agent Extensions*.
- **Not used, by your decision:** the C_JSD practice-task file and the *Early access – Joule Studio 2* document from the course Drive.
- **Screenshots (29 Nov 2026):** 8 frames from the Part B recording at 1080p: 39:52 and 40:12 (4.2); 44:35, 47:40 and 55:02 (4.3); 52:38 (4.5); 1:06:44 and 1:07:00 (4.6).
  - The demo ran in the course's C_JSD practice system, so all text from the practice task is pixelated: solution and agent names, the pasted request, generated document text, and task-specific API and MCP names.
  - Also pixelated: the practice user ID, avatars and people's initials.
  - Details taken from the screen: the *Extension* tile's description, the fit-gap columns, the five guideline files, the `/.well-known/agent.json` check, the checks before testing, and the one-extension-per-agent warning.
- **Run with Python 3.12, standard library only:** the fit-gap snippet prints the output shown.
- **Not checked:**
  - how SAP computes intent fit
  - the Git hand-over for business users, which the course described as a coming update

## Sources and further reading

- Mentors Pool course, Lecture 10 Part A (BT021) and Part B (BT022) recordings
- SAP Developer Center, *Use Joule Studio to Create an HR Onboarding Assistant*: https://developers.sap.com/tutorials/joule-studio-hr-onboarding-assistant.html
- SAP Developer Center, *Use Joule Studio to Extend the AP Invoice Agent using Agent Extensions*: https://developers.sap.com/tutorials/joule-studio-agent-extension.html
- SAP Developer Center, tutorial navigator (search "Joule"): https://developers.sap.com/tutorial-navigator.html
- SAP Learning, *SAP Certified – Joule Studio Developer* (C_JSD): https://learning.sap.com/certifications/sap-certified-joule-studio-developer

Previous: [Joule Studio Classic: setup, skills, agents, testing and deployment](joule-studio-classic.md) · Next: [Tutorial: Set up environments and destinations for Joule skills](tutorial-joule-skill-setup.md)
