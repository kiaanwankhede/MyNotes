# SAP AI

## 1. The SAP AI landscape

### 1.1 The Autonomous Enterprise

- **Autonomous Enterprise:** people set the direction, AI carries out the work.
- Five autonomous domains: Finance, Spend, Supply Chain, Human Capital Management and Customer Experience.
- **Domain → assistants → agents → skills**
  - Each domain holds assistants.
  - Each assistant holds several agents, and each agent several skills.
- A domain assistant hides which product does the work.
  - An HR person states the goal, say "hire 30 contract staff for the peak season".
  - Joule finds the right agents in whatever products the company runs.
- The Autonomous Suite is largely a repackaging of existing SAP cloud products with AI on top.

### 1.2 What is available today, and what is coming

- **SAP Discovery Center:** What is released
  - The Discovery Center lists AI features per product, with a commercial type: **Base** (in the product licence) or **Premium** (AI units per request).
- **SAP Road Map Explorer:** What is planned

### 1.3 Accelerated adoption

- **RISE with SAP** (existing customers): SAP commits to activating three Joule Assistants in the first year.
- **SAP GROW** (net-new customers): get the full Joule Assistants portfolio at onboarding.
- Both run on SAP's agent-led migration toolchain: SAP LeanIX, SAP Signavio, SAP Cloud ALM and more.

### 1.4 The AI North Star architecture: four layers

| Layer | What sits there |
|---|---|
| **Experience** | Joule: the new front end for users, in chat, in apps and on desktop and mobile |
| **Process** | The autonomous domains of the Autonomous Suite, with their assistants and agents |
| **Foundation** | SAP Business Data Cloud and the SAP Knowledge Graph: business data and its meaning |
| **Platform** | The SAP Business AI Platform, on which everything is built and governed |

- Read it top-down: a user asks Joule, a domain agent does the work, the data and its meaning come from the foundation, and the platform runs and governs it all.
- Classic ERP is a **system of record**.
- SAP's North Star adds a **system of context**: data, process knowledge, decision history, interactions and their meaning, connected so agents can reason with them.

### 1.5 The SAP Business AI Platform

- SAP describes it as the foundation to build, give context to, and govern AI across SAP and non-SAP systems.
- **It does not replace BTP.**

### 1.6 The models underneath

- Joule and its agents run on large language models. Most come from SAP's partners, through the generative AI hub in SAP AI Core.
- On 12 May 2026 SAP and Anthropic announced a plan to embed Claude as "a primary reasoning and agentic capability" across SAP's AI-enabled portfolio.

**SAP's own models**

| Model | What it is |
|---|---|
| **SAP-ABAP-1** | SAP's first model specialised in ABAP |
| **SAP-RPT-1** | Tabular foundation models: they predict from a handful of example rows in a table, with no model training per use case. The current version discussed by SAP is RPT-1.6 |

**SAP-RPT-1 in practice**
- RPT-1 is a "relational pretrained transformer", developed by SAP, for classification and regression on table data.
- **The prompt is a table.** It holds context rows with known values, and the cells to predict marked `[PREDICT]`.
- One API call returns the prediction, learned from the context rows. No training or fine-tuning step is needed.
- Deploy it in SAP AI Core through the foundation-models scenario: executable `aicore-sap`.
- **The model stores nothing.** Keep the table in your database (HANA or any other), send the rows with each request, and write the predictions back. Otherwise you predict, and pay, again next time.

### 1.7 AI applications, autonomous agents and grounding

| | AI application | Autonomous agent |
|---|---|---|
| **Interaction** | One request, one answer, then it stops | Given a goal, it plans and acts in a loop until done |
| **Tools** | None, or a fixed one | Calls tools, APIs and other agents as needed |

**Why models hallucinate, and how grounding helps**
- A model answers from patterns in its training data.
- Asked about something it never saw, it makes a confident best guess. A wrong but plausible guess is a **hallucination**.
- Grounding, in two steps:
  1. Store your documents as embeddings in a vector store, for example SAP HANA Cloud's vector engine.
  2. At question time, retrieve the most relevant passages and give them to the model with the question.
- Two ways to build it in SAP:
  - **No code**, with the Document Grounding service of the generative AI hub (an API that stores, embeds and retrieves your documents)
  - **Pro code**, with your own pipeline on SAP HANA Cloud's vector engine

### 1.8 SAP's assistants and your own agents

- SAP-delivered assistants, agents and skills come preconfigured with the SAP cloud products. Users see the ones their roles allow.
- They are designed for a **clean core**: the closer your system is to standard, the better they work. Heavily customised processes need custom agents and skills, built in Joule Studio.

**Releasing a custom agent or skill**

| Target | Who can use it |
|---|---|
| **Private environment** (sandbox) | You, and anyone you add, while you develop and test |
| **Shared environment** | The users given access to it, wherever Joule appears: BTP cockpit, S/4HANA, SAP Build Work Zone, SAP Analytics Cloud |

- **An agent is your proxy.** It can do what the signed-in user is allowed to do, and nothing more. The backend roles still decide.
- Access to the agent itself is managed in SAP Build (Joule Studio's lobby); access to the data is managed in the backend.
- What an agent can automate in S/4HANA (trainer): anything with an API. Every Fiori app has one, so configuration and master-data steps behind Fiori apps can be driven by agents.
- To remove or monitor agents company-wide, SAP points to the governance layer: **SAP AI Agent Hub**.

### 1.9 Where SAP AI may run, and SAP's API policy

**Cloud first**
- Joule assistants and agents are built for SAP's cloud ERP. S/4HANA Cloud Private Edition usually gets features first, as it has more customers; Public Edition follows.

**Where your data goes when SAP AI calls a partner model**
- Partner LLMs usually run on a hyperscaler, not in SAP's own data centres. The data does leave SAP's landscape.
- SAP's enterprise contracts with model providers keep it in the region you chose.

**SAP's commitments**
- Customer data is not given to third-party model providers to train their models.
- With a third-party hosted model, data is sent only for processing and is not stored by the provider.
- Customers can opt out of SAP using their data to train SAP's own models.

**SAP's API policy and outside AI tools**
- SAP's API policy prohibits two uses of SAP APIs, except through SAP-endorsed architectures and pathways:
  - connecting autonomous or generative AI systems that plan, select or execute sequences of API calls
  - scraping or large-scale extraction and replication of data

## 2. Responsible AI

### 2.1 The rules that bind you

- Three rule sources bind you:
  - the **EU AI Act** (law)
  - **SAP's AI Ethics Policy** (SAP, and partners through certification)
  - **SAP's AI Terms** (your contract)

### 2.2 The EU AI Act in one table

| Risk level | Examples | Rule |
|---|---|---|
| **Unacceptable** | Social scoring, manipulation, real-time facial recognition in public | **Banned** |
| **High** | AI in **employment** (CV screening, ranking, evaluating staff), education, critical infrastructure, essential services, law enforcement, regulated products | Assessed before market and through the lifecycle; registered in an EU database |
| **Limited** | Chatbots, generative content, deepfakes | Tell users it is AI; label generated content |
| **Minimal** | Most other AI | Few obligations |

- **For you:** anything touching HR is high-risk by law. Plan the review, the masking and the human decision from day one.

### 2.3 Bias: where it comes from and what you do

- Models learn from skewed real-world text.
- **What you do:** mask what should not matter (names, gender, address, nationality, photos) before the model sees the text.
- **Pseudonymisation** keeps a mapping on your side so the real values can be restored in the answer; **anonymisation** drops it for good.
- In SAP you don't hand-write this: the orchestration service does it.

### 2.4 Safeguards in SAP's AI stack

- The orchestration service (generative AI hub, SAP AI Core) chains optional modules around the model call:
  - **Templating:** Prompts with placeholders filled at run time
  - **Data masking**
  - **Grounding**
  - **Input and output filtering**
  - **Translation**

### 2.5 SAP's AI Terms in five lines

- **Output is yours.** AI "may result in incorrect, biased, unfair, or inaccurate Output"; the customer is solely responsible for using it and for decisions based on it. SAP's indemnity covers the technology, not the output.
- **Agents are yours.** The customer answers for agents' actions and outcomes, for authorising their access, and for keeping human oversight and approval.
- **Models can change.** SAP does not commit to specific models and may swap them; an AI feature can be removed with six months' notice.
- **No training.** You may not use the AI or its output to train other models. SAP does not give customer data to third-party providers for training, and customers can opt out of SAP training its own models on their data.
- **Use it as documented.** Follow the AI Code of Conduct and never bypass the protective measures.
