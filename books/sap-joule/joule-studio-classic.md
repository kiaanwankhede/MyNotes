# Joule Studio Classic: setup, skills, agents, testing and deployment

*How to build your own Joule skills and agents in the low-code Joule Studio inside SAP Build, test them safely and release them to your company's Joule.*

## 3.1 Classic and new Joule Studio

| | Joule Studio Classic | New Joule Studio |
|---|---|---|
| **Where** | Inside SAP Build Process Automation, opened from the SAP Build lobby | The *Develop* area of Joule Work |
| **How you build** | Low-code: you configure flows, prompts and settings by hand | Intent-based: describe the goal; it writes requirements, code and tests, then shows a preview |
| **Code** | None you can see or change | Generated code you can read and edit; switch between design and code |
| **AI help** | An AI assistant was added later ("vibe coding"); SAP is removing it | Built around AI from the start |

- SAP Help: generative AI features in Joule Studio are deprecated and **will no longer be available from January 2027**.
- In the course, SAP had announced no end date for the classic edition itself. Both editions exist side by side for now.
  - In the trainer's early use, the new Joule Studio (then a controlled release) ran slower than Classic.
- **Why it sits inside Process Automation:** that product already had a graph editor, destinations, environments and access control. Joule Studio reused them.
- There is no Joule Studio in the BTP trial. SAP's Architecture Center lists an enterprise account (CPEA, BTPEA or subscription) as the first prerequisite.

## 3.2 Setting it up

**What SAP Help requires (customers)**
- SAP Build with the **build-default** service plan, in any of four commercial models: subscription, BTPEA, PAYG or CPEA.
- An **active user (developer) licence** for SAP Build, to build, test and deploy.
- A Joule licence: **Joule Base** (SKU 8019544) or **Joule Premium** (SKU 8019164, includes AI units).
- **Google Chrome or Microsoft Edge.** Other browsers are not supported.
- Joule for Consultants and Joule for Developers licences are separate. They do not activate Joule Studio.
- Partners use test, demo and development (TDD) licences instead, including a TDD Joule Base licence (SKU 8020592).

**In the subaccount**
- At least two things: the **Joule** service (the runtime, chapter 2) and **SAP Build Process Automation**.
  - The class subaccount had five subscriptions: Joule (plan *foundation*) and, on plan *build-default*, SAP Build Process Automation, SAP Build Apps, SAP Build Work Zone (standard edition) and SAP Business Application Studio.
- The agent builder runs in these data centers: US30, US21, US10, JP10, EU30, EU20, EU12, EU10, AP11 and AP10.

![BTP cockpit, Instances and Subscriptions of the class's SAP Build subaccount (account names pixelated): Joule on plan foundation, and SAP Build Process Automation, SAP Build Apps, SAP Build Work Zone standard edition and SAP Business Application Studio on plan build-default, all Subscribed](images/studio-btp-subscriptions.png)

```mermaid
flowchart LR
    SA["BTP subaccount"] --> J["Joule service<br/>(runtime)"]
    SA --> BPA["SAP Build<br/>Process Automation"]
    BPA --> L["SAP Build lobby"]
    L --> CT["Control tower<br/>environments · destinations"]
    L --> P["Project:<br/>skills + agents"]
    P --> T["Test in your<br/>private environment"]
    T --> R["Release → deploy to<br/>a shared environment"]
    R --> J
```

**Opening it (as in class)**

1. In the BTP cockpit, open *Instances and Subscriptions* and launch SAP Build Process Automation. You land in the **SAP Build lobby**.
2. Choose **Create**. The options depend on what the subaccount has; Joule Studio appears as *Joule agent and skill*.

![The SAP Build lobby with the Create Project dialog: four objectives, Application, Automated Process, Joule Agent and Skill ("Use Joule Studio, classic edition to create and deploy Joule agents and skills with drag-and-drop simplicity") and Business Site; the project names behind it are pixelated](images/studio-lobby-create-project.png)

3. Name the project. Joule Studio opens in a new tab, with *Create Joule Skill* and *Create Joule Agent*.
   - The project page has three tabs: **Artifacts**, **Triggers** and **Dependencies**. **Create** adds a skill or an agent; **Test** and **Release** sit top right, and the **Design Console** at the bottom lists errors.

![A new project, test ai project, in Joule Studio classic edition: Artifacts (0), Triggers (0) and Dependencies (0), the Create and Generate buttons, Test and Release top right, and the Design Console at the bottom](images/studio-new-project.png)

## 3.2a Who builds, who uses, and two switches

**Role collections (SAP Help, classic edition)**

| Subaccount | Role collection | Lets the user |
|---|---|---|
| Where **Joule** is subscribed | `extensibility_developer` | Build, compile and deploy custom skills and agents; deploying a project requires it |
| Where **Joule** is subscribed | `end_user` | Use Joule, including the skills and agents you deploy |
| Where **SAP Build Process Automation** is subscribed | `ProcessAutomationAdmin` | Manage settings, permissions and authorizations |
| Same | `ProcessAutomationDeveloper` | Create, edit and publish processes and automations |
| Same | `ProcessAutomationParticipant` | Run processes, automations and actions (no debugging, no environments) |

> [!NOTE]
> **Course guide vs SAP Help**
> - The course's *Joule Studio How-To Guide* names the builder collection `joule_extensibility`.
> - SAP Help's *Authorizations* page names it `extensibility_developer`. This book follows SAP Help.

**Two switches in the control tower (SAP Help)**
- **AI Agent Builder Activation** tile: switch it on before you deploy a project that contains a Joule agent.
- **Generative AI** tile: switch it on to get vibe coding (building an agent by describing it to the Joule assistant).
  - It turns on generative AI for the tenant and accepts the related terms.
  - These features are deprecated from January 2027 (3.1).

**The new Joule Studio works differently** ([chapter 4](joule-studio-intent-based.md)):
- No BTP role collections. Access comes from two groups in SAP Cloud Identity Services, `JouleStudioDeveloper` and `JouleStudioAdministrator`.
- Assign them separately in the non-productive and the productive tenant.
- Developers see only their own solutions; administrators see and deploy everything.

## 3.3 The control tower

The lobby's **control tower** holds the admin settings Joule Studio uses.

![The Control Tower in the SAP Build lobby: Tenant Configuration (Tenant Details, Auto Import and Deploy, Governance Rules, Governance Requests, Environments, Generative AI, AI Agent Builder Activation), Backend Configuration (Destinations, Mail Server, SAP Cloud ALM, External Authentication), Agent Configuration (Agents, Agent Groups, Agent Attributes, Mass Registrations, Agent Update, External IP Safelist) and Joule (Document Grounding, Orchestration, Joule Assistants)](images/studio-control-tower.png)

- Most tiles belong to SAP Build Process Automation. For Joule Studio the class used **Environments**, **Destinations** and **Joule Assistants**; **Generative AI** and **AI Agent Builder Activation** are the two switches in 3.2a.

**Environments: where projects run**

| Environment | Who sees it | Use it for |
|---|---|---|
| **Private** (the Architecture Center calls it standalone) | Created for each user; only that user unless they add others | Your sandbox: develop and test without affecting anyone |
| **Shared** | Created by a `ProcessAutomationAdmin`; shared with `ProcessAutomationDeveloper` users | Line-of-business test or production; each can have its own destinations and permissions |
| **Public** | Every user of the tenant | Older model. SAP Help still lists it; the course tenant warned that it is being deprecated |

- An environment can be shared with at most **10 user groups** (execute or admin rights) or **5 users**, not a mix.
- If you change permissions in a shared environment, undeploy and redeploy its projects.

![Control Tower → Environments (67): one Private environment per learner, each with 1 member; the Author column (learners' email addresses) is pixelated](images/studio-environments.png)

**Standalone or shared: the environment's Joule setting (as in class)**

- Open an environment and its **Joule** tab. *Joule Digital Assistant* shows **Standalone**, the default.
- **Standalone:** the custom skills and agents deployed there run only in a sandbox Joule, at the Joule URL plus `/standalone/<environment>`.
  - Select the project and choose **Launch** to open it. Your normal Joule does not see them.
- **Shared:** the gear icon opens *Joule Settings*. Switch on **Share Environment Capabilities** and apply.
  - The dialog says this deploys the environment's capabilities to the shared Joule, for users with *Execute* or *Administrator* rights on the environment.
  - They then work in every Joule surface. SAP Build Work Zone, S/4HANA and the rest share one Joule core.
- Only an administrator can switch it. Joining the shared Joule can take up to 30 minutes, because SAP's own skills and agents live there too.

![An environment's Joule tab (environment name, author's email and project names pixelated): Joule Digital Assistant marked Standalone, with View Access and Launch; four deployed capabilities with their versions; and the Joule Settings dialog with the Share Environment Capabilities switch, off](images/studio-env-joule-settings.png)

**Two kinds of access**

| Button | Where | Decides who may |
|---|---|---|
| **View Access** | The environment's Joule tab | Open the standalone Joule and use its skills and agents |
| **Share** | The environment's header | Work in the environment: *General access* (everyone, or only listed members and groups), and per member authorizations such as *Monitor*, *View Logs*, *Execute* and *Administrate* |

![Share Environment with Members and Groups: Type Users, Share with (an email address), Authorization; General access "Everyone with access" with Monitor; five members, each with an authorization such as View Logs, Monitor, Execute or Administrate (their emails pixelated)](images/studio-env-share.png)

- **In real projects (course):** developers test in their private environments. An admin creates the shared environment and decides who may deploy to it, because everything there is visible to everyone.

**Destinations: how skills reach systems**
- You create destinations in the **BTP subaccount** (SAP BTP chapter 8). In the control tower you only **add** them, so Joule Studio can use them.
- A skill never names a real destination. It uses a **destination variable**, and you pick the real destination when you test or deploy.
  - **One variable per logical system (trainer):** the variable is a pointer such as "my S/4HANA", reused by every skill in the project. Which real system it means, development, quality or production, is decided at test and deploy time.
- So the same project can point at a test system in one environment and production in another.

![Control Tower → Destinations (18): names such as northwind, S4HANA-Sales-Order-MCP and onpremdestination, each with type HTTP, its authentication type and the environments it is added to (All Environments or 3 Environments), plus the Add and Open in BTP Cockpit buttons](images/studio-destinations.png)

**Three steps before a skill can reach a system**

```mermaid
flowchart LR
    D["1 Destination<br/>in the BTP subaccount<br/>(base URL, authentication)"] --> C["2 Add it in the<br/>control tower<br/>(all or chosen environments)"]
    C --> A["3 Action project<br/>(endpoints, release, publish)"]
    A --> S["Skill: Call action<br/>+ destination variable"]
```

1. **Destination in the subaccount:** where the system is and how to log on. For use in action projects, SAP's tutorial adds three properties:

| Property | Value |
|---|---|
| `sap.processautomation.enabled` | `true` |
| `sap.applicationdevelopment.actions.enabled` | `true` |
| `sap.build.usage` | `odata_gen` |

2. **Add it in the control tower** (admins only), for all environments or for chosen ones.
3. **Create an action project** for the endpoints you need (3.4a).

- Steps 1 and 2 are usually the admin team's job; the AI developer starts at step 3.
- A system on premise also needs SAP Cloud Connector between BTP and the system (SAP BTP chapter 8).
- A destination imported from a ready-made project does not need the three properties, because no actions are generated from it (tutorial 10).

**Deployed capabilities**
- Under *Joule → Joule Assistants*, the **Joule Shared Capabilities** tab lists deployed custom skills and agents.
  - It shows each one's type, environment, version and last update, and lets an admin stop it.
- The course tenant showed a quota of **100 deployed capabilities**, across all environments. SAP Help does not state this number, so check your own tenant.
  - On screen it read *Joule assistants quota usage: 4/100*. A second tab, **Standalone Assistants**, sits next to *Joule Shared Capabilities*.

![Control Tower → Joule Assistants: "Joule assistants quota usage: 4/100", the tabs Joule Shared Capabilities and Standalone Assistants, and Custom Capabilities with environment, version, deployment status (Warning or Deployed), last update and Redeploy](images/studio-capabilities-quota.png)

**Other settings**
- **Generative AI:** the consent switch for the AI-assisted builder. It is being removed (3.1).
- **Document grounding and orchestration** are set up in SAP AI Core's generative AI hub, then used here. Masking and filtering are covered in SAP AI chapter 2.

## 3.4 Building a skill

**Name and description**
- Joule uses the **description** to decide when to run the skill. Write it in English, even for users in other languages; Joule translates in the background.
- Be precise and include the key words. SAP's example: *Get today's local weather forecast.*
- **Keep names unique and readable** (the course). Two skills both called *get orders* collide; *get orders from Northwind data* does not.
  - Avoid technical names such as `Z_...`, and don't paste the name into the description. Name and description are the only prompt Joule gets, so use both.
  - Both fields have a character limit, so in real projects you fight for every word (trainer). Input names and descriptions work the same way: they are what *resolving input slots* matches against, so describe the value and give an example.
  - In a shared tenant, prefix the project and action-project names with your own. Skill, agent and input names are prompts, so keep them clean, with spaces and no prefix (trainer).
- **Create → Joule Skill** asks for a name, an identifier and a description. The class skill: *Greeting User*, `greetingUser`, "Greet the user by their given name".

![The Create Joule Skill dialog: Name Greeting User, Identifier greetingUser, Description "Greet the user by their…", with Create and Cancel](images/studio-create-skill.png)

**The editor:** a flow from a **trigger** to an **end** node, with steps in between, like a Process Automation process.

| Setting | Default | What it does |
|---|---|---|
| **Allow skill to be started directly by a user** | On | Off: only another skill or an agent can start it |
| **Allow Joule to generate a response** | On | Off: you must add a *Send Message* step yourself |
| **Inputs** | — | Name, description, *Required* (Joule asks the user if missing). User-started skills accept only string inputs |
| **Outputs** | — | Mandatory when another skill calls this one; also needed when Joule generates the response |

![The skill editor: Trigger "When a scenario is called", then End; on the right, the General tab with the identifier, the description and the two switches Allow Joule to generate a response and Allow skill to be started directly by a user, both on](images/studio-skill-settings.png)

**Steps you will use first**
- **Add a step** with the **+** between two nodes. The picker in class offered Run Process, Call Action, Run Automation, Send Response, Launch Joule Skill, Check Condition and Set Variables.

![Choose what happens next: Run Process, Call Action, Run Automation, Send Response, Launch Joule Skill, Check Condition and Set Variables](images/studio-step-picker.png)

- **Send message:** a card with a title, text and variables, for example *Hello, {first name}. How are you?*
  - **How:** open the message editor and choose a message type (class: *Illustrated Message*), a title and the text. Insert variables from **Data Mapping**: under *info → general* are the user's first name, last name, email, locale and user ID, written like `${info.general.firstName}`.

![Edit User Interaction: Message Type Illustrated Message, Title Greeting User, Text "Hello, ${info.general.firstName}. How are you?", the Data Mapping list (context, info, general: First Name, Last Name, Email, Locale, User Id) and a preview card](images/studio-send-message.png)

- **Call action:** calls an API from an **action project**, which wraps an OData or REST API. The course used the public Northwind OData service.
  - The action asks for a destination variable. Set the skill's output type to the API's response schema, and map the results into it.
  - The action has success and failure branches. Inside an agent you rarely need them, because the agent reads errors and reacts.
- The **design console** lists errors before you can test, for example "generate response is on, so define a skill output".
- **No model setting on a skill (trainer).** Which model reads the request and picks the skill is SAP's choice and not shown. Model settings exist only on agents (3.5).

**Inputs, outputs and data types**
- **Skill inputs are always text**, because they come from a chat. If an action field needs a number, use *Apply formula* and convert, for example with the string-to-number function.
  - The input type cannot be changed; output types can, and an output's type must match the action's schema or nothing binds (trainer).
- Mark an input **Required** and Joule asks the user for it when it is missing. In the course, "Get customer details" without an ID made Joule ask for the customer ID first.
- Joule fills inputs from the conversation in a step the timeline calls **resolving input slots**. The input's name and description are what it matches against, so write them like a prompt, with an example.
- **Optional inputs** can drive OData query options. For example, a "number of orders to return" input mapped to `$top` turns "show me the top five orders" into `$top=5`.
- **Outputs:** set the output's type to the action's success schema (the one ending in `200`), then bind the action's result to it in the End step.
  - If *result* cannot be selected, the two types do not match. Usually the wrong action's schema was picked.

![Configure Skill Outputs: Name, Identifier, Description, Type, Required and List; the Type list offers String, DateTime and the action project's schemas such as get_Categories_200_output_schema and get_Categories_4xx_error_schema (the project's name is pixelated)](images/studio-skill-outputs.png)

- Add each call to the **success path** (the 2XX branch) of the previous call. The error branch (4XX) carries only the error payload.
  - The trainer keeps one API call per skill and lets the agent chain them. Nested calls were where learners went wrong in class: a step on the 4XX branch, the two calls in the wrong order, the two destinations swapped in the test dialog.

**A worked example: three skills on SuccessFactors users (as in class)**

The action project from 3.4a, wrapped in three skills:

1. **Get top 5 users:** *Call Action* → *Browse All Actions* → the User Management project → *Get entities from User*.
   - Create a destination variable for it.
   - For `$top`, choose **Apply a formula** and enter `5`. The editor shows the expected type, here *number*.
   - Add an output whose type is the action's 200 schema for GET `/User`, and bind the result to it.

![Edit Formula: $top: the Joule Skill Data panel, an empty formula box with "Expected type: number", the Functions list (String, Number, Boolean) and the How to build formulas help; the project name is pixelated](images/studio-top-formula.png)

2. **Create a user:** *Call Action* → *Add new entity to User* (the POST).
   - Create one skill input per body field you want to fill: user ID, username, status, first and last name, locale, time zone, email, country and gender.
   - On the step's **Inputs** tab, map each skill input to its action field by hand. Matching names don't map themselves.
   - End with a success message; its type is the action's 201 schema.

![Create a user: the Skill Content list with the skill inputs (country, defaultLocale, email, firstname, gender, lastname, status, timezone, userId) beside the Inputs tab of the Add new entity to User step, where userId is mapped and title and totalTeamSize are empty; an AI assistant's sample POST body is open on the right](images/studio-map-inputs.png)

3. **Get user by user ID:** *Get entity from User by key*, with one required input, the user ID, and the GET-by-key 200 schema as the output.

- Big APIs make big skills: every field is an input and a mapping. The course's answer is MCP (3.6).

**Limits for action tasks (SAP Help, Quotas)**

| Limit | Value |
|---|---|
| Connection timeout | 1 minute |
| Socket timeout (between two data packets) | 3 minutes |
| Total execution time | 4 minutes |
| Request body size | 512 KB |
| Response content size | 100 KB |

- A large unfiltered result can hit these limits. Filter at the API, for example with `$top` and `$filter` on OData.

> [!IMPORTANT]
> **🏭 In production (SAP Architecture Center)**
> - Add a **confirmation step** before any create, update or delete, so the user sees and approves the change.
> - Use **asynchronous calls** for long-running backend work, to avoid timeouts.
> - Turn API errors into clear messages; never show raw technical errors to users.
> - Use **scenario dependencies** for simple skill chaining, and a custom agent when the task needs reasoning or state.

## 3.4a Action projects: the API layer

An **action** is SAP Build's name for one API call; an **action project** groups the actions for one destination. The name comes from SAP's process automation tools.

- **Create:** Lobby → Connectors → Actions → *Create* → choose the API source:
  - an **OData destination**, to generate actions from the service
  - SAP Business Accelerator Hub, for SAP's standard APIs (for example SuccessFactors or S/4HANA)
  - others, such as CAP, ABAP, BAPI, Integration Suite, an uploaded specification, or from scratch
- **Pick the operations.** From an OData destination the generator proposes every get, create, update and delete for every entity.
  - It does not check what the service supports, so keep only what works.
  - Read-only services, such as the course's Northwind and SAP's mock S/4HANA, support only GET.
- **Adjust** inputs and outputs: remove fields you do not need, and change types where needed, for example a badge ID to number.
- **Test** each action against a real destination on the *Test* tab.
- **Release, then publish.** The status moves from *editable* to *released* to *published*. Only published actions appear in Joule Studio's *Browse All Actions*.
- One action project uses **one destination**. It can hold many actions for that system: business partners, invoices and sales orders can share one S/4HANA project.
- Prefix action projects with your name when many people share a tenant, so you find your own in the filter.

**An SAP standard API: SuccessFactors User Management (as in class)**

Find the API and a working request body on SAP Business Accelerator Hub first, then build the actions.

1. Open **api.sap.com** → SAP SuccessFactors → **User Management**. Its *User* entity has four operations: GET `/User` (all), POST `/User` (create), GET `/User('{userId}')` (one) and PUT `/User('{userId}')` (update).

![SAP Business Accelerator Hub, SAP SuccessFactors Foundation Platform APIs › User Management: the API Reference tab with GET /User, POST /User, GET /User('{userId}') and PUT /User('{userId}'), plus User Permissions and Service Operations; the avatar is pixelated](images/sf-api-hub-user-management.png)

2. **Try Out** with the environment **Sandbox** and run GET `/User`. A *200* with sample users shows the API works and what a user looks like.

![Try Out on GET /User with Select Environment Sandbox: Request Path /User?%24top=20, Response Code 200, and a response body of SFOData.User records from SAP's sandbox](images/sf-api-hub-try-out.png)

3. POST needs a body; an empty one fails. Paste the GET response into an AI assistant, ask for a sample POST body, and run it.
   - **201** means created. Any 2xx is success; 4xx is an error.
   - The hub also has a Joule button (bottom right), which knows the API you are on.

![Asking an AI assistant for a sample POST body for the SuccessFactors OData V2 User entity: JSON with userId, username, status, firstName, lastName, defaultLocale, timeZone, email (test.user@example.com), country and gender](images/sf-post-body-draft.png)

4. In the SAP Build lobby: **Connectors → Actions → Create** → *SAP Business Accelerator Hub* → SuccessFactors → **User Management**. Select only the four *User* operations, not *User Permissions* or *Service Operations*.
5. **Test** each action on the *Test* tab with your destination (class: `SF_Demo`).

![The action project (its owner's name pixelated) with four actions, Add new entity to User selected, on the Test tab: Connectivity by Destination, Destination SF_Demo, and Test Input Values listing the User fields](images/actions-test-destination.png)

6. If a test fails with *Failed to validate response against the output schema defined in the action metadata*, trim the **Output** schema to the fields you need (class: city, email, empId, title, gender, status).
   - A field whose real type differs fails too: *salary* came back as text, not a number. Remove it, or change its type to string.

![The Output tab of Get entities from User: Body → d → results with city, email, empId, title, gender, salary and status; salary is ticked and the pointer is on Remove; the Test Preview shows 200: OK](images/actions-trim-output.png)

7. Test the POST: choose **Convert to JSON**, paste the body and run. It returns *201: CREATED*. A GET by key with the new user ID then returns the user.

![Test Preview of Add new entity to User: 201: CREATED and the new user echoed back (email test.user@example.com, gender M, status t, userId 999999, country United States, lastName User, timeZone America/New_York, username testuser999, firstName Test, defaultLocale en_US)](images/actions-post-201.png)

8. **Release**, then **Publish** the action project, so Joule Studio can find it.

- GET reads, POST creates, PUT updates. Many SAP APIs leave out DELETE for critical data.
- In a real project you agree the API and its body with the SuccessFactors or S/4HANA team. The AI assistant only speeds up the first try.

**What an action call sends, in miniature**

```python
# What an action call really sends: destination base URL + action endpoint + OData query options
from urllib.parse import urlencode, quote

destination = "https://services.odata.org/V4/Northwind/Northwind.svc"  # set in the BTP destination
actions = {
    "Get entities from customers": "/Customers",
    "Get entity from customers by key": "/Customers('{CustomerID}')",
}

def call_url(action, params=None, query=None):
    path = actions[action].format(**(params or {}))
    url = destination + quote(path, safe="/()'")
    return url + ("?" + urlencode(query, safe="$',", quote_via=quote) if query else "")

print(call_url("Get entities from customers", query={"$top": 5}))
print(call_url("Get entities from customers", query={"$filter": "Country eq 'Germany'", "$select": "CompanyName,City"}))
print(call_url("Get entity from customers by key", params={"CustomerID": "ANTON"}))
```

Output:

```text
https://services.odata.org/V4/Northwind/Northwind.svc/Customers?$top=5
https://services.odata.org/V4/Northwind/Northwind.svc/Customers?$filter=Country%20eq%20'Germany'&$select=CompanyName,City
https://services.odata.org/V4/Northwind/Northwind.svc/Customers('ANTON')
```

✅ *Verified: run with Python 3.12 (details at the end).*

- The destination supplies the first half, the action the second, and the query options narrow the result. That is why the same action works against any system you plug in as the destination.
- OData query options: `$top` (how many), `$skip` (start later), `$filter` (condition), `$select` (fields), `$orderby` (sort), `$count` (total only).

## 3.5 Building an agent

An agent is not a flow. It is a set of prompts, models and tools.

**Steps (as in class)**

1. **Create → Joule Agent:** name, identifier and description. The hint asks you to describe what the agent can do, its goals and its tasks, with key words.

![The Create Joule Agent dialog: Name, Identifier, a hint to describe the agent's capabilities, objectives and tasks with relevant key words, and Description; behind it, the project's two skills](images/studio-create-agent.png)

2. Fill the five tabs: **Expertise and Instructions**, **Model Settings**, **MCP Servers**, **Tools** and **Agent Output**. The table below says what goes in each.

![The agent greet user and get order details agent, tab Expertise and Instructions: Expertise "You are an agent helpful for getting order details from northwind and you greet users"; the instructions being typed, "When asked to greet users, you can use this skill …"](images/studio-agent-instructions.png)

3. **Save**, then **Test** (3.7).

- **The AI-assisted builder failed in class.** Asked to create the agent from a description, Joule failed twice and invented MCP servers that didn't exist, so the trainer built it by hand. SAP is removing that feature anyway (3.1).

| Field | What to put there |
|---|---|
| **Name, description** | What the agent does, with key words. Joule uses this to pick the agent, so avoid technical IDs |
| **Expertise** | One or two sentences of role: *You are an agent that gets order details from Northwind and greets users* |
| **Instructions** | What it must always do, with examples. Name tools in double quotes: *When asked for orders, use "Get Order Details"*. SAP: leave empty for a purely conversational agent |
| **Additional context** | Tone, company policies, abbreviations. Each block starts with `##`, for example `## Recommended tools` |
| **Model settings** | Provider, a **Base model** that writes the response, an **Advanced model** that plans and picks tools, and an optional **backup LLM** |
| **Agent execution steps** | Maximum number of thinking steps; pre-processing (decomposition, planning) and post-processing (refinement) switches |
| **Tools and MCP servers** | Joule skills, document grounding, a calculator, other agents; MCP servers |
| **Output** | Text, Markdown, JSON or a Data Type; and whether Joule may rephrase it (Text and Markdown only) |

**Choosing the models**
- The course tenant offered OpenAI, Anthropic and Google models. They come from SAP's central service; you deploy nothing in your own AI Core.
- **Advanced model:** the bigger, smarter one, because planning and tool choice decide whether the task succeeds.
- **Base model:** a smaller, cheaper one is usually enough to word the reply.
- Name endings show reasoning effort: `-minimal` (almost none), `-low` (basic), `-auto` (the model decides).
- When a model is due for retirement, the project shows a warning. Change the model yourself rather than rely on an automatic fallback.
- **In the class tenant** the two fields were labelled **Response model** ("generating the final user-facing response") and **Planning model** ("planning and tool selection"); SAP's documentation calls them the base and the advanced model. The class chose Google, with a Flash model to respond and a Pro model to plan.

![Model Settings: LLM Provider Google, Response model Gemini 2.5 Flash (the model used for generating the final user-facing response) and Planning model Gemini 2.5 Pro (the model used for planning and tool selection)](images/studio-agent-models.png)

- **Backup LLM provider:** a switch that fails over to another provider automatically when the main one is slow or unavailable. With Google as the main provider, the class could pick OpenAI or Anthropic as the backup.

![Enable Backup LLM Provider switched on, with SAP's text that the backup is triggered automatically if the primary provider is slow or unavailable; the LLM Provider list offers OpenAI and Anthropic](images/studio-agent-backup-llm.png)

**Choosing the step limit**
- Each plan, tool call and check is a step. When the limit is hit, the agent stops without an answer.
- The course tenant's default was **25**. Too low (5 or 10) fails requests with two or three tasks in them.
- Too high lets a failing agent retry many times, and every step costs AI units. The course suggests 25 to 50 for most agents.
- SAP Help's tip: a clearer prompt beats a higher step limit.
- **Estimate it from the workflow (trainer):** count the calls in the core path and add planning and checks. The class agent fetched the orders once and then five customers, so six calls plus planning, well under 25. An agent never needs fewer steps than its workflow has calls, and the timeline is not a one-to-one count of them.
- **Not temperature (trainer's answer to a class question):** temperature sets how creative the wording is, and SAP keeps it low for business use; the step limit sets how many plan-act-check loops the agent may run. Tune it from user feedback: if one agent keeps failing for people, look at how they ask and raise the limit.
- On screen: total steps per run = thinking steps + setup steps + review steps, and the thinking-step slider runs from **5 to 100**. Leave **Pre-processing steps** on unless you write good tasks and plans yourself.

![Agent Execution Steps: "More steps allow for deeper problem-solving but increase cost and processing time (Total Steps per Execution = Thinking Steps + Setup Steps + Review Steps)", the Maximum Number of Thinking Steps slider with a minimum of 5 and a maximum of 100, and the Pre-processing steps checkbox](images/studio-agent-steps.png)

**Output**
- **For people:** Text, with *Allow Joule to interpret* on, so the reply reads naturally.
- **For another agent:** JSON, Markdown or a Data Type, with interpretation off, so the structure survives.
- SAP Help: build **small agents for specific tasks**; they perform better than one large agent.

![Agent Output: Output Format Text, and the switch Allow Joule to interpret the output of the agent, off ("If this option is disabled, Joule will show the output exactly as provided by the agent")](images/studio-agent-output.png)

**Writing instructions that work**
- Write instructions like a program in plain English: what to do first, what next, and what the answer should look like.
- Start each case with **"When the user asks…"**, so several cases read like a case statement:

```text
When the user asks for order information:
1. Use "Get Orders" to get the orders.
2. For each order, use "Get Customer by Key" with its customer ID.
3. Answer with a table: order ID, company name, city. Do not show the customer ID.
```

- Name tools in double quotes exactly as they appear in the Tools list.
- **Spell out the core path; leave the rest to the loop (trainer).** Say which skill runs first, which field from its result feeds the next skill, and which columns the answer shows. Letting the agent discover that chain works, but costs more tokens and varies from run to run. You cannot script every question users will ask, so design the core workflow and let the agent handle the rest agentically.
- If writing is hard, describe the task to an AI assistant and ask it for a concise prompt (*meta-prompting*), then review it. Dictate the scenario aloud if you can; people give more detail speaking than typing (trainer).
- Try two or three real requests with each model provider before choosing one; results differ.
  - The trainer's order of preference, from the class demos: Anthropic (forgiving of a loose design), then OpenAI, then Google.

**Tools you can attach (SAP Help, *Add a Tool*)**
- **Calculator**, **Documents** (document grounding; needs a resource group from SAP AI Core), **Joule skill**, and **Joule agent** (a subagent).
  - **Documents** asks for a description and a **Document Analysis**. The dialog says document analyses are maintained in the control tower.
  - The grounding behind it is built in SAP AI Core ([SAP AI chapter 7](../sap-ai/tutorial-rag-grounding-genai-hub.md)). Per the course, that is the only link between your AI Core and Joule Studio; the agent's models come from SAP, not from your AI Core.

![Add Tool → Documents on the agent sf agent: Description (required) and Document Analysis (required, Select an option), with "Document analyses are maintained in the control tower. Learn More"; the Add Tool menu offers Calculator, Documents, Joule Skill and Joule Agent](images/studio-documents-tool.png)

- Only skills and agents in the **same project** can be attached; every project deploys as one unit. Classic has no extension of SAP's own agents (chapter 4 has).
- **Require user confirmation before running:** a setting on an attached skill.
  - The agent shows what it is about to do and waits for *Yes, proceed* or *No, cancel*.
  - Use it on every skill that creates, changes or deletes data. A *Prompt for Generated Response* sets what the confirmation shows.
- A skill's own **Send Message** cards do not run when the skill is an agent's tool. The agent reads only the skill's outputs.
- An agent can call a subagent, but not the other way round: SAP does not allow cycles.

![The Tools tab: two skills attached, get order details ("get order details from the northwind odata") and Greeting User ("Greet the user by their given name"), with Add Tool; below it, Agent Output with Format Markdown](images/studio-agent-tools.png)

**Document grounding for the Documents tool (as in class, Lecture 16)**

The Documents tool searches your documents through SAP AI Core's grounding pipeline ([SAP AI chapter 7.5](../sap-ai/tutorial-rag-grounding-genai-hub.md)). Set up three things, then attach it.

1. **A destination to SAP AI Core**, in the Joule Studio subaccount (*Connectivity → Destinations*): HTTP, *OAuth2ClientCredentials*, with the AI Core key's AI API URL, client ID and secret, and `<url>/oauth/token` as the token URL.
   - Why a destination: Joule Studio runs AI Core's data repository pipeline under the hood, and AI Core may sit in another subaccount (trainer).
   - Additional property: `sap-joule-studio-document-grounding-ai-core` = `true`.

![BTP cockpit, Destinations in the Joule Studio subaccount (its name pixelated): the destination ai-core with its URL, Client Secret (hidden), the Token Service URL (pixelated) and Token Service URL Type Dedicated; under Additional Properties, the key sap-joule-studio-document-grounding-ai-core with the value true](images/studio-grounding-destination-aicore.png)

2. **A destination to the object store:** URL `https://s3.<region>.amazonaws.com`, *OAuth2ClientCredentials* with the **read** key's access key ID and secret as client ID and secret, and the same S3 URL as the token URL.
   - Additional properties: `region`, `bucket`, `username`, `type` = `S3`, and `sap-joule-studio-document-grounding-object-store` = `true`.
   - Without its grounding property, a destination isn't offered in the next step (trainer).

![The destination objectstore in the same subaccount: Additional Properties region us-east-1, bucket and username (values pixelated), type S3, and sap-joule-studio-document-grounding-object-store set to true](images/studio-grounding-destination-objectstore.png)

3. **Control Tower → Document Grounding → Add** (the list is called *Document Analyses*): a name, a description and the type.
   - **Simple** creates the resource group and the pipeline in SAP AI Core. Steps: General Information, AI Core Destination, Object Store Destination.
   - **Advanced** uses a resource group and pipeline that already exist. Steps: General Information, AI Core Destination, Resource Group, Pipeline.

![Control Tower → Document Grounding, Add Document Analysis: the steps General Information, AI Core Destination and Object Store Destination; Name tutorial, Description "test documents from s3", and Type Simple ("automatically creates resource groups and pipelines in the AI Core instance") or Advanced ("allows you to select from pre-configured resource groups and pipelines")](images/studio-document-analysis-add.png)

4. **Wait for *Completed*.** *Status details* list the checks: the AI Core connection, the resource group's grounding, the pipelines found and each pipeline's status.
   - SAP's tutorial: the status may show *Error* for a while first.
5. **Agent → Tools → Add Tool → Documents:** a description and the document analysis. Grounding is set per agent; attach the tool to each agent that needs it (trainer).
6. **Instructions** from class, ending with a guardrail:

```text
You are a question answering agent. You can use the attached tool to perform document grounding and
give answers to users only based on the grounded context. Do not invent facts when you don't have a
grounded context. Tell that to the user.
```

- **Always add a negative instruction**, like the last two sentences: agents tend to "overthink" (trainer).

**What happened in class**

- **Advanced listed no resource groups.** The AI Core destination still held the secret of a deleted service key. With the new secret, the resource group and the pipeline appeared.
- **Then every document analysis showed Error:** the pipeline status check failed, which the trainer put down to an SAP-side outage (HTTP 500).
  - With no document analysis to pick, the Documents tool couldn't be added, so the grounded agent wasn't finished.
  - HTTP 500 means the server failed, not your setup (trainer). In a customer landscape you raise an SAP ticket; in a demo tenant you wait.

![Document Analyses (3): insurance (Advanced), tutorial (Simple) and test (Advanced), each for All Environments with status Error; Status details: Check AI Core connection: successful, Resource group grounding is provisioned, 1 Pipeline(s) found for resource group grounding, and the pipeline's status ERROR (pipeline IDs pixelated)](images/studio-document-analysis-status.png)

![Add Tool on the insurance policy agent: Description "document source for policy", Document Analysis "Select an option" with the error "Document analysis is required", and the note that document analyses are maintained in the control tower](images/studio-documents-tool-empty.png)

## 3.6 Skill or agent? Loops, tools and MCP

- **A skill** runs its flow once, from trigger to end. If the API call fails, it fails.
- **An agent** runs a loop: plan, act, look at the result, and plan again until the goal is met or the step limit is reached.

```mermaid
stateDiagram-v2
    [*] --> Plan
    Plan --> Act: call a tool
    Act --> Observe
    Observe --> Done: goal met
    Observe --> Plan: not yet, try another way
    Observe --> Stopped: step limit reached
    Done --> [*]
    Stopped --> [*]
```

- In the course demo, a skill asked Northwind for all orders and timed out. Inside an agent, the model saw the failure and retried with a smaller query.
  - In the timeline the API call itself returned data after 11 seconds, yet the chat showed *Request Timed Out* twice.

![Testing the skill on its own: two "Request Timed Out" cards for "get order details from northwind"; the timeline shows scenario selection, resolving input slots, Get Order Details and the API call, whose details list the returned fields (ShipCity, CustomerID, OrderID and so on)](images/studio-test-timeout.png)

- That recovery depended on the model: with a weaker model it kept failing, and a stronger one solved it.
  - The trainer's reading: the BTP destination returns the whole OData result with no paging, so the card choked. Put the limit in the skill (`$top`) or in the agent's instructions rather than rely on the model to add one.

**A skill and an agent call the same API, in miniature**

```python
# Skill vs agent: a skill runs once; an agent plans, observes the result and tries again
ORDERS = [{"id": 10248 + i, "customer": f"C{i % 7}"} for i in range(830)]

def get_order_details(top=None):
    """The skill: one API call. Without a limit the answer is too big for the card."""
    rows = ORDERS if top is None else ORDERS[:top]
    if len(rows) > 100:
        return {"error": "timeout: response too large"}
    return {"rows": rows}

def run_skill():
    return get_order_details()            # point A to point B, no second chance

def run_agent(max_steps=25):
    top = None
    for step in range(1, max_steps + 1):
        result = get_order_details(top)   # act
        if "rows" in result:              # observe: goal reached?
            return f"step {step}: {len(result['rows'])} orders, first {result['rows'][0]['id']}"
        top = 20                          # plan again: ask for less data
    return "stopped: maximum number of thinking steps reached"

print("skill:", run_skill())
print("agent:", run_agent())
print("agent, 1 step:", run_agent(max_steps=1))
```

Output:

```text
skill: {'error': 'timeout: response too large'}
agent: step 2: 20 orders, first 10248
agent, 1 step: stopped: maximum number of thinking steps reached
```

✅ *Verified: run with Python 3.12 (details at the end).*

**Orchestration lives in the instructions**
- Classic is no-code, so the instructions are your program. Write the order in plain words: *Always call "Greet User" before "Get Order Details"*.
- **Agent to agent:** attach the other agent as a tool, and say in the instructions what it returns and what to do with it.
- A well-named skill is often found even without instructions, especially by a strong model. Instructions make it predictable.

**Many skills or one MCP server?**
- Five related actions (get one order, get all, create, update, delete) can be five skills attached to one agent.
- Or one **MCP server** exposing the same five as tools, attached once. SAP Help covers *Add MCP Servers to Your Joule Agent*.
- Both work. The course recommends MCP as the better practice for related API sets; skills came first in Joule Studio, MCP support later.
- The difference shows on big APIs. Creating a SuccessFactors user as a skill took one input and one hand mapping per field (3.4). An MCP server hands the agent the tool's schema, and the agent fills the fields itself.
- **A tool, in SAP terms (course deck):** to an agent, an MCP tool is what a BAPI or an OData service is to a program: a name, a plain-English description and typed inputs and outputs. The agent reads the description to decide when to call it. The basics of MCP and a first server are in the [MCP book](../mcp/01-why-mcp-exists.md).
- **Hosting an MCP server (Lecture 17, trainer):** the classic route, your own server as a Cloud Foundry app behind a destination, is now obsolete.
  - That was the course's original three-phase plan (its MCP deck): understand MCP, deploy your server to a BTP subaccount, then register its URL as a destination flagged for Joule Studio and add it as an agent tool. Phases 2 and 3 were never taught; the route below replaced them.
  - The new route is an **MCP Server** artifact in SAP Integration Suite that wraps an existing API ([SAP AI 7.7](../sap-ai/tutorial-rag-grounding-genai-hub.md)); step by step, as in class, in [chapter 4, 4.13a](joule-studio-intent-based.md).
- **Why not just Integration Suite? (trainer, to a class question):** Integration Suite supplies and governs the APIs; Joule Studio adds the reasoning about which to call and when. Classic made you re-wrap each API as an action; the new Studio consumes the API artifact directly.

## 3.7 Testing

- **Test** asks for an environment (normally your private one) and a real destination for each destination variable.

![Test of test ai project: Environment "Private (…)" with the owner's email pixelated, and Continue](images/studio-test-environment.png)

- It deploys a test package to that environment only. Your company's main Joule does not see it.
  - **The whole project deploys on every test (trainer):** an unfinished agent with console errors blocks testing a skill in the same project, so finish or delete it first. After *Stop Testing*, wait until it has really stopped before you start again; clicking too fast confused the tenant in class.
- A **Test** tab opens with a Joule chat on the left and the **timeline** on the right; **Stop Testing** ends it.

![Testing Greeting User: "greet me by my name" returns the card "Greeting User – Hello, … How are you?" and Joule's reply; the timeline shows Initialize, Welcome and Greeting User, and the details pane shows the skill's output (the name and the user ID are pixelated)](images/studio-test-skill.png)

**The timeline**
- Shows each stage: intent resolution, **scenario selection** (the chosen task and the reasoning), the agent's plan, every tool call and its raw response.
- It used to be called *debug*. There is no code to step through: you read the reasoning, then change descriptions, instructions or models.
- Users have the same view as **request logs**, which they can send to the developer.
- **Reading the timeline when a skill fails (trainer):** switch *Key steps* off, then walk down. Did *Scenario selection* pick your skill? What did *Resolving input slots* fill in? What did each step send, and what did the API call return? A 404 on the first call in class meant the two actions were in the wrong order, or the destinations swapped in the test dialog.
- Above the timeline: a **Timeline** or **Chart** view, and switches such as **Key steps** and **AI Usage**.

![Testing the agent with "get order details": the timeline shows Scenario selection, Resolving input slots, Greet User And Get Order Details, Agent invoked, then Direct prompt, Decomposition and Agent planning; the details pane shows the task the agent took from its instructions](images/studio-test-agent.png)

- **Plan a UAT (trainer):** while developing you phrase requests with the same words you put in the names and descriptions, so routing looks perfect. Four or five real users will phrase things differently; their failed requests tell you which names and descriptions to reword.
- **Fixing routing after go-live (trainer, Lecture 17):** ask the user for a screenshot of how they phrased it, and add those phrasings to the agent's instructions (*if the user asks like this, do this*). A skill has only its name and description to tune; an agent also takes example requests.

**Common results and fixes**

| What you see | Why | Fix |
|---|---|---|
| Joule asks which capability you mean (**scenario disambiguation**) | A user-startable skill and an agent both match | Turn off *Allow skill to be started directly by a user* on skills that only the agent uses |
| The agent replies without the skill's nice message | A *Send Message* card shows only when a user starts the skill; an agent sees only the skill **output** | Return the message text in the skill output |
| Scenario selection returns nothing | No capability matches, for example a news question | Expected; add a skill only if the use case needs it |
| Only about 5 rows in the card, up to about 20 when expanded | Classic chat cards are small (course observation) | Ask narrower questions; agents can still pass large data to each other |
| The card shows an order number but no detail, and clicking it opens little | Most cards are information cards with little or no interaction (trainer) | Follow up in the chat and name the order: "show me the details of order 10248" |
| "Not subscribed" or "access denied" when creating a project, though your roles are right | Stale browser cache (seen several times in the course) | Try a private window first; if it works there, clear the cache |
| Joule doesn't start your skill, or only when you word the request like its name | Joule matches the request against the skill's name and description | Reword the name and description; for varied wording, use an agent and add example requests to its instructions (Lecture 17) |
| A plausible but wrong value, such as another business partner's number | The answer wasn't checked against the data | Compare the result with the API response in the timeline before you trust it (Lecture 17) |

## 3.8 Release and deploy

1. **Release** a version of the project. Check first: a project without triggerable skills, or with blank input or output names, can be released but fails at deployment.

![The Release Project dialog: Release Version 1.0.0 and Release Notes ("A brief summary of the main changes in this version"), with Release and Cancel](images/studio-release.png)

- **A later release asks what changed:** *Contains only patches*, *Contains minor changes*, or *Contains significant changes which may impact dependent projects*. The version number follows the choice: patches turned 1.0.0 into 1.0.1.
  - Patches suit prompt or description fixes; significant suits new skills or agents.

![Release Project for a second release: Version with three choices, Contains only patches (selected), Contains minor changes and Contains significant changes which may impact dependent projects; Release Version 1.0.1 and Release Notes (the project name is pixelated)](images/studio-release-version.png)

- **Deploy appears only on a released version.** The list next to the project name switches between *Editable* and each version: in class, *1.0.1 Released* and *1.0.0 Deployed*.

![After the release: the banner "… 1.0.1 released. Show project version." and the version list open in the header, with Editable, 1.0.1 Released and 1.0.0 Deployed (the project name is pixelated)](images/studio-version-picker.png)

2. **Deploy** it to an environment and pick the real destinations.
   - **Private or standalone:** only you test it; not connected to production Joule. Others can use a standalone Joule too if you give them *View Access* (3.3).
   - **Shared:** per SAP's Architecture Center, deploys to the unified Joule across SAP apps such as SAP Build Work Zone, S/4HANA and SuccessFactors. It appears next to SAP's own capabilities.
   - In class, the released project showed **1.0.0 Released** and a **Deploy** button. The environment list marked each one *Joule Digital Assistant: Shared* or *Standalone*.
   - **A project with an agent can't go to the default environment.** The dialog said the project couldn't go to the default environment because it contains an "AI Skill" artifact, which can only be deployed in a shared environment. The project's only non-skill artifact was its agent. A project with an agent did deploy to an environment whose Joule setting was *Standalone* (3.3).
   - The same dialog warned that the **public environment will be deprecated**, pointing to SAP Note 3522611.

![Choose an Environment for test ai project 1.0.0 (Released): shared env (Joule Digital Assistant: Shared) and standalone environments; a note that the public environment will be deprecated (SAP Note 3522611) and an error that the project can't be deployed to the default environment because it contains an "AI Skill" artifact, which can only be deployed in a shared environment](images/studio-deploy-environment.png)

- Each environment in the list shows its Joule type and the version deployed there. Where a version is already deployed, the buttons read **Upgrade** (install the new version over it) and **Undeploy** (remove the project).

![Choose an Environment for the project 1.0.1 (Released): shared env (Shared, deployed 1.0.0), a standalone environment (Standalone, deployed 1.0.0, selected), test_env_standalone, and Public (no active version deployed), with Upgrade and Undeploy; names pixelated](images/studio-choose-environment.png)

- **Then the destinations.** *Define Variables* asks, for each destination variable, **Set new value** (pick a destination) or **Use existing value**. This is where test and production differ: the same version, different destinations.

![Define Variables while deploying: the variable Badge with Set new value and Destination northwind, and the variable S4H with Set new value and an empty Select a destination; Deploy and Cancel (the project name is pixelated)](images/studio-deploy-destinations.png)

- When it finishes, the project shows **Deployed** and **Active**, and *Deployed in → Environments* links to each environment.

![The project Overview after deployment: 1.0.1 Deployed and Active, Deployed in Environments, and three artifacts: check leave balance and update leave balance (Joule Skills) and Leave Management Agent (Joule Agent); names pixelated](images/studio-deployed-active.png)

3. Allow time: deploying to a shared environment in a production tenant can take **up to 30 minutes**.
   - Standalone deploys are quicker; the shared environment already holds SAP's standard agents (trainer).
4. Monitor or stop it under **Joule Shared Capabilities**.
5. **Test where you deployed.**
   - **Standalone:** the environment's Joule tab → select the project → **Launch** opens the sandbox Joule. If a skill and an agent both match, Joule asks which to use; the fix is in 3.7.
   - **Shared:** any Joule surface, for example the Joule button on a SAP Build Work Zone site.

![The standalone Joule (avatar pixelated): "can you check the current leave balance for employee id 30" and two buttons, Check Leave Balance and Use Leave Agent, because a skill and an agent both match](images/joule-standalone-test.png)

![A SAP Build Work Zone site with the Joule panel open: "check leave balance for employee ID 30" answered by the leave balance card, "dear 30, your leave balance is 12 days" (avatar pixelated)](images/joule-workzone-shared.png)

- **Which user the backend sees depends on the destination (course).** No authentication or a fixed technical user gives every Joule user the same access. OAuth that passes on the user's identity applies each user's own roles.
- **Two separate locks.** The environment decides who may use the agent. The backend roles decide what data it can read or change, because it acts as the user (SAP AI chapter 1, 1.6).

> [!CAUTION]
> **🔒 An agent is only as safe as its user's roles**
> - A user without permission to create sales orders cannot create them through Joule either, even if your skill can.
> - So review backend roles before go-live, and test with real business users, not an administrator.

**Dev, test and production (course answers)**

- **One Joule Studio, several environments.** For example, one shared with test users and one with all users. Each deploy picks that stage's destinations, such as a quality or a production S/4HANA.
- **Separate subaccounts** mean separate Joule Studios: export the project and import it into the next one (below). Less common, because environments already separate the stages.
  - The subaccount matters in two places only (trainer): it is where the Joule service runs, and where the destinations your skills use are created. Everything else is environments and versions.
- **How a rollout runs (trainer, Lecture 16):** deploy to a standalone environment for a group of beta business users first. Their feedback (too keyword-driven, does the wrong thing) drives versions 1.1, 1.2 and so on; when they call it stable, deploy to the shared environment.
- **Nothing enforces the order.** You can deploy a version to production without QA. Admins guard it, often through a ticket with test evidence, and developers usually can't deploy to production.
- **SAP's standard agents and assistants need no deployment.** They appear when the licences, system prerequisites, AI units, Joule enablement and the user's roles are in place.

**Moving projects and reusing processes**
- **Export and import:** a project can be exported as an `.mtar` file and imported in another lobby with *Import* (SAP's agent tutorial ships its skills this way).
  - If someone in the same tenant already imported it, rename your copy (for example with your name as a prefix) to avoid a name clash.
- **Publish to Library** is separate from deploy. A Process Automation process must be released, deployed and then published to the library before a Joule skill can run it (tutorial 9).

## 3.9 Added by Claude, not from the sources

- **Set the step limit from data.** Log the steps per task in testing, and set the limit at about twice the highest normal value. That stops runaway retries without cutting off real work.
- **Validate agent-to-agent JSON.** Define a Data Type for the handover and check required fields in the receiving agent's instructions before it acts.
- **Keep your requirements outside the tool.** Classic projects may need rebuilding in the new Joule Studio. Your descriptions, instructions and test prompts in a document make that rebuild quick.

## 3.10 Interview corner

**What interviewers listen for:** knowing where Classic lives and what it needs, clear reasons for each agent setting, and a safe path from test to production.

### 🟢 Basic

<details class="qa"><summary>1. Where is Joule Studio Classic, and what do you need to use it?</summary>

- Inside SAP Build Process Automation, opened from the SAP Build lobby
- Build-default plan, an active SAP Build developer licence, Joule Base or Premium, Chrome or Edge
- *Stronger answer:* add the Joule service as the runtime, and that it is not in the BTP trial

</details>

<details class="qa"><summary>2. What is the difference between a Joule skill and a Joule agent?</summary>

- A skill is a fixed flow from trigger to end, often one API call
- An agent has a model, instructions and tools, and loops until the goal or the step limit
- *Stronger answer:* give an example where the agent recovers from an error the skill cannot

</details>

<details class="qa"><summary>3. What are environments in the control tower?</summary>

- Private: each developer's sandbox for testing
- Shared: created by admins for a line of business, test or production, with their own destinations and permissions
- *Stronger answer:* mention that public environments are an older model being phased out, and that permission changes need a redeploy

</details>

### 🟡 Intermediate

<details class="qa"><summary>4. Joule keeps asking users which capability they mean. Why, and how do you fix it?</summary>

- Several capabilities match the request, for example user-startable skills and an agent that uses them
- Turn off *Allow skill to be started directly by a user* on skills meant only for the agent
- *Stronger answer:* also sharpen the descriptions, and check the scenario selection in the timeline

</details>

<details class="qa"><summary>5. How do you choose the models and the step limit for an agent?</summary>

- Advanced (planning) model: a strong one; base (response) model: a cheaper one
- Step limit around 25 to 50; too low fails multi-part requests, too high wastes AI units on retries
- *Stronger answer:* add a backup LLM, and react to model deprecation warnings before the date

</details>

<details class="qa"><summary>6. Five skills or one MCP server for sales orders?</summary>

- Both work: five skills attached as tools, or one MCP server exposing five tools
- MCP groups related API operations and can be reused outside Joule
- *Stronger answer:* name what decides it: who maintains the API, whether other agents need it, and governance of the tool list

</details>

### 🔴 Senior

<details class="qa"><summary>7. A skill that reads open items times out. What are your options?</summary>

- Filter at the source (`$top`, `$filter`) through skill inputs; respect the 100 KB response and 4-minute limits
- Use an agent so it can retry with a narrower query, or an asynchronous call for long jobs
- *Stronger answer:* for bulk work such as clearing, pass data agent to agent or use a workflow, and show the user only a summary

</details>

<details class="qa"><summary>8. Design the path from development to production for a custom agent.</summary>

- Develop and test in private environments with test destinations
- Release a version, deploy to a shared test environment, then to a shared production environment with production destinations
- *Stronger answer:* control access per environment, rely on backend roles for data, add confirmation steps for changes, and monitor in Joule Shared Capabilities

</details>

> [!TIP]
> **🧩 Design question: a sales-order agent**
> - Which skills or MCP tools does it need, and which change data and need confirmation?
> - Write its expertise, instructions and output format for both a user and a downstream agent.
> - Which environments, destinations and user groups do you set up, and how do you test routing before go-live?

## Cheat sheet

| Topic | Key points |
|---|---|
| Where | SAP Build lobby → Create → Joule agent and skill (inside Process Automation) |
| Needs | build-default plan · developer licence · Joule Base 8019544 or Premium 8019164 · Chrome/Edge · Joule service |
| Environments | Private (sandbox) · shared (LoB, production) · public (being phased out); max 10 groups or 5 users |
| Destinations | Created in the subaccount, added in the control tower; skills use destination variables |
| Skill switches | Started directly by a user · Joule generates the response |
| Action limits | 1 min connect · 3 min socket · 4 min total · 512 KB request · 100 KB response |
| Agent | Expertise · instructions · `##` context · advanced + base model · backup LLM · step limit · tools/MCP · output |
| Test | Private environment; timeline; fix disambiguation by hiding helper skills |
| Deploy | Release (patch, minor or significant) → switch to the released version → Deploy → environment → destinations → Upgrade or Undeploy; up to 30 min for shared; stop in Joule Shared Capabilities |
| Standalone or shared | Standalone: a sandbox Joule at `/standalone/<environment>`; shared: every Joule surface (Joule Settings → Share Environment Capabilities) |

## Recap

- Joule Studio Classic is the low-code builder inside SAP Build Process Automation; the new Joule Studio lives in Joule Work
- You need the build-default plan, a developer licence, a Joule licence and the Joule runtime
- The control tower manages environments, destinations and deployed capabilities
- Skills are flows with triggers, steps and outputs; agents are prompts, models, tools and a step limit
- Agents recover from errors by looping; skills do not
- Test in your private environment, read the timeline, then release and deploy to a shared environment
- A standalone Joule keeps your capabilities in a sandbox; a shared Joule puts them in every Joule surface

## 🧪 Try it hands-on

**Redo the class demo** (Lecture 9; needs an SAP Build tenant with Joule Studio, which the trial doesn't have):

1. Launch SAP Build Process Automation and look through the Control Tower: environments, destinations and Joule Assistants (3.3).
2. Create a project and a skill *Greeting User* with a Send Message card that uses `${info.general.firstName}` (3.4).
3. Test it in your private environment and read the timeline (3.7).
4. Add a skill that calls an action on a destination, set its output type to the action's 200 schema, and test it (3.4).
5. Create an agent with expertise, instructions that name both skills, a response and a planning model, a backup provider, and both skills as tools (3.5).
6. Test the agent, then turn off *Allow skill to be started directly by a user* on the skills it uses (3.7).
7. Release 1.0.0 and open **Deploy** to see which environments accept a project with an agent (3.8).

**Redo the Lecture 15 demo** (same tenant; the SuccessFactors part needs a SuccessFactors destination):

1. Open your environment's **Joule** tab: note *Standalone*, then look at **View Access** and **Share** (3.3).
2. Release a patch version of a tested project, switch to it and deploy it to a standalone environment. Deploy again to see **Upgrade** (3.8).
3. **Launch** the standalone Joule and ask your skill's question (3.8).
4. On api.sap.com, open SuccessFactors *User Management*, run GET `/User` in the sandbox, then get a POST body and run it (3.4a).
5. Build the action project with the four *User* operations, trim the outputs, test, release and publish (3.4a).
6. Build *Get top 5 users*, *Create a user* and *Get user by user ID* (3.4).

*Added by Claude: SAP's own tutorials in this book that let you try what this chapter teaches.*

- **In order:** [Set up environments and destinations](tutorial-joule-skill-setup.md) → [Create action projects](tutorial-joule-action-projects.md) → [Create and deploy a Joule skill](tutorial-joule-skill-create.md)
- **Then:** [Filter an action](tutorial-joule-action-filter.md) → [Run an automated process from a skill](tutorial-joule-skill-process.md) → [Create a Joule agent](tutorial-joule-agent-create.md)
- **Practise alone:** [10 Joule skill assignments](practice-joule-skills.md) and [10 Joule agent assignments](practice-joule-agents.md)

## Practice

1. List the subscriptions and licences your company would need for Joule Studio Classic, using 3.2.
2. Write a description, expertise and instructions for an agent that answers "where is my purchase order?" with two skills.
3. Change the snippet so the agent first tries `top=200`, then halves the size each time. How many steps does it take?
4. Sketch the environments and destinations for a project that runs against a test S/4HANA and a production S/4HANA.

## How this chapter was checked

- **Lecture 9 recording:** captions 1:03 to 3:21 (the subaccount, the SAP Build lobby, the control tower, the skill and agent demos, testing and questions) read in full.
  - **Review (8 Dec 2026), at your request:** re-read in full against this chapter. Added the trainer's remarks: the new Studio's speed (3.1), no model setting on a skill (3.4), steps are not temperature and the provider preference (3.5), the destination's missing paging (3.6) and information cards (3.7). All 25 frames are already at 1,300 wide; none recaptured.
- **Screenshots and click steps (29 Nov 2026), at your request:** 25 frames from the Lecture 9 recording at 1080p, cropped to the app screen. Pixelated: the trainer's avatar and first name, learners' email addresses, the account and subaccount names, project, environment and action-project names that carry people's names, and IDs.
  - Frames: 1:22:40, 1:23:15 and 1:52:45 (3.2); 1:26:25, 1:26:55, 1:29:28 and 1:30:15 (3.3); 1:53:25, 1:54:40, 1:56:58, 2:03:30 and 2:07:22 (3.4); 2:24:02, 2:26:42, 2:27:20, 2:33:46, 2:33:54, 2:34:30 and 2:37:50 (3.5); 2:12:20 (3.6); 1:58:48, 2:01:02 and 2:45:38 (3.7); 3:06:58 and 3:07:16 (3.8)
  - Details taken from the screen: the Response and Planning model labels, the 5 to 100 step range, the backup provider switch, the deploy rule for a project with an agent, and SAP Note 3522611 on the public environment. The note itself was not opened.
- **Lecture 15 recording (BT192):** captions 0:00 to 3:10 read in full. Source of the standalone and shared Joule settings, the two kinds of access, release and deploy, the dev-test-production answers, the SuccessFactors action project and skills, and the Documents tool.
  - **Review (8 Dec 2026), at your request:** re-read in full against this chapter; one line added, where the subaccount matters (3.8). The 17 frames are already 1,300 wide.
  - 18 frames at 1080p, cropped to the app screen: 12:08 and 17:45 (3.3); 1:18:30 and 1:25:50 (3.4); 1:01:50, 1:02:02, 1:05:28, 1:08:22, 1:11:10 and 1:12:10 (3.4a); 1:49:40 (3.5); 22:54, 24:04, 25:58, 27:18, 28:36, 36:08 and 44:50 (3.8).
  - Pixelated: avatars, learners' emails, and environment and project names that carry the trainer's name.
  - Not shown working in class: the update (PUT) call, which failed on its body, and testing the three SuccessFactors skills, which stopped on an SAP-side deployment error.
  - One sentence in 3.8 corrected: an agent project can't go to the *default* environment, but it did deploy to a standalone one.
- **Lecture 16 recording (BT193):** captions 0:48 to 1:40 read in full: document grounding for Joule Studio and the agent that uses it (3.5).
  - **Review (8 Dec 2026), at your request:** re-read in full against this chapter. Added why the AI Core destination exists and the HTTP 500 note (3.5), and the trainer's rollout practice (3.8). The frames are already 1,300 wide.
  - 5 frames at 1080p: 1:09:56, 1:10:24, 1:11:59, 1:17:27 and 1:21:22 (3.5). Pixelated: account and subaccount names, the token service URL, the bucket and username values, pipeline IDs and avatars.
  - Checked against SAP's tutorial *Use Joule Studio, Classic Edition with Document Grounding* (read 6 Dec 2026): the destinations and their property names match. The tutorial has no Simple/Advanced choice; the class tenant had one.
  - Not shown working in class: the grounded agent; every document analysis stayed in Error.
- **Lecture 17 recording (BT194, 5 Dec 2026):** captions 3:00 to 3:25 read in full: MCP hosting (3.6) and a learner's skill that Joule didn't pick, then answered with a wrong number (3.7). No frames: the skill was on a learner's screen.
- **Course Drive, *01-what-is-an-mcp-server.html* (BT061), read in full on 9 Dec 2026, at your request:** an 18-slide Phase 1 deck. Its MCP basics are already in the MCP book; used here only for the BAPI analogy and the three-phase plan (3.6). Its list of SAP-related MCP servers and its claim of an ABAP ADT MCP server in Q2 2026 were not used; the ADT server has its own tutorial in the SAP AI book.
  - **Review (8 Dec 2026), at your request:** re-read in full against this chapter. Added the trainer's way of fixing routing from user screenshots (3.7).
- **Lecture 11 (Part A, 4 h; Part B, 7 min) and Lecture 12 (3 h 11) recordings:** read in full (Lecture 11–12 batch). Sources of the connection steps, 3.4a, inputs and outputs, instructions, tools and export.
  - **Review on 29 Nov 2026:** Lecture 11 Part A captions 1:39:21 to 1:41:49 read again; the naming advice added to 3.4.
  - **Review (8 Dec 2026), at your request:** Lecture 12 re-read in full against this chapter and tutorials 5 to 10. Added the trainer's remarks: one destination variable per logical system (3.3), prefixes only on project names, fixed input types and one call per skill (3.4), dictated meta-prompting (3.5) and reading the timeline when a skill fails (3.7). The 6 class frames are already 1,300 wide; none recaptured.
  - **Review (8 Dec 2026), at your request:** Lecture 11 Parts A and B re-read in full against this chapter and the Northwind sections of tutorials 5 to 8 and 10. Added the trainer's remarks: the character limit and input descriptions (3.4), estimating the step limit and spelling out the core path (3.5), Integration Suite versus Joule Studio (3.6), whole-project test deployment and planning a UAT (3.7). Part B added nothing. The 18 Northwind frames are already 1,300 wide; none recaptured.
- **Read in full on 21 Nov 2026:** SAP Help, *Add a Tool*; SAP's six Joule Studio Classic tutorials (each has its own page, chapters 5 to 10).
- **Read in full (SAP Help, Joule Studio, classic edition), on 20 Nov 2026:**
  - *What is Joule Studio, classic edition?*, *Initial Setup and Prerequisites*, *Create a Joule Skill*, *Create a Joule Agent*
  - *Quotas*, *Known Limitations*, *Manage Joule Skills and Agents Across Environments*
- **Read in part:** *Creating Agents with Vibe Coding* (the deprecation note), and SAP Build Process Automation's *Environments* (the environment types).
- **Read in full on 20 Nov 2026:** SAP Architecture Center, *Joule Skills with Joule Studio*.
- **Run with Python 3.12, standard library only:** the skill-and-agent snippet and the action-URL snippet print the output shown.
- **Not checked:**
  - the quota of 100 deployed capabilities (seen only in the course tenant)
  - the card row limits (course observation)
  - the new Joule Studio itself, which the course could not access
- **Added 21 Nov 2026 (3.2a):**
  - Read on SAP Help, for the role collections and the two control-tower switches: *Authorizations*, *Deploy a Project* and *Create a Joule Agent with Vibe Coding* (classic edition), and *Role Management for Joule Studio*.
  - The course's *Joule Studio How-To Guide* (BT074) prompted the section. Where its role name differs, SAP Help is followed.

## Sources and further reading

- Mentors Pool course, Lecture 9 recording (BT020)
- Mentors Pool course, Lecture 15 recording (BT192)
- Mentors Pool course, Lecture 16 recording (BT193)
- Mentors Pool course, Lecture 17 recording (BT194)
- Mentors Pool course Drive, *What is an MCP Server?* deck (BT061): the BAPI analogy and the three-phase plan in 3.6
- SAP Business Accelerator Hub (SuccessFactors › User Management): https://api.sap.com
- SAP Help, *What is Joule Studio, classic edition?*: https://help.sap.com/docs/joule-studio-classic/joule-studio-classic-edition/what-is-joule-studio-classic-edition
- SAP Help, *Initial Setup and Prerequisites*: https://help.sap.com/docs/joule-studio-classic/joule-studio-classic-edition/initial-setup-and-prerequisites
- SAP Help, *Create a Joule Skill*: https://help.sap.com/docs/joule-studio-classic/joule-studio-classic-edition/create-joule-skill
- SAP Help, *Create a Joule Agent*: https://help.sap.com/docs/joule-studio-classic/joule-studio-classic-edition/create-joule-agent
- SAP Help, *Quotas*: https://help.sap.com/docs/joule-studio-classic/joule-studio-classic-edition/quotas
- SAP Help, *Known Limitations*: https://help.sap.com/docs/joule-studio-classic/joule-studio-classic-edition/known-limitations
- SAP Help, *Creating Agents with Vibe Coding: Capabilities and Limitations*: https://help.sap.com/docs/joule-studio-classic/joule-studio-classic-edition/creating-agents-with-vibe-coding-capabilities-and-limitations
- SAP Help, *Manage Joule Skills and Agents Across Environments*: https://help.sap.com/docs/joule-studio-classic/joule-studio-classic-edition/manage-joule-skills-and-agents-across-environments
- SAP Help, *Add a Tool*: https://help.sap.com/docs/joule-studio-classic/joule-studio-classic-edition/add-tool
- Mentors Pool course, Lecture 11 Part A and Part B (BT023, BT024) and Lecture 12 (BT025) recordings
- SAP Developer Center, *Build Your First Joule Skill in Joule Studio, Classic Edition* (tutorial group): https://developers.sap.com/group.joule-studio-first-skill.html
- SAP Developer Center, *Use Joule Studio, Classic Edition with Document Grounding*: https://developers.sap.com/tutorials/joulestudio-document-grounding.html
- SAP Help, SAP Build Process Automation, *Environments*: https://help.sap.com/docs/build-process-automation/sap-build-process-automation/environments
- SAP Architecture Center, *Joule Skills with Joule Studio*: https://architecture.learning.sap.com/docs/golden-path/ai-golden-path/build-and-deliver/joule-skills
- Northwind OData service (public sample data): https://services.odata.org/V4/Northwind/Northwind.svc/
- SAP Help, *Authorizations* (Joule Studio, classic edition): https://help.sap.com/docs/joule-studio-classic/joule-studio-classic-edition/authorizations
- SAP Help, *Deploy a Project* (classic edition): https://help.sap.com/docs/joule-studio-classic/joule-studio-classic-edition/deploy-project
- SAP Help, *Role Management for Joule Studio*: https://help.sap.com/docs/joule-studio/joule-studio/role-management-for-joule-studio
- Mentors Pool course Drive: *Joule-Studio-How-To-Guide.pdf* (BT074)

Previous: [The Joule family: Joule Work, embedded Joule, assistants, agents and skills](joule-family.md) · Next: [The new Joule Studio: intent-based development, agents and extensions](joule-studio-intent-based.md)
