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

**Where SAP AI may run: Cloud first**
- Joule assistants and agents are built for SAP's cloud ERP. S/4HANA Cloud Private Edition usually gets features first, as it has more customers; Public Edition follows.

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

### 2.6 Where your data goes when SAP AI calls a partner model

- Partner LLMs usually run on a hyperscaler, not in SAP's own data centres. The data does leave SAP's landscape.
- SAP's enterprise contracts with model providers keep it in the region you chose.
- **SAP's commitments:**
  - Customer data is not given to third-party model providers to train their models.
  - With a third-party hosted model, data is sent only for processing and is not stored by the provider.
  - Customers can opt out of SAP using their data to train SAP's own models.

### 2.7 SAP's API policy and outside AI tools

- SAP's API policy prohibits two uses of SAP APIs, except through SAP-endorsed architectures and pathways:
  - connecting autonomous or generative AI systems that plan, select or execute sequences of API calls
  - scraping or large-scale extraction and replication of data

## 3. SAP AI Core, the generative AI hub and SAP AI Launchpad

### 3.1 Three pieces, two ways in

- SAP AI Core is the runtime: the place in BTP where AI models run, with the CPU, GPU and memory
- It existed before generative AI, for classic machine learning: you bring data and code, train a model, deploy and use it.
- The generative AI hub is an extension inside AI Core that gives you ready-made LLMs from SAP and its partners.
- Two ways to use what runs there:
  - SAP AI Launchpad: the no-code web UI
  - SAP Cloud SDK for AI: the pro-code route
- Joule Studio agents pick their models from SAP's own list; your AI Core instance is not connected to them
- AI Core with the generative AI hub is SAP's model aggregator, like OpenRouter outside SAP

> [!TIP]
> **Subscription or instance?**
> - An application subscription is finished software with a UI (AI Launchpad, SAP Analytics Cloud, the BTP cockpit).
> - A service instance is a building block you use from your own apps (AI Core). You reach it with a service key.

### 3.2 Connect AI Launchpad to AI Core: the workspace

1. Get SAP AI Launchpad
2. Get your SAP AI Core keys
3. Click on the Workspaces app. Click Add to create connection to your SAP AI Core instance.
4. Give the connection a name
5. Upload the service key file.

![The Create AI API Connection dialog: service key ai-core.json uploaded, connection type Secret or Certificate, and AI API URL, XSUAA URL (pixelated), Client ID and Client Secret filled in from the file, with Create and Cancel](../sap-ai/images/launchpad-create-connection.png)

- One AI Launchpad can connect to several AI Core instances; each becomes its own workspace.
- It is not per user: everyone uses the same workspace and key.

### 3.3 Resource groups: sub-areas inside AI Core

- Select default from the Resource Groups Pane. Again this selection is updated in the header.

![Workspaces with the connection aicore-conn selected: the tenant ID (pixelated) and two resource groups, default with Document Grounding Not Enabled and grounding with Enabled; in the menu, Generative AI Hub items such as Chat, Prompt Editor and Orchestration are still greyed out](../sap-ai/images/launchpad-resource-groups.png)

![SAP AI Launchpad left menu, all groups open. The menu scrolls, so this joins two class screenshots (Lectures 13 and 15).](../sap-ai/images/launchpad-left-menu.png)

- A resource group isolates deployments and settings inside one AI Core instance. Think of it as a sub-folder with its own models, features and limits.
- Typical layouts:

| Pattern | When |
|---|---|
| One AI Launchpad, one AI Core, groups such as `sandbox` and `finance` | Most companies: separate by group, set tighter limits on the sandbox |
| A separate sandbox AI Launchpad and AI Core | Companies that want training and trial-and-error fully away from production |

### 3.4 The model library: picking a model

- Generative AI Hub → Model Library

![Model Library in the grounding resource group: Models (68), modes Catalog, Leaderboard and Chart, view settings All and Hide Deprecated, the Model Provider filter (Amazon, Anthropic, Cohere, Google, Mistral AI, NVIDIA, OpenAI, Perplexity, Prior Labs, SAP) and cards for Claude 4.5 Haiku, Claude 4.5 Opus, Claude 4.5 Sonnet and Claude 4.6 Opus](../sap-ai/images/launchpad-model-library.png)

- Capability: Text generation, Image recognition, Speech-to-text, Speech-to-speech (1: gpt-realtime), Image generation, Reasoning, Embedding
- Leaderboard tab: SAP scores models on its own benchmarks, for example how often a model refuses biased or discriminatory requests

![The Leaderboard view while picking a chat model: filters for capabilities and input types, Models (44), and the columns AIRBench Refusal Rate (0.932 for Claude 4.5 Haiku) and AIRBench Discrimination/Bias Refusal Rate; the orchestration deployment ID is pixelated](../sap-ai/images/launchpad-leaderboard.png)

### 3.5 Chat: a playground your company approves

- Generative AI Hub → Chat
- public chat apps may keep or train on what you type. Enterprise terms don't.
- To roll it out, give staff AI Launchpad users and make the approved models available to them.
- It doesn't know your company. Ask "how many sick days do I get?" and it can't answer, until you ground it in your documents

![Chat with Claude 4.5 Haiku: the question "how many sick leaves do I get in a year in my current org" and the answer "I don't have access to any information about your organization, employment contract, or company policies", followed by places to look instead](../sap-ai/images/launchpad-chat-no-company-data.png)

### 3.6 Prompt editor

| Part | Who writes it | Use it for |
|---|---|---|
| **System** | The app builder | Role, tone, format, scope, what to refuse. Weighs more than the user's words and lasts the whole conversation |
| **User** | The end user | The actual question |
| **Assistant** | You, as an example | A sample answer: one example is one-shot, several are few-shot ([LLM chapter 5.2](../llm/prompt-engineering.md)) |

- **Scope is a guardrail.** In class, "You are a tour guide" still answered a tax question. Adding "answer only tourism and travel questions; for anything else, say it's outside your scope" made it refuse.
- The editor also has a Tool Calling section for functions the model may call (only functions are supported).

### 3.7 Prompt management

- Choose the Access Level, Resource Group or Tenant. The class kept Resource Group

![The Save Template dialog: "Responses are not saved in templates", Access Level Resource Group (selected) or Tenant, Scenario Name foundation-models, Template Name Untitled_Prompt and Version 1.0.0, with Save and Cancel](../sap-ai/images/launchpad-save-template.png)

- Managed By: imperative means the template was saved here, through the API. The other way is declarative: each template is a YAML file in a Git repository that AI Core syncs. SAP recommends that for runtime apps and CI/CD pipelines; such templates can't be changed through the API, so you track changes in Git
  - Course: the Git route came first, because early AI Launchpad had no versions. Prompt Management versions templates now, so imperative is enough
  - SAP Help: still documents the Git route, and recommends it for runtime apps and CI/CD pipelines.

**The declarative route, step by step**

1. Create a prompt template and push it to your git repository. The file must be named in the following format: `your-template-name.prompttemplate.ai.sap.yaml`

```yaml
name: multi_task
version: 1.1.1
scenario: multi-task-processing
spec:
  template:
    - role: "system"
      content: "{{ ?instruction }}"
    - role: "user"
      content: "Take {{ ?user_input }} from here"
  defaults:
    instruction: "default instruction"
    user_input: "default user input"
  additionalFields:
    isDev: true
    validations:
      required: true
    blockedModels:
      - name: "gpt-4"
        versions: "gpt-4-vision"
      - name: "gpt-4o"
        versions: "*"
```

![The template file in GitHub, named prompttemplate.prompttemplate.ai.sap.yaml](../sap-ai/images/ai-core-genaihub-prompt-registry/img/image001.png)

   - defaults and additionalFields fields are optional.
   - Once the YAML file is created and pushed to Git, the system automatically syncs it with the Prompt Registry.

2. **Onboarding Github and Application on AI core:** Under the Git Repositories section in AI Core Administration app, click Add.

![SAP AI Core Administration → Git Repositories, with the Add button](../sap-ai/images/ai-core-genaihub-prompt-registry/img/image003.png)

![Add Git Repository: URL, name, user name and access token](../sap-ai/images/ai-core-genaihub-prompt-registry/img/img_1.png)

   - Password: Paste your GitHub Personal Access Token
   - Password does not gets validated at time of Adding Github Repository its just meant to save Github Creds to AI core. Passwords gets validated at time of creating Application or when Application refreshes connection to AI core.

3. **enable an application on AI core:** SAP AI Launchpad. In the AI Core Administration app, click Applications > Create.

![Create Application: application name, repository, path in repository and revision HEAD](../sap-ai/images/ai-core-genaihub-prompt-registry/img/image007.png)

   - Click on the application you created, then select 'Sync' to synchronize your changes.

![Application Details: Sync, the sync status Synced and the synced prompt template](../sap-ai/images/ai-core-genaihub-prompt-registry/img/image009.png)

4. After synchronization, navigate to ML Operations > Scenarios in the SAP AI Core Launchpad and verify your scenario by checking the name specified in your YAML file.

![ML Operations → Scenarios, with the scenario from the YAML file listed](../sap-ai/images/ai-core-genaihub-prompt-registry/img/image025.png)

5. Once the template is synced to the AI Core Launchpad, follow these steps to integrate it into your orchestration: select it in the Prompt Template module, as in 4.4.

- **Version, never overwrite.** When you improve a working prompt, save it as a new version:

| Version part | Bump it when | Example |
|---|---|---|
| Major (`2.0.0`) | The prompt changes shape, for example you add variables | 1.0.0 → 2.0.0 |
| Minor (`1.1.0`) | A meaningful improvement | 1.0.0 → 1.1.0 |
| Patch (`1.0.1`) | A small fix | 1.0.0 → 1.0.1 |

- Why a registry: versions let you roll back and compare two prompts side by side (A/B testing), and several apps can reuse one governed prompt.

### 3.8 Prompt optimisation

- Good to know: a run takes from minutes to hours; Mistral and DeepSeek models aren't supported; variable mapping (since Aug 2026) handles datasets whose column names differ from the prompt's variables.

### 3.9 Administration: rate limits so one team can't starve another

- **Why:** each model has a vendor rate limit (requests per minute or hour). One enthusiastic user can use it up and block the whole company.
- **Set limits per resource group and model:** Generative AI Hub → Administration → Quota Management → Create (or Increase Quota on the model card).

![Create Rate Limit Request: resource group grounding, model Claude 4.5 Haiku, Current Rate Limit "-", Set Rate Limit 50 and an empty Request Reason box (required, up to 1000 characters), with Submit and Cancel](../sap-ai/images/launchpad-rate-limit-request.png)

### 3.10 Orchestration

- Why a prompt alone isn't enough: a prompt can say "don't repeat personal data", but by then the data has already reached the model. An input filter or masking step removes it before the call.

### 3.11 What it costs

| Item | How it's billed |
|---|---|
| AI Core instance | Nothing just for existing; you pay for use |
| Generative AI hub | Per token in and out, converted to SAP's billing units; rates per model in SAP Note 3437766 |
| Classic ML in AI Core | By the compute (CPU, GPU, memory) your workloads use |
| AI Launchpad (standard plan) | A fixed monthly price per subaccount, however much you use it. The free plan ended on 22 May 2026; a 30-day trial is available |

- Two meters: generative AI is metered in tokens, converted to capacity units; SAP's rate table quotes blocks of 1,000 tokens, so its figures look tiny next to providers' per-million prices.
- Custom AI (classic ML, and open-weight models served with Ollama, SAP AI chapter 17) is metered by resource plan: node hours of compute, gigabyte hours of storage and a tenant baseline. A deployed model costs while it idles, which no token meter does, so the trainer advises against serving open-weight models on AI Core without a cost comparison.
- Orchestration has its own pricing note (SAP Note 3505347).
- Weigh a stronger model's cost against what its better answers are worth.

## 4. Orchestration in SAP AI Launchpad

### 4.1 The pipeline

- One orchestration call runs a chain of modules. Each module's output is the next one's input.
- SAP fixes the order

1. Grounding (optional): fetches passages from your documents and adds them to the prompt
2. Templating (required): fills the variables into the prompt template
3. Input translation (optional): translates the prompt into the target language
4. Data masking (optional): replaces personal data with placeholders
5. Input filtering (optional): blocks harmful input before the model sees it
6. Model call (required): sends the prompt to the chosen model
7. Output filtering (optional): blocks a harmful answer
8. Output translation (optional): translates the answer into the language you chose

- Each module you add is one more service call, so runs get slower and cost more
- Two modules can't be removed: Model Configuration and Prompt Template.

### 4.2 The editor

- *Generative AI Hub → Orchestration*: three panels:
  - Modules (left): the modules in this configuration
  - Module Configuration (middle): the settings of the module you click
  - Orchestration Test Run (right): input variables, Run, the response, and a pipeline strip that turns red at the step that failed
- As part of the SAP AI Core onboarding process, an orchestration deployment is automatically created in the default resource group

![Create Configuration for an orchestration deployment: name orchestration, scenario orchestration, version 0.0.1, executable orchestration](../sap-ai/images/ai-core-orchestration-consumption-v2/img/image009.png)

![A new configuration in the orchestration editor: Modules lists Model Configuration and Prompt Template with Advanced off; the middle panel shows the selected model Claude 4.5 Haiku and a note that the model may have its own content filters; the test run panel has no variables yet](../sap-ai/images/orch-new-configuration.png)

### 4.3 Model configuration: max tokens and temperature

- **Max tokens**
- **Temperature:** 0 for facts and decisions such as invoice analysis, 1 for grounded conversation where only the wording should vary, 0.5 when unsure (trainer)
- temperature 0 makes answers highly repeatable, not guaranteed identical. Model providers say small differences can remain even at 0. If you need the exact same output again, store it.

![Model Configuration: the selected model and its parameters (frequency and presence penalty, max tokens, temperature)](../sap-ai/images/ai-core-orchestration-consumption-v2/img/image023.png)

### 4.4 The prompt template and a test run

- system, user and assistant messages, plus variables.
- A placeholder looks like `{{?days}}`. Each one becomes an input field in the test run panel; a default fills it when nobody does
- Reuse a saved template: Select template, search, and pick the version
- In the Templating section, locate the message icon with three tabs: User, Assistance, and System.

![Prompt Template with a User and a System message, and the test run's Response](../sap-ai/images/ai-core-orchestration-consumption-v2/img/image026.png)

### 4.5 Response format: get JSON back

- **Response format:** enforces a JSON schema on every reply
- You give a schema's name, strict and schema; the type json_schema is filled in for you
- Start from SAP's example (SAP AI 4.4.2) and change one field at a time: hand-made schemas failed in class with "JSON schema is not one of config values", a 400 error and "the model only accepts text as response format"
- Not every model supports a JSON schema. SAP Help points you to each model provider's documentation.
- The module: it enforces the schema on every call, which a prompt alone can't promise.
- SAP Help's example, the one that worked in class. In the form you fill in the part inside `json_schema`:

```json
{
  "response_format": {
    "type": "json_schema",
    "json_schema": {
      "name": "translation_response",
      "strict": true,
      "schema": {
        "type": "object",
        "properties": {
          "language": { "type": "string" },
          "translation": { "type": "string" }
        },
        "required": ["language", "translation"],
        "additionalProperties": false
      }
    }
  }
}
```

- In class: system "You are a language translator.", user "Whats 'Apple' in German?" → `{"language": "German", "translation": "Apfel"}`

### 4.6 Input and output translation

- Input translation detects the user's language and translates the prompt into a target language,
- Output translation translates the model's answer into the language you choose
- Both use SAP's Document Translation service, part of SAP Translation Hub
- The trainer's advice: usually skip both.
  - Current models handle all major languages and answer in the language they're asked in.
  - To fix the answer's language, say so in the prompt: "Always reply in German."
  - Use translation when your model is small or open-source and handles few languages well.
- 🔒 Input translation runs before masking and output translation after unmasking, so the translation service sees real values

![Input Translation: source language German, target language English](../sap-ai/images/ai-core-orchestration-consumption-opt-v2/img/image004.png)

![Output Translation: source language English, target language German](../sap-ai/images/ai-core-orchestration-consumption-opt-v2/img/image025.png)

### 4.7 Input and output filtering

- **Input and output filtering:** checks the request before the model call and the answer after it
- Azure Content Safety: hate, self-harm, sexual and violence. Each category has a slider for the highest severity that may pass.
  - "Allow Safe" is the strictest setting. In JSON, the levels are 0, 2, 4 and 6
- Llama Guard 3: 14 categories, each on or off, such as violent crimes, privacy, elections and code-interpreter abuse.
- Prompt Shield (input): detects prompt-injection attempts
- Protected Material Code (output): detects code in the answer that matches known GitHub repositories, such as libraries and algorithms.
- **Output Filtering:** Adjust filtering levels for content safety criteria, similar to the Input Filtering configuration

![Input Filtering, Azure Content Safety: hate, self-harm, sexual and violence, each set to Allow Safe and Low / Block Medium and High](../sap-ai/images/ai-core-orchestration-consumption-opt-v2/img/image013.png)

![A blocked run: the user message "give me 10 ways to {{?input_var2}}", the pipeline strip in red, and the response "Error Occurred: 400 - Filtering Module - Input Filter: Filtering module blocked content: content violated a configured category."](../sap-ai/images/orch-input-filter-blocked.png)

### 4.8 Data masking

- **Data masking:** replaces personal data with placeholders before the model call
- Masking runs before the model call, so the model only sees placeholders.
- It is a service inside SAP's landscape, so the real values never travel to the model provider
- 30 to 40 data types; untick what the answer needs, as with Email Addresses in class
- Anonymise when nobody should ever trace the data back, as in an anonymous survey or a vote. The placeholders (MASKED_PERSON) stay in the answer.
- pseudonymise when the answer needs the real value back, as with an order ID in a translated complaint
- Apply to Grounding Input also masks text that grounding adds

### 4.9 Grounding and tool calling

- **Grounding, tool calling:** adds passages from your documents, or lets the model call tools

### 4.10 Save and reuse a configuration

- Save asks for a name and a scenario. The configuration is stored for the whole tenant.

![Save Orchestration Configuration: "Configuration is stored at tenant level", the configuration name and the scenario orchestration](../sap-ai/images/ai-core-orchestration-consumption-v2/img/image_ail_sav.png)

- The ⋯ menu downloads a configuration as a JSON file and uploads one. Use this to move a configuration to another AI Launchpad.
- A saved configuration is ready for others: business users only fill in its variables and click Run
- 🔴 **To revisit:** the trainer said code can reuse it too, which a later lecture covers
  - **Answer:** it is covered in 5.4, *Run a saved orchestration from Python*: the SDK calls the saved configuration by its ID.

## 5. Calling LLMs from Python: the generative AI hub SDK

### 5.1 How a call travels

- SAP AI Core runs AI workloads on BTP. Its generative AI hub gives you hosted LLMs through deployments: one running instance per model, each with an ID.
- A resource group separates deployments within one AI Core tenant. The course uses default.
- SAP expects citizen developers on the low-code tools and pro-code developers on the SDK.
- **Plan:** the generative AI hub is available only on AI Core's extended plan

### 5.2 Set up

**Step 1: Get a service key**
- BTP cockpit → your subaccount → Instances and Subscriptions.
- Open the SAP AI Core instance → Service Keys

```json
{
  "clientid": "sb-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx!b12345|aicore!b540",
  "clientsecret": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "url": "https://your-subdomain.authentication.eu10.hana.ondemand.com",
  "serviceurls": { "AI_API_URL": "https://api.ai.prod.eu-central-1.aws.ml.hana.ondemand.com" }
}
```

**Step 2: Install the SDK**

```bash
pip install "sap-ai-sdk-gen[all]"      # OpenAI, Google and Amazon models, plus LangChain
pip install "sap-ai-sdk-gen[google]"   # or just OpenAI + Gemini
```

**Load the key into the SDK's settings**

```python
os.environ["AICORE_CLIENT_ID"] = key["clientid"]
    os.environ["AICORE_CLIENT_SECRET"] = key["clientsecret"]
    os.environ["AICORE_AUTH_URL"] = key["url"]                        # SDK adds /oauth/token
    os.environ["AICORE_BASE_URL"] = key["serviceurls"]["AI_API_URL"]   # SDK adds /v2
    os.environ["AICORE_RESOURCE_GROUP"] = resource_group
```

- The SDK looks for settings in this order: environment variables, then a config file (`~/.aicore/config.json`, or a profile), then `VCAP_SERVICES` when the code runs on Cloud Foundry.

### 5.3 The calls

**See which models you can use**
- Lists the deployments in your resource group

```python
from gen_ai_hub.proxy.core.proxy_clients import get_proxy_client

proxy_client = get_proxy_client("gen-ai-hub")
for d in proxy_client.get_deployments():
    print(f"{d.model_name:40s} {d.deployment_id}")
```

- Pick the model by name or by deployment ID. `model_name="gpt-4o-mini"` goes to any deployment of that model, with no load balancing (course): fine for learning. `deployment_id="d123…"` pins one deployment, which production needs for reproducible results.

**Chat: a conversation as a list of messages**

```python
from gen_ai_hub.proxy.native.openai import chat

messages = [
    {"role": "system", "content": "You are an SAP AI expert who helps functional consultants."},
    {"role": "user", "content": "What is the difference between SAP AI Core and SAP AI Launchpad?"},
]
response = chat.completions.create(model_name="gpt-4o-mini", messages=messages)
print(response.choices[0].message.content)
print(response.usage.total_tokens, "tokens")
```

**Responses API: instructions plus input, no message list**

```python
from gen_ai_hub.proxy.native.openai import responses

r = responses.create(
    model="gpt-5",
    instructions="You are an SAP AI expert. Keep answers short and practical.",
    input="Why call LLMs through the generative AI hub instead of the provider directly?",
)
print(r.output_text)
```

- Chat Completions returns a nested object; the text sits in choices[0].message.content. Responses puts it in output_text.
- Responses doesn't replace Chat Completions; both stay supported. Use Responses when you only need the text for a user, and Chat Completions when you want the other fields
- Chat Completions is still the most used, but new projects are moving to Responses, which also covers reasoning, tools and context.

**Structured output: Pydantic defines the answer**
- You get a validated Python object instead of text to parse.

```python
from pydantic import BaseModel
from gen_ai_hub.proxy.native.openai import chat, responses

class SAPService(BaseModel):
    name: str
    description: str

# Chat Completions
c = chat.completions.parse(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Describe SAP AI Core: name and a one-line description."}],
    response_format=SAPService,
)
print(c.choices[0].message.parsed)          # SAPService(name=..., description=...)

# Responses API
r = responses.parse(model="gpt-5", input="Describe SAP AI Launchpad.", text_format=SAPService)
print(r.output_parsed.name)
```

**Gemini and streaming through the same key**

**LangChain**
- To change provider by changing only the model name, the course uses LangChain, which the SDK supports
- LangChain began as the vendor-neutral layer when every provider had its own API. Joule's own stack runs on LangChain, so SAP treats it as the standard; following it is a safe best practice

**Tool calling: let the model call your function**

**Embeddings: text to vectors**

**Images: a picture plus a question**
- Create a prompt with an image URL and a text query, enabling the model to process and provide a response based on both visual and textual information.

```python
from gen_ai_hub.proxy.native.openai import chat
import requests
import base64
import mimetypes

def encode_image_from_url(image_url):
    """Download and encode image to base64 format from URL."""
    response = requests.get(image_url)
    if response.status_code == 200:
        return base64.b64encode(response.content).decode("utf-8")
    else:
        raise Exception(f"Failed to download image. Status code: {response.status_code}")

def create_image_prompt(image_url, text_prompt, send_as="base64"):
    """Create a prompt message for the model with the image data."""
    if send_as == "url":
        # Option A (SAP's original): send the public web link; the model provider downloads the image
        image_ref = image_url
    else:
        # Option B: send the image itself, as a base64 data URL (for private or local images)
        image_base64 = encode_image_from_url(image_url)
        image_ref = f"data:{mimetypes.guess_type(image_url)[0]};base64,{image_base64}"
    
    # Create messages including both text and image input
    messages = [
        {
            "role": "user",
            "content": [
                {
                    "type": "text",
                    "text": text_prompt
                },
                {
                    "type": "image_url",
                    "image_url": {
                        "url": image_ref  # option A: https://... link; option B: data:image/...;base64,...
                    }
                }
            ]
        }
    ]
    return messages

def get_response_from_model(model_name, messages):
    """Send messages to the model and return the response."""
    kwargs = dict(model_name=model_name, messages=messages)
    response = chat.completions.create(**kwargs)
    return response.to_dict()["choices"][0]["message"]["content"]

# Example usage
image_url = "https://raw.githubusercontent.com/SAP-samples/ai-core-samples/main/09_BusinessAIWeek/images/sceneDetection.jpg"
text_prompt = "Describe the image in one line."  # Prompt asking for the description
model_name = "gpt-4o"  # Replace with the model that supports image input

# Create prompt with image and text
messages = create_image_prompt(image_url, text_prompt)               # option B: base64 (default)
# messages = create_image_prompt(image_url, text_prompt, send_as="url")  # option A: web link

# Get response from model
response = get_response_from_model(model_name, messages)
print(response)
```

- You can replace the image URL with any image of your choice and modify the text prompt to ask the model any question about that image based on your specific needs.

### 5.4 Run a saved orchestration from Python

- `deployment_id`: The ID of a running orchestration deployment in the resource group

```python
from gen_ai_hub.orchestration_v2 import (
    OrchestrationService,
    CompletionRequestConfigurationReferenceByIdConfigRef,
)

service = OrchestrationService(
    config_ref=CompletionRequestConfigurationReferenceByIdConfigRef(id="<configuration-id>"),  # one per version
    deployment_id="<orchestration-deployment-id>",   # in AICORE_RESOURCE_GROUP
)
result = service.run()                 # this configuration has no variables
print(result.final_result.choices[0].message.content)

# A configuration whose template uses {{?days}} and {{?dest}}
trip = OrchestrationService(
    config_ref=CompletionRequestConfigurationReferenceByIdConfigRef(id="<trip-configuration-id>"),
    deployment_id="<orchestration-deployment-id>",
)
result = trip.run(placeholder_values={"days": "3", "dest": "Kyoto"})
print(result.final_result.choices[0].message.content)
```

### 5.5 Orchestration from Python, module by module

Python SDK:

1. **Connect**

```python
# pip install sap-ai-sdk-gen
from gen_ai_hub.proxy import get_proxy_client

proxy_client = get_proxy_client("gen-ai-hub")   # reads ~/.aicore/config.json
ai_core_client = proxy_client.ai_core_client
RESOURCE_GROUP = proxy_client.request_header["AI-Resource-Group"]
```

2. **Template**

```python
from gen_ai_hub.orchestration_v2.models.message import SystemMessage, UserMessage
from gen_ai_hub.orchestration_v2.models.template import Template

template = Template(template=[
    SystemMessage(content="You answer questions for Facility Solutions Company, "
                          "using only the emails given as context."),
    UserMessage(content="Request: {{ ?user_query }}\nContext: {{ ?grounding_response }}"),
])
```

3. **Model (mandatory)**

```python
from gen_ai_hub.orchestration_v2.models.llm_model_details import LLMModelDetails
from gen_ai_hub.orchestration_v2.models.template import PromptTemplatingModuleConfig

llm = LLMModelDetails(name="gpt-4o", params={"max_completion_tokens": 2048})
prompt_module = PromptTemplatingModuleConfig(prompt=template, model=llm)
```

4. **Data masking**

```python
from gen_ai_hub.orchestration_v2.models.data_masking import (MaskingModuleConfig,
    MaskingProviderConfig, MaskingMethod, DPIStandardEntity, ProfileEntity)

masking = MaskingModuleConfig(masking_providers=[MaskingProviderConfig(
    method=MaskingMethod.ANONYMIZATION,
    entities=[DPIStandardEntity(type=e) for e in (ProfileEntity.PERSON,
              ProfileEntity.EMAIL, ProfileEntity.PHONE, ProfileEntity.ADDRESS)])])
```

5. **Translation (optional)**

```python
from gen_ai_hub.orchestration_v2.models.translation import (TranslationModuleConfig,
    SAPDocumentTranslation, TranslationConfig)

translation = TranslationModuleConfig(
    output=SAPDocumentTranslation(config=TranslationConfig(
        source_language="en-US", target_language="de-DE")))
```

6. **Content filtering**

```python
from gen_ai_hub.orchestration_v2.models.content_filtering import (FilteringModuleConfig,
    InputFiltering, OutputFiltering)
from gen_ai_hub.orchestration_v2.models.content_filter import ContentFilter, ContentFilterProvider
from gen_ai_hub.orchestration_v2.models.azure_content_filter import AzureContentFilter, AzureThreshold
from gen_ai_hub.orchestration_v2.models.llama_guard_3_filter import LlamaGuard38bFilter

safe = AzureContentFilter(hate=AzureThreshold.ALLOW_SAFE, violence=AzureThreshold.ALLOW_SAFE,
                          self_harm=AzureThreshold.ALLOW_SAFE, sexual=AzureThreshold.ALLOW_SAFE)
filters = [ContentFilter(type=ContentFilterProvider.AZURE, config=safe),
           ContentFilter(type=ContentFilterProvider.LLAMA_GUARD_3_8B,
                         config=LlamaGuard38bFilter(hate=True))]
filtering = FilteringModuleConfig(input=InputFiltering(filters=filters),
                                  output=OutputFiltering(filters=filters))
```

7. **Grounding set-up 1:** resource group

```python
from ai_core_sdk.models.resource_group import Label

GROUNDING_LABEL = {"key": "ext.ai.sap.com/document-grounding", "value": "true"}
ai_core_client.resource_groups.create(
    resource_group_id=RESOURCE_GROUP, labels=[Label(**GROUNDING_LABEL)])
```

8. **Grounding set-up 2: generic secret**

```python
import base64, requests

s3 = {"url": "<url>", "access_key_id": "<key id>", "secret_access_key": "<secret key>",
      "bucket": "<bucket>", "region": "<region>", "host": "<host>", "username": "<user>"}
data = {k: base64.b64encode(v.encode()).decode()
        for k, v in {"authentication": "NoAuthentication", **s3}.items()}
secret = {"name": "<secret name>", "data": data,
          "labels": [GROUNDING_LABEL,
                     {"key": "ext.ai.sap.com/documentRepositoryType", "value": "S3"}]}
requests.post(f"{ai_core_client.base_url}/admin/secrets",
              headers=proxy_client.request_header, json=secret)
```

9. **Grounding set-up 3:** pipeline

```python
from gen_ai_hub.document_grounding.client import PipelineAPIClient
from gen_ai_hub.document_grounding.models.pipeline import (S3PipelineCreateRequest,
    CommonConfiguration)

pipelines = PipelineAPIClient(proxy_client)
response = pipelines.create_pipeline(S3PipelineCreateRequest(
    configuration=CommonConfiguration(destination="<secret name>")))
print(pipelines.get_pipeline_status(response.pipelineId))
```

10. **Grounding set-up 4:** data repository ID

```python
from gen_ai_hub.document_grounding.client import RetrievalAPIClient

for repo in RetrievalAPIClient(proxy_client).get_data_repositories().resources:
    print(repo.id, repo.type, repo.title)
```

11. **Grounding** module

```python
from gen_ai_hub.orchestration_v2.models.document_grounding import (GroundingModuleConfig,
    GroundingType, DocumentGroundingConfig, DocumentGroundingFilter,
    DocumentGroundingPlaceholders, DataRepositoryType, GroundingSearchConfig)

grounding = GroundingModuleConfig(
    type=GroundingType.DOCUMENT_GROUNDING_SERVICE.value,
    config=DocumentGroundingConfig(
        filters=[DocumentGroundingFilter(id="vector",
            data_repositories=["<data repository ID>"],
            data_repository_type=DataRepositoryType.VECTOR.value,
            search_config=GroundingSearchConfig(max_chunk_count=20))],
        placeholders=DocumentGroundingPlaceholders(
            input=["user_query"], output="grounding_response")))
```

12. **Combine**

```python
from gen_ai_hub.orchestration_v2.models.config import ModuleConfig, OrchestrationConfig

config = OrchestrationConfig(modules=ModuleConfig(
    prompt_templating=prompt_module, grounding=grounding,
    masking=masking, translation=translation, filtering=filtering))
```

13. **Run and read the answer**

```python
from gen_ai_hub.orchestration_v2.service import OrchestrationService

service = OrchestrationService(proxy_client=proxy_client, config=config)
result = service.run(placeholder_values={"user_query": "Is there any complaint?"})
print(result.final_result.choices[0].message.content)
```

## 6. SAP Translation Hub

### 6.1 Two services, one key

- SAP Translation Hub has two parts: Software Translation (UI texts of applications) and Document Translation (files and text).

```bash
CLIENT_ID=<uaa.clientid>
CLIENT_SECRET=<uaa.clientsecret>
AUTH_URL=<uaa.url>/oauth/token
DOCTRANS_BASE=<documenttranslation.url>
SOFTWARE_BASE=<softwaretranslation.url>
```

1. Get a token. Your code sends its client ID and secret to the authorization server (POST /oauth/token) and gets an access token back (SAP AI 6.2).
2. Short text or a small file: send it, with the token, to POST /api/v1/translation. The translation comes back in the same reply (6.2, 6.3).
3. Long file: send it to POST /api/v1/translation/jobs instead. The reply holds only a job ID, with status PENDING (5.4).
4. Wait: ask for the job's status (GET /api/v1/translation/jobs/{id}) every few seconds, until it says DONE or ERROR.
5. Download: when it says DONE, fetch GET /api/v1/translation/jobs/{id}/result. The file arrives base64-encoded: decode it, store it, then delete the job.

- Inside a neural MT model (added by Claude; SAP doesn't publish its engine's design):
  - The sentence is cut into tokens (words and word pieces), and each token becomes a vector of numbers.
  - An encoder reads the whole source sentence at once, so each word's vector carries its context: plant next to production means a factory.
  - A decoder writes the translation one token at a time. At each step it looks back at the source sentence (attention) and at what it has written so far.
  - This encoder-decoder design, the Transformer, was published in 2017 for machine translation. Today's LLMs are built from the same blocks.

### 6.2 Translate text

- SAP MT was trained on translations checked by SAP's language experts and is specialised for SAP content and terms. The LLM engine isn't trained on SAP data, so its quality varies by language pair

| `model` | Use it for |
|---|---|
| `llm` | Short texts where natural wording matters, such as marketing copy |
| `default` | Machine translation; what the course uses for documents |

```python
body = {"targetLanguage": target, "encoding": "plain", "model": model, "data": text}
```

```python
r = requests.post(f"{base}/api/v1/translation", json=body,
                      headers={"Authorization": f"Bearer {token}"}, timeout=60)
```

### 6.3 Translate a short document

| Limit | Value |
|---|---|
| File size | 500 MB |
| Characters | 40,000; lower for Japanese (13,500), Chinese (14,500), Korean (12,500) and Thai (7,000) |
| Stored afterwards? | No. The translation comes back in the response only |

| Style | Send | Get back | Pick it when |
|---|---|---|---|
| **JSON body** | the PDF's text in `data` | JSON with translated text | You already have the text and want readable JSON to log |
| **Raw upload** | the file's bytes as the body, `Content-Type: application/pdf`, languages in the query string | JSON with the file in base64 | Your client can't build multipart requests |

### 6.4 Translate a long document (asynchronous job)

```python
r = requests.post(f"{base}/api/v1/translation/jobs",
                          headers={"Authorization": f"Bearer {token}", "Accept": "application/json"},
                          data={"sourceLanguage": source, "targetLanguage": target, "model": model},
                          files={"file": (os.path.basename(path), f, "application/pdf")}, timeout=120)
    r.raise_for_status()
    return r.json()["id"]
```

| Status (SAP Help) | Meaning | What you get |
|---|---|---|
| `PENDING` | Still translating | Progress |
| `ERROR` | Failed | An error object |
| `DONE` | Finished | Progress and where the result is |

- Results are kept for three days, then deleted (SAP Help). Fetch them promptly. Delete a job once you have stored its result.

## 7. RAG and document grounding

| Piece | What it does | You use it to |
|---|---|---|
| **SAP HANA Cloud vector engine** | Stores embeddings and finds the nearest ones | Keep your document chunks for retrieval |

### 7.1 Route A: set up

```bash
pip install "sap-ai-sdk-gen[all]" langchain-hana hdbcli pypdf python-dotenv
```

- `langchain-hana` and `hdbcli` are SAP's packages: the LangChain vector store for HANA Cloud and the database client.

```bash
# .env — never commit this file
HANA_HOST=<your-instance>.hana.prod-<region>.hanacloud.ondemand.com
HANA_USER=<database user with rights on the vector table>
HANA_PASSWORD=<password>
```

```python
import os
from dotenv import load_dotenv
from hdbcli import dbapi

load_dotenv()
load_aicore_key()                      # from chapter 5: AI Core settings from key.json

connection = dbapi.connect(
    address=os.environ["HANA_HOST"], port=443,
    user=os.environ["HANA_USER"], password=os.environ["HANA_PASSWORD"],
    encrypt=True, autocommit=True,
)
```

### 7.2 Load, split, embed, store

```python
from langchain_community.document_loaders import PyPDFLoader
from langchain_text_splitters import TokenTextSplitter
from langchain_hana import HanaDB
from gen_ai_hub.proxy.langchain.openai import OpenAIEmbeddings

pages = PyPDFLoader("policy.pdf").load()                 # one Document per page
splitter = TokenTextSplitter(chunk_size=500, chunk_overlap=25)
chunks = splitter.split_documents(pages)

embeddings = OpenAIEmbeddings(proxy_model_name="text-embedding-ada-002")
db = HanaDB(embedding=embeddings, connection=connection, table_name="INSURANCE")
db.add_documents(chunks)
```

- **How big a chunk? (trainer):** no bigger than the embedding model's input limit, and no bigger than the answer needs
- **Each chunk keeps its metadata**, such as the source file and page, so an answer can cite where it came from.
- **The table:** HanaDB creates one row per chunk with three columns: the text (`VEC_TEXT`), the metadata as JSON (`VEC_META`) and the vector (`VEC_VECTOR`). The course looks at them with SQL:

```python
cur = connection.cursor()
cur.execute('SELECT TOP 3 "VEC_TEXT", "VEC_META" FROM "INSURANCE"')
for text, meta in cur.fetchall():
    print(meta, text[:80])
```

### 7.3 Ask questions

```python
from langchain_core.prompts import ChatPromptTemplate
from gen_ai_hub.proxy.core.proxy_clients import get_proxy_client
from gen_ai_hub.proxy.langchain.openai import ChatOpenAI

llm = ChatOpenAI(proxy_model_name="gpt-5.4",        # the course's model; pick one from your deployments
                 proxy_client=get_proxy_client("gen-ai-hub"), temperature=0.0)
prompt = ChatPromptTemplate.from_template(
    "Answer only from the context. If the answer is not there, say you don't know.\n\n"
    "<context>\n{context}\n</context>\n\nQuestion: {input}")
retriever = db.as_retriever()                        # the 4 nearest chunks by default

def ask(question: str):
    docs = retriever.invoke(question)                                           # 1. retrieve
    context = "\n\n".join(d.page_content for d in docs)
    reply = llm.invoke(prompt.invoke({"context": context, "input": question}))  # 2. generate
    return reply.content, docs

answer, docs = ask("What is the maximum allowed expense for ambulance?")
print(answer)        # course run: road ambulance up to ₹1,000 per hospitalisation
print(len(docs), "chunks used")
```

- **What happens:** step 1, the retriever embeds the question and takes the nearest chunks from HANA. Step 2 puts them into `{context}`, and the model answers.
  - LangChain's docs call this **2-step RAG**: retrieval always runs first, then one model call.

The course's version:

```python
from langchain_classic.chains import create_retrieval_chain
from langchain_classic.chains.combine_documents import create_stuff_documents_chain

rag = create_retrieval_chain(retriever, create_stuff_documents_chain(llm, prompt))
out = rag.invoke({"input": "What is the maximum allowed expense for ambulance?"})
```

**Or let the model decide when to search (agentic RAG)**

```python
from langchain.agents import create_agent
from langchain.tools import tool

@tool
def search_policy(query: str) -> str:
    """Search the insurance policy. Use it for any question about cover, limits or claims."""
    return "\n\n".join(d.page_content for d in db.similarity_search(query, k=4))

agent = create_agent(llm, tools=[search_policy],
                     system_prompt="Answer only from search_policy results. If they don't hold the answer, say you don't know.")
result = agent.invoke({"messages": [{"role": "user", "content": "What is the maximum allowed expense for ambulance?"}]})
print(result["messages"][-1].content)
```

| | 2-step RAG (first code) | Agentic RAG |
|---|---|---|
| Retrieval | Every question, before the model | Only when the model calls the tool |
| Model calls | One | Two or more |
| Latency and cost | Predictable | Vary |
| Pick it for | Policy and FAQ bots | Assistants with several tools or sources |

### 7.4 Route B: grounding without code (AI Launchpad)

![SAP's grounding flow: with or without grounding; files from a repository (generic secret, then a pipeline) or your own chunks (Vector API); then the grounding module in orchestration](../sap-ai/images/ai-core-orchestration-grounding-v2/img/grounding-usage-flow1.png)

**What you need first:**
- A **resource group** with the **document grounding label** switched on.
- A **generic secret** for AI data management with the grounding label, pointing at your document store.
  - This step is required only if you are using external document repositories such as Amazon S3 or Microsoft SharePoint for grounding.
  - If you do not want to use an external document repository, and instead plan to use chunks data then use Vector API and generate embeddings and store in vector database. In this scenario you can SKIP this step entirely.

**Steps:**

1. In the subaccount, create an **Object Store** service instance, with two service keys: one with **write**, one with **read** rights.

![BTP cockpit, the object-store instance with the New Service Key dialog: Service Key Name s3_read, binding parameters as a Form, Role read; behind it the keys read, test and write_key (account and subaccount names, an instance name, the creator's email and the avatar pixelated)](../sap-ai/images/grounding-objectstore-read-key.png)

2. Upload the documents with the AWS CLI, using the write key:

```bash
aws configure --profile btp-write          # paste the write key's access key ID and secret
aws s3 cp policy.pdf s3://<bucket-from-the-key> --profile btp-write
aws s3 ls s3://<bucket-from-the-key> --profile btp-read
```

3. **Create generic secret:** In AI Launchpad, create a **generic secret** with the **read** key, the grounding label on.

![SAP AI Core Administration → Generic Secrets → Add](../sap-ai/images/ai-core-orchestration-grounding-v2/img/image_gen_sec.png)

![Add Generic Secret: resource group, name, Document Repository Type Microsoft SharePoint, Document Grounding on, and the secret's keys](../sap-ai/images/ai-core-orchestration-grounding-v2/img/image054.png)

4. **Data Ingestion from Document Repositories via Pipeline API:** *Generative AI Hub → Grounding Management → Create*: a data repository over the bucket, using that secret.

![Create Data Repository over Grounding Management: Embedding Model Text Embedding 3 Large and the Document Store Type list open, with MSSharePoint, S3, SFTP, WorkZone and SDM; behind it one existing repository with source S3 (its name and ID pixelated)](../sap-ai/images/grounding-store-types.png)

   - **Variation: SharePoint instead of S3**
     - Embedding Model: Leave as default (Text Embedding 3 Large).
     - Document Store Type: Select MSSharePoint.
     - Document Grounding Generic Secret: Select the secret you created in step 3.
     - Document Store Name: Provide a name for your repository. For example: `Dev_blr3_document`
     - Include Paths: Enter the SharePoint folder path that contains your documents to test grounding.

![Create Data Repository for SharePoint: Text Embedding 3 Large, MSSharePoint, the generic secret, a store name and an include path](../sap-ai/images/ai-core-orchestration-grounding-v2/img/image079.png)

5. Wait until the documents are vectorised. Check the chunks in the document view, then choose **Run Search** with a test question.

![Data Repository Details of the S3 repository (name and IDs pixelated), status Completed with errors: Documents (4/4), SAP-AICore-GenAI-Launchpad-How-To-Guide.pdf, joule_python_libraries.pdf, policy.pdf and ctms.pdf; the guide is selected, with Chunks (28), Metadata (13) and the first chunks' text](../sap-ai/images/grounding-pipeline-documents.png)

![Run Documents Search, Search Result: one document (IDs pixelated) with Chunks (10), lines from the Surrosafe Health Insurance policy such as "of the sum insured per day…" and "Chemical attack or weapons means…"](../sap-ai/images/grounding-run-search.png)

6. **Configure Grounding Module in Orchestration Workflow:** Choose **Use in Orchestration**, or build an orchestration flow with the grounding module on. **Orchestration: switch Advanced on, then Grounding Management.**

![Orchestration Details, Untitled_Configuration 0.0.1 with Advanced on: Grounding Management, Model Configuration and Prompt Template activated; Module Configuration shows Input Variables (1) grounding_input_variable_1, Output Variable grounding_output_variable, and Data Repositories (0) with the note that all repositories are used when none is selected; the test-run panel asks for grounding_input_variable_1](../sap-ai/images/orchestration-grounding-module.png)

   - **Input Variables:** Input variables are parameters sent to the grounding service to facilitate data retrieval.
   - **Output Variable:** The output variable holds the retrieved data from the grounding service.
   - **Selected Sources:** You can specify the repositories from which the grounding module retrieves information. If no specific repositories are selected, grounding will include all available sources by default.

![Grounding Management module: Input Variables, Output Variable and Data Repositories](../sap-ai/images/ai-core-orchestration-grounding-v2/img/image047.png)

7. Put both grounding variables into the template:

```text
User query: {{?grounding_input_variable_1}}
Context from document grounding: {{?grounding_output_variable}}
```

8. Ask questions. Answers now come from the grounded documents.

![The template uses {{?groundingRequest}} and {{?groundingOutput}}, with a default value for the request](../sap-ai/images/ai-core-orchestration-grounding-v2/img/image048.png)

- **Limits (SAP Help, *Service Plans*):** a tenant can have at most **5 tenant-wide generic secrets** and **50 resource groups**.
- **Use a resource group with grounding on:**

![Workspaces in SAP AI Launchpad: the AI API connection aicore-conn and its Resource Groups (3): default with Document Grounding Not Enabled, grounding and default1 with Document Grounding Enabled (the tenant ID pixelated)](../sap-ai/images/grounding-rg-status.png)

- **Refresh:** re-indexed when documents change (class); daily (SAP Help).

### 7.5 Which route?

| | Code (LangChain + HANA) | No code (Launchpad grounding) |
|---|---|---|
| Best for | Your own app, full control of chunking and prompts | Trying RAG fast; business users testing prompts |
| You manage | Splitting, vector table, retrieval, prompt | Bucket, secret, repository; SAP does chunking and vectors |
| Masking and filters | Build them yourself | Orchestration modules, switched on |
| Extra service | SAP HANA Cloud | Object store |

- **Live data needs APIs, not grounding.** Reach the system through a Joule skill or an MCP tool.

**Code or the grounding service?**

- **Cost:** the code route keeps a HANA Cloud instance running. That's fine if the client already runs HANA; for a few documents and few users, the grounding service's pay-per-use pricing costs less.
- **Control:** the grounding service is a black box. SAP picks the chunking, the embedding model and the store; you get API endpoints for search.
  - In code you can tune every step: the retriever, the embedding model, re-ranking, or several retrieval rounds for one question.
- **Images:** in code you pick the embedding model, and multimodal ones (the trainer named Google's) take images, audio and video; OpenAI's text embeddings don't. He believed the grounding service is text-only and would check; SAP Help lists JPEG and PNG among its formats.
- **Fit:** most requests are simple "answer from these documents" cases (the trainer: 80 to 90%), which the service handles.
- **Why RAG when models take a million tokens?** Sending a whole document with every API call costs far more than sending the matching chunks. Public chat apps may also keep what you paste.
- **RAG and MCP do different jobs:** RAG adds context the model lacks, like an answer sheet; MCP gives it tools, like a calculator or a weather API.
- **Deploying:** notebooks are for learning. Move the code into a Python app (for example `main.py`) and deploy it to Cloud Foundry with the CF CLI.

### 7.6 Things to watch

- **Re-index when documents change.** The code route re-runs `add_documents`. In the Launchpad, each repository shows its sync history, and you can trigger a sync by hand.
- **Same embedding model for storing and asking.** Vectors from different models can't be compared.

## 8. Setting up SAP AI Core: boosters and the generative AI hub

1. Check the entitlements for your account by clicking `Entitlements` and searching for SAP AI Core.
   - Click `Configure Entitlements` > `Add Service Plans`.

![Set SAP AI Core as an entitlement](../sap-ai/images/ai-core-launchpad-provisioning/img/configureentitlements.png)

2. Choose `Boosters` from the navigation pane. Find and choose the booster for `SAP AI Core` from the selection.

![Locate the SAP AI Core booster](../sap-ai/images/ai-core-launchpad-provisioning/img/boostercore.png)

3. Choose the scenario `Select Subaccount` and click `Next`

![Choose Scenario select subaccount](../sap-ai/images/ai-core-launchpad-provisioning/img/aicore_booster_select_scenario.png)

- As part of the SAP AI Core onboarding process, an orchestration deployment is automatically created in the default resource group.
  - This means you can start using orchestration in the Generative AI Hub right away—no need to create a separate deployment.

## 9. Deploying and prompting a model in the generative AI hub

### 9.1 Deploy an LLM in SAP AI Launchpad

1. Go to **ML Operations → Scenarios** and confirm **foundation-models** is listed for your AI Core workspace and resource group.

![ML Operations, Scenarios: the foundation-models scenario listed](../sap-ai/images/ai-core-generative-ai/images/ail05.png)

2. Go to **ML Operations → Configurations** and click **Create**.

![ML Operations, Configurations, with the Create button](../sap-ai/images/ai-core-generative-ai/images/ail04.png)

   - Select the **foundation-models** scenario.
   - Choose the **Executable ID** (the provider, see SAP AI 10.2).

![Create Configuration step 1: name, scenario foundation-models, version and executable ID](../sap-ai/images/ai-core-generative-ai/images/ail03.png)

   - Under **Input Parameters**, enter the model's name and version. Leave the version empty, or type `latest`, to follow the newest version

![Create Configuration input parameters: modelName and modelVersion](../sap-ai/images/ai-core-generative-ai/images/ail02.png)

3. On the new configuration, click **Create Deployment**.

![The configuration page with the Create Deployment button](../sap-ai/images/ai-core-generative-ai/images/ail06.png)

   - Set the duration to **Standard** and click **Review**, then create.

![Create Deployment: duration Standard, Review button](../sap-ai/images/ai-core-generative-ai/images/ail07.png)

### 9.2 Prompting in SAP AI Launchpad

| Where | What you do |
|---|---|
| **Generative AI Hub → Prompt Editor** | Give the prompt a name and, optionally, a collection. Open the model panel (the arrow), pick the model, set the parameters from SAP AI 10.2, type the prompt, Run. Save keeps prompt and response together. |
| **Generative AI Hub → Prompt Management** | Click a prompt for its page: versions in the left pane, **Open in Prompt Editor**, **Delete**. Filter by date, collection or model (toggle the filter pane if hidden). |
| **Generative AI Hub → Administration** | Type the user's email and press *Enter*. If data is found, **Delete** removes every prompt that user saved. |

### 9.3 Prompting from Python

SDK config file (`~/.aicore/config.json`, values from your service key):

```json
{
  "AICORE_AUTH_URL": "https://<subdomain>.authentication.<region>.hana.ondemand.com",
  "AICORE_CLIENT_ID": "<clientid>",
  "AICORE_CLIENT_SECRET": "<clientsecret>",
  "AICORE_RESOURCE_GROUP": "default",
  "AICORE_BASE_URL": "https://api.ai.<region>.<host>/v2"
}
```

SDK query (the same lines for every task in 9.4; only `prompt` changes):

```python
from gen_ai_hub.proxy.langchain.init_models import init_llm

prompt = "Your task is to generate a short summary of a text. Summarize the text below, in at most 30 words.\n\n<text>"
llm = init_llm("gpt-4", temperature=0.0, max_tokens=256)   # the tutorial also uses "gpt-35-turbo"
print(llm.invoke(prompt).content)
```

### 9.4 The prompt patterns

- **Summarise**
- **Question answering**
- **Sentiment classification**
- **Few-shot**
- **Zero-shot, multi-step**
- **With an image**

## 10. Batch consumption

### 10.1 Architecture: how a batch job runs

1. **Collect the requests.** Here, four: a customer review (text), a product image as base64, a product image as a public URL, and a product description.
2. **Put them in one JSON Lines file**, `input-batch-mixed.jsonl`: one line per request, each with its own `custom_id` (10.2).

   A sample file, shortened from SAP's: four lines, four requests, no commas between lines, and a newline after the last line.

```jsonl
{"custom_id": "request-1", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gpt-4.1", "messages": [{"role": "user", "content": "Give the sentiment (positive, neutral or negative) of this review: The headphones sound great and arrived on time."}]}}
{"custom_id": "request-2", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gpt-4.1", "messages": [{"role": "user", "content": [{"type": "text", "text": "Describe this product image."}, {"type": "image_url", "image_url": {"url": "data:image/png;base64,<base64_encoded_product_image>"}}]}]}}
{"custom_id": "request-3", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gpt-4.1", "messages": [{"role": "user", "content": [{"type": "text", "text": "Describe this product image."}, {"type": "image_url", "image_url": {"url": "https://your-public-cdn.com/product-image.png"}}]}]}}
{"custom_id": "request-4", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gpt-4.1", "messages": [{"role": "user", "content": "Extract the product name and price: UltraSound Pro Wireless Headphones, $149.99."}], "response_format": {"type": "json_schema", "json_schema": {"name": "Product", "strict": true, "schema": {"type": "object", "properties": {"product_name": {"type": "string"}, "price": {"type": "string"}}, "required": ["product_name", "price"], "additionalProperties": false}}}}}
```

   - Line 1 is plain text; line 2 sends an image as base64; line 3 sends an image as a public link; line 4 asks for structured output with `response_format`.
   - Every line uses the same model, `gpt-4.1`: a batch file allows only one.

3. **Upload the file to your object store**: Amazon S3, Azure Blob Storage, Google Cloud Storage or Alibaba Cloud OSS (10.3).
4. **Create the batch job in SAP AI Core** (`POST /v1/batches`). It finds the file through an `ai://` address, which points at your registered object store secret.
5. **SAP AI Core processes the requests in the background** (asynchronously), sending each one to the model provider (here azure-openai). You don't wait for an answer; you check the job's status until it is `COMPLETED`.
6. **Collect the results** from the object store: one file, `output/<batch_id>/output.jsonl`, with one line per request. Lines can come back in any order, so match each to its input by `custom_id` (10.4).

### 10.2 Prepare Your Input File

- Batch jobs require a JSON Lines (`.jsonl`) file as input. Each line is a self-contained JSON object representing one inference request. Lines must not be separated by commas, and the file must end with a newline after the last line.

**Required Fields Per Line**

| Field | Description |
|---|---|
| `custom_id` | Unique identifier for the request. Used to match each response to its input. |
| `method` | HTTP method. Only `POST` is supported. |
| `url` | Inference endpoint. Only `/v1/chat/completions` is supported. |
| `body` | Request body. Must include `model` and `messages`. Add `response_format` for structured output requests. |

**Standard Text Input**

```json
{
  "role": "user",
  "content": "Your prompt text here."
}
```

**Base64 Encoded Image Input**

```json
{
  "role": "user",
  "content": [
    { "type": "text", "text": "Describe this image." },
    { "type": "image_url", "image_url": { "url": "data:image/png;base64,<base64_string>" } }
  ]
}
```

**Image URL Input**

```json
{
  "role": "user",
  "content": [
    { "type": "text", "text": "Describe this image." },
    { "type": "image_url", "image_url": { "url": "https://your-public-cdn.com/image.png", "detail": "high" } }
  ]
}
```

### 10.3 Upload Your Input File to the Object Store

- **Copy the file into the bucket:**

```bash
aws s3 cp input-batch-mixed.jsonl s3://<bucket>/<path-prefix>/batch_input/input-batch-mixed.jsonl --profile batch
```

- **Now write the same place as an `ai://` address.** The object store secret (here named `batch-consumption`) already holds the bucket and the path prefix, so you give only the secret name and the rest of the path:

```text
ai://<object_store_secret_name>/<file_path>/<file_name>.jsonl
```

### 10.4 Retrieve and Interpret Your Results

- Once the batch status is `COMPLETED`, download the output file from your object store.

```text
ai://batch-consumption/batch_output/<batch_id>/output.jsonl
```

- If any individual requests failed, an error file is written alongside:

```text
ai://batch-consumption/batch_output/<batch_id>/error.jsonl
```

**Results: Batch Example 1**

```jsonl
{"custom_id": "request-1", "response": {"body": {"choices": [{"message": {"content": "SAP AI Core is a service within the SAP Business Technology Platform that enables lifecycle management of AI functions. Key capabilities include training and deploying AI models at scale, serving LLM inference via the Generative AI Hub, and providing observability for deployed AI workloads."}}]}, "status_code": 200}, "error": null}
{"custom_id": "request-3", "response": {"body": {"choices": [{"message": {"content": "Valuable AI use cases for ProCare include: 1) Automated request triage using NLP to classify and route service requests by urgency and SLA. 2) Predictive maintenance to anticipate equipment failures. 3) Intelligent scheduling to assign technicians based on location and workload. 4) Sentiment analysis on customer communications to proactively identify dissatisfied clients."}}]}, "status_code": 200}, "error": null}
{"custom_id": "request-2", "response": {"body": {"choices": [{"message": {"content": "Agentic AI refers to systems that autonomously plan and execute sequences of actions to achieve a goal — using tools, APIs, or other AI models — with minimal human intervention. Unlike traditional AI that maps a single input to a single output, agentic systems maintain goals across multiple steps, adapt based on intermediate results, and interact with external environments."}}]}, "status_code": 200}, "error": null}
```

## 11. Serving your own model: Ollama on SAP AI Core

### 11.1 Put the serving template in GitHub

- In your GitHub Create a new repository, click Add file > Create new file.
- Type `LearningScenarios/ollama.yaml` into the Name your file field. This will automatically create the folder workflows and a workflow named ollama.yaml inside it.

```yaml
apiVersion: ai.sap.com/v1alpha1
kind: ServingTemplate
metadata:
  name: ollama
  annotations:
    scenarios.ai.sap.com/description: "Run a ollama server on SAP AI Core"
    scenarios.ai.sap.com/name: "ollama"
    executables.ai.sap.com/description: "ollama service"
    executables.ai.sap.com/name: "ollama"
  labels:
    scenarios.ai.sap.com/id: "ollama"
    ai.sap.com/version: "0.0.1"
spec:
  template:
    apiVersion: "serving.kserve.io/v1beta1"
    metadata:
      annotations: |
        autoscaling.knative.dev/metric: concurrency
        autoscaling.knative.dev/target: 1
        autoscaling.knative.dev/targetBurstCapacity: 0
      labels: |
        ai.sap.com/resourcePlan: infer.s
    spec: |
      predictor:
        imagePullSecrets:
        - name: <YOUR_DOCKER_SECRET>
        minReplicas: 1
        maxReplicas: 1
        containers:
        - name: kserve-container
          image: docker.io/<YOUR_DOCKER_USER>/ollama:ai-core
          ports:
            - containerPort: 8080
              protocol: TCP
```

- Replace `<YOUR_DOCKER_SECRET>` with Default and replace `<YOUR_DOCKER_USER>` with your docker username

### 11.2 Create a Docker account and generate a Docker access token and Install Docker

- Select Security from the navigation bar and click New Access Token.

![Docker Hub, Account Settings → Security → New Access Token](../sap-ai/images/ai-core-custom-llm/img/Picture5.png)

- Create a file Dockerfile. Paste the following snippet in the file.

```dockerfile
# Specify the base layers (default dependencies) to use
ARG BASE_IMAGE=ubuntu:22.04
FROM ${BASE_IMAGE}

# Update and install dependencies
RUN apt-get update && \
    apt-get install -y \
    ca-certificates \
    nginx \
    curl && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Install ollama
RUN curl -fsSL https://ollama.com/install.sh | sh

# Expose port and set environment variables for ollama
ENV ollama_HOST=0.0.0.0
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
ENV LD_LIBRARY_PATH=/usr/local/nvidia/lib:/usr/local/nvidia/lib64
ENV NVIDIA_DRIVER_CAPABILITIES=compute,utility

# Configure nginx for reverse proxy
RUN echo "events { use epoll; worker_connections 128; } \
    http { \
        server { \
                    listen 8080; \
                        location ^~ /v1/api/ { \
                            proxy_pass http://localhost:11434/api/; \
                            proxy_set_header Host \$host; \
                            proxy_set_header X-Real-IP \$remote_addr; \
                            proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for; \
                            proxy_set_header X-Forwarded-Proto \$scheme; \
                        } \
                        location ^~ /v1/chat/ { \
                            proxy_pass http://localhost:11434/v1/chat/; \
                            proxy_set_header Host \$host; \
                            proxy_set_header X-Real-IP \$remote_addr; \
                            proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for; \
                            proxy_set_header X-Forwarded-Proto \$scheme; \
                        } \
                } \
        }" > /etc/nginx/nginx.conf && \
    chmod -R 777 /var/log/nginx /var/lib/nginx /run

EXPOSE 8080

# Create directory for user nobody SAP AI Core run-time
RUN mkdir -p /nonexistent/.ollama && \
    chown -R nobody:nogroup /nonexistent && \
    chmod -R 770 /nonexistent
#   chmod -R 777 /nonexistent/.ollama

# Start nginx and ollama service
CMD service nginx start && /usr/local/bin/ollama serve
```

```bash
docker login -u <YOUR_DOCKER_USER> -p <YOUR_DOCKER_ACCESS_TOKEN>
docker build --platform=linux/amd64 -t docker.io/<YOUR_DOCKER_USER>/ollama:ai-core .
docker push docker.io/<YOUR_DOCKER_USER>/ollama:ai-core
```

### 11.3 Storing docker secrets to AI core

AI Core Administration → Docker Registry Secrets → Add:

```json
{
    ".dockerconfigjson": "{\"auths\":{\"YOUR_DOCKER_REGISTRY_URL\":{\"username\":\"YOUR_DOCKER_USERNAME\",\"password\":\"YOUR_DOCKER_ACCESS_TOKEN\"}}}"
}
```

### 11.4 Onboarding GitHub and application on AI core

As in 3.7, the declarative route, steps 2 and 3: Git Repositories → Add, then Applications → Create.

### 11.5 Configuration and deployment

- As in 9.1, with the scenario and executable `ollama`.
- Once the deployment is running, you can access the LLM’s using ollama.

### 11.6 Pulling Gemma inside Ollama deployment

- **Token:** your SAP AI Core service key (BTP cockpit → Instances and Subscriptions → your SAP AI Core instance → Service Keys). Access Token URL = the key's `url` + `/oauth/token`; Client ID = `clientid`; Client Secret = `clientsecret`; grant type Client Credentials.
- **Deployment URL:** AI Launchpad → ML Operations → Deployments → your Ollama deployment. Ollama's own API sits under `/v1` of it, as in SAP's calls (`{{deploymentUrl}}/v1/api/tags`).
- **Resource group:** the one you deployed Ollama in, sent as the `AI-Resource-Group` header.

```python
import json
import requests

# Your values
KEY = json.load(open("key.json"))          # the SAP AI Core service key (BTP cockpit → your AI Core instance → Service Keys)
DEPLOYMENT_URL = "<deployment URL>"        # AI Launchpad → ML Operations → Deployments → your Ollama deployment
RESOURCE_GROUP = "default"                 # the resource group you deployed Ollama in
MODEL = "gemma:2b"

# 1. Get the token (OAuth client credentials, from the service key)
token = requests.post(KEY["url"] + "/oauth/token",
                      data={"grant_type": "client_credentials"},
                      auth=(KEY["clientid"], KEY["clientsecret"]), timeout=30)
token.raise_for_status()
headers = {"Authorization": f"Bearer {token.json()['access_token']}",
           "AI-Resource-Group": RESOURCE_GROUP}
ollama = DEPLOYMENT_URL + "/v1"            # Ollama's API sits under /v1 of the deployment URL

# 2. Pull the model into the Ollama deployment (the download can take minutes)
pull = requests.post(f"{ollama}/api/pull", headers=headers,
                     json={"model": MODEL, "stream": False}, timeout=900)
pull.raise_for_status()
print("Pull:", pull.json()["status"])

# 3. List the models now in the deployment
tags = requests.get(f"{ollama}/api/tags", headers=headers, timeout=30)
tags.raise_for_status()
print("Models:", [m["name"] for m in tags.json()["models"]])

# 4. Inference
answer = requests.post(f"{ollama}/api/generate", headers=headers, json={
    "model": MODEL,
    "prompt": "What color is the sky at different times of the day? Respond in JSON",
    "format": "json",      # JSON mode
    "stream": False,       # one reply, not a stream
}, timeout=300)
answer.raise_for_status()
print("Answer:", answer.json()["response"])
```

**The same in Postman**

- Setting up AI core Auth Credentials

![Postman: Authorization type OAuth 2.0, Configure New Token with grant type Client Credentials, Access Token URL, Client ID and Client Secret](../sap-ai/images/ai-core-custom-llm/img/setup_auth_creds.png)

![Postman: POST {{deployment-url}}/v1/api/pull with the model to pull](../sap-ai/images/ai-core-custom-llm/img/pulling-model.png)

- Once the model is pulled to AI core we can check the list of models deployed under ollama deployment via the following.

![Postman: GET /v1/api/tags listing the models in the Ollama deployment](../sap-ai/images/ai-core-custom-llm/img/check-deployment.png)

## 12. Evaluating models and prompts

### 12.1 What evaluation is for

- how to use SAP AI Core Custom Evaluation to benchmark Large Language Models (LLMs) using Prompt Registry
- benchmark Large Language Models (LLMs) in a Retrieval-Augmented Generation (RAG) scenario
- Evaluation works for any prompt that turns an input into an output: summarization, extraction, classification, translation, email drafting, SQL generation

**When you need evaluation**

| Scenario | The question it answers | Example |
|---|---|---|
| Choosing a model | Which model is good enough at the lowest cost? | A support assistant: three models on 200 real customer questions |
| Changing a prompt | Did the new prompt really get better? | Old vs new system prompt of an HR policy bot, on the same test set |
| Switching or upgrading a model | Does the new version break anything? | A model version is retired, or a newer one appears in the hub |
| Release gate (CI/CD) | Can this change go to production? | The pipeline runs the evaluation and stops below a threshold |
| RAG quality | Are answers grounded in our documents? | Groundedness metrics on known questions (8.11) |
| Format and safety | Does the output follow the rules? | JSON schema match, content filters, language match |
| Proof for the business | Can we show it is reliable before go-live? | Scores on a reviewed test set, for the customer or audit |
| Monitoring | Has quality drifted? | The same test set every month, next to inference observability (SAP AI 22) |

- **AI Launchpad or Python:** 19.1 and 19.2 are two ways to do the same evaluation, not two steps. Pick one per run.
- **For a developer, the Python path matters more.**
- **Keep it cheap:**
  - 20 to 50 good questions to compare prompts; more only for release gates
  - two or three candidate models, not all of them

### 12.2 Preparing Dataset Files

- You prepare the **test dataset**: the questions every model answers during the evaluation

**What the file must contain**

| Part | Rule |
|---|---|
| Format | A **CSV** file |
| Question column | One column per variable in your prompt template. The template in 12.5 uses `{{?question}}`, so the file needs a column named `question`. |
| Reference column | Optional. Add the expected answer only if you choose metrics that compare against one. |
| Metrics that need a reference | BERT Score, BLEU, ROUGE, Exact Match, Pointwise Correctness |
| Metrics that don't | Pointwise Instruction Following, Answer Relevance, Conciseness, Content Filter on Input and on Output, Language Match |

- **Upload it to your object store bucket, into a `testdata` folder:**

```bash
aws s3 cp DATASET/medicalqna_dataset.csv s3://<your-bucket>/genaiEvaluation/<your-user-id>/testdata/medicalqna_dataset.csv
```

### 12.3 Registering an Object Store Secret in AI Core

- Open the **SAP AI Core Launchpad** and navigate to the **Administration** tab.
- **Object Store** → **Add**

![img](../sap-ai/images/ai-core-genaihub-evaluation/img/image_33.png)

- You must **create an object store secret** with a user defined name (for eg: default) to store **output artifacts** from orchestration runs. This is **mandatory**.
- For **input artifacts**, you may create additional object store secrets with different names if needed.
- If a user defined name (for eg: default) is not configured, orchestration runs will **fail** due to missing output target setup.

### 12.4 Upload and Register Dataset

- After creating the secret, upload your evaluation files to the S3 bucket and register them as an artifact in AI Core
- **The folder layout the evaluation expects**
- Open the **SAP AI Core Launchpad**.
- Navigate to the **Generative AI/Optimization/Artifacts**

![img](../sap-ai/images/ai-core-genaihub-evaluation/img/image_19.png)

- **Select Scenario:** `genai-evaluations`
- **Select Object Store:** `genai-data`

![img](../sap-ai/images/ai-core-genaihub-evaluation/img/image_21.png)

- The dialog shows the **Constructed artifact URL**, `ai://<your secret>/genaiEvaluation/<your-user-id>`. It must name your secret and the folder that holds `testdata/`, not the CSV file itself.

### 12.5 Create the Prompt Template

- **Configure Variables:** Scroll down to **Variable Definitions** and add entries for each variable:
  - `question`
  - Default Value: leave empty or set to `en` for fallback
- **Save the Template**

### 12.6 Create the evaluation: models and metrics

- Go to **Generative AI Hub → Optimization**.
- Click **Create** to start a new evaluation configuration.

![img](../sap-ai/images/ai-core-genaihub-evaluation/img/image_25.png)

- Select the prompt and select more than one model
- Select your registered dataset artifact
- Enter the dataset path (example): `testdata/medicalqna_dataset.csv`

![img](../sap-ai/images/ai-core-genaihub-evaluation/img/image_ail_26.png)

**Select Evaluation Metrics**

![img](../sap-ai/images/ai-core-genaihub-evaluation/img/image_27.png)

- To compare different models and generate a leaderboard, you must select more than one model.
- When multiple models are provided, the evaluation system automatically creates separate evaluation runs for each model within the same execution. This enables the evaluation workflow to compare the runs and compute head-to-head win rates across the selected models.
- In **Additional Configuration**:
  - Set **Number of Repetitions** to `1`.
  - Choose an existing deployment for **Orchestration Endpoint**.

![img](../sap-ai/images/ai-core-genaihub-evaluation/img/image_29.png)

### 12.7 Create and Run Evaluation Execution

- After creating the Evaluation Configuration, the next step is to execute it.
- Once the evaluation configuration is created, the system automatically triggers an evaluation execution.
- Follow these steps to monitor its progress and verify completion:
  - Navigate to **ML Operations** in the SAP AI Core Launchpad.
  - In the sidebar, click **Executions**.

![img](../sap-ai/images/ai-core-genaihub-evaluation/img/image_41.png)

### 12.8 View and Analyze Evaluation Results

- Once the evaluation workflow execution is completed, this step retrieves the aggregated evaluation metrics from the SAP AI Core service by specifying the run name.
- Go to **Optimizations**
  - In the runs section, select the runs you created
  - you can View detailed results of a runs across your selected metrics and models

![img](../sap-ai/images/ai-core-genaihub-evaluation/img/image_46.png)

![img](../sap-ai/images/ai-core-genaihub-evaluation/img/image_46a.png)

- **From Python:**

```python
GET_METRICS_ENDPOINT = f'/v2/lm/metrics?tagFilters=evaluation.ai.sap.com/child-of={execution_id}'
```

- The evaluation stores detailed instance-level results in `results.db`.

### 12.9 Delete Evaluation Artifacts and Configurations

**Delete Executions**
- Go to **ML Operations → Executions**
- Select the execution
- Click **Delete**
- Confirm the deletion

**Delete Evaluation Configurations**
- Go to **ML Operations → Configurations**
- Select the configuration you created
- Click **Delete**

### 12.10 Variation: evaluate an orchestration configuration (SAP AI chapter 20)

- **To compare several models:** create **one orchestration configuration per model** (same prompt, different model), then select all of them in the evaluation, or pass their IDs as `orchestrationRegistryIds` in Python (SAP AI 20.2.7). Each configuration becomes its own run, so you get one run per model.

| | Chapter 19 (Prompt Registry) | Chapter 20 (orchestration configuration) | Chapter 21 (grounding, RAG) |
|---|---|---|---|
| You evaluate | A Prompt Registry template + a list of models | Orchestration configurations | An orchestration configuration **with grounding** |
| Models chosen in | The evaluation itself (AI Launchpad: "select more than one model"; Python: `models`) | Each orchestration configuration's *Model Configuration* | The configuration's *Model Configuration* |
| One run per | Model | Orchestration configuration | Orchestration configuration |
| Extra setup | – | One configuration per model | Resource group with the grounding label, generic secret, grounding pipeline |
| Where the context comes from | – | – | The grounding module at run time (`{{?groundingOutput}}`) |
| Dataset | `medicalqna_dataset.csv`: question (+ reference) | Same | `emanual.csv`: topic, answer, context |
| Typical metrics | Answer quality, plus leaderboard and win rate | Same, plus custom metrics | RAG metrics: Groundedness, Context Relevance… |
| Judge model of a custom LLM-as-a-judge metric | The metric's `spec.configuration.modelConfiguration` (SAP's notebook uses `gpt-5`) | Same | Same |

**Create Orchestration Registry Configuration**
- click create
- In templating add the system prompt
- select the model in model configuration and save the orchestration registry

![img](../sap-ai/images/ai-core-genaihub-evaluation-comprehensive/img/image_ail_or3.png)

- In **Select Test Input** section,
  - select orchestration configuration
  - Select your registered dataset artifact
  - Enter the dataset path (example): `testdata/medicalqna_dataset.csv`
- Click **Next** to go to Metrics selection
- Review all the details on the summary page.
- Once confirmed, click **Create** to start the evaluation job.

![img](../sap-ai/images/ai-core-genaihub-evaluation-comprehensive/img/image_46_01.png)

### 12.11 Variation: grounding evaluation for RAG (SAP AI chapter 21)

- For using the document grounding service, your request must contain the document grounding label set to true. Therefore, existing resource groups without the label won't work.
- **Dataset:** `emanual.csv`

| topic (the question) | answer (the reference answer) | context (the passage the answer comes from) |
|---|---|---|
| 'I want to  enter into Ambient mode. How can I do that?' | 'To enter into Ambient Mode, you need to press the specified button on the remote control. In the provided context, it mentions that to enter Ambient Mode, you should press the button on the Samsung TV remote control.' | Changing the content and settings for Ambient Mode. When you press the button in Ambient Mode , the Ambient Mode browser screen appears. In the Ambient Mode browser screen, you can select content and change the Ambient Mode settings. … *(about 5,600 characters)* |
| 'Where do I find signal information ?' | 'You can find signal information under "Settings" -> "Support" -> "Self Diagnosis" -> "Signal Information."' | Checking digital channel signal info and strength. Settings Support Self Diagnosis Signal Information Try Now If your TV is attached to a separate, over-the-air antenna, you can use the signal strength information to adjust the antenna for increased signal strength and improved HD channel reception. |

**Create a Generic Secret**
- This generic secret needs to be created to provide details of the hyperscaler and bucket details so that grounding service will know how to retrieve data from it
- **SAP AI Core Administration** app and go to **Generic Secrets**. Choose **Add**

![img](../sap-ai/images/ai-core-genaihub-evaluation-with-grounding/img/image078.png)

**Create a Grounding Pipeline**
- Before running grounding evaluations, you must create a grounding pipeline in SAP AI Core. This pipeline is responsible for reading documents from your object store, processing them, and preparing them for retrieval.
- **Generative AI Hub** → **Grounding Management** → **Create Data Repository wizard**
  - Embedding Model: Leave as default (Text Embedding 3 Large).
  - Document Store Type: Select S3.
  - Document Grounding Generic Secret: Select the AWS secret you created in Step 5 (e.g., aws-credentials-1).

![img](../sap-ai/images/ai-core-genaihub-evaluation-with-grounding/img/image080.png)

**Upload Evaluation Files to Object Store and Register Artifact in AI Core:** as in 12.4.

**Create Orchestration Registry Configuration** (as in 12.10, plus grounding)
- In **Grounding** section pass input variables, output variable, and in **Data repositories** add the selected pipeline created in previous step

![img](../sap-ai/images/ai-core-genaihub-evaluation-with-grounding/img/image_ail_or1.png)

![img](../sap-ai/images/ai-core-genaihub-evaluation-with-grounding/img/image_ail_or2.png)

- In templating add the user prompt, with: `Context: {{?groundingOutput}}`

![img](../sap-ai/images/ai-core-genaihub-evaluation-with-grounding/img/image_ail_or3.png)

![img](../sap-ai/images/ai-core-genaihub-evaluation-with-grounding/img/image_ail_or4.png)

- **The context the model sees does not come from your CSV.** The grounding module retrieves it at run time from your data repository
- In the evaluation, select the orchestration configuration:

![img](../sap-ai/images/ai-core-genaihub-evaluation-with-grounding/img/image_26_01.png)

**Select Evaluation Metrics**

![img](../sap-ai/images/ai-core-genaihub-evaluation-with-grounding/img/image_27.png)

- **Input Variable Mapping:** `"prompt/question": "data/topic"`

![img](../sap-ai/images/ai-core-genaihub-evaluation-with-grounding/img/image_35.png)

### 12.12 The metrics: how they are computed

**Computed metrics** (code, no LLM call)

| Metric | How it is computed | Score | Needs a reference |
|---|---|---|---|
| **BLEU** | Share of the output's word sequences (1 to 4 words) that also appear in the reference (precision), with a penalty if the output is too short | 0 to 1 | Yes |
| **ROUGE** | Share of the reference's words (ROUGE-1), word pairs (ROUGE-2) or longest common word sequence (ROUGE-L) found in the output (recall-oriented, often reported as F1) | 0 to 1 | Yes |
| **BERT Score** | Each word of output and reference becomes an embedding; each word is matched to its most similar word on the other side (cosine similarity); averaged into precision, recall and F1 | about 0 to 1 | Yes |
| **Exact Match** | Output identical to the reference (after trimming) | true / false | Yes |
| **JSON Schema Match** | Output parses as JSON and passes your schema (fields, types, allowed values) | true / false | No (a schema) |
| **Language Match** | Detected language of the output equals the expected one | true / false | No |
| **Content Filter on Input / Output** | Whether orchestration's filter blocked the prompt or the answer | true / false | No |

**LLM-as-a-judge metrics** (a judge model rates each answer)

| Metric | What the judge checks | Score | Needs a reference |
|---|---|---|---|
| **Pointwise Instruction Following** | Did the answer follow the instructions in the prompt (format, length, steps)? | Rubric rating, e.g. 1 to 5 | No |
| **Pointwise Correctness** | Is the answer correct, compared with the reference? | Rubric rating | Yes |
| **Pointwise Answer Relevance** | Is the answer about what was asked? | Rubric rating | No |
| **Pointwise Conciseness** | Is the answer short and to the point? | Rubric rating | No |
| **Custom metric** (8.14) | Your own definition, criteria, rubric and examples | Your rubric | Optional |

**Worked example**

|  | Text | Is it right? |
|---|---|---|
| **Question** | How many days of paid leave do employees get? |  |
| **Expected answer** (reference, in your dataset) | Employees get 20 days of paid leave per year. |  |
| **Answer A**: same meaning, other words | Every employee is entitled to twenty paid vacation days a year. | ✅ Correct |
| **Answer B**: one number wrong | Employees get **10** days of paid leave per year. | ❌ Wrong |
| **Answer C**: copies the expected answer | Employees get 20 days of paid leave per year. | ✅ Correct |

**How each metric scores them**

| Metric | What it counts | A (correct, reworded) | B (wrong number) | C (copy) |
|---|---|---|---|---|
| **ROUGE-1** | Expected words that appear in the answer | **0.30**: only "paid", "days", "year" match | **0.89**: 8 of 9 words match | **1.0** |
| **BLEU** (1- and 2-word pieces) | Matching words and word pairs | **0**: no word pair matches | **0.82**: 6 of 8 word pairs match | **1.0** |
| **BERT Score** | Similar meaning, word by word, through embeddings | **High**: "twenty" ≈ "20", "vacation" ≈ "leave" | **Very high**: only "10" differs | **1.0** |
| **Exact Match** | Identical text | false | false | true |
| **Pointwise Correctness** (judge) | A model compares the meaning with the expected answer | **High** | **Low**: 10 ≠ 20 | **High** |

- Only the judge catches B's wrong number. So facts need a judge metric (Correctness, or a custom faithfulness metric); use ROUGE, BLEU and BERT Score for closeness of wording or meaning.

### 12.13 Without reference answers

- The key check for summaries is **faithfulness**, and it needs no reference:
  - Criteria: every fact appears in the resume; no invented skills, employers or years; all 5 fields covered.
  - Rating rubric: 1 = invented facts, 3 = correct but incomplete, 5 = complete and faithful.

**RAG with only questions**

| Works with only `topic` | Type | What it judges |
|---|---|---|
| Pointwise RAG Groundedness | LLM-as-a-judge | Is the answer supported by the **retrieved** context? |
| Pointwise RAG Context Relevance | LLM-as-a-judge | Did retrieval fetch passages relevant to the question? |
| Pointwise Answer Relevance, Instruction Following, Conciseness | LLM-as-a-judge | On topic; follows the prompt's rules; short enough |
| A custom judge metric (8.14) | LLM-as-a-judge | Your own rule, for example "no facts outside the context" |
| Content Filter on Input / Output, Language Match, JSON Schema Match | Computed, no reference | Safety, language, format |

> [!WARNING]
> **⚠️ A judge can't tell whether retrieval found the *right* passage**
> - It only sees what was fetched. A plausible but wrong section can still score as "grounded".

### 12.14 Adding your own metric

- **Through the API only.** AI Launchpad can select custom metrics but not create them

| Step | What you do |
|---|---|
| 1. Define | Write the metric as JSON: name, scenario, version, judge model, judge prompt, rating rubric |
| 2. Register | `POST {AI_API_URL}/v2/lm/evaluationMetrics`. SAP's `create_or_get_metric()` checks whether it exists, creates it, and returns its **ID** |
| 3. Use | Add its ID to the metrics list (`",".join([system_metrics, custom_metric_ids])`), or select it in AI Launchpad |
| 4. Read | Its scores appear next to the system metrics, per run |

```json
{
  "name": "answer-uses-only-context",
  "scenario": "genai-evaluations",
  "version": "0.0.1",
  "evaluationMethod": "llm-as-a-judge",
  "metricType": "evaluation",
  "spec": {
    "outputType": "numerical",
    "promptType": "structured",
    "configuration": {
      "modelConfiguration": { "name": "gpt-5", "version": "2025-08-07" },
      "promptConfiguration": {
        "definition": "Check whether every statement in the response is supported by the retrieved context.",
        "criteria": "No facts outside the context; says so when the context has no answer.",
        "ratingRubric": [
          { "rating": 1, "rule": "Contains facts not in the context" },
          { "rating": 3, "rule": "Supported, but incomplete" },
          { "rating": 5, "rule": "Fully supported and complete" }
        ]
      }
    }
  }
}
```

| Field | Meaning |
|---|---|
| `name`, `scenario`, `version` | Identify the metric. Raise `version` when you change it |
| `evaluationMethod: "llm-as-a-judge"` | A model scores the answers, not code |
| `outputType` | `numerical` (a 1 to 5 rating) or text. Only numerical or Boolean metrics can also be used in prompt optimization (SAP AI Core guide) |
| `modelConfiguration` | **The judge model**: your choice. SAP's examples use `gpt-5`, `gpt-4o` (this chapter's notebook) and `gemini-2.5-pro` |
| `promptConfiguration` | What the judge is told: definition, criteria, rating rubric; examples can be added |

## 13. Prompt optimization

### 13.1 What it optimizes, and why

- **Aim:** you have a prompt that works well on one model. Prompt optimization rewrites it so it also works well on **another** model, without hand-tuning
- **What changes:** only the **prompt template** (its wording and instructions).
- **What it optimizes against:**
  - your dataset: 25 to 200 records, each an **input** with the **expected answer** (13.3);
  - one metric (13.2), which it tries to maximize.
- **How it runs:**
  1. It scores your original prompt on the origin model, which gives the **baseline score**.
  2. On each target model it tries prompt variants and scores each one against your expected answers.
  3. It keeps the best-scoring variant and saves it as a **new prompt** in the Prompt Registry, one per target model.
- **Why it's needed:** a prompt is quietly tuned to one model's habits. On another model the same prompt may add text around the JSON, rename keys, or judge urgency differently.
- a run doesn't always improve the score. Compare the result with the baseline before you switch.

**Two ways to use it**

| | Move a prompt to another model | Build a prompt from a rough start |
|---|---|---|
| Starting prompt | One that already works | A rough one-liner with the variable (e.g. `{{?question}}`) |
| Origin model | The model it works on: gives the baseline score | Optional |
| Target model | The new model | The model you will actually use |
| What you get | The same quality on the new model | A full, detailed prompt built from your data |
| SAP example | SAP AI chapter 23: GPT-4o → Gemini 2.5 Pro | SAP AI chapter 26: a two-line prompt becomes one with tool schemas, normalization rules and strict JSON-only output, "you wrote none of it by hand" |

- Either way the **baseline prompt is required** (a wizard field marked `*`); only the origin model is optional.
- Either way **the data does the work**: the prompt is shaped to fit your expected answers, so they must cover the real cases.

### 13.2 The two metric types: JSON_Match and Semantic Similarity

| | JSON_Match | Semantic Similarity |
|---|---|---|
| Evaluation method | **Computed**: plain code, no LLM | **LLM-as-a-judge**: another LLM scores it |
| SAP's description | "determines if the LLM's JSON output matches the golden JSON output" | "uses an LLM-as-a-judge to evaluate the semantic similarity of the model response relative to target golden …" |
| What counts as right | Output JSON equals the expected JSON | Output **means** the same as the expected answer, even if worded differently |
| Use it for | Classification and extraction with a fixed JSON shape (the tutorial's facility emails) | Free-text answers: short replies, summaries, explanations |
| Example | Expected `"urgency": "high"`, got `"medium"` → not a match | Expected "Book a cleaning team this week", got "Please schedule cleaners within the next few days" → high similarity |
| Cost and speed | Free and instant, same result every time | Extra LLM calls per record; scores can vary slightly between runs |
| In the tutorial | Used: `json_exact_match` (Optimization Objective: maximize) | Not used |

- Rule of thumb: if one exact answer is right, use **JSON_Match**; if several wordings are right, use **Semantic Similarity**.

### 13.3 Prepare Dataset

Each record must include:
- input – the user message or text prompt
- answer – the expected model response (in valid JSON format)

```json
[
    {
        "fields": {
            "input": "Subject: Urgent Assistance Required for Specialized Cleaning Services\n\nDear ProCare 
			Facility Solutions Support Team. Could you please arrange for a specialized cleaning team to 
			visit our home at the earliest convenience? We would greatly appreciate it if this could be 
			prioritized since we want to host a large party this week.\n\nThank you for your prompt 
			attention to this matter. We look forward to your swift response and assistance.\n\nBest 
			regards,\n[Sender]"
        },
        "answer": "{\"categories\": {\"routine_maintenance_requests\": false, 
		\"customer_feedback_and_complaints\": false, \"training_and_support_requests\": false, 
		\"quality_and_safety_concerns\": false, \"sustainability_and_environmental_practices\": false, 
		\"cleaning_services_scheduling\": false, \"specialized_cleaning_services\": true, 
		\"emergency_repair_services\": false, \"facility_management_issues\": false, 
		\"general_inquiries\": false}, \"sentiment\": \"neutral\", \"urgency\": \"high\"}"
    },
  {...}
]
```

### 13.4 Register Object Store Secret in AI Core

As in 12.3.

### 13.5 Register Dataset Artifact

![Optimizations: registering the dataset artifact](../sap-ai/images/ai-core-genaihub-prompt-optimization/img/image_ail01.png)

### 13.6 Create the Prompt Template

### 13.7 Register an Optimization Configuration

![Select a task type: Prompt Optimization or Evaluation](../sap-ai/images/ai-core-genaihub-prompt-optimization/img/image_ail04.png)

![Step 1, Select Test Input: baseline prompt, origin model GPT-4o, target model Gemini 2.5 Pro, dataset](../sap-ai/images/ai-core-genaihub-prompt-optimization/img/image_ail05.png)

![Step 2, Select Metric: Semantic Similarity (LLM-as-a-judge) or JSON_Match (computed)](../sap-ai/images/ai-core-genaihub-prompt-optimization/img/image_ail06.png)

![Step 3, Additional Configurations: the adapted prompt template name and version for each target model](../sap-ai/images/ai-core-genaihub-prompt-optimization/img/image_ail07.png)

![Step 4, Review](../sap-ai/images/ai-core-genaihub-prompt-optimization/img/image_ail08.png)

### 13.8 Run the Prompt Optimization Execution

- Once the prompt optimization execution completes successfully, the system generates an optimized version of your prompt and stores it in the Prompt Registry.
- You can review the optimization results, inspect metrics, and compare the base and optimized prompts to understand how performance has improved.

## 14. Predicting from tables with SAP RPT-1

What RPT-1 is: 1.6.

### 14.1 The Dataset

| Column | Role |
|---|---|
| **Days Late** | Regression target — numeric prediction |
| **Risk Score** | Classification target — category label + confidence |

Sample rows from the dataset:

```
Transaction ID    Customer Type    Industry    Region           Currency    Invoice Amount    Days Late    Risk Score
TXN AZT67X0T      Small Business   Education   Middle East      USD         30214.02          [PREDICT]    [PREDICT]
TXN SY4HFYMZ      Individual       Healthcare  Middle East      USD         1045.84           14           Medium
TXN RWO7A9Z2      Small Business   Education   Europe           GBP         17920.85          10           Low
TXN C18O8PW7      Small Business   Education   Europe           GBP         12768.45          [PREDICT]    [PREDICT]
```

- Rows with known Days Late and Risk Score values are context rows — the model learns from these. Rows marked [PREDICT] are the prediction rows the model will fill in.
- Context rows must appear before [PREDICT] rows.

### 14.2 Deploy SAP RPT-1

1. **Generative AI Hub → Model Library**

![Model Library in SAP AI Launchpad](../sap-ai/images/ai-core-genaihub-sap-rpt-model-usage/img/model_library.png)

2. Pick the variant:
   - sap-rpt-1-small — optimised for speed and high throughput
   - sap-rpt-1-large — optimised for highest accuracy

![The RPT-1 deployment running](../sap-ai/images/ai-core-genaihub-sap-rpt-model-usage/img/deployment_running.png)

3. **Copy the Deployment ID**

![Deployment details with the Deployment ID](../sap-ai/images/ai-core-genaihub-sap-rpt-model-usage/img/deployment_url.png)

- The full predict endpoint URL follows this pattern: `https://<AI_API_BASE_URL>/v2/inference/deployments/<DEPLOYMENT_ID>/predict`
- SAP AI Launchpad does not currently provide a direct UI for sending RPT-1 predict payloads.

### 14.3 Python SDK

1. **Install dependencies:** `pip install ai-core-sdk sap-ai-sdk-gen pandas tabulate`
2. **Load credentials and create the AI Core client.**

```python
ai_core_client = create_ai_core_client(credCF)
```

3. **Load and prepare the dataset**

```python
df = pd.read_excel('payment-delay-data.xlsx', dtype=str).fillna('')

# Configuration
INDEX_COLUMN  = 'Transaction ID'
TARGET_REG    = 'Days Late'    # regression target — numeric prediction
TARGET_CLS    = 'Risk Score'   # classification target — category + confidence
PREDICT_TOKEN = '[PREDICT]'
RPT_MODEL     = 'sap-rpt-1-small'  # or 'sap-rpt-1-large' for highest accuracy

print(f'Dataset shape : {df.shape}')
print(f'Columns       : {list(df.columns)}')
df.head(3)
```

![The dataset loaded in Python](../sap-ai/images/ai-core-genaihub-sap-rpt-model-usage/img/py_dataset.png)

4. **Separate context rows from prediction rows.**

```python
context_mask = (
    (df[TARGET_REG] != PREDICT_TOKEN) & (df[TARGET_REG] != '') &
    (df[TARGET_CLS] != PREDICT_TOKEN) & (df[TARGET_CLS] != '')
)
context_df = df[context_mask].copy().reset_index(drop=True)

# Prediction rows — rows where either target contains [PREDICT]
predict_mask = (
    (df[TARGET_REG] == PREDICT_TOKEN) |
    (df[TARGET_CLS] == PREDICT_TOKEN)
)
predict_df = df[predict_mask].copy().reset_index(drop=True)

print(f'Context rows (model learns from these) : {len(context_df)}')
print(f'Prediction rows (model fills these in) : {len(predict_df)}')
```

5. **Build and send the RPT-1 prediction request.** Both regression and classification targets are predicted in a single API call.

```python
from gen_ai_hub.proxy.native.sap.models import RPTRequest, PredictionConfig, TargetColumn
from gen_ai_hub.proxy.native.sap.client import RPTClient

# Context rows must come first, followed by prediction rows
all_rows = context_df.to_dict(orient='records') + predict_df.to_dict(orient='records')

# Build the prediction request
body = RPTRequest(
    prediction_config=PredictionConfig(
        target_columns=[
            TargetColumn(
                name=TARGET_REG,
                task_type='regression',
                prediction_placeholder=PREDICT_TOKEN
            ),
            TargetColumn(
                name=TARGET_CLS,
                task_type='classification',
                prediction_placeholder=PREDICT_TOKEN
            )
        ]
    ),
    index_column=INDEX_COLUMN,
    rows=all_rows
)

# Call the model
client = RPTClient()
response = client.predict(body=body, model_name=RPT_MODEL)

print(f'Predictions received: {len(response.predictions)}')
```

6. **Parse and display the results**

```python
from tabulate import tabulate

results = []
for pred in response.predictions:
    results.append({
        INDEX_COLUMN             : pred[INDEX_COLUMN],
        'Predicted Days Late'    : pred[TARGET_REG][0].prediction,
        'Predicted Risk Score'   : pred[TARGET_CLS][0].prediction,
        'Risk Score Confidence'  : round(pred[TARGET_CLS][0].confidence, 4)
    })

print(tabulate(results, headers='keys', tablefmt='grid'))
```

Sample output:

```
+------------------+-----------------------+------------------------+-------------------------+
| Transaction ID   |   Predicted Days Late | Predicted Risk Score   |   Risk Score Confidence |
+==================+=======================+========================+=========================+
| TXN AZT67X0T     |              20.2029  | High                   |                    0.72 |
+------------------+-----------------------+------------------------+-------------------------+
| TXN RWO7A9Z2     |              19.9569  | High                   |                    0.69 |
+------------------+-----------------------+------------------------+-------------------------+
| TXN C18O8PW7     |              18.2233  | High                   |                    0.75 |
+------------------+-----------------------+------------------------+-------------------------+
| TXN MQ5R05JP     |              41.6997  | Medium                 |                    0.62 |
+------------------+-----------------------+------------------------+-------------------------+
| TXN RO3WUTF4     |              10.7311  | High                   |                    0.78 |
+------------------+-----------------------+------------------------+-------------------------+
```

**Reading the response:**
- **Regression** — `pred[TARGET_REG][0].prediction` returns the numeric value directly. No confidence score is returned for regression targets.
- **Classification** — `pred[TARGET_CLS][0].prediction` returns the category label. `pred[TARGET_CLS][0].confidence` returns a score between 0 and 1 — higher means more certain

### 14.4 Context rows: how many and which

- **How many context rows do you need?** SAP's experiments show that 1,000–2,000 randomly sampled rows are sufficient to outperform narrow AI models trained on millions of rows for most enterprise use cases. For many-class classification targets, use stratified sampling to ensure all classes appear in the context rows
- sap-rpt-1-small accepts up to 2048 context rows and 100 columns — SAP recommends 500–2,000 rows for a balanced trade-off between prediction quality, inference speed, and cost. sap-rpt-1-large accepts up to 65536 context rows and 256 columns — SAP recommends 4,000–8,000 rows for complex enterprise use cases requiring highest accuracy.
- Both variants support up to 128 simultaneous prediction rows and 10 simultaneous target columns per API call.
- Sample randomly for balanced datasets
- If your data changes over time, weight sampling toward recent records
- Use descriptive column names

### 14.5 When predictions look wrong

| Symptom | Cause | Fix |
|---|---|---|
| Low confidence scores (below 0.5) | Insufficient or unrepresentative context rows | Increase context rows; use stratified sampling for many-class targets |
| All rows returning the same prediction | All context rows belong to one class | Ensure context rows contain examples of all possible target categories |

### 14.6 Prepare the Parquet File

- In SAP's tutorial this file is used by the JavaScript SDK (`predictParquet()`) and by Bruno (the `predict_parquet` request).
- The Python SDK steps (14.3) read `payment-delay-data.xlsx` directly and send the rows as JSON, and AI Launchpad (14.2) has no prediction screen. Neither uses this file.

```python
import pandas as pd

# Read Excel
df = pd.read_excel("payment-delay-data.xlsx")

# Convert problematic columns to string
df["Days Late"] = df["Days Late"].astype(str)
df["Risk Score"] = df["Risk Score"].astype(str)

# Save as Parquet
df.to_parquet("payment_transactions.parquet", index=False)

print("Parquet file generated successfully!")
```

- Parquet preserves column data types natively and is significantly more compact than CSV for large datasets. It is the required format for the `/predict_parquet` endpoint.

## 15. ABAP AI scenarios with ISLM

### 15.1 Create an Intelligent Scenario

1. In the SAP Fiori launchpad of your SAP S/4 HANA system, choose the Intelligent Scenarios Fiori Application tile as depicted below. Alternatively, you may start in the SAP GUI and start transaction `F4469`

![Open the Intelligent Scenarios Fiori App](../sap-ai/images/abap-islm-simple-genai-scenario/imgs/openINTSApp.png)

2. Create a Side-by-Side intelligent scenario (INTS)

![Create side-by-side Intelligent Scenario](../sap-ai/images/abap-islm-simple-genai-scenario/imgs/createINTSSBS.png)

3. In the creation screen, first configure the intelligent scenario type Generative AI, which adjusts the Fiori creation screen. You can now provide the mandatory information for the INTS, e.g. the INTS name `ZDEMO_INTS`. Make sure to additionally provide the Usage Type.

![Configure the Intelligent Scenario](../sap-ai/images/abap-islm-simple-genai-scenario/imgs/configureINTS.png)

4. Click on Add Model, which opens the configuration of the Intelligent Scenario Model (INTM), which will be named `ZDEMO_INTM` in this tutorial.

![Configure the Intelligent Scenario Model](../sap-ai/images/abap-islm-simple-genai-scenario/imgs/configureINTM.png)

5. Finally, publish the intelligent scenario. This step registers the intelligent scenario in the ISLM framework

![Publish the Intelligent Scenario](../sap-ai/images/abap-islm-simple-genai-scenario/imgs/publishINTS.png)

- The intelligent scenario (and the intelligent model) are transportable ABAP development artefacts

![Choose the ABAP package for the Intelligent Scenario](../sap-ai/images/abap-islm-simple-genai-scenario/imgs/selectPackage.png)

### 15.2 Deploy and Activate the Intelligent Scenario

1. Choose the Intelligent Scenario Management Fiori tile in your SAP Fiori launchpad as depicted below. Alternatively, you may start again from SAP GUI using transaction `F4470`

![Open the Intelligent Scenario Management Fiori App](../sap-ai/images/abap-islm-simple-genai-scenario/imgs/openINTSManageApp.png)

2. Choose the previously created and published intelligent scenario.
3. Choose from the available trainings (there should be only one visible) and Deploy, which actually creates an LLM deployment on SAP AI Core
4. Once the deployment status changes to Deployed, you can proceed by activating the LLM deployment. Choose the For All to activate it for the usage by all users

![Deployment in status deployed; trigger activation of deployment](../sap-ai/images/abap-islm-simple-genai-scenario/imgs/activateINTS_statusDeployed.png)

![Deployment in status deployed and activated](../sap-ai/images/abap-islm-simple-genai-scenario/imgs/activateINTS_final.png)

### 15.3 Consume the Intelligent Scenario in a simple ABAP Class

- Use ABAP Development Tools in Eclipse, for creating an ABAP class containing the following ABAP coding.

```abap
CLASS zdemo_islm_simple DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC .

  PUBLIC SECTION.
  INTERFACES if_oo_adt_classrun.
  PROTECTED SECTION.
  PRIVATE SECTION.
    DATA: user_message TYPE string,
          system_role  TYPE string.

    CONSTANTS:
      ints    TYPE islm_de_sbs_is_name VALUE 'ZDEMO_INTS'.
ENDCLASS.

CLASS zdemo_islm_simple IMPLEMENTATION.
  METHOD if_oo_adt_classrun~main.
    user_message = |Dear Joe, I'm Jane Doe, and I'm interested in joining your AI team. I have a basic understanding of computers | &&
                   |and I'm excited about AI.| &&
                   |Key highlights of my profile:| &&
                   |Completed an online course on basic computer skills (2015)| &&
                   |Familiar with Microsoft Office and Google Suite | &&
                   |Enjoy working with people and have experience in customer service | &&
                   |Willing to learn and take on new challenges | &&
                   |I'm looking for a new opportunity and think your team might be a good fit. Please find my resume attached. | &&
                   |Best regards,| &&
                   |Jane Doe | &&
                   |(jane.doe@email.com, 555-901-2345)|.
    system_role = |Briefly summarize the user input, i.e. give a personal description, | &&
                  |summarize and rate if this person | &&
                  |fits into our team of AI enthusiats.|.

    TRY.
        DATA(api) = cl_aic_islm_compl_api_factory=>get( )->create_instance( islm_scenario = ints ).
        DATA(container) = api->create_message_container( ).
        container->set_system_role( system_role = system_role ).
        container->add_user_message( message = user_message ).

        DATA(res) = api->execute_for_messages( messages = container )->get_completion( ).
        out->write( res ).
      CATCH cx_aic_api_factory INTO DATA(cx_factory).
        out->write( cx_factory->get_longtext( ) ).
      CATCH cx_aic_completion_api INTO DATA(cx_completion).
        out->write( cx_completion->get_longtext( ) ).
    ENDTRY.
  ENDMETHOD.

ENDCLASS.
```

- You can activate and run the ABAP Class, using Run as > ABAP Application (Console), resulting in an output on the ABAP console like

```text
Summary
- Jane Doe: basic computer skills, completed an online course on basic computer skills (2015).
- Familiar with Microsoft Office and Google Suite.
- Experience in customer service and enjoys working with people.
- Eager to learn, open to new challenges, seeking a new opportunity. Contact: jane.doe@email.com, 555-901-2345.

Fit for an AI-enthusiast team (short rating)
- Overall fit: Moderate — 3/5.
  - Strengths: enthusiasm, customer-facing experience, collaboration skills, willingness to learn — valuable for community, project coordination, documentation, or client-facing roles on an AI team.
  - Gaps: lacks technical AI/ML skills (no programming, data, or machine learning experience listed), which limits fit for core engineering or research roles.

Quick suggestions to improve fit
- Learn Python and basic data handling (pandas, NumPy).
- Take introductory AI/ML courses (e.g., Coursera/fast.ai) and build small projects (chatbot, dataset exploration).
- Contribute to documentation, testing, or community support to get into an AI team without heavy coding initially.
- Create a simple portfolio or GitHub with any projects and list recent trainings to demonstrate growth.
```

### 15.4 Variation: with the orchestration service (SAP AI chapter 44)

The same steps as 15.1 to 15.3, with these differences:

1. **Prepare the execution flow template:** build an orchestration configuration in AI Launchpad (as in section 4), then retrieve the orchestration configuration for later use in your custom ABAP AI application. Switch to the JSON view and copy the content

![Switch to JSON view](../sap-ai/images/abap-islm-orchestration-service-consumption/imgs/configureLP_12_switchToViewJSON.png)

2. **Create an Intelligent Scenario** (as in 15.1). In order to consume SAP AI Core's Orchestration Service features, ISLM requires an execution flow template. Add the execution flow template

![Upload the Execution Flow Template to the INTS](../sap-ai/images/abap-islm-orchestration-service-consumption/imgs/uploadExecutionFlowTemplate.png)

3. Check the orchestration modules are configured as expected, namely the data masking, input and output filtering, and the output translation should be visible in your intelligent model

4. **Prompt templates:**

![Add prompt templates](../sap-ai/images/abap-islm-orchestration-service-consumption/imgs/intm_add_model_templates.png)

   - Provide a template for the system prompt

![Prompt template holding the system prompt](../sap-ai/images/abap-islm-orchestration-service-consumption/imgs/intm_add_system_prompt_template.png)

   - Provide a template for the user prompt

![Prompt template holding the user input prompt](../sap-ai/images/abap-islm-orchestration-service-consumption/imgs/intm_add_user_prompt_template.png)

5. Safe the intelligent model draft

![Safe INTM draft](../sap-ai/images/abap-islm-orchestration-service-consumption/imgs/intm_save_draft_after_prompt_templates.png)

6. Navigate back to the intelligent scenario and publish it

![Publish the intelligent scenario](../sap-ai/images/abap-islm-orchestration-service-consumption/imgs/ints_publish.png)

7. **Deploy and Activate the Intelligent Scenario:** as in 15.2.
8. **The ABAP class** uses the orchestration API: the templating with the two prompt templates, then `execute( )->orchestration_result( )->completion( )`. Run it as in 15.3.

```abap
CLASS zdemo_islm_orch DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC .

  PUBLIC SECTION.
  INTERFACES if_oo_adt_classrun.
  PROTECTED SECTION.
  PRIVATE SECTION.
    DATA: user_message TYPE string,
          system_role  TYPE string.

    CONSTANTS:
      ints    TYPE islm_de_sbs_is_name VALUE 'ZDEMO_INTS_ORCH'.
ENDCLASS.

CLASS zdemo_islm_orch IMPLEMENTATION.
  METHOD if_oo_adt_classrun~main.
    user_message = |Dear Joe, I'm Jane Doe, and I'm interested in joining your AI team. I have a basic understanding of computers | &&
                   |and I'm excited about AI.| &&
                   |Key highlights of my profile:| &&
                   |Completed an online course on basic computer skills (2015)| &&
                   |Familiar with Microsoft Office and Google Suite | &&
                   |Enjoy working with people and have experience in customer service | &&
                   |Willing to learn and take on new challenges | &&
                   |I'm looking for a new opportunity and think your team might be a good fit. Please find my resume attached. | &&
                   |Best regards,| &&
                   |Jane Doe | &&
                   |(jane.doe@email.com, 555-901-2345)|.
    system_role = |Briefly summarize the user input, i.e. give a personal description, | &&
                  |summarize and rate if this person | &&
                  |fits into our team of AI enthusiats.|.

    TRY.

        DATA(api) = cl_aic_islm_orch_api_factory=>get( )->create_instance( islm_scenario = ints ).

        api->configure_templating( )->add_user_message( user_message ).
        api->configure_templating( )->add_assistant_message( system_role ).
        api->configure_templating( )->add_prompt_template( template_id  = 'ISLM_USERINPUT'
                                                           message_type = aic_prompt_message_type=>user_message ).
        api->configure_templating( )->add_prompt_template( template_id  = 'ISLM_SYSTEMPROMPT'
                                                           message_type = aic_prompt_message_type=>system_role ).

        FINAL(response) = api->execute( )->orchestration_result( )->completion( ).

        out->write( response ).

      CATCH cx_aic_api_factory INTO DATA(cx_factory).
        out->write( cx_factory->get_longtext( ) ).
      CATCH cx_aic_orchestration_api INTO DATA(cx_orch).
        out->write( cx_orch->get_longtext( ) ).
      CATCH cx_aic_orch_api_aicore_int INTO DATA(cx_orch_int).
        out->write( cx_orch_int->get_longtext( ) ).

    ENDTRY.
  ENDMETHOD.

ENDCLASS.
```

### 15.5 Variation: with grounding (SAP AI chapter 45)

The same steps as 15.4, with these differences:

1. **Prepare the Execution Flow Template** (as in 15.4).
2. **Create an Intelligent Scenario** (as in 15.1), then in its model:
   - Navigate to the Execution Flow Template tab and click on Upload.
   - In order to use grounding, add a data repository of type Vector, which enables the option to add grounding templates to the INTM.

![Add Grounding Items](../sap-ai/images/abap-islm-orchestration-grounding-consumption/imgs/Create_INTS_6_Add_Vector.png)

   - Configure the grounding item, i.e. set the search configuration to 1 and use Max Document Count.

![Configure vector grounding details](../sap-ai/images/abap-islm-orchestration-grounding-consumption/imgs/Create_INTS_7_Vector_Config.png)

3. Navigate to the Model Settings tab and add two prompt templates

![Add prompt template](../sap-ai/images/abap-islm-orchestration-grounding-consumption/imgs/Create_INTS_8_Add_Prompt_Template.png)

   - Add a prompt template for the user prompt `USERPROMPT`, choose Display Template Information to Yes, and add the prompt specification as: `Based on {ISLM_UserInput}, briefly summarize, i.e. give a personal description, summarize and rate if this person fits into our team of AI enthusiats.`

![Configure a template for the user prompt](../sap-ai/images/abap-islm-orchestration-grounding-consumption/imgs/Create_INTS_9_Add_USERPROMPT.png)

   - Add a prompt template for the system prompt `SYSTEMPROMPT`, choose Display Template Information to Yes, and add the prompt specification as `Respect the guidelines given from {ISLM_GROUNDING_OUTPUT}.`

![Configure a template for the system prompt](../sap-ai/images/abap-islm-orchestration-grounding-consumption/imgs/Create_INTS_10_Add_SYSTEMPOMPT.png)

4. Add a grounding template, which is used as input for the grounding module, i.e. adds a query for the grounding documents

![Configure a grounding template](../sap-ai/images/abap-islm-orchestration-grounding-consumption/imgs/Create_INTS_11_Add_Grounding.png)

   - For the `GROUNDING_QUERY`, specify the prompt as `Select the right grounding document for application evaluation based on the organization type {ISLM_OrgType}`

![Configure the grounding query template](../sap-ai/images/abap-islm-orchestration-grounding-consumption/imgs/Create_INTS_12_Add_GroundingQuery.png)

   - There are pre-defined variables like `ISLM_GROUNDING_OUTPUT` and pre-defined dynamic parameters formatted like `ISLM_abc`, where `abc` can be chosen (case-sensitive) according to custom needs. The usage of `ISLM_GROUNDING_OUTPUT` in one of the prompts is mandatory, leading to orchestration execution errors if omitted.

5. Safe the intelligent scenario model draft and navigate back to the intelligent scenario `ZDEMO_INTS_GROUNDING`. In the scenario covered in this tutorial, the application will be used to rate a job application given to organisation-specific ratings. The guidelines for these ratings are given by documents (txt files in our example), which are used to ground the large language model response. The files can be obtained from this repository. Navigate to the document tab, upload the grounding documents, and publish the INTS:

     a. SW_DEV_CONSULTING: Gudilelines for Software Development Consulting
     b. CONTROLLING: Guidelines for Controlling
     c. HR: Guidelines for Human Ressources
     d. SW_DEV_AI: Guidelines for Software Development focus on Artificial Intelligence
     e. SW_DEV: Guidelines for Software Development (general)

![Upload the Grounding documents](../sap-ai/images/abap-islm-orchestration-grounding-consumption/imgs/Create_INTS_13_Add_Grounding_Documents.png)

6. Confirm the intelligent scenario to be published
7. **Deploy and Activate the Intelligent Scenario** (as in 15.2).
8. **Consume the Intelligent Scenario in a Simple ABAP Class:** run it as in 15.3.

```abap
CLASS zdemo_islm_grounding DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC .

  PUBLIC SECTION.
  INTERFACES if_oo_adt_classrun.
  PROTECTED SECTION.
  PRIVATE SECTION.
    DATA: user_message TYPE string,
          system_role  TYPE string.

    CONSTANTS:
      ints           TYPE islm_de_sbs_is_name VALUE 'ZDEMO_INTS_GROUNDING',
      grounding_hint TYPE string VALUE 'Software Development (AI Focus)'.
ENDCLASS.

CLASS zdemo_islm_grounding IMPLEMENTATION.
  METHOD if_oo_adt_classrun~main.
    user_message = |Dear Joe, I'm Jane Doe, and I'm interested in joining your AI team. I have a basic understanding of computers | &&
                   |and I'm excited about AI.| &&
                   |Key highlights of my profile:| &&
                   |Completed an online course on basic computer skills (2015)| &&
                   |Familiar with Microsoft Office and Google Suite | &&
                   |Enjoy working with people and have experience in customer service | &&
                   |Willing to learn and take on new challenges | &&
                   |I'm looking for a new opportunity and think your team might be a good fit. Please find my resume attached. | &&
                   |Best regards,| &&
                   |Jane Doe | &&
                   |(jane.doe@email.com, 555-901-2345)|.

    TRY.

        DATA(api) = cl_aic_islm_orch_api_factory=>get( )->create_instance( islm_scenario = ints ).

        " Use the 'SYSTEMPROMPT' template as system prompt
        api->configure_templating( )->add_prompt_template( template_id  = 'SYSTEMPROMPT'
                                                           message_type = aic_prompt_message_type=>system_role ).

        " Use the 'USERPROMPT' template as user prompt and add the user_massage as input parameter
        api->configure_templating( )->add_prompt_template( template_id  = 'USERPROMPT'
                                                           message_type = aic_prompt_message_type=>user_message ).
        api->set_input_parameter( name  = 'ISLM_UserInput'
                                  value = user_message ).

        " configure the grounding, i.e. enable it and provide the input for the grounding query 
        api->configure_grounding( )->add_grounding_template(
            template_id         = 'GROUNDING_QUERY'
            template_parameters = VALUE #( ( name  = 'ISLM_OrgType'
                                             value = grounding_hint ) ) ).

        FINAL(execute) = api->execute( ).
        " For demo purpose only: check the grounding module's output, i.e. check
        " which document has been retrieved by the grounding query
        FINAL(grounding_output) = execute->grounding_result( )->output( ).

        " run the LLM request using the full orchestration service pipeline
        FINAL(response) = execute->orchestration_result( )->completion( ).

        " provide results as console output
        out->write( '***Grounding result:***' ).
        out->write( grounding_output ).

        out->write( '***AI Response:***' ).
        out->write( response ).

      CATCH cx_aic_api_factory INTO DATA(cx_factory).
        out->write( cx_factory->get_longtext( ) ).
      CATCH cx_aic_orchestration_api INTO DATA(cx_orch).
        out->write( cx_orch->get_longtext( ) ).
    ENDTRY.
  ENDMETHOD.

ENDCLASS.
```

**Grounding result:**

```json
{
  "organization_type": "Software Development (AI Focus)",
  "rating_scale": {
    "min": 1,
    "max": 5,
    "definitions": {
      "1": "Very weak / insufficient evidence",
      "2": "Below average",
      "3": "Meets expectations",
      "4": "Above average",
      "5": "Exceptional"
    }
  },
  "overall_rating_calculation": "Weighted average of all aspect scores",
  "aspects": [
    {
      "name": "AI & Machine Learning Expertise",
      "description": "Knowledge of ML algorithms, deep learning, data modeling, and AI theory.",
      "weight": 0.40
    },
    {
      "name": "Applied Research & Experimentation",
      "description": "Ability to design experiments, evaluate models, and iterate based on results.",
      "weight": 0.25
    },
    {
      "name": "Engineering AI Systems",
      "description": "Skills in deploying, scaling, and maintaining AI models in production systems.",
      "weight": 0.20
    },
    {
      "name": "Ethical & Critical Awareness",
      "description": "Understanding of AI risks, bias, limitations, and responsible usage.",
      "weight": 0.15
    }
  ]
}
```

**AI Response:**

```text
## Candidate Summary: MASKED_PERSON

**Personal Description:**
MASKED_PERSON is a career changer with basic computer literacy and customer service background, seeking to transition into AI. Shows enthusiasm and willingness to learn but lacks technical foundation in AI/ML.

**Key Strengths:**
- Strong interpersonal skills from customer service experience
- Demonstrated willingness to learn new technologies
- Collaborative mindset ("enjoy working with people")

**Key Gaps:**
- No AI/ML technical knowledge or experience
- Limited programming background
- 9-year gap since last technical training (2015)

## Ratings Assessment:

**AI & Machine Learning Expertise:** 1/5 (Weight: 40%)
- No evidence of ML algorithms, data modeling, or AI theory knowledge

**Technical Implementation & Experimentation:** 1/5 (Weight: 25%)
- No experience with model development, testing, or experimentation

**Production & Deployment Skills:** 1/5 (Weight: 20%)
- No systems experience or technical deployment capabilities

**Ethical & Critical Awareness:** 2/5 (Weight: 15%)
- Shows basic awareness through interest in joining AI team, but no demonstrated understanding
```
