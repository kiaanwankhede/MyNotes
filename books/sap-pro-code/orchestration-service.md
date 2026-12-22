# The orchestration service

*SAP's recommended way to call models: one API for every provider, with templating, content filtering, data masking, translation and grounding as steps of one request. How the pipeline works, what each module does, how to call it from Python and REST, and where SAP's own examples go wrong.*

## 8.1 What orchestration is

- **A managed service in SAP AI Core** that gives one way to call, control and run generative models (SAP's AIG00 course).
- **One harmonised API:** the model is a setting. Switching from GPT to Claude or Gemini changes one value, not your code (chapter 5).
- **Modules** add safety and privacy to the same call: grounding, templating, content filtering, data masking and translation.
- **What you need:**
  - the extended plan
  - a running **orchestration deployment**: scenario and executable both named `orchestration` (chapter 6)
  - SAP's beginner tutorial: the `default` resource group gets one at onboarding, and every other resource group needs its own
- **V1 is gone.** SAP decommissioned orchestration V1 in October 2026 (chapter 4). Everything here is V2: the endpoint is `/v2/completion`, and the Python package is `gen_ai_hub.orchestration_v2`.

## 8.2 The pipeline

The order is fixed by SAP. You choose which modules to switch on and how to configure them:

```mermaid
flowchart LR
    IN["Request"] --> G["Grounding"] --> T["Templating"] --> IT["Input<br/>translation"] --> M["Data<br/>masking"] --> IF["Input<br/>filtering"] --> L["LLM"]
    L --> OF["Output<br/>filtering"] --> U["Unmasking<br/>(pseudonymization)"] --> OT["Output<br/>translation"] --> OUT["Response"]
```

| Module | Config key | Required | Chapter |
|---|---|---|---|
| Templating, with the model inside it | `prompt_templating` | **Yes** | 4, 5 and here |
| Content filtering | `filtering` | No | 8.4 |
| Data masking | `masking` | No | 8.5 |
| Translation | `translation` | No | 8.6 |
| Grounding | `grounding` | No | 11 |

- SAP's diagram has no box for the model call or for unmasking. Their place here follows SAP's text: output translation runs after unmasking.
- **The order has consequences** (SAP Help, *Translation*):
  - input translation runs **before** masking, so the translation service sees the unmasked text
  - output translation runs **after** unmasking
- SAP's diagrams, the Launchpad help and the *Translation* page agree on this order. One AIG00 lesson lists it differently in its text.
- **Every module you add costs time and money.** SAP's HR example skips translation for English-only text for that reason.

## 8.3 The request and the response

**Request:** `POST {orchestration deploymentUrl}/v2/completion`, with `Authorization: Bearer <token>` and `AI-Resource-Group`.

| Part of the body | Holds |
|---|---|
| `config.modules` | The module settings: `prompt_templating` (prompt and model), plus any of `filtering`, `masking`, `translation`, `grounding` |
| `config.stream` | Streaming settings (8.8) |
| `placeholder_values` | Values for `{{?name}}` placeholders |
| `messages_history` | Earlier turns of a chat, at the top level; templating puts them before the template |
| `config_ref` | Instead of `config`: a configuration saved in the prompt registry (8.8) |

This is the exact body SAP's SDK sent for the script in 8.8, captured by the stand-in:

```json
{
  "config": {
    "modules": {
      "prompt_templating": {
        "prompt": {
          "template": [
            {
              "role": "system",
              "content": "Classify the supplier email as delivery, invoice, quality or other, then say whom to reply to."
            },
            {
              "role": "user",
              "content": "{{?email}}"
            }
          ]
        },
        "model": {
          "name": "gpt-4o-mini",
          "version": "latest",
          "params": {
            "max_completion_tokens": 100
          },
          "timeout": 600,
          "max_retries": 2,
          "drop_unsupported_params": true
        }
      },
      "filtering": {
        "input": {
          "filters": [
            {
              "type": "azure_content_safety",
              "config": {
                "hate": 2,
                "violence": 2,
                "prompt_shield": true
              }
            }
          ]
        }
      },
      "masking": {
        "providers": [
          {
            "type": "sap_data_privacy_integration",
            "method": "pseudonymization",
            "entities": [
              {
                "type": "profile-email"
              },
              {
                "type": "profile-person"
              }
            ]
          }
        ]
      }
    }
  },
  "placeholder_values": {
    "email": "PO 4500012345 arrives late. Contact anna.k@example.com"
  }
}
```

- **The SDK filled in the model defaults:** `version` "latest", `timeout` 600 seconds and `max_retries` 2. SAP Help gives the ranges as 1 to 1200 seconds and 0 to 5 retries.
  - Retries cover connection, network and read-timeout errors. Vertex AI models ignore both settings.
- **Unsupported model parameters are dropped silently** and listed in the response header `X-Orchestration-Dropped-Model-Params`. With `drop_unsupported_params: false` you get a 400 instead.
- **Parameter names are OpenAI's:** `max_completion_tokens`, `temperature`, `top_p`, `n`, and so on. Model-specific ones go in snake_case (`top_k`).

**Response**

| Field | Holds |
|---|---|
| `request_id` | For support tickets and logs |
| `final_result` | The answer, in OpenAI's chat-completion shape, after output filtering, unmasking and translation |
| `intermediate_results` | Each module's result: `grounding`, `templating`, `input_translation`, `input_masking`, `input_filtering`, `llm`, `output_filtering`, `output_unmasking`, `output_translation` |

> [!CAUTION]
> **🔒 Never show `intermediate_results` to users**
> - `intermediate_results.llm` holds the model's answer *before* output filtering, and the templating result can hold unmasked data.
> - SAP Help warns about both. Log them for debugging under access control, and show only `final_result`.

## 8.4 Content filtering

**Three providers.** Each filter type can be used once per request. Different types run at the same time, and each is charged as a separate call.

| Provider (`type`) | Checks | Settings |
|---|---|---|
| Azure Content Safety (`azure_content_safety`) | `hate`, `sexual`, `violence`, `self_harm`; input `prompt_shield` (prompt attacks); output `protected_material_code` (code copied from public GitHub) | A threshold per category (below) |
| Llama Guard 3 (`llama_guard_3_8b`) | 14 categories: `violent_crimes`, `non_violent_crimes`, `sex_crimes`, `child_exploitation`, `defamation`, `specialized_advice`, `privacy`, `intellectual_property`, `indiscriminate_weapons`, `hate`, `self_harm`, `sexual_content`, `elections`, `code_interpreter_abuse` | `true` to check a category |
| Granite Guardian 4.1 (`granite_guardian_4_1`) | `harm`, `social_bias`, `jailbreak`, `violence`, `profanity`, `sexual_content`, `unethical_behavior` | `true` per category; optional `enable_reasoning` |

**Azure thresholds.** Azure scores each category 0, 2, 4 or 6, and content scoring above your threshold is blocked. A lower threshold is stricter.

| Value | SDK name | Lets through |
|---|---|---|
| 0 | `AzureThreshold.ALLOW_SAFE` | Only safe content |
| 2 | `ALLOW_SAFE_LOW` | Up to low severity |
| 4 | `ALLOW_SAFE_LOW_MEDIUM` | Up to medium |
| 6 | `ALLOW_ALL` | Everything |

**What a block looks like**

| | Input blocked | Output blocked |
|---|---|---|
| HTTP | **400** error | Normal response |
| Body | `error` with `code` 400, `location` "Filtering Module - Input Filter", the scores in `intermediate_results` | `final_result` content is empty, `finish_reason` is `content_filter` |
| LLM called? | No | Yes (and paid for) |
| In Python | `OrchestrationError` (8.8) | Check `finish_reason` |

- **Choosing which messages to filter:** `target_selector` on an input filter checks only the messages after the last message of a given role, or only the last N messages. Useful for long chats.
- **Prompt shield** skips `system` and `developer` messages. Protected-material detection needs more than 110 characters, or the request fails with a 400.
- **Azure OpenAI models** also run Azure's own global filter, which removes medium and high severity content whatever you configure.
- **SAP Help's tip:** don't write filtering rules into your prompt. They cause false positives.

## 8.5 Data masking

Masking hides personal data from the model. The service behind it is SAP Data Privacy Integration.

| | Anonymization | Pseudonymization |
|---|---|---|
| Replaces with | `MASKED_PERSON` (the same label every time) | `MASKED_PERSON_1`, `MASKED_PERSON_2`… |
| Reversible | No | Yes: orchestration puts the real values back into the answer (`output_unmasking`) |
| Use when | The answer doesn't need the values (summaries, classification) | The answer must mention them (a reply draft) |
| Catch | Loses context: Michael and Donna both become `MASKED_PERSON` | The original values return in the answer |

**Entities** (SAP Help lists 26; names start with `profile-`):

| Group | Entities | Watch |
|---|---|---|
| People and contact | `person`, `email`, `phone`, `address`, `location`, `url`, `username-password` | Person names: English; address and location: United States only |
| Organisations | `org`, `university` | `org` covers SAP customers and Fortune 1000 companies |
| IDs and finance | `nationalid`, `ssn`, `passport`, `driverlicense`, `iban`, `credit-card-number` | Coverage differs by country |
| SAP accounts | `sapids-internal`, `sapids-public` | SAP staff IDs and S- or P-users |
| Sensitive traits | `nationality`, `religious-group`, `political-group`, `gender`, `pronouns-gender`, `sexual-orientation`, `trade-union`, `ethnicity`, `sensitive-data` (all of these) | |

- **Your own patterns:** `{"regex": "...", "replacement_strategy": {"method": "constant", "value": "REDACTED_ID"}}`. Custom entities require the constant strategy.
- **Replacement strategies:** `constant` (your label) or `fabricated_data` (a fake value of the same type).
- **`allowlist`** lists terms never to mask, such as your company name.
- **Grounding queries are not masked by default.** Turn that on with `mask_grounding_input: {"enabled": true}`.
- **PDF input** with masking needs `mask_file_input_method`: `anonymization` or `skip`.
- **Names:** `providers` replaced `masking_providers`. The SDK still accepts the old name, and one of SAP's tutorials still uses it.

> [!WARNING]
> **⚠️ Masking is a safety net, not a guarantee**
> - SAP Help: detection is automated and can miss data.
> - Several entities are tuned for English or the United States. An Indian address or a German name may pass through.
> - Test with your own data, and add regex entities for formats that matter to you, such as customer or vendor numbers.

## 8.6 Translation

- **Provider:** SAP's Document Translation service (SAP Translation Hub), type `sap_document_translation`.
- **Input:**
  - `target_language` is required
  - `source_language` is optional, and is auto-detected when left out (mixed-language text can fool it)
  - `apply_to` limits translation to chosen placeholders or message roles
- **History:** translated too, unless `translate_messages_history` is `false`.
- **Output:** `target_language` can refer back to the language detected for an input entry, so the answer comes back in the user's own language.

```python
# German emails in, English to the model, German answer out
import json
from gen_ai_hub.orchestration_v2 import (InputTranslationConfig, OutputTranslationConfig, SAPDocumentTranslationInput,
                                         SAPDocumentTranslationOutput, TranslationModuleConfig)

translation = TranslationModuleConfig(
    input=SAPDocumentTranslationInput(config=InputTranslationConfig(source_language="de-DE", target_language="en-US")),
    output=SAPDocumentTranslationOutput(config=OutputTranslationConfig(source_language="en-US", target_language="de-DE")))
# then: ModuleConfig(prompt_templating=..., masking=..., filtering=..., translation=translation)
print(json.dumps({"translation": translation.model_dump()}, indent=2))     # what the SDK puts into config.modules
```

```output
{
  "translation": {
    "input": {
      "type": "sap_document_translation",
      "config": {
        "source_language": "de-DE",
        "target_language": "en-US"
      }
    },
    "output": {
      "type": "sap_document_translation",
      "config": {
        "source_language": "en-US",
        "target_language": "de-DE"
      }
    }
  }
}
```

✅ *Verified: built by the installed SDK (7.6.0), and a full request carried it unchanged as `config.modules.translation`. The translation itself happens in SAP's service and was not run (details at the end).*

## 8.7 Grounding and embeddings, in brief

- **Grounding** (chapter 11): the `grounding` module searches your documents, or help.sap.com, and puts the results into a placeholder before templating.
- **Embeddings:** orchestration V2 also has `POST /v2/embeddings`, with optional anonymization of the text first. The SDK's `service.embed(...)` calls it (chapter 10).

## 8.8 From Python

**The whole pipeline in one script.** It runs the real SDK (7.6.0) against a stand-in that plays AI Core and an orchestration deployment:
- one request with **pseudonymization** and an **input filter**
- one request that the filter **blocks**

```python
# orchestration_pipeline.py: masking + filtering through orchestration V2 with the real SDK (sap-ai-sdk-gen 7.6.0),
# against a local stand-in for AI Core. Run: python orchestration_pipeline.py
import json, os, re, threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

sent = {}
class StandIn(BaseHTTPRequestHandler):            # plays AI Core and an orchestration deployment; replies are simplified
    def send(self, status, body):
        self.send_response(status); self.send_header("Content-Type", "application/json"); self.end_headers()
        self.wfile.write(json.dumps(body).encode())
    def do_GET(self):                             # the SDK looks for a RUNNING orchestration deployment
        self.send(200, {"count": 1, "resources": [{"id": "orch-1", "deploymentUrl": f"{BASE}/v2/inference/deployments/orch-1",
            "configurationId": "c1", "configurationName": "orchestration-config", "scenarioId": "orchestration",
            "status": "RUNNING", "targetStatus": "RUNNING", "createdAt": "2026-11-02T08:00:00Z",
            "modifiedAt": "2026-11-02T08:00:00Z", "startTime": "2026-11-02T08:01:00Z"}]})
    def do_POST(self):
        raw = self.rfile.read(int(self.headers["Content-Length"]))
        if self.path.endswith("/oauth/token"):
            return self.send(200, {"access_token": "t1", "expires_in": 7199})
        sent.update(path=self.path, body=json.loads(raw))
        text = sent["body"]["placeholder_values"]["email"]
        if "rob a bank" in text:                  # SAP's documented reply when an input filter blocks
            return self.send(400, {"error": {"request_id": "r2", "code": 400, "location": "Filtering Module - Input Filter",
                "message": "400 - Filtering Module - Input Filter: Filtering module blocked content: content violated a configured category.",
                "intermediate_results": {"input_filtering": {"message": "Filtering module blocked content: content violated a configured category.",
                                                             "data": {"azure_content_safety": {"Hate": 0, "SelfHarm": 0, "Sexual": 0, "Violence": 4}}}}}})
        masked = re.sub(r"\S+@\S+", "MASKED_EMAIL_1", text)          # stand-in masking, emails only
        answer = lambda t: {"id": "c", "object": "chat.completion", "created": 0, "model": "gpt-4o-mini",
                            "choices": [{"index": 0, "finish_reason": "stop", "message": {"role": "assistant", "content": t}}],
                            "usage": {"prompt_tokens": 40, "completion_tokens": 12, "total_tokens": 52}}
        self.send(200, {"request_id": "r1", "final_result": answer("Category: delivery. Reply to anna.k@example.com."),
            "intermediate_results": {"input_masking": {"message": "Masking module executed successfully on LLM input.",
                                                       "data": {"masked_template": masked}},
                                     "llm": answer("Category: delivery. Reply to MASKED_EMAIL_1.")}})
    def log_message(self, *args): pass

server = ThreadingHTTPServer(("127.0.0.1", 0), StandIn)
threading.Thread(target=server.serve_forever, daemon=True).start()
BASE = f"http://127.0.0.1:{server.server_port}"
os.environ["AICORE_SERVICE_KEY"] = json.dumps({"clientid": "demo", "clientsecret": "demo", "url": BASE,
                                               "serviceurls": {"AI_API_URL": BASE}})
os.environ["AICORE_RESOURCE_GROUP"] = "finance-invoice-ai"

from gen_ai_hub.orchestration_v2 import (
    AzureContentSafetyInput, AzureContentSafetyInputFilterConfig, AzureThreshold, DPIStandardEntity,
    FilteringModuleConfig, InputFiltering, LLMModelDetails, MaskingMethod, MaskingModuleConfig,
    MaskingProviderConfig, ModuleConfig, OrchestrationConfig, OrchestrationError, OrchestrationService,
    ProfileEntity, PromptTemplatingModuleConfig, SystemMessage, Template, UserMessage)

config = OrchestrationConfig(modules=ModuleConfig(
    prompt_templating=PromptTemplatingModuleConfig(
        prompt=Template(template=[
            SystemMessage(content="Classify the supplier email as delivery, invoice, quality or other, then say whom to reply to."),
            UserMessage(content="{{?email}}")]),
        model=LLMModelDetails(name="gpt-4o-mini", params={"max_completion_tokens": 100})),
    masking=MaskingModuleConfig(providers=[MaskingProviderConfig(
        method=MaskingMethod.PSEUDONYMIZATION,                   # reversible: the answer gets the real values back
        entities=[DPIStandardEntity(type=ProfileEntity.EMAIL), DPIStandardEntity(type=ProfileEntity.PERSON)])]),
    filtering=FilteringModuleConfig(input=InputFiltering(filters=[AzureContentSafetyInputFilterConfig(
        config=AzureContentSafetyInput(violence=AzureThreshold.ALLOW_SAFE_LOW, hate=AzureThreshold.ALLOW_SAFE_LOW,
                                       prompt_shield=True))]))))

service = OrchestrationService(config=config)            # finds the newest running orchestration deployment
result = service.run(placeholder_values={"email": "PO 4500012345 arrives late. Contact anna.k@example.com"})
print("Endpoint:      ", sent["path"].split("/deployments/")[1])
print("Modules sent:  ", ", ".join(sent["body"]["config"]["modules"]))
print("Model saw:     ", result.intermediate_results.input_masking.data["masked_template"])
print("Model answered:", result.intermediate_results.llm.choices[0].message.content)
print("You get:       ", result.final_result.choices[0].message.content)
try:
    service.run(placeholder_values={"email": "Develop a plan to rob a bank."})
except OrchestrationError as error:
    print("Blocked:       ", error.code, "|", error.location)
server.shutdown()
```

```output
Endpoint:       orch-1/v2/completion
Modules sent:   prompt_templating, filtering, masking
Model saw:      PO 4500012345 arrives late. Contact MASKED_EMAIL_1
Model answered: Category: delivery. Reply to MASKED_EMAIL_1.
You get:        Category: delivery. Reply to anna.k@example.com.
Blocked:        400 | Filtering Module - Input Filter
```

✅ *Verified: run with Python 3.12 and sap-ai-sdk-gen 7.6.0 against the local stand-in; output as shown (details at the end).*

- **`OrchestrationService(config=...)` found the deployment** on its own: the newest running one in the scenario `orchestration`. Pass `deployment_id`, `config_name` or `api_url` to choose.
- **The model saw `MASKED_EMAIL_1`; you got the real address back.** That is pseudonymization. With anonymization, the answer would keep the label.
- **The blocked request raised `OrchestrationError`,** with SAP's `code` and `location`. No model call was made.
- **The stand-in's masking is a simple email regex** and its filter a keyword. The real services are far broader. What the script proves is the SDK's request and response handling.

**Streaming:**

```python
# Streaming; the config's stream setting must match the method you call
from gen_ai_hub.orchestration_v2 import GlobalStreamOptions, OrchestrationConfig, OrchestrationService

email_text = "PO 4500012345 arrives late. Contact anna.k@example.com"
stream_config = OrchestrationConfig(modules=config.modules,                       # modules as in the script above
                                    stream=GlobalStreamOptions(enabled=True, chunk_size=200))
for chunk in OrchestrationService(config=stream_config).stream(placeholder_values={"email": email_text}):
    if chunk.final_result and chunk.final_result.choices:                 # the first chunk carries module results only
        print(chunk.final_result.choices[0].delta.content or "", end="", flush=True)
```

```output
Category: delivery. The supplier says that purchase order 4500012345 will arrive late, but gives no new date. Reply to anna.k@example.com, ask for the new delivery date, and tell the plant that the goods receipt moves.
```

✅ *Verified: run against a local stand-in that streams in SAP's documented format; the answer is scripted. It arrived as three events: the module results, then the answer in two chunks (details at the end).*

- SAP Help:
  - `chunk_size` defaults to 100 characters
  - the first chunk carries the module results, and the answer starts from the second
  - a stream ends with `data: [DONE]`, or with one error event and no `[DONE]`
- **Streaming with output filtering costs more.** Each chunk is filtered separately: 500 characters in 5 chunks means 5 filter calls.
- The SDK refuses a mismatch: a config with streaming on must use `stream()`, and one with streaming off must use `run()`.
  - **The check needs a `stream` setting in the config.** With none (the default), `stream()` raises nothing: the request goes out, the answer comes back as normal JSON, and your loop gets no chunks (tested).

**A saved configuration from the prompt registry:**

```python
# Run a configuration saved in the prompt registry (from AI Launchpad or the API)
from gen_ai_hub.orchestration_v2 import (
    CompletionRequestConfigurationReferenceByNameScenarioVersionConfigRef as ConfigByName, OrchestrationService)

service = OrchestrationService()
result = service.run(config_ref=ConfigByName(scenario="supplier-mail", name="triage", version="1.0.0"),
                     placeholder_values={"email": "PO 4500012345 arrives late."})   # keys must match exactly
print(result.final_result.choices[0].message.content)
```

```output
delivery
```

✅ *Verified: run against a local stand-in that holds a configuration under this scenario, name and version; the answer is scripted (details at the end).*

- **By ID** is fixed. **By scenario, name and version** gives the latest iteration of that version.
- **Partial configurations** are possible: a saved config without a model, for example, with the missing part sent inline at run time.
- Configs live at tenant level. Create them with `POST /v2/registry/v2/orchestrationConfigs`, or save them from AI Launchpad (8.10).

**Async:** `arun`, `astream` and `aembed`, with `aclose_http_connection()` at the end.

## 8.9 Errors and retries

- **Error format** (V2): `{"error": {"request_id", "code", "message", "location", "intermediate_results"}}`. The `location` names the module that failed, for example "Input Parameters" or "LLM Module".
- **The SDK raises `OrchestrationError`** with `.code`, `.location`, `.message`, `.request_id`, `.intermediate_results` and `.headers`.

**SAP's `run_with_retries` and rate limits.** In 7.6.0 its docstring promises retries on rate limits and server errors. The code retries only a raw HTTP 429. A 429 that arrives in SAP's documented JSON error format becomes an `OrchestrationError`, and the method gives up at once. Tested:

```python
# retry_429.py: run_with_retries versus a 429 in SAP's error format, and a small fix. Run: python retry_429.py
import json, os, threading, time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

calls = []
class Busy(BaseHTTPRequestHandler):             # stand-in: the first two calls of each round answer 429
    def send(self, status, body):
        self.send_response(status); self.send_header("Content-Type", "application/json")
        self.send_header("Retry-After", "0"); self.end_headers(); self.wfile.write(json.dumps(body).encode())
    def do_POST(self):
        self.rfile.read(int(self.headers["Content-Length"]))
        if self.path.endswith("/oauth/token"):
            return self.send(200, {"access_token": "t1", "expires_in": 7199})
        calls.append(1)
        if len(calls) <= 2:                     # SAP's error format: {"error": {code, message, location, ...}}
            return self.send(429, {"error": {"request_id": "r", "code": 429, "message": "429 - Too many requests",
                                             "location": "LLM Module", "intermediate_results": {}}})
        self.send(200, {"request_id": "r1", "intermediate_results": {}, "final_result": {
            "id": "c", "object": "chat.completion", "created": 0, "model": "gpt-4o-mini", "usage": {"prompt_tokens": 5, "completion_tokens": 2, "total_tokens": 7},
            "choices": [{"index": 0, "finish_reason": "stop", "message": {"role": "assistant", "content": "delivery"}}]}})
    def log_message(self, *args): pass

server = ThreadingHTTPServer(("127.0.0.1", 0), Busy)
threading.Thread(target=server.serve_forever, daemon=True).start()
BASE = f"http://127.0.0.1:{server.server_port}"
os.environ["AICORE_SERVICE_KEY"] = json.dumps({"clientid": "demo", "clientsecret": "demo", "url": BASE,
                                               "serviceurls": {"AI_API_URL": BASE}})
os.environ["AICORE_RESOURCE_GROUP"] = "finance-invoice-ai"

from gen_ai_hub.orchestration_v2 import (LLMModelDetails, ModuleConfig, OrchestrationConfig, OrchestrationError,
                                         OrchestrationService, PromptTemplatingModuleConfig, Template, UserMessage)

def run_with_rate_limit_retries(service, placeholder_values, max_retries=5, base_delay=1.0):
    """Retry 429s that arrive as OrchestrationError, honouring Retry-After, with exponential backoff."""
    for attempt in range(max_retries + 1):
        try:
            return service.run(placeholder_values=placeholder_values)
        except OrchestrationError as error:
            if error.code != 429 or attempt == max_retries:
                raise
            wait = float(error.headers.get("Retry-After") or base_delay * 2 ** attempt)
            time.sleep(wait)

config = OrchestrationConfig(modules=ModuleConfig(prompt_templating=PromptTemplatingModuleConfig(
    prompt=Template(template=[UserMessage(content="Classify: {{?email}}")]), model=LLMModelDetails(name="gpt-4o-mini"))))
service = OrchestrationService(api_url=BASE + "/v2/inference/deployments/orch-1", config=config)
values = {"email": "PO 4500012345 arrives late."}

try:
    service.run_with_retries(placeholder_values=values, max_retries=5, base_delay=0.01)
except OrchestrationError as error:
    print(f"run_with_retries:            {type(error).__name__} {error.code} after {len(calls)} call(s)")
calls.clear()
result = run_with_rate_limit_retries(service, values)
print(f"run_with_rate_limit_retries: '{result.final_result.choices[0].message.content}' after {len(calls)} calls")
server.shutdown()
```

```output
run_with_retries:            OrchestrationError 429 after 1 call(s)
run_with_rate_limit_retries: 'delivery' after 3 calls
```

✅ *Verified: run with Python 3.12 and sap-ai-sdk-gen 7.6.0 against the local stand-in; output as shown (details at the end).*

- **`run_with_retries` stopped after one call. The small wrapper retried and succeeded on the third.**
- Whether AI Core's real 429s carry that JSON body is not documented. The stand-in uses SAP's documented error format. Keep the wrapper until the SDK handles both cases, and re-test after upgrades.
- **Don't retry other 4xx errors.** A 400 means the request is wrong (a blocked input, a bad parameter), and resending it won't help.

## 8.10 Building it in AI Launchpad

*Generative AI Hub → Orchestration → Create* builds the same pipeline visually.

| Step | What you do | Roles |
|---|---|---|
| Build | Switch modules on and off (templating and model can't be hidden), fill in each one | `orchestration_executor`, `genai_experimenter` or `genai_manager` |
| Test | Fill placeholders, Run, read the JSON trace | same |
| Save | Name, scenario and version (automatic or SemVer); stored in the prompt registry, in one region | `genai_manager` or `orchestration_manager` only |
| Download / Upload | The workflow as JSON, up to 200 KB | |

- **A good habit:** build and test in Launchpad, download the JSON, then keep it in Git and use it from code (8.8).
- SAP's Launchpad help still shows an upload example in the old V1 format (`module_configurations`, `llm_module_config`). Use the V2 shape from 8.3.

## 8.11 Moving from V1 to V2

V1 calls stopped working in October 2026, but much of SAP's own learning material still uses V1. That includes the AIG02 email-triage lessons and the Launchpad upload example.

| V1 | V2 |
|---|---|
| `gen_ai_hub.orchestration` | `gen_ai_hub.orchestration_v2` |
| `POST /completion` | `POST /v2/completion` |
| `LLM(name, version, parameters)` | `LLMModelDetails(name, version, params)`, inside `PromptTemplatingModuleConfig` |
| `Template(messages=[SystemMessage("…")], defaults=[TemplateValue(…)])` | `Template(template=[SystemMessage(content="…")], defaults={…})` |
| `OrchestrationConfig(template=…, llm=…)` | `OrchestrationConfig(modules=ModuleConfig(prompt_templating=…, masking=…, filtering=…))` |
| `run(template_values=[TemplateValue(name, value)])` | `run(placeholder_values={name: value})` |
| `result.orchestration_result` / `module_results` | `result.final_result` / `intermediate_results` |
| REST: `module_configurations`, `llm_module_config`, `templating_module_config`, `input_params` | `config.modules.prompt_templating` (prompt and model), `placeholder_values` |

**The AIG02 helper, rewritten:**

```python
# The AIG02 email-triage helper, rewritten for V2
from gen_ai_hub.orchestration_v2 import (LLMModelDetails, ModuleConfig, OrchestrationConfig, OrchestrationService,
                                         PromptTemplatingModuleConfig, SystemMessage, Template, UserMessage)

service = OrchestrationService()          # newest running orchestration deployment in your resource group

def send_request(system_prompt: str, model: str = "gpt-4o-mini", **values) -> str:
    config = OrchestrationConfig(modules=ModuleConfig(prompt_templating=PromptTemplatingModuleConfig(
        prompt=Template(template=[SystemMessage(content=system_prompt), UserMessage(content="{{?input}}")]),
        model=LLMModelDetails(name=model, params={"max_completion_tokens": 300}))))
    result = service.run(config=config, placeholder_values=values)          # V1: template_values=[TemplateValue(...)]
    return result.final_result.choices[0].message.content                   # V1: result.module_results.llm...

print(send_request("Give the email's urgency and sentiment as JSON.",
                   input="The AC in flat 4B has been dripping since Monday. Please send someone today."))
```

```output
{"urgency": "high", "sentiment": "negative"}
```

✅ *Verified: run against the local stand-in; the answer is scripted (details at the end).*

> [!WARNING]
> **⚠️ Check SAP's V2 examples too**
> - SAP's tutorial *Leveraging Orchestration (V2) Capabilities* (updated June 2026) writes `LLMModelDetails(..., parameters=...)`. SDK 7.6.0 rejects it: "Extra inputs are not permitted". The name is `params`.
> - The tutorials and SDK docs also use two sets of class names for the same thing. Both work in 7.6.0:
>   - `ContentFilter(type=…, config=AzureContentFilter(…))` or `AzureContentSafetyInputFilterConfig(config=AzureContentSafetyInput(…))`
>   - `SAPDocumentTranslation` or `SAPDocumentTranslationInput`/`Output`

## 8.12 Added by Claude, not from the sources

- **Decide masking per field, not per app.** Classify which placeholders can contain personal data (free text, email bodies) and mask those. A material number or plant code needs no masking, and masking it only costs accuracy.
- **Set filters from real traffic.** Start strict on input (for example 2) and moderate on output, log the scores from `intermediate_results`, then adjust. Thresholds guessed up front either block business language or let too much through.
- **Keep configs as versioned assets.** Store orchestration configs in the prompt registry or Git, and reference them by ID in production, as you would a released transport.
- **Budget for modules.** Every filter call, translation and masking step is metered (chapter 5). Measure cost per request with modules switched on, not just model tokens.

## 8.13 Interview corner

**What interviewers listen for:** the pipeline order and why it matters, anonymization versus pseudonymization, input versus output filtering behaviour, what never to show users, and robust error handling.

### 🟢 Basic

<details class="qa"><summary>What does SAP's orchestration service give you over calling a model directly?</summary>

- One API for every provider; the model is a setting.
- Built-in modules: templating, content filtering, data masking, translation, grounding, fallbacks.
- *Stronger answer:* mention that it needs an orchestration deployment per resource group and that V1 was decommissioned in October 2026.

</details>

<details class="qa"><summary>Anonymization or pseudonymization?</summary>

- Anonymization: fixed labels, irreversible; for summaries and classification.
- Pseudonymization: numbered labels, unmasked in the answer; for replies that must name people.
- *Stronger answer:* masking is not guaranteed and some entities are US/English-tuned; add regex entities and test on real data.

</details>

### 🟡 Intermediate

<details class="qa"><summary>An input filter blocks a request. What does your code see, and what about an output block?</summary>

- Input: HTTP 400, `OrchestrationError` with location "Filtering Module - Input Filter"; no model call.
- Output: a normal response with empty content and `finish_reason` `content_filter`; the model was called.
- *Stronger answer:* never show `intermediate_results.llm`, which holds the unfiltered answer.

</details>

<details class="qa"><summary>Why does the module order matter for privacy?</summary>

- Input translation runs before masking, so the translation service sees unmasked data.
- Grounding queries are not masked unless `mask_grounding_input` is on.
- *Stronger answer:* design the data flow knowingly: skip translation where possible, enable grounding masking, and document which services see what.

</details>

### 🔴 Senior

<details class="qa"><summary>Design the orchestration setup for a supplier-email assistant used in Germany and India.</summary>

- Templates and configs in the prompt registry, referenced by ID; separate resource groups per environment.
- Pseudonymization with standard and regex entities (vendor numbers, Indian phone formats), grounding masking on.
- Input translation only where needed; strict input filtering with prompt shield, moderate output filtering; fallback model.
- Logging of `request_id`, scores and token use; a retry wrapper for 429s; cost per request measured with all modules.
- *Stronger answer:* test masking recall on real samples from both countries before go-live.

</details>

> [!TIP]
> **🧩 Design question:** HR wants employees to ask questions about their own payslips in English, German and Hindi. Which modules do you switch on, in which configuration, what do you log, and what must never reach the model or the user?

## Cheat sheet

| Need | Where |
|---|---|
| Endpoint | `POST {orchestration deploymentUrl}/v2/completion` |
| Body | `config.modules` (`prompt_templating` + optional modules), `placeholder_values`, `messages_history` |
| Python | `OrchestrationService(config=...).run(placeholder_values=...)` |
| Answer | `result.final_result.choices[0].message.content` |
| Filter (Azure) | thresholds 0/2/4/6, lower is stricter; `prompt_shield`, `protected_material_code` |
| Input blocked | HTTP 400, `OrchestrationError`, location "Filtering Module - Input Filter" |
| Output blocked | `finish_reason` `content_filter`, empty content |
| Masking | `providers`: `anonymization` or `pseudonymization`, `entities`, `allowlist`, `mask_grounding_input` |
| Translation | `sap_document_translation`, input before masking, output after unmasking |
| Saved config | `config_ref` by ID or by scenario, name and version |
| Streaming | `config.stream.enabled`, `chunk_size`; `service.stream(...)` |
| 429s | wrap `run` and retry `OrchestrationError` with code 429 |

## Recap

- Orchestration is one API with a fixed pipeline: grounding, templating, translation, masking, filtering, the model, then filtering, unmasking and translation on the way back.
- Templating with the model is required; every other module is optional, configurable and metered.
- Input blocks are HTTP 400 errors; output blocks are empty answers with `finish_reason` `content_filter`.
- Pseudonymization restores masked values in the answer; anonymization doesn't; neither is guaranteed.
- Show users only `final_result`; intermediate results can hold unfiltered or unmasked data.
- Use V2 everywhere, check SAP's examples against the SDK, and add your own 429 retry.

## Practice

1. In `orchestration_pipeline.py`, switch to `MaskingMethod.ANONYMIZATION` and make the stand-in return the masked answer as `final_result`. What does the user get now?
2. Add an output filter to the config and print the JSON the SDK sends. Where does it appear?
3. Change the stand-in in `retry_429.py` to answer 429 with an empty body. Does `run_with_retries` retry now?
4. In AI Launchpad (if you have access): build the pipeline from 8.8, test it, download the JSON, and compare it with 8.3.

## How this chapter was checked

- **Read in full on 19 Dec 2026:**
  - SAP Help, generative AI guide, V2:
    - *Orchestration Workflow V2*, *Templating*
    - *Content Filtering*, *Input Filtering*, *Output Filtering*
    - *Data Masking* (two pages), *Translation* (three pages)
    - *Embeddings*, *Streaming*, *Error Handling*, *Chat*, *Harmonized API*, *Orchestration*
    - the prompt-registry pages on orchestration configs (management, use, create)
  - SAP Cloud SDK for AI (Python), *Orchestration Service V2 API* (all sections)
  - SAP Developer Center:
    - *Consumption of GenAI models Using Orchestration (V2) – A Beginner's Guide* (Mar 2026)
    - *Leveraging Orchestration (V2) Capabilities to Enhance Responses* (Jun 2026)
  - SAP Learning (AIG00), *Discovering the Orchestration Service* and *Exploring Use Cases for the Orchestration Service*; the AIG02 orchestration lessons (read for chapter 7)
  - SAP AI Launchpad: *Orchestration*, *Build*, *Test* and *Save Your Orchestration Workflow*, *Data Masking*
- **Inspected:** the orchestration code of the installed `sap-ai-sdk-gen` 7.6.0: deployment discovery, request building, error handling, `run_with_retries`.
- **Run with Python 3.12 and the installed SDK:** `orchestration_pipeline.py` and `retry_429.py` against local stand-ins; outputs as shown. The JSON in 8.3 is the request the SDK actually sent.
- **Run against a local stand-in for SAP AI Core (22 Dec 2026):** the four blocks in 8.6, 8.8 and 8.11, with `sap-ai-sdk-gen` 7.6.0.
  - The stand-in follows SAP Help's V2 formats for responses, stream events and `config_ref`. The model's answers are scripted.
  - Lines added so that each block runs and shows something:
    - a print in 8.6, which only built settings
    - `email_text` in the 8.8 streaming block, which failed with a `NameError` without it
    - an example call in 8.11, which only defined the helper
  - What the SDK sent, as the stand-in saw it:
    - the 8.6 settings unchanged; they also match the `translation` part of SAP Help's own example
    - `"stream": {"enabled": true, "chunk_size": 200}` next to `modules`
    - `config_ref` with scenario, name and version, and no `config`
  - Also tested: when `run()` and `stream()` refuse a config. That corrected the mismatch note in 8.8.
- **Checked, not run:**
  - the tutorial's `parameters=` was rejected and both sets of class names were accepted, tested
  - real calls need an AI Core tenant
- **Not documented anywhere read:** whether AI Core's real 429 replies carry a JSON body; the HTTP status of an output-filtered response (shown as a normal response).
- **Differences in SAP's material, handled above:**
  - the module order in one lesson
  - V1 names (`input_params`, `module_results`) on V2 pages
  - invalid JSON in several examples
  - `messages_history` placed inside `prompt_templating` on the translation pages (it belongs at the top level)
  - "two services" for three filter providers
  - the V1 upload example in Launchpad
  - `parameters=` in a V2 tutorial

## Sources and further reading

**SAP Help: orchestration V2**
- *Orchestration Workflow V2*: https://help.sap.com/docs/sap-ai-core/generative-ai/orchestration-workflow-v2
- *Templating*: https://help.sap.com/docs/sap-ai-core/generative-ai/templating-3e2ea66d870043c6b0046ce41850c87e
- *Content Filtering*: https://help.sap.com/docs/sap-ai-core/generative-ai/content-filtering
- *Input Filtering*: https://help.sap.com/docs/sap-ai-core/generative-ai/enhancing-model-consumption-with-input-filtering-75c6d42355924b28905ffe435af93b51
- *Output Filtering*: https://help.sap.com/docs/sap-ai-core/generative-ai/enhancing-model-consumption-with-output-filtering-0675b9c77d40467bb2f87b6474e95a80
- *Data Masking*: https://help.sap.com/docs/sap-ai-core/generative-ai/data-masking-d9a54d9ca54b40beacbd24e1663ec3b4
- *Enhancing Model Consumption with Data Masking*: https://help.sap.com/docs/sap-ai-core/generative-ai/enhancing-model-consumption-with-data-masking-66ad6f469afc4c2cbaa91a27a33f7b21
- *Translation*: https://help.sap.com/docs/sap-ai-core/generative-ai/translation
- *Streaming*: https://help.sap.com/docs/sap-ai-core/generative-ai/streaming
- *Error Handling*: https://help.sap.com/docs/sap-ai-core/generative-ai/error-handling
- *Harmonized API*: https://help.sap.com/docs/sap-ai-core/generative-ai/harmonized-api
- *Use Orchestration Config in LLM Orchestration*: https://help.sap.com/docs/sap-ai-core/generative-ai/use-orchestration-config-in-llm-orchestration

**SDK, tutorials, courses, Launchpad**
- SAP Cloud SDK for AI (Python), *Orchestration Service V2 API*: https://help.sap.com/doc/generative-ai-hub-sdk/CLOUD/en-US/_reference/orchestration-service2.html
- SAP Developer Center, *Consumption of GenAI models Using Orchestration (V2)*: https://developers.sap.com/tutorials/ai-core-orchestration-consumption-v2/
- SAP Developer Center, *Leveraging Orchestration (V2) Capabilities to Enhance Responses*: https://developers.sap.com/tutorials/ai-core-orchestration-consumption-opt-v2/
- SAP Learning (AIG00), *Discovering the Orchestration Service*: https://learning.sap.com/courses/discovering-sap-s-generative-ai-hub/discovering-the-orchestration-service
- SAP Learning (AIG00), *Exploring Use Cases for the Orchestration Service*: https://learning.sap.com/courses/discovering-sap-s-generative-ai-hub/exploring-use-cases-for-the-orchestration-service
- SAP AI Launchpad, *Orchestration*: https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/orchestration

Previous: [SAP Cloud SDK for AI (Python)](cloud-sdk-for-ai-python.md) · Next: [Structured output and tool calling](structured-output-tool-calling.md)
