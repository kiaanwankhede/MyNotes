# Hands-on: Call LLMs through the generative AI hub from Python

*Use one SAP service key to call OpenAI, Gemini and embedding models from Python, through SAP AI Core's generative AI hub, with structured output, streaming and tool calls.*

## 5.1 How a call travels

```mermaid
flowchart LR
    NB["Your notebook<br/>(Python)"] -- "OpenAI- or Gemini-style call" --> SDK["SAP Cloud SDK for AI<br/>(sap-ai-sdk-gen)"]
    KEY["Service key<br/>(client ID, secret, URLs)"] -. "settings" .-> SDK
    SDK -- "token" --> UAA["Authorization server<br/>/oauth/token"]
    SDK -- "request + token" --> AIC["SAP AI Core<br/>resource group"]
    AIC --> DEP["Deployment<br/>(one model)"]
    DEP --> PROV["Model provider<br/>(OpenAI, Google, Anthropic…)"]
```

- **SAP AI Core** runs AI workloads on BTP. Its **generative AI hub** gives you hosted LLMs through **deployments**: one running instance per model, each with an ID.
- **A resource group** separates deployments within one AI Core tenant. The course uses `default`.
- **The SDK wraps the providers' own Python SDKs.** You write familiar code (`chat.completions.create`, `client.models.generate_content`), and the SDK handles the token and routes the call through AI Core.
- **Who writes this (trainer):** not a fallback for when AI Launchpad is down. Application teams now have AI developers who build AI services in Python, Java or JavaScript for the web and mobile apps. SAP expects citizen developers on the low-code tools and pro-code developers on the SDK.
- **Plan:** the generative AI hub is available only on AI Core's **extended** plan (SAP Help, *Service Plans*).
  - SAP Help lists two plans today, *standard* and *extended*, both for enterprise accounts. You can upgrade from standard to extended, but not back.
  - To try the hub first, SAP offers a **30-day basic trial**. SAP's older setup tutorial still mentions a free tier; the *Service Plans* page doesn't (checked 21 Nov 2026).

## 5.2 Set up

**Step 1: Get a service key**

1. BTP cockpit → your subaccount → *Instances and Subscriptions*.
2. Open the SAP AI Core instance → *Service Keys* → create one or copy an existing one.
   - **Create** opens *New Service Key*: type a name, leave the binding parameters empty, and choose **Create**. Then **Download** the key, a JSON file.

![BTP cockpit, the SAP AI Core instance (plan extended) in Instances and Subscriptions, with the New Service Key dialog: Service Key Name "key", Configure Binding Parameters (upload a JSON file or type JSON), Create and Cancel; account, subaccount, instance and environment names and the instance ID are pixelated](images/aicore-service-key.png)

3. Save it as `key.json` next to the notebook. It has this shape (placeholders shown):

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
> - `clientsecret` lets anyone call models on your company's bill. Never commit `key.json`; add it to `.gitignore`.
> - Don't print the key in a notebook: saved outputs travel with the file.
> - Better homes than the project folder: `~/.aicore/config.json`, which the SDK reads by default, or an X.509 certificate instead of a secret (both in SAP's SDK docs).
> - Leaked? Delete the service key in the cockpit and create a new one.

**Step 2: Install the SDK**

```bash
pip install "sap-ai-sdk-gen[all]"      # OpenAI, Google and Amazon models, plus LangChain
pip install "sap-ai-sdk-gen[google]"   # or just OpenAI + Gemini
```

- The plain `pip install sap-ai-sdk-gen` brings **OpenAI models only**. Without the `[google]` extra, the Gemini import fails with *No module named 'google'* (seen when I tested 7.4.1).
- It was called the *generative AI hub SDK* until it was renamed. The import names (`gen_ai_hub`) did not change, so older code still runs.
- The course's own route: install **uv**, put the notebook, its `pyproject.toml` and `key.json` in one folder, run `uv sync`, and pick the `.venv` kernel in VS Code.
  - **Open the folder** in VS Code or the **Antigravity IDE** (*File → Open Folder*, then trust the author). Google's *Antigravity* chat app is a different product with no file view; install the one called *Antigravity IDE*.
  - **Read the README first.** It lists the extensions, the uv install command for Windows and Mac, and the steps. Run commands in the built-in terminal (*Terminal → New Terminal*).
  - `uv sync` reads `pyproject.toml` (the dependencies, such as `sap-ai-sdk-gen`, and the Python version) and builds `.venv`.
    - `pyproject.toml` is uv's answer to pip's `requirements.txt`: it also pins the Python version and names the environment (trainer).
    - uv is written in Rust, which is why it installs much faster than pip. The course uses only `uv sync` (trainer).
  - The IDE's AI assistant can do the setup from the README if you ask it to. Check what it ran.
  - **No IDE yet?** Google Colab runs the same notebook in a browser with a Google account (trainer). It means uploading the service key to Google, so use it for a throwaway key only.

![The aicore-handson folder in the Antigravity IDE: key.json, native-client.ipynb, pyproject.toml and README.md in the Explorer; the README preview shows What You'll Need (a computer, an SAP AI Core service key from your BTP subaccount, about 15 minutes), Step 1: Install VS Code, and Install the Python & Jupyter Extensions](images/aicore-ide-readme.png)

**Step 3: Load the key into the SDK's settings**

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

✅ *Verified: with a placeholder key, the SDK resolved both URLs with their suffixes (details at the end).*

- The SDK looks for settings in this order: **environment variables**, then a **config file** (`~/.aicore/config.json`, or a profile), then **`VCAP_SERVICES`** when the code runs on Cloud Foundry.
- SAP's docs show the full URLs (`…/oauth/token`, `…/v2`). The course notebook passes the key's URLs as they are. Both work: SDK 7.4.1 adds the missing endings itself.

> [!WARNING]
> **⚠️ Pitfall: import order**
> - `from gen_ai_hub.proxy.native.openai import chat` builds a client straight away.
> - With no settings yet, it fails: *No credentials found in any source*.
> - Load the key first, then import.

## 5.3 The calls, one table

<!-- Kept as one table on purpose (9 Dec 2026, at Hitesh's request): one row per call, the code on the left, what it does on the right. When a later pass re-reads Lecture 15, Lecture 16 or the course notebook, add any new fact as a bullet in the matching row. Do not expand this table back into one section per call. -->

Each row is one call from the course notebook: the code on the left, what it does and what the class said about it on the right. The three OpenAI-style clients (`chat`, `responses`, `embeddings`) and the Gemini `Client` all go through the key loaded in 5.2.

<table>
<thead><tr><th>Code example</th><th>What it does</th></tr></thead>
<tbody>
<tr>
<td><strong>See which models you can use</strong>
<pre><code class="language-python">from gen_ai_hub.proxy.core.proxy_clients import get_proxy_client
proxy_client = get_proxy_client("gen-ai-hub")
for d in proxy_client.get_deployments():
    print(f"{d.model_name:40s} {d.deployment_id}")</code></pre></td>
<td><ul>
<li>Lists the deployments in your resource group. The course tenant showed GPT, Gemini, Claude and embedding models; yours will differ, so run this cell first.</li>
<li>SAP keeps the list of models available in the generative AI hub in an SAP Note, linked from the SDK docs.</li>
<li>A call by model name fails with a <code>ValueError</code> from <code>select_deployment</code> when no deployment of that model exists. The orchestration deployment does not count: it serves AI Launchpad's chat and orchestration only.</li>
<li>No deployment? Create a configuration and a deployment in AI Launchpad (<a href="tutorial-ai-core-generative-ai.md">chapter 11.3</a>). In class the executable was <em>azure-openai</em> for GPT models; Claude comes through <em>aws-bedrock</em>, Gemini through <em>gcp-vertexai</em>. When it is <em>RUNNING</em>, run this cell again.</li>
<li>The course's failing cell also used the legacy <code>completions.create(prompt=…)</code>, which continues a text and takes no messages. OpenAI, Anthropic and Google have deprecated it; use Chat Completions (next row).</li>
</ul></td>
</tr>
<tr>
<td><strong>Chat: a conversation as a list of messages</strong>
<pre><code class="language-python">from gen_ai_hub.proxy.native.openai import chat
messages = [
    {"role": "system", "content": "You are an SAP AI expert who helps functional consultants."},
    {"role": "user", "content": "What is the difference between SAP AI Core and SAP AI Launchpad?"},
]
response = chat.completions.create(model_name="gpt-4o-mini", messages=messages)
print(response.choices[0].message.content)
print(response.usage.total_tokens, "tokens")</code></pre></td>
<td><ul>
<li><code>system</code> sets the rules, <code>user</code> asks, <code>assistant</code> holds earlier answers for multi-turn context (<a href="../llm/prompt-engineering.md">prompt engineering</a>).</li>
<li><strong>Pick the model by name or by deployment ID.</strong> <code>model_name="gpt-4o-mini"</code> goes to any deployment of that model, with no load balancing (course): fine for learning. <code>deployment_id="d123…"</code> pins one deployment, which production needs for reproducible results.</li>
<li><strong>One deployment per app</strong> (course advice): apps that share a deployment share its rate limit, so a spike in one slows the others.</li>
<li>The response also carries <code>content_filter_results</code>: the hub's safety filter verdicts for each answer.</li>
</ul></td>
</tr>
<tr>
<td><strong>Responses API: instructions plus input, no message list</strong>
<pre><code class="language-python">from gen_ai_hub.proxy.native.openai import responses
r = responses.create(
    model="gpt-5",
    instructions="You are an SAP AI expert. Keep answers short and practical.",
    input="Why call LLMs through the generative AI hub instead of the provider directly?",
)
print(r.output_text)</code></pre></td>
<td><ul>
<li>Added to the SDK in <strong>6.10.0</strong> (SAP release notes). Older SDKs don't have <code>responses</code>.</li>
<li>Chat Completions returns a nested object with the text in <code>choices[0].message.content</code>; Responses puts it in <code>output_text</code>.</li>
<li>Both stay supported. Use Responses when you only need the text for a user, Chat Completions when you want the other fields (course).</li>
<li><strong>Where it's going (trainer):</strong> Chat Completions is still the most used, but new projects are moving to Responses, which also covers reasoning, tools and context. He expects Chat Completions to become legacy in time, as Completions did.</li>
</ul></td>
</tr>
<tr>
<td><strong>Structured output: Pydantic defines the answer</strong>
<pre><code class="language-python">from pydantic import BaseModel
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
print(r.output_parsed.name)</code></pre></td>
<td><ul>
<li>You get a validated Python object instead of text to parse. Use it to turn a ticket or an email into fields you can post to S/4HANA.</li>
<li><strong>Why it matters (trainer):</strong> a model returns text, which is why AI Launchpad and Joule Studio inputs are always strings. <code>response_format</code> is the code form of the orchestration's Response Format module (<a href="tutorial-launchpad-orchestration.md">chapter 4.2</a>).</li>
<li><strong>Types are enforced.</strong> In class (Lecture 16), a <code>price: int</code> field came back as the number <code>500</code>, not the text <code>"500"</code>.</li>
<li>More on schemas: <a href="../pydantic/05-validating-llm-output.md">Pydantic: validating LLM output</a>.</li>
</ul></td>
</tr>
<tr>
<td><strong>Gemini and streaming through the same key</strong>
<pre><code class="language-python">from gen_ai_hub.proxy import get_proxy_client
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
    print(chunk.text, end="")</code></pre></td>
<td><ul>
<li>Same key, same governance, a different provider. Comparing models on your own SAP tasks needs no new setup.</li>
<li>Needs the <code>[google]</code> or <code>[all]</code> extra; the plain install fails with <em>No module named 'google'</em>.</li>
<li>Stream when a person is waiting, as in a chat UI; the first words show in a fraction of the total time.</li>
<li>The response also reports <code>thoughts_token_count</code> for thinking models. Those tokens are billed too.</li>
<li><strong>Code that can switch providers (course, Lecture 16).</strong> Most providers now also offer OpenAI-compatible endpoints. To change provider by changing only the model name, the course uses LangChain, which the SDK supports (<a href="tutorial-rag-grounding-genai-hub.md">chapter 7</a> uses it). LangChain began as the vendor-neutral layer when every provider had its own API; the trainer said Joule's own stack runs on it, so SAP treats it as the standard.</li>
</ul></td>
</tr>
<tr>
<td><strong>Tool calling: let the model call your function</strong>
<pre><code class="language-python">from google.genai import types
from gen_ai_hub.proxy import get_proxy_client
from gen_ai_hub.proxy.native.google_genai import Client
def get_order_status(order_id: str) -&gt; str:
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
print(r.text)</code></pre></td>
<td><ul>
<li>The Gemini SDK reads the function's <strong>name, type hints and docstring</strong> to describe the tool, and runs the loop for you: your question and the tool description go to the model, the model asks for <code>get_order_status("4500001234")</code>, your code runs it, the result <em>shipped</em> goes back, and the model answers in words.</li>
<li>Write good docstrings: they are the only thing the model knows about your tool.</li>
<li>The course does it twice: a dummy weather function, then a real one calling the free Open-Meteo API. In a project, the function calls S/4HANA or SuccessFactors instead.</li>
</ul></td>
</tr>
<tr>
<td><strong>Embeddings: text to vectors</strong>
<pre><code class="language-python">from gen_ai_hub.proxy.native.openai import embeddings
e = embeddings.create(
    input="SAP AI Core runs AI workflows and serves models on SAP BTP.",
    model_name="text-embedding-ada-002",
)
vector = e.data[0].embedding
print(len(vector))          # 1536 in the course run</code></pre></td>
<td><ul>
<li>Similar meanings give vectors that are close together. That powers semantic search, duplicate-ticket detection, classification and RAG (<a href="../llm/prompt-engineering.md">Prompt engineering</a>, grounded prompts).</li>
<li>Store the vectors in a vector store, for example the SAP HANA Cloud vector engine, and search them before you prompt (<a href="tutorial-rag-grounding-genai-hub.md">chapter 7</a>).</li>
</ul></td>
</tr>
</tbody>
</table>

## 5.4 When it fails

| Symptom | Likely cause | Fix |
|---|---|---|
| *No credentials found in any source* | Clients imported before the settings were loaded | Run `load_aicore_key()` first, then import |
| *No module named 'google'* | Plain install has no Gemini support | `pip install "sap-ai-sdk-gen[google]"` |
| *No module named 'botocore'* when importing `gen_ai_hub.proxy.langchain…` | The SDK's LangChain package also loads its Amazon module | `pip install "sap-ai-sdk-gen[all]"` ([chapter 7](tutorial-rag-grounding-genai-hub.md)) |
| *No module named 'gen_ai_hub'* | Wrong notebook kernel | Select the `.venv` kernel, or run `uv sync` again |
| *401 Unauthorized* | Expired or wrong service key | Create a new key in the cockpit |
| *Deployment not found* | An example ID from someone else's tenant | List your deployments (5.3) and use one of yours |
| `ValueError` from `select_deployment` when you call by `model_name` | No deployment of that model in your resource group; the orchestration deployment doesn't count | Create a configuration and a deployment in AI Launchpad (5.3) |
| `responses` missing | SDK older than 6.10.0 | Upgrade `sap-ai-sdk-gen` |
| Calls still use the old resource group after you change `os.environ` | The settings were read when the client was first built (course) | Restart the kernel, then run the cells from the top |
| *404 Not Found* from a saved orchestration | The deployment ID is from another resource group | Use the orchestration deployment in `AICORE_RESOURCE_GROUP` (5.6) |
| *Extra inputs are not permitted* (`extra_forbidden`) under `final_result.usage` | SDK 6.10.0 rejects response fields it doesn't know | Upgrade to 7.4.1 or later, run `uv sync`, restart the kernel (5.6) |

## 5.5 Things to watch

- **Model names change.** Providers retire versions; list your deployments before hard-coding a name.
- **Every call costs.** The usage block in each response shows prompt, completion and thinking tokens. Log it.
- **The SDK can also call the orchestration service** (templating, filtering, masking in one pipeline). This tutorial calls models directly, as the course does; 5.6 runs a saved orchestration (Lecture 16).

> [!IMPORTANT]
> **🏭 In production**
> - Keep keys out of code: bind AI Core to your app on BTP (`VCAP_SERVICES`) or use a secret store, and rotate keys.
> - Pin a deployment ID per environment, and test a new model version before switching.
> - Put a timeout and a retry with back-off around every call; rate limits apply per deployment.
> - Store prompts and responses only after masking personal data. The hub filters content, but your logs are your responsibility.
>
> *Added by Claude*

## 5.6 Run a saved orchestration from Python

*As in class (Lecture 16): an orchestration built and saved in AI Launchpad ([chapter 4](tutorial-launchpad-orchestration.md)), run from the notebook with the SDK's orchestration v2 client.*

- **Design in AI Launchpad, consume from code (trainer):** the Launchpad is where you build and test an orchestration; applications run it through this call. The SDK docs' *Snippets* pages hold this and the other examples in the course notebook.

**What you need**

- The **configuration ID of the saved version.** Each version has its own: in class, versions 0.0.1 and 0.0.2 of one configuration had different IDs.
- The ID of a **running orchestration deployment** in the resource group set in `AICORE_RESOURCE_GROUP`.
  - AI Launchpad creates one when you first build an orchestration. Otherwise create one for the scenario *orchestration*, as in [chapter 11.3](tutorial-ai-core-generative-ai.md) but with that scenario.
  - An ID from another resource group gives *404 Not Found*.
- `sap-ai-sdk-gen` **7.4.1 or later** (step 5).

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

**Steps (as in class)**

1. In AI Launchpad, save the orchestration and copy the configuration ID of the version you want. The class used a mail analyser (urgency, sentiment, category) and a trip planner with the variables `days` and `dest`.
2. Copy the ID of the orchestration deployment (*ML Operations → Deployments*) in the same resource group.
3. Put both into the cell, as in SAP's SDK docs, and run it.

![A notebook cell: from gen_ai_hub.orchestration_v2 import OrchestrationService and CompletionRequestConfigurationReferenceByIdConfigRef; OrchestrationService(config_ref=CompletionRequestConfigurationReferenceByIdConfigRef(id=…), deployment_id=…) for the configuration Mail_analyzar_A007 0.0.1, then result = service.run() # no placeholders in this config, and print(result.final_result.choices[0].message.content) (IDs pixelated)](images/python-saved-config-run.png)

4. **On SDK 6.10.0 it failed** with *Extra inputs are not permitted*. The service had answered, but the SDK's response models rejected fields they didn't know, under `final_result.usage.prompt_tokens_details`.

![The traceback through gen_ai_hub/orchestration_v2/service.py, run(): "Extra inputs are not permitted [type=extra_forbidden, input_value=0, input_type=int]" and, for final_result.usage.prompt_tokens_details.cache_creation_token_details, "Extra inputs are not permitted" with input_value {'ephemeral_5m_input_toke…ral_1h_input_tokens': 0} (the deployment ID pixelated)](images/python-extra-inputs-error.png)

5. **Fix:** raise the version in `pyproject.toml`, run `uv sync` and restart the kernel. The class pinned `"sap-ai-sdk-gen[all]>=7.5.0,<7.6.0"`, and `uv sync` replaced 6.10.0 with 7.5.0.
   - SAP's release notes for **7.4.1** (23 Sep 2026): "Decreased response validation strictness in order to tolerate extra fields". So 7.4.1 is the first version with the fix; the trainer said 7.4.

![pyproject.toml with the dependencies ipykernel>=6.29.5, pandas>=2.2.3 and "sap-ai-sdk-gen[all]>=7.5.0,<7.6.0"; in the terminal, uv sync upgrades LangChain packages and replaces sap-ai-sdk-gen==6.10.0 with sap-ai-sdk-gen==7.5.0](images/python-sdk-upgrade.png)

6. **Run again.** The mail analyser returned urgency *high*, sentiment *negative* and category *emergency repair*; the trip planner, a 3-day Kyoto itinerary.

![The cell for the configuration with variables (version 0.0.2; IDs and part of its name pixelated): service.run(placeholder_values={"days": "3", "dest": "Kyoto"}) finished in 27.5 s and printed "3-Day Kyoto Travel Itinerary", starting with Day 1: Eastern Kyoto, temples and traditional culture](images/python-saved-config-variables.png)

- **Override part of a saved configuration** (SDK docs): pass a partial configuration with the reference, for example to change only the model: `service.run(config=partial_config, config_ref=config_ref)`.
- **Without `deployment_id`,** the service picks a running orchestration deployment; with several, the most recently created one (SDK docs).

## 🧪 Try it hands-on

*Added by Claude: SAP's own tutorials in this book that let you try what this chapter teaches.*

- **Set up the SDK and service key:** the keys in [Set Up Tools to Connect With SAP AI Core](tutorial-ai-core-setup.md) (8.1), then the Python SDK setup step in [Consumption of GenAI models Using Orchestration(V2)](tutorial-ai-core-orchestration-consumption-v2.md) (12.3.1)
- **Orchestration from code:** [Consumption of GenAI models Using Orchestration(V2)](tutorial-ai-core-orchestration-consumption-v2.md), then [Leveraging Orchestration(V2) Capabilities](tutorial-ai-core-orchestration-consumption-opt-v2.md)
- **Images in, text out:** [Multimodal Response Assistant Chatbot](tutorial-ai-core-genaihub-multimodal-usage.md)
- **Many requests in one job:** [Batch Consumption](tutorial-ai-core-genaihub-batch-consumption.md)

## Check yourself

<details class="qa"><summary>Why does importing the chat client fail before you load the key?</summary>

- Importing `chat` creates a client at once, and the client looks for settings straight away.
- With none in the environment, config file or `VCAP_SERVICES`, it stops with *No credentials found in any source*.
- **Stronger answer:** load settings first, or pass your own `proxy_client` built from explicit credentials.

</details>

<details class="qa"><summary>Model name or deployment ID: which would you use in production, and why?</summary>

- A **deployment ID** pins one running model version, so answers stay reproducible.
- A **model name** follows whatever deployment of that model exists: fine for learning.
- **Stronger answer:** store the ID per environment (dev, test, prod) in configuration, not in code.

</details>

<details class="qa"><summary>What does the generative AI hub add over calling OpenAI or Google directly?</summary>

- One key and one contract for many providers, with SAP's content filtering and access control on BTP.
- Switching providers needs no new security setup.
- **Stronger answer:** it needs the AI Core extended plan, so the trade-off is cost and setup against governance.

</details>

<details class="qa"><summary>A saved orchestration runs in AI Launchpad, but from Python it returns 404 Not Found. What do you check?</summary>

- The deployment ID: a running orchestration deployment in the resource group set in `AICORE_RESOURCE_GROUP`.
- The configuration ID: each saved version has its own.
- **Stronger answer:** after changing the resource group in `os.environ`, restart the kernel; the client keeps the settings it read first.

</details>

## How this page was checked

- **Course files read in full on 21 Nov 2026:** `aicore-handson/README.md` and `native-client.ipynb` (27 cells, with the course run's outputs).
- **Not read:** `pyproject.toml` (Drive shows no preview). **Never opened:** `key.json`, which is a service key.
- **Installed and checked on 21 Nov 2026:** `sap-ai-sdk-gen` 7.4.1 with the `[google]` extra (google-genai 2.23.0), in a throwaway folder, with a placeholder key. Nothing called SAP. The check confirmed:
  - `chat.completions.create` and `parse`, `responses.create` and `parse`, `embeddings.create`, `get_deployments`, and the Gemini `generate_content` and `generate_content_stream` calls exist
  - `deployment_id` and `model_name` are accepted by `create`
  - importing before the settings exist fails; the SDK adds `/oauth/token` and `/v2` when they are missing
  - the `load_aicore_key` and tool function snippets ran
- **Not run:** any call to a model; they need a real AI Core extended-plan tenant.
- **SAP's docs read on 21 Nov 2026:**
  - the SDK README and release notes (6.10.0 added the Responses API)
  - the provisioning tutorial (pre-read and step 1: extended plan required)
  - SAP Help's *Service Plans* page and SAP's AI Core trial page. The 5.1 plan note was corrected to follow them, the same day.
- **Left out:** the course tenant's deployment IDs, which appear in the notebook's saved outputs.
- **Lecture 15 recording (BT192):** captions 2:10 to 3:08 read in full: the service key, the IDE setup, creating deployments, model name vs deployment ID, Chat Completions vs Responses.
  - **Review (8 Dec 2026), at your request:** re-read in full against this page. Added the trainer's notes on `pyproject.toml` and Google Colab (5.2). The 10 frames are already 1,300 wide.
  - 10 frames at 1080p: 2:15:00 and 2:18:52 (5.2); 2:35:20, 2:37:08, 2:37:42, 2:39:35, 2:44:20, 2:45:05, 2:50:20 and 2:51:02 (5.3).
  - **Cut (9 Dec 2026), at your request:** the Launchpad deployment walkthrough left 5.3, since [chapter 11.3](tutorial-ai-core-generative-ai.md) has it from SAP's tutorial. Its five frames (2:37:08 to 2:45:05) are no longer on this page.
  - **Rewrite (9 Dec 2026), at your request:** the former 5.3 to 5.7, one section per call, became the one table in 5.3: code on the left, bullets on the right. Nothing from the class was dropped except the tool-calling sequence diagram, now a bullet, and the frames at 2:35:20 and 2:51:02. 5.8 to 5.10 became 5.4 to 5.6. **Keep it a table:** a later pass adds new facts as bullets in the matching row and does not expand it back into sections.
  - Pixelated: the avatar; the account, subaccount, instance and environment names; the instance ID; and deployment, configuration and response IDs.
  - Not checked in the SDK: that a call by model name picks any matching deployment without load balancing (the course's statement).
- **Lecture 16 recording (BT193):** captions 1:58 to 3:05 read in full: the legacy Completions cell, structured output and LangChain (5.3), restarting the kernel (5.4) and a saved orchestration run from code (5.6).
  - **Review (8 Dec 2026), at your request:** re-read in full against this page. Added who writes pro-code (5.1), uv and Rust (5.2), the trend to Responses, why typed output matters and LangChain as SAP's standard (5.3) and design-versus-consume (5.6). One frame (5.6, 3:02:16) is 1,037 wide: the trainer's IDE window filled only part of the screen, so a recapture would not widen it.
  - 4 frames at 1080p: 2:52:40, 2:54:18, 3:00:45 and 3:02:16 (5.6). Pixelated: configuration and deployment IDs, and the trainer's name in a configuration name.
  - Read on 6 Dec 2026: SAP's SDK docs, *Orchestration Service V2 API* (`config_ref`, how the deployment is found), and the release notes (7.4.1 relaxed response validation). PyPI lists 7.5.0 on 27 Nov 2026; SAP's release notes have no 7.5.0 entry yet.
  - Not run: the 5.10 code. It needs a tenant with a saved configuration and an orchestration deployment, and no SDK was installed for this check.

## Sources

- Mentors Pool course Drive: `aicore` › `aicore-handson` (README, `native-client.ipynb`) (BT052)
- Mentors Pool course, Lecture 15 recording (BT192)
- Mentors Pool course, Lecture 16 recording (BT193)
- SAP, *SAP Cloud SDK for AI (Python) - generative*: https://help.sap.com/doc/generative-ai-hub-sdk/CLOUD/en-US/_reference/README_sphynx.html
- SAP, SDK release notes: https://help.sap.com/doc/generative-ai-hub-sdk/CLOUD/en-US/_reference/RELEASE_NOTES.html
- SAP, SDK release notes from 7.3.0 on: https://sap.github.io/ai-sdk/docs/python/release-notes
- SAP, *Orchestration Service V2 API* (SDK docs): https://sap.github.io/ai-sdk/docs/python/examples/orchestration-service2
- PyPI, `sap-ai-sdk-gen` release history: https://pypi.org/project/sap-ai-sdk-gen/#history
- SAP Developer Center, *Set up Generative AI Hub in SAP AI Core*: https://developers.sap.com/tutorials/ai-core-genaihub-provisioning.html
- SAP Help, *Service Plans* (SAP AI Core): https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/service-plans
- SAP, *SAP AI Core trial*: https://www.sap.com/products/artificial-intelligence/core-ai-trial.html

Previous: [Hands-on: Build an orchestration pipeline in SAP AI Launchpad](tutorial-launchpad-orchestration.md) · Next: [Hands-on: Translate text and documents with SAP Translation Hub from Python](tutorial-translation-hub-python.md)
