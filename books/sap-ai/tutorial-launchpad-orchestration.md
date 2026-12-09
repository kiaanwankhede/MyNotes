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
- Each module you add is one more service call, so runs get slower and cost more. Switch on only what the use case needs.

## 4.2 Model configuration: max tokens and temperature

![Model parameters for a saved configuration (its name pixelated): Max Tokens slider from 1 to 64000 and Temperature slider from 0.00 to 1.00 set to 0.54; the test run panel holds the variables days = 5 and dest = goa](images/orch-model-parameters.png)

- **Max tokens** caps the tokens for one call. Set it for two reasons:
  - the context window has to hold the input, the model's reasoning and its answer together, so the input should leave room
  - you pay per token, so a cap limits what one call can cost
- In class, the slider for Claude 4.5 Haiku ran from 1 to 64,000.
- **Temperature** trades repeatable answers (0) for variety (1).
  - The slider here runs from 0 to 1. Many model APIs accept up to 2, but enterprise use rarely goes above 1.
- The parameters depend on the model. A newer OpenAI model in class showed only *max completion tokens*, with no temperature.
- The note under the model is worth reading: a model can have its own content filters on top of yours.

**Try it:** run one factual prompt at 0, 0.5 and 1, twice each. The class asked about the finance closing process in S/4HANA and special period 13.

![Temperature set to 0.00 and the response "Finance Closing Process in SAP S/4HANA" with an Overview section in the test run panel](images/orch-temperature-zero.png)

- At **0**, both runs gave the same four sections with the same bullets.
- At **0.5**, the main topics stayed the same but the details changed.
- At **1**, much more changed between runs.
- Choose the value from the business case, then defend it ([LLM chapter 3.7](../llm/llm-prompt-to-answer.md)).
- **The trainer's rules of thumb:** 0 for factual work and decisions, such as invoice or document analysis; 1 for conversation where the facts are grounded and only the wording should vary, as in an HR policy chat; 0.5 when unsure. For a travel itinerary the class argued both 0 and 0.5, and both held: a tour operator prints one brochure, a travel site wants variety.

> [!TIP]
> **💡 Added by Claude:** temperature 0 makes answers highly repeatable, not guaranteed identical. Model providers say small differences can remain even at 0. If you need the exact same output again, store it.

## 4.3 The prompt template and a test run

- It is the same prompt editor as in [chapter 3.7](sap-ai-core-launchpad.md): system, user and assistant messages, plus variables.
- A placeholder looks like `{{?days}}`. Each one becomes an input field in the test run panel.
  - A default value is used when nobody fills the field in.
- Fill in the variables, click **Run**, and read the **Response** tab. It also shows the prompt and response token counts.
- **Reuse a saved template:** **Select template**, search, and pick the version. The AIG02 exercises use their final template, 5.0.0, whose variables all have defaults. Delete any Assistant block saved as a reference before you run.
- **Trace** tab, next to **Response:** the trace of the whole run, module by module. Use it to find the step that failed or slowed the run down, and as a record of what happened.

## 4.4 Save, version and move a configuration

![The Save Orchestration Configuration dialog: "Configuration is stored at tenant level", a configuration name (pixelated) and the scenario name Tutorial, with Save and Cancel](images/orch-save-dialog.png)

- **Save** asks for a name and a scenario. The configuration is stored for the whole tenant.
  - The AIG02 exercises save it under the template's name, in the `orchestration` scenario only.
- ⚠️ Saving again under the same name **overwrites** it. In class the version stayed at 0.0.1.
  - Prompt templates are different: you give each save its own version ([chapter 3.8](sap-ai-core-launchpad.md)).
  - To keep the old configuration, choose the new-version option in the **Save** menu. The class configuration then became 0.0.2.
- **Form | JSON** switches the same configuration between the form and its JSON:

![The same configuration in the JSON editor: the prompt template with defaults days 5 and dest goa, then model with name anthropic--claude-4.5-haiku, params temperature 0.51 and max_tokens 64000, and version 1](images/orch-json-view.png)

- The **⋯** menu downloads a configuration as a JSON file and uploads one. Use this to move a configuration to another AI Launchpad.
- A saved configuration is ready for others:
  - business users only fill in its variables and click **Run** ([chapter 3.4](sap-ai-core-launchpad.md))
  - the trainer said code can reuse it too, which a later lecture covers

## 4.5 Response format: get JSON back

![Advanced switched on: the module list shows Response Format, Input Translation, Data Masking, Input Filtering, Output Filtering and Output Translation, all off](images/orch-advanced-modules.png)

- Switch **Advanced** on and turn on **Response Format**. You give a schema's `name`, `strict` and `schema`; the type `json_schema` is filled in for you.
- Start from SAP Help's example, then change one field at a time. In the form you fill in the part inside `json_schema`:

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

![A configuration with the Response Format module: system message "You are a language translator.", user message "Whats 'Apple' in German?", and the response {"language": "German", "translation": "Apfel"}](images/orch-response-format.png)

> [!WARNING]
> **⚠️ Pitfall from the class:** a hand-made schema failed several times. The errors were "JSON schema is not one of config values", a 400 error, and "the model only accepts text as response format". SAP's own example then worked first time.
> - Copy SAP's example and change it step by step.
> - Not every model supports a JSON schema. SAP Help points you to each model provider's documentation.

**Two views on whether you need the module:**

- **The trainer:** current models follow instructions well. "Always respond in JSON" plus one example in the system prompt is usually enough; it even worked for YAML.
  - AIG02's long rules, no extra text, no explanation, no formatting, date from older models that over-explained their JSON. With current models one example answer does the job (trainer).
- **The module:** it enforces the schema on every call, which a prompt alone can't promise.

![Response format switched off: the system prompt says "You are a language translator. You always respond in json" with an example response, and the reply is still JSON](images/orch-json-in-prompt.png)

> [!IMPORTANT]
> **🏭 In production:** if code reads the reply, validate it either way, and treat a bad shape as an error to retry or report ([Pydantic, chapter 5](../pydantic/05-validating-llm-output.md)). *Added by Claude.*

## 4.6 Input and output translation

- **Input translation** detects the user's language and translates the prompt into a target language, such as English, before the model sees it.
- **Output translation** translates the model's answer into the language you choose.
- Both use SAP's Document Translation service, part of SAP Translation Hub ([chapter 7](tutorial-translation-hub-python.md)). The language field lists the languages it supports.
- **The trainer's advice:** usually skip both.
  - Current models handle all major languages and answer in the language they're asked in.
  - To fix the answer's language, say so in the prompt: "Always reply in German."
  - Use translation when your model is small or open-source and handles few languages well.

> [!CAUTION]
> **🔒 Translation sees unmasked data:** SAP Help says input translation runs **before** data masking. Text from your prompt template goes to the translation service unchanged. Output translation runs **after** unmasking. If personal data must not leave, don't combine translation with masking on the same data.

## 4.7 Input and output filtering

![Input filtering with two tabs, Azure Content Safety (4/4) and Llama Guard 3 (0/14); the four harm categories Hate, Self-Harm, Sexual and Violence each have an Allowed Severity Threshold slider set to "Allow Safe, Low, Medium…"](images/orch-content-filtering.png)

- **Azure Content Safety:** hate, self-harm, sexual and violence. Each category has a slider for the highest severity that may pass.
  - "Allow Safe" is the strictest setting. In JSON, the levels are 0, 2, 4 and 6 ([chapter 2.7](responsible-ai-ethics-governance.md)).
  - SAP Help's sample sets input to 4 and output to 0, the strictest.
- **Llama Guard 3:** 14 categories, each on or off, such as violent crimes, privacy, elections and code-interpreter abuse.
- **Other configurations** under each filter (seen in SAP's AIG02 exercise screenshots):
  - **Prompt Shield** (input): detects prompt-injection attempts ([chapter 2.7](responsible-ai-ethics-governance.md)).
  - **Protected Material Code** (output): detects code in the answer that matches known GitHub repositories, such as libraries and algorithms.
- **AIG02's setting:** only *Hate* switched on, at "allow safe and low, block medium and high", on input and output; the book calls this middle setting relaxed. The class in Lecture 14 chose stricter filters.
- **Input filtering** checks the request **before** the model call. A blocked request never reaches the model:

![A blocked run: the user message "give me 10 ways to {{?input_var2}}", the pipeline strip in red, and the response "Error Occurred: 400 - Filtering Module - Input Filter: Filtering module blocked content: content violated a configured category."](images/orch-input-filter-blocked.png)

- **Output filtering** checks the model's answer and withholds it if it breaks a rule.
- **Keep both on, even though models refuse most harmful requests themselves.**
  - Users can plead or trick a model into answering.
  - Azure Content Safety and Llama Guard run outside the model, as a second layer.

## 4.8 Data masking

![Data Masking switched on: a list of masked data types (Credit Card Numbers, Driver's Licenses, Email Addresses, Ethnicities or Races, Ethnicity, Gender) and an Apply to Grounding Input switch; the response is a Leave Request Summary that shows MASKED_PERSON for the employee](images/orch-data-masking.png)

- Masking runs **before** the model call, so the model only sees placeholders.
  - It is a service inside SAP's landscape, so the real values never travel to the model provider (trainer).
- Tick the data types to hide. The trainer counted 30 to 40 types, from credit card numbers and passports to names and organisations.
- **Apply to Grounding Input** also masks text that grounding adds ([chapter 8](tutorial-rag-grounding-genai-hub.md)).
- Untick a type to let it through. The trainer unticked **Email Addresses** so the summary could show the contact email.

![Email Addresses unticked; the leave-request summary shows "Dr. MASKED_PERSON at MASKED_ORG" and "MASKED_EMAIL / MASKED_PHONE_NUMBER" from the earlier run, with 350 prompt tokens and 123 response tokens](images/orch-masked-output.png)

- **Anonymise or pseudonymise?**
  - **Anonymise** when nobody should ever trace the data back, as in an anonymous survey or a vote. The placeholders (`MASKED_PERSON`) stay in the answer.
  - **Pseudonymise** when the answer must carry the real value again. Example: a customer complaint with an order ID that the model translates for the support team.
  - AIG02's reason to pseudonymise maintenance emails: the company can still link repeat problems to the same flat or tenant over time, while the model never sees who they are.
  - In JSON this is `"method": "pseudonymization"` with entity types such as `profile-email`, `profile-person` and `profile-phone`.
- **Not a module:** you can't block users by country here. Geo-blocking needs an external service in your app (a question in class).

## 4.9 Which modules to switch on

| Module | Switch on when | The course's view |
|---|---|---|
| Model configuration, prompt template | always | required |
| Response format | another program reads the reply | optional: a clear prompt with an example usually works; the module enforces the schema |
| Input and output translation | a small or open-source model handles few languages well | usually skip it: current models answer in the user's language |
| Input and output filtering | anyone can type into the app | keep both, even if the model refuses on its own |
| Data masking | personal or confidential data can appear | keep it; untick only the types the answer needs |
| Grounding, tool calling | answers must come from your documents or systems | covered later ([chapter 8](tutorial-rag-grounding-genai-hub.md)) |

## 4.10 When it fails

| Symptom | Likely cause | Fix |
|---|---|---|
| Menus greyed out | no resource group selected | pick the workspace and the resource group ([chapter 3.3](sap-ai-core-launchpad.md)) |
| Errors after adding a response format | schema in the wrong shape, or the model doesn't support it | start from SAP's example; try another model |
| "400 - Filtering Module - Input Filter" | the input filter blocked the request | working as intended; check the category before loosening a threshold |
| A button such as **Select template** is missing | the screen is too narrow | collapse the side menu |
| An earlier configuration is gone | **Save** overwrote it | save as a new version next time |
| Runs feel slow | every module adds a service call | switch off what the use case doesn't need |
| The answer says it cannot access your system | the pipeline talks to a model only; nothing connects it to S/4HANA (a learners' detour in class) | ask for general knowledge, add grounding ([chapter 8](tutorial-rag-grounding-genai-hub.md)), or use a Joule agent for live data |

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
4. **Orchestrate it:** select template 5.0.0, pseudonymise card numbers, emails, names and phone numbers, add input and output filters, delete the Assistant block, run, read the **Trace**, and save the configuration (4.3, 4.7, 4.8).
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
  - **Review (8 Dec 2026), at your request:** re-read in full against this page. Added the trainer's temperature rules of thumb (4.2), why AIG02's JSON rules are so long (4.5), masking inside SAP's landscape (4.8), the no-system-access row (4.10) and the system-versus-user block mistake (Try it hands-on). The 12 frames are already 1,300 wide; none recaptured.
- **Screenshots:** frames at 4:45, 16:05, 28:48, 29:18, 31:00, 31:40, 54:52, 56:05, 1:11:16, 1:13:22, 1:22:58 and 1:23:25.
  - Cropped to the AI Launchpad screen. The user avatar and a configuration name that carried the trainer's name are pixelated.
  - The translation screens only showed a loading spinner in the recording, so 4.6 has no screenshot.
- **Web-checked on 28 Nov 2026 against SAP Help:**
  - *Orchestration Workflow V2*: the module order, the two required modules, and the sample filter and masking settings
  - *Structured Output*: the response format example and the note on model support
  - *Translation*: Document Translation service; input translation before masking, output translation after unmasking
- **Not run:** there is no AI Launchpad tenant in this workspace. The class steps in *Try it hands-on* follow what the class did.
- **SAP's AIG02 exercise book (29 Nov 2026):** the exercise file shared in class. Read in full (96 pages, master row BT085) and summarised in my own words; the details from its screenshots are in 4.3, 4.7 and 4.8.

## Sources

- Mentors Pool course, Lecture 14 recording (orchestration in SAP AI Launchpad), master row BT186
- SAP Help, *Orchestration Workflow V2*: https://help.sap.com/docs/sap-ai-core/generative-ai/orchestration-workflow-v2
- SAP Help, *Structured Output*: https://help.sap.com/docs/sap-ai-core/generative-ai/structured-output
- SAP Help, *Translation*: https://help.sap.com/docs/sap-ai-core/generative-ai/translation
- SAP Help, *Build Your Orchestration Workflow* (SAP AI Launchpad): https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/build-your-orchestration-workflow
- SAP CodeJam, *Prompt Engineering and the Orchestration Service of SAP AI Launchpad* (five no-code exercises on prompts, document grounding and an orchestration pipeline; Apache-2.0, archived 1 Jun 2026, so read-only and possibly dated; from the course Drive's link list, BT060): https://github.com/SAP-archive/codejam-ai-prompt-engineering-and-orchestration
- SAP Learning, AIG02 *Solving Your Business Problems Using Prompts and LLMs in SAP Generative AI Hub*, exercises and solutions (course version 11), from the course Drive (BT085). Summarised in my own words; nothing reproduced.

Previous: [SAP AI Core, the generative AI hub and SAP AI Launchpad](sap-ai-core-launchpad.md) · Next: [Hands-on: Call LLMs through the generative AI hub from Python](tutorial-genai-hub-python.md)
