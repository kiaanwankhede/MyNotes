# SAP AI Core, the generative AI hub and SAP AI Launchpad

*Where SAP's AI models run, how you reach them without code, and how a company keeps prompts, models and quotas under control.*

## 3.1 Three pieces, two ways in

- **Why it matters:** every "SAP AI" project, from a chat app to a RAG service, sits on these pieces. Mixing them up is the most common beginner mistake.
- **SAP AI Core** is the **runtime**: the place in BTP where AI models run, with the CPU, GPU and memory they need.
  - It existed before generative AI, for **classic machine learning**: you bring data and code, train a model, deploy and use it. (SAP's earlier AI brand was SAP Leonardo.)
- **The generative AI hub** is an **extension inside AI Core** that gives you ready-made LLMs from SAP and its partners. You don't train them; you call them.
  - Not to be confused with **SAP AI Agent Hub**, the governance view of running agents in SAP LeanIX ([chapter 1](sap-ai-landscape.md)). Two hubs, two jobs: one serves models, the other watches agents (trainer, Lecture 12).
  - Only on AI Core's **extended** plan, not on standard (see [chapter 5.1](tutorial-genai-hub-python.md)).
- **Two ways to use what runs there:**
  - **SAP AI Launchpad:** the no-code web UI (chat, prompt tools, model library, administration).
  - **SAP Cloud SDK for AI:** the pro-code route, with SDKs for Python, JavaScript and Java ([chapter 5](tutorial-genai-hub-python.md)). Anything you click in AI Launchpad you can also do through the API, CLI or SDK.

| Piece | What it is | In your subaccount it is… | Billed |
|---|---|---|---|
| SAP AI Core | Runtime for AI models (classic ML and LLMs) | A **service instance** (plan *extended* for generative AI) | By consumption |
| Generative AI hub | LLM access inside AI Core | Part of the AI Core extended plan | By tokens used |
| SAP AI Launchpad | No-code UI for AI Core | An **application subscription** | Fixed monthly fee per subaccount |
| SAP Cloud SDK for AI | Code libraries | A package you install | Free; you pay for the calls |

```mermaid
flowchart TB
    subgraph UI["Two ways in"]
        LP["SAP AI Launchpad<br/>(no code)"]
        SDK["SAP Cloud SDK for AI<br/>(Python, JavaScript, Java)"]
    end
    LP -- "workspace = AI API connection" --> AIC
    SDK -- "service key" --> AIC
    subgraph AIC["SAP AI Core (runtime)"]
        RG1["Resource group: default"]
        RG2["Resource group: grounding"]
        GH["Generative AI hub<br/>(extended plan)"]
        ML["Classic ML:<br/>train, deploy, serve"]
    end
    GH --> M["Models from SAP, OpenAI,<br/>Anthropic, Google, Mistral, Cohere…"]
```

- **AI Core is not Joule Studio.** Joule Studio agents pick their models from SAP's own list; your AI Core instance is not connected to them. (SAP may use AI Core behind the scenes, but as a customer you don't link the two.)
- **The idea in one line:** AI Core with the generative AI hub is SAP's **model aggregator**, like OpenRouter outside SAP: one account, many vendors' models, under SAP's enterprise terms.
  - So every feature you see here, variables, assistant examples, filters, is something the underlying model supports. SAP exposes it; it does not add model features of its own (trainer).
- **When you use this instead of Joule (trainer):** standard business scenarios go through Joule's assistants and agents, extended in Joule Studio. Prompts, orchestration and the SDK are for your own AI app or service, say a CAP app with a model as its brain, where you set every rule yourself.

> [!TIP]
> **Subscription or instance?**
> - An **application subscription** is finished software with a UI (AI Launchpad, SAP Analytics Cloud, the BTP cockpit).
> - A **service instance** is a building block you use from your own apps (AI Core). You reach it with a **service key**.

- **What it looks like in the class subaccount** (BTP cockpit → **Services → Instances and Subscriptions**):
  - **Subscriptions:** SAP AI Launchpad, plan *standard*
  - **Instances:** `aicore` on plan *extended*, and an Object Store instance that document grounding uses later ([chapter 7](tutorial-rag-grounding-genai-hub.md))

![BTP cockpit, Instances and Subscriptions: under Subscriptions, SAP AI Launchpad on plan standard with status Subscribed; under Instances, aicore on plan extended (tooltip "extended") and ObjectStore on plan standard with 3 keys, both Usable](images/launchpad-btp-subaccount.png)

## 3.2 Connect AI Launchpad to AI Core: the workspace

- **What you need first:**
  - an AI Core instance on the **extended** plan, and a **service key** for it (downloaded as JSON)
  - an AI Launchpad subscription, and a role collection that includes the AI Launchpad roles (adding a connection needs `connections_editor`)

**Steps (as in class):**

1. **Get SAP AI Launchpad:** add **SAP AI Launchpad** to the **Entitlements** of your subaccount, subscribe to it in the BTP cockpit, and open it from the cockpit.
2. **Get your SAP AI Core keys:** in the BTP cockpit, open the AI Core instance, create a service key and download it. The file is JSON.
3. Click on the **Workspaces** app. Click **Add** to create connection to your SAP AI Core instance. Until you add and select a connection, **Workspaces** is the only app in the menu.

![AI Launchpad before a connection is selected: the menu shows only Workspaces; AI API Connections (1) with one card (its name pixelated) and an Add button](images/launchpad-workspaces-empty.png)

4. Give the connection a name: lowercase letters, digits, hyphens or periods, starting and ending with a letter or digit.
5. **Upload the service key file.** It fills in the AI API URL, auth URL, client ID and secret. (You can type them instead.) The connection type stays on **Secret**; **Certificate** is the other choice.

![The Create AI API Connection dialog: service key ai-core.json uploaded, connection type Secret or Certificate, and AI API URL, XSUAA URL (pixelated), Client ID and Client Secret filled in from the file, with Create and Cancel](images/launchpad-create-connection.png)

6. **Create.** The generative AI hub, ML Operations and administration apps now appear.

> [!WARNING]
> **⚠️ Apps missing from the menu?**
> - Check in the BTP cockpit that your user has the AI Launchpad role collections.
> - Role collections that come with a new release are not assigned to existing users automatically. An administrator has to assign them (SAP AI Launchpad release notes).
> - Roles assigned and still nothing? Clear the browser cache and open AI Launchpad again.

- **A workspace is one connection to one AI Core instance.**
  - One AI Launchpad can connect to several AI Core instances; each becomes its own workspace.
  - It is not per user: everyone uses the same workspace and key.

> [!CAUTION]
> **🔒 The service key is a secret**
> - It holds a client ID and secret for the whole AI Core instance. Keep it out of chats, screenshots and Git, and rotate it if it leaks.
> - Give users AI Launchpad roles; don't hand out the key.

- **Stuck?** Look at SAP's [Troubleshooting Guide for SAP AI Core](https://help.sap.com/docs/AI_CORE/2d6c5984063c40a59eda62f4a9135bee/3da90ba77bcb401496028d8bd6e819dd.html?locale=en-US). If it doesn't help, raise a ticket.

## 3.3 Resource groups: sub-areas inside AI Core

- **After you pick a workspace, pick a resource group.** Until you do, the generative AI hub and ML Operations stay greyed out.

**Steps (as in class):**

1. **Workspaces** → click the connection card. Its details open: the tenant ID and the **Resource Groups** cards.
2. Select `default` from the **Resource Groups** Pane. Again this selection is updated in the header. With another group, such as `grounding`, the top bar shows `aicore-conn (grounding)`. Either way, the menus are now active.

![Workspaces with the connection aicore-conn selected: the tenant ID (pixelated) and two resource groups, default with Document Grounding Not Enabled and grounding with Enabled; in the menu, Generative AI Hub items such as Chat, Prompt Editor and Orchestration are still greyed out](images/launchpad-resource-groups.png)

- With a group selected, every menu group opens. The full left menu:

![SAP AI Launchpad left menu, all groups open. The menu scrolls, so this joins two class screenshots (Lectures 13 and 15).](images/launchpad-left-menu.png)

- **A resource group** isolates deployments and settings inside one AI Core instance. Think of it as a sub-folder with its own models, features and limits.
  - Example from class: group `grounding` has **document grounding** switched on; group `default` doesn't. The tooltip says so when a feature is off.
  - An AI Core tenant can have up to **50** resource groups.
  - Administrators create groups and switch features on per group under **SAP AI Core Administration → Resource Groups**.

![Resource group default selected: the menu items are active, but hovering over Grounding Management shows "Document Grounding is not enabled for this Resource Group"](images/launchpad-grounding-tooltip.png)

- **SAP's advice:** keep all your generative AI work in one resource group. A model deployed in one group isn't available in another without repeating the steps.
- **Typical layouts:**

| Pattern | When |
|---|---|
| One AI Launchpad, one AI Core, groups such as `sandbox` and `finance` | Most companies: separate by group, set tighter limits on the sandbox |
| A separate sandbox AI Launchpad and AI Core | Companies that want training and trial-and-error fully away from production |

- **One AI Launchpad is enough** for a landscape. AI work doesn't need the dev/test/prod chain of an ERP, though many SAP shops keep at least a sandbox anyway.

## 3.4 Who uses AI Launchpad, and with which tools

| Persona | What they do | Tool group in AI Launchpad |
|---|---|---|
| AI Core administrator | Connections, resource groups, quotas, access | **SAP AI Core Administration** |
| Prompt engineer | Tries models, writes and stores prompts | **Generative AI Hub** |
| Business analyst | Uses what others built | (consumer; no own tool group) |
| MLOps engineer | Trains, deploys and monitors classic ML models | **ML Operations** |

- All of them work through the same **workspace**, which is why the connection comes first.
- **Business users run what others build.** A saved orchestration configuration asks only for its input variables, so a business user fills them in and clicks **Run** ([chapter 4.3](tutorial-launchpad-orchestration.md)).
- **How it fits together**, redrawn from the SAP Help overview the trainer showed: every tool group reaches AI Core through a workspace.

```mermaid
flowchart TB
    AD["AI Core administrator"] --> T1["SAP AI Core Administration"]
    PE["Prompt engineer"] --> T2["Generative AI Hub"]
    BA["Business analyst<br/>(consumer)"] -.-> T2
    ME["MLOps engineer"] --> T3["ML Operations"]
    T1 --> WS["Workspaces:<br/>one AI API connection per AI Core instance"]
    T2 --> WS
    T3 --> WS
    WS --> API["SAP AI Core: AI API"]
    API --> RG["Resource groups<br/>(features, deployments, limits)"]
```

## 3.5 The model library: picking a model

- **Where:** Generative AI Hub → **Model Library**. In class it listed **68 models**, or **77** with deprecated ones shown. New models arrive and old ones retire all the time, so check the library, not a slide.

![Model Library in the grounding resource group: Models (68), modes Catalog, Leaderboard and Chart, view settings All and Hide Deprecated, the Model Provider filter (Amazon, Anthropic, Cohere, Google, Mistral AI, NVIDIA, OpenAI, Perplexity, Prior Labs, SAP) and cards for Claude 4.5 Haiku, Claude 4.5 Opus, Claude 4.5 Sonnet and Claude 4.6 Opus](images/launchpad-model-library.png)

- **The page:** filters on the left (**Capabilities**, **Model Provider**, input types), three modes on top (**Catalog** cards, **Leaderboard** scores, **Chart**) and the view settings. Remove **Hide Deprecated** to see retired models too.
- **SAP's own models:**
  - **SAP-ABAP-1:** generates ABAP. ABAP is SAP's closed language, so public LLMs saw little of it in training; SAP trained on its own code.
  - **SAP-RPT-1 family** (relational pretrained transformer): predicts missing values in **tables**, such as forecasts, without training your own model. Several versions and sizes, including 1.5 and 1.6. SAP also bought Prior Labs, maker of the TabPFN tabular models (see [chapter 1](sap-ai-landscape.md)). SAP's public demo is at rptcloud.sap.com.
- **Partner models:** OpenAI, Anthropic and Google, plus **Mistral** (France) and **Cohere** (Canada).
  - The European and Canadian vendors give **sovereign AI** options: models built and governed outside the US, in case regulation or politics cut off a region.
  - The **Model Provider** filter in class listed Amazon, Anthropic, Cohere, Google, Mistral AI, NVIDIA, OpenAI, Perplexity, Prior Labs and SAP.
- **Filter by capability.** As shown in class:

| Capability | What it means | Models in class |
|---|---|---|
| Text generation | Writes text from a prompt | 49 |
| Image recognition | Reads an image you give it (for example an invoice) | 43 |
| Speech-to-text | Transcribes speech | 7 |
| Speech-to-speech | Listens and answers in a synthetic voice | 1 (gpt-realtime) |
| Image generation | Draws an image from text | 3 (Google Gemini image models) |
| Reasoning | Plans and checks internally before answering | (filter) |
| Embedding | Turns text into vectors for search and RAG | (filter) |

![Capabilities filter set to Image Generation: three Google models, Gemini 2.5 Flash Image, Gemini 3 Pro Image and Gemini 3.1 Flash Image](images/launchpad-filter-image-generation.png)

- **Multimodal** models handle more than text: images, audio, sometimes video. Most current LLMs are multimodal.
- **Reasoning models** think in steps before answering (you can watch this in some chat apps). They solve hard multi-step problems better but **use more tokens**, so they cost more.
  - Use them for complex or high-stakes tasks. For a canned reply to a store review, a small non-reasoning model is enough.
- **Embedding models** don't return text: they return vectors. They power RAG and document grounding ([chapter 7](tutorial-rag-grounding-genai-hub.md)).
  - A knowledge graph does not replace them (trainer): embeddings give similarity search over text, a graph gives relationships between objects. Serious RAG uses both.
- **Leaderboard tab:** SAP scores models on its own benchmarks, for example how often a model refuses biased or discriminatory requests. Useful when, say, an HR app must never discriminate. For general rankings, see public sites such as llm-stats.com ([LLM chapter 3.11](../llm/llm-prompt-to-answer.md)).
  - In class the columns included **AIRBench Refusal Rate** and **AIRBench Discrimination/Bias Refusal Rate**. The same Catalog, Leaderboard and Chart views come up when you pick a model in Chat (3.6).

![The Leaderboard view while picking a chat model: filters for capabilities and input types, Models (44), and the columns AIRBench Refusal Rate (0.932 for Claude 4.5 Haiku) and AIRBench Discrimination/Bias Refusal Rate; the orchestration deployment ID is pixelated](images/launchpad-leaderboard.png)

- **Each model card** shows your **rate limits** for that model, with an **Increase Quota** button (see 3.10). Rates, limits and retirement dates per model are in SAP Note 3437766.
  - The card also shows the model's metrics, cost and properties, where SAP has them. **Use in Chat** and **Use in Prompt Editor** open the model there directly (SAP's AIG02 exercise 5).
- **Leaderboard tips:** hover over a column to see what the benchmark measures, and sort a column in descending order to rank the models on it.

## 3.6 Chat: a playground your company approves

- **Generative AI Hub → Chat:** pick a model and talk to it, like ChatGPT, but inside your company's SAP contract.
- **Why companies want this:** public chat apps may keep or train on what you type. Enterprise terms don't. Many companies ban public tools and give staff an approved chat instead.
  - To roll it out, give staff AI Launchpad users and make the approved models available to them.
- **Why "playground":** a chat for trying models is called a playground. Google's is AI Studio and OpenAI has its Playground; in AI Launchpad it's **Chat**.
- **It doesn't know your company.** Ask "how many sick days do I get?" and it can't answer, until you ground it in your documents ([chapter 7.5](tutorial-rag-grounding-genai-hub.md)).

![Chat with Claude 4.5 Haiku: the question "how many sick leaves do I get in a year in my current org" and the answer "I don't have access to any information about your organization, employment contract, or company policies", followed by places to look instead](images/launchpad-chat-no-company-data.png)

- **Switch models** with the model selector to compare answers. Ask a model to identify itself to confirm the switch. As in class:

1. Click the gear next to the model name. **Configure Chat Settings → Model Selection** opens, with the model library's filters and its Catalog, Leaderboard and Chart views.
2. Pick another model, for example a Google model instead of Claude 4.5 Haiku, and apply it.
3. The chat marks the switch: "Model updated from Claude 4.5 Haiku to Gemini 2.5 Flash Lite". Ask "tell me about your capabilities and identify yourself".

![Chat after the switch: the line "Model updated from Claude 4.5 Haiku to Gemini 2.5 Flash Lite", the question "tell me about your capabilities and identify yourself" and the answer "I am a large language model, trained by Google."](images/launchpad-chat-switch-model.png)

- A **Message Size** counter under the box shows how much the chat sends, against a limit of 5 MB.
- **Use Chat to tune agent instructions (trainer):** pick the same model your Joule Studio agent uses and iterate the wording here. It answers in seconds, where a Joule Studio test deploys the whole project. Prompt Management itself is not linked to agents; only document grounding is.

## 3.7 Prompt editor: system, user and assistant

**Steps (as in class):**

1. **Generative AI Hub → Prompt Editor.** A new prompt is called *Untitled_Prompt*.
2. **Model Configuration:** pick the model (class: Claude 4.5 Haiku); **Parameters** holds the model settings. A note warns that the model may also have its own content filters.
3. **Message Blocks:** add blocks with **+** and set each one to **User**, **Assistant** or **System**.
4. **Run.** The answer appears under **Response** on the right.

- **Three kinds of message:**

| Part | Who writes it | Use it for |
|---|---|---|
| **System** | The app builder | Role, tone, format, scope, what to refuse. Weighs more than the user's words and lasts the whole conversation |
| **User** | The end user | The actual question |
| **Assistant** | You, as an example | A sample answer: one example is **one-shot**, several are **few-shot** ([LLM chapter 5.2](../llm/prompt-engineering.md)) |

- **Three layers of instruction (trainer):** the vendor's own rules baked into the model, which jailbreakers try to break; then your system prompt; then the user. Each outranks the one below, so a user cannot talk the bot out of its system prompt ([LLM chapter 5.4](../llm/prompt-engineering.md)).
- **Scope is a guardrail.** In class, "You are a tour guide" still answered a tax question. Adding "answer only tourism and travel questions; for anything else, say it's outside your scope" made it refuse.
  - **Counter-example:** the Joule on api.sap.com happily listed tourist spots in India. That is a chatbot without enough guardrails.
  - **A guardrail covers what authorization can't (trainer):** a leave bot may hold update rights on your own leave balance and must still only debit it, never credit it. That rule lives in the system prompt; who may see whose data stays with Cloud Identity Services and the backend roles.

![Prompt Editor message blocks: a System block "you are a tour guide and you answer questions about tourism and travel and for any other non-related topics you respond that you…" and a User block "tell me about indian taxation"; the Response panel still shows the tax answer from before the scope rule](images/launchpad-prompt-system-user.png)

![After the scope rule: Claude 4.5 Haiku answers "I appreciate your question, but I'm a tour guide, and Indian taxation is outside my scope" and lists the travel topics it can help with](images/launchpad-prompt-scope-refusal.png)

- **One-shot example from class:** a User block "Tell me about Paris" and an Assistant block with five short bullets about Paris, with no instructions. Asked "Tell me about India", the model answered in the same five-bullet style.
- **Variables** let users change the parts that should change without touching the prompt.
  - Replace "5 days" and "Delhi" with two input variables, `days` and `dest` (added with the editor's variable button; SAP's orchestration templates write such placeholders as `{{?name}}`). Give default values, and anyone can run the same tuned prompt for "3 days, Goa".
  - Variables work in system, user and assistant parts.
  - Example from class: a system prompt "You are an `{{?expertise}}` expert" lets each user pick accounts receivable, accounts payable or material master.
  - **How:** delete the value in the text, click the variable button at that spot, and rename *input variable 1* to `days`. **Variable Definitions** then lists each variable with a current value and a default; a run without a value uses the default.

![Variable Definitions (2) for the template tour, version 1.0.2: days with default value 5 and dest with default value goa, the hint that placeholders are written {{?template-variable_name1}}, and the Tool Calling section below](images/launchpad-prompt-variables.png)

- The editor also has a **Tool Calling** section for functions the model may call (only functions are supported). The class didn't use it.
- **Tips from SAP's AIG02 exercises:**
  - **Examples as variables:** put each few-shot example in its own variable (`example_1`, `example_2`, …) with the example as its default value. The template stays short, and you swap an example by changing a value.
  - **Keep a good answer:** paste a response you like into a new Assistant block and save a new version. Delete that block again before you generate fresh answers.
  - **Pasted text shows only partly?** Special characters can cause it. Click in the box, press space, then backspace.

**The same idea in code** (Python, standard library; it shows how a template fills its variables before the call):

```python
import string

template = [
    {"role": "system", "content": "You are a tour guide. Answer only travel questions; "
                                  "for anything else say it is outside your scope. Use short bullets."},
    {"role": "user", "content": "Plan a ${days}-day itinerary for ${destination}."},
]

def fill(messages, **values):
    """Return a copy of the messages with ${name} variables replaced."""
    return [{"role": m["role"], "content": string.Template(m["content"]).substitute(values)}
            for m in messages]

for days, place in [(5, "Delhi"), (3, "Goa")]:
    print(fill(template, days=days, destination=place)[1]["content"])
```

- **Output:** `Plan a 5-day itinerary for Delhi.` then `Plan a 3-day itinerary for Goa.` The system part never changes, which is the point of a template.

## 3.8 Prompt management: save, reuse, version

- **Save** a prompt from the editor as a template: choose a **scenario** (collection), a **name** and a **version**. Then find it under **Prompt Management**, open it, and **Open in Prompt Editor** to try it.

**Steps (as in class):**

1. In the prompt editor, click **Save**. The dialog says responses are not saved in templates: only the prompt is.
2. Choose the **Access Level**, **Resource Group** or **Tenant**. The class kept Resource Group.
3. Pick a **Scenario Name** (class: `foundation-models`), type a **Template Name** and a **Version** such as `1.0.0`, and save.

![The Save Template dialog: "Responses are not saved in templates", Access Level Resource Group (selected) or Tenant, Scenario Name foundation-models, Template Name Untitled_Prompt and Version 1.0.0, with Save and Cancel](images/launchpad-save-template.png)

4. **Generative AI Hub → Prompt Management:** search for the template and open it. The page shows its version, scenario, access level, revisions and messages.
5. **Open In Prompt Editor** to try or change it. **Optimize Prompt** starts 3.9.

![Prompt Management, Template Details for tour: version 1.0.0, scenario foundation-models, Managed By imperative, access level Resource Group, one revision, the template ID (pixelated) and the system message "you are a tour guidance system … refuse saying it is outside your scope", with Open In Prompt Editor and Optimize Prompt](images/launchpad-prompt-management.png)

- **Managed By: imperative** means the template was saved here, through the API. The other way is **declarative**: each template is a YAML file in a Git repository that AI Core syncs. SAP recommends that for runtime apps and CI/CD pipelines; such templates can't be changed through the API, so you track changes in Git ([SAP Help](https://help.sap.com/docs/sap-ai-core/generative-ai/create-prompt-template-declarative)).

> [!NOTE]
> **Course view vs SAP Help: do you still need declarative templates?**
> - **Course (Lecture 15):** the Git route came first, because early AI Launchpad had no versions. Prompt Management versions templates now, so imperative is enough.
> - **SAP Help:** still documents the Git route, and recommends it for runtime apps and CI/CD pipelines.

- **If Save fails** with "An error occurred while calling the AI API", try again; in class a later attempt worked. If it keeps failing, the message says to raise a ticket on component **CA-ML-AIC**.

![Error dialog over the prompt editor: "An error occurred while calling the AI API. Try again. If the issue persists, please raise a ticket on component CA-ML-AIC", with Error Details, Copy Details and Close](images/launchpad-save-error.png)

- **Experts write, everyone reuses.** Not everyone writes good prompts. Store the good ones for common tasks: answering complaint mails, triaging tickets, drafting replies.
- **Version, never overwrite.** When you improve a working prompt, save it as a new version:

| Version part | Bump it when | Example |
|---|---|---|
| Major (`2.0.0`) | The prompt changes shape, for example you add variables | 1.0.0 → 2.0.0 |
| Minor (`1.1.0`) | A meaningful improvement | 1.0.0 → 1.1.0 |
| Patch (`1.0.1`) | A small fix | 1.0.0 → 1.0.1 |

- Old and new versions sit side by side, so apps using 1.0.0 keep working while you test 1.1.0.
- **In class** the `tour` template ended with three versions: 1.0.0 (the scope rule), 1.0.2 (the wider-scope change) and 2.0.0 (variables added, so a major change).

![Saving the tour template again: Template Name tour and Version 2.0.0, with Access Level Resource Group and Scenario Name foundation-models](images/launchpad-save-major-version.png)

- **SAP's AIG02 exercises bump the major version for each real change:** 1.0.0 roles and JSON output → 2.0.0 hardening rules → 3.0.0 tagged structure → 4.0.0 few-shot examples → 4.1.0 a saved sample answer → 5.0.0 examples moved into variables with defaults.
- **Reopen a given version:** **Prompt Management → Templates → All**, search, pick the version and then its latest timestamp, and **Open in Prompt Editor**. Read the template before you use it.
  - Fill a variable's **Current Value** to run it on new input; empty variables use their defaults.
- **Names and scenarios:** name a template without spaces or special characters, such as `message-analyzer`; in a shared practice tenant, add your user ID. Everyone working in the template's scenario can use it; the AIG02 exercises save in the `orchestration` scenario.
- **Why a registry:** versions let you roll back and compare two prompts side by side (A/B testing), and several apps can reuse one governed prompt.

- ⚠️ **Prompt storage is switched off in some data centres.** If you can't save a prompt there, SAP says to save a prompt template instead.

> [!WARNING]
> **⚠️ Pitfall: fixing one complaint breaks ten other answers**
> - In class, widening the tour guide to answer crime-rate questions still didn't work after one edit.
> - Test the new version on many old questions before switching apps to it. That's why versions exist.

## 3.9 Prompt optimisation

- **What it does:** takes a template from the prompt registry and rewrites it to score better on a metric, for example when you move it to a different model.
- **What you must give it:**
  - the template (baseline) and one or more target models
  - a **dataset**: a JSON file in your object store with example variable values and the **desired answer** for each, registered as an artifact (scenario `genai-optimizations`)
  - **at least 25 and at most 200 examples**
- **Good to know:** a run takes from minutes to hours; Mistral and DeepSeek models aren't supported; variable mapping (since Aug 2026) handles datasets whose column names differ from the prompt's variables.
- **Where (as in class):** **Prompt Management** → open the template → **Optimize Prompt**, or **Generative AI Hub → Optimizations**. A four-step wizard opens: **Select Test Input**, **Select Metric**, **Additional Configurations**, **Review**.
  - Step 1 asks for the baseline prompt (class: `tour`), optionally the origin model it was tuned on, up to **4** target models, and the dataset.

![Create a new Optimization Job, step 1 Select Test Input: Baseline Prompt tour, an empty Origin Model, and Target Models where up to 4 can be selected; the wizard steps Select Test Input, Select Metric, Additional Configurations and Review run across the top](images/launchpad-optimization-job.png)

- **The class example:** `tour` was tuned on Claude 4.5 Haiku, and the company now wants an OpenAI model. Each dataset row needs values for `days` and `dest` and the answer Haiku gave, so the job can tune the prompt until the new model answers the same way.
- **The trainer's view:** building 25+ expected answers is tedious, so this is rarely used. His shortcut: give a chat model the old prompt, one example of the answer you want, and the new model's answer, and ask it to adapt the prompt.

## 3.10 Administration: rate limits so one team can't starve another

- **Why:** each model has a vendor rate limit (requests per minute or hour). One enthusiastic user can use it up and block the whole company.
- **Set limits per resource group and model:**

1. **Generative AI Hub → Administration → Quota Management → Create** (or **Increase Quota** on the model card).
2. Choose the **scope** (for example a resource group), the **model**, the **limit** and a **reason**. The form shows the model's current limit. The class asked for 50 requests per minute for Claude 4.5 Haiku in the `grounding` group.

![Create Rate Limit Request: resource group grounding, model Claude 4.5 Haiku, Current Rate Limit "-", Set Rate Limit 50 and an empty Request Reason box (required, up to 1000 characters), with Submit and Cancel](images/launchpad-rate-limit-request.png)

3. **Submit.** The request is listed under **Rate Limit Request** as **PENDING_APPROVAL**. An administrator approves or rejects it; once approved, the limit is enforced for that group. Anyone who needs more asks again.

![Administration with the tabs Quota Management, User Data and Disclaimer Message: one rate limit request for Claude 4.5 Haiku, requested 50, reason "Limiting the request to 50 is a good threshold", status PENDING_APPROVAL, resource group grounding](images/launchpad-rate-limit-pending.png)

- **Pattern:** a low limit for `sandbox`, the full limit for `finance`. You then need only one AI Core instance.
- There are also quota-management API endpoints for doing this in code.
- **No load balancing to set up:** the models are vendor APIs; rate limits are what you manage.

## 3.11 Orchestration: the next step

- So far there's a model and a prompt. **Orchestration** builds a pipeline around them: input filtering, data masking, grounding, the templated prompt, tool calling, output filtering.
- **Why a prompt alone isn't enough:** a prompt can say "don't repeat personal data", but by then the data has already reached the model. An input filter or masking step removes it **before** the call.
- The modules and the no-code setup are in [chapter 7.6](tutorial-rag-grounding-genai-hub.md); [chapter 4](tutorial-launchpad-orchestration.md) builds one in AI Launchpad, with screenshots from the class.
- **SAP fixes the order:** grounding, templating, input translation, data masking, input filtering, the model call, output filtering, output translation. You switch modules on and set them up; you can't reorder them.
- **What the course recommends:** keep filtering and masking on; a response format and translation are often optional with current models ([chapter 4.2](tutorial-launchpad-orchestration.md)).

## 3.12 What it costs and who pays

| Item | How it's billed |
|---|---|
| AI Core instance | Nothing just for existing; you pay for use |
| Generative AI hub | Per token in and out, converted to SAP's billing units; rates per model in SAP Note 3437766 |
| Classic ML in AI Core | By the compute (CPU, GPU, memory) your workloads use |
| AI Launchpad (standard plan) | A fixed monthly price per subaccount, however much you use it. The free plan ended on 22 May 2026; a 30-day trial is available |

- **Practising on a free trial:** AI Core's trial may not include the generative AI hub (extended plan), so you may not be able to repeat every step here.
- **How the two meters differ (trainer, Lecture 19):** generative AI is metered in tokens, converted to capacity units; SAP's rate table quotes blocks of **1,000 tokens**, so its figures look tiny next to providers' per-million prices. **Custom AI** (classic ML, and open-weight models served with Ollama, [chapter 17](tutorial-ai-core-custom-llm.md)) is metered by **resource plan**: node hours of compute, gigabyte hours of storage and a tenant baseline. A deployed model costs while it idles, which no token meter does, so the trainer advises against serving open-weight models on AI Core without a cost comparison.
  - SAP's rates sit above the providers' list prices; the exact figures are in the KBA linked from the metering page. Customers pay for the compliance wrapper (GDPR, SOC, HIPAA, a chosen region) rather than build it themselves (trainer).
- **Orchestration** has its own pricing note, SAP Note 3505347, named in SAP's AIG02 exercises next to SAP Note 3437766 (not opened here). Weigh a stronger model's cost against what its better answers are worth.

> [!IMPORTANT]
> **🏭 In production**
> - **One AI Launchpad, few AI Core instances, many resource groups.** Each extra instance adds keys and connections to manage, not capability.
> - **Quota before launch:** set rate limits per resource group before you open the chat to everyone, not after the first outage.
> - **Store prompts, don't paste them:** apps should read a named, versioned template, so a prompt fix doesn't need a redeploy.
> - **Choose models by task and price:** non-reasoning for high volume, reasoning for the few hard cases.
>
> *Added by Claude*

## 3.13 Added by Claude, not from the sources

- **Check model retirement dates before you build.** SAP Note 3437766 lists them per model. Pin a model and plan the move before it retires, the same way you plan an SAP upgrade.
- **Treat the service key like a password with a blast radius.** Anyone with it can call any model in the instance and run up the bill. Use separate instances or keys only where you need separate billing or ownership, and rotate keys when people leave.
- **Name resource groups by purpose** (`sandbox`, `finance-prod`) rather than by person. Limits, grounding and deployments then follow the business, not an individual.

## 3.14 Interview corner

**What interviewers listen for:** that you can separate runtime, UI and SDK; that you know workspaces and resource groups; and that you treat prompts and quotas as things to govern.

🟢 **Basic**

<details class="qa"><summary>1. What's the difference between SAP AI Core, the generative AI hub and SAP AI Launchpad?</summary>

- AI Core is the runtime where models run, for classic ML and LLMs
- The generative AI hub is the part of AI Core (extended plan) that gives access to SAP and partner LLMs
- AI Launchpad is the no-code UI on top; the SAP Cloud SDK for AI is the pro-code route
- *Stronger answer:* add the BTP types: AI Core is a service instance reached with a service key; AI Launchpad is a subscription with a monthly fee

</details>

<details class="qa"><summary>2. What is a workspace in AI Launchpad?</summary>

- A connection from AI Launchpad to one AI Core instance, created by uploading that instance's service key
- Several AI Core instances means several workspaces
- *Stronger answer:* say it is shared, not per user, and that adding one needs the `connections_editor` role

</details>

🟡 **Intermediate**

<details class="qa"><summary>3. Why are the generative AI hub menus greyed out after you connect?</summary>

- No resource group is selected yet; the hub and ML Operations need one
- Features like document grounding are switched on per resource group
- *Stronger answer:* mention SAP's advice to keep all generative AI work in one group, and the limit of 50 groups per tenant

</details>

<details class="qa"><summary>4. When would you choose a reasoning model, and when not?</summary>

- Reasoning models plan internally and handle hard multi-step tasks better
- They use more tokens, so they cost more and answer more slowly
- Use a small non-reasoning model for high-volume, simple replies
- *Stronger answer:* route by task: cheap model first, escalate the hard cases

</details>

<details class="qa"><summary>5. Why version prompts instead of editing them?</summary>

- Apps depend on a prompt that works; an edit that fixes one case can break others
- Save the change as a new version (major, minor or patch), test it, then switch apps over
- *Stronger answer:* add variables so users change inputs without touching the tuned prompt

</details>

🔴 **Senior**

<details class="qa"><summary>6. One team's experiments keep hitting the model's rate limit and block finance. What do you do?</summary>

- Put the teams in separate resource groups
- Set a low quota for the sandbox group and the full quota for finance (Administration → Quota Management, with approval)
- *Stronger answer:* add monitoring on usage per group and agree the quota policy with the budget owner, so limits follow business priority

</details>

<details class="qa"><summary>7. A customer asks why they should pay SAP per token when OpenAI's API is cheaper. Your answer?</summary>

- One contract and account for many vendors' models, including sovereign options
- Enterprise data terms, SAP's guardrails and orchestration (masking, filtering, grounding) and BTP identity
- *Stronger answer:* compare the full cost: security reviews, contracts per vendor and building the guardrails yourself

</details>

> [!TIP]
> **🧩 Design question:** Your company wants an internal HR policy chat for 20,000 staff, a sandbox for 50 AI enthusiasts, and a finance assistant that must never be blocked. Sketch the AI Launchpad, AI Core and resource group setup, the prompts you'd store, and the quotas you'd set.

## Cheat sheet

```text
AI Core            = runtime (service instance, key)    → classic ML + generative AI hub (extended plan)
AI Launchpad       = no-code UI (subscription, monthly) → Workspaces · Generative AI Hub · ML Operations · Administration
Workspace          = connection to ONE AI Core instance (upload service key)
Resource group     = sub-area inside AI Core: deployments, features (grounding), quotas; select one first
Model library      = filter: text · image in/out · speech · reasoning · embedding; SAP Note 3437766
Prompt editor      = system (rules, scope) + user (question) + assistant (examples) + {{?variables}}
Prompt management  = save with access level + scenario/name/version; never overwrite; semver
Optimisation       = template + target model + 25–200 examples (JSON artifact)
Quota Management   = rate limit per scope + model, approved, enforced
```

## Recap

- AI Core runs models; the generative AI hub adds LLMs (extended plan); AI Launchpad and the SDK are the two ways in.
- A workspace connects AI Launchpad to one AI Core instance; a resource group decides which features, deployments and limits apply.
- Pick models by capability and cost; reasoning models cost more.
- Store prompts as versioned templates with variables; use the system part for scope and guardrails.
- Rate limits per resource group stop one team from starving another; AI Launchpad costs a fixed monthly fee, AI Core costs what you use.

## 🧪 Try it hands-on

**Redo the class demo** (Lecture 13; you need AI Launchpad with the generative AI hub):

1. Connect a workspace with your AI Core service key, then pick a resource group (3.2, 3.3).
2. In the model library, filter by capability and by provider, then open the Leaderboard (3.5).
3. In Chat, ask a company question it can't answer, then switch to another vendor's model and ask it to identify itself (3.6).
4. In the prompt editor, build the tour guide: a system scope rule, a user question it must refuse, then the variables `days` and `dest` with defaults (3.7).
5. Save it as 1.0.0, change it and save a new version, then save 2.0.0 after adding variables. Open it from Prompt Management (3.8).
6. Click **Optimize Prompt** and note what the wizard asks for (3.9).
7. Request a 50-per-minute limit for one model in your group and see it wait for approval (3.10).

*Added by Claude: SAP's own tutorials in this book that let you try what this chapter teaches.*

- **Get an environment:** [Setup SAP AI Core Basic Trial](tutorial-teched2026-aicore-basic-trial.md), or on your own account [Use Boosters for SAP AI Core and SAP AI Launchpad](tutorial-ai-core-launchpad-provisioning.md)
- **Connect and switch on the hub (3.2, 3.3):** the steps in 3.2 and 3.3, then [Set up Generative AI Hub in SAP AI Core](tutorial-ai-core-genaihub-provisioning.md) or [in SAP AI Launchpad](tutorial-ai-launchpad-provisioning.md)
- **Model library, chat and prompt editor (3.5 to 3.7):** [Prompt LLMs in the generative AI hub in SAP AI Core & Launchpad](tutorial-ai-core-generative-ai.md)
- **Prompt management (3.8):** [Leveraging Prompt Registry for Seamless Orchestration](tutorial-ai-core-genaihub-prompt-registry.md)
- **Prompt optimisation (3.9):** [Prompt optimization](tutorial-ai-core-genaihub-prompt-optimization.md)
- **Orchestration, the next step (3.11):** [Orchestration (V2): consume models, enhance responses and add grounding](tutorial-ai-core-orchestration-consumption-v2.md)

## Practice

1. **Map your landscape:** draw one AI Launchpad, one AI Core and three resource groups (`sandbox`, `hr`, `finance`). Write which features and quotas each gets.
2. **Build a template:** in the prompt editor (or with the code in 3.7), write a system part that limits scope, one assistant example, and two variables. Save it as 1.0.0.
3. **Version it:** change the scope rule, save it as 1.1.0, and test both versions on the same five questions.
4. **Choose models:** for (a) store-review replies, (b) contract clause analysis and (c) invoice image reading, filter the model library and justify your pick by capability and cost.
5. **Wrap a template in orchestration:** take the template from task 2, add input filtering and data masking in an orchestration configuration, and run one request that gets blocked and one that gets masked ([chapter 4](tutorial-launchpad-orchestration.md)).

## How this chapter was checked

- **Lecture 19 recording (BT204, 12 Dec 2026):** captions 2:48 to 3:04 read in full: the two meters and the open-weight cost warning (3.12). No frames. Checked on 14 Dec 2026: SAP Help *Metering and Pricing for Generative AI* (tokens to capacity units, rates per 1,000 tokens) and *Metering and Pricing for Custom AI* (node hour, gigabyte hour, tenant hour).
- **Course:** Lecture 13 recording read in full from its captions (3 h 22 min), including the Q&A. The trainer's live demos of AI Launchpad are described in my words; model counts are as shown in class.
- **Screenshots and click steps (29 Nov 2026), at your request:** 21 frames from the Lecture 13 recording at 1080p, cropped to the app screen, give 20 pictures. The trainer's avatar, connection names, the XSUAA URL and the tenant, deployment and template IDs are pixelated; the BTP picture joins two frames and leaves out the account names.
  - Frames: 25:27 and 25:40 (3.1); 52:13 and 52:39 (3.2); 57:27 and 59:54 (3.3); 1:00:55, 1:17:07 and 1:51:32 (3.5); 1:49:08 and 1:53:45 (3.6); 2:06:40, 2:07:06 and 2:27:10 (3.7); 2:11:45, 2:16:30, 2:17:12 and 2:29:06 (3.8); 2:31:40 (3.9); 2:39:45 and 2:40:14 (3.10)
  - The 3.4 diagram redraws SAP Help's overview of AI Launchpad and AI Core that the trainer showed at about 55:00. SAP's version also gives the business analyst a **Functions Explorer** app; the class tenant's menu had none, and the trainer called the business analyst a consumer.
- **SAP Help read on 29 Nov 2026:** *Create a Prompt Template (Declarative)*, for Managed By imperative vs declarative (3.8).
- **SAP's AIG02 exercise book (29 Nov 2026):** read in full (master row BT085); its tips in 3.5, 3.7, 3.8 and 3.12 are in my own words.
- **Web-checked on 22 Nov 2026 against SAP Help:**
  - adding a connection (name rules, service key, `connections_editor`)
  - resource groups (selection required, one group for generative AI, maximum 50)
  - rate limits (model card, Quota Management)
  - prompt optimisation (25–200 samples, JSON artifact, unsupported models, variable mapping)
  - prompt storage limits
  - AI Launchpad service plans (fixed monthly fee per subaccount, free plan ended 22 May 2026, 30-day trial)
- ✅ *Verified: the Python template snippet in 3.7 was run (details below).*
  - Ran on 22 Nov 2026 with Python 3.12, standard library only. It printed the two filled user messages shown under the code.
- **Not run:** no AI Launchpad or AI Core tenant in this workspace; the UI steps follow the class demo and SAP Help.
- **Lecture 14 recording (28 Nov 2026):** added the business-user bullet in 3.4 and the module order and advice in 3.11. The full walkthrough is chapter 4.
- **Lecture 15 recording (29 Nov 2026, BT192):** the course's view on declarative templates, shown next to SAP Help's in 3.8.
- **10 Dec 2026, at your request:** SAP's tutorial *Set Up Tools to Connect With and Operate SAP AI Core* (formerly chapter 8) was merged in and its chapter removed. Taken from it: getting AI Launchpad (3.2 step 1), its wording for steps 2 and 3 and for selecting `default` (3.3), the warning on missing apps, the troubleshooting line and the full left-menu screenshot. Left out at your choice: its example key, the Scenarios check (chapter 10), the Free Tier note, and connecting from Python or Postman.
- **Review (8 Dec 2026), at your request:** the Lecture 13 captions re-read in full against this chapter. Added the trainer's answers: SAP exposes model features rather than adding them, and when to use this instead of Joule (3.1); embeddings next to a knowledge graph (3.5); Chat as the faster place to tune agent instructions (3.6); the three layers of instruction and the leave-bot guardrail (3.7). The 20 frames are already 1,300 wide except the BTP picture, a deliberate composite crop; none recaptured.

## Sources and further reading

- Mentors Pool course, Lecture 13 recording (AI Core, generative AI hub, AI Launchpad), master row BT185
- Mentors Pool course, Lecture 14 recording (orchestration in AI Launchpad), master row BT186
- Mentors Pool course, Lecture 15 recording (Joule Studio deployment, AI Core from code), master row BT192
- SAP Help, Add Connection to SAP AI Core: https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/add-connection-to-sap-ai-core
- SAP Developer Center tutorial, Set Up Tools to Connect With and Operate SAP AI Core (CC BY 4.0; master row AC001): https://developers.sap.com/tutorials/ai-core-setup
- SAP Help, Troubleshooting Guide for SAP AI Core: https://help.sap.com/docs/AI_CORE/2d6c5984063c40a59eda62f4a9135bee/3da90ba77bcb401496028d8bd6e819dd.html?locale=en-US
- SAP Help, Set Resource Group: https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad-user-guide/set-resource-group
- SAP Help, Model Library: https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/model-library
- SAP Help, What's New for SAP AI Launchpad (prompt optimisation, prompt storage, service plans): https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/whats-new-for-sap-ai-launchpad
- SAP Help, SAP AI Core Service Plans: https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/service-plans
- SAP Help, Metering and Pricing for Generative AI: https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/metering-and-pricing-for-generative-ai
- SAP Help, Metering and Pricing for SAP AI Core (generative AI and custom AI): https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/metering-and-pricing-for-sap-ai-core
- Mentors Pool course, Lecture 19 recording (BT204): the two meters
- SAP Note 3437766 (models, token rates, rate limits, retirement dates)
- SAP Help, Create a Prompt Template (Declarative): https://help.sap.com/docs/sap-ai-core/generative-ai/create-prompt-template-declarative
- SAP Learning, AIG02 *Solving Your Business Problems Using Prompts and LLMs in SAP Generative AI Hub*, exercises and solutions (course version 11), from the course Drive (BT085). Summarised in my own words; nothing reproduced.
- SAP Community, *SAP AI Core Architecture and objects for beginners* (Aug 2022; from the course Drive's link list, BT060). Pre-dates the generative AI hub, but still the clearest walk through scenarios, executables, artifacts and configurations (3.3, chapter 5.3): https://community.sap.com/t5/technology-blog-posts-by-sap/sap-ai-core-architecture-and-objects-for-beginners/ba-p/13543949

Previous: [Responsible AI: SAP's ethics policy, the EU AI Act and the AI Terms](responsible-ai-ethics-governance.md) · Next: [Hands-on: Build an orchestration pipeline in SAP AI Launchpad](tutorial-launchpad-orchestration.md)
