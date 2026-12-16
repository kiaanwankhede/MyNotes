# Tutorial: Prompt LLMs in the generative AI hub in SAP AI Core & Launchpad

*Deploy a hosted LLM through the foundation-models scenario in SAP AI Launchpad, then prompt it two ways: in Launchpad's prompt editor and from Python with the generative AI hub SDK. The prompt tasks the tutorial demonstrates are kept as one-line patterns.*

> [!TIP]
> **🧪 Do it hands-on in MyBTP**
> - [Prompt LLMs in the generative AI hub in SAP AI Core & Launchpad](https://kiaanwankhede.github.io/MyBTP/#/practice/item/ai-core-generative-ai): this SAP tutorial as a guided practice, with a check at each step
> - MyBTP is a clickable imitation of the SAP screens: the data, models and SDKs are stand-ins, so results differ from a real SAP AI Core.

> [!NOTE]
> **📍 At a glance**
> - **You will learn:** how an LLM becomes callable in the generative AI hub (scenario, configuration, deployment), and where the same prompting job is done in AI Launchpad and in the Python SDK.
> - **You will build:** one running model deployment, then prompt it from Launchpad and from Python.
> - **Level:** 🟡 Intermediate. You already know what summarisation, classification, few-shot and zero-shot are; this chapter only shows where to do them.
> - **Time:** 20 minutes to read, about an hour to run once.
> - **Builds on:** [chapter 3](sap-ai-core-launchpad.md) (model library, chat, prompt editor), [chapter 5](tutorial-genai-hub-python.md) (SDK setup), [chapter 9](tutorial-ai-core-genaihub-provisioning.md) (extended plan and service key).

**After this chapter you can**

- Go from "the model is in the model library" to "I have a running deployment" in AI Launchpad without guessing which menu comes next.
- Pick the right surface for a task: Launchpad for trying and saving prompts, the SDK for notebooks and apps.
- Reuse the nine prompt patterns the tutorial demonstrates without re-reading the long sample texts.

## 10.1 Before you start

Provisioning is already covered, so this section is only a checklist. Before you start 10.2, make sure you have:

- **An SAP AI Core instance on the `extended` plan** with a service key: entitlement, booster and key creation are in [chapter 9](tutorial-ai-core-genaihub-provisioning.md) (9.1 to 9.3). The generative AI hub is not in the Free or Standard plans.
- **An SAP AI Launchpad subscription** connected to that instance: entitlement and booster are in [chapter 8](tutorial-ai-core-launchpad-provisioning.md) (8.4 to 8.6), and connecting it to AI Core is in [chapter 3.2](sap-ai-core-launchpad.md). Sections 10.3 and 10.4 happen there.
- **For 10.5:** Python with the SDK installed and configured ([chapter 5.2](tutorial-genai-hub-python.md)).

## 10.2 The path from model to prompt

The same four steps happen whichever tool you prompt from. Steps 1 to 3 are done once, in AI Launchpad (10.3). Step 4 is where Launchpad (10.4) and Python (10.5) differ.

```mermaid
flowchart LR
    S["1 Scenario<br/>foundation-models<br/>(already in your resource group)"] --> C["2 Configuration<br/>model name + version,<br/>executable ID"]
    C --> D["3 Deployment<br/>wait for RUNNING"]
    D --> Q["4 Query<br/>Launchpad prompt editor<br/>or Python SDK"]
```

- **1 Scenario.** `foundation-models` is SAP's built-in scenario for hosted LLMs. You check it is there; you never create it.
- **2 Configuration.** Binds the scenario to one model: a name, the scenario version, an **executable ID** and two parameters, `modelName` and `modelVersion`.
  - The executable ID is the provider, for example `azure-openai` for GPT models or `aws-bedrock` for Claude. Others are listed in [SAP Note 3437766](https://me.sap.com/notes/3437766).
  - The model list is on SAP Help: [Models and Scenarios in the Generative AI Hub](https://help.sap.com/docs/ai-launchpad/generative-ai-hub-in-sap-ai-launchpad-e2eb894cbc6445f99784ccd973d2ddee/models-and-scenarios-in-generative-ai-hub#models).
  - `modelVersion` defaults to `latest` when you leave it out.
- **3 Deployment.** A "virtual" deployment, one per model and version. Once its status is `RUNNING`, the model is usable in the generative AI hub and from code.
- **4 Query.** Send a prompt plus parameters. The parameters mean the same in Launchpad and in the SDK:

| Parameter | Range | What it does |
|---|---|---|
| `max_tokens` | 1 upward | Caps the answer length. |
| `temperature` | 0 to 2 | Higher is more random, lower is more deterministic. |
| `frequency_penalty` | -2.0 to 2.0 | Positive values discourage repeating tokens already used often. |
| `presence_penalty` | -2.0 to 2.0 | Positive values discourage any token already used, so new topics come up. |

> [!WARNING]
> **⚠️ Pinned model versions expire.** Each model version has a deprecation date, and a deployment pinned to it stops working that day. Two ways out:
> - **Auto upgrade:** create or patch the configuration with `modelVersion` set to `latest`. Deployments follow whatever SAP supports next.
> - **Manual upgrade:** patch the configuration to the replacement version you chose. It stays there whatever SAP adds.

## 10.3 Deploy an LLM in SAP AI Launchpad

### 10.3.1 Check the foundation-models scenario

- Go to **ML Operations → Scenarios** and confirm **foundation-models** is listed for your AI Core workspace and resource group.

![ML Operations, Scenarios: the foundation-models scenario listed](images/ai-core-generative-ai/images/ail05.png)

### 10.3.2 Create a configuration

- Go to **ML Operations → Configurations** and click **Create**.

![ML Operations, Configurations, with the Create button](images/ai-core-generative-ai/images/ail04.png)

1. Give the configuration a name.
2. Select the **foundation-models** scenario.
3. Choose the scenario version.
4. Choose the **Executable ID** (the provider, see 10.2).

![Create Configuration step 1: name, scenario foundation-models, version and executable ID](images/ai-core-generative-ai/images/ail03.png)

- Under **Input Parameters**, enter the model's name and version. Leave the version empty, or type `latest`, to follow the newest version.

![Create Configuration input parameters: modelName and modelVersion](images/ai-core-generative-ai/images/ail02.png)

- Click **Next → Review → Create**.

### 10.3.3 Create a deployment

- On the new configuration, click **Create Deployment**.

![The configuration page with the Create Deployment button](images/ai-core-generative-ai/images/ail06.png)

- Set the duration to **Standard** and click **Review**, then create.

![Create Deployment: duration Standard, Review button](images/ai-core-generative-ai/images/ail07.png)

- Wait until **Current Status** shows `RUNNING`. The model is now available in the generative AI hub.

![The deployment with Current Status RUNNING](images/ai-core-generative-ai/images/ail08.png)

## 10.4 Prompting in SAP AI Launchpad

<!-- Kept short on purpose (8 Dec 2026, at Hitesh's request): 10.4 and 10.5 are a ready reckoner, one table each, and the prompt tasks in 10.6 are one-liners. No REST or Bruno anywhere in this chapter. When a later pass re-reads SAP's tutorial, add facts as rows or bullets; do not expand these sections back into the tutorial's full walkthrough. -->

| Step | Where | What you do |
|---|---|---|
| Run a prompt | **Generative AI Hub → Prompt Editor** | Give the prompt a name and, optionally, a collection. Open the model panel (the arrow), pick the model, set the parameters from 10.2, type the prompt, **Run**. **Save** keeps prompt and response together. |
| Start over or reopen | Prompt Editor | **Create New** for a blank prompt. **Select** opens a saved one. |
| Manage saved prompts | **Generative AI Hub → Prompt Management** | Click a prompt for its page: versions in the left pane, **Open in Prompt Editor**, **Delete**. Filter by date, collection or model (toggle the filter pane if hidden). Star a prompt for the **Favorites** tab. Multi-select to delete several. |
| Clean up a user's data | **Generative AI Hub → Administration** | Type the user's email and press *Enter*. If data is found, **Delete** removes every prompt that user saved. |
| Prompt with an image | **Generative AI Hub → Chat → Configure** | Tick **Image** under model selection, upload the picture, ask. Follow-up questions in the same chat reuse the image without re-uploading. |

- Prompt Editor, Prompt Management and Chat are explained in depth in [chapter 3.6 to 3.8](sap-ai-core-launchpad.md). This table is only the click path.

## 10.5 Prompting from Python with the generative AI hub SDK

| Step | What you do in Python |
|---|---|
| Install and configure | `pip install "sap-ai-sdk-gen[all]"` (the tutorial's older package name is `generative-ai-hub-sdk[all]`). Put the service key values in `~/.aicore/config.json` (below) or in environment variables ([chapter 5.2](tutorial-genai-hub-python.md)). |
| Get a token | Automatic. The SDK reads the config and fetches the token itself. |
| Deploy the model | Not in code in this tutorial. Do 10.3 once in Launchpad; the SDK finds the running deployment by model name. |
| Query the model | `init_llm("gpt-4", temperature=0.0, max_tokens=256)` then `.invoke(prompt).content` (below). |
| Parameters | Keyword arguments of `init_llm`: `temperature`, `max_tokens` and the others from 10.2. |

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

**SDK query** (the same lines for every task in 10.6; only `prompt` changes):

```python
from gen_ai_hub.proxy.langchain.init_models import init_llm

prompt = "Your task is to generate a short summary of a text. Summarize the text below, in at most 30 words.\n\n<text>"
llm = init_llm("gpt-4", temperature=0.0, max_tokens=256)   # the tutorial also uses "gpt-35-turbo"
print(llm.invoke(prompt).content)
```

> [!TIP]
> **💡 Prefer the orchestration service for new work.** Direct deployments as in 10.3 are one deployment per model. The orchestration deployment that AI Core creates for you ([chapter 9.4](tutorial-ai-core-genaihub-provisioning.md)) takes the model name in the request, so switching models needs no new deployment. The next chapters use it. *Added by Claude*

## 10.6 The prompt patterns, one line each

The tutorial runs the same nine prompts in Launchpad and in Python. The texts it pastes in are pages from SAP's 2022 Integrated Report and product reviews; any text of your own works. Fence the input with triple backticks or triple quotes so the model knows where the instruction ends.

- **Summarise:** "Your task is to generate a short summary of a text. Summarize the text below, in at most 30 words." then the text.
- **Question answering:** "Answer the question based on the context below. Keep the answer short and concise. Respond 'Unsure about answer' if not sure." then `Context:` and `Question:`.
- **Sentiment classification:** "What is the sentiment of the following product review? Give your answer as a single word, either 'positive' or 'negative'." then the review.
- **Expansion:** "Expand it into a 500 word blog post" then two or three seed sentences.
- **Tone adjustment:** "Translate the following input to a Corporate language" then the informal text.
- **Spell and grammar check:** "proofread and correct this review:" then the faulty text.
- **Several tasks at once, as JSON:** list the fields wanted (sentiment, anger as boolean, item, brand), say "Format your response as a JSON object with ... as the keys", "use 'unknown' if not present", "as short as possible".
- **Few-shot:** "Your task is to answer in a consistent style." then one completed Child/Grandparent exchange and a second Child line left open. The model continues the pattern; no task is stated.
- **Zero-shot, multi-step:** set a role ("You are a customer service AI assistant"), then numbered steps: extract the sentiment, then write a reply that thanks or apologises based on it, concise and professional, signed `AI customer agent`.

- **With an image** (Launchpad Chat, 10.4): upload a shelf photo and ask it to list products and packaging colours, group by main ingredient, describe the shelf placement strategy, or analyse mascots, colours and typography. Later questions reuse the uploaded image.

## How this chapter was checked

- Rewritten on 8 Dec 2026 from the chapter's earlier full copy of SAP's tutorial; the click paths, parameter ranges and snippets are taken from that text, not re-run.
- No SAP AI Core tenant was available in this session, so the Python snippet and the Launchpad steps were **not run** here. The SDK config shape matches [chapter 5.2](tutorial-genai-hub-python.md), which was run.
- Left out on purpose: the tutorial's REST and Bruno path (at your request), the long sample texts, the per-task explanations, and the prompt editor and prompt management screenshots. The seven deployment screenshots in 10.3 are the tutorial's own.

## Sources and further reading

- SAP Developer Center, [Prompt LLMs in the generative AI hub in SAP AI Core & Launchpad](https://developers.sap.com/tutorials/ai-core-generative-ai) (CC BY 4.0; source in the [sap-tutorials GitHub repo](https://github.com/sap-tutorials/Tutorials/tree/master/tutorials/ai-core-generative-ai)).
- SAP Help, [Models and Scenarios in the Generative AI Hub](https://help.sap.com/docs/ai-launchpad/generative-ai-hub-in-sap-ai-launchpad-e2eb894cbc6445f99784ccd973d2ddee/models-and-scenarios-in-generative-ai-hub#models) and [SAP AI Core Service Plans](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/service-plans).
- SAP Note [3437766](https://me.sap.com/notes/3437766): executable IDs for the generative AI hub models.

Previous: [Tutorial: Set up Generative AI Hub in SAP AI Core](tutorial-ai-core-genaihub-provisioning.md) · Next: [Tutorial: Orchestration (V2): consume models, enhance responses and add grounding](tutorial-ai-core-orchestration-consumption-v2.md)
