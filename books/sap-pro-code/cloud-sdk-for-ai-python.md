# SAP Cloud SDK for AI (Python)

*SAP's official Python SDK for the generative AI hub: what it contains, how it finds your model, how to call OpenAI, Gemini and Claude models through it, LangChain, streaming, async, batch jobs and retries, all checked against the installed SDK.*

## 7.1 The SDK family

**SAP Cloud SDK for AI** is SAP's official SDK for AI Core, the generative AI hub and orchestration. SAP Help (*Libraries and SDKs*) lists:

| SDK | Where |
|---|---|
| JavaScript | npm `@sap-ai-sdk`, GitHub `SAP/ai-sdk-js` |
| Java | Maven `com.sap.ai.sdk`, GitHub `SAP/ai-sdk-java` |
| **Python** | three PyPI packages (below) |
| LiteLLM | an open-source library for 100+ models that SAP lists for connecting agent frameworks to the generative AI hub |

- The list has no ABAP entry. ABAP has its own route, ISLM and the ABAP AI SDK (chapter 24).

**The three Python packages**

| Package | Import | For | Chapter |
|---|---|---|---|
| `sap-ai-sdk-base` | `ai_api_client_sdk` | The plain AI API | 6 |
| `sap-ai-sdk-core` | `ai_core_sdk` | AI Core administration and lifecycle | 6 |
| **`sap-ai-sdk-gen`** | **`gen_ai_hub`** | **Calling models**, plus orchestration, prompt registry, grounding, evaluations | this one |

**What is inside `gen_ai_hub`** (the installed 7.6.0 package):

| Module | For | Chapter |
|---|---|---|
| `proxy.native.openai`, `.google_genai`, `.amazon` | Calling models through each provider's own SDK | 7.4 |
| `proxy.langchain` | LangChain classes and `init_llm` | 7.5 |
| `batch_service` | Batch jobs | 7.7 |
| `orchestration_v2` | The orchestration service | 8 |
| `orchestration` | Orchestration V1, decommissioned in October 2026 | – |
| `prompt_registry` | Prompt templates | 4 |
| `document_grounding` | Grounding pipelines, retrieval, vector API | 11 |
| `evaluations` | Custom evaluations | 12 |
| `proxy.native.sap` | SAP-RPT (tabular predictions) | 13 |

**Versions and names**

- **Latest:** 7.6.0 on PyPI (10 Dec 2026), Apache-2.0, Python 3.10 to 3.14 in its classifiers.
- **SAP's documentation lags:**
  - the docs on help.sap.com show 7.2.0
  - the newer docs at `sap.github.io/ai-sdk` have release notes up to 7.4.1
  - neither documents 7.5 or 7.6 yet
- **Renamed in June 2025 (5.3.4):** the package was `generative-ai-hub-sdk`; it is now `sap-ai-sdk-gen`. The import name `gen_ai_hub` did not change.
  - SAP's own tutorial (updated Aug 2026) and an AIG02 lesson still install the old name, which SAP deprecated in release 4.12.1. Install the new one.
- **Changes that break code:**
  - 6.1.2 (Feb 2026) moved to LangChain 1.x
  - 7.2.0 (Jul 2026) dropped hard-coded model lists, so new model versions work without an SDK update

**Install**

| Command | You get |
|---|---|
| `pip install sap-ai-sdk-gen` | OpenAI models, and LangChain with its OpenAI classes |
| `pip install "sap-ai-sdk-gen[google]"` | plus Gemini (`google-genai`, `langchain-google-genai`) |
| `pip install "sap-ai-sdk-gen[amazon]"` | plus Bedrock models such as Claude and Nova (`boto3`, `langchain-aws`) |
| `pip install "sap-ai-sdk-gen[all]"` | everything |

- PyPI's text says the default install has no LangChain. The 7.6.0 package itself requires `langchain` and `langchain-openai`, which the install confirmed; SAP's docs table agrees with the package.
- `[all]` came to 342 MB in a fresh virtual environment, mostly pandas, boto3, google-genai and LangChain.
- **Pin it:** `sap-ai-sdk-gen[all]==7.6.0` in `requirements.txt`. The SDK moves monthly and has broken LangChain code before.

## 7.2 Credentials

The SDK needs the same five values as chapter 6: client ID, client secret, token URL, API URL and resource group.

**Where it looks.** This order comes from the installed code (`sap-ai-sdk-core` 3.5.0):

1. arguments passed in code
2. `AICORE_SERVICE_KEY`: the whole service key as JSON (since 7.4.0)
3. separate variables: `AICORE_CLIENT_ID`, `AICORE_CLIENT_SECRET`, `AICORE_AUTH_URL`, `AICORE_BASE_URL`
4. a profile file: `~/.aicore/config.json`, or another file via `AICORE_HOME`, `AICORE_PROFILE` or `AICORE_CONFIG`
5. `VCAP_SERVICES`: an AI Core instance bound to your app on BTP

- **All credentials come from one source.** The first source with any value wins, so a stray `AICORE_SERVICE_KEY` silently overrides the separate variables. The resource group is the exception: it is looked up on its own.
- **Set `AICORE_RESOURCE_GROUP` yourself:** a service key has no resource group in it.
- **Suffixes:** the SDK adds `/oauth/token` and `/v2` when they are missing. Tested with a raw service key.
- SAP's newer docs list the separate variables before the service key. The installed code reads the service key first.

**The simplest setup** (outside your code, never in Git):

```text
AICORE_SERVICE_KEY = <the service key JSON from the BTP cockpit>
AICORE_RESOURCE_GROUP = finance-invoice-ai
```

**A profile file**, for a laptop with several tenants:

```json
{
  "AICORE_AUTH_URL": "<url from the service key>/oauth/token",
  "AICORE_CLIENT_ID": "<clientid>",
  "AICORE_CLIENT_SECRET": "<clientsecret>",
  "AICORE_BASE_URL": "<AI_API_URL from the service key>/v2",
  "AICORE_RESOURCE_GROUP": "finance-invoice-ai"
}
```

- On Windows the default file is `C:\Users\<you>\.aicore\config.json`. `AICORE_HOME` needs a full path: SAP's docs say `~` is not supported.

**In code,** when one app needs two resource groups:

```python
# Credentials in code, for example a second resource group in the same app
from gen_ai_hub.proxy import GenAIHubProxyClient
from gen_ai_hub.proxy.native.openai import OpenAI

hr_proxy = GenAIHubProxyClient(base_url=AI_API_URL + "/v2", auth_url=XSUAA_URL + "/oauth/token",
                               client_id=CLIENT_ID, client_secret=CLIENT_SECRET,   # from a secret store
                               resource_group="hr-skills-ai")
hr_openai = OpenAI(proxy_client=hr_proxy)
reply = hr_openai.chat.completions.create(model_name="gpt-4o-mini",
                                          messages=[{"role": "user", "content": "Summarise skill gaps for role R-17."}])
print(reply.choices[0].message.content)
```

```output
Role R-17 lacks two skills: SAP S/4HANA Finance and supplier negotiation.
```

✅ *Verified: run against a local stand-in for SAP AI Core, not a real tenant; the model's answer is scripted (details at the end).*

- Every SDK class takes `proxy_client=...`. Without it, the SDK builds one from the sources above.
- Extra headers for every call: `get_proxy_client("gen-ai-hub").set_headers_addition(headers={...})`.

> [!WARNING]
> **⚠️ The import needs credentials**
> - `from gen_ai_hub.proxy.native.openai import chat` builds a client during the import.
> - With no credentials set, the import itself fails with "No credentials found in any source".
> - Set the environment before Python starts, or before that import.

## 7.3 How the SDK finds your model

You name a model, but AI Core serves *deployments* (chapter 6). The SDK's proxy client bridges the two. From its code and the test below:

1. It fetches a token.
2. It calls `GET /v2/lm/deployments?scenarioId=foundation-models&status=RUNNING` for your resource group.
3. It reads each deployment's model name and version, from the deployment details or else its configuration.
4. It keeps the list, sorted **newest first**.

```mermaid
sequenceDiagram
    participant App as Your code
    participant SDK as SDK proxy client
    participant UAA as Token service
    participant API as AI API
    participant M as Model deployment
    App->>SDK: chat.completions.create with model_name gpt-4o-mini
    SDK->>UAA: POST /oauth/token, once
    SDK->>API: GET /v2/lm/deployments, running foundation-models
    API-->>SDK: deployments with model name and version
    SDK->>SDK: pick the pinned version, else the newest match
    SDK->>M: POST deploymentUrl/chat/completions
    M-->>App: the answer, as an OpenAI response object
```

**Choosing a deployment.** Pass one of these:

| Argument | Picks |
|---|---|
| `model_name` | The newest running deployment of that model |
| `model_name` + `model_version` | That exact version |
| `deployment_id` | That deployment |
| `config_name` or `config_id` | The deployment of that configuration |

- **Several matches:** the first, which is the newest. `select_deployment(..., raise_on_multiple=True)` refuses instead.
- **No match:** the SDK refreshes its list once, then raises "No deployment found with: ...". A model deployed after your app started is still found.
- **Only running `foundation-models` deployments in your resource group count.** Orchestration deployments are separate (chapter 8).

**See it happen.** The script runs the real SDK, version 7.6.0, against a local stand-in for AI Core. The stand-in has three deployments: `gpt-4o-mini` twice (version 2024-07-18, and a newer `latest`) and one embedding model. The script prints what the SDK found and every request it sent:

```python
# sdk_under_the_hood.py: run the real SDK (sap-ai-sdk-gen 7.6.0) against a local stand-in for AI Core,
# and print what it sends. Run: python sdk_under_the_hood.py
import asyncio, json, os, threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

calls = []
def deployment(dep_id, model, version, created):          # the shape GET /v2/lm/deployments returns
    return {"id": dep_id, "deploymentUrl": f"{BASE}/v2/inference/deployments/{dep_id}",
            "configurationId": "cfg-" + dep_id, "configurationName": dep_id, "scenarioId": "foundation-models",
            "status": "RUNNING", "targetStatus": "RUNNING", "createdAt": created, "modifiedAt": created,
            "details": {"resources": {"backend_details": {"model": {"name": model, "version": version}}}}}

class StandIn(BaseHTTPRequestHandler):                    # token service + AI API + model endpoints, canned replies
    def send(self, body: str, kind="application/json"):
        self.send_response(200); self.send_header("Content-Type", kind); self.end_headers(); self.wfile.write(body.encode())
    def do_GET(self):
        calls.append(f"GET  {self.path}  [AI-Resource-Group: {self.headers['AI-Resource-Group']}]")
        self.send(json.dumps({"count": 3, "resources": [
            deployment("d-mini-pinned", "gpt-4o-mini", "2024-07-18", "2026-01-10T08:00:00Z"),
            deployment("d-mini-latest", "gpt-4o-mini", "latest", "2026-11-02T08:00:00Z"),
            deployment("d-embed", "text-embedding-3-small", "latest", "2026-11-02T09:00:00Z")]}))
    def do_POST(self):
        body = json.loads(self.rfile.read(int(self.headers["Content-Length"])) or b"{}") \
            if "json" in self.headers.get("Content-Type", "") else {}
        calls.append(f"POST {self.path.split('/deployments/')[-1]}")
        if self.path.endswith("/oauth/token"):
            return self.send(json.dumps({"access_token": "t1", "token_type": "bearer", "expires_in": 7199}))
        if "/embeddings" in self.path:
            return self.send(json.dumps({"object": "list", "model": "text-embedding-3-small", "usage": {"prompt_tokens": 4, "total_tokens": 4},
                                         "data": [{"object": "embedding", "index": 0, "embedding": [0.12, -0.03, 0.88]}]}))
        chunk = {"id": "c1", "object": "chat.completion.chunk", "created": 0, "model": "gpt-4o-mini"}
        if body.get("stream"):                             # server-sent events, as the real endpoint streams
            parts = [dict(chunk, choices=[{"index": 0, "delta": {"content": w}}]) for w in ("Invoice ", "is ", "valid.")]
            return self.send("".join(f"data: {json.dumps(p)}\n\n" for p in parts) + "data: [DONE]\n\n", "text/event-stream")
        self.send(json.dumps(dict(chunk, object="chat.completion", usage={"prompt_tokens": 9, "completion_tokens": 3, "total_tokens": 12},
                                  choices=[{"index": 0, "finish_reason": "stop", "message": {"role": "assistant", "content": "Invoice is valid."}}])))
    def log_message(self, *args): pass

server = ThreadingHTTPServer(("127.0.0.1", 0), StandIn)
threading.Thread(target=server.serve_forever, daemon=True).start()
BASE = f"http://127.0.0.1:{server.server_port}"
# In real life: the service key JSON from BTP, set outside the code (never in Git)
os.environ["AICORE_SERVICE_KEY"] = json.dumps({"clientid": "demo", "clientsecret": "demo",
                                               "url": BASE, "serviceurls": {"AI_API_URL": BASE}})
os.environ["AICORE_RESOURCE_GROUP"] = "finance-invoice-ai"        # the key has no resource group

from gen_ai_hub.proxy import get_proxy_client
from gen_ai_hub.proxy.native.openai import chat, embeddings
from gen_ai_hub.proxy.langchain import init_llm

proxy = get_proxy_client("gen-ai-hub")
print("1. Deployments the SDK found (newest first):")
for d in proxy.deployments:
    print(f"   {d.deployment_id:14} {d.model_name:22} {d.model_version}")
print("2. model_name only     ->", proxy.select_deployment(model_name="gpt-4o-mini").deployment_id)
print("   with model_version  ->", proxy.select_deployment(model_name="gpt-4o-mini", model_version="2024-07-18").deployment_id)

messages = [{"role": "user", "content": "Is invoice 4711 valid?"}]
reply = chat.completions.create(model_name="gpt-4o-mini", model_version="2024-07-18", messages=messages, max_tokens=50)
print("3. Chat:", reply.choices[0].message.content, f"({reply.usage.total_tokens} tokens)")
stream = chat.completions.create(model_name="gpt-4o-mini", messages=messages, max_tokens=50, stream=True)
print("4. Stream:", "|".join(c.choices[0].delta.content for c in stream if c.choices and c.choices[0].delta.content))
vector = embeddings.create(model_name="text-embedding-3-small", input="Invoice 4711").data[0].embedding
print("5. Embedding:", vector)
llm = init_llm("gpt-4o-mini", max_tokens=50)
print("6. LangChain:", type(llm).__module__ + "." + type(llm).__name__, "->", llm.invoke("Is invoice 4711 valid?").content)
async def three_at_once():
    return await asyncio.gather(*(llm.ainvoke(f"Is invoice {n} valid?") for n in (4711, 4712, 4713)))
print("7. Async, 3 calls at once:", len(asyncio.run(three_at_once())), "answers")
try:
    chat.completions.create(model_name="gpt-5", messages=messages)
except ValueError as error:
    print("8. Not deployed:", error)
print("Requests the stand-in received:")
print("\n".join("   " + c for c in calls))
server.shutdown()
```

```output
1. Deployments the SDK found (newest first):
   d-embed        text-embedding-3-small latest
   d-mini-latest  gpt-4o-mini            latest
   d-mini-pinned  gpt-4o-mini            2024-07-18
2. model_name only     -> d-mini-latest
   with model_version  -> d-mini-pinned
3. Chat: Invoice is valid. (12 tokens)
4. Stream: Invoice |is |valid.
5. Embedding: [0.12, -0.03, 0.88]
6. LangChain: gen_ai_hub.proxy.langchain.openai.ChatOpenAI -> Invoice is valid.
7. Async, 3 calls at once: 3 answers
8. Not deployed: No deployment found with: deployment.model_name == gpt-5
Requests the stand-in received:
   POST /oauth/token
   GET  /v2/lm/deployments?scenarioId=foundation-models&status=RUNNING  [AI-Resource-Group: finance-invoice-ai]
   POST d-mini-pinned/chat/completions?api-version=2025-03-01-preview
   POST d-mini-latest/chat/completions?api-version=2025-03-01-preview
   POST d-embed/embeddings?api-version=2025-03-01-preview
   POST d-mini-latest/chat/completions?api-version=2025-03-01-preview
   POST d-mini-latest/chat/completions?api-version=2025-03-01-preview
   POST d-mini-latest/chat/completions?api-version=2025-03-01-preview
   POST d-mini-latest/chat/completions?api-version=2025-03-01-preview
   GET  /v2/lm/deployments?scenarioId=foundation-models&status=RUNNING  [AI-Resource-Group: finance-invoice-ai]
```

✅ *Verified: run with Python 3.12 and sap-ai-sdk-gen 7.6.0 against the local stand-in; output as shown (details at the end).*

- **One token and one deployment list** serve all the calls.
- **`model_name` alone took the newer deployment.** Adding `model_version` pinned the old one.
- **Every model call** goes to `{deploymentUrl}/chat/completions` or `/embeddings`, with an `api-version` parameter and the `AI-Resource-Group` header.
- **`init_llm` returned the SDK's own `ChatOpenAI`.** It used the same deployment as the native client.
- **For a model that isn't deployed,** the SDK asked AI Core again (the last request) before raising the error.
- The stand-in's answers are canned. It proves the SDK's requests and parsing, not a model's quality.

> [!IMPORTANT]
> **🏭 In production**
> - Don't rely on "newest wins". Pin `model_version`, or pass `deployment_id` or `config_name`, so a colleague's test deployment of the same model can't take over your traffic.
> - Keep one proxy client per process. Creating one per request repeats the token and deployment calls.
>
> *Added by Claude*

## 7.4 Calling each provider's own API

| Provider | Install | Import | Call | Model names look like |
|---|---|---|---|---|
| OpenAI (Azure) | default | `from gen_ai_hub.proxy.native.openai import chat, embeddings, responses` | `chat.completions.create(model_name=..., messages=...)` | `gpt-4o-mini`, `gpt-5` |
| Google | `[google]` | `from gen_ai_hub.proxy.native.google_genai import Client` | `Client(proxy_client=...).models.generate_content(model=..., contents=...)` | `gemini-2.5-flash` |
| Amazon Bedrock | `[amazon]` | `from gen_ai_hub.proxy.native.amazon import Session` | `Session().client(model_name=...).converse(...)` | `anthropic--claude-4-sonnet`, `amazon--nova-pro` |

- **OpenAI-compatible models** (SAP's README): Mistral, Cohere Command A Reasoning and Perplexity Sonar also go through the OpenAI client.
- **The code is each provider's own SDK.** OpenAI's or Google's documentation applies; the SDK only swaps in AI Core's URL and token.
- **Model names** come from the discovery API (chapter 5). Non-OpenAI models carry a provider prefix with two dashes.

**OpenAI: the Responses API (added in 6.10) and typed answers:**

```python
# Responses API and typed output through the SDK's OpenAI client
from pydantic import BaseModel
from gen_ai_hub.proxy.native.openai import chat, responses

answer = responses.create(model_name="gpt-5", instructions="Answer in one sentence.",
                          input="What does transaction ME21N do?")
print(answer.output_text)

class InvoiceCheck(BaseModel):
    invoice: str
    valid: bool
    reason: str

result = chat.completions.parse(model_name="gpt-4o-mini", response_format=InvoiceCheck,
                                messages=[{"role": "user", "content": "Invoice 4711, amount 0.00 EUR. Valid?"}])
print(result.choices[0].message.parsed)              # an InvoiceCheck object, not text
```

```output
ME21N is the SAP GUI transaction for creating a purchase order.
invoice='4711' valid=False reason='The amount is 0.00 EUR, so there is nothing to pay.'
```

- `parse` returns a Pydantic object instead of text. Chapter 9 covers structured output and tool calling properly.

**Gemini and Claude:**

```python
# Needs the [google] and [amazon] extras and deployments of these models
from gen_ai_hub.proxy import get_proxy_client
from gen_ai_hub.proxy.native.google_genai import Client
from gen_ai_hub.proxy.native.amazon import Session

question = "Summarise: vendor 100045 delivered late twice this quarter, once by 3 days, once by 9."

gemini = Client(proxy_client=get_proxy_client("gen-ai-hub"))
print(gemini.models.generate_content(model="gemini-2.5-flash", contents=question).text)

claude = Session().client(model_name="anthropic--claude-4-sonnet")
reply = claude.converse(messages=[{"role": "user", "content": [{"text": question}]}],
                        inferenceConfig={"maxTokens": 300, "temperature": 0.2})
print(reply["output"]["message"]["content"][0]["text"])
```

```output
Vendor 100045 was late on two deliveries this quarter, by 3 and 9 days.
Vendor 100045 delivered late twice this quarter: once by 3 days, once by 9.
```

✅ *Verified: both blocks ran against a local stand-in for SAP AI Core that answers in OpenAI's, Google's and Amazon's own formats; the answers are scripted (details at the end).*

**Provider quirks** (SAP's README and the SDK code)

| Quirk | Detail |
|---|---|
| Reasoning models reject `temperature` | o-series, GPT-5 family and `cohere--command-a-reasoning`; the SDK has `supports_temperature(model_name)` to check |
| Nova Lite, Micro and Pro | Only the `converse` API, not `invoke_model` |
| Mistral | Roles must alternate user, assistant, user, assistant |
| Perplexity | Sonar works; the Perplexity Search API does not |

## 7.5 LangChain

- **`init_llm(model)`** returns a LangChain chat model, choosing the class from the name. From the SDK code:
  - `amazon…` and `anthropic…` give Bedrock classes
  - `google…` and `gemini…` give `ChatGoogleGenerativeAI`
  - everything else gives the SDK's `ChatOpenAI`
- **`init_embedding_model(model)`** does the same for embeddings.
- **Defaults to know:** `temperature=0.0`, `top_p=1.0` and **`max_tokens=256`**. Longer answers are cut off unless you raise `max_tokens`.
- **The classes can also be used directly:** `ChatOpenAI(proxy_model_name=...)`, `ChatBedrock`, `ChatBedrockConverse`, `ChatGoogleGenerativeAI`, `OpenAIEmbeddings`.

**One chain, three providers:**

```python
# One chain, three providers (needs the [all] extra and three deployments)
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
from gen_ai_hub.proxy.langchain import init_llm

prompt = ChatPromptTemplate.from_messages([
    ("system", "Classify the supplier email as delivery, invoice, quality or other. Answer with the label only."),
    ("user", "{email}")])
email = "The pallets for PO 4500012345 arrived with broken seals."
for model in ("gpt-4o-mini", "gemini-2.5-flash", "anthropic--claude-4-sonnet"):
    chain = prompt | init_llm(model, max_tokens=10) | StrOutputParser()
    print(model, "->", chain.invoke({"email": email}))
```

```output
gpt-4o-mini -> quality
gemini-2.5-flash -> quality
...\site-packages\gen_ai_hub\proxy\langchain\amazon.py:263: UserWarning: WARNING! client_params is not default parameter.
                client_params was transferred to model_kwargs.
                Please confirm that client_params is what you intended.
  return ChatBedrock(
anthropic--claude-4-sonnet -> quality
```

- The `UserWarning` comes from the SDK's own LangChain wrapper for Bedrock in 7.6.0, when it builds `ChatBedrock`. The call still works. In the output, the path before `site-packages` is cut.

✅ *Verified: run against a local stand-in for SAP AI Core, not a real tenant; the model's answer is scripted (details at the end).*

> [!WARNING]
> **⚠️ Old LangChain code in SAP's own examples**
> - The SDK has required LangChain 1.x since 6.1.2. Several examples in SAP's docs and blogs use LangChain 0.x imports.
> - Tested against the installed LangChain 1.5.3, these fail:
>   - `from langchain import PromptTemplate`
>   - `from langchain.prompts.chat import ...`
>   - `from langchain.schema import HumanMessage`
> - Use `langchain_core.prompts` and `langchain_core.messages`, and `llm.invoke(...)` rather than `llm(...)`.

## 7.6 Streaming and async

| | Native | LangChain |
|---|---|---|
| Stream | OpenAI `stream=True`; Gemini `generate_content_stream`; Bedrock `converse_stream` or `invoke_model_with_response_stream` | `.stream(...)`, the same for every provider |
| Async | `AsyncOpenAI`; `AsyncSession().async_client(...)` for Bedrock; `Client(...).aio` for Gemini | `.ainvoke(...)`, `.astream(...)` |

- Native OpenAI streaming and parallel `ainvoke` calls run in the 7.3 script (lines 4 and 7).
- **LangChain streaming** looks the same for any model:

```python
# Streaming with LangChain works the same for every provider
from gen_ai_hub.proxy.langchain import init_llm

for chunk in init_llm("gemini-2.5-flash", max_tokens=300).stream("Explain three-way match in two sentences."):
    print(chunk.content, end="", flush=True)
```

```output
Three-way match compares the purchase order, the goods receipt and the invoice. The invoice is paid only when quantities and prices agree within the tolerances.
```

✅ *Verified: run against a local stand-in for SAP AI Core, not a real tenant; the model's answer is scripted (details at the end).*

- **Batch services** (7.7) are the better tool when many requests can wait.

## 7.7 Batch jobs

New in 7.2.0: the **LLM batch service** sends hundreds or thousands of requests as one job.

| | |
|---|---|
| Input | One JSONL file in your object store (chapter 6), one request per line, each with a `custom_id` |
| Output | `output.jsonl` and `error.jsonl` in a folder named after the batch ID, matched by `custom_id` |
| Supports | Native model calls only, not orchestration |
| Regions | EU and US, except `prod-euonly` and sovereign cloud |
| Why | Lower cost than live calls, automatic retry of temporary provider errors, no client-side rate limiting |
| Statuses | ends in COMPLETED, FAILED or CANCELLED; cancel goes through CANCELLING |

```python
# Needs an object store secret and an input file in that store (chapter 6)
import time
from gen_ai_hub.batch_service import BatchService

batch = BatchService()                                   # credentials as in 7.2
job = batch.create(type="llm-native", provider="azure-openai", model="gpt-4.1",
                   input_uri="ai://default/invoices/2026-12/input.jsonl",
                   output_uri="ai://default/invoices/2026-12/results/")    # must end with "/"
while (status := batch.get_status(job.id)).current_status not in {"COMPLETED", "FAILED", "CANCELLED"}:
    time.sleep(60)
print(status.current_status, "- results in invoices/2026-12/results/" + job.id + "/output.jsonl")
```

```output
COMPLETED - results in invoices/2026-12/results/6f1c2e0a-9b3d-4c5e-8a71-2d4b6c8e0f13/output.jsonl
```

✅ *Verified: run against a local stand-in for SAP AI Core; the stand-in reports `COMPLETED` at once, so the loop never waits (details at the end).*

- `ai://<object store secret name>/<path>` addresses the store. Here `default` is the secret name from chapter 6.
- **Cancel** works only on unfinished jobs. **Delete** works only on finished ones, and removes the job record, not the result files.
- Every method has an async twin: `acreate`, `aget_status` and so on.

## 7.8 Errors, retries and timeouts

- **The native OpenAI client is the `openai` package's client** with AI Core's URL and token. It behaves like `openai`:
  - it retries rate limits (429) and server errors (500); both were tested
  - it raises `openai.RateLimitError` and similar
  - `OpenAI(max_retries=..., timeout=...)` configures it

```python
# retries_429.py: what the SDK's OpenAI client does on "429 Too Many Requests". Run: python retries_429.py
import json, os, threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

attempts = []
class Busy(BaseHTTPRequestHandler):                 # stand-in: one deployment, every model call answers 429
    def send(self, status, body):
        self.send_response(status); self.send_header("Content-Type", "application/json")
        self.send_header("Retry-After", "0"); self.end_headers(); self.wfile.write(json.dumps(body).encode())
    def do_GET(self):
        self.send(200, {"count": 1, "resources": [{
            "id": "d1", "deploymentUrl": f"{BASE}/v2/inference/deployments/d1", "configurationId": "c1",
            "configurationName": "c1", "scenarioId": "foundation-models", "status": "RUNNING", "targetStatus": "RUNNING",
            "createdAt": "2026-11-02T08:00:00Z", "modifiedAt": "2026-11-02T08:00:00Z",
            "details": {"resources": {"backend_details": {"model": {"name": "gpt-4o-mini", "version": "latest"}}}}}]})
    def do_POST(self):
        self.rfile.read(int(self.headers.get("Content-Length", 0)))
        if self.path.endswith("/oauth/token"):
            return self.send(200, {"access_token": "t1", "expires_in": 7199})
        attempts.append(self.path)
        self.send(429, {"error": {"message": "Too many requests"}})
    def log_message(self, *args): pass

server = ThreadingHTTPServer(("127.0.0.1", 0), Busy)
threading.Thread(target=server.serve_forever, daemon=True).start()
BASE = f"http://127.0.0.1:{server.server_port}"
os.environ["AICORE_SERVICE_KEY"] = json.dumps({"clientid": "demo", "clientsecret": "demo", "url": BASE,
                                               "serviceurls": {"AI_API_URL": BASE}})
os.environ["AICORE_RESOURCE_GROUP"] = "finance-invoice-ai"

import openai
from gen_ai_hub.proxy.native.openai import OpenAI, chat

messages = [{"role": "user", "content": "Is invoice 4711 valid?"}]
for label, client in (("default client", chat), ("max_retries=4", OpenAI(max_retries=4, timeout=30).chat)):
    attempts.clear()
    try:
        client.completions.create(model_name="gpt-4o-mini", messages=messages)
    except openai.RateLimitError as error:
        print(f"{label:15} -> {type(error).__name__} after {len(attempts)} attempts")
server.shutdown()
```

```output
default client  -> RateLimitError after 3 attempts
max_retries=4   -> RateLimitError after 5 attempts
```

✅ *Verified: run with Python 3.12 and sap-ai-sdk-gen 7.6.0 against the local stand-in; output as shown (details at the end).*

- **Default: two retries** (three attempts), then the error. `max_retries=4` gave five attempts.
- **Other routes:**
  - Bedrock takes a `botocore` `Config` for timeouts (since 5.7.5)
  - orchestration has `run_with_retries` (chapter 8)
  - token fetching retries on its own (since 6.7.0)
- **Rate limits are per model per tenant** (chapter 5). Retries smooth short peaks; quotas, fallbacks and batch jobs handle real load.

## 7.9 Native SDKs or orchestration?

| You need | Use |
|---|---|
| One API for every provider, the model as a setting, templates, filtering, masking, grounding, fallbacks | **Orchestration** (chapter 8) |
| A provider's own features: the Responses API, Gemini tool calling, Bedrock specifics | **Native** |
| Thousands of requests that can wait | **Batch service** (native only) |
| LangChain or LangGraph code | **`proxy.langchain`** classes |
| One model, least overhead, a quick prototype | Native |

- SAP's view (chapter 5): orchestration is the default for applications. The native route is for what orchestration doesn't offer.

## 7.10 Added by Claude, not from the sources

- **Wrap the SDK once.** Put model names, versions and clients behind one small module of your own. When SAP renames a package again, or a model retires, you change one file.
- **Log what you sent, where.** Record deployment ID, model version and token usage per call. As 7.3 shows, "gpt-4o-mini" can mean two different deployments.
- **Test without a tenant.** A stand-in like the one in 7.3 lets unit tests and CI run the real SDK with no credentials, no cost and no rate limits.
- **Read SAP's examples critically.** This chapter found old LangChain imports, an old package name and retired model names in SAP's own material. Check examples against the installed version.

## 7.11 Interview corner

**What interviewers listen for:** the package family, credential handling, how deployments are resolved, native versus orchestration, and practical reliability (retries, streaming, batch).

### 🟢 Basic

<details class="qa"><summary>How do you call GPT on SAP from Python?</summary>

- Install `sap-ai-sdk-gen` and set `AICORE_SERVICE_KEY` and `AICORE_RESOURCE_GROUP`.
- Then `from gen_ai_hub.proxy.native.openai import chat`, followed by `chat.completions.create(model_name="gpt-4o-mini", messages=[...])`.
- *Stronger answer:* the SDK finds the running deployment for that model in your resource group; orchestration is the alternative when you want one API for all providers.

</details>

<details class="qa"><summary>What changed between generative-ai-hub-sdk and sap-ai-sdk-gen?</summary>

- Only the package name (June 2025); the import `gen_ai_hub` and class names stayed.
- *Stronger answer:* the real breaks came later, with LangChain 1.x in 6.1.2 and removed model lists in 7.2; pin versions and read release notes.

</details>

### 🟡 Intermediate

<details class="qa"><summary>Two deployments of gpt-4o-mini exist. Which one does your code use?</summary>

- With only `model_name`: the newest running one.
- Pin with `model_version`, `deployment_id` or `config_name`; `raise_on_multiple=True` makes ambiguity an error.
- *Stronger answer:* log the deployment ID per call and keep production deployments in their own resource group.

</details>

<details class="qa"><summary>When do you choose the native SDK over orchestration?</summary>

- Native: provider-specific features, batch jobs, least overhead.
- Orchestration: one API, model as a setting, templates, filtering, masking, grounding, fallbacks.
- *Stronger answer:* most production apps use orchestration and drop to native only for features it lacks.

</details>

### 🔴 Senior

<details class="qa"><summary>Design the model-access layer for a Python service used by five SAP AI features.</summary>

- One wrapper module: credentials from the environment or a binding, one proxy client per process, model names and versions in configuration.
- Orchestration by default; native or batch only where needed; retries and timeouts set explicitly.
- Logging of deployment, model version, tokens and latency; unit tests against a stand-in.
- *Stronger answer:* pin the SDK version, upgrade deliberately after running the stand-in tests and an evaluation set (chapter 12).

</details>

> [!TIP]
> **🧩 Design question:** Every night, 20,000 purchase-order texts need a category, and during the day users ask a chat assistant about the same orders. Which SDK routes do you use for each, how do you configure credentials and deployments, and how do you handle rate limits?

## Cheat sheet

| Task | Code or setting |
|---|---|
| Install | `pip install "sap-ai-sdk-gen[all]==7.6.0"` |
| Credentials | `AICORE_SERVICE_KEY` + `AICORE_RESOURCE_GROUP` |
| Chat | `chat.completions.create(model_name=..., model_version=..., messages=...)` |
| Embeddings | `embeddings.create(model_name=..., input=...)` |
| Responses API | `responses.create(model_name=..., input=...)` |
| Typed answer | `chat.completions.parse(..., response_format=MyModel)` |
| Gemini | `Client(proxy_client=get_proxy_client("gen-ai-hub")).models.generate_content(...)` |
| Claude | `Session().client(model_name="anthropic--...").converse(...)` |
| LangChain | `init_llm(model, max_tokens=...)`, `init_embedding_model(model)` |
| Stream | `stream=True`, or `.stream()` |
| Async | `AsyncOpenAI`, `.ainvoke()` |
| Batch | `BatchService().create(type="llm-native", ...)` |
| Retries | `OpenAI(max_retries=..., timeout=...)` |

## Recap

- `sap-ai-sdk-gen` (import `gen_ai_hub`) is SAP's Python SDK for models; `-core` and `-base` handle AI Core itself.
- Credentials come from one source, in a fixed order; the resource group is set separately.
- The SDK maps model names to running deployments, newest first; pin versions or IDs in production.
- Native clients are the providers' own SDKs pointed at AI Core; LangChain classes and `init_llm` sit on top.
- Streaming, async, batch jobs and `openai`-style retries are all available.
- SAP's docs lag the package; check examples against the installed version.

## Practice

1. Run `sdk_under_the_hood.py`, then add a fourth deployment (`gpt-4o-mini`, created later) to the stand-in. Which one does `model_name` pick now?
2. Change line 2 of the script to `select_deployment(model_name="gpt-4o-mini", raise_on_multiple=True)`. What happens?
3. Make the stand-in in `retries_429.py` answer 400 (bad request) instead. Does the client retry it, and why does that make sense?
4. If you have AI Core access: set `AICORE_SERVICE_KEY` and `AICORE_RESOURCE_GROUP`, then list `get_proxy_client("gen-ai-hub").deployments` for your tenant.

## How this chapter was checked

- **Read in full on 18 Dec 2026:**
  - SAP Cloud SDK for AI (Python) docs on help.sap.com (v7.2.0): *Introduction*, *Native Client Integrations* (except SAP-RPT), *Streaming*, *Async examples*, *LLM Batch Service*, *Release Notes*, and the API reference for `proxy`, `proxy.langchain`, `proxy.native.openai`
  - PyPI, `sap-ai-sdk-gen` (with release history), and the docs at `sap.github.io/ai-sdk` (*Overview*, *Release Notes*)
  - SAP Help, *Libraries and SDKs*
  - SAP Developer Center, *Prompt LLMs in the generative AI hub in SAP AI Core & Launchpad* (all steps)
  - SAP Learning (AIG02), three lessons on SAP Cloud SDK for AI
  - SAP Community, *Using the Python SDK for SAP Data Tasks* (part 2) and part 1 of that series. Both are labelled "GenAI Assisted Content" and contain errors, so they were used only for practical tips.
- **Installed and inspected:** `sap-ai-sdk-gen[all]==7.6.0` in a throwaway virtual environment. The SDK's own code was read for credential order, deployment discovery and selection, and `init_llm` routing.
- **Run with Python 3.12 and the installed SDK:** `sdk_under_the_hood.py` and `retries_429.py` against local stand-ins; outputs as shown.
- **Run against a local stand-in for SAP AI Core (21 Dec 2026):** the six blocks in 7.2 and 7.4 to 7.7, with `sap-ai-sdk-gen[all]` 7.6.0. One print was added to the 7.2 block, which printed nothing.
  - The stand-in answers each provider in its own format: OpenAI chat completions and the Responses API, Gemini `generateContent` and its streaming form, Bedrock `Converse` and `InvokeModel`, and the batch service. Every model answer is scripted, and the batch job reports `COMPLETED` at once.
  - What the SDK sent, as the stand-in saw it:
    - the 7.2 client put `hr-skills-ai` in the `AI-Resource-Group` header
    - `parse` sent a strict JSON schema (`"strict": true`, `additionalProperties: false`) named after the Pydantic class
    - `init_llm` sent Claude through `InvokeModel` in Anthropic's message format, not `Converse`
    - `init_llm` sent `temperature` 0.0 and `top_p` 1.0 to all three models: its own defaults
  - The `UserWarning` in 7.5 is printed by the SDK itself, as shown.
- **Checked, not run:** the profile file block is valid JSON; real calls need an AI Core tenant.
- **Differences in SAP's material, handled above:**
  - old package name in a tutorial and a course
  - LangChain 0.x imports
  - PyPI's text on the default install
  - the credential order in the newer docs
  - the model note cited as "343776" in the README
  - retired example models (for example Llama 3.1 in a course lesson)

## Sources and further reading

**SAP Cloud SDK for AI (Python)**
- Docs (help.sap.com, v7.2.0): https://help.sap.com/doc/generative-ai-hub-sdk/CLOUD/en-US/index.html
- *Native Client Integrations*: https://help.sap.com/doc/generative-ai-hub-sdk/CLOUD/en-US/_reference/gen_ai_hub.html
- *Streaming*: https://help.sap.com/doc/generative-ai-hub-sdk/CLOUD/en-US/_reference/streaming.html
- *Async examples*: https://help.sap.com/doc/generative-ai-hub-sdk/CLOUD/en-US/_reference/async-examples.html
- *LLM Batch Service*: https://help.sap.com/doc/generative-ai-hub-sdk/CLOUD/en-US/_reference/batch-service.html
- *Release Notes*: https://help.sap.com/doc/generative-ai-hub-sdk/CLOUD/en-US/_reference/RELEASE_NOTES.html
- Newer docs and release notes: https://sap.github.io/ai-sdk/docs/python/overview
- PyPI, `sap-ai-sdk-gen`: https://pypi.org/project/sap-ai-sdk-gen/

**SAP Help, tutorial, course, community**
- SAP Help, *Libraries and SDKs*: https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/libraries-and-sdks
- SAP Developer Center, *Prompt LLMs in the generative AI hub*: https://developers.sap.com/tutorials/ai-core-generative-ai.html
- SAP Learning (AIG02), *Identifying the Need for Using SAP Cloud SDK for AI*: https://learning.sap.com/courses/solve-your-business-problems-using-prompts-and-llms-in-sap-generative-ai-hub/identifying-the-need-for-using-sap-cloud-sdk-for-ai
- SAP Community, *Using the Python SDK for SAP Data Tasks*: https://community.sap.com/t5/artificial-intelligence-blogs-posts/sap-generative-ai-hub-using-the-python-sdk-for-sap-data-tasks-part-2-of-6/ba-p/14346573

Previous: [SAP AI Core and AI Launchpad](ai-core-launchpad.md) · Next: [The orchestration service](orchestration-service.md)
