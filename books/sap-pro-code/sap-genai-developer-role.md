# The SAP GenAI developer role: what jobs and exams ask for

*What SAP certifies, what an employer asked for in December 2026, and how this book's parts map to both.*

## 1.1 What SAP means by "building with SAP AI"

- SAP Learning has a developer path called **Building with SAP AI**: "Turn AI ideas into enterprise-ready applications and agents".
- It is organised as five goals. Together they are SAP's own outline of the role:

| Goal (SAP Learning) | What it covers | SAP courses named | Exam |
|---|---|---|---|
| 1. Understand enterprise AI development | SAP Business AI Platform, Joule, LLM basics, trust in AI | SL_BAI201, SL_BAIP100, JOU01, AIG01, BAISEC01 | none |
| 2. Build reliable generative AI applications | Generative AI hub, prompt registry, templates, SAP Cloud SDK for AI | AIG00, AIG02 | **C_AIG** |
| 3. Ground AI in trusted enterprise data | Grounding, embeddings, the SAP HANA Cloud vector engine | J4C01, AIG00, AIG03 | none |
| 4. Understand agentic AI and agent patterns | Joule, Joule Work, Joule agents, Joule Studio classic | JOU01, JOU04, SAG01, AIJ100 | none |
| 5. Build AI agents for enterprise workflows | Joule Studio (with n8n workflows), A2A agents, reference architectures | SL_BAIP100, AIJ100, AIJ200, AIG03 | **C_JSD** |

- Each goal lists working code to study. The ones a developer opens first:
  - `SAP-samples/generative-ai-codejam`: generative AI hub hands-on
  - `SAP-samples/sap-genai-hub-with-sap-hana-cloud-vector-engine`: RAG with HANA Cloud
  - `SAP-samples/joule-a2a-agent-toolkit`: your own agent talking to Joule over A2A

```mermaid
flowchart LR
    G1["1 Understand<br/>enterprise AI"] --> G2["2 Generative AI apps<br/>(C_AIG)"]
    G2 --> G3["3 Ground in<br/>enterprise data"]
    G3 --> G4["4 Agent<br/>patterns"]
    G4 --> G5["5 Agents for workflows<br/>(C_JSD)"]
    AB["ABAP track<br/>(C_ABAPD)"] -.-> G5
```

## 1.2 What SAP certifies: three exams for this role

| | **C_AIG** Generative AI Developer | **C_ABAPD** Backend Developer, ABAP Cloud | **C_JSD** Joule Studio Developer |
|---|---|---|---|
| Current version (Dec 2026) | C_AIG_2604 | C_ABAPD_2601, marked *Beta Version* | C_JSD_2610 |
| Format | System-based assessment | System-based assessment in **your own** Eclipse with ABAP Development Tools | Scenario-based: you build agents, then show them in an AI role-play |
| Duration / pass mark | 3 hours / 76% | 3 hours / 67% | 2 hours / 60% |
| Access | Learning Hub subscription | Learning Hub subscription | Free voucher |
| Preparation | Journey *Solving Business Problems using SAP's Generative AI Hub* | Journey *Acquiring Core ABAP Skills* | Journey *Developing with Joule Studio* (required) |

**C_AIG topics** (the page shows 11–20% for each; exact figures in brackets come from the page's data)
1. Leveraging system, user and assistant roles for better prompts (13%)
2. Securing and hardening prompts (15%)
3. Using prompt templates in SAP AI Launchpad (15%)
4. Discovering the generative AI hub interface (15%)
5. Solutions using different models (15%)
6. Problem solving using SAP AI Launchpad (15%)
7. Developing prompts in SAP AI Launchpad (11%)

- The journey's courses: AIG01 (LLM fundamentals), AIG00 (the generative AI hub), AIG02 (prompts, templates, prompt registry), AIG03 (advanced techniques), plus a practice system.

**C_ABAPD topics**
1. Using ABAP and building data models: 61%
2. Designing effective object-oriented code: 21–30%
3. Applying basic techniques and concepts: 11–20%

- SAP says the exam also checks that you can use **Joule for developers** to generate, explain and optimise code: an "AI-augmented" developer role.
- The journey's courses: S4D400 (basic ABAP), S4D401 (deeper ABAP), S4D430 (ABAP Dictionary and CDS), S4D426 (clean core extensibility).
- Your Eclipse and ADT must be on the highest available release on exam day.

**C_JSD in three steps**
1. Check the technical readiness list.
2. Do the journey and its hands-on system, and **build the agents** it asks for.
3. In the exam, an AI avatar asks you to show those agents and answer questions about them.

- The page lists no exam topics. SAP warns that skipping the practice exercises is the most common reason people fail.

> [!WARNING]
> **Exam pages change often.** Versions, pass marks and the free voucher are as read on 17 Dec 2026. Check the certification page before you book.

## 1.3 What an employer asked for (December 2026)

- Four SAP AI developer ads were planned as sources. Three had closed by 17 Dec 2026 (a Dice listing, an SAP role in Bangalore and an EY role); only their titles remained.
- The live one: **SAP BTP AI & Joule Studio Developer**, a lead contract role at Bright Vision Technologies, posted 3 Dec 2026, 12+ years' experience.

**What it asked for**

| Area | Requirement |
|---|---|
| Agents | Custom skills, actions and multi-turn agents in Joule Studio and the generative AI hub |
| Code | Agent tool-execution in Python with LangChain or LangGraph, on BTP Kyma or Cloud Foundry |
| SAP data | S/4HANA OData and REST through the BTP Destination service, with bearer-token propagation |
| Joule artifacts | Design-time artifacts (YAML or JSON schemas) that bind intents to RAP or OData services |
| Prompting | Grounded system prompts, parameter extraction, human review before risky transactions |
| Patterns | Tool calling, context management, deterministic fallbacks on errors |
| Languages | Strong Python or Node.js; JSON schema; OpenAPI |
| Extensions | CAP side-by-side services where caching or staging is needed |

- **Read it as one data point, not the market.** It is a senior US contract role. But it names the same four things as the exams: agents, generative AI hub, S/4HANA APIs and code.

## 1.4 The skill map, and where this book covers it

| Skill | Asked by | This book |
|---|---|---|
| Prompts, templates, prompt registry, model choice | C_AIG, the ad | Part 2 |
| Generative AI hub from code, orchestration, RAG, evaluation | C_AIG, Building with SAP AI goals 2–3, the ad | Part 3 |
| Modern ABAP, CDS, RAP, object orientation | C_ABAPD | Part 4 |
| AI-assisted ABAP (Joule for developers) | C_ABAPD | Part 5 |
| Agents in Python, tool calling, LangGraph | The ad, goal 5 | Part 6 |
| Joule Studio agents, A2A | C_JSD, goal 5, the ad | Part 6 |
| S/4HANA APIs, destinations, token propagation | The ad | Parts 6, 7, 8 |
| Kyma or Cloud Foundry deployment | The ad | Part 8 |
| Human review gates, safe AI | C_AIG ("securing prompts"), the ad | Parts 3, 8 |

**A quick gap check.** List what you already know, and the snippet prints what is left and where to study it:

```python
# skill_gap.py: which skills from the exams and the ad are still open? Run: python skill_gap.py
SKILLS = {
    "prompt templates and registry": "Part 2",
    "generative AI hub from code": "Part 3",
    "RAG on HANA Cloud": "Part 3",
    "CDS and RAP": "Part 4",
    "Joule for developers": "Part 5",
    "agents in Python (LangGraph)": "Part 6",
    "A2A and Joule Studio agents": "Part 6",
    "S/4HANA APIs via destinations": "Parts 6-8",
    "Cloud Foundry or Kyma deployment": "Part 8",
}

def gaps(known: set[str]) -> list[str]:
    return [f"{skill:34} -> {part}" for skill, part in SKILLS.items() if skill not in known]

mine = {"agents in Python (LangGraph)", "generative AI hub from code"}   # change to your own
print(f"{len(SKILLS) - len(gaps(mine))} of {len(SKILLS)} known; still to learn:")
print("\n".join(gaps(mine)))
```

Output:

```text
2 of 9 known; still to learn:
prompt templates and registry      -> Part 2
RAG on HANA Cloud                  -> Part 3
CDS and RAP                        -> Part 4
Joule for developers               -> Part 5
A2A and Joule Studio agents        -> Part 6
S/4HANA APIs via destinations      -> Parts 6-8
Cloud Foundry or Kyma deployment   -> Part 8
```

✅ *Verified: run with Python 3.12; output as shown (details at the end).*

## 1.5 How to use this book

- **Assumed:** Python, classic ABAP from ECC, and basic GenAI ideas. Python and LLM basics are not taught again.
- **Order:** Parts 1 to 3 first. Then Part 4 (the S/4HANA ABAP bridge) and Part 6 (agents) can run in parallel. Parts 7 and 8 need both. Part 9 combines everything.
- **Exams on the way:**
  - C_AIG after Parts 2 and 3
  - C_ABAPD after Parts 4 and 5
  - C_JSD after Part 6, using its own hands-on system
- **Every chapter:** a level badge, runnable code where possible, graded interview questions, and its sources.

> [!IMPORTANT]
> **🏭 In production**
> - A certificate gets you shortlisted; a working project gets you hired. Keep the code of every exercise in your own Git repository.
> - Training tenants expire. Write code that reads keys and URLs from the environment, so it moves to a new tenant in minutes.
>
> *Added by Claude*

## 1.6 Added by Claude, not from the sources

- **Your ECC years are an asset, not a gap.** Business processes, BAPIs and custom-code knowledge are what generic AI developers lack; Part 4 adds the S/4HANA layer on top.
- **Exams test SAP's tools, jobs test judgement.** Expect interview questions on why a design is safe, what it costs and how you tested it, which no multiple-choice exam asks.
- **Re-read job ads every few months.** Titles move fast (Joule Studio developer, SAP AI engineer, BTP AI developer); the skills underneath change more slowly.

## 1.7 Interview corner

**What interviewers listen for:** a clear picture of what an SAP GenAI developer builds, the SAP tools by name, and honest examples of your own work.

### 🟢 Basic

<details class="qa"><summary>What does an SAP GenAI developer do?</summary>

- Builds AI features and agents on SAP's platform: generative AI hub, grounding on SAP data, Joule agents.
- Connects them to SAP systems through APIs and destinations, with the user's permissions.
- Writes code in Python, and ABAP where the feature lives inside S/4HANA.
- *Stronger answer:* name one business process you would improve and what the agent would do in it.

</details>

<details class="qa"><summary>Which SAP certifications fit this role?</summary>

- C_AIG for the generative AI hub, C_JSD for Joule Studio agents, C_ABAPD for ABAP Cloud.
- C_AIG and C_ABAPD are system-based; C_JSD asks you to build agents and present them.
- *Stronger answer:* say which one you would take first and why, given your background.

</details>

### 🟡 Intermediate

<details class="qa"><summary>Why would a company hire an SAP GenAI developer instead of a general AI engineer?</summary>

- SAP data sits behind APIs, authorisations and business rules that a general engineer doesn't know.
- SAP's AI services add masking, filtering and grounding with compliance already handled.
- Agents must respect the user's permissions in S/4HANA, through destinations and token propagation.
- *Stronger answer:* give an example where a direct database read would bypass SAP authorisations, and how you would avoid it.

</details>

### 🔴 Senior

<details class="qa"><summary>How would you build an AI team's skills for an S/4HANA programme?</summary>

- Pair ABAP developers (RAP, CDS, clean core) with Python developers (AI Core, agents).
- Train both on the generative AI hub, destinations and security basics.
- Set shared standards: Git, tests for prompts and agents, human review on risky actions.
- *Stronger answer:* tie certifications to project milestones rather than collecting them up front.

</details>

> [!TIP]
> **🧩 Design question:** You have three months to become hireable as an SAP GenAI developer. Which two projects would you build, which exam would you take, and how would you show the result?

## Cheat sheet

| Exam | Version (Dec 2026) | Format | Pass | Book parts |
|---|---|---|---|---|
| C_AIG | C_AIG_2604 | System-based, 3 h | 76% | 2, 3 |
| C_ABAPD | C_ABAPD_2601 (beta) | System-based in own ADT, 3 h | 67% | 4, 5 |
| C_JSD | C_JSD_2610 | Build agents + AI role-play, 2 h | 60% | 6 |

## Recap

- SAP's own developer path has five goals, from AI basics to agents for workflows.
- Three exams fit the role: C_AIG, C_ABAPD and C_JSD, each now hands-on rather than multiple choice.
- The live job ad asked for agents, the generative AI hub, S/4HANA APIs through destinations, and Python.
- The book's parts follow the same map; your ECC background covers the business side.

## Practice

1. Run `skill_gap.py` with your own skills and save the output; re-run it after each part.
2. Find one current SAP AI developer job ad and map each requirement to a part of this book.
3. Open the three certification pages and note today's versions and pass marks.

## How this chapter was checked

- **Read in full on 17 Dec 2026:** the SAP Learning pages for C_AIG, C_ABAPD and C_JSD, and *Building with SAP AI*.
  - Exam versions and exact topic percentages come from data embedded in the certification pages; the visible pages show ranges.
- **Job ads:** four planned. Read in full: the freehire listing of Bright Vision Technologies' role (posted 3 Dec 2026).
  - Not read, closed when checked: Dice (Senior SAP AI Developer), SAP careers (ABAP Developer along AI, filled), EY (Junior SAP Developer, AI & Data).
- **Run with Python 3.12:** `skill_gap.py` printed the output shown.

## Sources and further reading

- SAP Learning, *SAP Certified - SAP Generative AI Developer* (C_AIG): https://learning.sap.com/certifications/sap-certified-associate-sap-generative-ai-developer
- SAP Learning, *SAP Certified - Backend Developer - ABAP Cloud* (C_ABAPD): https://learning.sap.com/certifications/sap-certified-associate-back-end-developer-abap-cloud
- SAP Learning, *SAP Certified - Joule Studio Developer* (C_JSD): https://learning.sap.com/certifications/sap-certified-joule-studio-developer
- SAP Learning, *Building with SAP AI*: https://learning.sap.com/artificial-intelligence/building-with-sap-ai
- freehire (from Indeed), *SAP BTP AI & Joule Studio Developer*, Bright Vision Technologies: https://freehire.me/jobs/sap-btp-ai-joule-studio-developer-bright-vision-technologies-ur3dsvr7
- GitHub, SAP-samples: `generative-ai-codejam`, `sap-genai-hub-with-sap-hana-cloud-vector-engine`, `joule-a2a-agent-toolkit` (linked from *Building with SAP AI*)

Next: [Low-code vs pro-code at SAP](low-code-vs-pro-code.md)
