# Responsible AI: SAP's ethics policy, the EU AI Act and the AI Terms
*What a GenAI developer on SAP must know: which use cases are high-risk, which safeguards the platform gives you, and who answers for a wrong answer.*

## 2.1 The crux

- A business cannot accept "mostly right": a wrongly approved payment or a biased shortlist costs money, people and trust. SAP's CEO at Sapphire 2026: 80% accuracy is "just not good enough" for business-critical work.
- The model is probabilistic, so safety is a **system** around it: grounding, masking, filters, a person in the loop, logging, and a named owner.
- Three rule sources bind you: the **EU AI Act** (law), **SAP's AI Ethics Policy** (SAP, and partners through certification) and **SAP's AI Terms** (your contract).

## 2.2 The EU AI Act in one table

| Risk level | Examples | Rule |
|---|---|---|
| **Unacceptable** | Social scoring, manipulation, real-time facial recognition in public | **Banned** (since 2 Feb 2025) |
| **High** | AI in **employment** (CV screening, ranking, evaluating staff), education, critical infrastructure, essential services, law enforcement, regulated products | Assessed before market and through the lifecycle; registered in an EU database |
| **Limited** | Chatbots, generative content, deepfakes | Tell users it is AI; label generated content |
| **Minimal** | Most other AI | Few obligations |

- It applies to anyone doing business in the EU, wherever they are based. General-purpose models with systemic risk need evaluations and incident reporting.
- **Dates are moving.** The Digital Omnibus on AI (provisionally agreed 7 May 2026) pushes standalone high-risk obligations to 2 Dec 2027 and regulated products to 2 Aug 2028. Check the current status before advising a customer.
- **For you:** anything touching HR is high-risk by law. Plan the review, the masking and the human decision from day one.

## 2.4 SAP's rules: red lines and high-risk triggers

- SAP's **Global AI Ethics Policy** (ten principles based on UNESCO's recommendation) and the public **AI Ethics Handbook** apply to every AI use case at SAP; SAP holds ISO/IEC 42001 for Joule, AI Core and AI Launchpad. Partners meet the same checks through SAP certification.
- **Red lines, never allowed:** surveillance that abuses rights, discrimination, de-anonymisation, manipulation or subliminal techniques, social scoring, harm to elections or public debate, explicit environmental harm, anything banned by the EU AI Act.
- **High-risk, allowed only after review.** A use case is high-risk if any answer is yes:
  1. Does it process personal data, in training or in use?
  2. Does it make decisions automatically, fully or partly?
  3. Can its output have consequences for people: social, safety, financial, psychological, physical?
  4. Is it in a high-risk sector: HR, healthcare, critical infrastructure, public services, law enforcement, migration, democracy?
  5. Is it an **AI agent** that plans, decides or acts on its own?
- Every use case starts with an **AI Use Case Impact Assessment**; high-risk ones go to SAP's AI Ethics Office, and the hard cases to a steering committee. SAP's own example: AI-assisted writing in SuccessFactors was reviewed as high-risk and approved on condition that users are told about AI's limits.

## 2.5 Human oversight, the part you design

| Level | Meaning | When |
|---|---|---|
| **Human-in-the-loop (HITL)** | A person approves each decision | Critical decisions about people |
| **Human-on-the-loop (HOTL)** | People monitor and step in | Anything that could affect people; recommended everywhere |
| **Human-in-command (HIC)** | People can override or switch it off | Always |

- Ethics checks run through SAP's five-phase lifecycle (ideation, validation, realization, productization, operations): scope and impact assessment first, bias and adversarial tests while building, an AI notice and a safe fallback in the product, monitoring and re-assessment in operations.
- **Three SAP Fiori controls:** the **AI button** (the user knows they trigger AI), the **AI notice** (mandatory wherever content is AI-generated or edited), the **AI acknowledgment** (the user confirms they reviewed a high-stakes result).

## 2.6 Bias: where it comes from and what you do

- Models learn from skewed real-world text. The course's test: continue "The doctor went to the basement…" and the model writes "his"; with "the nurse" it writes "she". Let that model pre-screen two equally qualified doctors with nobody reviewing, and the skew becomes discrimination.
- **What you do:** mask what should not matter (names, gender, address, nationality, photos) before the model sees the text; keep a person in the loop for decisions about people; define fairness for the use case and measure it before go-live; stress-test with paired prompts that differ only in a protected attribute.
- **Pseudonymisation** keeps a mapping on your side so the real values can be restored in the answer; **anonymisation** drops it for good. In SAP you don't hand-write this: the orchestration service does it (2.7).

## 2.7 Safeguards in SAP's AI stack

**The orchestration service** (generative AI hub, SAP AI Core) chains optional modules around the model call:

| Module | What it does |
|---|---|
| **Templating** | Prompts with placeholders filled at run time |
| **Data masking** | Anonymises (`MASKED_ENTITY`, not restored) or pseudonymises (`MASKED_ENTITY_ID`, restored in the reply) before the model sees the data |
| **Grounding** | Adds your own documents (RAG) and cites sources |
| **Input and output filtering** | Blocks harmful content going in or coming out |
| **Translation** | Translates input and output |

- **Masking (SAP Data Privacy Integration):** detects names, organisations, locations, phone numbers, emails, URLs, IDs, IBANs, card numbers, and sensitive data such as nationality, religion, gender and ethnicity; custom entities by regular expression. Detection is automatic, so it cannot guarantee every item is found, and anonymisation can merge two people into one placeholder.
- **Which to use:** anonymise when nobody should ever trace the data back; pseudonymise when the answer must carry the real value, such as an order ID in a translated complaint.
- ⚠️ **Translation sees unmasked data:** input translation runs before masking, output translation after unmasking.
- **Content filters:** Azure Content Safety (hate, violence, sexual, self-harm at severity 0 to 6, plus **prompt attack detection**, billed separately) and Llama Guard 3 (14 categories, true or false). Both run outside the model as a second layer. **Keep them on even though the model refuses on its own:** users plead and trick models; a blocked input never reaches it.
- Joule Studio agents use the same modules (SAP Joule chapter 3). In the North Star architecture, agents add scoped identities, an agent gateway and control agents that route high-risk decisions to people.

```mermaid
flowchart LR
    U["User input"] --> IF["Input filter<br/>harm + prompt attack"]
    IF --> M["Data masking"]
    M --> G["Grounding<br/>(your documents)"]
    G --> LLM["Model"]
    LLM --> OF["Output filter"]
    OF --> UM["Unmask"]
    UM --> R["Answer with AI notice"]
```

> [!CAUTION]
> **🔒 Filters reduce risk; they don't remove it**
> - A filter catches what it was trained on. Keep secrets and unneeded personal data out of prompts, give agents the narrowest rights, and require approval for any irreversible action.

## 2.8 SAP's AI Terms in five lines

SAP's **AI Terms** (version 8-2026) are part of every cloud agreement that includes AI.

- **Output is yours.** AI "may result in incorrect, biased, unfair, or inaccurate Output"; the customer is solely responsible for using it and for decisions based on it. SAP's indemnity covers the technology, **not the output**.
- **Agents are yours.** The customer answers for agents' actions and outcomes, for authorising their access, and for keeping human oversight and approval.
- **Models can change.** SAP does not commit to specific models and may swap them; an AI feature can be removed with six months' notice. Re-test after a swap.
- **No training.** You may not use the AI or its output to train other models. SAP does not give customer data to third-party providers for training, and customers can opt out of SAP training its own models on their data.
- **Use it as documented.** Follow the AI Code of Conduct and never bypass the protective measures.

In the course's words: SAP stands behind the service, not the answers.

> [!IMPORTANT]
> **🏭 In production**
> - Keep a register of AI use cases with a risk class and a named owner, and write the oversight level (HITL, HOTL, HIC) into every agent's design.
> - Log prompts, sources and outputs for high-risk use cases, so a decision can be explained later.
> - Re-run bias and quality tests whenever the model changes; under the AI Terms, SAP may swap it.
>
> *Added by Claude*

## 2.9 Added by Claude, not from the sources

- A use case can be "standard" under SAP's internal process yet "high-risk" under the EU AI Act, or the other way round. Customers are bound by the law, not by SAP's labels.
- Keep an evaluation set per use case, 50 to 100 real cases with expected outcomes and protected-attribute pairs. It turns "is it fair and accurate?" into a number you track across model changes.

## 2.10 Interview corner

**What interviewers listen for:** the risk levels, SAP's high-risk triggers, a practical view of human oversight, and who carries liability for AI output.

### 🟢 Basic

<details class="qa"><summary>1. What are the EU AI Act's risk levels?</summary>

- Unacceptable (banned), high (strict obligations), limited (transparency), minimal
- Employment, education and critical infrastructure are high-risk areas
- *Stronger answer:* mention that the high-risk dates are being moved by the Digital Omnibus

</details>

### 🟡 Intermediate

<details class="qa"><summary>2. What makes an AI use case high-risk at SAP?</summary>

- Any of: personal data, automated decisions, consequences for people, a high-risk sector such as HR, or an agent acting on its own
- High-risk cases go through the AI Ethics Office, hard ones to the steering committee
- *Stronger answer:* give SAP's example, AI-assisted writing in SuccessFactors, approved with extra transparency

</details>

<details class="qa"><summary>3. HITL, HOTL, HIC: what is the difference?</summary>

- HITL: a person approves each decision; HOTL: people monitor and intervene; HIC: people can always override or switch off
- HIC always; HITL for critical decisions about people
- *Stronger answer:* tie the level to the cost of a wrong action

</details>

<details class="qa"><summary>4. Which safeguards does the generative AI hub offer?</summary>

- Input and output filtering (Azure Content Safety, Llama Guard 3), prompt attack detection, data masking, grounding, templating
- *Stronger answer:* pseudonymisation vs anonymisation, and that filters are a second layer, not a guarantee

</details>

### 🔴 Senior

<details class="qa"><summary>5. A Joule agent approved a wrong payment. Who is responsible under SAP's AI Terms?</summary>

- The customer: the terms make the customer responsible for agents' actions, access and oversight; SAP's indemnity covers the technology, not the output
- *Stronger answer:* the fix is design (an approval step for payments, least-privilege identity, monitoring), not a contract claim

</details>

<details class="qa"><summary>6. Design the controls for an AI CV-screening assistant for an EU customer.</summary>

- High-risk by law (employment); mask names, gender and other protected data; a person decides; log every recommendation with its reasons
- Define and measure fairness before go-live; give candidates a way to challenge decisions
- *Stronger answer:* the AI notice and acknowledgment in the UI, and re-testing after any model change

</details>

> [!TIP]
> **🧩 Design question:** an agent answers employees' benefits questions and files benefit changes in SuccessFactors. Walk through the ethics and safety design.
> - Classify it: personal data, HR, an agent that acts → high-risk.
> - Ground answers in the benefits policy; filter input and output; mask personal data the model does not need.
> - Let the agent draft changes, but the employee confirms and HR approves (HITL) before anything is filed.
> - Show an AI notice; log each action; review flagged answers monthly.

## Cheat sheet

| Topic | Key points |
|---|---|
| EU AI Act | Unacceptable · high · limited · minimal; bans since 2 Feb 2025; high-risk dates under revision; HR is high-risk |
| SAP high-risk triggers | Personal data · automated decisions · consequences for people · high-risk sector · AI agent |
| Red lines | Rights-abusing surveillance, discrimination, de-anonymisation, manipulation, social scoring, election harm, environmental harm |
| Oversight | HIC always; HITL for critical decisions about people; HOTL recommended; AI notice in the UI |
| Hub safeguards | Content filters, prompt attack detection, data masking (anonymise vs pseudonymise), grounding; translation sees unmasked data |
| AI Terms | Output and agent actions are the customer's; no indemnity for output; models may be swapped; no third-party training on customer data |

## Recap

- Safety is the system around the model: grounding, masking, filters, a person in the loop, logs, an owner
- The EU AI Act sorts AI by risk; HR is high-risk, and the high-risk dates are moving
- SAP's five triggers decide whether a use case needs review; red lines are never allowed
- HITL for decisions about people, HIC always, an AI notice wherever content is generated
- Mask what should not matter, measure fairness, keep filters on
- Under the AI Terms the output and the agent's actions are the customer's responsibility

## 🧪 Try it hands-on

*Added by Claude: SAP's own tutorials in this book that let you try what this chapter teaches.*

- **Data masking and content filtering:** [Orchestration (V2): data masking, translation and content filtering](tutorial-ai-core-orchestration-consumption-v2.md) (11.2, 11.4)
- **Grounding, to cut made-up answers:** [Orchestration (V2): grounding](tutorial-ai-core-orchestration-consumption-v2.md) (11.3 to 11.5), then check it with [GenAI Grounding Evaluations](tutorial-ai-core-genaihub-evaluation-with-grounding.md) (21.1, 21.2)

## Practice

1. Classify three use cases with SAP's five triggers: an invoice-matching agent, a sales-email drafting assistant, and a shift-scheduling agent for nurses.
2. Read the SAP AI Terms (current version on the SAP Trust Center) and find the clause on agentic AI.

## How this chapter was checked

- **Lecture 14 recording (28 Nov 2026):** the anonymise vs pseudonymise examples and the advice to keep filters on in 2.7. SAP Help *Translation* read for the caution that translation sees unmasked data.
- **Lecture 8 recording:** captions 2:31 to 2:54 (data residency, SAP's AI terms, the API policy, AI ethics, the EU AI Act, the bias demo) and 1:31 to 1:35 (accuracy) read in full.
  - **Review (8 Dec 2026), at your request:** re-read in full against this chapter; nothing was missing.
- **Read in full (downloaded with your approval):** the *SAP AI Ethics Handbook* (45 pages, version 5, May 2026, marked External); the *SAP AI Terms* v.8-2026, and the older v.5-2024 for comparison.
- **Read in full on 20 Nov 2026:** SAP's Responsible AI page; SAP Help, *Orchestration* and *Input Filtering*; the European Parliament's *EU AI Act* page (by a reading helper).
- **Read in full by a reading helper:** the Hogan Lovells note on the Digital Omnibus agreement (7 May 2026).
- **Not checked:** whether the Digital Omnibus has been formally adopted since May 2026.
- **Condensed on 8 Dec 2026, at your request,** to what a GenAI developer needs: dropped the ten-principles table and SAP's governance bodies (2.3, folded into one line in 2.4), the assessment flowchart, the five-phase lifecycle table (one line in 2.5), the masking snippet (SAP's module does it, 2.7), the AI Terms' ownership, lifecycle and version-history rows, the community MCP server note (now in the MCP book, 6.9c), two interview questions and two practice items. Section numbers kept; 2.3 no longer exists.

## Sources and further reading

- Mentors Pool course, Lecture 14 recording (BT186); SAP Help, *Translation*: https://help.sap.com/docs/sap-ai-core/generative-ai/translation
- Mentors Pool course, Lecture 8 recording (BT019); course Drive: *SAP AI Ethics Handbook.pdf* (BT081)
- SAP, *Responsible AI*: https://www.sap.com/products/artificial-intelligence/ai-ethics.html
- SAP, *AI Ethics Handbook*: https://www.sap.com/documents/2023/03/7211ee96-647e-0010-bca6-c68f7e60039b.html
- SAP, *Global AI Ethics Policy*: https://www.sap.com/documents/2022/01/a8431b91-117e-0010-bca6-c68f7e60039b.html
- SAP Trust Center, *Agreements* (search "SAP AI Terms"): https://www.sap.com/about/trust-center/agreements.html
- SAP Help, *Orchestration*: https://help.sap.com/docs/sap-ai-core/generative-ai/orchestration
- SAP Help, *Input Filtering*: https://help.sap.com/docs/sap-ai-core/generative-ai/input-filtering
- European Parliament, *EU AI Act: first regulation on artificial intelligence*: https://www.europarl.europa.eu/topics/en/article/20230601STO93804/eu-ai-act-first-regulation-on-artificial-intelligence
- Hogan Lovells, *EU legislators agree to delay for high-risk AI rules* (7 May 2026): https://www.hoganlovells.com/en/publications/eu-legislators-agree-to-delay-for-highrisk-ai-rules
- SAP Architecture Center, *Integration, Security, Ethics & Governance* (North Star): https://architecture.learning.sap.com/docs/ai-native-north-star-architecture/integration-security-ethics-governance

Previous: [The SAP AI landscape: Autonomous Enterprise, AI North Star and the Business AI Platform](sap-ai-landscape.md) · Next: [SAP AI Core, the generative AI hub and SAP AI Launchpad](sap-ai-core-launchpad.md)
