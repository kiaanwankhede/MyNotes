# Hands-on: Build an orchestration pipeline in SAP AI Launchpad

*Build a pipeline in AI Launchpad's orchestration editor without writing code: pick a model and its parameters, get JSON back, block harmful content, mask personal data, then save the configuration as a version and move it as JSON.*

## 4.1 The pipeline and the editor

- One orchestration call runs a chain of **modules**. Each module's output is the next one's input.
- SAP fixes the order. You only switch modules on and set them up.

```mermaid
flowchart LR
    G["Grounding"] --> T["Templating<br/>(required)"] --> IT["Input translation"] --> DM["Data masking"] --> IF["Input filtering"]
    IF --> M["Model call<br/>(required)"] --> OF["Output filtering"] --> OT["Output translation"]
```

The same sequence as a list:

1. **Grounding** (optional): fetches passages from your documents and adds them to the prompt
2. **Templating** (required): fills the variables into the prompt template
3. **Input translation** (optional): translates the prompt into the target language
4. **Data masking** (optional): replaces personal data with placeholders
5. **Input filtering** (optional): blocks harmful input before the model sees it
6. **Model call** (required): sends the prompt to the chosen model
7. **Output filtering** (optional): blocks a harmful answer
8. **Output translation** (optional): translates the answer into the language you chose

- With pseudonymisation, the masking module also puts the real values back into the answer ([chapter 2.7](responsible-ai-ethics-governance.md)).
- Open it under **Generative AI Hub → Orchestration**, then **Create**. The editor has three panels:
  - **Modules** (left): the modules in this configuration, with an **Advanced** switch for the optional ones
  - **Module Configuration** (middle): the settings of the module you click
  - **Orchestration Test Run** (right): input variables, **Run**, the response, and a pipeline strip that turns red at the step that failed

![A new configuration in the orchestration editor: Modules lists Model Configuration and Prompt Template with Advanced off; the middle panel shows the selected model Claude 4.5 Haiku and a note that the model may have its own content filters; the test run panel has no variables yet](images/orch-new-configuration.png)

- Two modules can't be removed: **Model Configuration** and **Prompt Template**. Every other module is optional.
- The title bar must show both the workspace and the resource group, or the menus stay greyed out ([chapter 3.3](sap-ai-core-launchpad.md)).
- Collapse the side menu (☰) to give the three panels room. Some buttons, such as **Select template**, hide on a narrow screen.
- Each module you add is one more service call, so runs get slower and cost more. Switch on only what the use case needs (the table in 4.2 says when).

## 4.2 The modules at a glance

<!-- Kept as one table on purpose (9 Dec 2026, at Hitesh's request): the former 4.2 to 4.9, one section per module, became this table. When a later pass re-reads Lecture 14 or the AIG02 exercises, add any new fact as a bullet in the matching row. Do not expand it back into sections or re-add the screenshots. -->

Click a module in the **Modules** list to open its settings in the middle panel. The optional ones appear after you switch **Advanced** on.

| Module | What it does | Switch on when | Points to remember |
|---|---|---|---|
| **Model configuration** (required) | picks the model, its version and its parameters | always |<br>• Click the module: the middle panel shows the current model; change it from the same model library as chat, with Catalog, Leaderboard and filters ([chapter 3.5](sap-ai-core-launchpad.md)). The version is *latest* unless you pin one. No model deployment is needed: the one orchestration deployment serves every model on its allow list ([chapter 10](tutorial-ai-core-genaihub-provisioning.md))<br>• **Max tokens** caps one call: the context window must hold input, reasoning and answer together, and you pay per token<br>• **Temperature:** 0 for facts and decisions such as invoice analysis, 1 for grounded conversation where only the wording should vary, 0.5 when unsure (trainer). The slider stops at 1; many APIs accept 2<br>• Parameters depend on the model: a newer OpenAI model showed only *max completion tokens*<br>• Read the note under the model: it can carry its own content filters on top of yours |
| **Prompt template** (required) | the prompt editor of [chapter 3.7](sap-ai-core-launchpad.md): system, user and assistant messages plus variables | always |<br>• `{{?days}}` becomes an input field in the test run panel; a default fills it when nobody does<br>• **Run** shows the response and the prompt and response token counts<br>• Or select a saved template and version from the prompt registry ([chapter 15](tutorial-ai-core-genaihub-prompt-registry.md)) |
| **Response format** | enforces a JSON schema on every reply | another program reads the reply |<br>• You give `name`, `strict` and `schema`; the type `json_schema` is filled in<br>• Start from SAP's example in 4.4.2 and change one field at a time: hand-made schemas failed in class with "JSON schema is not one of config values", a 400 error and "the model only accepts text as response format"<br>• Not every model supports it; SAP Help points to each provider's documentation<br>• Trainer: current models follow "Always respond in JSON" plus one example; AIG02's long rules date from older models that over-explained<br>• The module guarantees the shape; a prompt can't. Validate in code either way ([Pydantic, chapter 5](../pydantic/05-validating-llm-output.md)) |
| **Input and output translation** | SAP Document Translation ([chapter 6](tutorial-translation-hub-python.md)) translates the prompt before the model and the answer after it | a small or open-source model handles few languages well |<br>• Usually skip both: current models answer in the user's language<br>• To fix the answer's language, say so in the prompt: "Always reply in German."<br>• 🔒 Input translation runs **before** masking and output translation **after** unmasking, so the translation service sees real values |
| **Input and output filtering** | checks the request before the model call and the answer after it | anyone can type into the app |<br>• **Azure Content Safety:** hate, self-harm, sexual, violence, each with a highest-severity slider; "Allow Safe" is strictest; JSON levels 0, 2, 4, 6 ([chapter 2.7](responsible-ai-ethics-governance.md))<br>• **Llama Guard 3:** 14 on/off categories<br>• **Prompt Shield** (input) catches prompt injection; **Protected Material Code** (output) catches code copied from GitHub<br>• A blocked input returns "400 - Filtering Module - Input Filter" and the model never sees it<br>• Keep both on even though models refuse on their own: users plead or trick a model, and the filters run outside it |
| **Data masking** | replaces personal data with placeholders before the model call | personal or confidential data can appear |<br>• Runs inside SAP's landscape, so real values never reach the model provider (trainer)<br>• 30 to 40 data types; untick what the answer needs, as with Email Addresses in class<br>• **Anonymise** when nobody may ever trace back (`MASKED_PERSON` stays in the answer); **pseudonymise** when the answer needs the real value back, as with an order ID in a translated complaint; AIG02 pseudonymises so repeat problems still link to the same tenant<br>• In JSON: `"method": "pseudonymization"` with entities such as `profile-email`, `profile-person`, `profile-phone`<br>• **Apply to Grounding Input** masks grounded text too ([chapter 7](tutorial-rag-grounding-genai-hub.md))<br>• Not here: geo-blocking by country needs an external service in your app |
| **Grounding, tool calling** | adds passages from your documents, or lets the model call tools | answers must come from your documents or systems | covered in [chapter 7](tutorial-rag-grounding-genai-hub.md) |

> [!TIP]
> **💡 Added by Claude:** temperature 0 makes answers highly repeatable, not guaranteed identical. Model providers say small differences can remain even at 0. If you need the exact same output again, store it.

## 4.3 Save, version and reuse a configuration

- **Save** asks for a name and a scenario. The configuration is stored for the whole tenant.
  - The AIG02 exercises save it under the template's name, in the `orchestration` scenario only.
- ⚠️ Saving again under the same name **overwrites** it. In class the version stayed at 0.0.1.
  - Prompt templates are different: you give each save its own version ([chapter 3.8](sap-ai-core-launchpad.md)).
  - To keep the old configuration, choose the new-version option in the **Save** menu. The class configuration then became 0.0.2.
- **Form | JSON** switches the same configuration between the form and its JSON. The **⋯** menu downloads it as a JSON file and uploads one, which is also how you move it to another AI Launchpad.
- A saved configuration is ready for others:
  - business users only fill in its variables and click **Run** ([chapter 3.4](sap-ai-core-launchpad.md))
  - code reuses it two ways: send the downloaded JSON as the `config` of an orchestration completion call, or send a `config_ref` with the scenario, name and version (or the id) in place of the whole configuration. *Added by Claude from the SDK's orchestration V2 reference; the trainer only said a later lecture covers it.*

## 4.4 Two details worth keeping

### 4.4.1 The temperature experiment

Run one factual prompt at 0, 0.5 and 1, twice each. The class asked about the finance closing process in S/4HANA and special period 13.

- At **0**, both runs gave the same four sections with the same bullets.
- At **0.5**, the main topics stayed the same but the details changed.
- At **1**, much more changed between runs.
- Choose the value from the business case, then defend it ([LLM chapter 3.7](../llm/llm-prompt-to-answer.md)). For a travel itinerary the class argued both 0 and 0.5, and both held: a tour operator prints one brochure, a travel site wants variety.

### 4.4.2 A JSON schema that works

SAP Help's example for the Response Format module. In the form you fill in the part inside `json_schema`:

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

With the system message "You are a language translator." and the user message "Whats 'Apple' in German?", the reply was `{"language": "German", "translation": "Apfel"}`. With the module off and "You always respond in json" plus one example in the system prompt, the reply was still JSON.

## 4.5 When it fails

| Symptom | Likely cause | Fix |
|---|---|---|
| Menus greyed out | no resource group selected | pick the workspace and the resource group ([chapter 3.3](sap-ai-core-launchpad.md)) |
| Errors after adding a response format | schema in the wrong shape, or the model doesn't support it | start from SAP's example (4.4.2); try another model |
| "400 - Filtering Module - Input Filter" | the input filter blocked the request | working as intended; check the category before loosening a threshold |
| A button such as **Select template** is missing | the screen is too narrow | collapse the side menu |
| An earlier configuration is gone | **Save** overwrote it | save as a new version next time (4.3) |
| Runs feel slow | every module adds a service call | switch off what the use case doesn't need |
| The answer says it cannot access your system | the pipeline talks to a model only; nothing connects it to S/4HANA (a learners' detour in class) | ask for general knowledge, add grounding ([chapter 7](tutorial-rag-grounding-genai-hub.md)), or use a Joule agent for live data |

## 🧪 Try it hands-on

The class worked through SAP's exercise file. In your own words, the two parts were:

1. **Analyse customer messages:**
   - The user message stays the same throughout: a long email asking for an urgent HVAC repair.
   - Grow the system prompt step by step: find the urgency, then the sentiment, then return both as JSON, then add categories.
   - Only the system block changes between versions; the user block keeps the email. In class several learners pasted the new text into both blocks, or swapped them.
   - Save each step as a new version of the template, so you can go back.
2. **Run it through orchestration:**
   - Create a configuration and select the saved template and its version.
   - Turn on data masking with pseudonymisation of credit card numbers, names, email addresses and phone numbers.
   - Set strict input and output filters, delete the empty assistant message, then run it.
   - If JSON doesn't come back, check that the system prompt with the JSON instruction is in the template.

**SAP's AIG02 exercises, the whole path** (summarised in my words; the scenario is a facility-management company sorting its tenants' emails):

1. **Build the prompt** in the prompt editor, one change per saved version, until it returns clean JSON with urgency, sentiment and categories from a fixed list ([5.6](../llm/prompt-engineering.md)).
2. **Make it a template:** system rules, a user message with an email variable, hardening rules, then XML-style tags; save 1.0.0 to 3.0.0 ([5.4](../llm/prompt-engineering.md), [3.8](sap-ai-core-launchpad.md)).
3. **Add few-shot examples** for high, medium and low urgency (4.0.0), keep a good answer as an Assistant block (4.1.0), then move the examples into variables with defaults (5.0.0) ([3.7](sap-ai-core-launchpad.md)).
4. **Orchestrate it:** select template 5.0.0, pseudonymise card numbers, emails, names and phone numbers, add input and output filters, delete the Assistant block, run, read the **Trace**, and save the configuration (4.2).
5. **Compare models:** rank them on the leaderboard, try one in Chat from its model card, then run template 5.0.0 on two or three models and weigh the answers against the cost ([3.5](sap-ai-core-launchpad.md)).

SAP's own tutorials in this book go further: [Consumption of GenAI models Using Orchestration (V2)](tutorial-ai-core-orchestration-consumption-v2.md) and [Leveraging Orchestration (V2) Capabilities to Enhance Responses](tutorial-ai-core-orchestration-consumption-opt-v2.md).

## Check yourself

<details class="qa"><summary>Which two modules does every orchestration configuration need?</summary>

- Model configuration and prompt template (templating)
- Everything else is optional: grounding, translation, masking, filtering, response format, tool calling

</details>

<details class="qa"><summary>Why set max tokens when the model allows far more?</summary>

- The context window holds the input, the reasoning and the answer together, so the input should leave room
- You pay per token, so a cap limits what a single call can cost

</details>

<details class="qa"><summary>An invoice-analysis prompt must give the same answer every time. Which temperature, and is that enough?</summary>

- Temperature 0: the most repeatable setting
- Not a guarantee: small differences can remain, so store results you must reproduce, and pin the model version

</details>

<details class="qa"><summary>Response format module or "reply in JSON" in the prompt: which would you use?</summary>

- The prompt alone usually works with current models and is simpler
- The module enforces the schema on every call; use it when a program depends on the shape
- Either way, validate the reply before code uses it

</details>

<details class="qa"><summary>A request fails with "400 - Filtering Module - Input Filter". Did the model see it?</summary>

- No. Input filtering runs before the model call, so the blocked text never reached the model
- Output filtering is the check that runs after the model has answered

</details>

<details class="qa"><summary>A complaint contains an order ID the support team must see in the English summary. Anonymise or pseudonymise?</summary>

- Pseudonymise: the model sees a placeholder, and the real order ID is put back into the answer
- Anonymise only when nobody should ever trace the value back

</details>

<details class="qa"><summary>You edited a saved configuration and clicked Save. What happened to the old one?</summary>

- It was overwritten; the version number stayed the same
- Choose the new-version option in the Save menu to keep both

</details>

<details class="qa"><summary>Why can translation plus masking still leak personal data?</summary>

- Input translation runs before data masking, so the translation service receives the unmasked text
- Output translation runs after unmasking, so it sees the real values too

</details>

## How this page was checked

- **Course:** Lecture 14 recording read in full from its captions (3 h 10 min), including the Q&A. The demo steps are described in my words.
  - **Review (8 Dec 2026), at your request:** re-read in full against this page. Added the trainer's temperature rules of thumb, why AIG02's JSON rules are so long, masking inside SAP's landscape, the no-system-access row (4.5) and the system-versus-user block mistake (Try it hands-on).
  - **Rewrite (9 Dec 2026), at your request:** the former sections 4.2 to 4.9, one per module, became the one table in 4.2, the save-and-version notes in 4.3 and the two details in 4.4. Nothing from the class was dropped except eleven screenshots. Added to the table from SAP's pages: how the model is chosen and that one orchestration deployment serves every model; and that code can reuse a saved configuration by sending its JSON or a `config_ref` (SAP Cloud SDK for AI, Python, *orchestration V2* models reference).
- **Screenshots:** one frame at 4:45, cropped to the AI Launchpad screen, with the user avatar pixelated. The other eleven frames came out with the rewrite.
- **Web-checked on 28 Nov 2026 against SAP Help:**
  - *Orchestration Workflow V2*: the module order, the two required modules, and the sample filter and masking settings
  - *Structured Output*: the response format example and the note on model support
  - *Translation*: Document Translation service; input translation before masking, output translation after unmasking
- **Not run:** there is no AI Launchpad tenant in this workspace. The class steps in *Try it hands-on* follow what the class did.
- **SAP's AIG02 exercise book (29 Nov 2026):** the exercise file shared in class. Read in full (96 pages, master row BT085) and summarised in my own words; the details from its screenshots are in the 4.2 table.

## Sources

- Mentors Pool course, Lecture 14 recording (orchestration in SAP AI Launchpad), master row BT186
- SAP Help, *Orchestration Workflow V2*: https://help.sap.com/docs/sap-ai-core/generative-ai/orchestration-workflow-v2
- SAP Help, *Structured Output*: https://help.sap.com/docs/sap-ai-core/generative-ai/structured-output
- SAP Help, *Translation*: https://help.sap.com/docs/sap-ai-core/generative-ai/translation
- SAP Help, *Build Your Orchestration Workflow* (SAP AI Launchpad): https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/build-your-orchestration-workflow
- SAP Cloud SDK for AI (Python), *orchestration V2* models reference (the `config_ref` of a completion request): https://help.sap.com/doc/generative-ai-hub-sdk/CLOUD/en-US/_api_doc/gen_ai_hub.orchestration_v2.models.html
- SAP CodeJam, *Prompt Engineering and the Orchestration Service of SAP AI Launchpad* (five no-code exercises on prompts, document grounding and an orchestration pipeline; Apache-2.0, archived 1 Jun 2026, so read-only and possibly dated; from the course Drive's link list, BT060): https://github.com/SAP-archive/codejam-ai-prompt-engineering-and-orchestration
- SAP Learning, AIG02 *Solving Your Business Problems Using Prompts and LLMs in SAP Generative AI Hub*, exercises and solutions (course version 11), from the course Drive (BT085). Summarised in my own words; nothing reproduced.

Previous: [SAP AI Core, the generative AI hub and SAP AI Launchpad](sap-ai-core-launchpad.md) · Next: [Hands-on: Call LLMs through the generative AI hub from Python](tutorial-genai-hub-python.md)
