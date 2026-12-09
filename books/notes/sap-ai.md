# SAP AI

*Everything you highlighted in the SAP AI book, joined up by topic: the vision, setup, deploying and prompting models, orchestration, Python, grounding and translation.*

> [!NOTE]
> **📍 At a glance**
> - **What this is:** all 175 of your highlights in the SAP AI book (as of 9 Dec 2026), sorted by topic instead of by chapter.
> - **What was added:** where you highlighted only a heading, the few lines or the code under it. Every part names the SAP AI section it came from.
> - **Level:** 🟢 revision · **Time:** about 45 minutes · **Builds on:** the [SAP AI](../sap-ai/README.md) book

**After this chapter you can**
- Say what SAP means by the Autonomous Enterprise, and where to check what is really released.
- Set up SAP AI Core and SAP AI Launchpad, deploy a model, and prompt it.
- Build an orchestration with each module, save it, and run it from Python.
- Call models, ground them on your documents, and translate text and files from Python.

---

## 1. SAP's AI vision, and what you can use today

*From [SAP AI 1.1 and 1.1a](../sap-ai/sap-ai-landscape.md).*

**The vision**
- **Autonomous Enterprise:** people set the direction, AI carries out the work (SAP Sapphire, May 2026).
- **How SAP organises it:**
  - Five autonomous domains: Finance, Spend, Supply Chain, Human Capital Management and Customer Experience.
  - Each domain holds assistants, for example an Accounts Payable or Billing assistant.
  - Each assistant holds several agents, and each agent several skills.
- **Why domains, not products:** one area like HR spans several SAP products (the HCM module in S/4HANA, SuccessFactors, Fieldglass).
  - A domain assistant hides which product does the work. An HR person states the goal, say "hire 30 contract staff for the peak season". Joule finds the right agents in whatever products the company runs.

**What is available today, and what is coming**

| Where to look | Tells you | Note |
|---|---|---|
| **SAP Discovery Center** (*Business AI → Joule Assistants / Joule Agents*) | What is released, per autonomous domain, with the agents inside each assistant and the products it needs | On 20 Nov 2026 it listed 44 Joule Assistants and 327 Joule Agents |
| **SAP Road Map Explorer** | What is planned, by product and quarter | Needs an SAP sign-in |
| Social media, keynotes and demos | Direction and ideas | Often early, sometimes dropped; never a commitment |

- Besides assistants and agents, the Discovery Center lists AI features per product, with a commercial type: **Base** (in the product licence) or **Premium** (AI units per request).
- Each card also shows which product a feature needs, often SAP Cloud ERP or its Private edition. Check this before promising a feature.

---

## 2. Getting set up: SAP AI Core, keys and SAP AI Launchpad

### 2.1 What you are setting up

*From [SAP AI 5.1](../sap-ai/tutorial-genai-hub-python.md).*

- SAP AI Core runs AI workloads on BTP. Its **generative AI hub** gives you hosted LLMs through **deployments**: one running instance per model, each with an ID.
- A **resource group** separates deployments within one AI Core tenant. The course uses `default`.
- **Plan:** the generative AI hub is available only on AI Core's **extended** plan.
  - You can upgrade from standard to extended, but not back. A 30-day basic trial lets you try the hub first.
- **SAP AI Launchpad** is the web UI for AI Core; the SDK is the code route ([SAP AI 7.1](../sap-ai/tutorial-rag-grounding-genai-hub.md)).
- SAP expects citizen developers on the low-code tools and pro-code developers on the SDK.

### 2.2 Provision SAP AI Core

*From [SAP AI 9.1 and 9.2](../sap-ai/tutorial-ai-core-launchpad-provisioning.md).*

1. In the BTP cockpit, open your global account.
2. Check the entitlements for your account by clicking **Entitlements** and searching for SAP AI Core.
3. Click **Configure Entitlements > Add Service Plans**. Select SAP AI Core and a plan, then save.
4. Choose **Boosters** from the navigation pane. Find and choose the booster for SAP AI Core from the selection, then click **Start**.

![Locate the SAP AI Core booster](../sap-ai/images/ai-core-launchpad-provisioning/img/boostercore.png)

5. Choose the scenario **Select Subaccount** and click **Next**.
6. Pick the plan and the subaccount, **Next**, review, **Finish**.

> [!WARNING]
> **⚠️ Pick the extended plan for generative AI**
> - SAP's provisioning tutorial (9.1, 9.2) selects the `standard` plan.
> - The generative AI hub needs `extended` (2.1 above), so choose it there if you want LLMs.

### 2.3 Get your SAP AI Core keys

*From [SAP AI 8](../sap-ai/tutorial-ai-core-setup.md) and [5.2](../sap-ai/tutorial-genai-hub-python.md).*

- Get your SAP AI Core keys first, then connect with SAP AI Launchpad (2.4).
- **Step 1: Get a service key**
  - BTP cockpit → your subaccount → *Instances and Subscriptions*.
  - Open the SAP AI Core instance → *Service Keys* → create one (name, **Create**, then **Download**) or copy an existing one.
- Save it as `key.json`. It has this shape (placeholders shown):

```json
{
  "clientid": "sb-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx!b12345|aicore!b540",
  "clientsecret": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "url": "https://your-subdomain.authentication.eu10.hana.ondemand.com",
  "serviceurls": { "AI_API_URL": "https://api.ai.prod.eu-central-1.aws.ml.hana.ondemand.com" }
}
```

> [!CAUTION]
> **🔒 The key is a password**
> - `clientsecret` lets anyone call models on your company's bill. Never commit `key.json`.
> - Leaked? Delete the service key in the cockpit and create a new one.

- The same values feed SAP AI Launchpad's connection (2.4) and the Python SDK's settings (6.2).

### 2.4 Get SAP AI Launchpad and connect it to AI Core

*From [SAP AI 8.2.1 to 8.2.3](../sap-ai/tutorial-ai-core-setup.md).*

- **Get SAP AI Launchpad:** subscribe to it in the BTP cockpit, add **SAP AI Launchpad** to the **Entitlements** of your subaccount, and open it from the cockpit.
- **Connect:** click on the **Workspaces** app. Click **Add** to create connection to your SAP AI Core instance.
  - Give the connection a name and fill in the rest from your service key (2.3).
- **Use it:** click the connection; its name shows in the header. Select `default` from the **Resource Groups** Pane. Again this selection is updated in the header.
  - With no resource group selected, the menus stay greyed out ([SAP AI 4.1](../sap-ai/tutorial-launchpad-orchestration.md)).

![SAP AI Launchpad left menu, all groups open. The menu scrolls, so this joins two class screenshots (Lectures 13 and 15).](../sap-ai/images/launchpad-left-menu.png)

### 2.5 The orchestration deployment is already there

*From [SAP AI 10.4](../sap-ai/tutorial-ai-core-genaihub-provisioning.md) and [12.1.2](../sap-ai/tutorial-ai-core-orchestration-consumption-v2.md).*

- As part of the SAP AI Core onboarding process, an orchestration deployment is automatically created in the default resource group.
- This means you can start using orchestration in the Generative AI Hub right away—no need to create a separate deployment.
- That one deployment serves every model on its allow list, so orchestration needs no model deployment of its own (5.3).
- **Only if it is missing:** create a configuration with Name, Scenario and Executable `orchestration` and Version `0.0.1`, then **Create Deployment**, and wait until it shows *Running*.

![SAP's Create Configuration screen for the orchestration deployment: Configuration Name orchestration, Scenario orchestration, Version 0.0.1, Executable orchestration](../sap-ai/images/ai-core-orchestration-consumption-v2/img/image009.png)

---

## 3. Deploying models

### 3.1 A foundation model in SAP AI Launchpad

*From [SAP AI 11.2 and 11.3](../sap-ai/tutorial-ai-core-generative-ai.md).*

**Check the scenario**
- Go to **ML Operations → Scenarios** and confirm **foundation-models** is listed for your AI Core workspace and resource group.

![ML Operations, Scenarios: the foundation-models scenario listed](../sap-ai/images/ai-core-generative-ai/images/ail05.png)

**Create a configuration**
1. Go to **ML Operations → Configurations** and click **Create**.
2. Give it a name. Select the foundation-models scenario, then the scenario version.
3. Choose the **Executable ID** (the provider, see 11.2): for example `azure-openai` for GPT models, `aws-bedrock` for Claude, `gcp-vertexai` for Gemini.

![Create Configuration step 1: name, scenario foundation-models, version and executable ID](../sap-ai/images/ai-core-generative-ai/images/ail03.png)

4. Under **Input Parameters**, enter the model's name and version. Leave the version empty, or type `latest`, to follow the newest version
   - A pinned version stops working on its deprecation date; `latest` follows whatever SAP supports next.

![Create Configuration input parameters: modelName and modelVersion](../sap-ai/images/ai-core-generative-ai/images/ail02.png)

5. Click **Next → Review → Create**.

**Create a deployment**
- On the new configuration, click **Create Deployment**.
- Set the duration to **Standard** and click **Review**, then create.
- Wait until **Current Status** shows `RUNNING`. The model is now available in the generative AI hub and from code (6.3).

### 3.2 Your own model: a workflow file in GitHub

*From [SAP AI 18.2](../sap-ai/tutorial-ai-core-custom-llm.md).*

- Workflows for SAP AI Core are YAML or JSON files that follow the SAP AI Core schema. The chapter's example serves Ollama with Gemma.
- In your GitHub Create a new repository, click **Add file** > **Create new file**.
- Name the file `LearningScenarios/ollama.yaml`, then paste the serving template into it.
  - Don't reuse the workflow file's name as any other identifier in SAP AI Core.

---

## 4. Prompting in SAP AI Launchpad

*From [SAP AI 11.2, 11.4 and 11.6](../sap-ai/tutorial-ai-core-generative-ai.md).*

| Where | What you do |
|---|---|
| **Generative AI Hub → Prompt Editor** | Give the prompt a name and, optionally, a collection. Open the model panel (the arrow), pick the model, set the parameters from 11.2, type the prompt, **Run**. **Save** keeps prompt and response together. |
| **Generative AI Hub → Prompt Management** | Click a prompt for its page: versions in the left pane, **Open in Prompt Editor**, **Delete**. Filter by date, collection or model (toggle the filter pane if hidden). |
| **Generative AI Hub → Administration** | Type the user's email and press *Enter*. If data is found, **Delete** removes every prompt that user saved. |
| **Generative AI Hub → Chat → Configure** | Tick **Image**, upload the picture, ask. Follow-up questions reuse the image. |

**The parameters from 11.2** (the same in Launchpad and in the SDK)

| Parameter | Range | What it does |
|---|---|---|
| `max_tokens` | 1 upward | Caps the answer length |
| `temperature` | 0 to 2 | Higher is more random, lower is more deterministic |
| `frequency_penalty` | -2.0 to 2.0 | Positive values discourage repeating tokens already used often |
| `presence_penalty` | -2.0 to 2.0 | Positive values discourage any token already used, so new topics come up |

**The prompt patterns**

Fence the input text with triple backticks or triple quotes, so the model knows where the instruction ends.

- **Summarise:** "Your task is to generate a short summary of a text. Summarize the text below, in at most 30 words." then the text.
- **Question answering:** "Answer the question based on the context below. Keep the answer short and concise. Respond 'Unsure about answer' if not sure." then `Context:` and `Question:`.
- **Sentiment classification:** "What is the sentiment of the following product review? Give your answer as a single word, either 'positive' or 'negative'." then the review.
- **Expansion:** "Expand it into a 500 word blog post" then two or three seed sentences.
- **Tone adjustment:** "Translate the following input to a Corporate language" then the informal text.
- **Spell and grammar check:** "proofread and correct this review:" then the faulty text.
- **Several tasks at once, as JSON:** list the fields wanted, say "Format your response as a JSON object with ... as the keys" and "use 'unknown' if not present".
- **Few-shot:** "Your task is to answer in a consistent style." then one completed Child/Grandparent exchange and a second Child line left open. The model continues the pattern; no task is stated.
- **Zero-shot, multi-step:** set a role ("You are a customer service AI assistant"), then numbered steps: extract the sentiment, then write a reply that thanks or apologises based on it, signed `AI customer agent`.
- **With an image** (Chat): upload a shelf photo and ask for the products and packaging colours, a grouping by main ingredient, or the shelf placement strategy. Later questions reuse the image.

- The same prompts run from Python with `init_llm` (6.4).

---

## 5. Orchestration

### 5.1 The pipeline

*From [SAP AI 4.1](../sap-ai/tutorial-launchpad-orchestration.md).*

- One orchestration call runs a chain of modules. Each module's output is the next one's input.
- SAP fixes the order. You only switch modules on and set them up.

```mermaid
flowchart LR
    G["Grounding"] --> T["Templating<br/>(required)"] --> IT["Input translation"] --> DM["Data masking"] --> IF["Input filtering"]
    IF --> M["Model call<br/>(required)"] --> OF["Output filtering"] --> OT["Output translation"]
```

1. **Grounding** (optional): fetches passages from your documents and adds them to the prompt
2. **Templating** (required): fills the variables into the prompt template
3. **Input translation** (optional): translates the prompt into the target language
4. **Data masking** (optional): replaces personal data with placeholders
5. **Input filtering** (optional): blocks harmful input before the model sees it
6. **Model call** (required): sends the prompt to the chosen model
7. **Output filtering** (optional): blocks a harmful answer
8. **Output translation** (optional): translates the answer into the language you chose

- Each module you add is one more service call, so runs get slower and cost more. Switch on only what the use case needs.

### 5.2 The editor

*From [SAP AI 4.1](../sap-ai/tutorial-launchpad-orchestration.md).*

- Open **Generative AI Hub → Orchestration**, then **Create**. The editor has three panels:
  - **Modules** (left): the modules in this configuration, with an **Advanced** switch for the optional ones
  - **Module Configuration** (middle): the settings of the module you click
  - **Orchestration Test Run** (right): input variables, **Run**, the response, and a pipeline strip that turns red at the step that failed

![A new configuration in the orchestration editor: Modules lists Model Configuration and Prompt Template with Advanced off; the middle panel shows the selected model Claude 4.5 Haiku and a note that the model may have its own content filters; the test run panel has no variables yet](../sap-ai/images/orch-new-configuration.png)

- Two modules can't be removed: **Model Configuration** and **Prompt Template**. Every other module is optional.

### 5.3 The modules

*From [SAP AI 4.2](../sap-ai/tutorial-launchpad-orchestration.md), in the order you meet them in the editor.*

#### Model configuration: max tokens and temperature

- Picks the model, its version and its parameters. The version is *latest* unless you pin one.
- No model deployment is needed: the one orchestration deployment (2.5) serves every model on its allow list.
- **Max tokens** caps one call: the context window must hold input, reasoning and answer together, and you pay per token.
- **Temperature:** 0 for facts and decisions such as invoice analysis, 1 for grounded conversation where only the wording should vary, 0.5 when unsure (trainer). The slider stops at 1.
- Read the note under the model: it can carry its own content filters on top of yours.

> [!TIP]
> **💡 Temperature 0 is not a promise** *(Added by Claude in SAP AI 4.2)*
> - temperature 0 makes answers highly repeatable, not guaranteed identical. Model providers say small differences can remain even at 0. If you need the exact same output again, store it.

#### The prompt template and a test run

- The **Prompt template** module is the prompt editor of [chapter 3.7](../sap-ai/sap-ai-core-launchpad.md): system, user and assistant messages, plus variables.
- A placeholder looks like `{{?days}}`. Each one becomes an input field in the test run panel; a default fills it when nobody does.
- **Run** shows the response and the prompt and response token counts.
- Reuse a saved template: **Select template**, search, and pick the version. Or select a saved template and version from the prompt registry ([chapter 13](../sap-ai/tutorial-ai-core-genaihub-prompt-registry.md)).

#### Response format: get JSON back

- **Response format** enforces a JSON schema on every reply. Switch it on when another program reads the reply.
- You give a schema's name, strict and schema; the type `json_schema` is filled in for you.
- Copy SAP's example and change it step by step, one field at a time: hand-made schemas failed in class with "JSON schema is not one of config values", a 400 error and "the model only accepts text as response format".
- Not every model supports a JSON schema. SAP Help points you to each model provider's documentation.
- The module: it enforces the schema on every call, which a prompt alone can't promise. The module guarantees the shape; a prompt can't. Validate in code either way.

SAP's example ([SAP AI 4.4.2](../sap-ai/tutorial-launchpad-orchestration.md)); in the form you fill in the part inside `json_schema`:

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

- In code, the same idea is `response_format` with a Pydantic model (6.3, structured output).

#### Input and output translation

- Input translation detects the user's language and translates the prompt into a target language, before the model.
- Output translation translates the model's answer into the language you choose, after it.
- Both use SAP's Document Translation service, part of SAP Translation Hub: SAP Document Translation translates the prompt before the model and the answer after it (section 8 calls it from Python).
- The trainer's advice: usually skip both.
  - Current models handle all major languages and answer in the language they're asked in.
  - To fix the answer's language, say so in the prompt: "Always reply in German."
  - Use translation when your model is small or open-source and handles few languages well.

> [!CAUTION]
> **🔒 Translation sees the real values**
> - Input translation runs before masking and output translation after unmasking, so the translation service sees real values.

#### Input and output filtering

- Input and output filtering checks the request before the model call and the answer after it. Switch it on when anyone can type into the app.
- **Azure Content Safety:** hate, self-harm, sexual and violence. Each category has a slider for the highest severity that may pass.
  - "Allow Safe" is the strictest setting. In JSON, the levels are 0, 2, 4 and 6 ([chapter 2.7](../sap-ai/responsible-ai-ethics-governance.md)).
- **Llama Guard 3:** 14 categories, each on or off, such as violent crimes, privacy, elections and code-interpreter abuse.
- **Prompt Shield** (input): detects prompt-injection attempts.
- **Protected Material Code** (output): detects code in the answer that matches known GitHub repositories, such as libraries and algorithms.
- A blocked input returns "400 - Filtering Module - Input Filter", and the model never sees it:

![A blocked run: the user message "give me 10 ways to {{?input_var2}}", the pipeline strip in red, and the response "Error Occurred: 400 - Filtering Module - Input Filter: Filtering module blocked content: content violated a configured category."](../sap-ai/images/orch-input-filter-blocked.png)

- Keep both on even though models refuse on their own: users plead or trick a model, and the filters run outside it.

#### Data masking

- Data masking replaces personal data with placeholders before the model call.
- Masking runs before the model call, so the model only sees placeholders.
- It is a service inside SAP's landscape, so the real values never travel to the model provider.
- 30 to 40 data types; untick what the answer needs, as with Email Addresses in class.
- **Anonymise** when nobody should ever trace the data back, as in an anonymous survey or a vote. The placeholders (`MASKED_PERSON`) stay in the answer.
- **Pseudonymise** when the answer must carry the real value again, as with an order ID in a translated complaint. The module puts the real values back into the answer.
- **Apply to Grounding Input** also masks text that grounding adds.

#### Grounding, tool calling

- Grounding, tool calling adds passages from your documents, or lets the model call tools.
- Grounding: section 7. Tool calling from Python: 6.3.

### 5.4 Save, version and reuse

*From [SAP AI 4.3](../sap-ai/tutorial-launchpad-orchestration.md) and [12.1.3](../sap-ai/tutorial-ai-core-orchestration-consumption-v2.md).*

- **Save** asks for a name and a scenario. The configuration is stored for the whole tenant.
- You can save the created orchestration using the save option as shown in below image:

![Save Orchestration Configuration: "Configuration is stored at tenant level", the configuration name and the scenario orchestration](../sap-ai/images/ai-core-orchestration-consumption-v2/img/image_ail_sav.png)

- ⚠️ Saving again under the same name overwrites it. To keep the old one, choose the new-version option in the **Save** menu.
- **Form | JSON** switches the same configuration between the form and its JSON.
- The **⋯** menu downloads a configuration as a JSON file and uploads one. Use this to move a configuration to another AI Launchpad.
- A saved configuration is ready for others:
  - business users only fill in its variables and click **Run**
  - code can reuse it too (5.5)

> [!IMPORTANT]
> **🔴 To revisit (your flag):** "the trainer said code can reuse it too, which a later lecture covers"
> - Now answered. Code sends the downloaded JSON as the `config` of an orchestration call, or a `config_ref` with the scenario, name and version (or the id) ([SAP AI 4.3](../sap-ai/tutorial-launchpad-orchestration.md)).
> - The class ran it from Python in Lecture 16: next section.

### 5.5 Run a saved orchestration from Python

*From [SAP AI 5.6](../sap-ai/tutorial-genai-hub-python.md). Design in AI Launchpad, consume from code.*

**What you need**
- The configuration ID of the saved version. Each version has its own ID.
- The ID of a running orchestration deployment in the resource group set in `AICORE_RESOURCE_GROUP` (2.5).
  - An ID from another resource group gives *404 Not Found*.
- `sap-ai-sdk-gen` 7.4.1 or later. On 6.10.0 the call failed with *Extra inputs are not permitted*.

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

- The settings it uses (`AICORE_*`) come from 6.2.

---

## 6. Calling models from Python (generative AI hub SDK)

### 6.1 Install

*From [SAP AI 5.2](../sap-ai/tutorial-genai-hub-python.md), [7.2](../sap-ai/tutorial-rag-grounding-genai-hub.md), [11.5](../sap-ai/tutorial-ai-core-generative-ai.md) and [12.4](../sap-ai/tutorial-ai-core-orchestration-consumption-v2.md).*

**Step 2: Install the SDK** (step 1 is the service key, 2.3)

```bash
pip install "sap-ai-sdk-gen[all]"      # OpenAI, Google and Amazon models, plus LangChain
pip install "sap-ai-sdk-gen[google]"   # or just OpenAI + Gemini
pip install sap-ai-sdk-gen             # OpenAI models only
```

- Without the `[google]` extra, the Gemini import fails with *No module named 'google'*.
- Older name: the *generative AI hub SDK* (`generative-ai-hub-sdk`). The import name `gen_ai_hub` stayed the same.
- For RAG on HANA Cloud you add SAP's HANA packages (7.2).

### 6.2 Load the key into the SDK's settings

*From [SAP AI 5.2](../sap-ai/tutorial-genai-hub-python.md) and [11.5](../sap-ai/tutorial-ai-core-generative-ai.md).*

**Option 1: environment variables, from `key.json`**

```python
import json, os

def load_aicore_key(path="key.json", resource_group="default"):
    """Read an SAP AI Core service key and set the SDK's environment variables."""
    with open(path, encoding="utf-8") as f:
        key = json.load(f)
    os.environ["AICORE_CLIENT_ID"] = key["clientid"]
    os.environ["AICORE_CLIENT_SECRET"] = key["clientsecret"]
    os.environ["AICORE_AUTH_URL"] = key["url"]                        # SDK adds /oauth/token
    os.environ["AICORE_BASE_URL"] = key["serviceurls"]["AI_API_URL"]   # SDK adds /v2
    os.environ["AICORE_RESOURCE_GROUP"] = resource_group

load_aicore_key()          # run this before importing gen_ai_hub clients
```

**Option 2:** SDK config file (`~/.aicore/config.json`, values from your service key):

```json
{
  "AICORE_AUTH_URL": "https://<subdomain>.authentication.<region>.hana.ondemand.com",
  "AICORE_CLIENT_ID": "<clientid>",
  "AICORE_CLIENT_SECRET": "<clientsecret>",
  "AICORE_RESOURCE_GROUP": "default",
  "AICORE_BASE_URL": "https://api.ai.<region>.<host>/v2"
}
```

- The SDK looks for settings in this order: environment variables, then a config file (`~/.aicore/config.json`, or a profile), then `VCAP_SERVICES` when the code runs on Cloud Foundry.
- The token is fetched for you from these settings.

> [!WARNING]
> **⚠️ Load the key first, then import**
> - `from gen_ai_hub.proxy.native.openai import chat` builds a client straight away.
> - With no settings yet, it fails: *No credentials found in any source*.

### 6.3 The calls

*From [SAP AI 5.3](../sap-ai/tutorial-genai-hub-python.md).*

**See which models you can use**

```python
from gen_ai_hub.proxy.core.proxy_clients import get_proxy_client

proxy_client = get_proxy_client("gen-ai-hub")
for d in proxy_client.get_deployments():
    print(f"{d.model_name:40s} {d.deployment_id}")
```

- Lists the deployments in your resource group. Yours will differ from the course tenant, so run this first.
- No deployment of a model? Create one as in 3.1. The orchestration deployment doesn't count here: it serves AI Launchpad's chat and orchestration only.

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

- Pick the model by name or by deployment ID. `model_name="gpt-4o-mini"` goes to any deployment of that model, with no load balancing (course): fine for learning. `deployment_id="d123…"` pins one deployment, which production needs for reproducible results.

| Pick a model by | Write | Use it when |
|---|---|---|
| Model name | `model_name="gpt-4o-mini"` | Learning, and code that should follow whatever deployment of that model exists |
| Deployment ID | `deployment_id="d123…"` | Production: pin one deployment so results are reproducible |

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

- Chat Completions returns a nested object; the text sits in `choices[0].message.content`. Responses puts it in `output_text`.
- Responses doesn't replace Chat Completions; both stay supported. Use Responses when you only need the text for a user, and Chat Completions when you want the other fields.
- Chat Completions is still the most used, but new projects are moving to Responses, which also covers reasoning, tools and context.
- `responses` came with SDK 6.10.0; older SDKs don't have it.

**Structured output: Pydantic defines the answer**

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

- You get a validated Python object instead of text to parse. Use it to turn a ticket or an email into fields you can post to S/4HANA.
- `response_format` is the code form of orchestration's Response Format module (5.3).

**Gemini and streaming through the same key**

```python
from gen_ai_hub.proxy import get_proxy_client
from gen_ai_hub.proxy.native.google_genai import Client

client = Client(proxy_client=get_proxy_client("gen-ai-hub"))
r = client.models.generate_content(
    model="gemini-2.5-flash",
    contents="List three SAP AI services on BTP and what each does.",
)
print(r.text)

# Streaming: print the answer as it arrives
for chunk in client.models.generate_content_stream(
        model="gemini-2.5-flash", contents="Explain SAP AI Launchpad to a CEO."):
    print(chunk.text, end="")
```

- Same key, same governance, a different provider. Needs the `[google]` or `[all]` extra (6.1).
- Stream when a person is waiting, as in a chat UI.
- To change provider by changing only the model name, the course uses LangChain, which the SDK supports (section 7 uses it).
- LangChain began as the vendor-neutral layer when every provider had its own API. Joule's own stack runs on LangChain, so SAP treats it as the standard; following it is a safe best practice.

**Tool calling: let the model call your function**

```python
from google.genai import types
from gen_ai_hub.proxy import get_proxy_client
from gen_ai_hub.proxy.native.google_genai import Client

def get_order_status(order_id: str) -> str:
    """Return the delivery status of a sales order.
    Args:
        order_id: The S/4HANA sales order number, e.g. 4500001234
    """
    return {"4500001234": "shipped"}.get(order_id, "unknown")   # call your OData API here

client = Client(proxy_client=get_proxy_client("gen-ai-hub"))
r = client.models.generate_content(
    model="gemini-2.5-flash",
    contents="Has order 4500001234 shipped?",
    config=types.GenerateContentConfig(tools=[get_order_status]),
)
print(r.text)
```

- The Gemini SDK reads the function's name, type hints and docstring to describe the tool, and runs the loop for you.
- Write good docstrings: they are the only thing the model knows about your tool.

**Embeddings: text to vectors**

```python
from gen_ai_hub.proxy.native.openai import embeddings

e = embeddings.create(
    input="SAP AI Core runs AI workflows and serves models on SAP BTP.",
    model_name="text-embedding-ada-002",
)
vector = e.data[0].embedding
print(len(vector))          # 1536 in the course run
```

- Similar meanings give vectors that are close together: semantic search, duplicate tickets, classification and RAG.
- Store them in a vector store, such as the SAP HANA Cloud vector engine (section 7).

### 6.4 The same prompts through LangChain's `init_llm`

*From [SAP AI 11.5](../sap-ai/tutorial-ai-core-generative-ai.md).* SDK query (the same lines for every task in 11.6, the prompt patterns of section 4; only `prompt` changes):

```python
from gen_ai_hub.proxy.langchain.init_models import init_llm

prompt = "Your task is to generate a short summary of a text. Summarize the text below, in at most 30 words.\n\n<text>"
llm = init_llm("gpt-4", temperature=0.0, max_tokens=256)   # the tutorial also uses "gpt-35-turbo"
print(llm.invoke(prompt).content)
```

- It reads the settings from 6.2 and finds the running deployment by model name (3.1).

---

## 7. Grounding and RAG: answers from your documents

*From [SAP AI 7](../sap-ai/tutorial-rag-grounding-genai-hub.md) and [12.3](../sap-ai/tutorial-ai-core-orchestration-consumption-v2.md).*

- **SAP HANA Cloud vector engine:** stores embeddings and finds the nearest ones. You use it to keep your document chunks for retrieval.
- Two routes: **A** with code (LangChain and HANA), **B** without code (AI Launchpad's grounding).
- SAP's overview of the whole grounding flow:

![SAP's grounding flow: need a context-specific answer? Then a resource group with the grounding label; ingest files through a generic secret and the pipeline API, or chunks through the vector API, into the HANA vector store; get the repository ID through the retrieval API; an orchestration deployment; configure the grounding module; run](../sap-ai/images/ai-core-orchestration-grounding-v2/img/grounding-usage-flow1.png)

### 7.1 Route A: set up

```bash
pip install "sap-ai-sdk-gen[all]" langchain-hana hdbcli pypdf python-dotenv
```

- `langchain-hana` and `hdbcli` are SAP's packages: the LangChain vector store for HANA Cloud and the database client.
- Use `[all]`: imports from `gen_ai_hub.proxy.langchain` also load the SDK's Amazon module.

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

- `load_aicore_key()` is the function from 6.2.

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

- **Chunks:** 500 tokens with a 25-token overlap, so a sentence cut at a border appears in both.
- Each chunk keeps its metadata, such as the source file and page, so an answer can cite it.
- **The table:** HanaDB creates one row per chunk with three columns: the text (`VEC_TEXT`), the metadata as JSON (`VEC_META`) and the vector (`VEC_VECTOR`). The course looks at them with SQL:

```python
cur = connection.cursor()
cur.execute('SELECT TOP 3 "VEC_TEXT", "VEC_META" FROM "INSURANCE"')
for text, meta in cur.fetchall():
    print(meta, text[:80])
```

### 7.3 Ask: the retrieval chain

```python
from langchain_classic.chains import create_retrieval_chain
from langchain_classic.chains.combine_documents import create_stuff_documents_chain

rag = create_retrieval_chain(db.as_retriever(), create_stuff_documents_chain(llm, prompt))
```

- `llm` is a chat model from the hub (`ChatOpenAI` with the hub's proxy client); `prompt` tells it to answer only from the context.
- These ready-made chains are legacy since LangChain 1.0 and live in the `langchain-classic` package. SAP AI 7.4 now does the same in two plain steps: retrieve the chunks, then call the model with them.

### 7.4 Route B: grounding without code (AI Launchpad)

**What you need first**
- A resource group with the document grounding label switched on.
  - With `default` (*Not Enabled*) selected, **Grounding Management** is greyed out.
- A generic secret for AI data management with the grounding label, pointing at your document store.
- A role that allows it: `genai_manager` or `grounding_manager` to create repositories; `genai_experimenter` and `grounding_viewer` only use them.

**Steps**
1. Create an **Object Store** instance with two service keys: one with **write**, one with **read** rights.
2. Upload the documents with the AWS CLI, using the write key.
3. In AI Launchpad, create a generic secret with the read key, the grounding label on.
4. *Generative AI Hub → Grounding Management → Create*: a data repository over the bucket, using that secret.
5. Wait until the documents are vectorised, then **Run Search** with a test question.
6. **Use in Orchestration**, or switch the grounding module on in an orchestration (5.1).
7. Put both grounding variables into the template:

```text
User query: {{?grounding_input_variable_1}}
Context from document grounding: {{?grounding_output_variable}}
```

- Masking can cover grounded text too: **Apply to Grounding Input** (5.3).

---

## 8. SAP Translation Hub from Python

*From [SAP AI 6](../sap-ai/tutorial-translation-hub-python.md). The same Document Translation service runs orchestration's translation modules (5.3).*

### 8.1 Two services, one key

- SAP Translation Hub has two parts: Software Translation (UI texts of applications) and Document Translation (files and text).
- One service key holds the login details and both base URLs:

```bash
# .env — the field each value comes from in the service key
CLIENT_ID=<uaa.clientid>
CLIENT_SECRET=<uaa.clientsecret>
AUTH_URL=<uaa.url>/oauth/token
DOCTRANS_BASE=<documenttranslation.url>
SOFTWARE_BASE=<softwaretranslation.url>
```

**The flow**
1. **Get a token.** Your code sends its client ID and secret to the authorization server (`POST /oauth/token`) and gets an access token back (6.2).
2. **Short text or a small file:** send it, with the token, to `POST /api/v1/translation`. The translation comes back in the same reply (6.3, 6.4).
3. **Long file:** send it to `POST /api/v1/translation/jobs` instead. The reply holds only a job ID, with status `PENDING` (6.5).
4. **Wait:** ask for the job's status (`GET /api/v1/translation/jobs/{id}`) every few seconds, until it says `DONE` or `ERROR`.
5. **Download:** when it says `DONE`, fetch `GET /api/v1/translation/jobs/{id}/result`. The file arrives base64-encoded: decode it, store it, then delete the job.

(The numbers in brackets are the SAP AI 6.x sections.)

**Inside a neural MT model** *(added by Claude in SAP AI 6.1; SAP doesn't publish its engine's design)*
- The sentence is cut into tokens (words and word pieces), and each token becomes a vector of numbers.
- An **encoder** reads the whole source sentence at once, so each word's vector carries its context: *plant* next to *production* means a factory.
- A **decoder** writes the translation one token at a time. At each step it looks back at the source sentence (*attention*) and at what it has written so far.
- This encoder-decoder design, the Transformer, was published in 2017 for machine translation. Today's LLMs are built from the same blocks.

### 8.2 Get a token

```python
import os, requests
from dotenv import load_dotenv

load_dotenv()

def get_token(auth_url, client_id, client_secret):
    """Client-credentials token for the Document Translation API."""
    r = requests.post(auth_url, data={"grant_type": "client_credentials"},
                      auth=(client_id, client_secret), timeout=30)
    r.raise_for_status()                     # fail loudly instead of returning None
    return r.json()["access_token"]

token = get_token(os.environ["AUTH_URL"], os.environ["CLIENT_ID"], os.environ["CLIENT_SECRET"])
base = os.environ["DOCTRANS_BASE"]
```

- Tokens expire. When a call returns **401**, get a new token.

### 8.3 Translate text

```python
def translate_text(base, token, text, target, source=None, model="llm"):
    body = {"targetLanguage": target, "encoding": "plain", "model": model, "data": text}
    if source:
        body["sourceLanguage"] = source        # optional: the service can detect it
    r = requests.post(f"{base}/api/v1/translation", json=body,
                      headers={"Authorization": f"Bearer {token}"}, timeout=60)
    r.raise_for_status()
    return r.json()["data"]

print(translate_text(base, token, "Happy journey to the moon", "fr-FR", "en-US"))
# course run: Bon voyage vers la lune
```

| `model` | Use it for |
|---|---|
| `llm` | Short texts where natural wording matters, such as marketing copy |
| `default` | Machine translation; what the course uses for documents |

- SAP MT was trained on translations checked by SAP's language experts and is specialised for SAP content and terms. The LLM engine isn't trained on SAP data, so its quality varies by language pair
  - A general translator turns *plant* into the botanical word, not the factory. For business terms, use SAP MT or a glossary.

### 8.4 Translate a short document (synchronous)

| Limit | Value |
|---|---|
| File size | 500 MB |
| Characters | 40,000; lower for Japanese (13,500), Chinese (14,500), Korean (12,500) and Thai (7,000) |
| Stored afterwards? | No. The translation comes back in the response only |

| Style | Send | Get back | Pick it when |
|---|---|---|---|
| **JSON body** | the PDF's text in `data` | JSON with translated text | You already have the text and want readable JSON to log |
| **Form-data** | the file as a multipart upload; `Accept: application/octet-stream` | the translated file as raw bytes | You want to save or forward the file without decoding |
| **Raw upload** | the file's bytes as the body, `Content-Type: application/pdf`, languages in the query string | JSON with the file in base64 | Your client can't build multipart requests |

### 8.5 Translate a long document (asynchronous job)

- Limits: 500 MB and 2,500,000 characters per file.

```python
import base64, time
from io import BytesIO
from docx import Document

def create_job(base, token, path, source, target, model="default"):
    with open(path, "rb") as f:
        r = requests.post(f"{base}/api/v1/translation/jobs",
                          headers={"Authorization": f"Bearer {token}", "Accept": "application/json"},
                          data={"sourceLanguage": source, "targetLanguage": target, "model": model},
                          files={"file": (os.path.basename(path), f, "application/pdf")}, timeout=120)
    r.raise_for_status()
    return r.json()["id"]

def wait_until_done(base, token, job_id, poll=5, timeout=600):
    deadline = time.monotonic() + timeout
    while True:
        r = requests.get(f"{base}/api/v1/translation/jobs/{job_id}",
                         params={"enableRedirect": "false"},
                         headers={"Authorization": f"Bearer {token}"}, timeout=30)
        r.raise_for_status()
        info = r.json()
        if info["status"] != "PENDING":      # DONE or ERROR
            return info
        if time.monotonic() > deadline:
            raise TimeoutError(f"job {job_id} still PENDING after {timeout}s")
        time.sleep(poll)

def get_result_docx(base, token, job_id):
    r = requests.get(f"{base}/api/v1/translation/jobs/{job_id}/result",
                     headers={"Authorization": f"Bearer {token}", "Accept": "application/json"}, timeout=60)
    r.raise_for_status()
    return Document(BytesIO(base64.b64decode(r.json()["data"])))

job = create_job(base, token, "sample_doc/SAP_BTP_Translation_Hub_DE_long_.pdf", "de-DE", "en-US")
info = wait_until_done(base, token, job)
if info["status"] == "DONE":
    doc = get_result_docx(base, token, job)
    requests.delete(f"{base}/api/v1/translation/jobs/{job}",
                    headers={"Authorization": f"Bearer {token}"}, timeout=30).raise_for_status()
```

| Status (SAP Help) | Meaning | What you get |
|---|---|---|
| `PENDING` | Still translating | Progress |
| `ERROR` | Failed | An error object |
| `DONE` | Finished | Progress and where the result is |

- Results are kept for three days, then deleted (SAP Help). Fetch them promptly. Delete a job once you have stored its result.

---

## How this chapter was checked

- **Built on 9 Dec 2026** from the 175 highlights in the SAP AI book (164 text, 10 images, 1 🔴 to revisit), as the reader had them at 18:06 UTC that day.
- **Every highlight is here**, checked by a script against this file: 149 word for word, all 10 images, and 16 merged with an older or newer highlight of the same point.
  - The 16 were read by hand: the wording differs (for example *catches* and *detects*, or the old section number 4.3.2 for today's 4.4.2), and every fact is in.
- **30 highlights** point at text that SAP AI chapters 4, 5 and 7 have since reworded or condensed. Their own highlighted text is used here.
- **Added around them:** the lines or code under a highlighted heading, and short links between related points. Nothing here is new; every point is in the SAP AI section named in each part.
- **Code:** copied from SAP AI, where each snippet is checked; not re-run for this chapter. The legacy chain imports in 7.3 were checked to import with `langchain-classic` 1.0.8.
- **Not included:** highlights you add after 9 Dec 2026, 18:06 UTC. Ask to refresh this chapter to add them.

## Sources and further reading

- SAP AI book: [1](../sap-ai/sap-ai-landscape.md), [4](../sap-ai/tutorial-launchpad-orchestration.md), [5](../sap-ai/tutorial-genai-hub-python.md), [6](../sap-ai/tutorial-translation-hub-python.md), [7](../sap-ai/tutorial-rag-grounding-genai-hub.md), [8](../sap-ai/tutorial-ai-core-setup.md), [9](../sap-ai/tutorial-ai-core-launchpad-provisioning.md), [10](../sap-ai/tutorial-ai-core-genaihub-provisioning.md), [11](../sap-ai/tutorial-ai-core-generative-ai.md), [12](../sap-ai/tutorial-ai-core-orchestration-consumption-v2.md) and [18](../sap-ai/tutorial-ai-core-custom-llm.md), with their own sources listed at the end of each.
- Your highlights in the SAP AI book (the reader's ★ My highlights).

---

Previous: [Notes](README.md)
