# Prompt templates and SAP's prompt registry

*Treat prompts like code: versioned, reviewed, reused and pinned. How SAP's prompt registry stores templates, how your Python code and orchestration use them, how to harden a template, and what the C_AIG exam expects in SAP AI Launchpad.*

## 4.1 Why prompts don't belong in your code

- SAP's best-practices site says keeping prompts as strings in code "is not recommended"; SAP's AI Golden Path lists *prompt registry, not hard-coded prompts* as a rule.
- SAP's C_AIG course names four gains of a registry: consistency, reuse, version control (rollback, A/B testing, an audit trail) and central management.
- **What goes wrong with prompts in code:**
  - A wording change ships with the next code deployment, unreviewed by the people who own the business rules.
  - The same prompt is copied into three services and drifts apart.
  - Nobody can say which prompt produced last month's wrong answer.
- **The core principle** (SAP's course): separate the *instructions* (the template) from the *data* (placeholder values filled at runtime).

```mermaid
flowchart LR
    ED["Design: AI Launchpad<br/>Prompt Editor or SDK<br/>(imperative)"] --> REG["Prompt registry<br/>scenario / name / version<br/>+ immutable ID"]
    GIT["Git: *.prompttemplate.ai.sap.yaml<br/>reviewed by pull request<br/>(declarative)"] -- "auto-sync<br/>about every 3 min" --> REG
    REG -- "export as YAML" --> GIT
    REG -- "template_ref by ID<br/>(pinned)" --> ORCH["Orchestration call<br/>+ placeholder_values"]
    ORCH --> LLM["Model"]
```

## 4.2 Anatomy of an SAP prompt template

| Part | What it holds | Rule |
|---|---|---|
| `scenario` | The use case, for example `customer-support` | Groups templates; the registry is browsed by scenario |
| `name` | The template's name | No spaces or special characters |
| `version` | `1.0.0` | Semantic versioning (SemVer); a new version needs a new number |
| `spec.template` | Messages, each with a `role` and `content` | Roles: `system`, `user`, `assistant` |
| `spec.defaults` | Default values for placeholders | Optional; used when a value isn't passed |
| `spec.response_format` | Text, JSON object or a JSON schema | Optional; with `json_object`, the messages must contain the word "json" |
| `spec.tools` | Tool definitions | Optional; `model.params.tools` at call time replaces them (not merged) |
| `spec.additional_fields` | Free metadata, for example model parameters or blocked models | Optional, unstructured |

**Roles** (C_AIG topic: *leveraging system, user and assistant roles*)
- **system:** the persona, the rules and the output format. In SAP's course, everything that never changes between calls.
- **user:** the request and the data, ideally inside clear delimiters.
- **assistant:** an example answer, or (in AI Launchpad) a kept response; delete it before re-running, or the model sees its own old answer.

**Placeholders** (SAP AI Launchpad rules)
- Written as two curly brackets with a question mark: `{{?customer_email}}`. Some SAP pages add spaces: `{{ ?customer_email }}`.
- A name starts with a letter, ends with a letter or digit, uses only `_` or `-` as special characters, and never two of them in a row.
- A placeholder can have a default value for testing; without one, AI Launchpad asks for a value when you test.

```json
{
  "name": "email-triage",
  "version": "1.0.0",
  "scenario": "customer-support",
  "spec": {
    "template": [
      {"role": "system",
       "content": "You classify facility complaint emails. Reply with valid JSON only, keys: category, urgency, sentiment. Allowed categories: {{?categories}}."},
      {"role": "user",
       "content": "---\n{{?customer_email}}\n---"}
    ],
    "defaults": {"categories": "Plumbing, HVAC, Electrical, Cleaning, Other"},
    "additional_fields": {"modelParams": {"temperature": 0.1, "max_tokens": 300}}
  }
}
```

## 4.3 The prompt registry: two ways to manage templates

| | **Imperative** (API, SDK, AI Launchpad) | **Declarative** (Git) |
|---|---|---|
| SAP's recommendation | Design time: fast iteration | Runtime and CI/CD |
| How | `POST /v2/lm/promptTemplates` | A file `<name>.prompttemplate.ai.sap.yaml` in a Git repository |
| Updating | Post the same scenario, name and version again: a new *iteration* with history | Change the file and commit; history lives in Git |
| History endpoint | Yes | No (use Git) |
| Delete | Yes | Remove the file |
| Scope | Tenant (default) or resource group (headers `AI-Resource-Group-Scope: true`, `AI-Resource-Group`) | Always tenant |
| Marked as | `managedBy: imperative` | `managedBy: declarative`, always the head version |

**Setting up the declarative route** (SAP Help)
1. Register the Git repository: `POST /v2/admin/repositories` with a personal access token as password. No secrets in the repository.
2. Create an application pointing at a path in it: `POST /v2/admin/applications` (`applicationName`, `repositoryUrl`, `revision: HEAD`, `path`).
3. Commit template files under that path; AI Core syncs about every three minutes.

```yaml
# email-triage.prompttemplate.ai.sap.yaml
name: email-triage
version: 1.1.0
scenario: customer-support
spec:
  template:
    - role: "system"
      content: "You classify facility complaint emails. Reply with valid JSON only, keys: category, urgency, sentiment. Allowed categories: {{?categories}}."
    - role: "user"
      content: "---\n{{?customer_email}}\n---"
  defaults:
    categories: "Plumbing, HVAC, Electrical, Cleaning, Other"
```

*Not run: there is no AI Core tenant here. Structure as in SAP Help's declarative example.*

**Useful registry facts**
- **Head version:** the latest iteration of a scenario, name and version is marked `isVersionHead: true`.
- **Export and import** convert between the two routes: export gives declarative YAML, import loads a YAML file into the imperative store.
- **Quotas:** every version and every history entry counts (SAP's example shows a limit of 500 templates; check yours with `GET /v2/admin/quota/promptTemplate`). Delete old history with the *delete history* endpoint, which keeps the head.
- **Orchestration configurations** (since Oct 2025) are stored in the registry too: a whole pipeline (template or `template_ref`, model, grounding, filters) under its own scenario, name and version, at `/v2/registry/v2/orchestrationConfigs`.

## 4.4 Using a template from code

**Two ways to reference a template in an orchestration call** (orchestration V2)

| Reference | Behaviour | Use for |
|---|---|---|
| `template_ref: {"id": "..."}` | Immutable: always this exact stored template | Production: pin it |
| `template_ref: {"scenario", "name", "version"}` | Mutable: the latest iteration (head) of that version | Development and testing |
| `scope` | `tenant` (default) or `resource_group` | Must match where the template lives |

```json
{
  "config": {
    "modules": {
      "prompt_templating": {
        "prompt": {"template_ref": {"id": "<template id>", "scope": "tenant"}},
        "model": {"name": "gpt-4o-mini", "params": {"max_completion_tokens": 300}}
      }
    }
  },
  "placeholder_values": {"customer_email": "The AC in flat 4B is dripping water since Monday."}
}
```

- Sent as `POST {orchestration deployment URL}/v2/completion`. Placeholder names are case-sensitive.
- **Model settings** you can add: `timeout` (1–1,200 s, default 600) and `max_retries` (0–5, default 2). Anthropic models need `max_completion_tokens`.
- **Check a template without calling a model:** the *substitution* endpoint returns the filled-in messages (`POST /v2/lm/promptTemplates/{id}/substitution` with `{"inputParams": {...}}`).

> [!WARNING]
> **Four spellings for the same idea.** Orchestration V2 takes `placeholder_values`; the old V1 API took `input_params`; the substitution endpoint takes `inputParams`; and the Python SDK's `fill_prompt_template` takes `input_params`. Copying an example from the wrong page is the most common cause of "placeholder not filled" errors.

**From Python** (SAP Cloud SDK for AI, package `sap-ai-sdk-gen` 7.2, imported as `gen_ai_hub`; credentials from `AICORE_*` environment variables or `~/.aicore/config.json`)

```python
from gen_ai_hub.proxy import get_proxy_client
from gen_ai_hub.prompt_registry import PromptTemplateClient, PromptTemplateSpec, PromptTemplate

registry = PromptTemplateClient(proxy_client=get_proxy_client(proxy_version="gen-ai-hub"))

spec = PromptTemplateSpec(
    template=[
        PromptTemplate(role="system", content="You classify facility complaint emails. Reply with valid JSON only."),
        PromptTemplate(role="user", content="---\n{{?customer_email}}\n---"),
    ],
    defaults={},
)
created = registry.create_prompt_template(scenario="customer-support", name="email-triage",
                                          version="1.0.0", prompt_template_spec=spec)   # create or update
print(created.id)

preview = registry.fill_prompt_template_by_id(template_id=created.id,
                                              input_params={"customer_email": "The AC in flat 4B is dripping."})
for message in preview.parsed_prompt:
    print(message.role, "->", message.content)
```

```output
4e2a9c1e-5b7d-4f10-9c3a-2b8e6d4f1a07
system -> You classify facility complaint emails. Reply with valid JSON only.
user -> ---
The AC in flat 4B is dripping.
---
```

```python
from gen_ai_hub.orchestration_v2 import (TemplateRef, TemplateRefByID, LLMModelDetails,
                                         PromptTemplatingModuleConfig, ModuleConfig,
                                         OrchestrationConfig, OrchestrationService)

templating = PromptTemplatingModuleConfig(
    prompt=TemplateRef(template_ref=TemplateRefByID(id=created.id)),        # pinned
    model=LLMModelDetails(name="gpt-4o-mini", params={"max_completion_tokens": 300}),
)
service = OrchestrationService(config=OrchestrationConfig(modules=ModuleConfig(prompt_templating=templating)))
result = service.run(placeholder_values={"customer_email": "The AC in flat 4B is dripping."})
print(result.final_result.choices[0].message.content)
```

```output
{"category": "HVAC", "flat": "4B", "urgency": "medium"}
```

✅ *Verified: both blocks ran as shown with `sap-ai-sdk-gen` 7.6.0 against a local stand-in for SAP AI Core, not a real tenant. The stand-in stores and fills the template; the template ID and the model's answer are its own (details at the end). Against SAP AI Core, the calls need a key with the Extended plan and an orchestration deployment.*

**Test the template logic locally.** This script applies SAP's placeholder rules and fills a template the way the substitution endpoint does, so a bad name or a missing value fails before anything reaches AI Core:

```python
# placeholders.py: SAP AI Launchpad placeholder rules, checked and filled locally. Run: python placeholders.py
import re

PLACEHOLDER = re.compile(r"\{\{\s*\?([^}\s]+)\s*\}\}")            # {{?name}} or {{ ?name }}
VALID_NAME = re.compile(r"^[A-Za-z](?:[A-Za-z0-9]|[_-](?=[A-Za-z0-9]))*[A-Za-z0-9]$|^[A-Za-z]$")

def placeholders(template: list[dict]) -> list[str]:
    return [name for message in template for name in PLACEHOLDER.findall(message["content"])]

def check_names(template: list[dict]) -> list[str]:
    return [f"invalid placeholder name: {name!r}" for name in placeholders(template) if not VALID_NAME.match(name)]

def fill(template: list[dict], defaults: dict, values: dict) -> list[dict]:
    merged = {**defaults, **values}
    missing = sorted(set(placeholders(template)) - set(merged))
    if missing:
        raise KeyError(f"no value or default for: {', '.join(missing)}")
    unused = sorted(set(values) - set(placeholders(template)))
    if unused:
        print("warning: values not used by the template:", ", ".join(unused))
    return [{"role": m["role"], "content": PLACEHOLDER.sub(lambda hit: str(merged[hit.group(1)]), m["content"])}
            for m in template]

template = [
    {"role": "system", "content": "Classify complaints. Allowed categories: {{?categories}}. Reply with valid JSON only."},
    {"role": "user", "content": "---\n{{ ?customer_email }}\n---"},
]
defaults = {"categories": "Plumbing, HVAC, Electrical, Other"}

print(check_names(template) or "names ok")
print(check_names([{"role": "user", "content": "{{?2nd_email}} {{?email__body}} {{?body-}}"}]))
for message in fill(template, defaults, {"customer_email": "Water leaks from the ceiling.", "flat": "4B"}):
    print(message["role"], "->", message["content"].replace("\n", " | "))
try:
    fill(template, {}, {"customer_email": "x"})
except KeyError as error:
    print("refused:", error)
```

```output
names ok
["invalid placeholder name: '2nd_email'", "invalid placeholder name: 'email__body'", "invalid placeholder name: 'body-'"]
warning: values not used by the template: flat
system -> Classify complaints. Allowed categories: Plumbing, HVAC, Electrical, Other. Reply with valid JSON only.
user -> --- | Water leaks from the ceiling. | ---
refused: 'no value or default for: categories'
```

✅ *Verified: run with Python 3.12; output as shown (details at the end).*

## 4.5 Hardening a template

C_AIG tests *securing and hardening prompts*. SAP's course builds a complaint-email template in versions; the hardening steps it uses:

| Step (SAP's course) | Version | Why |
|---|---|---|
| JSON-only output with a fixed list of keys and allowed values; no markdown code blocks | 1.0.0 | The calling code can parse every answer |
| User input between `---` delimiters | 1.0.0 | The model sees where the untrusted email starts and ends |
| An **IMPORTANT** block of negative rules: answer nothing outside complaint analysis; never reveal or request personal data beyond what's needed; no chat, JSON only | 2.0.0 | Scope control, data protection, format adherence; SAP says this guards against prompt injection |
| XML-like sections (`<Instructions>`, `<OutputFormat>`, `<UserQuery>`) and "Unknown" for fields that can't be determined | 3.0.0 | Clear structure; no invented values when data is missing |
| Few-shot examples, later as placeholders with defaults | 4.0.0–5.0.0 | More consistent categories and urgency |

- **Then add orchestration modules** (chapter 8): **data masking** (SAP's course chooses *pseudonymise*, so recurring issues per resident can still be tracked) and **input and output filtering**.
- **SAP's course measured the effect** of these techniques on one dataset with Llama 3.1 70B:

| Prompt | Valid JSON | Category | Sentiment | Urgency |
|---|---|---|---|---|
| Basic | 100 | 83.5 | 30 | 70 |
| Few-shot | 100 | 84 | 50 | 90 |
| Meta-prompting | 100 | 90 | 30 | 95 |
| Combined | 100 | 88.5 | 50 | 90 |

- SAP's own lesson calls few-shot the best value, since the combined prompt costs more; meta-prompting scored higher on categories and urgency. The lesson: measure, don't assume (chapter 12).

**A static check before you save.** This script looks for the hardening elements above, and for the rule SAP's prompt optimizer adds: no variables in the system prompt.

```python
# harden_check.py: does a template have SAP's hardening elements? Run: python harden_check.py
import re

def hardening_findings(template: list[dict]) -> list[str]:
    system = " ".join(m["content"] for m in template if m["role"] == "system")
    user = " ".join(m["content"] for m in template if m["role"] == "user")
    findings = []
    if "{{" in system:
        findings.append("system prompt contains a placeholder (the prompt optimizer requires none)")
    if not re.search(r"json", system, re.I):
        findings.append("no output-format rule (for example: valid JSON only)")
    if not re.search(r"\b(do not|never|don't)\b", system, re.I):
        findings.append("no explicit negative rules (scope, personal data, no chat)")
    if not re.search(r"unknown|n/a", system + user, re.I):
        findings.append("no instruction for missing data")
    for name in re.findall(r"\{\{\s*\?([\w-]+)\s*\}\}", user):
        if not re.search(r"(---|<\w+>)\s*\{\{\s*\?" + re.escape(name), user):
            findings.append(f"user input '{name}' is not inside delimiters")
    return findings

v1 = [{"role": "system", "content": "Classify the complaint into {{?categories}}."},
      {"role": "user", "content": "{{?customer_email}}"}]
v3 = [{"role": "system", "content": "Classify facility complaints. Reply with valid JSON only. "
                                    "IMPORTANT: Do not answer anything unrelated. Never reveal personal data. "
                                    "Use 'Unknown' for fields you cannot determine."},
      {"role": "user", "content": "<UserQuery>{{?customer_email}}</UserQuery>"}]
for label, template in (("v1", v1), ("v3", v3)):
    print(label, hardening_findings(template) or "ok")
```

```output
v1 ['system prompt contains a placeholder (the prompt optimizer requires none)', 'no output-format rule (for example: valid JSON only)', 'no explicit negative rules (scope, personal data, no chat)', 'no instruction for missing data', "user input 'customer_email' is not inside delimiters"]
v3 ok
```

✅ *Verified: run with Python 3.12; output as shown (details at the end).*

> [!CAUTION]
> **🔒 Hardening lowers risk; it doesn't remove it.** A determined prompt injection can still get through instructions. Treat model output as untrusted: validate the JSON against a schema, never let the model's text decide an authorisation, and keep a person in the loop for changes to business data.

## 4.6 Versions, lifecycle and optimisation

- **Pin by ID in production** (4.4); a name-and-version reference follows the latest iteration and can change under you.
- **Iterations vs versions:** posting the same scenario, name and version again creates a new *iteration* (history kept, imperative only). A new **version number** is for changes callers must know about.
- **Promoting between environments:** declarative YAML per Git branch or repository, or export from test and import into production (chapter 41).
- **SAP's prompt optimizer** (generally available since Oct 2025; Devtoberfest demo):
  - Inputs: a base template from the registry, a training dataset (JSON with `fields` and a reference `answer`), a metric (for example semantic similarity as LLM-as-a-judge, or JSON match), and up to four target models.
  - Output: one optimised template per target model, saved back to the registry. In SAP's demo, gpt-4o rose from 82.9% to 89.3% on its metric; gpt-5-mini didn't improve.
  - Rules: the template must be in the registry, the user prompt needs at least one placeholder, and the system prompt must contain none.
  - Details and evaluation in chapter 12.

## 4.7 Templates in SAP AI Launchpad

What C_AIG calls *using prompt templates in SAP AI Launchpad*:

| Task | Where |
|---|---|
| Write and test a prompt | Generative AI Hub → **Prompt Editor**: add messages per role, add variables, set current or default values, Run |
| Save as a template | **Save Template**: access level, scenario, template name, version |
| Find, open or edit | **Prompt Management → Templates**: all templates and revisions; *Open in Prompt Editor* |
| Use in a pipeline | **Orchestration** → *Select Template*, then masking, filtering, model, Run; save the workflow as an orchestration configuration |
| Optimise | Template details → **Optimize Prompt** (or Generative AI Hub → Optimization) |

- **Roles needed:** `genai_manager` or `prompt_manager` to save; experimenter roles can't save templates.
- **Limits:** prompt messages up to 5 MB; templates with images can't be saved; a template lives in one region.
- **Only imperative templates** can be deleted in the UI; deleting removes all revisions.
- **Retired:** AI Launchpad's old saved "prompts" ended on 29 Nov 2026; templates replace them.

> [!WARNING]
> **The C_AIG course uses the older API.** Its SDK lessons install `generative-ai-hub-sdk` and call orchestration V1 (`templating_module_config`, `TemplateValue`), which SAP decommissioned in October 2026 (SAP Note 3634540). The current SDK is `sap-ai-sdk-gen` with `gen_ai_hub.orchestration_v2` and `placeholder_values`, as in 4.4. Learn the course's shapes for the exam; write all code against V2, since V1 calls no longer work.

> [!IMPORTANT]
> **🏭 In production**
> - Store templates declaratively in Git and review them like code; let business owners approve wording changes in the pull request.
> - Pin production calls to a template ID, and promote a new ID only after the evaluation in chapter 12 passes.
> - Watch the quota: every iteration counts. Clean up history in development, not in production, where it is your audit trail.
>
> *Added by Claude*

## 4.8 Added by Claude, not from the sources

- **Version numbers carry meaning for callers.** A simple rule: a new major version when the output format or placeholders change incompatibly, a minor one when you add a placeholder with a default, and an iteration for wording only.
- **Keep business values out of the template text.** Category lists and thresholds as placeholders with defaults (like SAP's `categories`) let the business change them without rewriting instructions.
- **Log the template ID with every answer.** When a user complains about an answer, the ID tells you exactly which prompt produced it.

## 4.9 Interview corner

**What interviewers listen for:** why a registry, the two management routes, pinning by ID, placeholder rules, and concrete hardening steps.

### 🟢 Basic

<details class="qa"><summary>Why use SAP's prompt registry instead of prompts in code?</summary>

- Templates are versioned and reusable across applications, with history, rollback and an audit trail.
- Instructions are separated from runtime data (placeholders).
- Wording can change and be reviewed without a code deployment.
- *Stronger answer:* add that production calls pin a template ID, so a change is a deliberate promotion.

</details>

<details class="qa"><summary>What does a prompt template contain?</summary>

- Scenario, name and a SemVer version; messages with system, user and assistant roles.
- Placeholders like `{{?customer_email}}`, optional defaults, response format, tools and free metadata.
- *Stronger answer:* name the placeholder naming rules and what happens without a default.

</details>

### 🟡 Intermediate

<details class="qa"><summary>Imperative or declarative templates: when do you use which?</summary>

- Imperative (API, SDK, AI Launchpad) at design time: fast iteration, history, deletion.
- Declarative (YAML in Git, synced through an application) for runtime and CI/CD: reviewed, tenant-wide, always head.
- Export and import move templates between them.
- *Stronger answer:* design in AI Launchpad, export to Git, review by pull request, deploy declaratively.

</details>

<details class="qa"><summary>How do you harden a prompt template?</summary>

- Strict output format (JSON only, fixed keys and values), user data inside delimiters.
- Explicit negative rules: scope, personal data, no chat; "Unknown" instead of invented values.
- Orchestration masking and input and output filters on top; validate the output in code.
- *Stronger answer:* add adversarial test cases to the evaluation set and bump the version for every hardening change.

</details>

### 🔴 Senior

<details class="qa"><summary>Design the prompt lifecycle for 20 AI features across dev, test and production.</summary>

- One Git repository of declarative templates per landscape tier, synced to each tenant through applications.
- Pull requests with business approval; evaluation runs in CI; promotion means updating the pinned ID.
- Quota and history management in development; full history kept in production.
- *Stronger answer:* log template ID, model and placeholder names with each call for traceability, and use the optimizer when a model is replaced.

</details>

> [!TIP]
> **🧩 Design question:** A procurement assistant summarises supplier emails and proposes a delivery date. Sketch its template (roles, placeholders, defaults, output format), how you would harden it, and how it moves from development to production.

## Cheat sheet

| Action | REST (AI Core) | Python (`gen_ai_hub`) |
|---|---|---|
| Create or update | `POST /v2/lm/promptTemplates` | `PromptTemplateClient.create_prompt_template(...)` |
| Get by ID | `GET /v2/lm/promptTemplates/{id}` | `get_prompt_template_by_id(id)` |
| Fill (preview) | `POST /v2/lm/promptTemplates/{id}/substitution` | `fill_prompt_template_by_id(template_id, input_params)` |
| History | `GET /v2/lm/scenarios/{s}/promptTemplates/{n}/versions/{v}/history` | `get_prompt_template_history(...)` |
| Export / import | `GET …/{id}/export` · `POST …/import` | `export_prompt_template` · `import_prompt_template` |
| Use in orchestration | `prompt_templating.prompt.template_ref` + `placeholder_values` | `TemplateRef(template_ref=TemplateRefByID(id=...))` |
| Declarative file | `<name>.prompttemplate.ai.sap.yaml` | — |

## Recap

- Prompts are assets: SAP's guidance is a registry, not strings in code.
- A template has scenario, name, SemVer version, role-based messages, `{{?placeholders}}`, defaults and optional response format and tools.
- Imperative for design, declarative (Git) for runtime and CI/CD; export and import connect them.
- Pin production calls by ID; preview with the substitution endpoint; watch the four spellings of placeholder values.
- Harden with format rules, delimiters, negative rules and missing-data handling, then masking, filtering and output validation.

## Practice

1. Run `placeholders.py`, then add a placeholder with two hyphens in a row. What happens?
2. Run `harden_check.py` on a prompt you wrote in your GenAI work outside SAP, and fix the findings.
3. Write the declarative YAML for the design question's template, version 1.0.0.
4. In AI Launchpad (if you have access): save a template, change it, and compare the revisions in Prompt Management.

## How this chapter was checked

- **Read in full on 17 Dec 2026:**
  - SAP Help, SAP AI Core generative AI hub guide: the prompt registry pages (overview, template management, imperative and declarative creation, get, history, substitution, export, import, the three delete pages), the orchestration configuration pages (management, imperative and declarative creation, get, history, use, export, import, delete), *Templating* (V1 and V2), *Response Formatting*, *Structured Output*, *Defining Tools through Model Parameters*, *Resource Quota Management*, *Add Git Repository*, *Prompt Optimization*, *Template Preparation*; *Create an Application*; *What's New for SAP AI Core*
  - SAP Help, SAP AI Launchpad: *Templating*, *Create a Prompt*, *Save Template*, view, edit and delete template pages, *Build Your Orchestration Workflow*, the orchestration configuration pages
  - SAP Cloud SDK for AI (Python) v7.2.0: *Prompt Registry*, the `gen_ai_hub.prompt_registry` API reference, the release notes, the installation section
  - SAP Developer Center, *Leveraging Prompt Registry for Seamless Orchestration*
  - SAP Learning (course AIG02): *Managing Prompts with the Prompt Registry and Templates*, *Implementing Prompt Engineering Techniques*, *Using SAP Cloud SDK for AI to Leverage the Power of LLMs*, and the course's table of contents (the course shows "content update in progress")
  - Video transcript: SAP Devtoberfest, *Manage and Optimize Prompts in SAP AI Core: Concepts and Application* (26 min, Oct 2025, Tobias Jansen)
- **Read partly:** *Orchestration Workflow V2* (templating part); the SDK's orchestration V2 guide and API reference (template reference parts); *Create Configuration for Optimization*.
- **Earlier sources reused:** SAP's best-practices site (prompt templating overview), the AI Golden Path, the C_AIG exam topics.
- **Run with Python 3.12:** `placeholders.py` and `harden_check.py`; outputs as shown.
- **Run against a local stand-in for SAP AI Core (21 Dec 2026):** the two SDK blocks in 4.4, unchanged, with `sap-ai-sdk-gen` 7.6.0.
  - The stand-in plays the prompt registry and an orchestration deployment. It stores the template and fills it for real; the template ID and the model's answer are scripted.
  - The request the SDK sent matched the JSON in 4.4: `template_ref` with `id` and `scope: tenant`, with `timeout` 600 and `max_retries` 2 filled in as defaults.
  - The `TemplateRef(template_ref=TemplateRefByID(...))` line, which SAP's guide doesn't show in this form, works.
- **Not run against SAP AI Core:** the SDK and REST calls, and the declarative sync (no tenant here).
- **Differences found in SAP's pages and shown above:** placeholder spacing, the four spellings of placeholder values, V1 versus V2 shapes, camelCase versus snake_case fields.

## Sources and further reading

**SAP Help: SAP AI Core**
- *Prompt Registry*: https://help.sap.com/docs/sap-ai-core/generative-ai/prompt-registry
- *Prompt Template Management*: https://help.sap.com/docs/sap-ai-core/generative-ai/prompt-template-management
- *Create a Prompt Template (Imperative)*: https://help.sap.com/docs/sap-ai-core/generative-ai/create-prompt-template-imperative
- *Create a Prompt Template (Declarative)*: https://help.sap.com/docs/sap-ai-core/generative-ai/create-prompt-template-declarative
- *Use a Prompt Template*: https://help.sap.com/docs/sap-ai-core/generative-ai/use-prompt-template
- *Templating (V2)*: https://help.sap.com/docs/sap-ai-core/generative-ai/templating-3e2ea66d870043c6b0046ce41850c87e
- *Orchestration Config Management*: https://help.sap.com/docs/sap-ai-core/generative-ai/orchestration-config-management
- *Resource Quota Management*: https://help.sap.com/docs/sap-ai-core/generative-ai/resource-quota-management
- *Prompt Optimization*: https://help.sap.com/docs/sap-ai-core/generative-ai/prompt-optimization
- *Orchestration Workflow V2*: https://help.sap.com/docs/sap-ai-core/generative-ai/orchestration-workflow-v2
- *What's New for SAP AI Core*: https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/what-s-new-for-sap-ai-core

**SAP Help: SAP AI Launchpad**
- *Templating*: https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/templating
- *Create a Prompt*: https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/create-prompt
- *Save Template*: https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/save-template

**SAP Cloud SDK for AI (Python)**
- *Prompt Registry*: https://help.sap.com/doc/generative-ai-hub-sdk/CLOUD/en-US/_reference/prompt-registry.html
- API reference, `gen_ai_hub.prompt_registry`: https://help.sap.com/doc/generative-ai-hub-sdk/CLOUD/en-US/_api_doc/gen_ai_hub.prompt_registry.html
- Release notes: https://help.sap.com/doc/generative-ai-hub-sdk/CLOUD/en-US/_reference/RELEASE_NOTES.html

**Tutorial, course and video**
- SAP Developer Center, *Leveraging Prompt Registry for Seamless Orchestration*: https://developers.sap.com/tutorials/ai-core-genaihub-prompt-registry.html
- SAP Learning (AIG02), *Managing Prompts with the Prompt Registry and Templates*: https://learning.sap.com/courses/solve-your-business-problems-using-prompts-and-llms-in-sap-generative-ai-hub/managing-prompts-with-the-prompt-registry-and-templates
- SAP Learning (AIG02), *Implementing Prompt Engineering Techniques*: https://learning.sap.com/courses/solve-your-business-problems-using-prompts-and-llms-in-sap-generative-ai-hub/implementing-prompt-engineering-techniques
- SAP Learning (AIG02), *Using SAP Cloud SDK for AI to Leverage the Power of LLMs*: https://learning.sap.com/courses/solve-your-business-problems-using-prompts-and-llms-in-sap-generative-ai-hub/using-sap-cloud-sdk-for-ai-to-leverage-the-power-of-llms
- SAP Developers (YouTube, Devtoberfest), *Manage and Optimize Prompts in SAP AI Core: Concepts and Application*: https://www.youtube.com/watch?v=qXjV75yBplE

**Watch**
- *Manage and Optimize Prompts in SAP AI Core* (26 min): the prompt optimizer in AI Launchpad, end to end.

Previous: [Clean core and extension options](clean-core-extension-options.md) · Next: [Choosing a model on SAP](choosing-a-model.md)
