# Tabular AI: SAP-RPT and TabPFN

*Predictions from business tables without training a model: SAP-RPT-1.6 and Prior Labs' TabPFN-3.5 Plus on AI Core, deployed, called from Python, checked against a baseline, and fed with SAP data. Tested against the installed SDK, including where SAP's own examples break.*

## 13.1 Tabular AI in five bullets

- **In-context learning:** you send example rows with known outcomes (*context*) plus the rows to predict, where the target cells hold a placeholder (`[PREDICT]`). The model answers in one call, with no training run.
- **Built for tables:** classification ("late or not", "which cost centre") and regression ("how many days late"). SAP claims up to 2x the prediction quality of narrow models and 3.5x that of language models (product page, SAP's own figures).
- **Typical SAP uses:**
  - cost-centre or GL account suggestions
  - payment delays and late deliveries
  - supplier risk and churn
  - SAP's customer story: Clariant reached 90% accuracy in tax determination with SAP-RPT
- **Not for:**
  - free text (use an LLM)
  - answers needed in under 200 ms (SAP Learning: GPU inference)
  - live lookups (use APIs, chapter 9)
- **Always compare with a simple baseline** (13.5). A tabular model has to beat "always predict the most common answer" to earn its cost.

```mermaid
flowchart LR
    H["History with outcomes<br/>(context rows)"] --> T["One table:<br/>context first,<br/>then query rows"]
    N["New rows,<br/>target = [PREDICT]"] --> T
    T --> M["SAP-RPT-1.6 or<br/>TabPFN-3.5 Plus<br/>/predict"]
    M --> P["Prediction +<br/>confidence or range"]
    M --> X["Explanations:<br/>top columns,<br/>similar rows"]
    P --> A["Business action<br/>(chapter 12: measured)"]
```

## 13.2 The models on SAP

| Model | Name (executable) | Context rows | Query rows per call | Columns | Classes | Note |
|---|---|---|---|---|---|---|
| **SAP-RPT-1.6** | `sap-rpt-1.6` (`aicore-sap`) | up to 2,048 (500–2,000 recommended) | 512 | 100 | 250 | Low latency; start here |
| **SAP-RPT-1.6-large** | `sap-rpt-1.6-large` (`aicore-sap`) | up to 65,536 (4,000–36,000 recommended) | 512 | 256 | 5,000 | Best quality; `context_mode: "deep"` above 8,000 context rows |
| SAP-RPT-1.5 | `sap-rpt-1.5`, `-large` | same as 1.6 | 512 | 100 / 256 | — | July 2026 |
| SAP-RPT-1 | `sap-rpt-1-small`, `-large` | 2,048 / 65,536 | 128 (SAP Help) | 100 / 256 | 256 / 1,024 | **Retires 31 Dec 2026** (SAP Learning) |
| **TabPFN-3.5 Plus** | `tabpfn-3.5-plus`, version `2609` (`prior-labs`) | up to 1,000,000 | up to 1,000,000 | 2,000 | 160 | 200 million cells per request; Prior Labs is an SAP company since July 2026 |
| SAP-RPT-TS | `sap-rpt-ts` (`aicore-sap`) | 8,192 time points | horizon up to 1,024 | — | — | Time-series forecasting |
| SAP-RPT-Decisions | `sap-rpt-decisions` | 2–2,048 examples | 1 case | — | — | Yes/no, choice and score questions (`/systemone`) |

- **Up to 10 target columns** per RPT call. **At least 2 context rows.**
- **The RPT-1 retirement is close.** SAP Learning: "SAP-RPT-1 will be retired by December 31, 2026. Use RPT-1.6 for all new projects." SAP's tutorial and its SDK examples still use `sap-rpt-1-small`.
- **Model names changed scheme:** RPT-1 used `-small`; 1.5 and 1.6 have no suffix for the small model.
- **Price and regions:** neither the docs nor the product page list figures. Use the AI Core cost calculator; deprecation dates are in SAP Note 3437766.
- **Extended plan** required (chapter 6).

## 13.3 Deploying

Like any generative AI hub model (chapter 6): scenario `foundation-models`, the right executable and model name. Or use *Deploy* on the model card in AI Launchpad's model library.

```json
{
  "name": "sap-rpt-1-6",
  "executableId": "aicore-sap",
  "scenarioId": "foundation-models",
  "versionId": "0.0.1",
  "parameterBindings": [
    {"key": "modelName", "value": "sap-rpt-1.6"},
    {"key": "modelVersion", "value": "latest"}
  ]
}
```

- **TabPFN:** `executableId` `prior-labs`, `modelName` `tabpfn-3.5-plus`, `modelVersion` `2609` or `latest`.
- **Calls go to** `{deploymentUrl}/predict` (JSON) or `/predict_parquet` (multipart Parquet, for RPT).

## 13.4 The RPT request

```json
{
  "prediction_config": {
    "target_columns": [
      {"name": "COSTCENTER", "prediction_placeholder": "[PREDICT]", "task_type": "classification", "top_k": 1}
    ],
    "explanations": {"top_column_scores": 3, "top_relevant_context_rows": 2}
  },
  "index_column": "ID",
  "columns": {
    "ID": ["44", "104", "35"],
    "PRODUCT": ["Office Chair", "Server Rack", "Couch"],
    "PRICE": [150.8, 2200.0, 999.99],
    "COSTCENTER": ["Office Furniture", "Data Infrastructure", "[PREDICT]"]
  },
  "data_schema": {"ID": {"dtype": "string"}, "PRODUCT": {"dtype": "string"},
                  "PRICE": {"dtype": "numeric"}, "COSTCENTER": {"dtype": "string"}}
}
```

| Part | Rule (SAP Help, SAP's tutorial) |
|---|---|
| Rows | `rows` (list of records) **or** `columns` (column → values); columns make a smaller payload. Context rows before query rows |
| `[PREDICT]` | Marks every cell to predict; one placeholder per target column |
| `task_type` | `classification` or `regression`. If left out, regression is assumed when any target value looks like a float ("1.0") |
| `top_k` | Several candidate classes, with confidence |
| `index_column` | Identifies rows, returned with predictions, not used as a feature |
| `data_schema` | `string`, `numeric`, `date` and more; otherwise `parse_data_types` guesses |
| `explanations` | Up to 20 column scores and similar context rows per prediction. SAP: attention-based, **not causal** |
| `context_mode` | `deep` only on `sap-rpt-1.6-large`, above 8,000 context rows; slower |
| Data hygiene | Column names under 100 characters, text cells up to 500, consistent types, drop unneeded columns |

- **The response:** `predictions` holds one entry per query row, keyed by target column, each with `prediction`, `confidence` (classification) or `confidence_interval` (regression), plus the index value. It also has `metadata` and `explanations`.
- **Status codes:**
  - `0` ok
  - `1` warning: context rows with invalid target values were dropped
  - `2` invalid input (HTTP 400 or 422)
  - `3` internal error

## 13.5 From Python: predicting late deliveries

The worked example:
- builds PO history from tables like EKKO/EKPO (synthetic data, where two vendors are often late)
- asks SAP-RPT-1.6 for late items and delay days in batches through the real SDK
- compares the result with a baseline

A stand-in plays the RPT deployment with a simple neighbour rule, so the numbers prove the code path, not RPT's quality.

```python
# rpt_late_delivery.py: predict late PO items with SAP-RPT-1.6 through the real SDK (sap-ai-sdk-gen 7.6.0),
# against a local stand-in, then compare with a baseline. Run: python rpt_late_delivery.py
import json, os, threading
from collections import Counter
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import numpy as np
import pandas as pd

# 1. PO history, as you would read it from EKKO/EKPO and goods receipts (synthetic: vendors V103/V105 are often late)
rng = np.random.RandomState(7)
def po_rows(n, start):
    vendor = rng.choice(["V101", "V102", "V103", "V104", "V105"], n)
    late = [rng.rand() < (0.75 if v in ("V103", "V105") else 0.15) for v in vendor]
    return pd.DataFrame({"PO_ITEM": [f"45000{start + i:05d}-10" for i in range(n)], "VENDOR": vendor,
                         "MATL_GROUP": rng.choice(["PACK", "ELEC", "CHEM"], n), "PLANT": rng.choice(["1000", "2000"], n),
                         "ORDER_QTY": rng.randint(10, 500, n), "LEAD_DAYS": rng.randint(5, 40, n),
                         "LATE": ["Yes" if x else "No" for x in late],
                         "DELAY_DAYS": [round(float(rng.uniform(2, 12)), 1) if x else 0.0 for x in late]})
context = po_rows(60, 1)                                  # rows with known outcomes (SAP: 500-2,000 is typical)
truth = po_rows(8, 900)                                   # new PO items, outcome hidden from the model
query = truth.assign(LATE="[PREDICT]", DELAY_DAYS="[PREDICT]")

class StandIn(BaseHTTPRequestHandler):                    # plays AI Core + an RPT deployment: a 5-neighbour rule, not RPT
    def send(self, body):
        self.send_response(200); self.send_header("Content-Type", "application/json"); self.end_headers()
        self.wfile.write(json.dumps(body).encode())
    def do_GET(self):
        self.send({"count": 1, "resources": [{"id": "rpt", "deploymentUrl": f"{BASE}/v2/inference/deployments/rpt",
            "configurationId": "c1", "configurationName": "c1", "scenarioId": "foundation-models", "status": "RUNNING",
            "targetStatus": "RUNNING", "createdAt": "2026-11-02T08:00:00Z", "modifiedAt": "2026-11-02T08:00:00Z",
            "details": {"resources": {"backend_details": {"model": {"name": "sap-rpt-1.6", "version": "latest"}}}}}]})
    def do_POST(self):
        body = self.rfile.read(int(self.headers["Content-Length"]))
        if self.path.endswith("/oauth/token"):
            return self.send({"access_token": "t1", "expires_in": 7199})
        table = pd.DataFrame(json.loads(body)["columns"])
        ctx, qry = table[table.LATE != "[PREDICT]"], table[table.LATE == "[PREDICT]"]
        preds = []
        for _, row in qry.iterrows():
            near = ctx[ctx.VENDOR == row.VENDOR].head(5) if (ctx.VENDOR == row.VENDOR).any() else ctx.head(5)
            label, count = Counter(near.LATE).most_common(1)[0]
            delays = near.DELAY_DAYS.astype(float)
            preds.append({"PO_ITEM": row.PO_ITEM,
                          "LATE": [{"prediction": label, "confidence": round(count / len(near), 2), "confidence_interval": None}],
                          "DELAY_DAYS": [{"prediction": round(delays.mean(), 1), "confidence": None,
                                          "confidence_interval": [float(delays.min()), float(delays.max())]}]})
        self.send({"id": "r1", "status": {"code": 0, "message": "ok"}, "predictions": preds,
                   "explanations": {"top_column_scores": [{"VENDOR": 0.61, "LEAD_DAYS": 0.22, "MATL_GROUP": 0.09}] * len(preds),
                                    "top_relevant_context_rows": [[0, 1]] * len(preds)},
                   "metadata": {"num_rows": len(table), "num_columns": len(table.columns),
                                "num_predictions": 2 * len(preds), "num_query_rows": len(preds)}})
    def log_message(self, *args): pass

server = ThreadingHTTPServer(("127.0.0.1", 0), StandIn)
threading.Thread(target=server.serve_forever, daemon=True).start()
BASE = f"http://127.0.0.1:{server.server_port}"
os.environ["AICORE_SERVICE_KEY"] = json.dumps({"clientid": "demo", "clientsecret": "demo", "url": BASE,
                                               "serviceurls": {"AI_API_URL": BASE}})
os.environ["AICORE_RESOURCE_GROUP"] = "finance-invoice-ai"

from gen_ai_hub.proxy.native.sap import PredictionConfig, RPTClient, RPTRequest, TargetColumn
from gen_ai_hub.proxy.native.sap.models import ExplanationConfig

# 2. The request: context rows first, then query rows; columns format; explicit data types
SCHEMA = {"PO_ITEM": "string", "VENDOR": "string", "MATL_GROUP": "string", "PLANT": "string",
          "ORDER_QTY": "numeric", "LEAD_DAYS": "numeric", "LATE": "string", "DELAY_DAYS": "numeric"}
def request_for(batch: pd.DataFrame) -> RPTRequest:
    table = pd.concat([context, batch])
    return RPTRequest(
        prediction_config=PredictionConfig(
            target_columns=[TargetColumn(name="LATE", prediction_placeholder="[PREDICT]", task_type="classification"),
                            TargetColumn(name="DELAY_DAYS", prediction_placeholder="[PREDICT]", task_type="regression")],
            explanations=ExplanationConfig(top_column_scores=3)),
        index_column="PO_ITEM",                              # identifies rows; not used as a feature
        columns={c: table[c].tolist() for c in table.columns},
        data_schema={c: {"dtype": t} for c, t in SCHEMA.items()})

# 3. Batches: a call takes at most 512 query rows (SAP-RPT-1.6); 5 here to show the loop
client, results, MAX_QUERY_ROWS = RPTClient(), [], 5
for start in range(0, len(query), MAX_QUERY_ROWS):
    response = client.predict(body=request_for(query.iloc[start:start + MAX_QUERY_ROWS]), model_name="sap-rpt-1.6")
    results += [{"PO_ITEM": p["PO_ITEM"], "LATE": p["LATE"][0].prediction, "conf": p["LATE"][0].confidence,
                 "DELAY": p["DELAY_DAYS"][0].prediction, "range": p["DELAY_DAYS"][0].confidence_interval}
                for p in response.predictions]
print(f"calls: {-(-len(query) // MAX_QUERY_ROWS)} | context rows: {len(context)} | "
      f"top columns: {response.explanations.top_column_scores[0]}")
out = pd.DataFrame(results).merge(truth[["PO_ITEM", "VENDOR", "LATE", "DELAY_DAYS"]], on="PO_ITEM", suffixes=("", "_true"))
print(out[["PO_ITEM", "VENDOR", "LATE", "conf", "LATE_true", "DELAY", "DELAY_DAYS"]].to_string(index=False))

# 4. Worth paying for? Compare with the simplest baseline: "always on time", average delay
acc = (out.LATE == out.LATE_true).mean()
base_acc = (out.LATE_true == context.LATE.mode()[0]).mean()
mae = (out.DELAY - out.DELAY_DAYS).abs().mean()
base_mae = (context.DELAY_DAYS.mean() - out.DELAY_DAYS).abs().mean()
caught = ((out.LATE == "Yes") & (out.LATE_true == "Yes")).sum()       # the cases the business cares about
print(f"LATE accuracy {acc:.2f} vs baseline {base_acc:.2f} | late items caught: {caught}/{(out.LATE_true == 'Yes').sum()} "
      f"vs baseline 0 | DELAY error {mae:.1f} days vs baseline {base_mae:.1f}")
server.shutdown()
```

```output
calls: 2 | context rows: 60 | top columns: {'VENDOR': 0.61, 'LEAD_DAYS': 0.22, 'MATL_GROUP': 0.09}
      PO_ITEM VENDOR LATE  conf LATE_true  DELAY  DELAY_DAYS
4500000900-10   V102   No   1.0        No    0.0         0.0
4500000901-10   V101   No   0.8        No    1.9         0.0
4500000902-10   V104   No   1.0        No    0.0         0.0
4500000903-10   V103  Yes   0.8       Yes    5.0        10.7
4500000904-10   V103  Yes   0.8        No    5.0         0.0
4500000905-10   V101   No   0.8        No    1.9         0.0
4500000906-10   V102   No   1.0        No    0.0         0.0
4500000907-10   V104   No   1.0        No    0.0         0.0
LATE accuracy 0.88 vs baseline 0.88 | late items caught: 1/1 vs baseline 0 | DELAY error 1.8 days vs baseline 2.8
```

✅ *Verified: run with Python 3.12 and sap-ai-sdk-gen 7.6.0 against a local stand-in; output as shown (details at the end).*

- **Accuracy ties the baseline (0.88), yet the predictions are more useful.** Only one item was really late, and the model caught it while "always on time" misses it by definition. With rare outcomes, measure what the business cares about (late items caught), not accuracy (chapter 12).
- **Two targets in one call:** `LATE` (classification, with confidence) and `DELAY_DAYS` (regression, with a range). RPT-1.5 and 1.6 predict targets jointly, and SAP notes results can differ from predicting each target separately.
- **Batching keeps the same context** and splits the query rows (512 per call for 1.6; 5 here to show two calls).
- **Explanations** say which columns weighed most (`VENDOR` here). Useful for review, but they are not proof of cause.

> [!WARNING]
> **⚠️ SAP's examples and the installed SDK disagree**
> - **SAP's SDK docs example fails on 7.6.0.** `TargetColumn(name="DISCOUNT_RATE", task_type="regression")` raises "Field required: prediction_placeholder", because the placeholder is now mandatory. Tested; pass `prediction_placeholder="[PREDICT]"`.
> - **The docs lag the package.** SAP's SDK docs (7.2.0) show no `top_k`, `explanations`, `context_mode` or `confidence_interval`; the installed 7.6.0 has them all, as used above.
> - **SAP's tutorial** uses `sap-rpt-1-small` (retiring), and its notebook links are still placeholders.
> - **Rows per call:** the RPT-1 Help page and the tutorial say 128; the 1.5 and 1.6 pages say 512. Read the limit for the model you deploy.

## 13.6 TabPFN-3.5 Plus

Prior Labs' model takes training data and test data separately (`x_train`, `y_train`, `x_test`) and handles far larger tables than RPT. The SDK has **no TabPFN client in 7.6.0**, so post the documented JSON yourself, using the SDK's proxy client for the token and deployment lookup:

```python
# tabpfn_rest.py: TabPFN-3.5 Plus on AI Core. The SDK has no TabPFN client (7.6.0), so this uses the SDK's proxy
# client for the token and deployment lookup, and posts the documented JSON. Local stand-in. Run: python tabpfn_rest.py
import json, os, threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import httpx

sent = {}
class StandIn(BaseHTTPRequestHandler):           # AI Core + a TabPFN deployment (canned probabilities)
    def send(self, body):
        self.send_response(200); self.send_header("Content-Type", "application/json"); self.end_headers()
        self.wfile.write(json.dumps(body).encode())
    def do_GET(self):
        self.send({"count": 1, "resources": [{"id": "pfn", "deploymentUrl": f"{BASE}/v2/inference/deployments/pfn",
            "configurationId": "c1", "configurationName": "c1", "scenarioId": "foundation-models", "status": "RUNNING",
            "targetStatus": "RUNNING", "createdAt": "2026-11-02T08:00:00Z", "modifiedAt": "2026-11-02T08:00:00Z",
            "details": {"resources": {"backend_details": {"model": {"name": "tabpfn-3.5-plus", "version": "2609"}}}}}]})
    def do_POST(self):
        body = self.rfile.read(int(self.headers["Content-Length"]))
        if self.path.endswith("/oauth/token"):
            return self.send({"access_token": "t1", "expires_in": 7199})
        sent.update(path=self.path, body=json.loads(body))
        self.send({"prediction": [[0.83, 0.17], [0.21, 0.79], [0.55, 0.45]], "model_id": "tabpfn-3.5-plus",
                   "metadata": {"task": "classification", "classes": ["No", "Yes"], "test_set_num_rows": 3,
                                "test_set_num_cols": 3, "n_estimators": 8}})
    def log_message(self, *args): pass

server = ThreadingHTTPServer(("127.0.0.1", 0), StandIn)
threading.Thread(target=server.serve_forever, daemon=True).start()
BASE = f"http://127.0.0.1:{server.server_port}"
os.environ["AICORE_SERVICE_KEY"] = json.dumps({"clientid": "demo", "clientsecret": "demo", "url": BASE,
                                               "serviceurls": {"AI_API_URL": BASE}})
os.environ["AICORE_RESOURCE_GROUP"] = "finance-invoice-ai"

from gen_ai_hub.proxy import get_proxy_client

proxy = get_proxy_client("gen-ai-hub")
deployment = proxy.select_deployment(model_name="tabpfn-3.5-plus")       # newest running TabPFN deployment
body = {
    "task_config": {"task": "classification",
                    "tabpfn_config": {"n_estimators": 8, "categorical_features_indices": [0, 2], "random_state": 0},
                    "predict_params": {"output_type": "probas"}},
    "x_train": {"VENDOR": ["V101", "V103", "V105", "V102", "V103", "V104"],          # open items, paid on time or not
                "AMOUNT": [1200.0, 56000.0, 8800.0, 430.0, 21000.0, 3100.0],
                "TERMS": ["NT30", "NT60", "NT30", "NT14", "NT60", "NT30"]},
    "y_train": {"PAID_LATE": ["No", "Yes", "Yes", "No", "Yes", "No"]},                # exactly one column
    "x_test": {"VENDOR": ["V102", "V105", "V101"], "AMOUNT": [900.0, 15000.0, 40000.0], "TERMS": ["NT14", "NT30", "NT60"]}}
reply = httpx.post(deployment.url + "/predict", json=body, headers=proxy.request_header, timeout=60).json()

print("POST", sent["path"].split("/deployments/")[1], "| task:", sent["body"]["task_config"]["task"])
classes = reply["metadata"]["classes"]
for vendor, probs in zip(body["x_test"]["VENDOR"], reply["prediction"]):
    best = max(range(len(classes)), key=probs.__getitem__)
    print(f"  {vendor}: {classes[best]} ({probs[best]:.0%})" + ("  <- close call, review" if max(probs) < 0.6 else ""))
server.shutdown()
```

```output
POST pfn/predict | task: classification
  V102: No (83%)
  V105: Yes (79%)
  V101: No (55%)  <- close call, review
```

✅ *Verified: run with Python 3.12 and sap-ai-sdk-gen 7.6.0 (proxy client) against a local stand-in; output as shown (details at the end).*

- **`task_config` settings:**
  - `task` is `classification` or `regression`
  - `tabpfn_config` sets the estimator count (1–8, default 8), categorical columns, `random_state` and similar
  - `predict_params.output_type` is `probas`, `preds` or `top_k` for classification, and `mean`, `median`, `quantiles` and more for regression
- **Large files:** send multipart parts `x_train`, `y_train` and `x_test` as Parquet or CSV, plus a `request` JSON part. SAP recommends this.
- **Flag close calls** (55% here) for human review instead of acting on them.
- **Prior Labs' tips:**
  - predict many rows in one call, since one row at a time is far slower and dearer
  - don't scale or one-hot encode
  - missing values are fine

| Pick | When |
|---|---|
| **SAP-RPT-1.6** | Typical SAP tables up to a few thousand context rows, low latency, explanations |
| **SAP-RPT-1.6-large** | Harder cases, many classes (up to 5,000), more context |
| **TabPFN-3.5 Plus** | Very large tables (up to 1M rows, 2,000 columns), high-cardinality IDs, free-text columns |
| Both | SAP: "mix and match" by accuracy, latency, cost and explainability; compare on your own test set |

**TabPFN as a tool for an agent** (SAP tutorial *Add Prior Labs TabPFN-3.5 Plus on SAP AI Core to your AI Agent*)

The pattern: the tabular model does the numbers, the LLM only explains them.

1. The user asks for predictions and a report.
2. The LLM calls a tool that posts to TabPFN's `/predict`: once per target, for example `DELAY_DAYS` (regression) and `LATE` (classification).
3. The LLM turns the predictions into the report.

```python
# SAP's tutorial pattern, shortened. call_tabpfn builds x_train / y_train / x_test as above;
# payload is the table: past rows, plus the new rows with "[PREDICT]" in the target columns
from langchain.agents import create_agent
from langchain.tools import tool
from gen_ai_hub.proxy.langchain import init_llm

model = init_llm("gpt-4o-mini", max_tokens=800)      # the default, 256 tokens, is short for a report

@tool
def run_tabpfn_predictions() -> str:
    """Run TabPFN-3.5 Plus predictions for shipment delay days (DELAY_DAYS) and on-time status (LATE).
    Returns a JSON string with predictions for all test rows."""
    return call_tabpfn(payload)          # the docstring is what the LLM reads to decide when to call it

system_prompt = """You are a senior e-commerce logistics analyst.
Summarise the TabPFN predictions in an operations report.
You rely exclusively on the model predictions provided — never estimate or adjust values yourself."""

forecast_agent = create_agent(model=model, tools=[run_tabpfn_predictions], system_prompt=system_prompt)

question = "Run the TabPFN predictions and write a concise operations summary."
result = forecast_agent.invoke({"messages": [{"role": "user", "content": question}]})
for message in result["messages"]:                   # question, tool call, tool result, report
    message.pretty_print()
```

```output
================================ Human Message =================================

Run the TabPFN predictions and write a concise operations summary.
================================== Ai Message ==================================
Tool Calls:
  run_tabpfn_predictions (call_1)
 Call ID: call_1
  Args:
================================= Tool Message =================================
Name: run_tabpfn_predictions

{"predictions": {"DELAY_DAYS": [{"PO_ITEM": "4500000902-10", "VENDOR": "V104", "DELAY_DAYS": 0.0}, {"PO_ITEM": "4500000903-10", "VENDOR": "V103", "DELAY_DAYS": 5.0}, {"PO_ITEM": "4500000905-10", "VENDOR": "V101", "DELAY_DAYS": 1.9}], "LATE": [{"PO_ITEM": "4500000902-10", "VENDOR": "V104", "LATE": "No"}, {"PO_ITEM": "4500000903-10", "VENDOR": "V103", "LATE": "Yes"}, {"PO_ITEM": "4500000905-10", "VENDOR": "V101", "LATE": "No"}]}}
================================== Ai Message ==================================

Operations report
Predicted late: 4500000903-10 (vendor V103, average delay 5.0 days).
Predicted on time: 4500000902-10 (vendor V104, average delay 0.0 days); 4500000905-10 (vendor V101, average delay 1.9 days).
```

✅ *Verified: LangChain's agent loop, the tool call and one `/predict` post per target ran for real against local stand-ins. 13.5's neighbour rule plays TabPFN on three of its items, and the report's wording is scripted (details at the end).*

- **The two answers can look contradictory.** 4500000905-10 is predicted on time, yet with an average delay of 1.9 days. `LATE` is the likeliest class and `DELAY_DAYS` a mean, each from its own call.
- **The prompt line that matters:** "rely exclusively on the model predictions — never estimate or adjust values yourself". Without it, an LLM may "correct" numbers it finds odd.
- **Keep linked targets out of the features.** The tutorial leaves `DELAY_DAYS` out when predicting `LATE`: a delay of 0 means on time, so it would give the answer away. This is the same leakage rule as in 13.10.
- **Interview line:** "a specialised model produces the figures and the LLM writes the explanation, so the LLM never invents numbers."

## 13.7 Getting SAP data in

| Prediction | Context data (examples) | Target |
|---|---|---|
| Late delivery | PO items with vendor, material group, plant, quantities, lead time, and actual versus planned goods receipt | Late yes/no, delay days |
| Payment delay | Open and cleared customer items: amount, terms, dunning level, history | Paid late, days late |
| Account assignment | Past invoice lines: vendor, text, amount, company code | Cost centre / GL account |

- **Read through released APIs or CDS views** (Part 4), not raw table dumps. Keep the context current (the last 6–12 months, for example).
- **Prepare columns:**
  - ISO dates
  - consistent types
  - drop IDs except the index
  - keep text short, with codes rather than long descriptions
- **Leave out personal data** you don't need. The playground's terms forbid it outright.
- **Sample the context:** SAP's tutorial says 1,000 to 2,000 randomly sampled rows are usually enough. Make sure rare outcomes appear.

## 13.8 Other entry points

| Route | What it is | Watch |
|---|---|---|
| **SAP-RPT playground** (rpt.cloud.sap) | Free web UI and API to try SAP-RPT-1.6 | Its terms: evaluation only, no personal data, inputs may be used to train models, no publishing of outputs or benchmarks, and no automated access, MCP and agent frameworks included |
| **Tabular orchestration** | AI Core picks the context for you from a registered source (the Tabular Context Registry), called via `/v1/predict` with camelCase fields | SAP's blog (Sep 2026): RPT-1.6 support planned end of September, TabPFN from November |
| **HANA Cloud SQL** | SAP Learning names a SQL route to RPT from HANA Cloud | Pointer only; see SAP Learning |
| **sap-rpt-1-oss** (Hugging Face) | The open research model (formerly ConTextTab) to run yourself | Research use only; best with an 80 GB GPU |
| **TabPFN open weights** (`pip install tabpfn`) | Run TabPFN locally | Weights for 2.5 to 3.5 are non-commercial; production needs Prior Labs' commercial terms |

**Tabular orchestration in practice** (SAP tutorial *Tabular AI Orchestration in SAP AI Core*)

AI Core retrieves the context rows for you from a registered dataset, so the request carries only the rows to predict. It is RAG for tables.

- **Three pieces in AI Core:**
  - a `tabular-orchestration` deployment. It is a *virtual* deployment, but it still counts against your deployment quota.
  - the **Context Registry**, which knows where your data lives;
  - the tabular model, for example `sap-rpt-1.5-large`.
- **Register three objects in this order** (each one asynchronously):
  1. a **data destination**: where the data lives (the tutorial uses SAP HANA Data Lake Files);
  2. a **tabular artifact**: which file, plus its CSN schema;
  3. a **scenario configuration**: the name your predictions refer to.
- **Data lake access is by certificate.**
  - `401 … may not be registered in HDL`: an administrator must register your resource group's certificate subject pattern in HANA Cloud Central.
  - `400`: you are authorised, but the path is wrong.

```json
{
  "modelName": "sap-rpt-1.5-large",
  "scenarioConfigName": "<your scenario configuration>",
  "predictionConfig": {"targetColumns": [
    {"name": "Location", "predictionPlaceholder": "[PREDICT]", "taskType": "classification"}]},
  "columns": {"Car Brand": ["Hyundai", "Maruti"], "Price": ["330399", "350199"],
              "Location": ["[PREDICT]", "[PREDICT]"]},
  "contextSelectionConfig": {"strategy": "random", "numRows": 100}
}
```

- **Only columns listed in `targetColumns` are filled.** A `[PREDICT]` anywhere else is silently ignored.

| `contextSelectionConfig.strategy` | What it does | Note |
|---|---|---|
| `random` | Random rows from the dataset (the default) | `numRows` sets how many |
| `heuristic` | Picks rows similar to the query rows | Needs `indexColumn`, **inside** `contextSelectionConfig` |
| `auto` | The service chooses | — |
| `none` | No retrieval | You send at least two context rows yourself |

- **`topK`** in a target column returns several candidate values per cell.
- **The response** gives each prediction with a confidence. `metadata.num_rows` shows how many context rows were actually retrieved.
- **Judge a strategy by comparing it with `random`.** Weak retrieval tends to return the dataset's most common value with low confidence; good retrieval gives more varied predictions with higher confidence. If it doesn't beat `random`, retrieval isn't helping for that query set.
- **Endpoint:** SAP's tutorial posts to `<deployment URL>/predict` (`/v2/inference/deployments/<id>/predict`), while the table above names `/v1/predict`. Check which one your tenant's deployment accepts.

## 13.9 In production

| Concern | Practice |
|---|---|
| **RPT-1 retirement (31 Dec 2026)** | Move to `sap-rpt-1.6`; re-run your evaluation set before switching (chapter 12) |
| Context selection | Recent, representative rows with every outcome present; same context per batch for consistent answers |
| Quality | A labelled holdout set; measure what matters (caught cases, error in days), always against a baseline |
| Confidence | Act automatically above a threshold; route the rest to people |
| Audit | Store request ID, model version, context snapshot reference, predictions and explanation scores |
| Cost and latency | One call per batch, not per row; use the cost calculator; not for sub-200 ms paths |

## 13.10 Added by Claude, not from the sources

- **Start with a decision, not a model.** "Expedite POs the model flags as late with over 80% confidence" is testable; "predict delays" is not.
- **Freeze a context snapshot per release.** Predictions depend on the context rows. Keep the exact set (or its query) versioned, or results can't be reproduced.
- **Watch for leakage.** Never put columns into the context that are only known after the outcome (actual goods-receipt date when predicting lateness), or the model will look perfect in tests and fail live.
- **Combine with an LLM.** Let the tabular model decide ("late, 0.85") and an LLM write the supplier email from that decision (chapters 8 and 9).

## 13.11 Interview corner

**What interviewers listen for:** in-context learning on tables, model choice and limits, request design (context, placeholders, schema), honest evaluation against baselines, and data preparation from SAP.

### 🟢 Basic

<details class="qa"><summary>What is SAP-RPT and how does it predict without training?</summary>

- A pretrained relational transformer for tables; you send example rows with outcomes plus rows marked `[PREDICT]`.
- It returns predictions with confidence (classification) or ranges (regression) in one call.
- *Stronger answer:* name the current version (1.6), its limits (512 query rows, 10 targets, 100/256 columns) and the RPT-1 retirement.

</details>

<details class="qa"><summary>RPT or an LLM for "which cost centre fits this invoice line"?</summary>

- RPT: structured columns, labelled history, explainable column scores, no prompt engineering.
- An LLM fits when the signal is in free text or rules need reasoning.
- *Stronger answer:* evaluate both on the same holdout set; combine (RPT decides, LLM explains).

</details>

### 🟡 Intermediate

<details class="qa"><summary>Your model's accuracy equals the baseline. Is it useless?</summary>

- Not necessarily: with rare outcomes, "always no" scores high accuracy but catches nothing.
- Measure recall of the rare class, cost-weighted errors, or error in days.
- *Stronger answer:* set the metric from the business decision before testing, and compare against the baseline on that metric.

</details>

<details class="qa"><summary>How do you choose context rows?</summary>

- Recent, representative, all outcomes present; 500–2,000 for RPT-1.6 (more for large).
- Same context across batches; versioned snapshot for reproducibility; no leakage columns.
- *Stronger answer:* for very large histories use the tabular context registry or TabPFN, and test context size against quality.

</details>

### 🔴 Senior

<details class="qa"><summary>Design payment-delay prediction for 30 company codes.</summary>

- Data from released APIs/CDS: open and cleared items, terms, dunning, customer history; cleaned and sampled per company code.
- RPT-1.6 (or TabPFN for very large books) behind a service that batches, stores predictions, confidence and explanations.
- Holdout evaluation per company code against baselines; confidence thresholds for automatic actions; a migration plan for model versions.
- *Stronger answer:* feed results into collections workflows with human review below the threshold, and track money recovered, not accuracy.

</details>

> [!TIP]
> **🧩 Design question:** Accounts payable wants a GL account suggested for every incoming invoice line (about 3,000 a day, 400 possible accounts). Choose the model and variant, the context strategy, the request shape and batching, and how you'd prove it's ready.

## Cheat sheet

| Need | Value |
|---|---|
| Deploy RPT | `foundation-models`, `aicore-sap`, `modelName` `sap-rpt-1.6` / `sap-rpt-1.6-large` |
| Deploy TabPFN | `prior-labs`, `tabpfn-3.5-plus`, version `2609` |
| Endpoint | `{deploymentUrl}/predict` (RPT also `/predict_parquet`) |
| RPT request | `prediction_config.target_columns[{name, prediction_placeholder, task_type, top_k}]`, `index_column`, `rows` or `columns`, `data_schema` |
| RPT limits (1.6) | ≥ 2 context rows, ≤ 512 query rows, ≤ 10 targets, 100 (large: 256) columns |
| Python | `RPTClient().predict(body=RPTRequest(...), model_name="sap-rpt-1.6")` |
| TabPFN request | `task_config` + `x_train`, `y_train`, `x_test` (or multipart Parquet) |
| Evaluate | holdout + baseline + the metric the business cares about |

## Recap

- Tabular foundation models predict from example rows in the request; no training run.
- On SAP: SAP-RPT-1.6 and 1.6-large (RPT-1 retires 31 Dec 2026), TabPFN-3.5 Plus for very large tables, plus RPT-TS and RPT-Decisions.
- RPT requests: context first, `[PREDICT]` cells, explicit types, index column, up to 512 query rows and 10 targets.
- In Python: `RPTClient` for RPT; REST with the SDK's proxy client for TabPFN.
- Always compare with a baseline on the metric that matters; accuracy can hide value.
- SAP's examples lag the SDK: pass `prediction_placeholder` explicitly and use 1.6 names.

## Practice

1. In `rpt_late_delivery.py`, raise `MAX_QUERY_ROWS` to 512. How many calls are made now?
2. Add a leakage column `GR_DATE_ACTUAL` to the context. Why would results look too good?
3. Change `tabpfn_rest.py` to regression: predict `DAYS_LATE` with `output_type` `quantiles` and `[0.1, 0.5, 0.9]`.
4. Write the `columns` payload for three invoice lines with `GL_ACCOUNT` to predict, `top_k` 3.

## How this chapter was checked

- **Added on 21 Dec 2026, at Hitesh's request,** from SAP's tutorials *Tabular AI Orchestration in SAP AI Core* and *Add Prior Labs TabPFN-3.5 Plus on SAP AI Core to your AI Agent* (SAP AI chapters 28 and 29, read in full): tabular orchestration in 13.8, TabPFN as an agent tool in 13.6. The agent code was first run on 22 Dec 2026 (below); the JSON example parses. The tutorial's `/predict` path and this chapter's `/v1/predict` are both kept, with a note.
- **Read in full on 20 Dec 2026:**
  - SAP Help, generative AI guide:
    - *SAP-RPT-1* and its example payloads, *SAP-RPT-1.5*, *SAP-RPT-1.6*, *SAP RPT 1.6 Explainability*
    - *SAP-RPT-TS* and its request overview, *SAP-RPT-Decisions*
    - *Prior Labs* and *TabPFN-3.5 Plus*, *Tabular AI*
  - SAP Cloud SDK for AI (Python), the *SAP RPT-1 Models* section and the `proxy.native.sap` API reference
  - SAP Developer Center, *Strategic Prediction with SAP RPT-1* (Jul 2026)
  - SAP Learning: *Introduction to SAP-RPT and Prior Labs TabPFN*, *Introducing the SAP-RPT Model*
  - SAP product pages *SAP-RPT* and *Tabular AI*; SAP News on TabPFN-3.5 Plus (Sep 2026) and the linked SAP Community posts
  - SAP-RPT playground docs (rpt.cloud.sap/docs, including the terms)
  - Prior Labs TabPFN README and docs; Hugging Face, `sap-rpt-1-oss` model card
- **Read partly:** SAP Help *Supported Models* (no RPT rows; it points to SAP Note 3437766).
- **Not read:**
  - the SAP-RPT model cards and the Postman collection (PDF or file downloads)
  - SAP Note 3437766 (login)
  - the tabular orchestration setup pages
  - the SAP Learning lesson URL from the plan (404; the current lesson was read instead)
- **Inspected:** `gen_ai_hub.proxy.native.sap` in the installed SDK 7.6.0. There is no TabPFN client in the package.
- **Run with Python 3.12 and the installed SDK:**
  - `rpt_late_delivery.py` and `tabpfn_rest.py` against local stand-ins (the RPT stand-in uses a neighbour rule, not RPT)
  - SAP's `TargetColumn` example, which failed
  - outputs as shown
- **Run against local stand-ins (22 Dec 2026):** the agent block in 13.6, with LangChain 1.5.3 and `sap-ai-sdk-gen` 7.6.0.
  - **Real:** the agent loop, the tool call, and one `/predict` post per target. The table is split the way SAP's `call_tabpfn` does it: 60 past items and 3 new ones from 13.5, with no target column among the features.
  - **Stand-ins:** 13.5's neighbour rule for TabPFN, and a model that asks for the tool, then fills a fixed text with the tool's numbers.
  - **Added to the code:** `model`, which wasn't defined, and the last lines, which run the agent. Before, the block only set it up.
- **Checked, not run:** the JSON blocks are valid. Real calls need AI Core with an Extended plan.
- **Differences in SAP's material, handled above:**
  - 128 versus 512 query rows
  - class limits (1,024 versus 1,023, and 1.6 shown with 1.0 numbers in one lesson)
  - model naming
  - release dates
  - "no time series" versus the SAP-RPT-TS model
  - TabPFN "3.5" versus "3.5 Plus"
  - tutorial placeholders and duplicate step numbers

## Sources and further reading

**SAP Help and SDK**
- SAP Help, *SAP-RPT-1.6*: https://help.sap.com/docs/sap-ai-core/generative-ai/sap-rpt-1-6
- SAP Help, *Example Payloads for Inferencing SAP-RPT-1*: https://help.sap.com/docs/sap-ai-core/generative-ai/example-payloads-for-inferencing-sap-rpt-1
- SAP Help, *SAP RPT 1.6 Explainability*: https://help.sap.com/docs/sap-ai-core/generative-ai/explainability-92a0ffe903ef4554adb44849e979fad4
- SAP Help, *TabPFN-3.5 Plus*: https://help.sap.com/docs/sap-ai-core/generative-ai/tabpfn-3-5-plus
- SAP Help, *SAP-RPT-TS*: https://help.sap.com/docs/sap-ai-core/generative-ai/sap-rpt-ts
- SAP Cloud SDK for AI (Python), `gen_ai_hub.proxy.native.sap`: https://help.sap.com/doc/generative-ai-hub-sdk/CLOUD/en-US/_api_doc/gen_ai_hub.proxy.native.sap.html

**SAP tutorial, learning, product**
- SAP Developer Center, *Strategic Prediction with SAP RPT-1*: https://developers.sap.com/tutorials/ai-core-genaihub-sap-rpt-model-usage
- SAP Developer Center, *Tabular AI Orchestration in SAP AI Core* (the tabular orchestration part of 13.8): https://developers.sap.com/tutorials/ai-core-tabular-ai-orchestration
- SAP Developer Center, *Add Prior Labs TabPFN-3.5 Plus on SAP AI Core to your AI Agent* (the agent part of 13.6): https://developers.sap.com/tutorials/ai-core-prior-labs-langgraph
- SAP Learning, *Introducing the SAP-RPT Model*: https://learning.sap.com/courses/ai-powered-data-modeling-with-sap-hana-cloud/introducing-the-sap-rpt-model_a1aaa7e4-4cbf-4fd8-b021-1a4fba64e5fc
- SAP, *SAP-RPT*: https://www.sap.com/products/artificial-intelligence/sap-rpt.html
- SAP, *Tabular AI*: https://www.sap.com/products/artificial-intelligence/tabular-ai.html
- SAP News, *TabPFN-3.5 Plus Now Available in SAP AI Core*: https://news.sap.com/2026/09/tabpfn-35-plus-now-available-sap-ai-core-instant-business-predictions/
- SAP-RPT playground docs: https://rpt.cloud.sap/docs

**Prior Labs and open models**
- Prior Labs, TabPFN: https://github.com/PriorLabs/TabPFN
- Hugging Face, *sap-rpt-1-oss*: https://huggingface.co/SAP/sap-rpt-1-oss

Previous: [Evaluating generative AI](evaluating-generative-ai.md) · Next: [Documents: Document AI from Python](documents-document-ai-python.md)
