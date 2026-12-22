# SAP AI Core and AI Launchpad from a developer's view

*How SAP's AI runtime is organised, how your Python code gets in, how resource groups and secrets separate work, how a model deployment lives and dies, and what AI Launchpad adds on top.*

## 6.1 Two products, one platform

- **SAP AI Core** is the runtime: it stores, runs and serves AI assets on SAP BTP, the same way on any hyperscaler (SAP's AIG00 course).
- **SAP AI Launchpad** is the user interface: a multitenant SaaS application that manages AI scenarios across one or more runtimes.
  - It is a **separate subscription**. SAP Help: the runtimes are not included in it.
- **The AI API** is the standard lifecycle API between them. AI Core implements it; other runtimes need an adapter.
- **The generative AI hub** lives inside AI Core (extended plan). Model access and orchestration are AI Core objects like any other (6.2).
- **Under the hood** (SAP Help, *Multitenancy*):
  - every tenant and every resource group is a Kubernetes namespace
  - workloads run in a sandbox, and only TCP is supported

```mermaid
flowchart LR
    PY["Your Python code"] -- "REST + token" --> API
    LP["SAP AI Launchpad<br/>(SaaS, own subscription)"] -- "connection =<br/>service key" --> API
    API["AI API<br/>/v2/admin and /v2/lm"] --> T["AI Core tenant<br/>(templates, scenarios)"]
    T --> RG1["Resource group A<br/>configurations, deployments,<br/>executions, artifacts, secrets"]
    T --> RG2["Resource group B"]
    GIT["Git repository<br/>(templates)"] -.-> T
    DOCK["Docker registry<br/>(images)"] -.-> T
    OBJ["Object store<br/>(data, models)"] -.-> RG1
```

- **This chapter is the platform:** access, organisation, lifecycle, administration. Calling models with the SDK is chapter 7, orchestration chapter 8, and your own models chapter 15.

## 6.2 The building blocks

AI Core has its own vocabulary. Learn it once: AI Launchpad, the API and the SDK all use it.

| Term | What it is | Scope |
|---|---|---|
| **Scenario** | A group of executables for one AI use case; versioned | Tenant |
| **Executable** | A reusable template (yours from Git, or SAP's). Two kinds: **workflow** (runs once) and **serving** (runs until stopped). The app calls them "templates" | Tenant |
| **Configuration** | The parameters and artifact references for one executable. Required before any run; one executable can have many | Resource group |
| **Execution** | One run of a workflow executable, such as training or batch inference; can log metrics | Resource group |
| **Deployment** | A running serving executable: a model server with a **deployment URL** | Resource group |
| **Artifact** | Anything a run reads or writes: datasets, models, result sets | Resource group |
| **Resource group** | A workspace for one use case: everything it runs is kept apart from other groups | Tenant |

```mermaid
flowchart LR
    S["Scenario"] --> EW["Workflow executable"] & ES["Serving executable"]
    EW --> C1["Configuration<br/>(parameters, input artifacts)"] --> X["Execution<br/>(a run)"] --> A["Output artifact<br/>(e.g. a trained model)"]
    ES --> C2["Configuration"] --> D["Deployment"] --> U["Deployment URL<br/>(inference)"]
    A -. "input artifact" .-> C2
```

**The generative AI hub uses the same objects.** SAP ships two global scenarios:

| You want | Scenario | Executable | Configuration parameters |
|---|---|---|---|
| A model deployment | `foundation-models` | the provider route, e.g. `azure-openai`, `aws-bedrock`, `gcp-vertexai`, `aicore-mistralai` (chapter 5) | `modelName`, `modelVersion` |
| An orchestration deployment | `orchestration` | `orchestration` | none |

**What is shared and what is not** (SAP Help, *Scope of Resources*):

| Tenant level, shared by all resource groups | Per resource group, never shared |
|---|---|
| Scenarios, workflow and serving templates (executables) | Configurations, executions, deployments, artifacts |
| Docker registry secrets | Object store secrets |
| Authentication: the token from the service key | Generic secrets created for that group |

> [!WARNING]
> **⚠️ "Shared" includes templates**
> - A template synced from Git is visible to every resource group in the tenant.
> - Keep team-specific values in configurations and secrets, not in templates.

## 6.3 Plans, regions and what the platform costs

| | **Standard** | **Extended** |
|---|---|---|
| For | Production AI without generative AI | Standard plus the generative AI hub (pretrained generative and tabular models) |
| Pricing (SAP Help) | Pay per resource plus a baseline charge | Pay per resource plus model and token usage |
| Account | Enterprise | Enterprise |
| Resource groups | Several, with quota | Several, with quota |

- **Change of plan:** Standard to Extended is possible. There is no way back down.
  - SAP Help also warns that after deleting a standard or extended instance, you cannot create a new standard plan instance.
- **Free access:** SAP's current pages document only Standard and Extended.
  - The setup tutorial still mentions Free Tier limits, and SAP Help links a 30-day trial.
  - Check the Discovery Center before planning on free access.
- **Price of a capacity unit** (SAP Discovery Center, Dec 2026, same for both plans):

| Commercial model | Price per capacity unit |
|---|---|
| CPEA, SAP BTPEA | EUR 1.04 |
| Pay-As-You-Go | EUR 1.35 |

- **Tie-in with chapter 5:** SAP's worked example came to 418.55 CU a month. At EUR 1.04 that is about **EUR 435 a month**; on Pay-As-You-Go about EUR 565.
- **Regions:** 19 on the Discovery Center, across AWS, Azure, Google Cloud and SAP's own infrastructure.
  - Google Cloud India (Mumbai) is one of them.
  - Model availability still differs by region (chapter 5).
- **Quotas** (SAP Help):
  - at most **50 resource groups** per tenant
  - a default quota of deployments, and of replicas per deployment
  - at most **five tenant-wide generic secrets**
  - executions are queued beyond about 50 pods
  - raise a quota with an SAP ticket on component **CA-ML-AIC**, titled "Request to Increase Quota"
- **Resource plans** (machine sizes for your own training and serving, chapter 15) range from `starter` (1 CPU, 3 GB) to GPU plans such as `infer.l` (1 T4 GPU). List them with `GET /v2/admin/resources/instanceTypes`.

## 6.4 Getting in from code: service key, token, headers

**Step 1: a service key.** In the BTP cockpit: your AI Core instance → *Service Keys* → *Create*. The key holds:

| Field | Used for |
|---|---|
| `clientid`, `clientsecret` | Getting a token |
| `url` | The token service (XSUAA): token URL is `url` + `/oauth/token` |
| `serviceurls.AI_API_URL` | The API's base address |
| `identityzone`, `identityzoneid` | Your tenant |
| `appname` | Instance details, if service-instance isolation is used |

- **X.509 instead of a secret:** create the key with `{"xsuaa": {"credential-type": "x509", "x509": {"key-length": 2048, "validity": 7, "validity-type": "DAYS"}}}`.
  - You then get `certificate`, `key` and `certurl` instead of a client secret. The default is 2048 bits, valid for 7 days.

**Step 2: a token** (OAuth client credentials):

```text
POST {url}/oauth/token
Content-Type: application/x-www-form-urlencoded
grant_type=client_credentials&client_id={clientid}&client_secret={clientsecret}

→ {"access_token": "ey...", "expires_in": 7199, "token_type": "bearer", ...}
```

- SAP's example shows `expires_in` 7199 seconds, about two hours. SAP Help only says the token "is valid for a limited time", so read `expires_in` and don't hard-code a lifetime.

**Step 3: call the API**

| Path | For |
|---|---|
| `{AI_API_URL}/v2/admin/...` | Administration: resource groups, secrets, repositories, applications |
| `{AI_API_URL}/v2/lm/...` | Lifecycle: scenarios, configurations, executions, deployments |
| the `deploymentUrl` | Inference: calling the deployed model (chapters 7 and 8) |

| Header | When |
|---|---|
| `Authorization: Bearer <token>` | Always |
| `AI-Resource-Group: <id>` | Every resource-group call: everything under `/v2/lm`, plus object store and generic secrets |
| `AI-Tenant-Scope: true` | Tenant-level generic secrets (6.6) |

**The same values for SAP's SDKs.** SAP's Python SDKs read five settings; the generative AI hub SDK documents them as environment variables:

| Service key | Variable | Note |
|---|---|---|
| `clientid` | `AICORE_CLIENT_ID` | |
| `clientsecret` | `AICORE_CLIENT_SECRET` | |
| `url` | `AICORE_AUTH_URL` | add `/oauth/token` |
| `serviceurls.AI_API_URL` | `AICORE_BASE_URL` | add `/v2` |
| – | `AICORE_RESOURCE_GROUP` | your resource group |

- The same values can sit in a **profile file**, `~/.aicore/config.json`. `AICORE_HOME`, `AICORE_PROFILE` and `AICORE_CONFIG` choose another file; `aicore configure --help` generates one.
- The core SDK's order of precedence:
  1. keyword arguments in code
  2. the `AICORE_SERVICE_KEY` variable
  3. other environment variables
  4. the profile file
  5. `VCAP_SERVICES` (a bound service on Cloud Foundry)
- **The suffixes matter.** SAP's tutorial: on "RBAC: Access Denied", check the token and the `/v2` suffix.

**A small REST client.** It gets a token once and reuses it until shortly before expiry, adds the right headers, and checks resource-group names before sending. Standard library only, so it runs anywhere:

```python
# aicore_rest.py: a small SAP AI Core REST client (token, headers, resource groups). Standard library only.
import json, os, re, time, urllib.error, urllib.parse, urllib.request

RG_ID = re.compile(r"^[A-Za-z0-9][A-Za-z0-9.-]{1,251}[A-Za-z0-9]$")   # SAP Help: 3 to 253 characters

class AICoreREST:
    def __init__(self, base_url, auth_url, client_id, client_secret, resource_group="default"):
        self.base_url, self.auth_url = base_url, auth_url             # same five values as SAP's SDKs
        self.client = (client_id, client_secret)
        self.resource_group = resource_group
        self._token, self._expires, self.token_requests = None, 0.0, 0

    @classmethod
    def from_service_key(cls, key: dict, resource_group="default"):
        return cls(key["serviceurls"]["AI_API_URL"] + "/v2", key["url"] + "/oauth/token",
                   key["clientid"], key["clientsecret"], resource_group)

    @classmethod
    def from_env(cls):                                                 # the AICORE_* names SAP's SDK reads
        e = os.environ
        return cls(e["AICORE_BASE_URL"], e["AICORE_AUTH_URL"], e["AICORE_CLIENT_ID"],
                   e["AICORE_CLIENT_SECRET"], e.get("AICORE_RESOURCE_GROUP", "default"))

    def token(self) -> str:
        if self._token is None or time.time() > self._expires - 300:   # reuse; refresh 5 minutes early
            form = urllib.parse.urlencode({"grant_type": "client_credentials",
                                           "client_id": self.client[0], "client_secret": self.client[1]})
            req = urllib.request.Request(self.auth_url, data=form.encode(),
                                         headers={"Content-Type": "application/x-www-form-urlencoded"})
            with urllib.request.urlopen(req) as resp:
                reply = json.load(resp)
            self._token, self._expires = reply["access_token"], time.time() + reply["expires_in"]
            self.token_requests += 1
        return self._token

    def call(self, method: str, path: str, body: dict | None = None, resource_group: str | None = None):
        headers = {"Authorization": f"Bearer {self.token()}", "Content-Type": "application/json"}
        if path.startswith("/lm/") or resource_group:                  # scoped calls name their group
            headers["AI-Resource-Group"] = resource_group or self.resource_group
        data = json.dumps(body).encode() if body is not None else None
        req = urllib.request.Request(self.base_url + path, data=data, method=method, headers=headers)
        try:
            with urllib.request.urlopen(req) as resp:
                return resp.status, json.loads(resp.read() or b"{}")
        except urllib.error.HTTPError as err:                            # 4xx/5xx: return, don't crash
            return err.code, json.loads(err.read() or b"{}")

    def create_resource_group(self, rg_id: str, labels: dict | None = None):
        if not RG_ID.match(rg_id):
            raise ValueError(f"{rg_id!r}: use 3-253 letters, digits, '.' or '-', "
                             "starting and ending with a letter or digit")
        body = {"resourceGroupId": rg_id}
        if labels:
            body["labels"] = [{"key": k, "value": v} for k, v in labels.items()]
        return self.call("POST", "/admin/resourceGroups", body)
```

- `from_env()` reads the same `AICORE_*` variables as SAP's SDKs, so one configuration serves both.
- Errors come back as `(status, body)` rather than exceptions: AI Core's error bodies explain the problem, so read them.
- It is used in 6.5 and 6.7; it is not a replacement for SAP's SDK (6.7).

> [!CAUTION]
> **🔒 A service key opens the whole tenant**
> - Authentication is at tenant level (SAP Help, *Scope of Resources*): whoever holds the token can call every resource group.
> - AI Launchpad's roles (6.8) limit people in the app, but they do nothing against someone holding the key.
> - Never put a key in code, notebooks or Git. Use environment variables, a profile file outside the project, or a service binding (`VCAP_SERVICES`) on BTP.
> - Prefer X.509 keys with a short validity. When a key may have leaked, delete it and create a new one.

## 6.5 Resource groups

- **What it is:** SAP's AIG00 calls it "a virtual folder" for one use case.
  - Configurations, executions, deployments, artifacts and their secrets stay inside it.
  - Templates and scenarios are shared (6.2).
- **The `default` group** is created when the tenant is onboarded. It can't be deleted.
- **Limit:** 50 per tenant.
- **Create** with `POST /v2/admin/resourceGroups` and `{"resourceGroupId": "<id>"}`.
  - The answer is **202**: accepted, and created shortly after.
  - Edit with `PATCH`, remove with `DELETE` on `/v2/admin/resourceGroups/<id>`.
- **ID rules:** 3 to 253 characters. Letters, digits, `.` and `-` are allowed, and the first and last character must be a letter or digit.
- **Labels** mark groups for SAP features. Grounding (chapter 11) needs `{"key": "ext.ai.sap.com/document-grounding", "value": "true"}`.
- **In AI Launchpad:** *SAP AI Core Administration* → *Resource Groups* → *Create*.
- **Shared resource group:** a special group, `shared`, for SAP's AI-content-as-a-service offering.
  - It runs only `foundation-models` deployments.
  - Tenants can't create, change or delete it.

**When to use more than one**

| Split by | Example | Why |
|---|---|---|
| Use case or team | `finance-invoice-ai`, `hr-skills-ai` | Separate deployments, configurations and secrets; clear cost and ownership |
| Customer, in a SaaS you build | one group per customer tenant | SAP's multitenancy pattern: each customer's runs and data apart |
| Feature needs | a grounding-labelled group | Some features read the group's labels |

- **One rule from chapter 5:** keep a use case's generative AI work together. SAP Help asks you to use the same resource group for its model and orchestration deployments.

> [!WARNING]
> **⚠️ Two traps**
> - **Launchpad overwrites:** SAP Help says that if the ID isn't unique, the new group and its details *overwrite* the existing one. Check the list first.
> - **A missing header:** SAP's pages disagree. One says `default` is used; another says you *must* set it. Always send `AI-Resource-Group`, so nothing lands in `default` by accident.

**Try the client** against a local stand-in, which plays the token service and the API:

```python
# try_aicore_rest.py: run aicore_rest.py against a local stand-in. Run: python try_aicore_rest.py
import json, threading
from http.server import BaseHTTPRequestHandler, HTTPServer
from aicore_rest import AICoreREST

groups, seen = ["default"], []
class StandIn(BaseHTTPRequestHandler):        # plays the token service and the AI API (simplified replies)
    def reply(self, status: int, body: dict):
        seen.append(f"{self.command:4} {self.path:26} AI-Resource-Group: {self.headers['AI-Resource-Group'] or '-'}")
        self.send_response(status); self.send_header("Content-Type", "application/json"); self.end_headers()
        self.wfile.write(json.dumps(body).encode())
    def do_POST(self):
        data = self.rfile.read(int(self.headers["Content-Length"]))
        if self.path == "/oauth/token":
            return self.reply(200, {"access_token": "t1", "token_type": "bearer", "expires_in": 7199})
        if self.headers["Authorization"] != "Bearer t1":
            return self.reply(401, {"error": "unauthorized"})
        groups.append(json.loads(data)["resourceGroupId"])
        self.reply(202, {"resourceGroupId": groups[-1]})
    def do_GET(self):
        if self.path == "/v2/admin/resourceGroups":
            return self.reply(200, {"count": len(groups), "resources": [{"resourceGroupId": g} for g in groups]})
        self.reply(200, {"count": 0, "resources": []})
    def log_message(self, *args): pass

server = HTTPServer(("127.0.0.1", 0), StandIn)
threading.Thread(target=server.serve_forever, daemon=True).start()
base = f"http://127.0.0.1:{server.server_port}"
key = {"clientid": "demo", "clientsecret": "demo", "url": base, "serviceurls": {"AI_API_URL": base}}

core = AICoreREST.from_service_key(key, "finance-invoice-ai")   # real code: AICoreREST.from_env()
status, _ = core.create_resource_group("finance-invoice-ai", {"ext.ai.sap.com/document-grounding": "true"})
print("create resource group ->", status)
status, listing = core.call("GET", "/admin/resourceGroups")
print("resource groups:", ", ".join(r["resourceGroupId"] for r in listing["resources"]))
for bad in ("Finance AI", "ai"):
    try:
        core.create_resource_group(bad)
    except ValueError as error:
        print("refused:", error)
core.call("GET", "/lm/deployments")
print("token requests for 3 API calls:", core.token_requests)
print("calls the stand-in received:")
print("\n".join("  " + line for line in seen))
server.shutdown()
```

```output
create resource group -> 202
resource groups: default, finance-invoice-ai
refused: 'Finance AI': use 3-253 letters, digits, '.' or '-', starting and ending with a letter or digit
refused: 'ai': use 3-253 letters, digits, '.' or '-', starting and ending with a letter or digit
token requests for 3 API calls: 1
calls the stand-in received:
  POST /oauth/token               AI-Resource-Group: -
  POST /v2/admin/resourceGroups   AI-Resource-Group: -
  GET  /v2/admin/resourceGroups   AI-Resource-Group: -
  GET  /v2/lm/deployments         AI-Resource-Group: finance-invoice-ai
```

✅ *Verified: run with Python 3.12 against the local stand-in; output as shown (details at the end).*

- **One token for three calls:** the client reuses it.
- **Only the lifecycle call carries the resource-group header.** Admin calls on resource groups don't need it.
- **Bad IDs are refused before anything is sent.**
- The stand-in's replies are simplified. SAP Help documents the 202 for creation, but no response body.

## 6.6 Secrets

AI Core stores credentials as secrets that templates reference, so templates and code never hold them.

| Secret | For | Scope | Endpoint |
|---|---|---|---|
| **Object store** | Reading training data and writing models: S3, Azure, GCS, OSS, SAP HANA Cloud data lake | Resource group | `/v2/admin/objectStoreSecrets` |
| **Docker registry** | Pulling your images for training and serving | Tenant | `/v2/admin/dockerRegistrySecrets` |
| **Generic** | Anything else your code needs: an S/4HANA user, a third-party API key | Resource group or tenant (headers decide) | `/v2/admin/secrets` |

- **Object store:** a secret named **`default`** is required for training outputs, or the pipeline fails. Other names work for inputs only.
- **Docker registry:**
  - the registry must be reachable from the internet, not behind a VPN
  - templates name the secret under `imagePullSecrets`
- **Generic secrets:**
  - values are **base64-encoded**
  - `GET` returns names, dates and labels, never the values
  - templates read them as environment variables or mounted files
- **Rotation:** for tenant-wide secrets, SAP advises mounting them as files and watching for changes, rather than keeping a copy in memory.
- **Same name, two scopes:** a resource-group secret with the same name as a tenant-level one temporarily overrides it, until the system restores the tenant one. Use distinct names.
- **Key names:** reading all keys at once (`envFrom`) fails when a key contains a hyphen. Use underscores or plain words.

```python
# secret_body.py: build a generic-secret request and choose its scope. Run: python secret_body.py
import base64, json

def generic_secret(name: str, values: dict) -> dict:
    return {"name": name, "data": {k: base64.b64encode(v.encode()).decode() for k, v in values.items()}}

SCOPES = {                                   # SAP Help: the headers decide where the secret lives
    "one resource group": lambda rg: {"AI-Resource-Group": rg},
    "main tenant": lambda rg: {"AI-Tenant-Scope": "true"},
    "every resource group": lambda rg: {"AI-Tenant-Scope": "true", "AI-Resource-Group": "*"},
}

body = generic_secret("s4-odata-user", {"username": "demo-user", "password": "not-a-real-password"})
print("POST /v2/admin/secrets")
print(json.dumps(body, indent=2))
for scope, headers in SCOPES.items():
    print(f"{scope:21} -> {headers('finance-invoice-ai')}")
print("base64 hides nothing:", base64.b64decode(body["data"]["password"]).decode())
```

```output
POST /v2/admin/secrets
{
  "name": "s4-odata-user",
  "data": {
    "username": "ZGVtby11c2Vy",
    "password": "bm90LWEtcmVhbC1wYXNzd29yZA=="
  }
}
one resource group    -> {'AI-Resource-Group': 'finance-invoice-ai'}
main tenant           -> {'AI-Tenant-Scope': 'true'}
every resource group  -> {'AI-Tenant-Scope': 'true', 'AI-Resource-Group': '*'}
base64 hides nothing: not-a-real-password
```

✅ *Verified: run with Python 3.12; output as shown (details at the end).*

> [!CAUTION]
> **🔒 base64 is encoding, not encryption**
> - Anyone who sees the request body can read the value, as the last line shows.
> - Send it only over HTTPS to AI Core, never log the body, and never commit it.

## 6.7 The lifecycle from code

**A deployment's states.** The statuses come from SAP's pages; the arrows are a simplified reading of them:

```mermaid
stateDiagram-v2
    [*] --> UNKNOWN: POST /lm/deployments
    UNKNOWN --> PENDING
    PENDING --> RUNNING: deploymentUrl filled in
    PENDING --> DEAD: failed to start
    RUNNING --> STOPPED: PATCH targetStatus STOPPED
    RUNNING --> DEAD: crashed
    STOPPED --> DELETED: DELETE
    DEAD --> DELETED: DELETE
    DELETED --> [*]
```

**Deploying a model** (SAP Help, *Create a Deployment* for generative AI):

1. `GET /v2/lm/scenarios` lists `foundation-models` when your plan is extended.
2. Create a **configuration**:

```json
{
  "name": "gpt-4o-mini-latest",
  "executableId": "azure-openai",
  "scenarioId": "foundation-models",
  "versionId": "0.0.1",
  "parameterBindings": [
    {"key": "modelName", "value": "gpt-4o-mini"},
    {"key": "modelVersion", "value": "latest"}
  ]
}
```

   - `versionId` is your own version reference. Model names and versions come from the discovery API (chapter 5).
3. `POST /v2/lm/deployments` with `{"configurationId": "<id>"}`. The answer has status `UNKNOWN` and an empty `deploymentUrl`.
4. `GET /v2/lm/deployments/<id>` until the status is `RUNNING`. The `deploymentUrl` is then filled in.

- For **orchestration**, the configuration is just `{"name": "orchestration-config", "executableId": "orchestration", "scenarioId": "orchestration"}`.

**The whole loop in code**, against a stand-in that needs a few polls to start:

```python
# deploy_lifecycle.py: configuration -> deployment -> RUNNING -> stop -> delete, against a stand-in. Run: python deploy_lifecycle.py
import json, threading, time
from http.server import BaseHTTPRequestHandler, HTTPServer
from aicore_rest import AICoreREST

def deploy_model(core, model, version="latest", executable="azure-openai", poll_s=0.0, max_polls=20):
    _, cfg = core.call("POST", "/lm/configurations", {
        "name": f"{model}-{version}", "executableId": executable, "scenarioId": "foundation-models",
        "versionId": "0.0.1",                                       # SAP Help: your own version reference
        "parameterBindings": [{"key": "modelName", "value": model}, {"key": "modelVersion", "value": version}]})
    _, dep = core.call("POST", "/lm/deployments", {"configurationId": cfg["id"], "ttl": "8h"})
    for _ in range(max_polls):                                      # status starts UNKNOWN, then PENDING
        _, d = core.call("GET", f"/lm/deployments/{dep['id']}")
        print(f"  status {d['status']:8} url {d['deploymentUrl'] or '-'}")
        if d["status"] == "RUNNING":
            return d
        if d["status"] in ("DEAD", "STOPPED"):
            raise RuntimeError(f"deployment {dep['id']} is {d['status']}: read its logs")
        time.sleep(poll_s)                                          # real code: 30-60 seconds
    raise TimeoutError("not RUNNING yet; check again later")

store = {}
class StandIn(BaseHTTPRequestHandler):       # simplified AI API: a deployment needs two polls to start
    def reply(self, status, body):
        self.send_response(status); self.send_header("Content-Type", "application/json"); self.end_headers()
        self.wfile.write(json.dumps(body).encode())
    def body(self):
        raw = self.rfile.read(int(self.headers.get("Content-Length", 0)))
        return {} if self.path == "/oauth/token" else json.loads(raw or b"{}")
    def do_POST(self):
        self.body()
        if self.path == "/oauth/token":
            return self.reply(200, {"access_token": "t1", "expires_in": 7199})
        if self.path.endswith("/configurations"):
            return self.reply(201, {"id": "cfg-1", "message": "Configuration created"})
        store["d-1"] = {"id": "d-1", "status": "UNKNOWN", "deploymentUrl": "", "polls": 0}
        self.reply(202, {"id": "d-1", "message": "Deployment created.", "status": "UNKNOWN", "deploymentUrl": ""})
    def do_GET(self):
        d = store[self.path.rsplit("/", 1)[1]]
        d["polls"] += 1
        if d["status"] in ("UNKNOWN", "PENDING"):
            d["status"] = "PENDING" if d["polls"] < 3 else "RUNNING"
            d["deploymentUrl"] = "https://<deploymentUrl>" if d["status"] == "RUNNING" else ""
        self.reply(200, {k: v for k, v in d.items() if k != "polls"})
    def do_PATCH(self):
        store["d-1"]["status"] = self.body()["targetStatus"]
        self.reply(202, {"id": "d-1", "message": "Deployment modification scheduled"})
    def do_DELETE(self):
        self.reply(202, {"id": "d-1", "message": "Deployment deletion scheduled", "targetStatus": "DELETED"})
    def log_message(self, *args): pass

server = HTTPServer(("127.0.0.1", 0), StandIn)
threading.Thread(target=server.serve_forever, daemon=True).start()
base = f"http://127.0.0.1:{server.server_port}"
core = AICoreREST(base + "/v2", base + "/oauth/token", "demo", "demo", "finance-invoice-ai")

d = deploy_model(core, "gpt-4o-mini")
print("call the model at:", d["deploymentUrl"])
_, r = core.call("PATCH", "/lm/deployments/d-1", {"targetStatus": "STOPPED"})   # stopped: no cost
print("stop:  ", r["message"])
_, r = core.call("DELETE", "/lm/deployments/d-1")
print("delete:", r["message"])
server.shutdown()
```

```output
  status PENDING  url -
  status PENDING  url -
  status RUNNING  url https://<deploymentUrl>
call the model at: https://<deploymentUrl>
stop:   Deployment modification scheduled
delete: Deployment deletion scheduled
```

✅ *Verified: run with Python 3.12 against the local stand-in; output as shown (details at the end).*

**What else the lifecycle API gives you**

| Need | Call | Notes (SAP Help) |
|---|---|---|
| Expire a test deployment | `"ttl": "8h"` when creating | Whole numbers with `m`, `h` or `d` (`4.5h` and `4h30m` are invalid); minimum 10 minutes; then stopped and deleted |
| Switch model version, keep the URL | `PATCH /lm/deployments/<id>` with a new `configurationId` | Callers keep the same URL; `latestRunningConfigurationId` lets you roll back |
| Stop paying | `PATCH` with `{"targetStatus": "STOPPED"}` | Only from running or pending; a stopped deployment costs nothing |
| Remove | `DELETE /lm/deployments/<id>` | Answer: "Deployment deletion scheduled" |
| One-off runs | `POST /lm/executions` with a configuration | Training and batch inference (chapter 15); stop before delete |
| Many at once | bulk stop or delete | Up to 100 executions or deployments (`GET /lm/meta` shows the capability) |

> [!WARNING]
> **⚠️ Delete rules differ across SAP's pages**
> - The generative AI pages: only stopped deployments can be deleted.
> - The predictive AI page: only running ones need stopping first.
> - Troubleshooting: delete a deployment stuck in `UNKNOWN` directly, because it can't be patched (error `01010076`).
> - Safe order: stop, wait for `STOPPED`, then delete; delete directly only when stuck in `UNKNOWN`.

**With SAP's SDK.** The SDK packages were renamed; the import paths and class names were not:

| Old package (unmaintained) | New package | Latest (PyPI) | Licence | What it covers |
|---|---|---|---|---|
| `ai-core-sdk` | **`sap-ai-sdk-core`** | 3.5.0, Oct 2026 | Apache-2.0 | All AI Core lifecycle and admin APIs: resource groups, secrets, Git, Docker, metrics |
| `ai-api-client-sdk` | **`sap-ai-sdk-base`** | 3.4.0, Mar 2026 | SAP Developer License | The plain AI API, for any runtime; no AI Core extras such as object store secrets |

- SAP's setup tutorial (updated Aug 2026) still installs the old names. Install the new ones.
- Calling the models themselves is not in the core SDK: that is `sap-ai-sdk-gen` (chapter 7).

```python
# pip install sap-ai-sdk-core; AI_API_URL, XSUAA_URL, CLIENT_ID and CLIENT_SECRET come from the service key
from ai_core_sdk.ai_core_v2_client import AICoreV2Client

client = AICoreV2Client(base_url=AI_API_URL + "/v2",          # SAP's tutorial: add /v2
                        auth_url=XSUAA_URL + "/oauth/token",  # and /oauth/token
                        client_id=CLIENT_ID, client_secret=CLIENT_SECRET,
                        resource_group="finance-invoice-ai")

client.resource_groups.create(resource_group_id="finance-invoice-ai")
for scenario in client.scenario.query().resources:
    print(scenario.id)
for executable in client.executable.query(scenario_id="foundation-models").resources:
    print(executable.id, executable.deployable)
print(dir(client))             # the tutorial's advice: list what the client offers
```

```output
foundation-models
orchestration
azure-openai True
aicore-mistralai True
aicore-sap True
['__class__', '__delattr__', ..., '__weakref__', 'applications', 'artifact', 'base_url', 'configuration', 'deployment', 'docker_registry_secrets', 'executable', 'execution', 'from_env', 'kpis', 'logger', 'meta', 'metrics', 'model', 'object_store_secrets', 'repositories', 'resource_groups', 'rest_client', 'scenario', 'secrets']
```

✅ *Verified: run with `sap-ai-sdk-core` 3.5.0 against a local stand-in for SAP AI Core, not a real tenant; its scenario and executable lists are scripted and shortened. The dunder names in the last line, between `__delattr__` and `__weakref__`, are cut (details at the end).*

- These calls are the ones shown on the two PyPI pages and in SAP's tutorial.
- SAP's public pages give no SDK example for creating, stopping or deleting deployments. Use `help()` and `dir()` on the client, as the tutorial suggests, or the REST calls above.

## 6.8 SAP AI Launchpad for developers

**Setup**, done once per subaccount:

1. Subscribe: BTP cockpit → *Service Marketplace* → *SAP AI Launchpad* → *Create*.
2. Assign role collections to users: *Security* → *Users*.
3. Open it (*Instances and Subscriptions* → *Go to Application*) and add a connection: *Workspaces* → *Add*.
   - Upload the service key file, or enter `AI_API_URL`, `url`, `clientid` and `clientsecret`.
   - Connection names use lowercase letters, digits, `-` and `.`, start and end with a letter or digit, and **can't be changed later**.
4. Pick the connection and a resource group in *Workspaces*. The other apps then work in that group.

**The apps**

| App | What a developer uses it for |
|---|---|
| **Workspaces** | Connections to AI Core tenants, and choosing the resource group |
| **SAP AI Core Administration** | Git repositories, applications (template sync), Docker registry, object store and generic secrets, resource groups |
| **ML Operations** | Scenarios, configurations, executions, deployments, schedules, datasets, models, result sets |
| **Generative AI Hub** | Model Library, model deployments, chat, prompt editor and management, orchestration, grounding, evaluations, quota management |

**Role collections that matter** (SAP Help, defaults):

| Role collection | Allows |
|---|---|
| `ailaunchpad_connections_editor` | Create, edit and delete connections |
| `ailaunchpad_allow_all_resourcegroups` | See all resource groups |
| `ailaunchpad_aicore_admin_viewer` / `_editor` | View or change the AI Core Administration objects |
| `ailaunchpad_mloperations_viewer` / `_editor` | View or change scenarios, configurations, executions, deployments |
| `ailaunchpad_genai_experimenter` | Prompt and orchestration experiments, viewing disclaimers |
| `ailaunchpad_genai_manager` | Experimenter rights plus saving and managing prompts |
| `ailaunchpad_genai_administrator` | User-data deletion and disclaimers |
| `..._without_genai` variants | The same apps without generative AI hub access |

- **The generative AI hub comes with the default viewer role.** To keep a user out of it, use the `_without_genai` collections.
- **Narrower access:**
  - limit connections with the `allow_connections` attribute
  - limit resource groups with the `allowed_all_resourcegroups` attribute
  - both are set on custom role collections
- **If an app is missing,** check the user's role collections. SAP's tutorial notes that new role collections are not assigned to existing users automatically.
- **Small inconsistencies** in SAP Help's role names exist (for example `resourcegroup_editor` versus `resourcegroups_editor`). Copy names from the role table in the BTP cockpit, not from prose.

## 6.9 Monitoring and housekeeping

- **Status:** `GET /v2/lm/deployments/<id>` returns:
  - `status`, `targetStatus` and `deploymentUrl`
  - `configurationId` and `latestRunningConfigurationId`
  - `lastOperation`, `statusDetails` and timestamps
- **Logs:** `GET /v2/lm/deployments/<id>/logs` (and `/lm/executions/<id>/logs`):
  - `start` and `end` are RFC 3339 times; the default is the last hour
  - `$top` defaults to 1,000 lines, at most 5,000; `$order` is `asc` or `desc`
  - each line has `container`, `pod`, `stream`, `timestamp` and `msg`; everything your code writes to STDOUT is kept

| Symptom | Likely cause | Fix |
|---|---|---|
| "RBAC: Access Denied" | Wrong token or no `/v2` on the base URL | New token; check the suffix |
| Executable's `modifiedAt` is `1970-01-01` | Git sync failed | Check the repository and application in AI Core Administration |
| Deployment stuck in `UNKNOWN` | It can't be patched (error `01010076`) | Delete it directly |
| Deployment `DEAD` | Failed to start or crashed | Read its logs. A dead deployment can be patched for only 7 days before it is deleted |
| Quota error on deploy | Deployment or replica quota reached | Stop unused deployments, or raise a CA-ML-AIC ticket |
| An app missing in Launchpad | Role collection not assigned | Assign it; existing users don't get new ones automatically |

> [!IMPORTANT]
> **🏭 In production**
> - **Stop or give a TTL to every test deployment.** Running deployments of your own models cost money; stopped ones don't.
> - **Script the landscape:** resource groups, secrets, configurations and deployments as code in Git, so dev, test and production can be rebuilt the same way. Use Launchpad to look, not to configure production by hand.
> - **Upgrade by PATCH, not by new deployment.** Callers keep their URL, and `latestRunningConfigurationId` gives a rollback.
>
> *Added by Claude*

## 6.10 Added by Claude, not from the sources

- **Separate tenants for dev, test and production.** A service key opens its whole tenant (6.4), so resource groups separate teams and use cases, not environments. Give each landscape its own subaccount and AI Core instance.
- **Cache the token, but survive a 401.** Even a cached token can be revoked; on a 401, fetch a new token once and retry before failing.
- **Name things for people.** Put the model, version and purpose in configuration names (`gpt-4o-mini-latest-invoice`) and use labels. With 50 groups and hundreds of configurations, IDs alone are unreadable.
- **Poll politely.** A deployment takes minutes to start. Poll every 30–60 seconds with a time limit, not in a tight loop.

## 6.11 Interview corner

**What interviewers listen for:** the AI Core object model, resource-group isolation, secure handling of service keys, the deployment lifecycle, and the difference between AI Core and AI Launchpad.

### 🟢 Basic

<details class="qa"><summary>What is the difference between SAP AI Core and SAP AI Launchpad?</summary>

- AI Core is the runtime: it stores, runs and serves AI workloads and exposes the AI API.
- AI Launchpad is a separate SaaS user interface that connects to one or more runtimes through a service key.
- *Stronger answer:* everything Launchpad does goes through the AI API, so anything you click can be scripted, which is how production landscapes should be built.

</details>

<details class="qa"><summary>Execution versus deployment?</summary>

- An execution is one run of a workflow template, such as training or batch inference; it ends.
- A deployment runs a serving template until stopped and gives an inference URL.
- *Stronger answer:* both need a configuration that binds parameters and artifacts; a training execution's output model is often the input artifact of a deployment's configuration.

</details>

### 🟡 Intermediate

<details class="qa"><summary>How does your Python code authenticate to AI Core?</summary>

- OAuth client credentials: `clientid` and `clientsecret` from the service key, token from `url` + `/oauth/token`.
- Bearer token on every call, plus `AI-Resource-Group` for scoped calls; base URL `AI_API_URL` + `/v2`.
- *Stronger answer:* cache the token until shortly before `expires_in`, keep the key out of code (environment variables, profile file or a service binding), and prefer X.509 keys.

</details>

<details class="qa"><summary>How do you move a running app to a new model version without breaking callers?</summary>

- Create a new configuration with the new `modelVersion`.
- `PATCH` the existing deployment with the new `configurationId`; the deployment URL stays the same.
- *Stronger answer:* evaluate the new version first (chapter 12), and keep `latestRunningConfigurationId` for a quick rollback.

</details>

### 🔴 Senior

<details class="qa"><summary>Design the AI Core landscape for three teams, dev/test/prod, and a SaaS product with 20 customers.</summary>

- One subaccount and AI Core instance per landscape, since a key opens the whole tenant.
- Inside each: resource groups per team or use case, and one per SaaS customer, labelled; at most 50 per tenant.
- Secrets per resource group; tenant-wide only where truly shared (at most five).
- Everything created by scripts from Git; Launchpad roles narrowed by connection and resource group.
- *Stronger answer:* plan for the 50-group limit (more customers means more tenants), automate onboarding and offboarding of customer groups, and track cost per group.

</details>

> [!TIP]
> **🧩 Design question:** A team wants to try five models for a month for an invoice-checking feature, then keep one in production. Walk through resource groups, deployments (with TTLs), secrets, roles, and how production gets the chosen model without anyone copying a key.

## Cheat sheet

| Task | Call or place |
|---|---|
| Token | `POST {url}/oauth/token`, client credentials |
| Base URL | `{AI_API_URL}/v2`; admin `/admin/...`, lifecycle `/lm/...` |
| Headers | `Authorization: Bearer`, `AI-Resource-Group`, `AI-Tenant-Scope` |
| Resource group | `POST /v2/admin/resourceGroups` `{"resourceGroupId"}` → 202; max 50 |
| Generic secret | `POST /v2/admin/secrets` `{"name", "data": base64}` |
| Model configuration | `scenarioId` `foundation-models`, `modelName`, `modelVersion` |
| Deploy, check, stop, delete | `POST /lm/deployments`; `GET`; `PATCH targetStatus STOPPED`; `DELETE` |
| Logs | `GET /lm/deployments/<id>/logs?$top=...` |
| SDK | `pip install sap-ai-sdk-core`, `AICoreV2Client` |
| Settings for SDKs | `AICORE_CLIENT_ID`, `AICORE_CLIENT_SECRET`, `AICORE_AUTH_URL`, `AICORE_BASE_URL`, `AICORE_RESOURCE_GROUP` |

## Recap

- AI Core is the runtime, Launchpad the separate UI, and the AI API the contract between them.
- Scenarios and templates are shared at tenant level; configurations, executions, deployments, artifacts and their secrets live in a resource group.
- A model on the generative AI hub is a `foundation-models` deployment; orchestration is an `orchestration` deployment.
- Get in with a service key, an OAuth token and the right headers; the key opens the whole tenant.
- Deployments go UNKNOWN → PENDING → RUNNING; stop to stop paying; PATCH to change version and keep the URL.
- Use `sap-ai-sdk-core` (not the old `ai-core-sdk`), or plain REST.

## Practice

1. Change `try_aicore_rest.py` to create a second group named `hr.skills-ai-2`. Is it valid? Then try a name 254 characters long.
2. Extend `deploy_lifecycle.py` with `update_model(core, deployment_id, new_version)`, which creates a new configuration and PATCHes the deployment.
3. Add a 401 retry to `AICoreREST.call` (see 6.10) and test it with a stand-in that rejects the first token.
4. If you have AI Core access: run `from_env()` with your own `AICORE_*` variables, list your resource groups, and read the logs of one deployment.

## How this chapter was checked

- **Read in full on 18 Dec 2026:**
  - SAP Help, SAP AI Core service guide: concepts, scope and multitenancy; service plans and instances; service keys and tokens; all resource group and secret pages; executables, configurations, executions and deployments (create, update, stop, delete, logs) for predictive and generative AI, orchestration deployments, and troubleshooting (about 50 pages)
  - SAP Help, SAP AI Launchpad: overview, connections, workspaces, resource groups, the *Security* page (roles, role collections, custom access), the app pages, quota, plans and pricing
  - PyPI, `sap-ai-sdk-core` and `sap-ai-sdk-base`; SAP Cloud SDK for AI (Python) 7.2.0 README and *gen_ai_hub* pages (credential settings)
  - SAP Developer Center, *Set Up Tools to Connect With and Operate SAP AI Core*; SAP Learning (AIG00), four lessons; SAP Discovery Center, SAP AI Core (overview and pricing)
- **Read partly:** Launchpad *Model Library* and *Chat*; the grounding secret pages (base64 only).
- **Not read:** the AI Core API reference on the SAP Business Accelerator Hub (login required); an AI Core *roles and authorizations* page (not found in the current guide).
- **Run with Python 3.12:** `try_aicore_rest.py` and `deploy_lifecycle.py` (with `aicore_rest.py`) against local stand-ins with simplified replies, and `secret_body.py`; outputs as shown.
- **Run against a local stand-in for SAP AI Core (21 Dec 2026):** the `sap-ai-sdk-core` block in 6.7 with `sap-ai-sdk-core` 3.5.0, the service-key values pointing at the stand-in.
  - The SDK fetched a token, sent `{"resourceGroupId": "finance-invoice-ai"}` to `/v2/admin/resourceGroups`, and put the resource group in the `AI-Resource-Group` header of the two lifecycle calls.
  - The scenario and executable lists are the stand-in's, scripted and shortened.
- **Checked, not run:** the configuration block is valid JSON; real calls need an AI Core service key.
- **Differences in SAP's pages, handled above:** delete rules for deployments, the missing resource-group header, role-name spellings, free tier versus trial, old package names in the tutorial, and invalid JSON in several examples.

## Sources and further reading

**SAP Help: SAP AI Core**
- *Concepts*: https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/concepts
- *Scope of Resources*: https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/scope-of-resources
- *Service Plans*: https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/service-plans
- *Use a Service Key*: https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/use-service-key
- *Create a Resource Group*: https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/create-resource-group
- *Register Your Object Store Secret*: https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/register-your-object-store-secret
- *Create Generic Secret*: https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/create-generic-secret
- *Consume Generic Secrets in Executions or Deployments*: https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/consume-generic-secrets-in-executions-or-deployments
- *Create Configurations*: https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/create-configurations
- *Create a Deployment* (generative AI): https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/b32e7a85f9e143c1924f31533ee81697.html
- *Create a Deployment for Orchestration*: https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/4387aa7a9fa44402822ad6bc3631f846.html
- *Update a Deployment*: https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/update-deployment
- *Retrieve Deployment Logs*: https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/retrieve-deployment-logs

**SAP Help: SAP AI Launchpad**
- *What Is SAP AI Launchpad?*: https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/what-is-sap-ai-launchpad
- *Add a Connection to SAP AI Core*: https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/add-connection-to-sap-ai-core
- *Roles and Authorizations*: https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/roles-and-authorizations
- *ML Operations*: https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/ml-operations

**SDKs, tutorial, course, pricing**
- PyPI, `sap-ai-sdk-core`: https://pypi.org/project/sap-ai-sdk-core/
- PyPI, `sap-ai-sdk-base`: https://pypi.org/project/sap-ai-sdk-base/
- SAP Cloud SDK for AI (Python), README: https://help.sap.com/doc/generative-ai-hub-sdk/CLOUD/en-US/_reference/README_sphynx.html
- SAP Developer Center, *Set Up Tools to Connect With and Operate SAP AI Core*: https://developers.sap.com/tutorials/ai-core-setup
- SAP Learning (AIG00), *Discovering SAP's Generative AI Hub*: https://learning.sap.com/courses/discovering-sap-s-generative-ai-hub
- SAP Discovery Center, SAP AI Core: https://discovery-center.cloud.sap/serviceCatalog/sap-ai-core

Previous: [Choosing a model on SAP](choosing-a-model.md) · Next: [SAP Cloud SDK for AI (Python)](cloud-sdk-for-ai-python.md)
