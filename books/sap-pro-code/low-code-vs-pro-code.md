# Low-code vs pro-code at SAP: SAP Build, Joule Studio, and where code takes over

*Which SAP builder tool is meant for whom in December 2026, the hard limits where low-code stops, what a pro-code developer builds for a fusion team, and what it costs.*

## 2.1 Who builds what

| Term | Who | At SAP |
|---|---|---|
| **No-code** | Business user who never writes code | Work Zone sites, forms and approvals in SAP Build Process Automation |
| **Low-code** | *Citizen developer*: a domain expert who builds visually | SAP Build Process Automation, Joule Studio in the browser |
| **Pro-code** | *Professional developer* who writes and owns code | SAP Build Code (CAP, SAPUI5), ABAP Development Tools, Python with the SAP Cloud SDK for AI, the Joule Studio CLI |
| **Fusion team** | Both, on one project | SAP's name for mixing roles and tools in one governed project |

- **SAP Build** is SAP's umbrella for all three: one platform with roles, governance, a shared **Lobby** (projects, members, a store, monitoring, connectors) and over 500 templates (SAP Learning).
- SAP calls it a governed extension layer for **clean core**: extensions live next to S/4HANA, not inside its code (chapter 3).
- **Who is hired for what** (chapter 1, 12 ads): SAP Build appeared in 3 ads, Joule Studio in 6, CAP in 6, Python in 7. Employers pay for the pro-code side.

## 2.2 SAP's builder tools in December 2026

| Tool | Style | For | Status (Dec 2026) |
|---|---|---|---|
| **SAP Build Process Automation** | Low-code | Workflows, forms, business rules, RPA bots, document processing | Active; the successor of SAP Workflow Management and SAP Intelligent RPA |
| **SAP Build Apps** | Low-code | Web and mobile apps without code | **Deprecated as a standalone product since 23 Mar 2026** (see below) |
| **SAP Build Code** | Pro-code | Full-stack CAP apps, SAP Fiori and SAPUI5, mobile apps, with Joule generating code | Active; "optimized for JavaScript and Java" (SAP Learning) |
| **SAP Business Application Studio** | Pro-code | The cloud IDE (dev spaces) | Active, as its own service and inside SAP Build Code |
| **ABAP Development Tools** | Pro-code | RAP and ABAP Cloud, on S/4HANA or the BTP ABAP environment | Active; SAP Learning counts it as part of SAP Build |
| **SAP Build Work Zone** | No-code | Business sites and workspaces | Active |
| **Joule Studio, classic edition** | Low-code | Joule skills and agents, customer-managed inside SAP Build | Existing use cases continue; SAP Learning sends **new** use cases to the new Joule Studio |
| **Joule Studio (new)** | Both | Agents, apps (CAP, React), n8n workflows, from intent to deployment | Announced at Sapphire 2026; SAP-managed; GA "in a phased approach" (SAP Help) |

**SAP Build Apps: what "deprecated" means** (SAP Help)
- New projects should use **SAP Build**, which includes SAP Build Apps features.
- Existing contracts keep full access, support and maintenance until they end; after that, no new instances.
- The Community and Free editions ended on **30 Sep 2026**; SAP deleted the remaining data.
- **Migration:** on request (support ticket), SAP converts an app's UI to React or SAPUI5 code for Business Application Studio, best effort and UI only. Backend data moves by CSV export into a CAP project.

**Joule Studio classic: deprecated or not?**
- SAP's best-practices site labels it *Deprecated*. SAP Help still documents it as part of SAP Build, with no deprecation notice.
- SAP Learning (*Exploring Development Tools*) gives the practical answer: build **new** agent use cases in the new Joule Studio; existing classic ones keep running and can be migrated later.

**SAP Build and the new Joule Studio side by side** (SAP Learning)

| | SAP Build | New Joule Studio |
|---|---|---|
| Agents | Classic Joule agents (SAP-managed agent framework, not configurable) | Code-based agents: "the strategic choice for AI" |
| Apps | CAP; ABAP extensions; mobile apps | CAP; React |
| Automation | Process Automation, RPA, business rules, Work Zone | n8n workflows |
| Runtime and price | Cloud Foundry or Kyma; per user or pay-as-you-go | Joule Studio runtime; priced on runtime use, not per user |
| Future | Not replaced; fully supported | Where SAP puts new AI work |

## 2.3 Where low-code stops: SAP's hard limits

The clearest answer to "when does code take over?" is in SAP Help's limits pages. Each limit below is a point where a developer steps in.

**SAP Build Process Automation** (paid plan values unless stated)

| Limit | Value | What a developer does instead |
|---|---|---|
| Workflow context (all data a running process carries) | 100 KB per instance | Keep large data in a service or database; pass IDs |
| Action task (calling an API from a process) | 4 min total; response 100 KB; request 512 KB | Make the API asynchronous, or page and filter its response |
| Script task | JavaScript ES5.1, 150 ms, 10,000 characters; no `eval`, no `import` or `require`, no `console.log` | Put real logic in an API (Python, CAP, ABAP) and call it as an action |
| API trigger payload (starting a process from outside) | 64 KB | Send references, not documents |
| API rate | 200 requests per second per tenant per capability; free plan 20 | Batch and queue calls on your side |
| Activities per instance | 2,000 (free: 150), then the instance stops with an error | Split into subprocesses (nesting up to 20) |
| Timing | Steps run asynchronously; no latency guarantee between steps | Don't use a workflow where users wait for an instant answer |
| Free plan | No live process projects; 200 instances; 30-day data retention | Paid plan for anything real |

**SAP Build Actions** (turning an API into a building block for processes and Joule skills)

| Limit | Value |
|---|---|
| API description | OpenAPI 2.0 or 3.0.x; **OpenAPI 3.1.0 is not supported**; OData V2 and V4 |
| Content types | JSON and URL-encoded only: no multipart, so no file uploads and no OData `$batch` |
| Schema | No external `$ref` fragments, no type `Any`, `nullable` only at the root; complex cyclic references may fail |
| Responses | One successful output per action; 100 KB returned to a workflow |
| Numbers | `Edm.Int64` and `Edm.Decimal` come back as strings unless you send `IEEE754Compatible=true` |
| Naming | The `operationId` becomes the action's name; without it, method plus path |

> [!WARNING]
> **"Max. 100 steps in a workflow" is not a real limit.** It appears only as an *example* on SAP's page that defines quotas, restrictions and limits. Check the limits pages themselves, and re-check them: SAP shows no dates on them.

## 2.4 Your job in a fusion team: build what low-code consumes

In a fusion team the pro-code developer rarely competes with low-code; they build its building blocks.

```mermaid
flowchart LR
    DEV["Pro-code developer<br/>(Python, CAP, ABAP)"] --> API["REST or OData API<br/>with an OpenAPI 3.0 spec"]
    API --> ACT["SAP Build action"]
    ACT --> SPA["Process Automation<br/>process (low-code)"]
    ACT --> SKILL["Joule skill<br/>(classic)"]
    API --> MCP["MCP server asset<br/>(maps the API to tools)"]
    MCP --> AG["Joule Studio agent"]
    DEV --> APP["Your app or agent"] -- "API trigger,<br/>OAuth client credentials" --> SPA
    DEV --> BYOA["Your own agent<br/>(A2A)"] -- "bring your own agent" --> J["Joule"]
```

| You build | So that | Watch out for |
|---|---|---|
| An API with a clean OpenAPI 3.0 spec | Business users can add it as an *action* to processes and skills | The action limits in 2.3 |
| A destination | Low-code tools and agents reach the system without credentials in their logic | Principal propagation versus a technical user (chapter 1, 1.2) |
| An MCP server | Joule Studio agents can use your API as tools through the Agent Gateway | In the new Joule Studio, an *MCP server asset* maps an existing API and contains no server code |
| A call that starts a process | Your app hands an approval to the business process | The 64 KB trigger limit |
| Your own agent | Joule can route requests to it over A2A | 2.5 |

**Check a spec before you hand it over.** This script applies SAP's action limits to an OpenAPI document:

```python
# action_ready.py: does an OpenAPI spec meet SAP Build's action limits? Run: python action_ready.py
def external_refs(node, found=None):
    found = [] if found is None else found
    if isinstance(node, dict):
        for key, value in node.items():
            if key == "$ref" and isinstance(value, str) and not value.startswith("#"):
                found.append(value)
            external_refs(value, found)
    elif isinstance(node, list):
        for item in node:
            external_refs(item, found)
    return found

def action_problems(spec: dict) -> list[str]:
    problems = []
    version = str(spec.get("openapi") or spec.get("swagger") or "")
    if version.startswith("3.1"):
        problems.append("OpenAPI 3.1 is not supported: publish the spec as 3.0.x")
    for path, ops in spec.get("paths", {}).items():
        for method, op in ops.items():
            name = op.get("operationId") or f"{method.upper()} {path} (no operationId)"
            if any(ct.startswith("multipart/") for ct in op.get("requestBody", {}).get("content", {})):
                problems.append(f"{name}: multipart body not supported (no uploads, no $batch)")
            if len([code for code in op.get("responses", {}) if str(code).startswith("2")]) > 1:
                problems.append(f"{name}: more than one success response")
    problems += [f"external $ref not supported: {ref}" for ref in external_refs(spec)]
    return problems

spec = {
    "openapi": "3.1.0",
    "paths": {
        "/purchase-orders/{id}/risk": {"get": {"operationId": "getPoRisk",
                                               "responses": {"200": {"$ref": "#/components/responses/Risk"}}}},
        "/attachments": {"post": {"requestBody": {"content": {"multipart/form-data": {}}},
                                  "responses": {"201": {}, "202": {}}}},
        "/suppliers": {"get": {"operationId": "listSuppliers",
                               "responses": {"200": {"$ref": "common.yaml#/Supplier"}}}},
    },
}
for problem in action_problems(spec):
    print("-", problem)
```

Output:

```text
- OpenAPI 3.1 is not supported: publish the spec as 3.0.x
- POST /attachments (no operationId): multipart body not supported (no uploads, no $batch)
- POST /attachments (no operationId): more than one success response
- external $ref not supported: common.yaml#/Supplier
```

✅ *Verified: run with Python 3.12; output as shown (details at the end).*

**Start a process from your code.** SAP Help's route: a service key with `clientid`, `clientsecret` and `url`; an OAuth client-credentials token from `{url}/oauth/token`; then a POST of the trigger's JSON to the **API trigger URL** (copy it in Control Tower → Environments → Triggers → View). The script below runs against local stand-ins, so it can be tested without a tenant:

```python
# start_process.py: start an SAP Build Process Automation process from code. Run: python start_process.py
import base64, json, threading, urllib.request
from http.server import BaseHTTPRequestHandler, HTTPServer

MAX_TRIGGER_BYTES = 64 * 1024                      # SAP Help: API trigger payload limit

def get_token(key: dict) -> str:
    basic = base64.b64encode(f"{key['clientid']}:{key['clientsecret']}".encode()).decode()
    req = urllib.request.Request(key["url"] + "/oauth/token", data=b"grant_type=client_credentials",
                                 headers={"Authorization": f"Basic {basic}",
                                          "Content-Type": "application/x-www-form-urlencoded"})
    with urllib.request.urlopen(req) as resp:
        return json.load(resp)["access_token"]

def start_process(trigger_url: str, token: str, inputs: dict) -> int:
    body = json.dumps(inputs).encode()
    if len(body) > MAX_TRIGGER_BYTES:
        raise ValueError(f"payload {len(body)} bytes is over the 64 KB trigger limit: send IDs, not documents")
    req = urllib.request.Request(trigger_url, data=body, method="POST",
                                 headers={"Authorization": f"Bearer {token}", "Content-Type": "application/json"})
    with urllib.request.urlopen(req) as resp:
        return resp.status

class StandIn(BaseHTTPRequestHandler):             # plays both the token service and the trigger
    def do_POST(self):
        self.rfile.read(int(self.headers["Content-Length"]))
        if self.path == "/oauth/token":
            reply, status = {"access_token": "test-token"}, 200
        else:
            ok = self.headers.get("Authorization") == "Bearer test-token"
            reply, status = ({"received": True}, 202) if ok else ({"error": "unauthorized"}, 401)
        self.send_response(status); self.send_header("Content-Type", "application/json"); self.end_headers()
        self.wfile.write(json.dumps(reply).encode())
    def log_message(self, *args): pass

server = HTTPServer(("127.0.0.1", 0), StandIn)
threading.Thread(target=server.serve_forever, daemon=True).start()
base = f"http://127.0.0.1:{server.server_port}"

key = {"clientid": "demo", "clientsecret": "demo", "url": base}   # in real life: from the service key, never in code
token = get_token(key)
print("token received:", bool(token))
print("trigger HTTP status:", start_process(base + "/trigger", token, {"purchaseOrder": "4500001234", "risk": "high"}))
try:
    start_process(base + "/trigger", token, {"attachment": "x" * 70_000})
except ValueError as error:
    print("refused:", error)
server.shutdown()
```

Output:

```text
token received: True
trigger HTTP status: 202
refused: payload 70018 bytes is over the 64 KB trigger limit: send IDs, not documents
```

✅ *Verified: run with Python 3.12 against the local stand-ins; output as shown (details at the end).*

- The input fields (`purchaseOrder`, `risk`) are examples: the real JSON comes from the sample in your API trigger's definition.
- SAP's detailed API reference sits on the SAP Business Accelerator Hub behind a sign-in; the response a real trigger returns was not checked here.

> [!CAUTION]
> **🔒 Client credentials are a technical user.** A process started this way runs without the business user's identity. Use it for system-to-system triggers; when a person's approval or permissions matter, use a flow that carries the user (SAP Help lists OAuth authorization code and SAML bearer assertion).

## 2.5 Joule Studio from the code side

**Two paths, one result** (SAP Help, Joule Studio)
- **Web UI** (Joule Studio inside Joule Work) for business users and citizen developers; **pro-code** (the `jl` CLI with an AI coding agent) for professional developers.
- Both follow the same six steps (intent, requirements, specification, solution, testing, deployment), "produce the same artifacts" and deploy to the same managed runtime.

| | Web UI | Pro-code (`jl` CLI) |
|---|---|---|
| Where | Browser | Terminal and IDE |
| You describe intent to | The Joule chat | Your AI coding agent (or plain CLI commands) |
| CI/CD | Limited | Full |
| What you can build | Agents | Agents, plus MCP servers, frontend apps, plugins, domain model extensions |
| Skip the questions | *Quick Create* | Add "Fast track." to the prompt |

**Setting up the pro-code path** (SAP Help, *Pro-Code Setup*)

```bash
npm install -g @sap/joule-studio-cli      # Node.js 24 or later; replaces the retired early-adopter package
jl v                                      # check the version (the package also has `joule` for the classic edition)
jl login "<sign-in URL>"                  # from Joule Studio: user icon > Settings > Develop > CLI Authentication Setup
mkdir my-solution && cd my-solution
jl init claude                            # or: opencode, cline, copilot; fetches SAP's skills and MCP config
jl mcp tools <server>                     # list an MCP server's tools; `jl mcp call` runs one
# Without an AI coding agent (no AI-driven discovery):
jl solution create --name my-solution && jl asset create agent --name my-agent
jl solution validate && jl solution build && jl solution deploy ./build/my-solution-1.0.0.zip
```

*Not run: there is no Joule Studio landscape here.*

**What a generated agent looks like**
- A **solution** is a folder with `solution.yaml` (`apiVersion: solution.sap/v1`, `kind: Solution`, a DNS-style name of 1 to 63 characters, a version, and its assets) and an `assets/` folder.
- An **agent** has two files:
  - `main.py`: the agent card (name, description, version, URL), its skills, and the A2A server. Only inbound A2A is supported: Joule calls the agent.
  - `agent.py`: the system prompt and a LangGraph state machine for the conversation.
- **No direct database access:** agents reach SAP systems only through MCP tools via the Agent Gateway, and Joule discovers deployed agents automatically.
- **Defaults shown on SAP's agent page:**
  - model `sap/anthropic--claude-4.5-sonnet` at temperature 0
  - a circuit breaker after 3 failures
  - a one-hour conversation thread
  - a smaller model for summarising long conversations
  - *evaluation scenarios* that check answers, rule compliance and tool calls

**Bringing your own agent** (Joule development guide)
- Code-based agents built with any framework are called by Joule over **A2A 0.3.0** (`message/send`), from a skill's dialog function (`type: agent-request`), from DTA schema version 3.28.0.
- Text messages only; a synchronous reply must arrive within **60 seconds**; longer work uses push notifications to Joule, which needs an IAS App2App trust.
- Joule does not validate the agent's reply: that is your code's job.

**Five meanings of "skill"**

| Where | A "skill" is |
|---|---|
| Joule Studio CLI | A slash command SAP's backend gives your coding agent (`/intent`, `/spec`) for one phase; don't edit them |
| An agent's card (`main.py`) | A capability the agent declares, for example "retrieve invoice data" |
| An agent's configuration | Reusable pre-built behaviour attached to an agent, next to MCP servers and documents |
| Joule Studio classic | A deterministic, single-task Joule capability that calls APIs through SAP Build actions |
| Joule Work | A `SKILL.md` folder (the open Agent Skills standard) of instructions Joule uses in agentic thinking mode; sandboxed, with no outbound calls |

## 2.6 SAP's TechEd 2026 hand-over, step by step

SAP showed the hand-over live (*From Low-Code to Pro-Code with Joule Studio*):

```mermaid
sequenceDiagram
    participant BU as Business user
    participant JS as Joule Studio (web)
    participant GH as GitHub
    participant DEV as Developer (VS Code)
    participant CA as Coding agent + jl
    BU->>JS: Describe the agent, no code written
    JS->>GH: Push the generated project
    DEV->>GH: Clone it
    DEV->>CA: jl init claude, jl mcp tools
    CA->>CA: Read intent, PRD and code first
    CA-->>DEV: Supervisor agent (A2A), MCP to live data, UI5 dashboard, mobile app
```

- The code added a second agent talking over A2A, an OAuth-secured MCP connection to live SAP data through Integration Suite, several AI Core models, and a SAPUI5 dashboard with a mobile web app.
- SAP quoted about 7,500 lines, nearly all written by the coding agent, in about seven hours.

> [!TIP]
> **What the demo teaches:** the low-code part produced one working agent. Everything that turned it into an application (a second agent, secure live data, a UI, sign-on, model choice) was code, and exactly the pro-code-only asset types in the table in 2.5.

## 2.7 What it costs

**SAP Build** (sap.com, US list prices, December 2026)

| Plan | Price | Includes |
|---|---|---|
| Base user | USD 3.45 per active user per month | Workspaces, web and mobile apps, approving workflow tasks; 1,000 API calls and 100 MB per month |
| Premium user | USD 8.06 per active user (501–1,000 users; lower with volume) | Base plus process monitoring, attended RPA bots, workspace design; 5,000 API calls, 500 MB |
| Developer | USD 46.00 per developer per month | Premium plus Joule for developers, Joule Studio, low-code and code-first tools |
| Runtime | USD 1.15 per capacity unit per month | Cloud Foundry, Kyma, ABAP environment, transport management, CI/CD |

- Contracts run 3 to 36 months. Partners get a free tier and non-productive editions; SAP gives no figures for those on the page.

**SAP Build Process Automation** (SAP Discovery Center, EUR)
- **Free plan:** 150 jobs a month (a job is one run of a deployed project) and 20 projects; community support only.
  - Also subscribe to the *standard* entitlement, at no extra cost, to use all capabilities.
- **Paid:** a standard user from EUR 1.70 a month (falling with volume), an advanced user EUR 14.00, unattended automation from EUR 500 per connection. Pay-as-you-go is 30% higher.

**The new Joule Studio** (SAP press release, 27 Oct 2026)
- Priced on runtime use, not per user (SAP Learning).
- For select customers, deploying and running custom agents on SAP's managed runtime is free through December 2026; design-time tools stay free within fair use.

> [!IMPORTANT]
> **🏭 In production**
> - Licence the *developer* edition only for builders; most business users need base or premium. The difference is more than tenfold per head.
> - Count API calls: process users include 1,000 or 5,000 calls a month, and an agent that polls a process can use that up fast.
> - Free plans are for learning: no live processes, short data retention, no SLA.
>
> *Added by Claude*

## 2.8 When to stay low-code and when to write code

| Signal | Stay low-code | Write code |
|---|---|---|
| Logic | Fixed steps, forms, approvals, decision tables | Anything over 150 ms or 10,000 characters of script, or needing libraries |
| Data | Small records, IDs | More than 100 KB per process or 64 KB per trigger; files and documents |
| APIs | Existing APIs with simple OpenAPI 3.0 specs | New APIs; OpenAPI 3.1; multipart; batch calls |
| Speed | Minutes are fine | Users wait for an answer: no latency guarantee in workflows |
| AI | One Joule agent with standard tools (web UI) | MCP servers, several agents, your own models, front ends (pro-code only) |
| Ownership | A business team maintains it | A development team, with Git, tests and full CI/CD |

- **Most real solutions are both:** the business team owns the process, the forms and the rules; developers own the APIs, the agents and the integrations.

## 2.9 Added by Claude, not from the sources

- **Read generated code before you own it.** When Joule Studio hands you a repository, read the intent, the PRD and the tests before changing anything.
- **Treat an OpenAPI spec as a product.** Business users will build on it for years; version it, keep it at 3.0, and give every operation a clear `operationId`.
- **Watch SAP's product status pages.** Within one year SAP Build Apps was deprecated and a new Joule Studio appeared. Check status before you recommend a tool to a customer.

## 2.10 Interview corner

**What interviewers listen for:** current product status, concrete limits where low-code stops, and what a developer builds for business users.

### 🟢 Basic

<details class="qa"><summary>What is the difference between low-code and pro-code at SAP?</summary>

- Low-code: citizen developers build visually, for example processes in SAP Build Process Automation or agents in the Joule Studio web UI.
- Pro-code: developers write and own code in SAP Build Code, ABAP Development Tools, Python, or the Joule Studio CLI.
- SAP Build covers both, and SAP calls the mix fusion team development.
- *Stronger answer:* name a concrete limit where code takes over, for example 150 ms script tasks or 100 KB workflow context.

</details>

<details class="qa"><summary>What happened to SAP Build Apps?</summary>

- Deprecated as a standalone product on 23 Mar 2026; new projects use SAP Build, which includes its features.
- Existing contracts keep running until they end; the free editions ended on 30 Sep 2026.
- SAP offers a best-effort UI conversion to React or SAPUI5; backend data moves to CAP by CSV.
- *Stronger answer:* advise checking the contract end date and planning the migration early.

</details>

### 🟡 Intermediate

<details class="qa"><summary>A business user wants to add your API to a process as an action, and it fails. What do you check?</summary>

- The spec version: OpenAPI 3.1 is not supported; use 3.0.x.
- Multipart bodies or OData `$batch`: not supported.
- External `$ref` fragments, `Any` types, or several success responses.
- *Stronger answer:* add a check like `action_ready.py` to the API's build, so a broken spec never reaches business users.

</details>

<details class="qa"><summary>Web UI or CLI in the new Joule Studio: what is the difference?</summary>

- Same six steps, same artifacts, same runtime.
- The CLI gives full CI/CD and asset types the UI doesn't expose: MCP servers, front ends, plugins, domain model extensions.
- The CLI works through an AI coding agent with SAP's skills and MCP tools.
- *Stronger answer:* agree with the business user which parts they keep editing in the web UI, so Git stays the single source of truth.

</details>

### 🔴 Senior

<details class="qa"><summary>A customer wants "everything low-code". When do you push back?</summary>

- When data, timing or logic exceed the limits: large payloads, instant answers, heavy scripts, libraries.
- When several agents, own MCP servers, custom front ends or full CI/CD are needed.
- When a development team, not the business, will run and support it.
- *Stronger answer:* propose a fusion split with clear ownership, one Git repository, one transport path, and licences sized per role.

</details>

> [!TIP]
> **🧩 Design question:** Purchasing wants risky purchase orders flagged, approved by a manager, and shown on a dashboard. Which parts do business users build in SAP Build, which do you build in code, and how do they connect (actions, triggers, MCP, A2A)?

## Cheat sheet

| Need | Tool | Who |
|---|---|---|
| Workflow, form, approval, rule | SAP Build Process Automation | Citizen developer |
| New low-code app | SAP Build (not standalone Build Apps) | Citizen developer |
| CAP, SAPUI5, Fiori, mobile app | SAP Build Code / Business Application Studio | Developer |
| ABAP Cloud, RAP | ABAP Development Tools | ABAP developer |
| New Joule agent | New Joule Studio (web UI or `jl` CLI) | Business user, then developer |
| Your own agent in Joule | Bring your own agent over A2A | Developer |
| API for business users | OpenAPI 3.0 spec → SAP Build action | Developer |
| API for agents | MCP server (Joule Studio asset or Integration Suite) | Developer |

## Recap

- SAP Build is SAP's no-code to pro-code umbrella; fusion teams mix the roles.
- In December 2026: SAP Build Apps is deprecated as a standalone product; new agent work goes to the new Joule Studio; SAP Build stays.
- Low-code stops at hard limits: 100 KB process context, 150 ms scripts, 64 KB triggers, 4-minute action calls, OpenAPI 3.0 only.
- The developer's job is to build what low-code consumes: clean APIs, destinations, MCP servers, agents.
- The new Joule Studio's web and CLI paths share one workflow and runtime; only the CLI builds MCP servers, front ends and plugins.

## Practice

1. Run `action_ready.py` on an OpenAPI file from a project you know. Fix what it reports.
2. Change `start_process.py` to send a 10 KB payload, then a 70 KB one. What should your app do in the second case?
3. Take one ECC process you know (a purchase requisition approval). Split it into low-code and pro-code parts using the table in 2.8.
4. Answer the design question, naming every connection.

## How this chapter was checked

- **Rewritten on 17 Dec 2026, at your request** ("deep research, the best"). It replaces the version published the same day. Section numbers changed; the master rows were updated.
- **Read in full on 17 Dec 2026:**
  - SAP Help: *What Is SAP Build Apps?*, *SAP Build Apps – The Path Forward*, and the deprecation entries in *What's New for SAP Build Apps* (first 10 of 66 entries)
  - SAP Help: SAP Build Code *Feature Scope Description* (PDF, 10 pages, 1 Dec 2025)
  - SAP Learning: *SAP Build Code* product page; lessons *Exploring Development Tools* and *Analyzing SAP Build Capabilities*
  - SAP Help, Process Automation:
    - *Quotas, Restrictions, and Limits*, with its quotas, restrictions and limits pages
    - *Technical Constraints*; *Create and Configure a Script Task* with *Scripting Restrictions*
    - *Using SAP Build Process Automation APIs*, with three linked pages on API triggers and service keys
  - SAP Help, SAP Build *Quotas, Restrictions and Limits* (actions)
  - SAP Help, Joule Studio:
    - *Glossary*, *Agents*, the agent artifact page, *Pro-Code Setup*, *AI Coding Agent*, *Solution Structure*
    - the Joule development guide's *Code-Based Agents*; classic *Create AI Capabilities*; Joule Work *Skills* with its child pages
  - sap.com *SAP Build Plans and Pricing*; SAP Discovery Center, SAP Build Process Automation service plans
- **Earlier sources reused:** the SAP Build learning page and the course *Experiencing End-To-End SAP Build* (4 lessons); the SAP press release of 27 Oct 2026; the TechEd 2026 videos; chapter 1's job-ad counts.
- **Not read:** the API reference on SAP Business Accelerator Hub (sign-in required), so the real trigger's response was not checked.
- **Run with Python 3.12:** `action_ready.py`, and `start_process.py` against local stand-in servers; outputs as shown.
- **Not run:** the `jl` commands (no Joule Studio landscape here).
- **Dates to watch:** SAP's limits pages show no dates; the course *Experiencing End-To-End SAP Build* expires on 31 Dec 2026; the new Joule Studio rolls out in phases by region.

## Sources and further reading

**Products and status**
- SAP Help, *What Is SAP Build Apps?*: https://help.sap.com/docs/build-apps/service-guide/what-is-sap-build-apps
- SAP Help, *SAP Build Code Feature Scope Description* (PDF): https://help.sap.com/doc/a3a8555189a0481fb69c68f60142fa10/SHIP/en-US/FSD_EN.pdf
- SAP Learning, *SAP Build Code*: https://learning.sap.com/products/sap-build-code
- SAP Learning, lesson *Exploring Development Tools*: https://learning.sap.com/courses/exploring-sap-business-ai-platform-architecture/exploring-development-tools_d34f92af-d33e-4cc0-92a3-3d4122dc1b5a
- SAP Learning, lesson *Analyzing SAP Build Capabilities*: https://learning.sap.com/courses/exploring-sap-platform-capabilities/analyzing-low-code-no-code-with-sap-build_d37ecd7f-f50e-4926-8a45-a1de9b17b89c
- SAP Learning, *SAP Build*: https://learning.sap.com/products/sap-build
- SAP Learning, *Experiencing End-To-End SAP Build*: https://learning.sap.com/courses/experiencing-end-to-end-sap-build

**Limits and APIs**
- SAP Help, Process Automation *Quotas, Restrictions, and Limits*: https://help.sap.com/docs/build-process-automation/sap-build-process-automation/quotas-restrictions-and-limits
- SAP Help, *Technical Constraints*: https://help.sap.com/docs/build-process-automation/sap-build-process-automation/technical-constraints-528f9bcc9ee8418eb770ccee7d03244b
- SAP Help, *Create and Configure a Script Task*: https://help.sap.com/docs/build-process-automation/sap-build-process-automation/create-and-configure-script-task
- SAP Help, SAP Build *Quotas, Restrictions and Limits* (actions): https://help.sap.com/docs/build-service/build-service-guide/quotas-restrictions-and-limits
- SAP Help, *Using SAP Build Process Automation APIs*: https://help.sap.com/docs/build-process-automation/sap-build-process-automation/using-sap-build-process-automation-apis

**Joule Studio and skills**
- SAP Help, Joule Studio *Glossary*: https://help.sap.com/docs/joule-studio/joule-studio/key-concepts
- SAP Help, Joule Studio *Agents*: https://help.sap.com/docs/joule-studio/joule-studio/agents
- SAP Help, Joule Studio *Pro-Code Setup*: https://help.sap.com/docs/joule-studio/joule-studio/pro-code-setup
- SAP Help, *Code-Based Agents (Bring Your Own Agent)*: https://help.sap.com/docs/joule/joule-development-guide-ba88d1ec6a1b442098863d577c19b0c0/code-based-agents-bring-your-own-agent
- SAP Help, Joule Studio classic *Create AI Capabilities*: https://help.sap.com/docs/joule-studio-classic/joule-studio-classic-edition/create-ai-capabilities
- SAP Help, Joule Work *Skills*: https://help.sap.com/docs/joule-work/services/skills

**Cost**
- SAP, *SAP Build Plans and Pricing*: https://www.sap.com/products/technology-platform/build/pricing.html
- SAP Discovery Center, *SAP Build Process Automation*, service plans: https://discovery-center.cloud.sap/serviceCatalog/sap-build-process-automation?tab=service_plan&region=all
- SAP press release (PR Newswire), *SAP Empowers AI Developers…* (27 Oct 2026): https://www.prnewswire.com/news-releases/sap-empowers-ai-developers-to-build-what-matters-and-turn-intent-into-autonomous-execution-302920376.html

**Videos**
- SAP TechEd 2026 (YouTube), *From Low-Code to Pro-Code with Joule Studio*: https://www.youtube.com/watch?v=hwDTcYH2pGw
- SAP TechEd 2026 (YouTube), *Developer Keynote Highlights*: https://www.youtube.com/watch?v=X6T4IntG5do

**Watch**
- *From Low-Code to Pro-Code with Joule Studio* (7 min): the hand-over in 2.6, live.

Previous: [The SAP GenAI developer role](sap-genai-developer-role.md) · Next: [Clean core and extension options](clean-core-extension-options.md)
