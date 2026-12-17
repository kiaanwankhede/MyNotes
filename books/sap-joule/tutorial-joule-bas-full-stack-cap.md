# Tutorial: Build a full-stack CAP app with AI Chat (Joule) in Business Application Studio

*Generate a working CAP application, with data model, sample data, business rules and an SAP Fiori UI, from a few plain-language prompts in SAP Business Application Studio.*

> [!WARNING]
> **The course's SAP tutorial is gone**
> - The course sheet says to follow SAP's tutorial *Develop a Full-Stack CAP Application with Joule*.
> - On 21 Nov 2026 that address opened SAP Help's *AI Chat* page instead. The steps below follow SAP Help's current *AI Chat* pages.

## 14.1 What you build

```mermaid
flowchart LR
    P1["Prompt 1<br/>starter"] --> AC["AI Chat in BAS<br/>(plans actions,<br/>asks you to allow)"]
    P2["Prompt 2<br/>data model"] --> AC
    P3["Prompt 3<br/>sample data"] --> AC
    P4["Prompt 4<br/>business rules"] --> AC
    P5["Prompt 5<br/>Fiori UI"] --> AC
    AC --> APP["CAP project in<br/>your workspace"]
    APP --> RUN["Run with mock data<br/>preview in a new tab"]
```

## 14.2 Steps

*Prompts from the course sheet (Mentors Pool); BAS steps from SAP Help, read 21 Nov 2026.*

### Step 1: Get AI Chat ready

1. In BAS, create and start a dev space of type **Full Stack Cloud Application**, SAP's dev space type for CAP and SAP Fiori apps.
2. Open the chat: in the upper toolbar, open the chat menu and choose **Open Chat**.
3. Pick a model in the chat's model selector:
   - **build-code or build-default plan:** preconfigured models are ready. SAP gives them for limited use, with per-user fair-use limits.
   - **GitHub Copilot:** choose *GitHub Copilot* and connect with your **organisation's** GitHub account; personal accounts are not supported.
   - **SAP AI Core or another LLM provider:** **Manage Models… → + Add Models…**, pick the provider, name the group, paste the provider's service key, then choose a model.

> [!WARNING]
> **Two things SAP Help warns about**
> - **Free quota ends:** the complimentary AI quota for BAS in SAP Build Code and SAP Build expires on **31 Dec 2026**. From 1 Jan 2027 you bring your own key (*What's New for SAP Business Application Studio*).
> - **Your files are context:** Joule uses your project's source files as context, so keep personal data out of them.

### Step 2: Generate the app, one layer at a time

After each prompt, AI Chat shows the actions it plans and may ask you to **Allow** or **Keep** them. Review the new files in your workspace before you send the next prompt.

1. **Starter:**

    ```text
    Create a Cloud Application Programming (CAP) application for managing business partners,
    addresses, products, and purchase orders. The application should include entities for
    Business Partners, Addresses, Products, Purchase Orders, and Purchase Order Items,
    with proper associations between them.
    ```

2. **Data model:**

    ```text
    Generate a CAP data model with the following structure:
    - BusinessPartner: email, phone number, company name; association to one Address.
    - Address: city, street, building, country; association back to one BusinessPartner.
    - Product: product ID, category, description, price, dimensions; association to one
      BusinessPartner (supplier).
    - PurchaseOrder: order ID, status, gross/net/tax amounts; association to one
      BusinessPartner and multiple PurchaseOrderItems.
    - PurchaseOrderItem: item position, product, gross/net/tax amounts; association back
      to one PurchaseOrder and one Product.
    ```

3. **Sample data:**

    ```text
    Generate 5 sample records for each entity (BusinessPartner, Address, Product,
    PurchaseOrder, PurchaseOrderItem) to demonstrate how the data would look. Ensure
    associations are correctly linked (e.g., products tied to suppliers, orders tied to
    business partners, items tied to orders).
    ```

4. **Business rules:** the course asks for logic files with these rules per entity:

    | Entity | Rules |
    |---|---|
    | BusinessPartner | valid email; phone number in a standard format with country code; no delete while purchase orders exist |
    | Address | latitude and longitude in range; end date after start date; action: distance between two addresses |
    | Product | unique product ID; price not negative; action: apply a discount |
    | PurchaseOrder | gross, net and tax calculated before saving; partner fixed once the status is final; action: cancel the order |
    | PurchaseOrderItem | item position unique per order; amounts consistent with the product; action: update the product by availability |

   - Send them as one prompt that starts with *"Create logic.js files for each entity with the following rules:"* and lists the table's rules.
5. **UI:** ask for a list report SAP Fiori elements UI on the purchase orders.
   - SAP's own example asks for the app and its UI in one prompt: *"Create an SAP CAP application and UI for managing …"*.

> [!NOTE]
> **Slash commands in the course sheet**
> - The course sheet puts Joule commands before the prompts: `/cap-gen-app`, `/cap-gen-model`, `/cap-edit-model`, `/cap-gen-data`, `/cap-edit-data`, `/cap-app-logic` and `/fiori-gen-cap-ui`.
> - SAP Help's current AI Chat pages describe plain prompts and do not list these commands.
> - If your BAS still offers them, type the command and then the prompt; otherwise send the prompt on its own.
> - Those commands belonged to the earlier **Joule** assistant in BAS, which understood only its slash commands. SAP ended the Joule for Developers promotion on 30 Sep 2026 and had already rolled out AI Chat in its place (14.5).

### Step 3: Run and check

1. In the chat, ask: *"Run the application with mock data."* Then choose **Open in a New Tab** to preview it.
   - If the run fails because port 4004 is in use, ask AI Chat to use a different port (SAP Help's tip).
2. Check the rules from prompt 4 in the running app, for example:
   - Delete a business partner that has purchase orders: it should be refused.
   - Save a product with a negative price: it should be rejected.

### Step 4 (optional): Connect a real SAP service

- This needs at least one system configured in your BTP account, with the backend authorisations for its OData service.
- SAP Help's example second prompt: *"Find and add a sales order external service and connect it to the contract budget entity. Add sample data and include the sales order in the contract budget list report UI."*
- Select the system and the service when asked, then run with live data.

### Practice: three more apps from the course sheet

Build each with the same four prompts (starter, model, sample data, rules):

| App | Entities | Rules to ask for |
|---|---|---|
| Employee directory | Employee (name, email, job title) → one Department (name, location); 10 employees, 3 departments | valid, unique email; no department delete while employees are assigned |
| Bookstore inventory | Book (title, author, price, stock), Customer (name, email), Order (date, total; one customer, many books); 5 books, 5 customers | unique titles; price not negative; stock goes down when an order is placed; valid email; total calculated |
| Event management | Event (title, date, location), Attendee (name, email), Registration (one event, one attendee); 3 events, 10 attendees | unique event titles; valid email; no duplicate registration for the same event |

## 14.3 Why it works

- **One layer per prompt:** model, then data, then rules, then UI. Each result is small enough to review before the next builds on it.
- **Explicit structure in the prompt:** naming every field and association leaves the model less to guess ([LLM chapter 5.6](../llm/prompt-engineering.md)).
- **AI Chat acts, you approve:** it plans actions in your workspace and waits for *Allow* or *Keep*, so nothing runs unseen unless you switch on auto-approval.

## 14.4 Things to watch

| What you see | Why | Fix |
|---|---|---|
| No AI Chat, or AI features greyed out | An administrator disabled AI features at account level | Ask the admin (SAP Help: *Enable or Disable AI Features*) |
| Many confirmation prompts | AI Chat asks before running terminal commands | Approve each, or set **Settings → Chat → Tools → Terminal: Auto Approve** to true |
| The app does not start | Port 4004 is taken | Ask AI Chat to use another port |
| Results differ from the course | Model, plan and project context change the output | Review and correct each layer; SAP Help says results may vary |

> [!IMPORTANT]
> **🏭 In production**
> - Treat generated code as a first draft: read the data model and every rule handler, and add tests before you rely on them.
> - Keep terminal auto-approval off outside a throwaway dev space; an approved command runs with your credentials.
> - Generated sample data is for demos only; never paste real customer data into prompts or project files.
>
> *Added by Claude*

## 14.5 Coding assistants with an SAP AI Core key (as in class, Lecture 19)

*The class of 12 Dec 2026 looked at the AI help you get while building such an app: three assistants, all fed by the same SAP AI Core service key.*

**Why the key, and not your own subscription (trainer)**
- A personal Copilot or Claude plan has its own terms and privacy statement. Using it for company code needs your employer's approval, and most won't give it.
- A company that has approved SAP AI Core (its region, its contracts) wants coding assistants to use those models. So pick an assistant that supports **bring your own key** and give it the AI Core key.
- An enterprise agreement with Microsoft or Anthropic is the other sanctioned route.

**Option 1: AI Chat in BAS with SAP AI Core**

1. In the chat, open **Manage Models → + Add Models…**, choose **SAP AI Core**, and paste the **whole service key JSON** into the *apiKey* prompt (client ID, secret, URLs). SAP Help asks for the extended plan.

![AI Chat's Language Models dialog in Business Application Studio, with the prompt "Enter value for apiKey: SAP AI Core: Service Key" and its hint that the value is the service key JSON with clientid, clientsecret, url and serviceurls; behind it the five SAP Build models](images/bas-aichat-add-aicore-key.png)

2. Every model of the generative AI hub appears in the list, next to the SAP Build ones. In class: Claude, GPT-6 Luna, Sol and Terra, Mistral, Nova, o3, Perplexity Sonar and SAP ABAP 1.
   - **No deployment needed (trainer):** it works like AI Launchpad's chat, through the orchestration service. A deployment ID is for your own pro-code apps ([SAP AI chapter 5.3](../sap-ai/tutorial-genai-hub-python.md)).

![The Language Models list after the key was added: GPT-6 Luna, GPT-6.1 Sol and Terra, Mistral Medium 3.5, Mistral Small 4, Nova Lite, Micro and Pro, O3, o4 Mini, Perplexity Sonar and Sonar Pro, SAP ABAP 1, then the SAP Build group with Claude 4.5 to 4.7 and Gemini 2.5 Pro, each with context size and capabilities](images/bas-aichat-aicore-models.png)

3. Start by asking it to **understand the project**: it reads every file and summarises the CAP structure, so later requests don't treat your app as a generic web app. Then ask for changes, fixes, a run, or a front end; it asks to *Allow* each command (14.4).

**Option 2: Cline, the open-source agent, with the same key**

- **Cline** is a free, open-source coding agent from the Extensions marketplace (VS Code, Antigravity, BAS). It charges nothing itself; you bring a key for any provider.
- Settings → **API Provider: SAP AI Core**, then the client ID, client secret, base URL, auth URL and resource group from `key.json` (Cline's docs also offer an orchestration mode).

![Cline's Settings panel in Business Application Studio: API Provider SAP AI Core, with masked AI Core Client Id and Client Secret fields and the AI Core Base URL; the Cline extension page is open behind it](images/bas-cline-settings-aicore.png)

- **The model must be deployed:** `gpt-5.4` failed with a deployment error, `gpt-5.2` answered. Check the deployments first (chapter 5.3).
- It shows **cost and tokens** per task at the top of the chat, and asks before each command; an auto-approve mode exists, but keep it for throwaway projects (trainer). SAP's own "Vibe coding with Cline" page is archived (Oct 2026), so expect no support.

![Cline after "understand the project": the task shows $0.1139 and 21.3k tokens, the summary of the CAP service and its auth configuration, the next question being typed, and the model sapaicore:gpt-5.2 at the bottom; the BAS terminal shows the commands Cline ran](images/bas-cline-chat-cost.png)

**Option 3: GitHub Copilot**

- In BAS, Copilot is a provider in the same Manage Models dialog, with an organisation account only (step 1).
- In local VS Code, Copilot's *Manage Models* has no SAP AI Core entry. The class's way round is a **LiteLLM proxy** that turns the service key into an OpenAI-style endpoint and key, the same trick as the n8n lab ([chapter 4.13](joule-studio-intent-based.md)). SAP's own blog does it for Claude Code (Sources). Slower than a direct call (trainer).
- Other assistants that take your own key, from the trainer's search: Continue.dev and JetBrains AI Assistant. Check the vendor's terms before you trust the list.

**A coding agent builds and deploys the CAP app (trainer's demo, in Antigravity)**

1. One prompt produced the whole skeleton: `db/` with the data model and CSV sample data, `srv/` with the service and its handler, `package.json`, a README and tests. The agent checked Node.js and the CDS tools first and installed what was missing.

![Antigravity with the cap-demo project: the Explorer shows db/data with cap.demo-Authors.csv and cap.demo-Books.csv, schema.cds, srv/catalog-service.cds and .js, package.json and README.md; the agent panel reports the CAP dependencies installed and 8 files changed](images/antigravity-cap-scaffold.png)

2. `npm start` served the OData catalogue at `localhost:4004`; the agent's panel lists the files it changed and the tests it ran (5 of 5 passed).

![The same project after npm start: the terminal shows cds serving CatalogService at /odata/v4/catalog and the server listening on localhost:4004; the agent panel lists Updated Files and Verification with test/catalog.test.js and README.md](images/antigravity-cap-npm-start.png)

![The browser at localhost:4004/odata/v4/catalog/Authors: the Authors table with four rows, Emily Brontë, Edgar Allan Poe, Richard Carpenter and Martin Kleppmann, with country and audit fields](images/cap-odata-authors.png)

3. "Can we proceed with the deployment?" The agent asked where (SAP BTP Cloud Foundry via mta.yaml and cf deploy), then planned: check the CF CLI and MTA tools, configure CAP for Cloud Foundry, build the MTA archive, deploy. It needed a `cf login` first, and the class run ended on an authentication error in the wrong space.

![Antigravity's agent panel: "can we proceed with the deployment of this app", the question "Where would you like to deploy?" answered with SAP BTP Cloud Foundry, and the plan Check Cloud Foundry and MTA tools, Configure CAP for Cloud Foundry deployment, Build MTA archive, Deploy to SAP BTP Cloud Foundry](images/antigravity-cap-deploy-cf.png)

- **What you still need to know (trainer):** the CAP shape (`db`, `srv`, `app`, `node_modules`), what Node.js is, and your BTP side: a subaccount, a Cloud Foundry space and the destinations. Ask a chat model for the overview first, then direct the agent. Start with a generic app before an SAP-specific one.
- **ABAP is different:** general models write simple ABAP but struggle with complex or RAP code; that is what Joule for Developers and SAP-ABAP-1 are for (trainer). The ADT MCP server brings ABAP objects into VS Code ([SAP AI chapter 46](../sap-ai/tutorial-abap-dev-adt-mcp-server-tools.md)).
- **BTP administration from the agent:** SAP ships a remote **MCP server for SAP BTP administration** (Aug 2026) for Claude Code, Copilot and OpenCode, so a destination can be created from the chat instead of the cockpit (a learner's tip; SAP Help in Sources).
- **BAS or Build Code:** the same IDE; Build Code is the paid entry that adds its features. The old **Joule in BAS**, driven by slash commands such as `/cap-gen-app`, was rigid and is gone with the end of the Joule for Developers promotion on 30 Sep 2026; AI Chat replaced it (SAP blog, Sources).

## Check yourself

<details class="qa"><summary>Why send four small prompts instead of one big one?</summary>

- Each layer (model, data, rules, UI) can be reviewed and fixed before the next one builds on it
- Errors stay small and easy to trace

</details>

<details class="qa"><summary>Which BAS plans give you AI Chat models without your own key?</summary>

- *build-code* (SAP Build Code) and *build-default* (SAP Build), with preconfigured models
- Their free quota ends on 31 Dec 2026; after that you bring your own key

</details>

## How this page was checked

- **Course sheet read in full on 21 Nov 2026:** *Full stack application with Joule in BAS*; it has prompts only, no screenshots.
- **SAP Help read on 21 Nov 2026:** *AI Chat*, *Development Scenarios with AI Chat*, *Generative AI-Powered Development* and *What's New for SAP Business Application Studio*.
- **SAP's tutorial address checked:** it now opens the *AI Chat* page.
- **Course and SAP differ** on the slash commands; shown both ways in the note in step 2.
- Not run by me: there is no BAS dev space in this workspace.
- **Lecture 19 recording (BT204, 12 Dec 2026):** captions 0:27 to 1:40 read in full: Cline, Copilot and AI Chat with an AI Core key, the Antigravity demo and the deployment attempt (14.5).
  - 8 frames at 1080p: 39:05 and 43:10 (Cline), 1:08:10, 1:18:10, 1:24:40 and 1:25:40 (the Antigravity demo), 1:20:40 and 1:22:15 (AI Chat), all in 14.5. Cropped to the app; the browser tab strip, the tenant URL and the class's participant panel are outside the crop. Pixelated: the trainer's user folder in the terminal path.
  - Not reproduced: the frame showing the open `key.json` (a service key), SAP Help pages and the GitHub Copilot pricing page.
  - Checked on 14 Dec 2026: SAP Help *AI Chat* (Manage Models, SAP AI Core provider, extended plan), *What's New* (BYOK from 13 May 2026, AI Core providers from 15 Jun 2026, quota ends 31 Dec 2026), the SAP blog on the end of the Joule for Developers promotion, Cline's SAP AI Core provider docs and source, SAP's archived Cline page, SAP's LiteLLM blog, and SAP Help's page on the MCP server for BTP administration. SAP Help does not say that AI Chat needs no deployment; that is the trainer's explanation.

## Sources

- Mentors Pool course Drive: *Full stack application with Joule in BAS* (BT067)
- SAP Help, *AI Chat*: https://help.sap.com/docs/bas/sap-business-application-studio/ai-chat
- SAP Help, *Development Scenarios with AI Chat*: https://help.sap.com/docs/bas/sap-business-application-studio/development-scenarios-with-ai-chat
- SAP Help, *Generative AI-Powered Development*: https://help.sap.com/docs/bas/sap-business-application-studio/generative-ai-powered-development
- SAP Help, *What's New for SAP Business Application Studio*: https://help.sap.com/docs/bas/sap-business-application-studio/what-s-new-for-sap-business-application-studio
- SAP Help, *Full Stack Cloud Application* (dev space type): https://help.sap.com/docs/bas/sap-business-application-studio/full-stack-cloud-application
- Mentors Pool course, Lecture 19 recording (BT204): coding assistants with an AI Core key
- SAP Community (SAP blog), *SAP Joule for Developers: End of the Promotional Period and The Path Forward* (23 Sep 2026): https://community.sap.com/t5/technology-blog-posts-by-sap/sap-joule-for-developers-end-of-the-promotional-period-and-the-path-forward/ba-p/14490003
- Cline docs, *SAP AI Core* provider: https://docs.cline.bot/provider-config/sap-aicore
- SAP Architecture Center, *Vibe Coding with Cline and SAP AI Core* (archived Oct 2026): https://architecture.learning.sap.com/docs/ref-arch/35863c
- SAP Community (SAP blog), *Running Claude Code on SAP Generative AI Hub (SAP AI Core) via LiteLLM* (2 Jun 2026): https://community.sap.com/t5/technology-blog-posts-by-sap/running-claude-code-on-sap-generative-ai-hub-sap-ai-core-via-litellm/ba-p/14409432
- SAP Help, *Connect to the MCP Server for SAP BTP Administration*: https://help.sap.com/docs/btp/sap-business-technology-platform/connect-to-mcp-server-for-sap-btp-administration
- SAP Developer Center, *Develop a Full-Stack CAP Application with Joule* (retired; now opens the AI Chat page): https://developers.sap.com/tutorials/build-code-complex.html

Previous: [Tutorial: Bring SAP Analytics Cloud insights into Joule](tutorial-joule-sac-analytical-insights.md) · Next: [Joule with SAP SuccessFactors: the integration steps](joule-integration-successfactors.md)
