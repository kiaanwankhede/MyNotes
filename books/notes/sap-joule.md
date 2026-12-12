# SAP Joule

## 1. The Joule family

### 1.1 The members of the family

| Member | What it is | Who uses it | Where it lives |
|---|---|---|---|
| **Joule Work** | The standalone Joule app: web, desktop and mobile, with voice | Business users | |
| **Embedded Joule** | The Joule icon inside an SAP product | Users of that product | S/4HANA, SuccessFactors, BTP cockpit and more |
| **Joule Studio Classic** | Low-code builder for custom skills and agents | Developers, citizen developers | |
| **New Joule Studio** | Intent-based builder: describe a goal, it generates and tests | Developers, citizen developers | The *Develop* area of Joule Work |
| **Joule for Developers** | Design-time AI in SAP Build and ABAP tools, with SAP's ABAP LLM | ABAP, CAP and low-code developers | |
| **Joule for Consultants (J4C)** | Answers SAP project questions from curated SAP knowledge | Consultants, architects | |

- **J4C** helps functional experts configure, interpret ABAP logic and troubleshoot. **Joule for Developers** helps ABAP professionals inside their tools.

**Joule Work**
- It is the **experience layer**.
- People say "Joule Work" for the web app, and "Joule Desktop" or "Joule Mobile" for the other two.
- **Why SAP GUI and Fiori stay:** A master-data clerk who keys in ten materials in five minutes will not switch to a chat that takes three minutes per material.

### 1.2 What Joule can do: four capability types

| Type | What Joule does | Example request |
|---|---|---|
| **Informational** | Answers from SAP documentation and your grounded documents, with links to the sources | "What is a global account?" |
| **Navigational** | Shows or opens the right app or screen | "Where can I create a purchase order?" |
| **Transactional** | Creates, reads or updates business data through the conversation | "Add this user to the subaccount as administrator" |
| **Analytical** | Answers with charts, key figures or summaries | "Show discount by sales manager as a chart" |

![Joule's list of subaccounts, each name with its ID (company-named subaccounts and all IDs pixelated), ending with View in Cockpit; behind it, System Landscape → Formations](../sap-joule/images/joule-btp-navigational.png)

- **Transactional:** if details are missing, Joule asks for them one by one. Before it changes anything, it shows what it will do and waits for *Confirm*.
- **Analytical needs SAP Analytics Cloud:** Joule draws the charts from an SAC model, not straight from S/4HANA or SuccessFactors.

### 1.3 Assistants, agents and skills

Inside Joule Work, three levels share the work.

| Level | What it does | Analogy | Example |
|---|---|---|---|
| **Joule Assistant** | Orchestrates work for one persona or domain | An executive's personal assistant | Accounts Payable Assistant |
| **Joule Agent** | Owns one area of that work and plans in a loop | A specialist on the team | Payment Inquiry Handling Agent |
| **Joule Skill** | Does one atomic action, often one API call | One app on a phone | Get the payment status of an invoice |

- **Agents** are agentic AI: an LLM as the brain, a goal, tools, and a loop until done. Each assistant coordinates several agents.
- **Skills** are the smallest unit: get, create, update or delete one business object.
  - Agents call skills as **tools**. They can also call MCP servers or other agents.
- **What you can build yourself:** custom agents and custom skills, in Joule Studio. Assistants are SAP-delivered.
- **SAP's standard agents and assistants need no deployment.** They appear when the licences, system prerequisites, AI units, Joule enablement and the user's roles are in place.

### 1.4 Why levels? Progressive disclosure

- A model's context window is limited, and every tool description you put in it costs tokens and attention.
- So Joule reveals the choices **one level at a time**:
  1. Joule Work sees only the assistants' names and descriptions, and picks one.
  2. That assistant sees only its own agents, and picks one.
  3. That agent sees only its own tools, and calls the right skill.
- **Consequence:** names and descriptions are the routing table. Write them for the model, in plain words, not as technical IDs.

### 1.5 Finding what SAP ships

- **SAP Discovery Center → Business AI:** on 21 Nov 2026 it showed 44 Joule Assistants; the agents tab showed 327 agents a day earlier.
- **What an assistant page shows:**
  - Purpose, autonomous domain and business value.
  - **Agents in assistant:** the agents it coordinates. Each agent page shows its pricing tier.
- The 3-Pager is the quickest way to see personas, main agents and SAP's value estimate.

### 1.6 One Joule runtime, many entry points

- Every Joule front door uses one base service in your BTP subaccount: the **Joule** service.
  - SAP-delivered and your own custom skills and agents run against it.
- You subscribe to it once; every SAP product's Joule icon and Joule Work then connect to the same instance.
- **Two ways to connect a product:** with an SAP solution, or through SAP Build Work Zone.
- **J4C needs its own subaccount.**

**Example: Joule for SAP SuccessFactors**
- **SAP-managed provisioning:** SAP does the technical setup and integrations for you.
- **Customer-managed provisioning:** you do it in BTP, with full control:
  1. Register the SuccessFactors system in your global account.
  2. Run the **Joule booster**.
  3. Integrate SAP SuccessFactors Work Zone with SuccessFactors through Unified Customer Landscape.
  4. Configure the Identity Provisioning service, set up Joule in SuccessFactors Mobile, and grant permissions to users.

### 1.7 What is free and what costs

| Tier | What is in it | How it is paid |
|---|---|---|
| **Base AI** | **Joule Work, base** (questions, navigation, everyday actions) and **embedded AI** in SAP apps | Included in every SAP cloud subscription; no AI units |
| **Premium AI** | **Joule Work, Agentic Thinking**; Joule Assistants and Agents; Joule for Consultants, Document AI, Document Grounding and more | **AI units** |
| **Custom-built AI** | Your own agents, apps and n8n workflows in **Joule Studio** | Authoring free; production runtime billed on consumption |

- Every agent is **standard** (0.02 AI units per action) or **advanced** (0.05 AI units per action).
- An **action** is one step: calling a service, triggering a workflow or generating a response. A task can take several.
- Assistants are not priced separately: you pay at the agent level. Extending an SAP agent with text instructions costs nothing extra.
- **Joule for Developers:** a free offer at the time of writing. After it expires, access moves to AI units.

## 2. Joule Studio Classic

### 2.1 Classic and new Joule Studio

| | Joule Studio Classic | New Joule Studio |
|---|---|---|
| **Where** | Inside SAP Build Process Automation, opened from the SAP Build lobby | The *Develop* area of Joule Work |
| **How you build** | Low-code: you configure flows, prompts and settings by hand | Intent-based: describe the goal; it writes requirements, code and tests, then shows a preview |
| **Code** | None you can see or change | Generated code you can read and edit; switch between design and code |

- **Why it sits inside Process Automation:** that product already had a graph editor, destinations, environments and access control. Joule Studio reused them.
- There is no Joule Studio in the BTP trial. SAP's Architecture Center lists an enterprise account (CPEA, BTPEA or subscription) as the first prerequisite.
- **The new Joule Studio works differently:**
  - No BTP role collections. Access comes from two groups in SAP Cloud Identity Services, `JouleStudioDeveloper` and `JouleStudioAdministrator`.
  - Assign them separately in the non-productive and the productive tenant.
  - Developers see only their own solutions; administrators see and deploy everything.

### 2.2 Setting it up

- **SAP Help requires:**
  - SAP Build
  - an active user (developer) licence
  - A Joule licence: **Joule Base** (SKU 8019544) or **Joule Premium**
  - **Google Chrome or Microsoft Edge.** Other browsers are not supported.
- Joule for Consultants and Joule for Developers licences are separate.
- **In the subaccount:** the class had five subscriptions: Joule (plan *foundation*) and, on plan *build-default*, SAP Build Process Automation, SAP Build Apps, SAP Build Work Zone (standard edition) and SAP Business Application Studio.

**Opening it**
1. In the BTP cockpit, open *Instances and Subscriptions* and launch SAP Build Process Automation. You land in the **SAP Build lobby**.
2. Choose **Create**. The options depend on what the subaccount has; Joule Studio appears as *Joule agent and skill*.

![The SAP Build lobby with the Create Project dialog: four objectives, Application, Automated Process, Joule Agent and Skill ("Use Joule Studio, classic edition to create and deploy Joule agents and skills with drag-and-drop simplicity") and Business Site; the project names behind it are pixelated](../sap-joule/images/studio-lobby-create-project.png)

- The project page has three tabs: **Artifacts**, **Triggers** and **Dependencies**. **Create** adds a skill or an agent; **Test** and **Release** sit top right, and the **Design Console** at the bottom lists errors.

![A new project, test ai project, in Joule Studio classic edition: Artifacts (0), Triggers (0) and Dependencies (0), the Create and Generate buttons, Test and Release top right, and the Design Console at the bottom](../sap-joule/images/studio-new-project.png)

### 2.3 The control tower

![The Control Tower in the SAP Build lobby: Tenant Configuration (Tenant Details, Auto Import and Deploy, Governance Rules, Governance Requests, Environments, Generative AI, AI Agent Builder Activation), Backend Configuration (Destinations, Mail Server, SAP Cloud ALM, External Authentication), Agent Configuration (Agents, Agent Groups, Agent Attributes, Mass Registrations, Agent Update, External IP Safelist) and Joule (Document Grounding, Orchestration, Joule Assistants)](../sap-joule/images/studio-control-tower.png)

- Most tiles belong to SAP Build Process Automation. For Joule Studio the class used **Environments**, **Destinations** and **Joule Assistants**; **Generative AI** and **AI Agent Builder Activation**:

**Two switches in the control tower**
- **AI Agent Builder Activation** tile: switch it on before you deploy a project that contains a Joule agent.
- **Generative AI** tile: switch it on to get vibe coding (building an agent by describing it to the Joule assistant).
  - These features are deprecated from January 2027.

**Environments**

| Environment | Who sees it | Use it for |
|---|---|---|
| **Private** (the Architecture Center calls it standalone) | Created for each user; only that user unless they add others | Your sandbox: develop and test without affecting anyone |
| **Shared** | Created by a `ProcessAutomationAdmin`; shared with `ProcessAutomationDeveloper` users | Line-of-business test or production; each can have its own destinations and permissions |
| **Public** | Every user of the tenant | Older model. SAP Help still lists it; the course tenant warned that it is being deprecated |

- An environment can be shared with at most **10 user groups** (execute or admin rights) or **5 users**, not a mix.
- **In real projects (course):** developers test in their private environments. An admin creates the shared environment and decides who may deploy to it, because everything there is visible to everyone.

**Standalone or shared: the environment's Joule setting**
- *Joule Digital Assistant* shows **Standalone**, the default.
- **Standalone:** the custom skills and agents deployed there run only in a sandbox Joule, at the Joule URL plus `/standalone/<environment>`.
  - Your normal Joule does not see them.
  - Others can use a standalone Joule too if you give them *View Access*.
- **Shared:** the gear icon opens *Joule Settings*. Switch on **Share Environment Capabilities** and apply.
  - Per SAP's Architecture Center, deploys to the unified Joule across SAP apps such as SAP Build Work Zone, S/4HANA and SuccessFactors. It appears next to SAP's own capabilities.
- Only an administrator can switch it.

![An environment's Joule tab (environment name, author's email and project names pixelated): Joule Digital Assistant marked Standalone, with View Access and Launch; four deployed capabilities with their versions; and the Joule Settings dialog with the Share Environment Capabilities switch, off](../sap-joule/images/studio-env-joule-settings.png)

### 2.4 Destinations: how skills reach systems

- You create destinations in the **BTP subaccount** (SAP BTP chapter 8). In the control tower you only **add** them, so Joule Studio can use them.
- A skill never names a real destination. It uses a **destination variable**, and you pick the real destination when you test or deploy (2.12).
  - **One variable per logical system.**

**Three steps before a skill can reach a system**
1. Destination in the subaccount (2.5)
2. Add it in the control tower (2.5)
3. Create an action project (2.6)

- Steps 1 and 2 are usually the admin team's job; the AI developer starts at step 3.
- A system on premise also needs SAP Cloud Connector between BTP and the system.

- **Which user the backend sees depends on the destination (course).** No authentication or a fixed technical user gives every Joule user the same access. OAuth that passes on the user's identity applies each user's own roles.
- **Who may do what** stays with the backend: Joule acts as the signed-in user's proxy.

### 2.5 Set up environments and destinations for Joule skills

**Create an environment for testing Joule skills**
1. **SAP Build lobby** → **Control Tower, then the Environments tile**.
2. In the *Create Environment* dialog: **Environment Name**, **Description**, then **Create**.

![Create Environment dialog: name and identifier tutorial, colour Indigo, a description, and the Create button](../sap-joule/images/t21-02-environments-create.png)

3. Open your new environment and choose its **Joule** tab.

![The environment's Joule tab: Joule Digital Assistant (Standalone), a greyed Launch button, and No Data under Environment Capabilities](../sap-joule/images/t21-03-environments-joule.png)

**Create the destinations**
1. Open the **SAP BTP cockpit** for the subaccount where SAP Build runs, and go to **Connectivity → Destinations**.
2. Choose **Create**, then **From Scratch**, then **Create**.

![BTP cockpit: Connectivity > Destinations, and the Create New Destination dialog with From Scratch selected](../sap-joule/images/t21-04-destinations-s4hanamock-scratch.png)

3. Under **Additional Properties**, choose **Add Property** three times and enter:

| Key | Value |
|---|---|
| `sap.processautomation.enabled` | `true` |
| `sap.applicationdevelopment.actions.enabled` | `true` |
| `sap.build.usage` | `odata_gen` |

![Create Destination form, numbered: name, URL, three Add Property rows with their values, then Create](../sap-joule/images/t21-05-destinations-s4hanamock-create.png)

4. Choose **Create**, then **Check Connection**.

**Link the destinations to your environment**
1. In the **SAP Build lobby**, choose **Control Tower**, then **Destinations**.
2. Choose **Add**.

![Control Tower > Destinations: No results found, and the Add button](../sap-joule/images/t21-09-controltower-destinations.png)

![Add Destination, step 1 Select Destination: Badge_Service selected; S4HANA_MOCK also listed; Next button](../sap-joule/images/t21-10-controltower-destinations-select.png)

3. Choose **Specific Environments**, search for your environment and select it.

![Add Destination, step 2 Associate Environments: Specific Environments, the search finds tutorial, and it is ticked](../sap-joule/images/t21-11-controltower-destinations-associate-environments.png)

4. Search for **Public** and select it as well (see the note in 2.3), then choose **Add Destination**.

### 2.6 Action projects: the API layer

- **Actions** are SAP Build's reusable API calls. SAP Build Process Automation uses them to reach SAP and non-SAP systems with GET, POST, PATCH and other calls.
- A Joule skill in Joule Studio Classic can call the same published actions directly.
- One action project uses **one destination**. It can hold many actions for that system: business partners, invoices and sales orders can share one S/4HANA project.

**Create the action project for business partners**

1. Open the **SAP Build lobby.** In the left menu choose **Connectors → Actions**, then **Create**.

![SAP Build lobby: Connectors > Actions selected, an empty list, and the Create button](../sap-joule/images/t22-01-actions-create.png)

2. Choose the API source:
   - an **OData destination**, to generate actions from the service. In *Choose an API Source*, open **Live API** and choose **OData Destinations**.
   - SAP Business Accelerator Hub, for SAP's standard APIs (for example SuccessFactors or S/4HANA)
   - others, such as CAP, ABAP, BAPI, Integration Suite, an uploaded specification, or from scratch

![Choose an API Source: the Live API group, with the OData Destinations tile marked](../sap-joule/images/t22-02-actions-choose-source.png)

3. In *Browse OData Destinations*, choose the **S4HANA_MOCK** tile.
   - **Pick the operations.** From an OData destination the generator proposes every get, create, update and delete for every entity.

![The operations of S4HANA_MOCK (OData V2), grouped by entity, and the Next button](../sap-joule/images/t22-04-actions-browse-mock.png)

4. Give the project a **name** and a **description**, then choose **Create**.
5. Select these two operations, then choose **Add**:

![Add Actions: filtered to GET, the two business partner operations ticked (2 of 20 allowed), then Add](../sap-joule/images/t22-06-actions-mock-select.png)

6. Select the action **Retrieves business partner data by using business partner number**.
7. **Adjust** inputs and outputs: remove fields you do not need, and change types where needed, for example a badge ID to number.
   - Open the **Output** tab. Under *Body*, remove every field except `BusinessPartner`, `FirstName` and `LastName`.

![Output tab of the single-partner action: only BusinessPartner, FirstName and LastName left in the body](../sap-joule/images/t22-08-actions-mock-output.png)

8. **Test** each action against a real destination on the *Test* tab.

![Test tab: destination S4HANA_MOCK, BusinessPartner 1003764, and the Test button](../sap-joule/images/t22-09-actions-mock-test.png)

9. **Release, then publish.** The status moves from *editable* to *released* to *published*. Only published actions appear in Joule Studio's *Browse All Actions*.
   - Choose **Release** and confirm with **Release** in the dialog.
   - Choose **Publish** and confirm with **Publish**.

![The released project (version 1.0.0) with the Publish button marked at the top right](../sap-joule/images/t22-14-actions-mock-publish.png)

**Variation: filter an action**

- Copy the business partner action project and add a filter.
- The action already has the standard OData query options: `$top`, `$skip`, `$filter`, `$orderby` and `$inlinecount`.

1. Choose **New Field**. Enter `FirstName` as the **Key** and as the **Label**, then choose **Add**.

![Add New Field: New Field tab, key FirstName, parameter custom, type string, label FirstName, then Add](../sap-joule/images/t24-05-action5.png)

2. Click the **Value** cell of `$filter`. In the `$filter` side panel, click the **Value** field to open the filter editor.

![The parameter list with the new FirstName row; the $filter value cell and the Value field in its side panel are marked](../sap-joule/images/t24-06-action7.png)

3. In *Apply Filters* (*Condition Editor* tab), set:
   - **Column:** `FirstName`
   - **Condition:** `equal to`
   - **Criteria:** `${FirstName}`, the new input field
   - Choose **OK**.

![Apply Filters, Condition Editor: FirstName, equal to, ${FirstName}](../sap-joule/images/t24-07-action9.png)

4. Open the **Test** tab, enter `Jane` in **FirstName**, and choose **Test**.

![Test tab: destination S4HANA_MOCK, FirstName Jane, Test; the response holds one result, Jane Roe 1003765](../sap-joule/images/t24-08-action12.png)

**Variation: SAP standard API (SuccessFactors User Management)**

Find the API and a working request body on SAP Business Accelerator Hub first, then build the actions.

1. Open **api.sap.com** → SAP SuccessFactors → **User Management**. Its *User* entity has four operations: GET `/User` (all), POST `/User` (create), GET `/User('{userId}')` (one) and PUT `/User('{userId}')` (update).
2. **Try Out** with the environment **Sandbox**.
3. In the SAP Build lobby: **Connectors → Actions → Create** → *SAP Business Accelerator Hub* → SuccessFactors → **User Management**.

![SAP Business Accelerator Hub, SAP SuccessFactors Foundation Platform APIs › User Management: the API Reference tab with GET /User, POST /User, GET /User('{userId}') and PUT /User('{userId}'), plus User Permissions and Service Operations; the avatar is pixelated](../sap-joule/images/sf-api-hub-user-management.png)

- GET reads, POST creates, PUT updates. Many SAP APIs leave out DELETE for critical data.
- In a real project you agree the API and its body with the SuccessFactors or S/4HANA team. The AI assistant only speeds up the first try.

### 2.7 Building a skill

**Step 1: Create the project and the skill**

1. **Create → Joule Skill**

![Project overview with no artifacts yet; the Create menu open, with Joule Skill marked](../sap-joule/images/t23-04-create-skill.png)

![The Create Joule Skill dialog: Name Greeting User, Identifier greetingUser, Description "Greet the user by their…", with Create and Cancel](../sap-joule/images/studio-create-skill.png)

2. Enter the skill name `CreateBadge` and the same description, then choose **Create**.
   - **The description matters most.** Joule uses the **description** to decide when to run the skill. Write it in English, even for users in other languages; Joule translates in the background.
3. You get a **Trigger** ("When a scenario is called") and an **End**.

![The skill editor: Trigger "When a scenario is called", then End; on the right, the General tab with the identifier, the description and the two switches Allow Joule to generate a response and Allow skill to be started directly by a user, both on](../sap-joule/images/studio-skill-settings.png)

**Step 2: Define the inputs and outputs**

| Setting | Default | What it does |
|---|---|---|
| **Allow skill to be started directly by a user** | On | Off: only another skill or an agent can start it |
| **Allow Joule to generate a response** | On | Off: you must add a *Send Message* step yourself |
| **Inputs** | — | Name, description, *Required* (Joule asks the user if missing) |
| **Outputs** | — | Mandatory when another skill calls this one; also needed when Joule generates the response |

- **No model setting on a skill.**
- **Skill inputs are always text**, because they come from a chat. If an action field needs a number, use *Apply formula* and convert, for example with the string-to-number function.
  - The input type cannot be changed; output types can.

1. **Trigger:** switch off **Allow Joule to generate a response.**
   - *Allow skill to be started directly by a user* stays on, as in SAP's screenshot.

![Trigger side panel: Allow Joule to generate a response switched off](../sap-joule/images/t25-26-process-skill7.png)

2. **Add Input**

![Configure Skill Inputs: EmployeeID (required), Status and CommunityID, then Apply](../sap-joule/images/t23-09-inputs-configure.png)

3. **Add Output**

![Configure Skill Outputs: Badge (Number), Employee ID and Employee Name (String), all required, then Apply](../sap-joule/images/t23-10-outputs-configure.png)

**Step 3: Add the first action (look up the employee)**

- **Call action:** calls an API from an **action project**, which wraps an OData or REST API (2.6).
  - The action has success and failure branches. Inside an agent you rarely need them, because the agent reads errors and reacts.

1. Choose the **+** between *Trigger* and *End*, then **Call Action**.

![Choose what happens next: Run Process, Call Action, Run Automation, Send Response, Launch Joule Skill, Check Condition and Set Variables](../sap-joule/images/studio-step-picker.png)

![The Action panel: Browse All Actions marked, Browse All RFC Actions below, and no actions added yet](../sap-joule/images/t23-14-firstaction2.png)

![Browse library: the published actions from both projects; the single-partner GET action marked](../sap-joule/images/t23-15-firstaction3.png)

2. The action asks for a destination variable. Open **Destination Variable** and choose **+ Create Destination Variable**.

![Create Destination Variable: identifier S4HANA_MOCK, description BusinessPartner API, type Destination, then Create](../sap-joule/images/t23-17-firstaction5.png)

3. Open the **Inputs** tab and click the `BusinessPartner` field. In the *Skill Content* pane, under *Skill Inputs*, choose **EmployeeID**.

![Inputs tab: BusinessPartner mapped to EmployeeID, picked from Skill Inputs in the Skill Content pane](../sap-joule/images/t23-19-firstaction7.png)

4. Open the **Outputs** tab and expand the tree: `result → A_BusinessPartnerType` with `BusinessPartner`, `FirstName`, `LastName`.

![Outputs tab of the first action: result > A_BusinessPartnerType with the three fields; close, then Save](../sap-joule/images/t23-20-firstaction8.png)

A second action, `createBadge`, is added the same way, with its own destination variable `Badge_Service`.

- Add each call to the **success path** (the 2XX branch) of the previous call. The error branch (4XX) carries only the error payload.
- **Limits for action tasks** (time and size): A large unfiltered result can hit these limits. Filter at the API, for example with `$top` and `$filter` on OData (2.6).

**Step 4: Add the message card**

- **Send message:** a card with a title, text and variables, for example *Hello, {first name}. How are you?*

1. **Open Message Editor.**

![Send Message step selected in the flow; its side panel with the Open Message Editor button](../sap-joule/images/t23-29-sendmessage-2.png)

- **Data Mapping:** under *info → general* are the user's first name, last name, email, locale and user ID, written like `${info.general.firstName}`.

![Edit User Interaction: Message Type Illustrated Message, Title Greeting User, Text "Hello, ${info.general.firstName}. How are you?", the Data Mapping list (context, info, general: First Name, Last Name, Email, Locale, User Id) and a preview card](../sap-joule/images/studio-send-message.png)

**Step 5: Map the outputs at End**

1. Click **End**. For each skill output, click the field and pick the value from the `createBadge` result.
   - Set the skill's output type to the API's response schema, and map the results into it.

![End step: Badge, Employee ID and Employee Name mapped from the createBadge result, then Save](../sap-joule/images/t23-33-end-configuration.png)

**Step 6: Test, release and deploy**

- Test it (2.10), then release and deploy it (2.11).

**Variation: let Joule write the reply**

- **Add Input**: name `FirstName`, description "First name of employee", **Required** ticked. Choose **Apply**.
- **Add Output**:
  - **Name** and **Description:** `Employees`
  - **Type:** `Any`
  - **List:** ticked, because the search can find several people

![Configure Skill Outputs: Employees, type Any, List ticked, Required not ticked](../sap-joule/images/t24-19-skill12b.png)

- **Add the filtered action** (2.6). The other inputs (`$filter`, `$top` and so on) stay empty; the filter is built from `FirstName`.

![Inputs tab of the action: FirstName mapped to the skill input FirstName; the OData parameters left empty](../sap-joule/images/t24-24-skill20.png)

- **Map the output at End**

![End step: Employees mapped to list - results from the action's result](../sap-joule/images/t24-26-skill22.png)

**Variation: run an automated process from a Joule skill**

1. **Create a project for the process:** choose the **Automated Process** tile.

![Create Project, Objective: the Automated Process tile selected, then Next](../sap-joule/images/t25-02-process-create2.png)

![Create Project, Type: Process selected; Automation is the other choice](../sap-joule/images/t25-03-process-create3.png)

![Create Project, Name: InitiateSecurityChecksViaEmail and its description, then Review](../sap-joule/images/t25-04-process-create4.png)

2. **Build the process:** choose **Create** (the process option).
3. Process inputs: **Add Input**

![Configure Process Inputs: EmployeeID, FirstName, LastName and BadgeStatus, all String and required, then Apply](../sap-joule/images/t25-09-process-create9.png)

4. Choose the **+** before *End*, then **Email**.

![Choose what happens next in a process: Form, Approval, Email (marked), Notification, Decision and more](../sap-joule/images/t25-11-process-create11.png)

5. **Open Mail Body Editor.**

![Send Mail step: To (blurred), Subject Lost Badge, and Open Mail Body Editor; the body is still empty](../sap-joule/images/t25-12-process-create13.png)

6. Write the mail text and insert the inputs from the list.

![Edit Mail Body: Process Inputs under Value Binding, and the mail text with the four inputs inserted](../sap-joule/images/t25-13-process-create14b.png)

7. **Release, deploy and publish the process:** release and deploy it as in 2.11, then **Publish to Library**.
   - Without this step, Joule Studio cannot find the process. Release and deploy alone are not enough.

![Lobby: the process project selected, Versions tab, and Publish to Library in the menu of version 1.0.0](../sap-joule/images/t25-18-process-publish1.png)

8. **In the skill:** choose the **+** between *Trigger* and *End*, then **Run Process**.
   - A skill cannot read a process's results, so there is nothing to return.

![All four process inputs mapped to the matching skill inputs from Skill Content](../sap-joule/images/t25-35-process-skill15.png)

### 2.8 Building an agent

1. **Create → Joule Agent:** name, identifier and description. The hint asks you to describe what the agent can do, its goals and its tasks, with key words.
   - The description matters, as for skills: Joule reads it to decide when to call this agent. Make it clear and business-oriented.

![The Create Joule Agent dialog: Name, Identifier, a hint to describe the agent's capabilities, objectives and tasks with relevant key words, and Description; behind it, the project's two skills](../sap-joule/images/studio-create-agent.png)

2. Fill the five tabs: **Expertise and Instructions**, **Model Settings**, **MCP Servers**, **Tools** and **Agent Output**.
   - First tab: **Expertise** (one line), **Instructions** (a long text) and **Additional Context**.

![The agent greet user and get order details agent, tab Expertise and Instructions: Expertise "You are an agent helpful for getting order details from northwind and you greet users"; the instructions being typed, "When asked to greet users, you can use this skill …"](../sap-joule/images/studio-agent-instructions.png)

3. **Save**, then **Test**.

**Model Settings**
- **LLM provider**, a **base model** and an **advanced model** (OpenAI, GPT-4o mini and GPT-4o in SAP's screenshot).
- In the class tenant the two fields were labelled **Response model** ("generating the final user-facing response") and **Planning model** ("planning and tool selection").

![Model Settings: LLM Provider Google, Response model Gemini 2.5 Flash (the model used for generating the final user-facing response) and Planning model Gemini 2.5 Pro (the model used for planning and tool selection)](../sap-joule/images/studio-agent-models.png)

- **Backup LLM provider:** a switch that fails over to another provider automatically when the main one is slow or unavailable.

**Choosing the step limit**
- **Agent execution steps:** the maximum number of thinking steps, and pre- and post-processing steps.
  - SAP's note: the pre- and post-processing steps make the agent break down the task, which improves planning and the answer.
- Each plan, tool call and check is a step. When the limit is hit, the agent stops without an answer.
- The course tenant's default was **25**. Too low (5 or 10) fails requests with two or three tasks in them.
- Too high lets a failing agent retry many times, and every step costs AI units. The course suggests 25 to 50 for most agents.
- **Estimate it from the workflow:** count the calls in the core path and add planning and checks. The class agent fetched the orders once and then five customers, so six calls plus planning, well under 25. An agent never needs fewer steps than its workflow has calls, and the timeline is not a one-to-one count of them.

**Agent Output**
- **For people:** Text, with *Allow Joule to interpret* on, so the reply reads naturally.
- **For another agent:** JSON, Markdown or a Data Type, with interpretation off, so the structure survives.
- Build **small agents for specific tasks**; they perform better than one large agent.

![Agent Output: Output Format Text, and the switch Allow Joule to interpret the output of the agent, off ("If this option is disabled, Joule will show the output exactly as provided by the agent")](../sap-joule/images/studio-agent-output.png)

**Tools you can attach**
- **Calculator**, **Documents** (document grounding; needs a resource group from SAP AI Core), **Joule skill**, and **Joule agent**.
- **Add Tool → Joule Skill.**

![Tools tab: the Add Tool menu with Calculator, Documents and Joule Skill (marked)](../sap-joule/images/t26-14-add-tool-joule-skill.png)

- Only skills and agents in the **same project** can be attached; every project deploys as one unit. Classic has no extension of SAP's own agents.
- An agent can call a subagent, but not the other way round: SAP does not allow cycles.
- **Require user confirmation before running:** a setting on an attached skill.
  - The agent shows what it is about to do and waits for *Yes, proceed* or *No, cancel*.
  - Use it on every skill that creates, changes or deletes data. A *Prompt for Generated Response* sets what the confirmation shows.
  - Add a **confirmation step** before any create, update or delete, so the user sees and approves the change.

**Document grounding for the Documents tool**
- **Documents** asks for a description and a **Document Analysis**.
- The grounding behind it is built in SAP AI Core. Per the course, that is the only link between your AI Core and Joule Studio; the agent's models come from SAP, not from your AI Core.

1. **A destination to SAP AI Core**, in the Joule Studio subaccount (*Connectivity → Destinations*): HTTP, *OAuth2ClientCredentials*, with the AI Core key's AI API URL, client ID and secret, and `<url>/oauth/token` as the token URL.
   - Why a destination: Joule Studio runs AI Core's data repository pipeline under the hood, and AI Core may sit in another subaccount (trainer).
2. **A destination to the object store**
3. **Control Tower → Document Grounding → Add**
   - **Simple** creates the resource group and the pipeline in SAP AI Core. Steps: General Information, AI Core Destination, Object Store Destination.
   - **Advanced** uses a resource group and pipeline that already exist. Steps: General Information, AI Core Destination, Resource Group, Pipeline.
4. **Agent → Tools → Add Tool → Documents:** a description and the document analysis. Grounding is set per agent; attach the tool to each agent that needs it.

![Control Tower → Document Grounding, Add Document Analysis: the steps General Information, AI Core Destination and Object Store Destination; Name tutorial, Description "test documents from s3", and Type Simple ("automatically creates resource groups and pipelines in the AI Core instance") or Advanced ("allows you to select from pre-configured resource groups and pipelines")](../sap-joule/images/studio-document-analysis-add.png)

![Add Tool → Documents on the agent sf agent: Description (required) and Document Analysis (required, Select an option), with "Document analyses are maintained in the control tower. Learn More"; the Add Tool menu offers Calculator, Documents, Joule Skill and Joule Agent](../sap-joule/images/studio-documents-tool.png)

### 2.9 Skill or agent? Orchestration and MCP

**Orchestration lives in the instructions**
- Classic is no-code, so the instructions are your program. Write the order in plain words: *Always call "Greet User" before "Get Order Details"*.
- **Agent to agent:** attach the other agent as a tool, and say in the instructions what it returns and what to do with it.
- A well-named skill is often found even without instructions, especially by a strong model. Instructions make it predictable.

**Many skills or one MCP server?**
- Five related actions (get one order, get all, create, update, delete) can be five skills attached to one agent.
- Or one **MCP server** exposing the same five as tools, attached once.
- The course recommends MCP as the better practice for related API sets; skills came first in Joule Studio, MCP support later.
- The difference shows on big APIs. Creating a SuccessFactors user as a skill took one input and one hand mapping per field (2.7). An MCP server hands the agent the tool's schema, and the agent fills the fields itself.

### 2.10 Testing

- **Test** asks for an environment (normally your private one) and a real destination for each destination variable.
- It deploys a test package to that environment only. Your company's main Joule does not see it.
- A **Test** tab opens with a Joule chat on the left and the **timeline** on the right.

![Testing Greeting User: "greet me by my name" returns the card "Greeting User – Hello, … How are you?" and Joule's reply; the timeline shows Initialize, Welcome and Greeting User, and the details pane shows the skill's output (the name and the user ID are pixelated)](../sap-joule/images/studio-test-skill.png)

![Testing the agent with "get order details": the timeline shows Scenario selection, Resolving input slots, Greet User And Get Order Details, Agent invoked, then Direct prompt, Decomposition and Agent planning; the details pane shows the task the agent took from its instructions](../sap-joule/images/studio-test-agent.png)

- In the Timeline, expand the nodes. Click a skill name to see its inputs and outputs under *Details*.

![Timeline: Agent > Agent Thinking and skill calls; GetMaterialStockLevels selected, with its input and output data](../sap-joule/images/t26-22-test-timeline-and-details.png)

- **Plan a UAT (trainer):** while developing you phrase requests with the same words you put in the names and descriptions, so routing looks perfect. Four or five real users will phrase things differently; their failed requests tell you which names and descriptions to reword.
- **Fixing routing after go-live (trainer, Lecture 17):** ask the user for a screenshot of how they phrased it, and add those phrasings to the agent's instructions (*if the user asks like this, do this*). A skill has only its name and description to tune; an agent also takes example requests.

### 2.11 Release and deploy

1. **Release** a version of the project. Check first: a project without triggerable skills, or with blank input or output names, can be released but fails at deployment.
   - Choose **Release** at the top, then **Release** in the dialog.

![Release Project for a second release: Version with three choices, Contains only patches (selected), Contains minor changes and Contains significant changes which may impact dependent projects; Release Version 1.0.1 and Release Notes (the project name is pixelated)](../sap-joule/images/studio-release-version.png)

- **Deploy appears only on a released version.** The list next to the project name switches between *Editable* and each version.

2. **Deploy** it to an environment and pick the real destinations.
   - Choose **Deploy**, select your environment, and choose **Deploy**.
   - Standalone or shared: see 2.3.

![Released project: Deploy, then Choose an Environment with tutorial selected (Joule Digital Assistant: Standalone)](../sap-joule/images/t23-36-project-deploy-environment.png)

- Each environment in the list shows its Joule type and the version deployed there. Where a version is already deployed, the buttons read **Upgrade** (install the new version over it) and **Undeploy** (remove the project).
- **Then the destinations.** *Define Variables* asks, for each destination variable, **Set new value** (pick a destination) or **Use existing value**.

![Define Variables while deploying: the variable Badge with Set new value and Destination northwind, and the variable S4H with Set new value and an empty Select a destination; Deploy and Cancel (the project name is pixelated)](../sap-joule/images/studio-deploy-destinations.png)

- When it finishes, the project shows **Deployed** and **Active**, and *Deployed in → Environments* links to each environment.

![The project Overview after deployment: 1.0.1 Deployed and Active, Deployed in Environments, and three artifacts: check leave balance and update leave balance (Joule Skills) and Leave Management Agent (Joule Agent); names pixelated](../sap-joule/images/studio-deployed-active.png)

3. **Allow time:** deploying to a shared environment in a production tenant can take **up to 30 minutes**, because SAP's own skills and agents live there too.
4. Monitor or stop it under **Joule Shared Capabilities**.
5. **Test where you deployed.**
   - **Standalone:** the environment's Joule tab → select the project → **Launch** opens the sandbox Joule. If a skill and an agent both match, Joule asks which to use; the fix is in 2.7.
     - Find it under **Control Tower → Environments**.
   - **Shared:** any Joule surface, for example the Joule button on a SAP Build Work Zone site.

![The environment's Joule tab now lists CreateBadge 1.0.0; the Launch button is marked](../sap-joule/images/t23-39-assistant-launch.png)

### 2.12 Dev, test and production

- **One Joule Studio, several environments.** For example, one shared with test users and one with all users. Each deploy picks that stage's destinations, such as a quality or a production S/4HANA.
- **Separate subaccounts** mean separate Joule Studios: export the project and import it into the next one (below). Less common, because environments already separate the stages.
- **Export and import:** a project can be exported as an `.mtar` file and imported in another lobby with *Import* (SAP's agent tutorial ships its skills this way).
- **How a rollout runs:** deploy to a standalone environment for a group of beta business users first. Their feedback (too keyword-driven, does the wrong thing) drives versions 1.1, 1.2 and so on; when they call it stable, deploy to the shared environment.
- **Nothing enforces the order.** You can deploy a version to production without QA. Admins guard it, often through a ticket with test evidence, and developers usually can't deploy to production.

## 3. The new Joule Studio

### 3.1 Intent-based development: the general path

**Step 1: Get started**

1. Open **Joule Work** and choose the **Develop** area.
2. On the **Agent** tile, choose **Create**.

![Joule Studio's Create a new solution page: Agent, n8n Workflow, Application and Extension tiles; Develop and Agent's Create marked](../sap-joule/images/t27-01-010bis-create-solution.png)

3. **New Solution**
   - **Name:** `HR Virtual Assistant`
   - **Intent Statement**, SAP's text to paste

     ```text
     Create an AI agent that acts as an HR virtual assistant, answers employee HR questions,
     analyzes workforce data, predicts attrition risks, and generates actionable insights and
     development recommendations using simulated HCM data.
     ```

![Create Agent dialog: New Solution, name, intent statement, Quick Create ticked, then Create](../sap-joule/images/t27-02-030-define-solution-details.png)

**Step 2: Intent**

- In this phase the tool works out your intent. *Intent fit* shows how well the proposed solution matches your goal.
- Review the intent on the **Idea Board** (*Intent* tab). To change something, say so in the chat.

![Idea Board, Intent phase: intent, problem statement, goals, business context, and the recommended solution with intent fit 92%](../sap-joule/images/t27-05-040-intent-ready.png)

**What the intent document holds**

| Part | What it records |
|---|---|
| **Intent** | The goal in one paragraph |
| **Problem Statement** | |
| **Goals and Metrics** | |
| **Business Context** | Where the solution sits in SAP's end-to-end processes |
| **Business Process** | |
| **Recommended Solution** | |
| **Intent fit** | |
| **Fit-gap** | One row per business requirement: the standard SAP asset found, its API or MCP server, and *Gap?* |

**Why it matters**

- **It is the agreed goal before anything is built.**
- **Every later phase builds on it.**
- **It decides what is reused and what is built.**
  - The fit-gap marks the needs that standard SAP content (APIs, MCP servers) already covers; only the gaps become new code.
  - *Intent fit* sums this up.
- **It ties the solution to SAP's architecture.**
  - The tool maps the intent to SAP's Reference Business Architecture through SAP Knowledge Graph, SAP LeanIX and SAP Domain Models, and with SAP Signavio to your business process.
- **It is the business user's checkpoint:** business users write the intent, then the PRD and the specification.

**Step 3: Requirements**

- The tool writes the **product requirements document** (PRD).

![Idea Board at the Requirement phase; the chat reports product-requirements-document.md saved](../sap-joule/images/t27-09-060-create-prd.png)

- The PRD is markdown. To change it, click the text in the view or edit the file in the **Code** tab.

**Step 4: Specification**

- While the solution is being built, open the **Code** tab: the `specification` folder and its sub-folders hold `specification.md` files.

![The Specification view: the spec's steps (basic setup, data layer, tools, wiring, instrumentation, testing)](../sap-joule/images/t27-13-070-spec-ready.png)

- The tool works through the tasks in the specification and ticks each one off as done.

![Code tab: specification.md for hr-assistant-agent with its task list and file tree](../sap-joule/images/t27-14-070a-spec-implemented.png)

**Step 5: Solution**

- The tool sets up the agent, creates the data and tools, and writes the tests. Follow it on the right.

![Solution phase: Test your Agent, and the chat's summary of the architecture, capabilities and test results](../sap-joule/images/t27-18-085-solution-ready.png)

- Explore the generated code in the **Code** tab if you want to.
- Open the **Try** tab and type in the box that says "Can I help with anything else?".
  - The right-hand panel summarises what the agent can do; the **Traces** panel at the bottom shows how it handled each request.

![Try Your Agent: the prompt box marked, with Traces below and the build summary on the right](../sap-joule/images/t27-20-085-solution-test.png)

**Step 6: Testing**

- Nothing to do: after the build, Joule Studio runs an automated test suite against the agent.
- Open the **Testing** tab: total tests, passed and failed, code coverage, an overall score, and results per artifact.

![Testing Overview: 58 tests, 58 passed, 0 failed, score 100%, and the hr-assistant-agent artifact at 100%](../sap-joule/images/t27-25-092-testing-overview.png)

**Step 7: Deployment (optional)**

1. Choose **Deploy** at the top right, then **Deploy** in *Deploy Solution*.

![Deploy Solution: the Development environment (a sandbox for testing), then Deploy](../sap-joule/images/t27-26-08-deploy.png)

2. Expand the deployment record and choose **Try now** to talk to the deployed agent over the **A2A** protocol.

![Deployment running; Try now marked next to hr-assistant-agent (user email blurred)](../sap-joule/images/t27-28-10-try-now.png)

3. Suggested prompts appear; try one of them.

![The deployed agent's card: description, endpoint (blurred) and four suggested prompts](../sap-joule/images/t27-29-10-try-now-prompts.png)

### 3.2 Quick Create or Ideate and Plan: the differences

- **Quick Create:** the tool runs from intent to tested agent without stopping.
- **Ideate and Plan:** it asks clarifying questions first and waits for your go-ahead at each phase.

| Phase | Quick Create path | Ideate and Plan path |
|---|---|---|
| **Start** | Tick **Quick Create**, then choose **Create** | Leave **Quick Create** unticked, then choose **Create** |
| **Intent** | The tool skips questions and calls its tools straight away: mapping to the reference architecture, discovering APIs and a fit-gap analysis. The intent document is written and the requirements phase starts by itself | The tool asks a few clarifying questions. A more complex scenario takes longer to generate |
| **Requirements** | On its own, and moves on to the specification | When the tool asks, type `Create requirements` in the chat and send it |
| **Specification** | The technical specification is generated next | When the tool asks, type `Create specification` and send it |
| **Solution** | Wait until the implementation finishes successfully | Choose **Build** at the top right, or type `Build solution for this project` when the tool asks |

![Quick Create chat: Called 4 tools (reference architecture mapping, API discovery, metadata update, fit-gap analysis)](../sap-joule/images/t27-04-040-intent-tools.png)

![Clarifying question after three tool calls: who are the primary users of this HR virtual assistant?](../sap-joule/images/t27-06-041iap-clarifying-questions.png)

![Chat after Build solution for this project: skills activated, files written, step 1 bootstrapping the agent](../sap-joule/images/t27-22-085iap-solution-creation.png)

### 3.3 Extend SAP's AP Invoice Agent

*Same phases as 3.1; only what differs is here.*

**Step 1: Getting started**

1. On the **Agent Extension** tile, choose **Create**.
2. In *Create Extension*, choose **Agent Extension**.
   - The other types are *Agent Skill* and *Custom Data Fields*.
3. **Name:** `AP Notification`
   - **Intent Statement:**

     ```text
     Create an extension to the AP Invoice Agent. Add a post-hook n8n workflow.
     For any invoice that cannot be matched: Create a SAP Task Center task.
     Send a notification to the responsible AP team member via SAP Task Center.
     ```

![Create Agent Extension dialog: name AP Notification, the intent statement, Quick create unticked, then OK](../sap-joule/images/t28-03-joule-work-02.png)

4. Choose **OK**. Your intent statement becomes the first prompt in the chat on the right.
   - The tool finds the AP Invoice Agent by itself and starts creating the extension.

**Steps 2 and 3: Intent and Requirement** run as in 3.1.

**Step 4: Solution**

1. Wait until the build finishes. The **Solution** tab shows the extension, built as a **post-hook n8n workflow**.

![Solution tab: the n8n workflow diagram, and the chat's summary of the extension with its post-hook settings](../sap-joule/images/t28-08-solution-01.png)

2. Open the n8n workflow's code if you want to (**Code** tab, under `workflows`).
   - The post-hook extension is now complete.
3. Open the **Design** tab and choose **Edit** under **Instructions and Context**.
   - Here you add your own context, rules and guidance to the agent's prompt.

![Design tab: AP Invoice Agent, Instructions and Context with Edit marked, Extensions (MCP Servers) and Hooks (1 hook)](../sap-joule/images/t28-10-solution-03.png)

4. **Add an MCP server:** on the **Design** tab, under **Extensions → MCP Servers**, choose **Add Server**.

![Design tab: MCP Servers (0 servers) with Add Server marked](../sap-joule/images/t28-12-solution-05.png)

5. The *MCP Server Catalog* lists the available servers. On **Tax Validator MCP Server**, choose **View Details**.

![MCP Server Catalog, SAP Catalog tab: Tax Validator MCP Server with View Details marked](../sap-joule/images/t28-13-solution-06.png)

6. The details list its three tools and what they do: `validate-tax`, `lookup-tax-rate` and `compare-invoices`. Choose **Add MCP Server**.

![Tax Validator MCP Server: three tools (validate-tax, lookup-tax-rate, compare-invoices), then Add MCP Server](../sap-joule/images/t28-14-solution-07.png)

7. The extension now has all three parts: the instruction, the MCP server and the post-hook.

- Which extension points exist depends on the agent; the dialog shows them for the agent you pick.

## 4. Joule for Consultants

### 4.1 What Joule for Consultants is

- **Joule for Consultants (J4C):** a conversational AI solution that accelerates SAP projects with expert guidance from SAP's exclusive, current knowledge base.
- It is built for customers' internal IT teams and the consulting partners that support them.
- **It answers; it does not act.**
- J4C first retrieves SAP documents, then generates from them, and cites them.
- **Knowledge base:** 12+ TB of expert-curated SAP knowledge

### 4.2 The console as shown in class

- **Expert Workspace:** create and manage AI experts. Each card shows a role, a custom instruction and a status (*Ready* or *Needs Attention*); **+ New Expert** adds one.

![Expert Workspace, "Create and manage AI experts": + New Expert, a search and a Tags filter, the tabs My Experts (5/25), Expert Library and Shared With Me, and expert cards such as Activate Project Management Expert, Logistics Expert and Manufacturing Expert (Ready), Clean Core Expert (Needs Attention) and Custom Expert, "Guided template to help you create your own expert from scratch"](../sap-joule/images/j4c-expert-workspace.png)

- **Libraries → Prompt Library** (the book icon): ready-made prompts, filtered by role, area and phase.

![Prompt Library, "Discover new prompts by role and area": the filters Role, Area and Phase, the tabs All, Favorites and SAP, and SAP prompt cards such as S/4HANA Legacy System Integration Strategy, CTMS Content Reference Import Limitation Solution, Business Process Automation Best Practices and Cloud Platform Integration Architecture Design, two of them marked with a red heart](../sap-joule/images/j4c-prompt-library.png)

- **Joule** (the diamond icon): the chat. Type the question in *Message Joule…*

![The Joule chat page of the console: "Let's make tomorrow easier.", the Message Joule… box, and the footer "Joule uses AI. Verify results."](../sap-joule/images/j4c-chat-start.png)

### 4.3 Using it well

- **Be specific, give context** (modules, scenario, industry), and **follow up** to drill down. J4C gives high-level insight first.
- Use J4C before raising an SAP support ticket.

### 4.4 Guardrails and limits

- **SAP's responsible-AI principles:** human-first automation that supports employees rather than replacing them.
- If it does not know, it should say so instead of inventing an answer.
- **Knowledge cut-off:** answers note the date the model's training data ends.
- **Web search is an admin setting.** When it is off, J4C answers only from its curated sources.
- **No model choice.** SAP does not publish which LLM runs underneath, and admins cannot change it.

### 4.5 Pricing

- SAP's AI comes in two tiers. **Base AI** is included in SAP cloud subscriptions at no extra cost. **Premium AI** needs AI units. J4C is premium AI.
- **Joule for Consultants:** 35 AI units per user per month.
