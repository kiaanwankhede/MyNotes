# Tutorial: Tabular AI Orchestration in SAP AI Core

*This tutorial demonstrates how to use **Tabular AI** in SAP AI Core to predict missing values in tabular data, using your own dataset as retrieval context. The process deploys the `tabular-orchestration` scenario, registers a data destination and a tabular artifact against a dataset stored in SAP HANA Data Lake (HDL), creates a scenario configuration that binds the two, and then runs predictions where selected cells are marked with a `[PREDICT]` placeholder. Instead of sending the whole dataset with every call, Tabular AI retrieves comparable rows from the registered dataset at inference time — and the tutorial walks through each **context selection strategy** (`random`, `heuristic`, `auto`, `none`) so you can see how retrieval quality changes both the predicted values and their confidence scores. The full flow is run with Python.*

<!-- Bruno part removed on purpose (9 Dec 2026, at Hitesh's request). When a later pass re-reads SAP's tutorial, do not add it back. -->

> **How this chapter is laid out:** shared steps first (29.1–29.3), then 29.4 Python with all its steps in order, and the summary in 29.5. The tutorial's Bruno part is left out at your request.

## You will learn

- How the Tabular AI flow is structured: deployment, context registry, prediction.
- How to create a configuration and a virtual deployment for the `tabular-orchestration` scenario.
- How to register a data destination pointing at a dataset in SAP HANA Data Lake Files.
- How to register a tabular artifact with CSN metadata, and a scenario configuration that binds data to predictions.
- How to mark target cells with `[PREDICT]` and declare them in `targetColumns`.
- How each context selection strategy works, and which one requires an `indexColumn`.
- How to read the prediction response, including confidence scores and retrieved context size.
- How to compare strategies to judge whether retrieval is actually helping.

## Prerequisites

1. **BTP Account**  
   Set up your SAP Business Technology Platform (BTP) account.  
   [Create a BTP Account](https://developers.sap.com/group.btp-setup.html)
2. **For SAP Developers or Employees**  
   Internal SAP stakeholders should refer to the following documentation: [How to create BTP Account For Internal SAP Employee](https://me.sap.com/notes/3493139), [SAP AI Core Internal Documentation](https://help.sap.com/docs/sap-ai-core)
3. **For External Developers, Customers, or Partners**  
   Follow this tutorial to set up your environment and entitlements: [External Developer Setup Tutorial](https://developers.sap.com/tutorials/btp-cockpit-entitlements.html), [SAP AI Core External Documentation](https://help.sap.com/docs/sap-ai-core?version=CLOUD)
4. **Create BTP Instance and Service Key for SAP AI Core**  
   Follow the steps to create an instance and generate a service key for SAP AI Core:  
   [Create Service Key and Instance](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/create-service-key?version=CLOUD)
5. **AI Core Setup Guide**  
   Step-by-step guide to set up and get started with SAP AI Core:  
   [AI Core Setup Tutorial](https://developers.sap.com/tutorials/ai-core-setup.html)
6. An Extended SAP AI Core service plan is required, as the Generative AI Hub is not available in the Free or Standard tiers. For more details, refer to  
   [SAP AI Core Service Plans](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/service-plans?version=CLOUD)
7. You have access to the `tabular-orchestration` scenario in your resource group, and the Tabular AI feature is enabled in your landscape.
8. A tabular dataset (CSV) uploaded to a storage location that Tabular AI can read — this tutorial uses SAP HANA Data Lake Files with a used-cars dataset. The dataset used in this tutorial is available [here](https://github.com/SAP-samples/aicore-genai-samples/tree/main/genai-sample-apps/tabular-ai-orchestration) 
9. **Read access to that storage from your resource group.** HDL Files authorizes clients by certificate: the subject pattern of your resource group's certificate must be registered in the HDL instance, otherwise reads fail with `401 ... may not be registered in HDL`.

## 29.1 Pre-Read

Before starting this tutorial, ensure that you:
- Understand the basics of Generative AI workflows in SAP AI Core.
- Are familiar with creating configurations and deployments in SAP AI Core.
- Understand the distinction between the two kinds of configuration used here — they are easy to confuse:
  - **Configuration / virtual deployment** — the usual AI Core deployment pair that gives you an inference endpoint.
  - **Scenario configuration** — a Context Registry object that describes *which data* a prediction should draw context from.
- Understand the core idea of Tabular AI: the model does not receive your whole dataset. You register the dataset once, and at prediction time the service retrieves a subset of rows as context. How that subset is chosen is the **context selection strategy**, and it is the main quality lever in this tutorial.

## 29.2 Overview

- Tabular AI predictions combine three AI Core pieces: the **`tabular-orchestration` deployment** (the inference endpoint), the **Context Registry** (which knows where your data lives), and the **tabular model** (for example `sap-rpt-1.5-large`) that performs the prediction.
- A configuration is created for the `tabular-orchestration` scenario and a virtual deployment is created from it. Predictions are only possible once that deployment reaches `RUNNING`.
- In the Context Registry, three objects are registered in a strict order, each asynchronously: a **data destination** (where the data lives), a **tabular artifact** (which file, plus its CSN schema), and a **scenario configuration** (the named binding that predictions reference).
- At prediction time, the request carries a small table in `columns`, with the cells to be filled marked `[PREDICT]`, plus the `scenarioConfigName` of the registered data and a `contextSelectionConfig`.
- The service retrieves context rows from the registered dataset according to the chosen strategy, sends them along with the query rows to the tabular model, and returns predictions with confidence scores and metadata describing how much context was used.
- Running the same query rows under different strategies shows the effect of retrieval quality: weak retrieval tends to produce the dataset's most common value with low confidence, while targeted retrieval produces more differentiated predictions.

## 29.3 Subject Pattern Configuration in HANA Data Lake

If the resource group certificate is not yet registered in the HANA Data Lake Files instance, configure the subject patterns before registering the Tabular Artifact.

**1. Go to the HANA Data Lake Files instance in SAP HANA Cloud Central and click `Manage Configuration`.**

![img](images/ai-core-tabular-ai-orchestration/img/10.png)

**2. Click the `Data Lake Files` tab.**

![img](images/ai-core-tabular-ai-orchestration/img/11.png)

**3. Go to `Authorizations` and create the required User Role Authorizations, ensuring that the subject patterns are filled in.**

![img](images/ai-core-tabular-ai-orchestration/img/12.png)
10. Free deployment capacity in the resource group. Virtual deployments count against the deployment quota, so clean up unused deployments before starting.

---

## 29.4 Python

### 29.4.1 Environment Variables Setup

- Open **Visual Studio Code or Jupyter Notebook**. Create a new file with the `.ipynb` extension (e.g., `Tabular_AI_Predictions_With_Context_Registry.ipynb`).
- Create a **`.env`** file in the root directory of your project.
- Add your **AI Core** credentials as shown below.

```env
# AICORE CREDENTIALS
AICORE_CLIENT_ID=<AICORE CLIENT ID>
AICORE_CLIENT_SECRET=<AICORE CLIENT SECRET>
AICORE_AUTH_URL=<AICORE AUTH URL>
AICORE_BASE_URL=<AICORE BASE URL>
AICORE_RESOURCE_GROUP=<AICORE RESOURCE GROUP>

# TABULAR AI
TABULAR_MODEL_NAME=sap-rpt-1.5-large
TEST_PREFIX=<YOUR UNIQUE PREFIX>
HDL_FILE_PATH=/github-pipeline/used-cars-1m.csv
```

**Note:** Replace placeholders with your actual environment credentials. These values come from the **service key** of your AI Core service instance in the SAP BTP cockpit — the JSON service key contains `clientid`, `clientsecret`, the OAuth `url` (→ `AICORE_AUTH_URL`), and the API `serviceurls.AI_API_URL` (→ `AICORE_BASE_URL`).

⚠️ `AICORE_AUTH_URL` is the `*.authentication.*.hana.ondemand.com` host and `AICORE_BASE_URL` is the `api.ai.*.ml.hana.ondemand.com` host. Mixing the two produces a hostname that resolves but never completes a TLS handshake, which surfaces as an unhelpful "error occurred while executing the request".

#### Install Dependencies and Connect to AI Core

```python
%pip install --quiet requests pandas python-dotenv generative-ai-hub-sdk

import json
import os
import time
from typing import Any, Dict, Optional
import requests
import pandas as pd

with open("aicore-config.json", "r", encoding="utf-8") as f:
    config = json.load(f)

CLIENT_ID = config["clientid"]
CLIENT_SECRET = config["clientsecret"]
AUTH_URL = config["url"].rstrip("/")
BASE_URL = config["serviceurls"]["AI_API_URL"].rstrip("/")

RESOURCE_GROUP = os.getenv("AICORE_RESOURCE_GROUP", "default")
MODEL_NAME = os.getenv("TABULAR_MODEL_NAME", "sap-rpt-1.5-large")
DATA_PATH = "/github-pipeline/used-cars-1m.csv"

PREFIX = os.getenv("TEST_PREFIX", "canary-eu10-2607a")
DEST_NAME = f"{PREFIX}-platform-test-dd"
ARTIFACT_NAME = f"{PREFIX}-platform-test-ta"
SCENARIO_CONFIG_NAME = f"{PREFIX}-platform-test-sc"

print("=" * 80)
print("SAP AI CORE CONFIGURATION")
print("=" * 80)
print("AI Core URL    :", BASE_URL)
print("Resource Group :", RESOURCE_GROUP)
print("Model          :", MODEL_NAME)
print("Dataset        :", DATA_PATH)
print("Data Destination:", DEST_NAME)
print("Tabular Artifact :", ARTIFACT_NAME)
print("Scenario Config  :", SCENARIO_CONFIG_NAME)

def get_token():
    r = requests.post(
        f"{AUTH_URL}/oauth/token",
        auth=(CLIENT_ID, CLIENT_SECRET),
        data={"grant_type": "client_credentials"},
        timeout=30,
    )
    r.raise_for_status()
    return r.json()["access_token"]

TOKEN = get_token()

HEADERS = {
    "Authorization": f"Bearer {TOKEN}",
    "Content-Type": "application/json",
    "AI-Resource-Group": RESOURCE_GROUP,
    "x-aicore-service-plan": "sap-internal",
}

print("Authentication successful.")

LM = f"{BASE_URL}/v2/lm"
TCR = f"{BASE_URL}/v2/tcr"

def parse_response(r):
    try:
        return r.json()
    except ValueError:
        return r.text

def call(method, url, payload=None, expected=(200, 201, 202, 204)):
    r = requests.request(method, url, headers=HEADERS, json=payload, timeout=120)
    body = parse_response(r)
    if r.status_code not in expected:
        print(f"!! {method} {url}")
        print("!! status:", r.status_code)
        print(json.dumps(body, indent=2) if isinstance(body, (dict, list)) else repr(body))
    return body

TCR_HEADERS = {"Content-Type": "application/json"}

def tcr_call(method, url, payload=None, expected=(200, 201, 202, 204, 409)):
    r = requests.request(method, url, headers=TCR_HEADERS, json=payload, timeout=120)
    body = parse_response(r)
    if r.status_code not in expected:
        print(f"!! TCR {method} {url}")
        print("!! status:", r.status_code)
        print("!! response headers:", dict(r.headers))
        print(json.dumps(body, indent=2) if isinstance(body, (dict, list)) else repr(body))
    return r.status_code, body

def show(obj, limit=4000):
    text = json.dumps(obj, indent=2) if isinstance(obj, (dict, list)) else str(obj)
    print(text[:limit] + ("..." if len(text) > limit else ""))
```
![img](images/ai-core-tabular-ai-orchestration/img/25.png)

### 29.4.2 Create a Configuration and Virtual Deployment

Look up the scenario, create a configuration for it, then create a virtual deployment and wait for it to run:

```python
scenario = call("GET", f"{LM}/scenarios/tabular-orchestration")
show(scenario)

if not isinstance(scenario, dict) or scenario.get("id") != "tabular-orchestration":
    raise RuntimeError("tabular-orchestration scenario was not found.")

executables = call("GET", f"{LM}/scenarios/tabular-orchestration/executables")
items = executables.get("resources", executables) if isinstance(executables, dict) else executables

for ex in items or []:
    print(ex.get("id"), "|", ex.get("name"))

if not any(ex.get("id") == "tabular-orchestration" for ex in (items or [])):
    raise RuntimeError("tabular-orchestration executable was not found.")

config_body = {
    "name": f"{PREFIX}-tabular-config",
    "executableId": "tabular-orchestration",
    "scenarioId": "tabular-orchestration",
    "parameterBindings": [
        {"key": "modelName", "value": MODEL_NAME}
    ],
}

configuration = call("POST", f"{LM}/configurations", config_body)

if not isinstance(configuration, dict) or not configuration.get("id"):
    raise RuntimeError("Configuration creation failed:
" + str(configuration))

configuration_id = configuration["id"]
print("configuration_id:", configuration_id)

deployment = call(
    "POST",
    f"{LM}/deployments",
    {"configurationId": configuration_id},
)

if not isinstance(deployment, dict) or not deployment.get("id"):
    raise RuntimeError("Deployment response has no id:
" + str(deployment))

deployment_id = deployment["id"]
print("deployment_id:", deployment_id)

DEPLOYMENT_URL = ""

for attempt in range(120):
    current = call("GET", f"{LM}/deployments/{deployment_id}")

    if not isinstance(current, dict):
        print(f"[{attempt+1:03d}] unexpected response:", current)
        time.sleep(10)
        continue

    status = str(current.get("status", "")).upper()
    print(f"[{attempt+1:03d}] Deployment status: {status or 'UNKNOWN'}")

    if status == "RUNNING":
        DEPLOYMENT_URL = (current.get("deploymentUrl") or "").rstrip("/")
        if DEPLOYMENT_URL:
            break
        print("RUNNING but deploymentUrl is not available yet.")
    elif status in {"DEAD", "STOPPED"}:
        raise RuntimeError(
            "Deployment failed:
" + json.dumps(current, indent=2)
        )

    time.sleep(10)

if not DEPLOYMENT_URL:
    raise TimeoutError("Deployment did not become RUNNING with a deploymentUrl.")

print("Deployment URL:", DEPLOYMENT_URL)
```
![img](images/ai-core-tabular-ai-orchestration/img/26.png)

![img](images/ai-core-tabular-ai-orchestration/img/27.png)

![img](images/ai-core-tabular-ai-orchestration/img/28.png)

A `404` on the scenario means Tabular AI is not available in this landscape — stop here, because nothing downstream will work.

### 29.4.3 Register the Data Destination

The data destination tells the Context Registry where your dataset lives:

```python
# ============================================================
# TCR REQUEST HELPER
# TCR is called separately from normal AI Core APIs.
# Do NOT reuse HEADERS here.
# ============================================================

TCR_HEADERS = {
    "Authorization": f"Bearer {TOKEN}",
    "Content-Type": "application/json",
    "AI-Resource-Group": RESOURCE_GROUP,
    "x-aicore-service-plan": "sap-internal"
}

def tcr_call(method, url, payload=None, expected=(200, 201, 202, 204, 409)):
    resp = requests.request(
        method,
        url,
        headers=TCR_HEADERS,
        json=payload,
        timeout=120,
    )

    try:
        body = resp.json()
    except ValueError:
        body = resp.text

    print(f"{method} {url}")
    print("Status:", resp.status_code)
    print("Response headers:", dict(resp.headers))

    if body:
        print("Response:")
        print(
            json.dumps(body, indent=2)
            if isinstance(body, (dict, list))
            else repr(body)
        )

    return resp.status_code, body

DEST_NAME = "canary-eu10-2607a-platform-test-dd"

dest_url = f"{TCR}/dataDestinations/{DEST_NAME}"

dest_body = {
    "type": "HDL",
    "adapterType": "File",
    "config": {
        "host": "28dxxxxxxxyyyyyyyyy8d5d8e8.files.hdl.canary-eu10.hanacloud.ondemand.com"
    }
}

status, body = tcr_call(
    "PUT",
    dest_url,
    dest_body
)

print("
PUT status:", status)

if status not in (200, 201, 202, 204, 409):
    raise RuntimeError(
        f"Data Destination registration failed with HTTP {status}"
    )
```
![img](images/ai-core-tabular-ai-orchestration/img/16.png)

### 29.4.4 Register the Tabular Artifact

The artifact points at the specific file within the destination and declares its schema:

```python
CSN_ELEMENTS = {
    "idx": {"type": "cds.Integer"},
    "Car Brand": {"type": "cds.String"},
    "Model": {"type": "cds.String"},
    "Price": {"type": "cds.Integer"},
    "Model Year": {"type": "cds.Integer"},
    "Location": {"type": "cds.String"},
    "Fuel": {"type": "cds.String"},
    "Driven (Kms)": {"type": "cds.Integer"},
    "Gear": {"type": "cds.String"},
    "Ownership": {"type": "cds.Integer"},
    "EMI (monthly)": {"type": "cds.Integer"}
}

artifact_body = {
    "dataDestinationName": DEST_NAME,
    "type": "CSV",
    "path": DATA_PATH,
    "csnMetadata": {
        "entityName": "CarEntity",
        "selectedColumns": list(CSN_ELEMENTS.keys()),
        "definition": {
            "definitionType": "DOCUMENT",
            "document": {
                "definitions": {
                    "CarEntity": {
                        "kind": "entity",
                        "elements": CSN_ELEMENTS
                    }
                }
            }
        }
    }
}

artifact_url = f"{TCR}/tabularArtifacts/{ARTIFACT_NAME}"

status, body = tcr_call(
    "PUT",
    artifact_url,
    artifact_body,
    expected=(200, 201, 202, 204, 409),
)

print("PUT status:", status)
show(body)

if status not in (200, 201, 202, 204, 409):
    raise RuntimeError("Tabular Artifact registration failed.")

status, verified = tcr_call("GET", artifact_url, expected=(200, 201, 202))
print("GET status:", status)
show(verified)

if status != 200:
    raise RuntimeError("Tabular Artifact could not be verified.")
```
![img](images/ai-core-tabular-ai-orchestration/img/17.png)

### 29.4.5 Register the Scenario Configuration

The scenario configuration is the named object that prediction requests reference:

```python
scm_body = {
    "tabularArtifacts": [
        {
            "name": ARTIFACT_NAME
        }
    ]
}

scenario_config_url = f"{TCR}/scenarioConfigurations/{SCENARIO_CONFIG_NAME}"

status, body = tcr_call(
    "PUT",
    scenario_config_url,
    scm_body,
    expected=(200, 201, 202, 204, 409),
)

print("PUT status:", status)
show(body)

if status not in (200, 201, 202, 204, 409):
    raise RuntimeError("Scenario Configuration registration failed.")
```
![img](images/ai-core-tabular-ai-orchestration/img/18.png)

### 29.4.6 Run Predictions

Send a small table with the cells to predict marked `[PREDICT]`, and declare those columns in `targetColumns`:

```python
PREDICT_URL = f"{BASE_URL}/v2/inference/deployments/{deployment_id}/predict"

QUERY_COLUMNS = {
    "Car Brand": ["Hyundai", "Maruti", "Tata"],
    "Model": ["EonERA", "Wagon R 1.0LXI", "Alto K10LXI"],
    "Price": ["330399", "350199", "229199"],
    "Model Year": ["2016", "2011", "2011"],
    "Location": ["[PREDICT]", "[PREDICT]", "[PREDICT]"],
    "Fuel": [
    "[PREDICT]",
    "Petrol",
    "Petrol"
]
}
PREDICT_HEADERS = {
    "Authorization": f"Bearer {TOKEN}",
    "AI-Resource-Group": RESOURCE_GROUP,
    "Content-Type": "application/json",
    
}
TARGET_COLUMNS = [{
    "name": "Location",
    "predictionPlaceholder": "[PREDICT]",
    "taskType": "classification"
}]

def build_payload(context_config=None, columns=None, target_columns=None):
    payload = {
        "modelName": MODEL_NAME,
        "scenarioConfigName": SCENARIO_CONFIG_NAME,
        "predictionConfig": {
            "targetColumns": target_columns or TARGET_COLUMNS
        },
        "columns": columns or QUERY_COLUMNS
    }
    if context_config is not None:
        payload["contextSelectionConfig"] = context_config
    return payload

result = requests.post(
    PREDICT_URL,
    headers=PREDICT_HEADERS,
    json=build_payload({"strategy": "random"}),
    timeout=120,
)

print("Status:", result.status_code)
print("Response:", result.text)

show(result)
```
![img](images/ai-core-tabular-ai-orchestration/img/19.png)

#### Summarize Predictions:

```python
def summarize(result, column="Location"):

    if hasattr(result, "json"):
        result = result.json()

    if not isinstance(result, dict) or "predictions" not in result:
        print("No predictions:", str(result)[:500])
        return

    meta = result.get("metadata", {})

    print(
        "context rows:", meta.get("num_rows"),
        "| query rows:", meta.get("num_query_rows")
    )

    for i, row in enumerate(result["predictions"]):
        for cand in row.get(column, []):
            print(
                f"row {i}: {cand.get('prediction')} "
                f"(confidence {cand.get('confidence')})"
            )
summarize(result)
```
![img](images/ai-core-tabular-ai-orchestration/img/20.png)

### 29.4.7 Compare Context Selection Strategies

Only `contextSelectionConfig` changes between runs, so sweep it:

```python
STRATEGIES = [
    ("random (default)", {"strategy": "random"}),
    ("random, 100 rows", {"strategy": "random", "numRows": 100}),
    ("random, 100000 rows", {"strategy": "random", "numRows": 100000}),
    ("heuristic", {"strategy": "heuristic", "indexColumn": "idx"}),
    ("auto", {"strategy": "auto"}),
]

runs = {}

for label, cfg in STRATEGIES:
    print(f"=== {label} ===")
    out = call(
        "POST",
        PREDICT_URL,
        build_payload(cfg),
        expected=(200, 201, 400, 500)
    )
    runs[label] = out
    summarize(out)
    print()
```
![img](images/ai-core-tabular-ai-orchestration/img/21.png)

#### Top K Predictions:
```python
topk_targets = [{
    "name": "Location",
    "predictionPlaceholder": "[PREDICT]",
    "taskType": "classification",
    "topK": 3
}]

topk_result = call(
    "POST",
    PREDICT_URL,
    build_payload({"strategy": "random"}, target_columns=topk_targets),
    expected=(200, 201, 400, 500)
)

summarize(topk_result)
```
![img](images/ai-core-tabular-ai-orchestration/img/22.png)
```python
INLINE_COLUMNS = {
    "Car Brand": ["Hyundai", "Maruti", "Tata", "Hyundai", "Maruti"],
    "Model": ["EonERA", "Wagon R 1.0LXI", "Alto K10LXI", "EonERA", "Wagon R 1.0LXI"],
    "Price": ["330399", "350199", "229199", "330399", "350199"],
    "Model Year": ["2016", "2011", "2011", "2016", "2011"],
    "Location": ["[PREDICT]", "[PREDICT]", "[PREDICT]", "Hyderabad", "Hyderabad"],
    "Fuel": ["Petrol", "Petrol", "Petrol", "Petrol", "Petrol"]
}

inline = call(
    "POST",
    PREDICT_URL,
    build_payload({"strategy": "none"}, columns=INLINE_COLUMNS),
    expected=(200, 201, 400, 500)
)

runs["none, inline context"] = inline
summarize(inline)
```
![img](images/ai-core-tabular-ai-orchestration/img/23.png)

#### Side By Side Comparison:
```python
rows = []

for label, out in runs.items():
    if not isinstance(out, dict) or "predictions" not in out:
        rows.append({"strategy": label, "context rows": None, "result": "failed"})
        continue

    meta = out.get("metadata", {})

    for i, pred in enumerate(out["predictions"]):
        top = (pred.get("Location") or [{}])[0]
        rows.append({
            "strategy": label,
            "context rows": meta.get("num_rows"),
            "query row": i,
            "prediction": top.get("prediction"),
            "confidence": top.get("confidence")
        })

comparison = pd.DataFrame(rows)
display(comparison)

if "prediction" in comparison.columns:
    summary = (
        comparison
        .groupby("strategy")
        .agg(
            context_rows=("context rows", "first"),
            distinct_predictions=("prediction", "nunique"),
            mean_confidence=("confidence", "mean")
        )
        .sort_values("mean_confidence", ascending=False)
    )
    display(summary)
```
![img](images/ai-core-tabular-ai-orchestration/img/24.png)
What to look for: retrieval-aware strategies should produce more differentiated predictions and higher confidence than `random`. If they do not, the retrieval is not adding value for this query set — which is itself a useful result.

---

## 29.5 Summary

In this tutorial, you ran the complete Tabular AI flow in SAP AI Core and compared its context selection strategies:

1. **Deployed the `tabular-orchestration` scenario** — created a configuration, created a virtual deployment from it, and waited for `RUNNING` before attempting any prediction.
2. **Registered a data destination** in the Context Registry pointing at SAP HANA Data Lake Files, and read it back to confirm registration.
3. **Registered a tabular artifact** with its CSN metadata for the used-cars CSV, learning to distinguish the two failure modes at this step — a `401` subject-pattern error (certificate not authorized in HDL, needs an administrator) from a `400` path error (authorized, wrong path).
4. **Registered a scenario configuration** binding the artifact to a name that prediction requests reference.
5. **Ran predictions** with `[PREDICT]` placeholders, and learned that only columns declared in `targetColumns` are filled — a placeholder elsewhere is silently ignored.
6. **Read the response structure** — per-prediction confidence, and `metadata.num_rows` showing how many context rows were actually retrieved from the registered dataset.
7. **Swept the context selection strategies** — `random` (default, small and oversized `numRows`), `heuristic`, `auto` and `none` — plus `topK` for multiple candidate values per cell, including the two schema requirements that are easy to get wrong: `indexColumn` belongs inside `contextSelectionConfig` and is mandatory for `heuristic`, and `none` requires at least two context rows supplied inline.
8. **Compared results across strategies** — using differentiation between predictions and confidence scores, rather than any single call, to judge whether retrieval is improving prediction quality.

Previous: [Tutorial: Strategic Prediction with SAP RPT-1: A Comprehensive Guide](tutorial-ai-core-genaihub-sap-rpt-model-usage.md) · Next: [Tutorial: Add Prior Labs TabPFN-3.5 Plus on SAP AI Core to your AI Agent](tutorial-ai-core-prior-labs-langgraph.md)
