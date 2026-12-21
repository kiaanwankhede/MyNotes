# Choosing a model on SAP: catalogue, versions, cost, speed and fallbacks

*Which models SAP offers and how they reach your code, how to shortlist them, what happens when a version retires, how SAP meters cost, how to stay fast and available under rate limits, and a selection method you can defend in a review.*

## 5.1 How models reach you on SAP

- All model access runs through SAP AI Core's **generative AI hub**, which needs AI Core's **extended** service plan.
- SAP's product page speaks of "more than 60 frontier large language models" behind "a single managed API"; SAP's TechEd release (Oct 2026) says more than 70.
- **Where a model runs** (SAP Help):

| Hosting | Meaning | Examples |
|---|---|---|
| **SAP-hosted** | On SAP's own infrastructure | Mistral, Cohere Command A, SAP-RPT, SAP-ABAP-1, Prior Labs TabPFN |
| **SAP-managed** | SAP's tenant-isolated hyperscaler infrastructure | Cohere Rerank, an NVIDIA embedding model |
| **Remote** | Hosted and run by the provider | OpenAI (via Azure), Anthropic and Amazon (via AWS Bedrock), Google Gemini (via Vertex AI), Perplexity |

**Two ways to call a model**

```mermaid
flowchart LR
    APP["Your code"] -- "orchestration API<br/>(model = a config value)" --> ORCH["One orchestration<br/>deployment"]
    ORCH --> M1["GPT"] & M2["Claude"] & M3["Gemini"] & M4["Mistral"]
    APP -- "native API of one model" --> DEP["A deployment per<br/>model and version<br/>(foundation-models)"]
    DEP --> M5["That one model"]
```

| | **Orchestration** (scenario `orchestration`) | **Direct deployment** (scenario `foundation-models`) |
|---|---|---|
| Switching models | Change a config value; no new deployment | A new configuration and deployment per model and version |
| API | One harmonised API for all providers | Each provider's own API (Azure OpenAI, Bedrock, Vertex AI…) |
| Extra modules | Templates, grounding, filtering, masking, translation, fallbacks | None |
| Batch (cheaper, asynchronous) | Not supported | Supported (EU and US regions) |
| SAP's view | Provider-agnostic; the default for applications | When you need a provider's native features |

- **Executables** identify the provider route: `azure-openai`, `aws-bedrock`, `gcp-vertexai`, `aicore-mistralai`, `aicore-cohere`, `aicore-nvidia`, `aicore-ibm`, `aicore-opensource`, and in SAP's model tables also `aicore-sap`, `prior-labs` and `perplexity-ai`.
- **One resource group** for all generative AI work: SAP Help asks you to use the same one throughout.

## 5.2 What's in the catalogue (December 2026)

SAP's region table (SAP Help, 18 Dec 2026) lists these families; versions change monthly, so treat this as orientation and use the discovery API (5.3) for the truth.

| Route | Families listed |
|---|---|
| `azure-openai` | GPT-4.1, GPT-4o, GPT-5.x, GPT-6.x, o-series reasoning models, embeddings, a realtime model |
| `aws-bedrock` | Anthropic Claude 4.5 to 4.8, Amazon Nova, Amazon Titan embeddings |
| `gcp-vertexai` | Gemini 2.5 to 4.x, Gemini embeddings |
| `aicore-mistralai` | Mistral Large, Medium, Small |
| `aicore-cohere` | Command A Reasoning, Rerank |
| `aicore-sap` | SAP-RPT (tabular predictions), SAP-ABAP-1 |
| `prior-labs` | TabPFN-3.5 Plus (tabular) |
| `perplexity-ai` | Sonar (web search) |

- **Region availability:** *Yes* means the model runs from within that region; *Yes\** means requests may go to another region for load balancing and failover. Check this when data residency matters.
- **Restricted countries:** Anthropic models are not available in a listed set of sanctioned regions.
- **SAP's own models** are specialised, not general chat models: SAP-RPT and TabPFN for predictions on tables (chapter 13), SAP-ABAP-1 for ABAP (chapter 25).

## 5.3 Finding the right model

**In SAP AI Launchpad: the Model Library** (Generative AI Hub → Model Library)

| Mode | What it shows |
|---|---|
| **Catalog** | Every available model, with filters (capabilities, input types, provider), search, and a deprecation icon |
| **Leaderboard** | Benchmark scores per model; sort by any column, for example Chatbot Arena score |
| **Chart** | Two benchmarks or cost against benchmark, as a scatter chart |
| **Model card** | Input types, cost, metrics and properties; your rate limit with *Increase Quota*; *Deploy*, *Use in Prompt*, *Use in Chat* |

- Since Sep 2026 the cost shown is a **token cost factor**, not capacity units.
- *Deploy* from a card needs a deployment role and a resource group; *Use in Chat* needs a running orchestration deployment.

**In code: the model-discovery API**

```text
GET $AI_API_URL/v2/lm/scenarios/foundation-models/models
Headers: Authorization: Bearer <token>, AI-Resource-Group: <group>
```

- Each model returns `executableId`, `model`, `provider` and `versions`, and each version:
  - `capabilities`, `inputTypes`, `contextLength`, `streamingSupported`
  - `cost` (input and output), benchmark `metadata`
  - `isLatest`, `deprecated`, `retirementDate`
- SAP Help calls this endpoint the authoritative source; its own region tables are "best-effort".

**A shortlist in code.** This filters a response of that shape by your needs and ranks by cost for your token pattern, skipping deprecated versions and those retiring within six months:

```python
# model_shortlist.py: filter a model-discovery response by your needs. Run: python model_shortlist.py
from datetime import date

# Same shape as GET /v2/lm/scenarios/foundation-models/models; values are illustrative, not SAP prices
discovery = {"count": 3, "resources": [
    {"executableId": "azure-openai", "model": "gpt-4o-mini", "displayName": "GPT-4o Mini",
     "versions": [{"name": "2024-07-18", "isLatest": True, "deprecated": False, "retirementDate": "",
                   "capabilities": ["text-generation", "image-recognition"], "inputTypes": ["text", "image"],
                   "contextLength": 128000, "streamingSupported": True,
                   "cost": [{"inputCost": "0.00030"}, {"outputCost": "0.00120"}]}]},
    {"executableId": "aicore-mistralai", "model": "mistralai--mistral-small-instruct", "displayName": "Mistral Small",
     "versions": [{"name": "2503", "isLatest": True, "deprecated": False, "retirementDate": "",
                   "capabilities": ["text-generation"], "inputTypes": ["text", "image"],
                   "contextLength": 32000, "streamingSupported": True,
                   "cost": [{"inputCost": "0.00020"}, {"outputCost": "0.00060"}]}]},
    {"executableId": "azure-openai", "model": "gpt-4o", "displayName": "GPT-4o",
     "versions": [{"name": "2024-05-13", "isLatest": False, "deprecated": True, "retirementDate": "2027-01-31",
                   "capabilities": ["text-generation", "image-recognition"], "inputTypes": ["text", "image", "audio"],
                   "contextLength": 128000, "streamingSupported": True,
                   "cost": [{"inputCost": "0.00312"}, {"outputCost": "0.0092"}]},
                  {"name": "2024-08-06", "isLatest": True, "deprecated": False, "retirementDate": "",
                   "capabilities": ["text-generation", "image-recognition"], "inputTypes": ["text", "image", "audio"],
                   "contextLength": 128000, "streamingSupported": True,
                   "cost": [{"inputCost": "0.00250"}, {"outputCost": "0.0100"}]}]},
]}

def cost_of(version: dict, input_tokens: int, output_tokens: int) -> float:
    rates = {key: float(value) for entry in version["cost"] for key, value in entry.items()}
    return input_tokens / 1000 * rates["inputCost"] + output_tokens / 1000 * rates["outputCost"]

def shortlist(needs: dict, today: date, keep_days: int = 180) -> list[tuple]:
    hits = []
    for model in discovery["resources"]:
        for v in model["versions"]:
            retires = date.fromisoformat(v["retirementDate"]) if v["retirementDate"] else None
            if v["deprecated"] or (retires and (retires - today).days < keep_days):
                continue                                   # don't start new work on a model about to go
            if not set(needs["inputs"]) <= set(v["inputTypes"]):
                continue
            if v["contextLength"] < needs["min_context"] or (needs["stream"] and not v["streamingSupported"]):
                continue
            hits.append((round(cost_of(v, *needs["tokens"]), 5), model["displayName"], v["name"], model["executableId"]))
    return sorted(hits)

rag_chat = {"inputs": ["text"], "min_context": 16000, "stream": True, "tokens": (3500, 300)}
invoice_images = {"inputs": ["text", "image"], "min_context": 64000, "stream": False, "tokens": (2000, 400)}
for label, needs in (("RAG chat", rag_chat), ("invoice images", invoice_images)):
    print(label)
    for cost, name, version, executable in shortlist(needs, date(2026, 12, 18)):
        print(f"  {cost:.5f} per request  {name} {version} ({executable})")
```

```output
RAG chat
  0.00088 per request  Mistral Small 2503 (aicore-mistralai)
  0.00141 per request  GPT-4o Mini 2024-07-18 (azure-openai)
  0.01175 per request  GPT-4o 2024-08-06 (azure-openai)
invoice images
  0.00108 per request  GPT-4o Mini 2024-07-18 (azure-openai)
  0.00900 per request  GPT-4o 2024-08-06 (azure-openai)
```

✅ *Verified: run with Python 3.12; output as shown (details at the end). The structure follows SAP's documented response; the cost values are illustrative, and the deprecated GPT-4o version is filtered out as intended.*

## 5.4 Versions and retirement

- **Pinned version** (`modelVersion` set): stable behaviour, but SAP Help warns a deployment pinned to a version **stops working on that version's deprecation date**.
- **`latest`** (the default when you set no version): moves automatically when a version is deprecated, but "model behavior can change from version to version".
- **Upgrading a direct deployment:**
  - *Auto*: a configuration with `modelVersion: latest`, then patch the deployment.
  - *Manual*: a new configuration with the replacement version, then patch.
- In orchestration, `model.version` defaults to `latest` too; pin it when you need repeatable results.
- **Deprecation dates and rates** are published in SAP Note **3437766** (*Availability of Generative AI Models*); SAP recommends marking it as a favourite. Orchestration models and costs are also in SAP Note **3505347**.
- **Governance:** an orchestration deployment can carry an **allow or deny list** of models (`modelFilterList`, `modelFilterListType`), so teams can only use approved models.
- The Python SDK (7.2.0) dropped its hard-coded model lists: new versions of existing models work without an SDK update.

> [!WARNING]
> **Orchestration V1 is gone.** SAP decommissioned orchestration API version 1 in October 2026 (SAP Note 3634540). Code and courses that use `templating_module_config`, `TemplateValue` or `result.orchestration_result` must move to V2 (`prompt_templating`, `placeholder_values`, `result.final_result`).

## 5.5 What it costs

**SAP's metering chain** (SAP Help, *Metering and Pricing for Generative AI*)
1. Model tokens (input and output) are converted to **GenAI tokens**, a virtual unit, at a rate **per model** (SAP Note 3437766).
2. GenAI tokens are converted to **capacity units** (CU), which is what you pay. SAP's example factor: 1.90385 CU per GenAI token.
3. Orchestration modules add their own metering: grounding storage and retrieval, content filtering, data masking.

- Output tokens are usually more expensive than input tokens.
- With foundation models and grounding, AI Core's compute, storage and baseline charges are waived; you pay per token.

```python
# genai_cost.py: SAP's metering formula, with SAP's own worked example. Run: python genai_cost.py
CU_PER_GENAI_TOKEN = 1.90385          # SAP Help example value; your contract may differ

def genai_tokens(input_tokens: int, output_tokens: int, rate_in: float, rate_out: float) -> float:
    """Rates are per 1,000 model tokens, per model (SAP Note 3437766)."""
    return input_tokens / 1000 * rate_in + output_tokens / 1000 * rate_out

def monthly_cu(requests: int, input_tokens: int, output_tokens: int, rate_in: float, rate_out: float,
               module_cu: float = 0.0) -> tuple[float, float]:
    per_request = round(genai_tokens(input_tokens, output_tokens, rate_in, rate_out) * CU_PER_GENAI_TOKEN, 5)
    return per_request, round(requests * per_request + module_cu, 2)

# SAP's example: RAG chat, 25,000 requests a month, 3,500 input and 300 output tokens, fictitious rates
modules = {"grounding storage": 6.2, "grounding retrieval": 30, "content filter": 84, "data masking": 66.1}
print("GenAI tokens per request:", round(genai_tokens(3500, 300, 0.00112, 0.00320), 5))
per_request, model_only = monthly_cu(25_000, 3500, 300, 0.00112, 0.00320)
print(f"model: {per_request} CU per request, {model_only} CU per month")
_, total = monthly_cu(25_000, 3500, 300, 0.00112, 0.00320, module_cu=sum(modules.values()))
print(f"with modules ({sum(modules.values()):.1f} CU): {total} CU per month")

# Same rates, SAP's 'generation' pattern: few input tokens, many output tokens
per_request, month = monthly_cu(2_000, 500, 3500, 0.00112, 0.00320)
print(f"generation pattern: {per_request} CU per request, {month} CU per month")
```

```output
GenAI tokens per request: 0.00488
model: 0.00929 CU per request, 232.25 CU per month
with modules (186.3 CU): 418.55 CU per month
generation pattern: 0.02239 CU per request, 44.78 CU per month
```

✅ *Verified: run with Python 3.12; the first three lines reproduce SAP's published example exactly (details at the end).*

**What the example teaches**
- **Modules can cost almost as much as the model:** in SAP's example they add 186.3 CU to 232.25 CU for the model. Switch on filtering and masking deliberately, not by default.
- **Output-heavy work costs more per request:** the generation pattern costs more than twice as much per request as RAG chat at the same rates.
- **Streaming multiplies filter calls:** content filtering runs per chunk, so 500 characters in 5 chunks means 5 filter calls instead of 1 (SAP Help, *Streaming*).

**SAP's typical patterns** (SAP Help), useful for first estimates:

| Pattern | Input tokens | Output tokens |
|---|---|---|
| RAG chat | 3,500 | 300 |
| Basic chat | 500 | 100 |
| Summarisation | 5,000 | 300 |
| Classification | 3,800 | 10 |
| Generation | 500 | 3,500 |

**Ways to pay less**
- A smaller model that passes your evaluation (5.8): SAP's course calls cost efficiency a main reason to compare models.
- **Prompt caching:** implicit for OpenAI and Gemini in orchestration; explicit `cache_control` breakpoints for Anthropic (up to four) and Amazon Nova (one), V2 only. Responses report `cached_tokens`. SAP Help gives no billing rule for cached tokens.
- **Batch consumption** for non-urgent work: cheaper, retried automatically, but only for direct deployments.
- **Watch the meter:** the BTP cockpit usage dashboard shows GenAI tokens per subaccount, not per application. For per-app costs, log `usage` from each response (an SAP blog shows logging it to a HANA Cloud table).
- **SAP's cost calculator:** `https://ai-core-calculator.cfapps.eu10.hana.ondemand.com/uimodule/index.html`.

## 5.6 Speed, limits and reliability

**Rate limits** (SAP Help, *Rate Limit Management*)
- Limits are **requests per minute, per model, per tenant**, shared by all versions and resource groups, reset each minute.
- Over the limit: HTTP 429 with a `Retry-After` header.
- Check yours with `GET /v2/admin/quota/model` (SAP's example: 78 requests a minute for GPT-5); request more with `POST /v2/admin/quota/requests`.
- SAP's mitigations: exponential backoff with jitter, caching, model fallbacks, separate resource groups.

**Timeouts and retries per call** (orchestration `model` settings)

| Setting | Range | Default | Note |
|---|---|---|---|
| `timeout` | 1–1,200 s | 600 s | For streaming, covers the whole stream |
| `max_retries` | 0–5 | 2 | For streaming, only the initial connection |
| `max_completion_tokens` | — | — | Required for Anthropic models |

- Vertex AI (Gemini) models ignore `timeout` and `max_retries`.
- The Python SDK adds `run_with_retries(...)`: exponential backoff with jitter, honouring `Retry-After`. In 7.6.0 it retries only a 429 that comes without SAP's JSON error body; chapter 8 shows the gap and a small fix.

**Fallbacks** (SAP Help, *Orchestration with Fallbacks*, V2 only)
- Give `config.modules` as a **list**; the first entry has the highest priority.
- **Non-streaming:** falls back on 429, 408, all 5xx, and when a model isn't available in the region. Other errors fail at once.
- **Streaming:** falls back only when the model isn't supported in the region.
- The response lists `intermediate_failures`; when every entry fails you get an `error` list and the last attempt's status code.

```json
{
  "config": {
    "modules": [
      {"prompt_templating": {"prompt": {"template_ref": {"id": "<template id>"}},
                             "model": {"name": "gpt-4o", "version": "2024-08-06"}}},
      {"prompt_templating": {"prompt": {"template_ref": {"id": "<template id>"}},
                             "model": {"name": "mistralai--mistral-small-instruct"}}}
    ]
  },
  "placeholder_values": {"customer_email": "..."}
}
```

```python
# The same in Python: OrchestrationConfig accepts a list of ModuleConfig, tried in order
from gen_ai_hub.orchestration_v2 import (ModuleConfig, OrchestrationConfig, OrchestrationService,
                                         PromptTemplatingModuleConfig, LLMModelDetails, TemplateRef, TemplateRefByID)

prompt = TemplateRef(template_ref=TemplateRefByID(id="<template id>"))
primary = ModuleConfig(prompt_templating=PromptTemplatingModuleConfig(
    prompt=prompt, model=LLMModelDetails(name="gpt-4o", version="2024-08-06", timeout=30, max_retries=1)))
backup = ModuleConfig(prompt_templating=PromptTemplatingModuleConfig(
    prompt=prompt, model=LLMModelDetails(name="mistralai--mistral-small-instruct", timeout=30)))

service = OrchestrationService(config=OrchestrationConfig(modules=[primary, backup]))
result = service.run_with_retries(placeholder_values={"customer_email": "..."}, max_retries=3)
print(result.final_result.choices[0].message.content)
print("answered by:", result.final_result.model, "| retries:", result.retries)
for failure in result.intermediate_failures or []:                     # models that failed before the answer
    print("fallback after:", failure.code, failure.location, "-", failure.message)
```

```output
The email has no text to classify.
answered by: mistralai--mistral-small-instruct | retries: 0
fallback after: 429 LLM Module - Rate limit exceeded for gpt-4o.
```

✅ *Verified: run with `sap-ai-sdk-gen` 7.6.0 against a local stand-in for SAP AI Core, not a real tenant. The stand-in plays the fallback: the first model "fails" with 429 and the second answers; the answer and the failure text are scripted (details at the end).*

*The list-of-modules shape is from SAP Help (whose example also gives each entry its own modules, such as content filtering on the primary only); the Python follows the SDK's API reference (a list of `ModuleConfig`, `run_with_retries`), which has no complete fallback example of its own. A fallback model must pass the same evaluation as the primary, and in SAP's own example the fallback runs without the content filter: decide deliberately whether that is acceptable.*

**Streaming:** better perceived speed for chat; set the chunk size (default 100 characters) with the cost note from 5.5 in mind.

## 5.7 Open-weight and specialised models

| Choice | Why | Watch |
|---|---|---|
| **SAP-hosted models** (Mistral, Cohere Command A) | Requests stay on SAP's infrastructure; often cheaper | SAP's course: Mistral Large produced valid JSON for only 40% of items with a basic prompt (80% with better prompting) |
| **`aicore-opensource`** | Open-source models hosted by SAP, with an OpenAI-compatible API | SAP's current model tables list no models under it; check discovery |
| **SAP-RPT and TabPFN** | Predictions on tables without training (chapter 13) | Not a chat model; the Hugging Face copy of SAP-RPT is for experiments only |
| **SAP-ABAP-1** | ABAP-specific tasks (chapter 25) | Specialised |
| **Your own model** on AI Core | Full control, any open-weight model (chapter 15) | You pay compute, not tokens, and you run it |

- SAP's North Star leaves the choice to the builder, naming cost, efficiency and sovereignty as reasons; SAP-hosted models are the natural first look when data residency is the concern.

## 5.8 A selection method

SAP's C_AIG course (*Selecting a Suitable Model*) gives five reasons to compare models: specialisation, performance, cost efficiency, flexibility, and redundancy. Its experiment runs the same 20-item test set and evaluation harness against several models:

| Model and prompt | Valid JSON | Category | Sentiment | Urgency |
|---|---|---|---|---|
| Llama 3.1 70B, basic | 100 | 83.5 | 30 | 70 |
| Llama 3.1 70B, few-shot | 100 | 84 | 50 | 90 |
| Mistral Large, basic | 40 | 34.5 | 25 | 20 |
| Mistral Large, meta-prompting + few-shot | 80 | 71 | 40 | 75 |
| GPT-4o, basic | 100 | 89 | 35 | 55 |
| GPT-4o, meta-prompting + few-shot | 100 | 91.5 | 60 | 100 |
| Gemini 2.5 Flash, basic | 100 | 91 | 30 | 60 |
| Gemini 2.5 Flash, meta-prompting + few-shot | 100 | 92.5 | 55 | 90 |

- **The lesson:** the prompt matters as much as the model; good prompting lifted every model, and a cheaper model with few-shot examples came close to the best. SAP's summary favours few-shot prompting with an efficient, readily available model.

```mermaid
flowchart TD
    R["1 Requirements: task, input types,<br/>context length, region, streaming, tools"] --> S["2 Shortlist: discovery API or<br/>Model Library (filters, leaderboard)"]
    S --> E["3 Evaluate on your own test set,<br/>same prompt and harness (chapter 12)"]
    E --> O["4 Adapt prompts per model<br/>(prompt optimizer, chapter 4)"]
    O --> C["5 Cost per request and per month<br/>(5.5), rate limits (5.6)"]
    C --> P["6 Pick a primary and a fallback;<br/>pin versions; watch retirement dates"]
```

> [!IMPORTANT]
> **🏭 In production**
> - Keep a short "approved models" list per landscape and enforce it with the orchestration allow list.
> - Put retirement dates in your team calendar; re-run the evaluation on the replacement version before you switch.
> - Log model name, version and token usage with every call, so cost and quality can be traced per model.
>
> *Added by Claude*

## 5.9 Added by Claude, not from the sources

- **Benchmarks shortlist; your data decides.** Leaderboard scores measure general ability; a 20-item test set from your own process says more about your use case than any public score.
- **Price per correct answer, not per token.** A cheaper model that needs two retries or a human fix is not cheaper.
- **Re-evaluate quarterly.** New versions arrive monthly in SAP's catalogue; a model that lost last quarter may win now.

## 5.10 Interview corner

**What interviewers listen for:** orchestration versus direct deployment, version and retirement handling, SAP's cost chain, rate limits and fallbacks, and a measured selection method.

### 🟢 Basic

<details class="qa"><summary>How do you call different LLMs on SAP without changing your code?</summary>

- Through the orchestration service: one API, the model is a configuration value.
- No new deployment per model; modules like templates, filtering and masking work the same for all.
- *Stronger answer:* mention that direct deployments are still needed for provider-native features and batch jobs.

</details>

<details class="qa"><summary>How does SAP meter generative AI?</summary>

- Model tokens convert to GenAI tokens at a per-model rate, then to capacity units.
- Output tokens usually cost more; orchestration modules (grounding, filtering, masking) are metered too.
- *Stronger answer:* quote SAP's example, where modules added 186 CU to 232 CU for the model.

</details>

### 🟡 Intermediate

<details class="qa"><summary>Pinned version or latest: what do you choose?</summary>

- Pinned: repeatable behaviour, but it stops working on the deprecation date.
- Latest: automatic upgrades, but behaviour can change without warning.
- *Stronger answer:* pin in production, track retirement dates from the discovery API, re-evaluate the next version, then switch deliberately.

</details>

<details class="qa"><summary>Your app hits 429 errors at peak. What do you do?</summary>

- Read `Retry-After`; back off with jitter (`run_with_retries` in the SDK).
- Check and raise the quota per model; spread load across resource groups if needed.
- Add a fallback model in the orchestration config.
- *Stronger answer:* cache repeated prompts, and move non-urgent work to batch consumption.

</details>

### 🔴 Senior

<details class="qa"><summary>Design the model strategy for 15 AI features in one company.</summary>

- An approved-model list per tier, enforced with orchestration allow lists.
- Per feature: an evaluation set, a primary and a fallback model, pinned versions, cost per request.
- Central logging of model, version, tokens and template ID; a calendar of retirement dates.
- *Stronger answer:* a quarterly review that re-runs evaluations on new versions and cheaper models, with the prompt optimizer adapting prompts per model.

</details>

> [!TIP]
> **🧩 Design question:** A supplier-email assistant handles 40,000 emails a month (about 1,500 input and 250 output tokens each) and must keep data in the EU. Walk through your shortlist, evaluation, cost estimate and fallback plan.

## Cheat sheet

| Need | Where |
|---|---|
| List models, versions, retirement dates | `GET /v2/lm/scenarios/foundation-models/models` |
| Compare benchmarks and cost | AI Launchpad → Model Library (Leaderboard, Chart) |
| Official rates and dates | SAP Notes 3437766, 3505347 (login) |
| Rate limits | `GET /v2/admin/quota/model` |
| Fallback | `config.modules` as a list (V2) |
| Retries | `timeout`, `max_retries` per model; SDK `run_with_retries` |
| Cost formula | tokens × per-model rate → GenAI tokens × CU factor |
| Restrict models | orchestration `modelFilterList` allow/deny |

## Recap

- SAP offers 60–70+ models through the generative AI hub: remote, SAP-managed or SAP-hosted.
- Orchestration makes the model a config value; direct deployments give native APIs and batch.
- Shortlist with the discovery API or the Model Library; pinned versions stop on their deprecation date.
- Cost runs tokens → GenAI tokens → capacity units, plus module costs; output tokens cost more.
- Rate limits are per model per tenant; use retries, fallbacks and quotas.
- Choose by evaluating on your own data, with good prompts, and price per correct answer.

## Practice

1. Run `model_shortlist.py` with your own needs, for example a 200,000-token context or audio input. Which models remain?
2. Use `genai_cost.py` for the design question's numbers with SAP's example rates; then add data masking at 66.1 CU per 25,000 calls, scaled to 40,000.
3. In AI Launchpad (if you have access), sort the Leaderboard by one benchmark and compare the top three model cards' costs.
4. Write the fallback configuration for your shortlist's top two models.

## How this chapter was checked

- **Read in full on 18 Dec 2026:**
  - SAP Help, SAP AI Core generative AI guide:
    - *Supported Models*; *Models* with *Choose a Model*, *Model Lifecycle*, *Model Availability by Region* and the provider pages; *Foundation Models*
    - *Create a Deployment*, *Create a Deployment for Orchestration*, *Model Restriction*, *Deployment Lifecycle Management*, *Batch Consumption*
    - *Prompt Caching*, *Orchestration with Fallbacks*, *Streaming*, *Templating* (timeouts and retries), *Rate Limit Management*, *Error Handling*
  - SAP Help, *Metering and Pricing for Generative AI* and its parent page
  - SAP Help, SAP AI Launchpad: *Generative AI Hub*, *Model Library*, *Models and Scenarios*, *Chat*, *Create a Prompt*, *Create a Deployment*, *Model Configuration*, and the first page of *What's New* (10 of 137 entries)
  - SAP Cloud SDK for AI (Python) 7.2.0: *Orchestration Service V2* guide, the `gen_ai_hub.orchestration_v2` API reference, release notes, the V1 page (decommissioning notice)
  - SAP Learning (AIG02), *Selecting a Suitable Model*
  - sap.com, *SAP AI services and models* (with FAQ)
  - SAP Community (SAP blog), *Monitor Token Usage with SAP Generative AI Hub* (Jan 2025; uses the old V1 API)
  - Video: SAP Developers, *Good to Know – SAP AI Launchpad Model Library* (1 min, May 2025)
- **Not read:** SAP Note 3437766 (SAP for Me login required); the SAP-RPT, SAP-ABAP and TabPFN provider sub-pages (chapters 13 and 25).
- **Run with Python 3.12:** `model_shortlist.py` (illustrative values in SAP's response shape) and `genai_cost.py` (reproduces SAP's example: 0.00488 GenAI tokens, 232.25 and 418.55 CU).
- **Run against a local stand-in for SAP AI Core (21 Dec 2026):** the fallback block in 5.6 with `sap-ai-sdk-gen` 7.6.0, with three labelled prints added to show the retries and the fallback.
  - The request the SDK sent had `config.modules` as a list of two entries, in the order given, matching the JSON in 5.6. The backup got the defaults `version: latest` and `max_retries: 2`.
  - The stand-in made the first model fail with 429 and answered with the second; that failure and the answer are scripted. The real fallback runs inside SAP's orchestration service.
- **Corrected on 21 Dec 2026:** `run_with_retries` retries only a 429 without SAP's JSON error body (found in chapter 8), not "429 and server errors" as this chapter first said.
- **Not run against SAP AI Core:** the discovery, fallback and SDK calls (no tenant here).
- **Differences in SAP's pages, handled above:** two discovery-response examples with different field types; executable lists that don't match across pages; a prompt-caching statement contradicted by its child page; "deprecated" versus "retirement date" not defined apart.

## Sources and further reading

**SAP Help: SAP AI Core**
- *Supported Models*: https://help.sap.com/docs/sap-ai-core/generative-ai/supported-models
- *Models*: https://help.sap.com/docs/sap-ai-core/generative-ai/models
- *Foundation Models*: https://help.sap.com/docs/sap-ai-core/generative-ai/foundation-models
- *Metering and Pricing for Generative AI*: https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/metering-and-pricing-for-generative-ai
- *Prompt Caching*: https://help.sap.com/docs/sap-ai-core/generative-ai/prompt-caching
- *Orchestration with Fallbacks*: https://help.sap.com/docs/sap-ai-core/generative-ai/orchestration-with-fallbacks
- *Streaming*: https://help.sap.com/docs/sap-ai-core/generative-ai/streaming
- *Rate Limit Management*: https://help.sap.com/docs/sap-ai-core/generative-ai/rate-limit-management
- SAP AI Core cost calculator: https://ai-core-calculator.cfapps.eu10.hana.ondemand.com/uimodule/index.html

**SAP Help: SAP AI Launchpad**
- *Model Library*: https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/model-library
- *Generative AI Hub*: https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/generative-ai-hub

**SDK, course, SAP**
- SAP Cloud SDK for AI (Python), *Orchestration Service V2*: https://help.sap.com/doc/generative-ai-hub-sdk/CLOUD/en-US/_reference/orchestration-service2.html
- API reference, `gen_ai_hub.orchestration_v2`: https://help.sap.com/doc/generative-ai-hub-sdk/CLOUD/en-US/_api_doc/gen_ai_hub.orchestration_v2.html
- SAP Learning (AIG02), *Selecting a Suitable Model*: https://learning.sap.com/courses/solve-your-business-problems-using-prompts-and-llms-in-sap-generative-ai-hub/selecting-a-suitable-large-language-model
- SAP, *SAP AI services and models*: https://www.sap.com/products/artificial-intelligence/ai-models.html
- SAP Community (SAP blog), *Monitor Token Usage with SAP Generative AI Hub*: https://community.sap.com/t5/technology-blog-posts-by-sap/monitor-token-usage-with-sap-generative-ai-hub/ba-p/13979768
- SAP Developers (YouTube), *Good to Know – SAP AI Launchpad Model Library*: https://www.youtube.com/watch?v=x4GIRvex8CA

**Watch**
- *Good to Know – SAP AI Launchpad Model Library* (1 min): filtering the catalogue and deploying from a model card.

Previous: [Prompt templates and SAP's prompt registry](prompt-templates-registry.md) · Next: [SAP AI Core and AI Launchpad](ai-core-launchpad.md)
