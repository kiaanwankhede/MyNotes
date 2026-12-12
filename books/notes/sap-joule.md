# SAP Joule

## 1. The Joule family

### 1.1 The members of the family

| Member | What it is | Who uses it | Where it lives |
|---|---|---|---|
| **Joule Work** | The standalone Joule app: web, desktop and mobile, with voice | Business users | |
| **Embedded Joule** | The Joule icon inside an SAP product | Users of that product | S/4HANA, SuccessFactors, BTP cockpit and more |
| **Joule Studio Classic** | Low-code builder for custom skills and agents | Developers, citizen developers | |
| **New Joule Studio** | Intent-based builder: describe a goal, it generates and tests | Developers, citizen developers | The *Develop* area of Joule Work |
| **Joule for Developers** | Design-time AI in SAP Build and ABAP tools, with SAP's ABAP LLM | ABAP, CAP and low-code developers | |
| **Joule for Consultants (J4C)** | Answers SAP project questions from curated SAP knowledge | Consultants, architects | |

- **J4C** helps functional experts configure, interpret ABAP logic and troubleshoot. **Joule for Developers** helps ABAP professionals inside their tools.

**Joule Work**
- It is the **experience layer**.
- People say "Joule Work" for the web app, and "Joule Desktop" or "Joule Mobile" for the other two.
- **Why SAP GUI and Fiori stay:** A master-data clerk who keys in ten materials in five minutes will not switch to a chat that takes three minutes per material.

### 1.2 What Joule can do: four capability types

| Type | What Joule does | Example request |
|---|---|---|
| **Informational** | Answers from SAP documentation and your grounded documents, with links to the sources | "What is a global account?" |
| **Navigational** | Shows or opens the right app or screen | "Where can I create a purchase order?" |
| **Transactional** | Creates, reads or updates business data through the conversation | "Add this user to the subaccount as administrator" |
| **Analytical** | Answers with charts, key figures or summaries | "Show discount by sales manager as a chart" |

![Joule's list of subaccounts, each name with its ID (company-named subaccounts and all IDs pixelated), ending with View in Cockpit; behind it, System Landscape → Formations](../sap-joule/images/joule-btp-navigational.png)

- **Transactional:** if details are missing, Joule asks for them one by one. Before it changes anything, it shows what it will do and waits for *Confirm*.
- **Analytical needs SAP Analytics Cloud:** Joule draws the charts from an SAC model, not straight from S/4HANA or SuccessFactors.

### 1.3 Assistants, agents and skills

Inside Joule Work, three levels share the work.

| Level | What it does | Analogy | Example |
|---|---|---|---|
| **Joule Assistant** | Orchestrates work for one persona or domain | An executive's personal assistant | Accounts Payable Assistant |
| **Joule Agent** | Owns one area of that work and plans in a loop | A specialist on the team | Payment Inquiry Handling Agent |
| **Joule Skill** | Does one atomic action, often one API call | One app on a phone | Get the payment status of an invoice |

- **Agents** are agentic AI: an LLM as the brain, a goal, tools, and a loop until done. Each assistant coordinates several agents.
- **Skills** are the smallest unit: get, create, update or delete one business object.
  - Agents call skills as **tools**. They can also call MCP servers or other agents.
- **What you can build yourself:** custom agents and custom skills, in Joule Studio. Assistants are SAP-delivered.

### 1.4 Why levels? Progressive disclosure

- A model's context window is limited, and every tool description you put in it costs tokens and attention.
- So Joule reveals the choices **one level at a time**:
  1. Joule Work sees only the assistants' names and descriptions, and picks one.
  2. That assistant sees only its own agents, and picks one.
  3. That agent sees only its own tools, and calls the right skill.
- **Consequence:** names and descriptions are the routing table. Write them for the model, in plain words, not as technical IDs.

### 1.5 Finding what SAP ships

- **SAP Discovery Center → Business AI:** on 21 Nov 2026 it showed 44 Joule Assistants; the agents tab showed 327 agents a day earlier.
- **What an assistant page shows:**
  - Purpose, autonomous domain and business value.
  - **Agents in assistant:** the agents it coordinates. Each agent page shows its pricing tier.
- The 3-Pager is the quickest way to see personas, main agents and SAP's value estimate.

### 1.6 One Joule runtime, many entry points

- Every Joule front door uses one base service in your BTP subaccount: the **Joule** service.
  - SAP-delivered and your own custom skills and agents run against it.
- You subscribe to it once; every SAP product's Joule icon and Joule Work then connect to the same instance.
- **Two ways to connect a product:** with an SAP solution, or through SAP Build Work Zone.
- **J4C needs its own subaccount.**
- **Who may do what** stays with the backend: Joule acts as the signed-in user's proxy.

**Example: Joule for SAP SuccessFactors**
- **SAP-managed provisioning:** SAP does the technical setup and integrations for you.
- **Customer-managed provisioning:** you do it in BTP, with full control:
  1. Register the SuccessFactors system in your global account.
  2. Run the **Joule booster**.
  3. Integrate SAP SuccessFactors Work Zone with SuccessFactors through Unified Customer Landscape.
  4. Configure the Identity Provisioning service, set up Joule in SuccessFactors Mobile, and grant permissions to users.

### 1.7 What is free and what costs

| Tier | What is in it | How it is paid |
|---|---|---|
| **Base AI** | **Joule Work, base** (questions, navigation, everyday actions) and **embedded AI** in SAP apps | Included in every SAP cloud subscription; no AI units |
| **Premium AI** | **Joule Work, Agentic Thinking**; Joule Assistants and Agents; Joule for Consultants, Document AI, Document Grounding and more | **AI units** |
| **Custom-built AI** | Your own agents, apps and n8n workflows in **Joule Studio** | Authoring free; production runtime billed on consumption |

- Every agent is **standard** (0.02 AI units per action) or **advanced** (0.05 AI units per action).
- An **action** is one step: calling a service, triggering a workflow or generating a response. A task can take several.
- Assistants are not priced separately: you pay at the agent level. Extending an SAP agent with text instructions costs nothing extra.
- **Joule for Developers:** a free offer at the time of writing. After it expires, access moves to AI units.

## 2. Joule for Consultants

### 2.1 What Joule for Consultants is

- **Joule for Consultants (J4C):** a conversational AI solution that accelerates SAP projects with expert guidance from SAP's exclusive, current knowledge base.
- It is built for customers' internal IT teams and the consulting partners that support them.
- **It answers; it does not act.**
- J4C first retrieves SAP documents, then generates from them, and cites them.
- **Knowledge base:** 12+ TB of expert-curated SAP knowledge

### 2.2 The console as shown in class

- **Expert Workspace:** create and manage AI experts. Each card shows a role, a custom instruction and a status (*Ready* or *Needs Attention*); **+ New Expert** adds one.

![Expert Workspace, "Create and manage AI experts": + New Expert, a search and a Tags filter, the tabs My Experts (5/25), Expert Library and Shared With Me, and expert cards such as Activate Project Management Expert, Logistics Expert and Manufacturing Expert (Ready), Clean Core Expert (Needs Attention) and Custom Expert, "Guided template to help you create your own expert from scratch"](../sap-joule/images/j4c-expert-workspace.png)

- **Libraries → Prompt Library** (the book icon): ready-made prompts, filtered by role, area and phase.

![Prompt Library, "Discover new prompts by role and area": the filters Role, Area and Phase, the tabs All, Favorites and SAP, and SAP prompt cards such as S/4HANA Legacy System Integration Strategy, CTMS Content Reference Import Limitation Solution, Business Process Automation Best Practices and Cloud Platform Integration Architecture Design, two of them marked with a red heart](../sap-joule/images/j4c-prompt-library.png)

- **Joule** (the diamond icon): the chat. Type the question in *Message Joule…*

![The Joule chat page of the console: "Let's make tomorrow easier.", the Message Joule… box, and the footer "Joule uses AI. Verify results."](../sap-joule/images/j4c-chat-start.png)

### 2.3 Using it well

- **Be specific, give context** (modules, scenario, industry), and **follow up** to drill down. J4C gives high-level insight first.
- Use J4C before raising an SAP support ticket.

### 2.4 Guardrails and limits

- **SAP's responsible-AI principles:** human-first automation that supports employees rather than replacing them.
- If it does not know, it should say so instead of inventing an answer.
- **Knowledge cut-off:** answers note the date the model's training data ends.
- **Web search is an admin setting.** When it is off, J4C answers only from its curated sources.
- **No model choice.** SAP does not publish which LLM runs underneath, and admins cannot change it.

### 2.5 Pricing

- SAP's AI comes in two tiers. **Base AI** is included in SAP cloud subscriptions at no extra cost. **Premium AI** needs AI units. J4C is premium AI.
- **Joule for Consultants:** 35 AI units per user per month.
