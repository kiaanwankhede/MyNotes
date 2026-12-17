# The SAP GenAI developer role: what you build, how you decide, what employers ask for

*The platform SAP wants you to build on, the decision you make before writing any code, the work SAP calls good practice, and what 12 live job ads asked for in December 2026.*

## 1.1 The platform you build on: SAP's AI-native North Star

- SAP publishes a target architecture for AI on its Architecture Center: the **AI-native North Star**. SAP calls it a direction, not a product plan or roadmap.
- It rests on three premises:
  1. Models that reason are the baseline.
  2. **Context** (grounding AI in business data and its meaning) makes the reasoning relevant.
  3. Agents and assistants that plan, act and learn turn it into outcomes.
- Everything sits on one **SAP Business AI Platform**, in four layers:

| Layer | SAP's shift | What lives there | Where you work as a developer |
|---|---|---|---|
| **User experience** | Static → adaptive | Joule and Joule Work as the main entry; Fiori stays for transactional work | Your agent shows up in Joule; your UI if you build one |
| **Process** | Predefined → agentic | SAP, custom and partner agents; apps expose APIs and events as *capabilities* | Custom agents; APIs your agents call; extensions of SAP's agents |
| **Foundation** (AI and data) | System of record → **system of context** | Models (SAP's own such as SAP-RPT, third-party LLMs) in one generative AI hub; HANA Cloud vector and knowledge graph engines; Business Data Cloud data products; SAP Knowledge Graph | Prompts, RAG, embeddings, model choice, data products |
| **Platform** | Hosting apps → running agents | Agent runtime, sandbox, identity, observability, governance; agentic SDKs; Cloud Foundry and Kyma | Deploying, securing and monitoring what you built |

```mermaid
flowchart TB
    U["User experience<br/>Joule, Joule Work, Fiori"] --> GW["Agent Gateway / MCP<br/>(every call governed)"]
    GW --> P["Process layer<br/>SAP, custom and partner agents<br/>apps as capability providers"]
    P --> F["Foundation layer<br/>generative AI hub, SAP-RPT, HANA Cloud vector + graph,<br/>Business Data Cloud, SAP Knowledge Graph"]
    F --> PL["Platform layer<br/>agent runtime, identity, sandbox, observability"]
    GW <-. "A2A" .-> X["Non-SAP agent platforms"]
```

**SAP's worked example** (Vision page)
- A finance analyst asks Joule to resolve high-value disputes that are likely to delay payment.
- Joule routes the request to an agent that spans sales, ERP and service.
- The agent asks SAP Knowledge Graph which APIs and data products to use, and checks how similar disputes were resolved before.
- It acts on its own; only exceptions and policy-bound decisions go to a person. Each result feeds back as a verified outcome.

**Words SAP uses for the developer's job** (North Star key terms)

| Term | SAP's meaning, in short |
|---|---|
| Context engineering | Assembling the right authorised, current and relevant context for an AI call |
| Harness engineering | Wrapping models and agents in enterprise controls: identity, policy, sandboxing, memory, observability, evaluation |
| Specification engineering | Defining an agent's behaviour, limits and success measures precisely enough to test them |
| Agentic orchestration | Coordinating agents, tools, APIs, events and data so a goal is split, acted on and checked |
| Agent identity | An agent's own identity, with scoped permissions and an audit trail |
| Semantic grounding | Anchoring AI output in metadata, domain models and authorisation rules |
| Human-in-the-loop | A person approves or overrides high-risk AI actions |

> [!TIP]
> SAP's own ABAP AI developer ad (1.6) lists "Agentic Engineering", "Context Engineering" and "Evaluation and Benchmark Engineering" as skills. These terms are where interviews are heading.

## 1.2 Five platform rules every SAP AI developer must know

From the North Star FAQ (4 Nov 2026) and SAP's news article (8 Jun 2026):

1. **The LLM is never the security check.** The system of record (S/4HANA, SuccessFactors…) enforces authorisation on every call the agent makes.
2. **Agents act as a principal.** On behalf of a user, the user's context and permissions travel with the call (principal propagation); the agent can be limited to a subset, for example no deletes. An autonomous agent gets its own identity, scoped permissions and audit trail. SAP's short version: "the model reasons but the harness governs".
3. **Read from data products, write through APIs.** Business Data Cloud data products serve reading and analytics (with their own authorisation rules); changes go through the application's APIs, exposed to agents as MCP tools through **SAP Integration Suite's MCP gateway**.
4. **One gateway for agents.** The **Agent Gateway** is the central entry for agents: authentication, principal propagation, tenancy and policy. External agents reach Joule agents over **A2A**.
   - Status differs across SAP's own pages: the FAQ (4 Nov 2026) plans general availability "around SAP TechEd 2026"; the AI Golden Path (26 Oct 2026) says not yet available, outbound only.
5. **Not "agents everywhere".** Deterministic logic burns no tokens. SAP expects rules where rules work, and shows AI cost per agent.

> [!CAUTION]
> **🔒 Never let an agent read SAP tables directly or hold a powerful technical user.** It bypasses the authorisation the system of record would enforce and makes the agent's permissions impossible to audit. Use released APIs with the user's identity (rule 2), or a scoped agent identity.

## 1.3 The first judgement: rules, ML, an LLM or an agent?

Before any code, SAP's **AI Golden Path** (26 Oct 2026) asks which approach a problem needs. It cites a Forbes figure that 95% of enterprise AI initiatives deliver no measurable return, and checks four things first: business impact, data availability, technical feasibility and organisational readiness.

```mermaid
flowchart TD
    A{"Repetitive work, data-driven decisions,<br/>patterns or content?"} -- no --> NA["Process redesign or<br/>a human decision"]
    A -- yes --> B{"Solvable with if/then rules?"}
    B -- yes --> RPA["Traditional automation<br/>(rules, RPA)"]
    B -- no --> C{"Prediction from historical data,<br/>and no text generation?"}
    C -- yes --> D{"One table, classification<br/>or regression?"}
    D -- yes --> RPT["SAP-RPT<br/>(no training)"]
    D -- no --> ML["Task-specific model<br/>(HANA PAL or AI Core)"]
    C -- no --> E{"Fixed steps, or simple<br/>rules pick the next step?"}
    E -- yes --> LOW["LLM call, maybe with RAG<br/>(embedded or a Joule skill)"]
    E -- no --> F{"Skills in the Agent Harness<br/>cover it?"}
    F -- yes --> SK["Skills-based agent<br/>(no code)"]
    F -- no --> G["Code-based agent:<br/>pro-code (IDE) or prompt-driven path"]
```

**The four approaches, with SAP's examples**

| Approach | Use when | SAP's examples | SAP tools |
|---|---|---|---|
| **Relational foundation model** (SAP-RPT) | Structured data, classification or regression, labelled history | Churn, credit risk, payment delays, completing sales orders | SAP-RPT via AI Core or HANA SQL; up to 2,048 or 65,536 rows of context; GPU, so not for answers under 200 ms |
| **Classic ML** | Time series, anomalies, clustering; or RPT doesn't fit (latency, data locality) | Sensor anomalies, long-range demand forecasts, large catalogues | HANA PAL (in-database, under 10 ms), custom models on AI Core |
| **LLM, with or without RAG** | Unstructured text; one LLM call (plus a retrieval step) is enough | Summarise, translate, extract from documents, Q&A | Generative AI hub, orchestration, HANA Cloud vector engine |
| **Agent** | Several steps, planning, tool use, memory, acting over time | Resolving disputes across systems | Skills in the Agent Harness first; then Joule Studio or code-based agents |

- **Two paths to an agent** (Golden Path): a *prompt-driven* path in Joule Studio, or a *pro-code* path in your IDE for complex custom logic. Both produce the same kind of code-based agent on the same runtime.
- **Pro-code agents, SAP's stack:** the SAP Cloud SDK for AI (Python, Java, TypeScript), a framework such as LangGraph, AG2, CrewAI, Smolagents, Google ADK or Pydantic AI, the generative AI hub, HANA Cloud, and Cloud Foundry or Kyma.

The same tree as code, so you can test your own use cases:

```python
# choose_approach.py: SAP's AI Golden Path decision tree, simplified. Run: python choose_approach.py
def choose_approach(p: dict) -> str:
    if not p.get("repetitive_or_data_driven"):
        return "no AI: redesign the process or keep the human decision"
    if p.get("rules_suffice"):
        return "traditional automation (rules, RPA)"
    if p.get("predict_from_history") and not p.get("generates_text"):
        if p.get("single_table") and p.get("task") in {"classification", "regression"}:
            return "SAP-RPT (relational foundation model, no training)"
        return "task-specific model (HANA PAL or custom model on AI Core)"
    if p.get("steps") == "one" or p.get("fixed_sequence") or p.get("simple_rules_pick_next"):
        return "LLM call, maybe with RAG (embedded, or a Joule skill if conversational)"
    if p.get("harness_skills_cover_it"):
        return "skills-based agent (no code)"
    return "code-based agent (pro-code IDE path, or prompt-driven in Joule Studio)"

cases = {
    "Predict late customer payments": {"repetitive_or_data_driven": True, "predict_from_history": True,
                                       "single_table": True, "task": "classification"},
    "Spot sensor anomalies":          {"repetitive_or_data_driven": True, "predict_from_history": True,
                                       "task": "anomaly detection"},
    "Summarise supplier emails":      {"repetitive_or_data_driven": True, "generates_text": True, "steps": "one"},
    "Block orders over credit limit": {"repetitive_or_data_driven": True, "rules_suffice": True},
    "Resolve disputes across systems": {"repetitive_or_data_driven": True, "generates_text": True,
                                        "steps": "many", "harness_skills_cover_it": False},
}
for name, problem in cases.items():
    print(f"{name:33} -> {choose_approach(problem)}")
```

Output:

```text
Predict late customer payments    -> SAP-RPT (relational foundation model, no training)
Spot sensor anomalies             -> task-specific model (HANA PAL or custom model on AI Core)
Summarise supplier emails         -> LLM call, maybe with RAG (embedded, or a Joule skill if conversational)
Block orders over credit limit    -> traditional automation (rules, RPA)
Resolve disputes across systems   -> code-based agent (pro-code IDE path, or prompt-driven in Joule Studio)
```

✅ *Verified: run with Python 3.12; output as shown (details at the end).*

## 1.4 What the work is: SAP's catalogue of AI capabilities

SAP's **Business AI Platform Best Practices** site (`btp-ai-bp.docs.sap`, formerly *BTP AI Best Practices*) is the closest thing to a job description of daily work. It has 25 released best practices, in two views:

**Functional view: what AI does in a business use case** (6 groups, 27 capabilities)

| Group | Capabilities |
|---|---|
| Information analysis and processing | Summarise, translate, sentiment, Q&A on a knowledge base, classify, extract from documents, analyse images |
| Content creation | Generate text from general or company knowledge, review and refine text, generate or describe images |
| Conversational interaction | Chat with applications, chat with analytics |
| Decision support | Recommendations, clustering, forecasting, anomaly detection, scenario simulation, ranking alternatives |
| Coding assistance | Synthetic data, code generation, code review, documentation, test generation |
| Agentic workflows | Agentic workflows |

**Technical view: how it is built**

| Area | Best practices | SAP's recommendation visible publicly |
|---|---|---|
| Generative AI | Model access; prompt templating; data masking; content filtering | Keep prompts in the **prompt registry**, not as strings in code |
| RAG | Document grounding (S3, SharePoint, SAP DMS, Work Zone, SFTP); vector RAG on HANA Cloud; graph RAG | The managed **document grounding** service suits most enterprise cases; the Vector API when you need control |
| Agentic AI | Concepts; Joule Studio (create, extend); pro-code agents; MCP; security and governance | **LangGraph** for production pro-code agents; security mapped to the OWASP Top 10 for LLM applications |
| Predictive AI | Regression, forecasting, classification, clustering, anomalies, custom models | Prepare and evaluate data in HANA with PAL and `hana_ml` |
| AI services | Document AI, SAP-RPT, custom Joule skills, Translation Hub, consumption monitoring | Use the service before building your own |

- **The lifecycle** (Golden Path): Explore and discover (including defining evaluations) → Design → Deliver → Run and scale → Evaluate and improve → Extend.
- **SAP's do and don't** (Golden Path): prompts in the prompt registry, not hard-coded; SAP's AI SDK, not your own LLM integration.

> [!NOTE]
> **Most of the best-practices detail needs a free SAP account.** Without signing in, each page shows only its overview; the key choices, SDKs and reference code open after you log in with your own SAP account.

## 1.5 What a professional build looks like today

- **SAP's Developer Center** describes the new Joule Studio flow in six phases (chapter 2 shows SAP's live TechEd demo of it):
  1. Intent
  2. Requirements, grounded in SAP Knowledge Graph
  3. Specification
  4. Solution: Python code, an agent card, MCP tools through the Agent Gateway
  5. Testing: unit tests and AI evaluations
  6. Deployment
- The result is a **Python agent running as an A2A server** on SAP's managed runtime, registered in Joule Work, governed in SAP AI Agent Hub and monitored in SAP Cloud ALM.
- The local tool is the Joule Studio CLI (`@sap/joule-studio-cli`, Node.js 24 or later): `jl init claude` or `jl init opencode`, `jl mcp start`, `jl solution deploy`.
- **Your own agents** reach Joule through A2A ("bring your own agent"), with a 60-second window for a synchronous reply and callbacks after that (Golden Path).

## 1.6 What employers asked for: 12 live job ads

All 12 were open on 17 Dec 2026 and read in full: six in India, three in Europe, three in the US.

| # | Role | Employer | Where | Years | Type |
|---|---|---|---|---|---|
| A1 | ABAP AI Developer, Industry AI | SAP | Gurgaon | 5+ | Builder |
| A2 | Application Engineering Specialist | SAP | Bangalore | 3+ | Builder and innovation lead |
| A3 | SAP Business AI (Joule and basic ABAP) Consultant II | Deloitte | 7 Indian cities | 2–5 | Builder |
| A4 | Custom Software Engineer (SAP Gen AI Hub) | Accenture | 4 Indian cities | 7.5+ | Builder and architect |
| A5 | Package Consultant, SAP BTP | IBM | Bangalore | 5–10 | Consultant |
| A6 | SAP AI & Automation Developer | NTT DATA | Bengaluru | 2+ | Builder |
| B1 | Senior Consultant SAP AI Development & Gen AI | Deloitte | 9 German cities | experienced | Builder |
| B2 | Forward Deployed AI Engineer | SAP | London | several levels | At the customer |
| B3 | Senior AI Engineer SAP | msg global | Milan | 5+ (2+ in AI) | Builder and architect |
| B4 | SAP AI Transformation Consultant | Deloitte | 31 US cities | 2+ | Consultant |
| B5 | SAP Development Consultant, Resources/Energy | Accenture | 44 US locations | 3+ | Builder |
| B6 | SAP BTP AI & Joule Studio Developer | Bright Vision Technologies | Remote, US | 12+ | Builder (lead, contract) |

**How often each skill appeared** (required or preferred, out of 12)

| Skill | Ads | | Skill | Ads |
|---|---|---|---|---|
| SAP BTP platform | **11** | | Joule Studio (building agents) | 6 |
| Working with clients and business | **10** | | CAP | 6 |
| S/4HANA or SAP APIs (OData, REST) | **9** | | AI evaluation and testing | 6 |
| SAP AI Core | **9** | | Security and responsible AI | 6 |
| Generative AI hub, orchestration | **9** | | ABAP Cloud, RAP, CDS | 5 |
| Prompt engineering | 8 | | JavaScript, TypeScript, Node.js | 5 |
| RAG and grounding | 8 | | Classic ML, data science | 5 |
| Python | 7 | | HANA Cloud vector engine | 4 |
| Agent frameworks | 7 | | ABAP classic | 4 |
| Joule (using, configuring) | 7 | | MCP | 3 |
| SAP certification (always optional) | 7 | | A2A | 2 |

- **Rarely asked:** SAPUI5 (1), AI Launchpad (1), Integration Suite (2), Docker or MLOps (2), CI/CD (2). **Never asked:** Document AI.
- **Agent frameworks named:** LangChain and LangGraph (3 ads), Semantic Kernel, CrewAI, Claude SDK (1 each).

**What the numbers say**
- **The core of the job:** BTP, S/4HANA APIs, AI Core and the generative AI hub appear in 9 to 11 ads. Prompting, RAG, agents and Python follow at 7 to 8.
- **Python or ABAP covers 10 of 12 ads.** The two that name neither (A5, B4) are configuration-and-workshop consultant roles.
- **Business contact is near universal** (10 of 12): requirements, demos, workshops, explaining AI to non-technical people.
- **Certifications help but are never required:** 7 ads prefer one. Named: C_AIG (A4, B4), C_JSD (B4), ABAP Cloud and BTP (B5), and SAP's *Positioning SAP Business AI* exam (A4).
- **CAP appears in half the ads** (4 required, 2 preferred), as the usual way to build side-by-side services.
- **Entry is possible:** five ads accept 2 to 3 years (A2, A3, A6, B4, B5).
- **Pay, where shown:** Milan €55,000–65,000; Deloitte US $82,600–162,800; Accenture US $54,400–205,800 depending on the state.
- **SAP's own signals:** daily use of AI coding tools is expected (A1, B2); SAP's forward-deployed role values the ability to learn "over familiarity with any particular technology stack" (B2).

> [!WARNING]
> **Twelve ads are a snapshot, not a survey.** They show which skills travel together; they don't measure the market. No live ad from an end-customer company (rather than SAP or a consultancy) could be found on 17 Dec 2026, so that side is missing.

## 1.7 What SAP certifies, and how you get certified

| | **C_AIG** Generative AI Developer | **C_ABAPD** Backend Developer, ABAP Cloud | **C_JSD** Joule Studio Developer |
|---|---|---|---|
| Version (Dec 2026) | C_AIG_2604 | C_ABAPD_2601 (beta) | C_JSD_2610 |
| Format | System-based, 3 h | System-based in your own Eclipse with ADT, 3 h | Build agents, then show them in an AI role-play, 2 h |
| Pass mark | 76% | 67% | 60% |
| What it tests | Prompt roles, securing prompts, templates, the generative AI hub, different models, problem solving in SAP AI Launchpad | ABAP and data models (61%), object-oriented design (21–30%), basic techniques (11–20%); Joule for developers | The agents you built in its practice system; no topic list |
| Preparation | Journey *Solving Business Problems using SAP's Generative AI Hub* (AIG00–AIG03) | Journey *Acquiring Core ABAP Skills* (S4D400, S4D401, S4D430, S4D426) | Journey *Developing with Joule Studio* (required) |

**Buying an attempt** (SAP's certification page)
- **Stand-alone:** two attempts (two exams, or one exam twice) and 10 hours of practice system, valid 12 months. SAP shows "price upon request"; the real price appears only in the SAP Store checkout.
- **India Edition:** the same two attempts, for individual buyers in India.
- **SAP Learning Hub:** four attempts a year, extended practice systems, live sessions, and the yearly *stay certified* assessments, which are only available through Learning Hub.
- **C_JSD:** a free voucher for one attempt until 31 Dec 2026.
- All exams are now practical and open-book: system-based or scenario-based.

## 1.8 Your gap check, weighted by the ads

The skills and counts below are the developer skills from 1.6. Mark what you know; the script ranks the rest by how often employers asked for them.

```python
# skill_gap.py: rank missing skills by how many of the 12 ads asked for them. Run: python skill_gap.py
ADS = 12
DEMAND = {   # skill: (ads asking, chapter in this book)
    "BTP platform": (11, "Part 8"),            "S/4HANA or SAP APIs": (9, "Part 6"),
    "SAP AI Core": (9, "Part 3"),              "generative AI hub": (9, "Part 3"),
    "prompt engineering": (8, "Part 2"),       "RAG and grounding": (8, "Part 3"),
    "Python": (7, "assumed"),                  "agent frameworks": (7, "Part 6"),
    "Joule Studio": (6, "Part 6"),             "AI evaluation": (6, "Part 3"),
    "security and responsible AI": (6, "Part 8"), "ABAP Cloud, RAP, CDS": (5, "Part 4"),
    "HANA Cloud vector engine": (4, "Part 3"), "MCP": (3, "Part 6"), "A2A": (2, "Part 6"),
}

def report(known: set[str]) -> None:
    covered = sum(n for skill, (n, _) in DEMAND.items() if skill in known)
    total = sum(n for n, _ in DEMAND.values())
    print(f"demand covered: {100 * covered // total}%  ({covered} of {total} skill mentions)")
    gaps = sorted(((n, s, c) for s, (n, c) in DEMAND.items() if s not in known), reverse=True)
    for n, skill, chapter in gaps[:6]:
        print(f"  {skill:28} asked in {n:2} of {ADS} ads -> {chapter}")

report({"Python", "prompt engineering", "agent frameworks", "RAG and grounding"})   # change to your own
```

Output:

```text
demand covered: 30%  (30 of 100 skill mentions)
  BTP platform                 asked in 11 of 12 ads -> Part 8
  generative AI hub            asked in  9 of 12 ads -> Part 3
  SAP AI Core                  asked in  9 of 12 ads -> Part 3
  S/4HANA or SAP APIs          asked in  9 of 12 ads -> Part 6
  security and responsible AI  asked in  6 of 12 ads -> Part 8
  Joule Studio                 asked in  6 of 12 ads -> Part 6
```

✅ *Verified: run with Python 3.12; output as shown (details at the end).*

- The example profile is a typical GenAI developer from outside SAP: strong on generic AI, weak on SAP's platform. The fastest gains are AI Core, the generative AI hub and SAP APIs.

## 1.9 A learning path and a portfolio

**Free SAP resources** (SAP Developer Center, *Extend with AI*)
- The 11-part **Joule Studio CodeJam** and SAP's Joule Studio tutorials (AP invoice extension, balance confirmation, budget variance and others)
- The **SAP-RPT playground** (`rpt.cloud.sap`) and the open model on Hugging Face (experiments only; production use goes through AI Core)
- The **RAG on HANA cookbook** on the Architecture Center, the AI skills library (`skills.cloud.sap`) and the best-practices site (1.4)
- SAP-samples on GitHub, for example `generative-ai-codejam` and `joule-a2a-agent-toolkit`

**How this book is ordered**

| Book part | Answers which ads' needs |
|---|---|
| 2–3: prompts, models, the SAP AI platform from code | AI Core, generative AI hub, prompting, RAG, evaluation (8–9 ads each); C_AIG |
| 4–5: S/4HANA ABAP and AI inside ABAP | ABAP Cloud, RAP, CDS (5 ads); C_ABAPD |
| 6: agents in Python | Agent frameworks, Joule Studio, MCP, A2A, SAP APIs (3–9 ads); C_JSD |
| 7–8: data, integration, production | BTP, security, governance (6–11 ads) |
| 9: projects | Proof of all of the above |

**A portfolio that matches the ads**, in order of value
1. A RAG service on HANA Cloud through the generative AI hub, with an evaluation script (AI Core, hub, RAG, evaluation).
2. A LangGraph agent that calls an S/4HANA OData API through a destination with the user's identity (agents, SAP APIs, security).
3. A Joule Studio agent, or your own agent connected to Joule over A2A (Joule Studio, A2A).
4. A RAP service in ABAP Cloud that your agent uses as a tool (ABAP, clean core).

> [!IMPORTANT]
> **🏭 In production**
> - Show governance in every portfolio project: whose identity the agent uses, what it may not do, and how you would audit it. Interviewers listen for it, because the platform rules in 1.2 make it mandatory.
> - Put the evaluation next to the demo: a small set of test questions with expected answers, and the score. It answers "how do you know it works?" before anyone asks.
> - Training tenants expire. Read keys and URLs from the environment, so the project moves to a new tenant in minutes.
>
> *Added by Claude*

## 1.10 Added by Claude, not from the sources

- **Your ECC years count.** Business processes, BAPIs and custom code are what generic AI developers lack, and 10 of 12 ads expect you to talk to the business. Part 4 adds the S/4HANA layer.
- **Learn SAP's vocabulary as well as the tech.** "System of context", "harness", "principal propagation", "clean core" and "data product" are how SAP teams talk; using them correctly signals experience.
- **Re-read ads every quarter.** Titles change fast (Joule Studio developer, forward-deployed AI engineer, AI transformation consultant); the skill core in 1.6 changes more slowly.

## 1.11 Interview corner

**What interviewers listen for:** a clear picture of the platform, a reasoned choice of approach, the security rules for agents, and honest examples of your own work.

### 🟢 Basic

<details class="qa"><summary>What does an SAP GenAI developer build?</summary>

- AI features and agents on SAP Business AI Platform: LLM calls with prompts and RAG, predictions with SAP-RPT or ML, and agents that use SAP APIs as tools.
- They connect to SAP systems with the user's identity, and run on SAP's runtime, Cloud Foundry or Kyma.
- Most roles also involve the business: requirements, demos, explaining results.
- *Stronger answer:* give one process you would improve, the approach you would choose, and why.

</details>

<details class="qa"><summary>What are the four layers of SAP's AI-native North Star?</summary>

- User experience (Joule as the entry), process (agents and apps as capabilities), foundation (models, data, knowledge graph), platform (runtime, identity, governance).
- They rest on three premises: reasoning models, business context, agents that act.
- *Stronger answer:* explain "system of record to system of context" and what that means for grounding.

</details>

### 🟡 Intermediate

<details class="qa"><summary>How do you decide between SAP-RPT, classic ML, an LLM call and an agent?</summary>

- Rules first: if if/then logic solves it, no AI.
- Prediction from tabular history: SAP-RPT without training, or HANA PAL for time series, anomalies and low latency.
- Text in or out, one step: an LLM call, with RAG if it needs company knowledge.
- Several steps with planning and tools: an agent, starting with skills before custom code.
- *Stronger answer:* mention cost and latency, for example RPT is GPU-based and not for answers under 200 ms, and deterministic logic burns no tokens.

</details>

<details class="qa"><summary>How does an agent stay within a user's permissions?</summary>

- The LLM is not the security check; the system of record authorises every call.
- The user's context travels with the call (principal propagation); the agent may be limited to a subset.
- Writes go through application APIs exposed as MCP tools; reads can use data products with their own rules.
- *Stronger answer:* add the Agent Gateway as the central policy point and agent identities for autonomous agents.

</details>

### 🔴 Senior

<details class="qa"><summary>A customer wants "agents everywhere" in finance. How do you respond?</summary>

- Run the decision tree per process: many steps are rules or a single LLM call.
- Agents where planning across systems pays off, with human approval on policy-bound decisions.
- Define evaluations and cost per agent before building; deterministic paths burn no tokens.
- *Stronger answer:* propose two pilots with measurable outcomes (for example days sales outstanding) and a governance setup (agent identities, audit, AI Agent Hub) before scaling.

</details>

> [!TIP]
> **🧩 Design question:** A buyer wants help with late supplier deliveries: predict which purchase orders will be late, explain why, and suggest a new date for approval. Which parts use SAP-RPT, an LLM and an agent, which APIs does it call, and whose identity does it use?

## Cheat sheet

| Situation | Approach | SAP tool |
|---|---|---|
| If/then logic works | Rules, automation | Business rules, Process Automation |
| Tabular prediction | Relational foundation model | SAP-RPT via AI Core |
| Time series, anomalies, < 10 ms | Classic ML | HANA PAL |
| Text in or out, one step | LLM (+ RAG) | Generative AI hub, HANA Cloud vector |
| Many steps, tools, memory | Agent | Agent Harness skills, Joule Studio, LangGraph + SAP Cloud SDK for AI |
| Agent needs SAP data to read | Data product | Business Data Cloud |
| Agent needs to change SAP data | Released API as MCP tool | Integration Suite MCP gateway |

## Recap

- SAP's North Star: four layers on one Business AI Platform, with context as the difference between generic and enterprise AI.
- Platform rules: the LLM never authorises; agents act with the user's identity or their own scoped one; read from data products, write through APIs.
- The first judgement is the approach: rules, SAP-RPT, classic ML, an LLM call or an agent.
- The 12 ads agree on a core: BTP, SAP APIs, AI Core, the generative AI hub, prompting, RAG, agents, Python, and talking to the business.
- Certifications are preferred, never required; a governed, evaluated portfolio project says more.

## Practice

1. Run `choose_approach.py` on three processes from your ECC years. Do you agree with every answer?
2. Run `skill_gap.py` with your own skills. Pick the top two gaps and the chapters that close them.
3. Find one live SAP AI ad, tag it with the skills in 1.6, and see whether it changes the ranking.
4. Answer the design question in writing, including the identity each call uses.

## How this chapter was checked

- **Rewritten on 17 Dec 2026, at your request** ("deep research, the best"), the same day the first version was published. Section numbers changed; the master rows were updated.
- **Read in full on 17 Dec 2026:**
  - SAP Architecture Center, AI-native North Star: *Vision* (updated 23 Oct 2026, with its two diagrams), *Frequently Asked Questions* (4 Nov 2026), *Key Terms* (13 May 2026)
  - SAP Architecture Center, *AI Golden Path* (26 Oct 2026): the landing page and the pages *Technology Decision Tree* (all five decision graphs), *Build AI Agents*, *GenAI Applications*, *Classic ML Scenarios*, *Joule Skills*. Not read: *Predictive & Tabular AI*, *Document AI*.
  - SAP News, *SAP's AI-Native North Star Architecture* (8 Jun 2026)
  - SAP Developer Center, *Extend with AI*
  - SAP, *SAP Certification* (global and India pages, with the FAQ and buying conditions)
  - The certification pages for C_AIG, C_ABAPD and C_JSD, and SAP Learning's *Building with SAP AI*
- **Read partly:** *SAP Business AI Platform Best Practices*: all public pages (home, both views, section overviews, glossary, about, agentic concepts). The detail of each practice needs an SAP account login and was not read.
- **Job ads:** 12 read in full on 17 Dec 2026, each tagged against one fixed list of 33 skills (required or preferred) before counting. About 14 more were checked and found closed, removed or behind a login.
- **Run with Python 3.12:** `choose_approach.py` and `skill_gap.py` printed the outputs shown.
- **Not checked:** exam prices (SAP shows them only at checkout).

## Sources and further reading

**SAP architecture and guidance**
- SAP Architecture Center, *AI-native North Star: Vision*: https://architecture.learning.sap.com/docs/ai-native-north-star-architecture/vision
- SAP Architecture Center, *AI-native North Star: FAQ*: https://architecture.learning.sap.com/docs/ai-native-north-star-architecture/frequently-asked-questions
- SAP Architecture Center, *AI-native North Star: Key Terms*: https://architecture.learning.sap.com/docs/north-star-arch/ai-native-northstar-arch/key-terms
- SAP Architecture Center, *AI Golden Path*: https://architecture.learning.sap.com/docs/ai-golden-path
- SAP News, *SAP's AI-Native North Star Architecture* (8 Jun 2026): https://news.sap.com/2026/06/sap-ai-native-north-star-architecture-technical-backbone-autonomous-enterprise/
- *SAP Business AI Platform Best Practices*: https://btp-ai-bp.docs.sap/
- SAP Developer Center, *Extend with AI*: https://developers.sap.com/ai/

**Certifications**
- SAP, *SAP Certification*: https://www.sap.com/training-certification/sap-certification.html (India: https://www.sap.com/india/training-certification/sap-certification.html)
- SAP Learning, C_AIG: https://learning.sap.com/certifications/sap-certified-associate-sap-generative-ai-developer
- SAP Learning, C_ABAPD: https://learning.sap.com/certifications/sap-certified-associate-back-end-developer-abap-cloud
- SAP Learning, C_JSD: https://learning.sap.com/certifications/sap-certified-joule-studio-developer
- SAP Learning, *Building with SAP AI*: https://learning.sap.com/artificial-intelligence/building-with-sap-ai

**Job ads** (open on 17 Dec 2026; ads close quickly)
- A1 SAP, ABAP AI Developer: https://jobs.sap.com/en/jobs/744000164722679/abap-ai-developer-industry-ai-energy-and-natural-resources/
- A2 SAP, Application Engineering Specialist: https://jobs.sap.com/en/jobs/744000163653490/application-engineering-specialist/
- A3 Deloitte USI, SAP Business AI (Joule and Basic ABAP) Consultant II: https://usijobs.deloitte.com/en_US/careersUSI/JobDetail/USI-EH-FY27-L35-NSE-TAX-ERP-SAP-Business-AI-Joule-and-Basic-ABAP-Tax-Technology-Services-Consultant-II/364400
- A4 Accenture, Custom Software Engineer: https://accenture.wd103.myworkdayjobs.com/en-US/AccentureCareers/job/Chennai/Custom-Software-Engineer_ATCI-5330642-S1944792
- A5 IBM, Package Consultant SAP BTP: https://careers.ibm.com/en_US/careers/JobDetail?jobId=145950
- A6 NTT DATA, SAP AI & Automation Developer: https://careers-inc.nttdata.com/job/Bengaluru-SAP-AI-&-Automation-Developer-KA/1451680800/
- B1 Deloitte Germany, Senior Consultant SAP AI Development & Gen AI: https://job.deloitte.com/job-senior-consultant-sap-ai-development-gen-ai-mwd-_49892
- B2 SAP, Forward Deployed AI Engineer: https://jobs.sap.com/en/jobs/744000167605329/forward-deployed-ai-engineer/
- B3 msg global, Senior AI Engineer SAP: https://careers.msg-global.com/job/Milano-Senior-AI-Engineer-SAP-Mila/1448479933/
- B4 Deloitte US, SAP AI Transformation Consultant: https://apply.deloitte.com/en_US/careers/JobDetail/SAP-AI-Transformation-Consultant-SAP-BAIP/375652
- B5 Accenture US, SAP Development Consultant: https://accenture.wd103.myworkdayjobs.com/en-US/AccentureCareers/job/Chicago-Accenture-Tower-Corp/SAP-Development-Consultant---Resources-Energy_R00352794
- B6 Bright Vision Technologies (via freehire), SAP BTP AI & Joule Studio Developer: https://freehire.me/jobs/sap-btp-ai-joule-studio-developer-bright-vision-technologies-ur3dsvr7

Next: [Low-code vs pro-code at SAP](low-code-vs-pro-code.md)
