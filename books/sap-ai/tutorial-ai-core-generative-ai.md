# Tutorial: Prompt LLMs in the generative AI hub in SAP AI Core & Launchpad

*A ready reckoner: the one setup path every tool shares (scenario, configuration, deployment), then what differs when you prompt from SAP AI Launchpad versus from code, and the prompt tasks the tutorial demonstrates as one-line patterns.*

> [!NOTE]
> **📍 At a glance**
> - **You will learn:** how an LLM becomes callable in the generative AI hub, and where the same job is done in AI Launchpad, the Python SDK and plain REST.
> - **You will build:** one running model deployment, then prompt it three ways.
> - **Level:** 🟡 Intermediate. You already know what summarisation, classification, few-shot and zero-shot are; this chapter only shows where to do them.
> - **Time:** 20 minutes to read, about an hour to run once.
> - **Builds on:** [chapter 7](sap-ai-core-launchpad.md) (model library, chat, prompt editor), [chapter 9](tutorial-genai-hub-python.md) (SDK setup), [chapter 15](tutorial-ai-core-genaihub-provisioning.md) (extended plan and service key).

**After this chapter you can**

- Go from "the model is in the model library" to "I have a deployment URL" without guessing which menu or which request comes next.
- Pick the right surface for a task: Launchpad for trying and saving prompts, SDK for notebooks and apps, REST for anything else.
- Reuse the nine prompt patterns the tutorial demonstrates without re-reading the long sample texts.

## 16.1 Before you start

Provisioning is already covered, so this section is only a checklist. Before you start 16.2, make sure you have:

- **An SAP AI Core instance on the `extended` plan** with a service key: entitlement, booster and key creation are in [chapter 15](tutorial-ai-core-genaihub-provisioning.md) (15.1 to 15.3). The generative AI hub is not in the Free or Standard plans.
- **An SAP AI Launchpad subscription** (optional, but it is the interface 16.3 uses): entitlement and booster are in [chapter 14](tutorial-ai-core-launchpad-provisioning.md) (14.4 to 14.6), and connecting it to your AI Core instance is in [chapter 13](tutorial-ai-core-setup.md) (13.2).
- **For code:** Python with the SDK ([chapter 9.2](tutorial-genai-hub-python.md)), or Bruno with the tutorial's collection [Foundation-Models-Demo.json](https://github.com/sap-tutorials/Tutorials/blob/master/tutorials/ai-core-generative-ai/Foundation-Models-Demo.json) imported.

## 16.2 Common steps: scenario, configuration, deployment, query

The same four steps happen whichever tool you use. Only the clicks or calls differ (16.3 and 16.4).

```mermaid
flowchart LR
    S["1 Scenario<br/>foundation-models<br/>(already in your resource group)"] --> C["2 Configuration<br/>model name + version,<br/>executable ID"]
    C --> D["3 Deployment<br/>wait for RUNNING,<br/>note the deployment URL"]
    D --> Q["4 Query<br/>Launchpad prompt editor,<br/>Python SDK or REST"]
```

- **1 Scenario.** `foundation-models` is SAP's built-in scenario for hosted LLMs. You check it is there; you never create it.
- **2 Configuration.** Binds the scenario to one model. You give it a name, the scenario version (`0.0.1` in the tutorial), an **executable ID** and two parameters: `modelName` and `modelVersion`.
  - Executable ID is the provider: `azure-openai` for GPT models, `aws-bedrock` for Claude. Others are listed in [SAP Note 3437766](https://me.sap.com/notes/3437766).
  - The model list is on SAP Help: [Models and Scenarios in the Generative AI Hub](https://help.sap.com/docs/ai-launchpad/generative-ai-hub-in-sap-ai-launchpad-e2eb894cbc6445f99784ccd973d2ddee/models-and-scenarios-in-generative-ai-hub#models).
  - `modelVersion` defaults to `latest` when you leave it out.
- **3 Deployment.** A "virtual" deployment, one per model and version. Set duration to *Standard*, then wait until the status is `RUNNING`. Its **deployment URL** is what code calls.
- **4 Query.** Send a prompt plus parameters. The parameters are the same everywhere:

| Parameter | Range | What it does |
|---|---|---|
| `max_tokens` | 1 upward (REST default 4,096) | Caps the answer length. |
| `temperature` | 0 to 2 | Higher is more random, lower is more deterministic. |
| `frequency_penalty` | -2.0 to 2.0 | Positive values discourage repeating tokens already used often. |
| `presence_penalty` | -2.0 to 2.0 | Positive values discourage any token already used, so new topics come up. |
| `stop` | string or array | Generation stops when this text appears. REST only in the tutorial. |

> [!WARNING]
> **⚠️ Pinned model versions expire.** Each model version has a deprecation date, and a deployment pinned to it stops working that day. Two ways out:
> - **Auto upgrade:** create or patch the configuration with `modelVersion: latest`. Deployments follow whatever SAP supports next.
> - **Manual upgrade:** patch the configuration to the replacement version you chose. It stays there whatever SAP adds.

## 16.3 Doing it in SAP AI Launchpad

| Step | Where | What you do |
|---|---|---|
| Check the scenario | **ML Operations → Scenarios** | Confirm `foundation-models` is listed for your resource group. |
| Create a configuration | **ML Operations → Configurations → Create** | Name, scenario `foundation-models`, version, executable ID. Under *Input Parameters* set `modelName` and `modelVersion` (or leave version empty for `latest`). **Next → Review → Create**. |
| Create a deployment | On the new configuration, **Create Deployment** | Duration *Standard* → **Review** → create. Wait for *Current Status* `RUNNING`. |
| Run a prompt | **Generative AI Hub → Prompt Editor** | Give the prompt a name and, optionally, a collection. Open the model panel (the arrow), pick the model, set the parameters from 16.2, type the prompt, **Run**. **Save** keeps prompt and response together. |
| Start over or reopen | Prompt Editor | **Create New** for a blank prompt. **Select** opens a saved one. |
| Manage saved prompts | **Generative AI Hub → Prompt Management** | Click a prompt for its page: versions in the left pane, **Open in Prompt Editor**, **Delete**. Filter by date, collection or model (toggle the filter pane if hidden). Star a prompt for the **Favorites** tab. Multi-select to delete several. |
| Clean up a user's data | **Generative AI Hub → Administration** | Type the user's email and press *Enter*. If data is found, **Delete** removes every prompt that user saved. |
| Prompt with an image | **Generative AI Hub → Chat → Configure** | Tick **Image** under model selection, upload the picture, ask. Follow-up questions in the same chat reuse the image without re-uploading. |

- Prompt Editor, Prompt Management and Chat are explained in depth in [chapter 7.6 to 7.8](sap-ai-core-launchpad.md). This table is only the click path.

## 16.4 Doing it in code: Python SDK and REST

| Step | Python SDK (`gen_ai_hub`) | REST (Bruno collection *Foundation-Models-Demo*) |
|---|---|---|
| Install and configure | `pip install "sap-ai-sdk-gen[all]"` (the tutorial's older package name is `generative-ai-hub-sdk[all]`). Put the service key values in `~/.aicore/config.json` (snippet below) or in environment variables. | Import the collection, open **Environments → default** and fill `AI_API_URL` (append `/v2`), `AUTH_URL`, `CLIENT_ID`, `CLIENT_SECRET`. Every request sends `AI-Resource-Group: default`; change the header if your group differs. |
| Get a token | Automatic. The SDK reads the config and fetches the token itself. | `Administrative › 1 - Get Auth Token`. A post-response script stores it in `{{TOKEN}}`. |
| Check the scenario | Not in the tutorial. Use Launchpad or REST. | `Administrative › 2 - List Scenarios`. Look for `foundation-models`. |
| Create a configuration | Not in the tutorial. Use Launchpad or REST. | `Administrative › 4 - Create Model Configuration` with the JSON body below. The response ID lands in `{{MODEL_CONFIG_ID}}`. |
| Create a deployment | Not in the tutorial. Use Launchpad or REST. | `Administrative › 5 - Create Model Deployment` (uses `MODEL_CONFIG_ID`; status starts `UNKNOWN`). Then `6 - List Deployments` every minute until `RUNNING`; the script fills `{{MODEL_DEPLOYMENT_URL}}`. |
| Query the model | `init_llm('gpt-4', temperature=0.0, max_tokens=256)` then `.invoke(prompt).content` (snippet below). | `Inference › 1 - Inference GPT`: `POST {{deploymentUrl}}/chat/completions?api-version=latest` with the body below and `Authorization: Bearer {{TOKEN}}`. For Claude deployments (`aws-bedrock`) use `Inference › 1 - Inference Claude`. |
| Parameters | Keyword arguments of `init_llm`. | Fields of the JSON body: `max_tokens`, `temperature`, `frequency_penalty`, `presence_penalty`, `stop`. |

**SDK config file** (`~/.aicore/config.json`, values from your service key):

```json
{
  "AICORE_AUTH_URL": "https://<subdomain>.authentication.<region>.hana.ondemand.com",
  "AICORE_CLIENT_ID": "<clientid>",
  "AICORE_CLIENT_SECRET": "<clientsecret>",
  "AICORE_RESOURCE_GROUP": "default",
  "AICORE_BASE_URL": "https://api.ai.<region>.<host>/v2"
}
```

**SDK query** (the same five lines for every task in 16.5; only `prompt` changes):

```python
from gen_ai_hub.proxy.langchain.init_models import init_llm

prompt = "Your task is to generate a short summary of a text. Summarize the text below, in at most 30 words.\n\n<text>"
llm = init_llm("gpt-4", temperature=0.0, max_tokens=256)   # the tutorial also uses "gpt-35-turbo"
print(llm.invoke(prompt).content)
```

**REST configuration body** (`Administrative › 4`):

```json
{
  "name": "yourNameChoice",
  "executableId": "azure-openai",
  "scenarioId": "foundation-models",
  "versionId": "0.0.1",
  "parameterBindings": [
    { "key": "modelName", "value": "gpt-4o" },
    { "key": "modelVersion", "value": "latest" }
  ]
}
```

**REST inference body** (`Inference › 1 - Inference GPT`):

```json
{
  "messages": [{ "role": "user", "content": "<prompt>" }],
  "max_tokens": 100,
  "temperature": 0.0,
  "frequency_penalty": 0,
  "presence_penalty": 0,
  "stop": "null"
}
```

> [!TIP]
> **💡 Prefer the orchestration service for new work.** Direct deployments as in this chapter are one URL per model. The orchestration deployment that AI Core creates for you ([chapter 15.4](tutorial-ai-core-genaihub-provisioning.md)) takes the model name in the request, so switching models needs no new deployment. The next chapters use it. *Added by Claude*

## 16.5 The prompt patterns, one line each

The tutorial runs the same nine prompts in Launchpad, the SDK and Bruno. The texts it pastes in are pages from SAP's 2022 Integrated Report and product reviews; any text of your own works. Fence the input with triple backticks or triple quotes so the model knows where the instruction ends.

- **Summarise:** "Your task is to generate a short summary of a text. Summarize the text below, in at most 30 words." then the text.
- **Question answering:** "Answer the question based on the context below. Keep the answer short and concise. Respond 'Unsure about answer' if not sure." then `Context:` and `Question:`.
- **Sentiment classification:** "What is the sentiment of the following product review? Give your answer as a single word, either 'positive' or 'negative'." then the review.
- **Expansion:** "Expand it into a 500 word blog post" then two or three seed sentences.
- **Tone adjustment:** "Translate the following input to a Corporate language" then the informal text.
- **Spell and grammar check:** "proofread and correct this review:" then the faulty text.
- **Several tasks at once, as JSON:** list the fields wanted (sentiment, anger as boolean, item, brand), say "Format your response as a JSON object with ... as the keys", "use 'unknown' if not present", "as short as possible".
- **Few-shot:** "Your task is to answer in a consistent style." then one completed Child/Grandparent exchange and a second Child line left open. The model continues the pattern; no task is stated.
- **Zero-shot, multi-step:** set a role ("You are a customer service AI assistant"), then numbered steps: extract the sentiment, then write a reply that thanks or apologises based on it, concise and professional, signed `AI customer agent`.

- **With an image** (Launchpad Chat, 16.3): upload a shelf photo and ask it to list products and packaging colours, group by main ingredient, describe the shelf placement strategy, or analyse mascots, colours and typography. Later questions reuse the uploaded image.

## How this chapter was checked

- Rewritten on 8 Dec 2026 as a ready reckoner from the chapter's earlier full copy of SAP's tutorial; the click paths, request names, JSON bodies and parameter ranges are taken from that text, not re-run.
- No SAP AI Core tenant was available in this session, so the Python snippet, the Bruno requests and the Launchpad steps were **not run** here. The SDK config shape matches [chapter 9.2](tutorial-genai-hub-python.md), which was run.
- Dropped on purpose: the long sample texts (SAP Integrated Report pages, reviews), the per-task explanations, and all screenshots.

## Sources and further reading

- SAP Developer Center, [Prompt LLMs in the generative AI hub in SAP AI Core & Launchpad](https://developers.sap.com/tutorials/ai-core-generative-ai) (CC BY 4.0; source in the [sap-tutorials GitHub repo](https://github.com/sap-tutorials/Tutorials/tree/master/tutorials/ai-core-generative-ai)).
- SAP Help, [Models and Scenarios in the Generative AI Hub](https://help.sap.com/docs/ai-launchpad/generative-ai-hub-in-sap-ai-launchpad-e2eb894cbc6445f99784ccd973d2ddee/models-and-scenarios-in-generative-ai-hub#models) and [SAP AI Core Service Plans](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/service-plans).
- SAP Note [3437766](https://me.sap.com/notes/3437766): executable IDs for the generative AI hub models.

Previous: [Tutorial: Set up Generative AI Hub in SAP AI Core](tutorial-ai-core-genaihub-provisioning.md) · Next: [Tutorial: Consumption of GenAI models Using Orchestration(V2) service - A Beginner's Guide](tutorial-ai-core-orchestration-consumption-v2.md)
