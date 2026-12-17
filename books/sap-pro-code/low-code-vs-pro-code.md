# Low-code vs pro-code at SAP: SAP Build, Joule Studio, and where code takes over

*SAP sells one umbrella for business users and developers. This chapter shows which tool is meant for whom, how the pieces hand work to each other, and where a Python or ABAP developer comes in.*

## 2.1 One umbrella, two audiences

- SAP calls **SAP Build** one unified platform for "anyone" to create applications, automations and AI agents, with built-in governance and role management (SAP Learning, *SAP Build*).
- It names both audiences: developers who write code (SAP lists CAP, ABAP, UI5, JavaScript) and business users with no coding experience.
- The words SAP uses:

| Term | Who | Typical tool |
|---|---|---|
| **No-code** | Business user who never writes code | SAP Build Work Zone sites, forms in SAP Build Process Automation |
| **Low-code** | *Citizen developer*: a domain expert who builds with drag and drop | SAP Build Apps, SAP Build Process Automation, Joule Studio |
| **Pro-code** | *Professional developer* who writes and owns code | SAP Build Code (CAP, SAPUI5, Java, JavaScript), ABAP Cloud, and code-first Joule Studio work |
| **Fusion team development** | Both together on one project | All of the above |

- **Fusion team development** is SAP's name for bringing several SAP Build tools and roles into one project, so domain knowledge shapes the technical build (SAP Learning, *Exploring SAP Build End-To-End Use Cases*).
- All SAP Build projects start from one entry page, the **SAP Build Lobby**.

## 2.2 The SAP Build family

SAP's learning page groups SAP Build into four capabilities:

| Capability | Product | What SAP says it is for |
|---|---|---|
| Process Automation | **SAP Build Process Automation** | Workflows, forms, business rules, decisions and robotic automation, with visual tools |
| Code-first Development | **SAP Build Code** | Enterprise apps and extensions with CAP, SAPUI5, ABAP Cloud, JavaScript or Java |
| Digital Workspaces | **SAP Build Work Zone** | Business sites that bring apps, processes and content into one page |
| Agent Development | **Joule Studio** | Custom AI agents and skills that extend Joule |

- **SAP Build Apps** is the low-code app builder. SAP's course card says a low-code developer can create "advanced applications and SAP extensions" with it.
- SAP's own map of which tool solves which need (SAP Learning):

| You need to… | SAP's answer |
|---|---|
| Automate a process | Automations (Process Automation) |
| Set up a business site | Digital workspaces (Work Zone) |
| Build an extension with code | Pro-code apps (Build Code) |
| Build an app without code | Low-code apps (Build Apps) |
| Bring it all together | Fusion team development |

> [!WARNING]
> **Python is not on SAP Build's code-first list.**
> - SAP Build Code means CAP, SAPUI5, ABAP Cloud, JavaScript or Java.
> - Python work at SAP happens elsewhere: the SAP Cloud SDK for AI against SAP AI Core, Python apps on Cloud Foundry or Kyma, and the agents that the new Joule Studio generates (2.4). That is the route this book takes, together with ABAP.

## 2.3 How the low-code pieces hand work to each other

- A real SAP solution is rarely one tool. SAP's sample scenarios chain them (SAP Learning):
  - **Invoice processing:** an app built with SAP Build Code; SAP Build Process Automation reads documents with an AI service and runs an automation; the results show on a Work Zone site.
  - **Sales order management:** Process Automation provides the triggers, forms and workflow against S/4HANA; a simple app lists products and starts orders; Work Zone embeds the app.
- **The glue is plain BTP plumbing.** A pro-code developer must understand it even if business users build the rest:

```mermaid
flowchart LR
    A["SAP Build Apps<br/>(low-code app)"] -- "destination<br/>sap_process_automation_service_user_access<br/>OAuth2JWTBearer" --> P["SAP Build Process Automation<br/>process with an API trigger"]
    P -- "Publish to Library" --> L["SAP Build Library"]
    P -- "wrapped as a skill" --> S["Joule skill<br/>(Joule Studio classic)"]
    S --> AG["Joule agent<br/>decides when to run it"]
    P --> WZ["SAP Build Work Zone<br/>site or dashboard"]
```

- **Triggers:** a process starts from an **API trigger** (another system or app calls it), a form, an event or a schedule. Apps and agents use the API trigger.
- **Publishing:** in the Lobby, a deployed process version is **published to the SAP Build Library**, so SAP Build Apps and other projects can start it.
- **Destinations:** SAP Build reads data through destinations defined in the BTP cockpit. The destination `sap_process_automation_service_user_access` lets SAP Build Apps start processes; it uses OAuth2 JWT bearer, mTLS and CSRF protection, with a client ID, secret and token URL from the cockpit.
- **Deployment:** SAP Build packages a project as an **MTA archive (MTAR)** and deploys it to Cloud Foundry, the same format pro-code projects use.

## 2.4 Joule Studio: from low-code to code

Joule Studio comes in two editions, and they sit at different points on the spectrum.

| | Joule Studio classic edition | New Joule Studio |
|---|---|---|
| **How you build** | Low-code: drag and drop actions, automations and tools | Intent-based: describe the goal; Joule writes intent, requirements, a specification, then code |
| **What it produces** | Joule skills and Joule agents defined in the tool | A full project: Python agent code, MCP servers, tests, documents |
| **Developer path** | Mostly configuration; code only behind custom APIs | Push to GitHub, then continue in VS Code with the `jl` CLI and a coding agent |
| **Where it runs** | Customer-managed BTP subaccount | SAP-managed runtime, reached through Joule Work |

**Classic edition, in SAP's terms** (SAP Learning)
- Four building blocks:
  - **Actions:** APIs to SAP and non-SAP systems
  - **Automations:** embedded workflows
  - **Tools:** document grounding, calculators, human approval, MCP servers
  - **AI models:** offered through SAP's AI Foundation
- **Skills vs agents:**
  - A **Joule skill** suits rule-based, repetitive tasks where the steps are fixed.
  - A **Joule agent** suits problems where the path to a solution is unknown; it reasons and picks tools itself.
- An existing Process Automation workflow becomes a skill; the skill is given to an agent, which decides when the process is needed.

**The new Joule Studio, from the code side**
- SAP: business users work in a guided web experience; professional developers use their own IDE or a command-line interface, on the same project files linked through **Git** (SAP Learning, *Introducing Joule Studio*).
- The local tool is the **Joule Studio CLI**, `jl`. With it a coding agent (Claude, OpenCode and others) gets SAP's development skills and the project's MCP servers.

## 2.5 Where code takes over: SAP's TechEd 2026 example

SAP showed the hand-over live at TechEd 2026 (*From Low-Code to Pro-Code with Joule Studio*):

```mermaid
sequenceDiagram
    participant BU as Business user
    participant JS as New Joule Studio
    participant GH as GitHub
    participant DEV as Developer (VS Code)
    participant CA as Coding agent + jl CLI
    BU->>JS: Describe the agent (no code written)
    JS->>GH: Push the generated project
    DEV->>GH: Clone the repository
    DEV->>CA: jl init claude, then jl mcp tools
    CA->>CA: Read intent, PRD and code, then extend
    CA-->>DEV: Supervisor agent, UI, mobile app, live data
```

- **Starting point:** a business user built a crop-disease agent in Joule Studio with no handwritten code and pushed it to GitHub.
- **The developer's first commands:**

```bash
git clone <the repository the business user pushed>
cd <project>
jl init claude        # set up the Joule Studio CLI for Claude in this project
jl mcp tools          # list the MCP servers Joule Studio exposes, then drill into one to see its tools
```

- He then asked the coding agent to read the project structure, the intent and the PRD (product requirements document) before changing anything.
- **What the code added on top of the low-code agent:**
  - a second, supervisor agent that talks to the first over **A2A** (agent-to-agent)
  - an OAuth-secured **MCP** connection to live SAP Intelligent Agriculture data through SAP Integration Suite
  - several LLMs from SAP AI Core, switchable at runtime
  - a SAPUI5 Web Components dashboard and a mobile web app, set up for single sign-on
- **The numbers SAP quoted:** about 7,500 lines, nearly all written by the coding agent, in about seven hours.
- SAP's keynote put it as one of five developer "skills": pro-code is "your tool chain", with agents bounded by skills you define, so you stay in control.

> [!TIP]
> **What the demo really teaches**
> The low-code part produced one working agent. Everything that made it an application (a second agent, secure live data, a UI, sign-on, model choice) was code. That boundary is where a pro-code developer is hired.

## 2.6 When to stay low-code and when to write code

SAP gives no single rule; its pages contrast "apps without code" with "extensions with code" and leave the choice to the team. This table is a working rule of thumb, *added by Claude*:

| Signal | Stay low-code | Move to code |
|---|---|---|
| Process | Fixed steps, a form, an approval | Branching logic, retries, many systems |
| Data | One or two SAP APIs that already exist | New APIs, joins across systems, volume |
| UI | Standard forms or a Work Zone page | Custom UX, mobile, offline |
| AI | One agent with standard tools | Several agents (A2A), your own MCP servers, model choice |
| Ownership | A business team maintains it | A development team, with Git, tests and CI/CD |
| Risk | Low impact if it fails | Money, compliance or production data at stake |

```python
# A small helper that applies the rule of thumb above; run it with: python choose_path.py
SIGNALS = {
    "branching_logic": "code", "many_systems": "code", "new_apis": "code",
    "custom_ui": "code", "multi_agent": "code", "own_mcp_server": "code",
    "dev_team_owns_it": "code", "high_risk": "code",
    "fixed_steps": "low-code", "standard_form": "low-code", "existing_api": "low-code",
}

def choose_path(needs: list[str]) -> str:
    votes = [SIGNALS[n] for n in needs if n in SIGNALS]
    code = votes.count("code")
    if code == 0:
        return "low-code (SAP Build Process Automation, Build Apps or Joule Studio)"
    if code == len(votes):
        return "pro-code"
    return "fusion team: start low-code, hand the code-heavy parts to a developer"

print(choose_path(["fixed_steps", "standard_form"]))
print(choose_path(["existing_api", "multi_agent", "custom_ui"]))
print(choose_path(["new_apis", "high_risk", "dev_team_owns_it"]))
```

Output:

```text
low-code (SAP Build Process Automation, Build Apps or Joule Studio)
fusion team: start low-code, hand the code-heavy parts to a developer
pro-code
```

✅ *Verified: the helper was run with Python 3.12 and printed the output above (details at the end).*

> [!IMPORTANT]
> **🏭 In production**
> - Low-code projects still need the pro-code disciplines: Git history, a test system, transports to production and someone on call.
> - Agree who owns what before go-live. Generated code that nobody on the team understands is a support risk, not a saving.
> - Track cost per tool: Process Automation, Joule Studio runtime and AI Core models are billed separately.
>
> *Added by Claude*

## 2.7 Added by Claude, not from the sources

- **Read generated code before you own it.** When a low-code tool hands you a repository, read the generated files and run the tests before you add a line; otherwise you inherit bugs you cannot explain.
- **Keep the hand-over documents.** The intent and PRD that the new Joule Studio writes are the best brief a developer gets. Keep them in the repository and update them when the code changes.
- **Low-code skills still count on a CV**, as long as you can explain what happens underneath: destinations, OAuth, the MTA archive, the API trigger.

## 2.8 Interview corner

**What interviewers listen for:** that you know which SAP tool is meant for whom, how the tools connect (destinations, triggers, Git), and a clear reason for moving from low-code to code.

### 🟢 Basic

<details class="qa"><summary>What is the difference between low-code and pro-code at SAP?</summary>

- Low-code: domain experts (citizen developers) build with visual tools such as SAP Build Apps, SAP Build Process Automation and Joule Studio.
- Pro-code: professional developers write and own code, for example in SAP Build Code, ABAP Cloud or Python against SAP AI Core.
- SAP Build covers both under one umbrella and calls the mix fusion team development.
- *Stronger answer:* add that the hand-over runs through Git, destinations and API triggers, so both sides share one landscape.

</details>

<details class="qa"><summary>When would you use a Joule skill and when a Joule agent?</summary>

- A skill: fixed, rule-based steps, such as starting a known process with given inputs.
- An agent: the path is unknown; it reasons and chooses tools, including skills.
- A common pattern wraps a Process Automation workflow in a skill and gives it to an agent.
- *Stronger answer:* mention that the agent's freedom must be bounded by its tools and instructions, and tested with realistic requests.

</details>

### 🟡 Intermediate

<details class="qa"><summary>How does an SAP Build Apps app start an SAP Build Process Automation process?</summary>

- The process has an API trigger and is deployed and published to the SAP Build Library.
- The app calls it through the destination `sap_process_automation_service_user_access`.
- That destination uses OAuth2 JWT bearer with a client ID, secret and token URL from the BTP cockpit.
- *Stronger answer:* point out that the JWT bearer flow carries the signed-in user, so the process runs with their identity.

</details>

<details class="qa"><summary>A business user built an agent in the new Joule Studio. What are your first steps as the developer?</summary>

- Clone the repository it was pushed to.
- Run `jl init` for your coding agent, then `jl mcp tools` to see the MCP servers and tools.
- Read the intent, the PRD and the code before changing anything; run the existing tests.
- *Stronger answer:* agree with the business user which parts they keep changing in the web workspace, so Git doesn't become a tug of war.

</details>

### 🔴 Senior

<details class="qa"><summary>Your client wants "everything low-code". When do you push back?</summary>

- When the process branches heavily, spans many systems or needs new APIs.
- When there are several agents, custom UIs or strict compliance and cost controls.
- When a development team, not the business, will own and support it.
- *Stronger answer:* propose a fusion split: business users keep the forms and rules, developers own the integrations and agents, with one Git repository and one transport path.

</details>

> [!TIP]
> **🧩 Design question:** A purchasing team wants an assistant that flags risky purchase orders, asks a manager to approve, and shows a dashboard. Which parts would you build low-code, which in code, and how do they connect?

## Cheat sheet

| Need | Tool | Audience |
|---|---|---|
| Workflow, form, approval | SAP Build Process Automation | Citizen developer |
| App without code | SAP Build Apps | Citizen developer |
| Business site | SAP Build Work Zone | Business user, admin |
| CAP, UI5, Java or JavaScript app | SAP Build Code | Developer |
| Rule-based Joule capability | Joule skill (classic) | Citizen developer |
| Joule agent from intent | New Joule Studio | Business user, then developer |
| Extend a generated agent | `jl` CLI + coding agent in VS Code | Developer |
| Python AI app or agent | SAP Cloud SDK for AI, Cloud Foundry or Kyma | Developer |

## Recap

- SAP Build is one umbrella for no-code, low-code and pro-code, and SAP expects fusion teams.
- The low-code tools connect through BTP plumbing: API triggers, the SAP Build Library, destinations and MTA archives.
- Joule Studio classic is low-code; the new Joule Studio generates code and hands it to developers through Git and the `jl` CLI.
- SAP's TechEd demo: low-code produced one agent; code turned it into an application.
- Python is not part of SAP Build Code; Python work runs against SAP AI Core and on Cloud Foundry or Kyma.

## Practice

1. Pick a process from your ECC days (for example a purchase requisition approval). Split it into the parts you would build low-code and the parts you would code.
2. Extend `choose_path` with two signals of your own, and test three cases.
3. Draw the hand-over in 2.3 for your process: which trigger, which destination, which site.

## How this chapter was checked

- **Read in full on 17 Dec 2026:**
  - SAP Learning: the *SAP Build* product page; the course *Experiencing End-To-End SAP Build* (course page and the lessons *Exploring SAP Build End-To-End Use Cases*, *Identifying the Relationship between SAP Build and SAP Platform*, *Exploring SAP Build Process Automation for Seamless Integration*, *Discovering Joule Studio classic edition for Seamless Integration*)
  - The two not read: *Exploring SAP Build Work Zone for Seamless Integration* and *Creating the End-To-End Scenario*
  - The lesson address first planned (*Exploring SAP Build End-To-End Scenarios*) returned 404; the course's first lesson above replaced it.
- **Video transcripts read in full on 17 Dec 2026:** SAP TechEd 2026, *From Low-Code to Pro-Code with Joule Studio* (7:40) and *Developer Keynote Highlights* (7:50).
- **Earlier sources reused:** SAP Learning *Introducing Joule Studio* and SAP's tutorial *Build a Supplier Disruption Response Agent on SAP S/4HANA*, read in full for the SAP Joule book (4.2, 32).
- **Run with Python 3.12:** the `choose_path` helper printed the output shown.
- **Not run:** the `jl` commands; there is no Joule Studio tenant here.
- **Dates to watch:** the course *Experiencing End-To-End SAP Build* is marked to expire on 31 Dec 2026, and SAP says a successor to the C_LCNC certification is planned.

## Sources and further reading

- SAP Learning, *SAP Build*: https://learning.sap.com/products/sap-build
- SAP Learning, *Experiencing End-To-End SAP Build* (course): https://learning.sap.com/courses/experiencing-end-to-end-sap-build
- SAP Learning lesson, *Exploring SAP Build End-To-End Use Cases*: https://learning.sap.com/courses/experiencing-end-to-end-sap-build/exploring-sap-build-end-to-end-use-cases_c48b0108-ced7-467c-966b-f047fb892c64
- SAP Learning lesson, *Identifying the Relationship between SAP Build and SAP Platform*: https://learning.sap.com/courses/experiencing-end-to-end-sap-build/identifying-the-relationship-between-sap-build-and-sap-btp_a04a79bc-010a-45da-90b5-55c9782ab0e4
- SAP Learning lesson, *Exploring SAP Build Process Automation for Seamless Integration*: https://learning.sap.com/courses/experiencing-end-to-end-sap-build/exploring-sap-build-process-automation-for-seamless-integration_a3df1acd-9f20-4197-a09c-fa93e3da7fcc
- SAP Learning lesson, *Discovering Joule Studio classic edition for Seamless Integration*: https://learning.sap.com/courses/experiencing-end-to-end-sap-build/discovering-joule-studio-classic-edition-for-seamless-integration_ab482305-e035-4246-b9a0-a265a4605a5a
- SAP Learning, *Introducing Joule Studio* (course; seven lessons): https://learning.sap.com/courses/introducing-joule-studio
- SAP Developer Center, *Build a Supplier Disruption Response Agent on SAP S/4HANA*: https://developers.sap.com/tutorials/build-a-supplier-disruption-response-agent-on-sap
- SAP TechEd 2026 (YouTube), *From Low-Code to Pro-Code with Joule Studio*: https://www.youtube.com/watch?v=hwDTcYH2pGw
- SAP TechEd 2026 (YouTube), *Developer Keynote Highlights*: https://www.youtube.com/watch?v=X6T4IntG5do

**Watch**
- *From Low-Code to Pro-Code with Joule Studio* (7 min): the hand-over in 2.5, live.

Previous: [The SAP GenAI developer role](sap-genai-developer-role.md) · Next: [Clean core and extension options](clean-core-extension-options.md)
