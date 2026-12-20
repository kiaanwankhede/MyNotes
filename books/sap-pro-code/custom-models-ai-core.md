# Custom models on AI Core

*Your own model on SAP AI Core, from training code to a running endpoint: the training and serving containers, batch scoring, the templates that tie them together, the Python that drives data to deployment, an open LLM on a GPU, and what it costs. Every script runs locally against stand-ins, including where SAP's own tutorials no longer run.*

## 15.1 Custom models in five bullets

- **SAP's last resort.** SAP's Architecture Center (Oct 2026) puts three approaches in order:
  1. SAP-RPT (chapter 13)
  2. HANA PAL/APL in the database
  3. custom models on AI Core, "when custom or customer-specific model training is required and foundation models cannot meet the use case needs"
- **What you bring:**
  - a training container and a serving container (one image can hold both)
  - YAML templates in a Git repository
  - data in your own object store
- **What AI Core runs:**
  - training and batch steps as **Argo workflows** (*executions*)
  - servers with **KServe** (*deployments*)
  - model files as *artifacts*, plus metrics, logs and scaling
- **The documentation moved.** SAP Help now has a separate **Predictive AI** guide for AI Core (build of 19 Dec 2026), and the train-and-deploy pages left the service guide.
- **Plans:**
  - the *standard* plan runs your models on **resource plans**
  - **instance types** (newer hardware, SAP's recommendation) and the generative AI hub need the *extended* plan
  - you can upgrade from standard to extended, never back

```mermaid
flowchart LR
    G["Git repo:<br/>templates"] -->|"sync ~3 min"| A["AI Core"]
    R["Docker registry:<br/>image"] --> A
    O["Object store:<br/>ai://default/..."] --> E
    A --> E["Execution<br/>(Argo): train.py"]
    E -->|"metrics"| M["Metrics"]
    E -->|"output artifact"| MA["Model artifact"]
    MA --> B["Execution:<br/>batch_score.py"]
    MA --> D["Deployment<br/>(KServe): serve.py"]
    D --> U["deploymentUrl<br/>/v2/predict"]
    B --> RS["Result artifact:<br/>predictions.csv"]
```

## 15.2 The moving parts

| Part | What it is | API (SAP Help) |
|---|---|---|
| Git repository + application | Your templates; AI Core syncs the folder about every 3 minutes | `POST /v2/admin/repositories`, `POST /v2/admin/applications` |
| Docker registry secret | Pull credentials; the registry must be reachable from the internet (Docker Hub: `https://index.docker.io`) | `POST /v2/admin/dockerRegistrySecrets` |
| Object store secret | Where data and models live. **One must be named `default`**, or training outputs fail | `POST /v2/admin/objectStoreSecrets` |
| WorkflowTemplate | Training and batch steps: image, inputs, outputs, machine | YAML in Git |
| ServingTemplate | The model server: image, replicas, machine, model input | YAML in Git |
| Artifact | A registered dataset, model or result: `ai://<secret>/<path>` | `POST /v2/lm/artifacts` |
| Configuration | A template plus parameter values and artifact bindings | `POST /v2/lm/configurations` |
| Execution / deployment | One run / one running server | `POST /v2/lm/executions`, `/deployments` |

- **Artifact URLs:** `ai://default/po-delay/data` means `<bucket>/<pathPrefix>/po-delay/data` of the secret named `default`. The `endpoint` of an S3 secret is a bare host name, without `https://`.
- **Limits** (SAP Help):
  - 50 workflow templates and 50 serving templates per tenant
  - executions queue once the tenant's pod quota ("at least 50 pods") is reached
  - deployments and replicas have a default quota (raise it with a ticket on component CA-ML-AIC)
  - 50 resource groups per tenant
- **Store no secrets in the Git repository.** SAP says the sync fails if it finds any.

## 15.3 Training code

The training container reads the dataset from the input path, takes hyperparameters from environment variables, logs metrics and writes the folder that becomes the model artifact. The example predicts delivery delays in days from purchase-order history.

```python
# make_data.py: synthetic PO history shared by the chapter's scripts (EKKO/EKPO + goods receipts in real life)
import numpy as np, pandas as pd

def po_history(n=600, seed=7) -> pd.DataFrame:
    rng = np.random.RandomState(seed)
    vendor = rng.choice(["V101", "V102", "V103", "V104", "V105"], n)
    lead = rng.randint(5, 40, n)
    delay = np.where(np.isin(vendor, ["V103", "V105"]), rng.gamma(3, 2, n), rng.gamma(1, 1, n)) + (lead < 10) * 2
    return pd.DataFrame({"VENDOR": vendor, "MATL_GROUP": rng.choice(["PACK", "ELEC", "CHEM"], n),
                         "PLANT": rng.choice(["1000", "2000"], n), "ORDER_QTY": rng.randint(10, 500, n),
                         "LEAD_DAYS": lead, "DELAY_DAYS": delay.round(1)})
```

```python
# train.py: the training container's code, run by AI Core as an execution. Reads the dataset artifact, trains a
# delivery-delay model, logs metrics, writes the model artifact. Paths and parameters come from the template.
import json, os
from datetime import datetime, timezone
import joblib, pandas as pd, sklearn
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import GradientBoostingRegressor
from sklearn.metrics import mean_absolute_error
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder
from ai_core_sdk.models import Metric, MetricCustomInfo, MetricTag
from ai_core_sdk.tracking import Tracking

DATA_DIR = os.getenv("DATA_DIR", "/app/data")        # the input artifact is copied here (template: inputs path)
MODEL_DIR = os.getenv("MODEL_DIR", "/app/model")     # everything written here becomes the output artifact
MAX_DEPTH = int(os.getenv("MAX_DEPTH", "3"))          # hyperparameters arrive as environment variables
N_ESTIMATORS = int(os.getenv("N_ESTIMATORS", "200"))
CATEGORICAL, NUMERIC, TARGET = ["VENDOR", "MATL_GROUP", "PLANT"], ["ORDER_QTY", "LEAD_DAYS"], "DELAY_DAYS"

df = pd.read_csv(os.path.join(DATA_DIR, "po_history.csv"), dtype={c: str for c in CATEGORICAL})  # codes stay text
X_train, X_test, y_train, y_test = train_test_split(df[CATEGORICAL + NUMERIC], df[TARGET], test_size=0.2, random_state=7)
model = Pipeline([
    ("prep", ColumnTransformer([("cat", OneHotEncoder(handle_unknown="ignore"), CATEGORICAL)], remainder="passthrough")),
    ("gbr", GradientBoostingRegressor(max_depth=MAX_DEPTH, n_estimators=N_ESTIMATORS, random_state=7))])
model.fit(X_train, y_train)
mae = mean_absolute_error(y_test, model.predict(X_test))
baseline = mean_absolute_error(y_test, [y_train.mean()] * len(y_test))  # "always the average": the bar to beat

now = datetime.now(timezone.utc)
tracking = Tracking()             # inside AI Core: writes to this execution; outside: local mode, nothing is stored
tracking.log_metrics([Metric(name="mae_days", value=round(mae, 3), timestamp=now, step=1),
                      Metric(name="baseline_mae_days", value=round(baseline, 3), timestamp=now, step=1)],
                     artifact_name="delaymodel")
tracking.set_tags([MetricTag(name="algorithm", value="GradientBoostingRegressor")])
tracking.set_custom_info([MetricCustomInfo(name="hyperparameters",
                                           value=json.dumps({"max_depth": MAX_DEPTH, "n_estimators": N_ESTIMATORS}))])

os.makedirs(MODEL_DIR, exist_ok=True)
joblib.dump(model, os.path.join(MODEL_DIR, "model.joblib"))     # a flat folder: serving mounts it as /mnt/models
with open(os.path.join(MODEL_DIR, "model_card.json"), "w") as f:
    json.dump({"trained_at": now.isoformat(timespec="seconds"), "rows": len(df), "mae_days": round(mae, 3),
               "baseline_mae_days": round(baseline, 3), "features": CATEGORICAL + NUMERIC,
               "sklearn": sklearn.__version__}, f)
print(f"trained on {len(X_train)} rows: MAE {mae:.2f} days vs baseline {baseline:.2f}; model in {MODEL_DIR}")
```

Run it the way AI Core does: the same environment variables, folders, and a tracking endpoint for the execution (a local stand-in here).

```python
# run_training_locally.py: run train.py the way AI Core does (environment variables, folders, a tracking endpoint
# for the execution), with a local stand-in for that endpoint. Run: python run_training_locally.py
import json, os, subprocess, sys, tempfile, threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from make_data import po_history

received = []
class TrackingEndpoint(BaseHTTPRequestHandler):      # what AI Core provides inside each execution
    def do_PATCH(self):
        received.append((self.path, json.loads(self.rfile.read(int(self.headers["Content-Length"])))))
        self.send_response(204); self.end_headers()
    def log_message(self, *args): pass
server = ThreadingHTTPServer(("127.0.0.1", 0), TrackingEndpoint)
threading.Thread(target=server.serve_forever, daemon=True).start()

data_dir, model_dir = tempfile.mkdtemp(), tempfile.mkdtemp()
po_history().to_csv(os.path.join(data_dir, "po_history.csv"), index=False)
env = {**os.environ, "DATA_DIR": data_dir, "MODEL_DIR": model_dir, "MAX_DEPTH": "3", "N_ESTIMATORS": "200",
       "AICORE_EXECUTION_ID": "e7f3a1c2", "AICORE_TRACKING_ENDPOINT": f"http://127.0.0.1:{server.server_port}"}
run = subprocess.run([sys.executable, "train.py"], env=env, capture_output=True, text=True)
print(run.stdout.strip().replace(model_dir, "<MODEL_DIR>") or run.stderr[-600:])
for path, body in received:                           # one PATCH per Tracking call
    part = next(k for k in ("metrics", "tags", "customInfo") if k in body)
    print(f"PATCH {path} executionId={body['executionId']} {part}={[(i['name'], i['value']) for i in body[part]]}")
print("output artifact files:", sorted(os.listdir(model_dir)))
server.shutdown()
```

Output:

```text
trained on 480 rows: MAE 1.60 days vs baseline 2.52; model in <MODEL_DIR>
PATCH /api/v1/metrics executionId=e7f3a1c2 metrics=[('mae_days', 1.596), ('baseline_mae_days', 2.519)]
PATCH /api/v1/metrics executionId=e7f3a1c2 tags=[('algorithm', 'GradientBoostingRegressor')]
PATCH /api/v1/metrics executionId=e7f3a1c2 customInfo=[('hyperparameters', '{"max_depth": 3, "n_estimators": 200}')]
output artifact files: ['model.joblib', 'model_card.json']
```

✅ *Verified: run with Python 3.12, scikit-learn 1.10.0 and sap-ai-sdk-core 3.5.0 against a local stand-in; output as shown (details at the end).*

- **How `Tracking()` finds the execution:** inside AI Core, `AICORE_EXECUTION_ID` and `AICORE_TRACKING_ENDPOINT` are set, and the SDK sends one `PATCH .../api/v1/metrics` per call, as shown.
- **Outside AI Core it silently drops everything.** It prints only "Enabling local experimentation. Metrics logged will not be persisted anywhere." (tested). SAP's PyPI page says the same.
- **Metric rules** (SAP Help, *Store Metric Data*):
  - names match `[\w-]{1,64}`, so `mae_days` works and "Error Rate" doesn't
  - at most 1,000 metrics, 100 tags, and 100 custom-info entries (5 MB in total)
  - with more than one output model, label each metric `metrics.ai.sap.com/Artifact.name`
  - don't track sensitive data
- **Log a baseline every time.** Here it's "always predict the average delay". The deployment gate in 15.7 uses it.
- **Read SAP codes as text.** Without `dtype=str`, pandas reads plant `1000` as the integer 1000. Serving then receives the string `"1000"`, which matches nothing the model learned (tested). Text types also keep leading zeros such as `0001`.

## 15.4 Serving code

KServe starts the container, copies the model artifact to `/mnt/models` and forwards requests to your port.

```python
# serve.py: the serving container's code. KServe on AI Core starts it (gunicorn, port 9001), copies the model
# artifact to /mnt/models and forwards requests on routes with a /v<number> prefix.
import json, os
import joblib, pandas as pd
from flask import Flask, jsonify, request

MODEL_DIR = os.getenv("MODEL_DIR", "/mnt/models")     # fixed path on AI Core; a flat folder
model = joblib.load(os.path.join(MODEL_DIR, "model.joblib"))           # load at import: a broken model fails
card = json.load(open(os.path.join(MODEL_DIR, "model_card.json")))     # the deployment, not the first request
FIELDS = {"VENDOR": str, "MATL_GROUP": str, "PLANT": str, "ORDER_QTY": (int, float), "LEAD_DAYS": (int, float)}
KNOWN = dict(zip(["VENDOR", "MATL_GROUP", "PLANT"],
                 (set(c) for c in model.named_steps["prep"].named_transformers_["cat"].categories_)))
MAX_ROWS = 1000
app = Flask(__name__)

@app.get("/v2/greet")
def greet():
    return jsonify(status="ok", trained_at=card["trained_at"], mae_days=card["mae_days"])

@app.post("/v2/predict")
def predict():
    rows = (request.get_json(silent=True) or {}).get("instances")
    if not isinstance(rows, list) or not rows:
        return jsonify(error='send {"instances": [ {...}, ... ]}'), 400
    if len(rows) > MAX_ROWS:
        return jsonify(error=f"at most {MAX_ROWS} instances per call"), 413
    for i, row in enumerate(rows):
        bad = [f for f, t in FIELDS.items() if not isinstance(row.get(f), t)]
        if bad:
            return jsonify(error=f"instance {i}: missing or wrong type: {bad}"), 400
    unknown = [sorted(f"{c}={row[c]}" for c in KNOWN if row[c] not in KNOWN[c]) for row in rows]
    predictions = model.predict(pd.DataFrame(rows)[list(FIELDS)])
    return jsonify(predictions=[round(float(p), 1) for p in predictions],
                   unknown_values=unknown,                    # values never seen in training: a guess, say so
                   model_trained_at=card["trained_at"])
```

Test it twice: in process through Flask's test client, and over real HTTP on a local port, the way KServe calls it.

```python
# test_serving_locally.py: train a model with train.py (outside AI Core), then call serve.py twice: through
# Flask's test client, and over real HTTP on a local port, as KServe would. Run: python test_serving_locally.py
import logging, os, subprocess, sys, tempfile, threading
import httpx
from werkzeug.serving import make_server
from make_data import po_history

data_dir, model_dir = tempfile.mkdtemp(), tempfile.mkdtemp()
po_history().to_csv(os.path.join(data_dir, "po_history.csv"), index=False)
subprocess.run([sys.executable, "train.py"], env={**os.environ, "DATA_DIR": data_dir, "MODEL_DIR": model_dir},
               check=True, capture_output=True)
os.environ["MODEL_DIR"] = model_dir                  # on AI Core: /mnt/models
from serve import app

orders = {"instances": [
    {"VENDOR": "V103", "MATL_GROUP": "ELEC", "PLANT": "1000", "ORDER_QTY": 120, "LEAD_DAYS": 7},
    {"VENDOR": "V101", "MATL_GROUP": "PACK", "PLANT": "2000", "ORDER_QTY": 40, "LEAD_DAYS": 30},
    {"VENDOR": "V999", "MATL_GROUP": "PACK", "PLANT": "2000", "ORDER_QTY": 40, "LEAD_DAYS": 30}]}
client = app.test_client()                            # 1. in-process, no network
body = client.post("/v2/predict", json=orders).get_json()
print("test client:", body["predictions"], "| unknown:", body["unknown_values"])
bad = client.post("/v2/predict", json={"instances": [{"VENDOR": "V101", "ORDER_QTY": "40"}]})
print("bad input ->", bad.status_code, bad.get_json()["error"])
print("route without /v<n> ->", client.post("/predict", json=orders).status_code)

logging.getLogger("werkzeug").setLevel(logging.ERROR)    # quiet request log
server = make_server("127.0.0.1", 0, app)             # 2. a real HTTP server, as the container runs it
threading.Thread(target=server.serve_forever, daemon=True).start()
url = f"http://127.0.0.1:{server.server_port}"
print("HTTP GET /v2/greet ->", httpx.get(url + "/v2/greet").json()["status"])
r = httpx.post(url + "/v2/predict", json=orders)
print("HTTP POST /v2/predict ->", r.status_code, r.json()["predictions"], "| same as test client:",
      r.json()["predictions"] == body["predictions"])
server.shutdown()
```

Output:

```text
test client: [9.8, 0.4, 0.2] | unknown: [[], [], ['VENDOR=V999']]
bad input -> 400 instance 0: missing or wrong type: ['MATL_GROUP', 'PLANT', 'ORDER_QTY', 'LEAD_DAYS']
route without /v<n> -> 404
HTTP GET /v2/greet -> ok
HTTP POST /v2/predict -> 200 [9.8, 0.4, 0.2] | same as test client: True
```

✅ *Verified: run with Python 3.12, Flask 3.1.3 and scikit-learn 1.10.0; output as shown (details at the end).*

- **`/mnt/models` and `STORAGE_URI` are hard-coded in KServe** (SAP Help). Keep the model folder flat, with no sub-folders.
- **Every route needs a `/v<number>` prefix** (`/v2/predict`), SAP's tutorial rule. A plain `/predict` returns 404.
- **The server:** gunicorn on the template's port, here `gunicorn --chdir /app/src serve:app -b 0.0.0.0:9001`.
- **Load the model at import.** A broken model then fails the deployment, not the first user's request.
- **Validate, and say when you guess.** Wrong types get a 400. A vendor the model never saw (`V999`) still gets a prediction, flagged in `unknown_values`.
- **Backend only:** SAP notes a browser calling the deployment directly gets a CORS error. Put your app (CAP, Python) in between.

> [!WARNING]
> **⚠️ SAP's serving tutorial code doesn't run on current versions**
> - *Make Predictions for House Prices* (page updated Aug 2026) loads its model in `@app.before_first_request`. Flask removed that decorator in 2.3, and on Flask 3.1.3 it raises `AttributeError: 'Flask' object has no attribute 'before_first_request'` (tested). The tutorial only works because it pins `Flask==2.0.1` on `python:3.7.11`.
> - The metrics tutorial pins `sklearn==0.0` (a deprecated placeholder package) and `ai-core-sdk`. PyPI now marks `ai-core-sdk` and `ai-api-client-sdk` **deprecated**; the successor is **`sap-ai-sdk-core`** 3.5.0 (Oct 2026). It is still imported as `ai_core_sdk`, with unchanged class names, and needs Python 3.9 or later.
> - SAP's `SAP-samples/ai-core-samples` repository, which the tutorials and the Architecture Center link to, was **archived** on 17 Nov 2026.

## 15.5 Batch scoring

Not every model needs a server. A weekly list of POs to expedite is a **workflow step** that reads the model and the open items, and writes a result artifact. SAP Help has no separate batch-inference page; its workflow-template page names "batch inference pipelines" as one use of workflows.

```python
# batch_score.py: a batch scoring step (an Argo workflow step on AI Core, no server): read the trained model and
# this week's open PO items, write predictions as a result artifact. Paths come from the template.
import json, os
import joblib, pandas as pd

MODEL_IN = os.getenv("MODEL_IN", "/app/model")        # input artifact: the model from a training execution
DATA_IN = os.getenv("DATA_IN", "/app/data")           # input artifact: items to score
RESULT_OUT = os.getenv("RESULT_OUT", "/app/result")   # output artifact (kind resultset)
THRESHOLD = float(os.getenv("LATE_THRESHOLD_DAYS", "5"))

model = joblib.load(os.path.join(MODEL_IN, "model.joblib"))
card = json.load(open(os.path.join(MODEL_IN, "model_card.json")))
items = pd.read_csv(os.path.join(DATA_IN, "open_items.csv"), dtype={"VENDOR": str, "MATL_GROUP": str, "PLANT": str})
items["PRED_DELAY_DAYS"] = model.predict(items[card["features"]]).round(1)
items["ACTION"] = items["PRED_DELAY_DAYS"].map(lambda d: "EXPEDITE" if d > THRESHOLD else "")
os.makedirs(RESULT_OUT, exist_ok=True)
items.to_csv(os.path.join(RESULT_OUT, "predictions.csv"), index=False)
print(f"scored {len(items)} items with the model (test MAE {card['mae_days']} days): "
      f"{(items['ACTION'] == 'EXPEDITE').sum()} to expedite (> {THRESHOLD:g} days)")
```

```python
# run_batch_locally.py: train once, then run the batch scoring step as AI Core would. Run: python run_batch_locally.py
import os, subprocess, sys, tempfile
import pandas as pd
from make_data import po_history

data_dir, model_dir, open_dir, result_dir = (tempfile.mkdtemp() for _ in range(4))
po_history().to_csv(os.path.join(data_dir, "po_history.csv"), index=False)
subprocess.run([sys.executable, "train.py"], env={**os.environ, "DATA_DIR": data_dir, "MODEL_DIR": model_dir},
               check=True, capture_output=True)
po_history(n=40, seed=99).drop(columns="DELAY_DAYS").assign(PO_ITEM=[f"45000{n:05d}-10" for n in range(40)]) \
    .to_csv(os.path.join(open_dir, "open_items.csv"), index=False)      # this week's open items (no outcome yet)
run = subprocess.run([sys.executable, "batch_score.py"], capture_output=True, text=True,
                     env={**os.environ, "MODEL_IN": model_dir, "DATA_IN": open_dir, "RESULT_OUT": result_dir})
print(run.stdout.strip() or run.stderr[-500:])
result = pd.read_csv(os.path.join(result_dir, "predictions.csv"))
print(result[result["ACTION"] == "EXPEDITE"][["PO_ITEM", "VENDOR", "LEAD_DAYS", "PRED_DELAY_DAYS"]].head(4).to_string(index=False))
print("result artifact files:", os.listdir(result_dir))
```

Output:

```text
scored 40 items with the model (test MAE 1.596 days): 10 to expedite (> 5 days)
      PO_ITEM VENDOR  LEAD_DAYS  PRED_DELAY_DAYS
4500000007-10   V105         38              5.3
4500000008-10   V105         17              6.7
4500000016-10   V105         16              5.4
4500000017-10   V103          7             11.0
result artifact files: ['predictions.csv']
```

✅ *Verified: run with Python 3.12 and scikit-learn 1.10.0; output as shown (details at the end).*

| | Online (deployment) | Batch (execution) |
|---|---|---|
| Runs | Continuously, until stopped (or scaled to zero) | Once per run or schedule, then the pod ends |
| Input | One request at a time | A dataset artifact |
| Output | HTTP response | A `resultset` artifact in your object store |
| Cost | Node hours while replicas run | Node hours of the run only |
| Use for | A buyer's screen asking "how late?" | Monday's expedite list for all open POs |

## 15.6 Templates as code

Build the templates from Python and check them before they reach Git. A bad template only shows up as a sync error minutes later.

```python
# templates.py: the three templates for the Git repository (training, batch scoring, serving) built as Python data,
# checked against the rules in SAP's Predictive AI guide, then written as YAML. Run: python templates.py
import re
import yaml

yaml.add_representer(str, lambda d, s: d.represent_scalar("tag:yaml.org,2002:str", s, style="|" if "\n" in s else None),
                     Dumper=yaml.SafeDumper)               # multi-line strings as | blocks, like SAP's samples
SCENARIO, VERSION = "po-delay", "1.0"
IMAGE, SECRET = "docker.io/<your-user>/po-delay:1.0", "docker-registry-secret"   # one image, three entry points
MACHINE = ("resourcePlan", "starter")      # standard plan; ("instanceType", "<id>") needs the extended plan

def meta(name: str, executable: str, artifacts: dict) -> dict:
    return {"name": name,                                   # the executable ID: unique in the tenant
            "annotations": {"scenarios.ai.sap.com/name": "PO delay prediction", "executables.ai.sap.com/name": executable,
                            **{f"artifacts.ai.sap.com/{a}.kind": k for a, k in artifacts.items()}},
            "labels": {"scenarios.ai.sap.com/id": SCENARIO, "ai.sap.com/version": VERSION}}

def workflow(name, executable, artifacts, inputs, outputs, args, env) -> dict:
    return {"apiVersion": "argoproj.io/v1alpha1", "kind": "WorkflowTemplate", "metadata": meta(name, executable, artifacts),
            "spec": {"imagePullSecrets": [{"name": SECRET}], "entrypoint": "main",
                     "activeDeadlineSeconds": 3600,                       # stop a stuck (billed) run after an hour
                     "arguments": {"parameters": [{"name": k.lower(), "default": v} for k, v in env.items()]},
                     "templates": [{"name": "main",
                                    "metadata": {"labels": {f"ai.sap.com/{MACHINE[0]}": MACHINE[1]}},   # a map, per step
                                    "inputs": {"artifacts": inputs}, "outputs": {"artifacts": outputs},
                                    "container": {"image": IMAGE, "command": ["/bin/sh", "-c"], "args": [args],
                                                  "env": [{"name": k, "value": "{{workflow.parameters.%s}}" % k.lower()}
                                                          for k in env]}}]}}

training = workflow("po-delay-train", "training", {"podata": "dataset", "delaymodel": "model"},
                    [{"name": "podata", "path": "/app/data/"}],
                    [{"name": "delaymodel", "globalName": "delaymodel", "path": "/app/model/", "archive": {"none": {}}}],
                    "python /app/src/train.py", {"MAX_DEPTH": "3", "N_ESTIMATORS": "200"})
batch = workflow("po-delay-batch", "batch scoring", {"openitems": "dataset", "delaymodel": "model", "predictions": "resultset"},
                 [{"name": "delaymodel", "path": "/app/model/"}, {"name": "openitems", "path": "/app/data/"}],
                 [{"name": "predictions", "globalName": "predictions", "path": "/app/result/", "archive": {"none": {}}}],
                 "python /app/src/batch_score.py", {"LATE_THRESHOLD_DAYS": "5"})
predictor = {"predictor": {"imagePullSecrets": [{"name": SECRET}], "minReplicas": 1, "maxReplicas": 3,   # 0 = scale to zero
             "containers": [{"name": "kserve-container", "image": IMAGE, "ports": [{"containerPort": 9001, "protocol": "TCP"}],
                             "command": ["/bin/sh", "-c"], "args": ["gunicorn --chdir /app/src serve:app -b 0.0.0.0:9001"],
                             "env": [{"name": "STORAGE_URI", "value": "{{inputs.artifacts.delaymodel}}"}]}]}}
serving = {"apiVersion": "ai.sap.com/v1alpha1", "kind": "ServingTemplate",
           "metadata": meta("po-delay-serve", "serving", {"delaymodel": "model"}),
           "spec": {"inputs": {"artifacts": [{"name": "delaymodel"}]},
                    "template": {"apiVersion": "serving.kserve.io/v1beta1",
                                 "metadata": {"annotations": "autoscaling.knative.dev/metric: concurrency\nautoscaling.knative.dev/target: 1\n",
                                              "labels": f"ai.sap.com/{MACHINE[0]}: {MACHINE[1]}\n"},     # YAML in a string
                                 "spec": yaml.safe_dump(predictor, sort_keys=False)}}}                      # YAML in a string

def check(t: dict) -> list[str]:
    p, m = [], t["metadata"]
    if not re.fullmatch(r"[a-z0-9]([a-z0-9-]{0,62}[a-z0-9])?", m["name"]): p.append(f"name {m['name']!r}: lowercase, digits, -")
    p += [f"missing annotation {a}" for a in ("scenarios.ai.sap.com/name", "executables.ai.sap.com/name") if a not in m["annotations"]]
    p += [f"missing label {l}" for l in ("scenarios.ai.sap.com/id", "ai.sap.com/version") if l not in m["labels"]]
    if t["kind"] == "WorkflowTemplate":
        for step in t["spec"]["templates"]:
            labels = step.get("metadata", {}).get("labels", {})
            if not isinstance(labels, dict): p.append(f"step {step['name']}: labels must be a map here")
            elif sum(k in labels for k in ("ai.sap.com/resourcePlan", "ai.sap.com/instanceType")) != 1:
                p.append(f"step {step['name']}: set exactly one of resourcePlan / instanceType")
            if step["container"].get("command") != ["/bin/sh", "-c"]: p.append(f"step {step['name']}: command must be /bin/sh -c")
        if not any("globalName" in o for s in t["spec"]["templates"] for o in s.get("outputs", {}).get("artifacts", [])):
            p.append("no output artifact with globalName: nothing is registered")
    else:
        tpl = t["spec"]["template"]
        for where, value in (("template.spec", tpl["spec"]), ("template.metadata.labels", tpl["metadata"]["labels"])):
            if not isinstance(value, str): p.append(f"{where}: must be a YAML string (|), not a map")
        p += [f"serving artifact {a['name']!r}: letters and digits only" for a in t["spec"]["inputs"]["artifacts"] if not a["name"].isalnum()]
        if isinstance(tpl["spec"], str):
            c = yaml.safe_load(tpl["spec"])["predictor"]["containers"][0]
            if not any(e["name"] == "STORAGE_URI" for e in c.get("env", [])): p.append("no STORAGE_URI: no model in /mnt/models")
    return p

for t in (training, batch, serving):
    with open(f"{t['metadata']['name']}.yaml", "w") as f:
        yaml.safe_dump(t, f, sort_keys=False)
    print(f"{t['metadata']['name']}.yaml  {t['kind']:16} problems: {check(t) or 'none'}")
broken = yaml.safe_load(yaml.safe_dump(serving))
broken["metadata"]["name"] = "PO_Delay_Serve"
broken["spec"]["template"]["spec"] = yaml.safe_load(broken["spec"]["template"]["spec"])    # a map, as many first tries do
broken["spec"]["inputs"]["artifacts"][0]["name"] = "delay-model"
print("broken serving template:"); print("\n".join("  - " + x for x in check(broken)))
```

Output:

```text
po-delay-train.yaml  WorkflowTemplate problems: none
po-delay-batch.yaml  WorkflowTemplate problems: none
po-delay-serve.yaml  ServingTemplate  problems: none
broken serving template:
  - name 'PO_Delay_Serve': lowercase, digits, -
  - template.spec: must be a YAML string (|), not a map
  - serving artifact 'delay-model': letters and digits only
```

✅ *Verified: run with Python 3.12 and PyYAML 6.0; output as shown (details at the end).*

The training template it writes:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: WorkflowTemplate
metadata:
  name: po-delay-train
  annotations:
    scenarios.ai.sap.com/name: PO delay prediction
    executables.ai.sap.com/name: training
    artifacts.ai.sap.com/podata.kind: dataset
    artifacts.ai.sap.com/delaymodel.kind: model
  labels:
    scenarios.ai.sap.com/id: po-delay
    ai.sap.com/version: '1.0'
spec:
  imagePullSecrets:
  - name: docker-registry-secret
  entrypoint: main
  activeDeadlineSeconds: 3600
  arguments:
    parameters:
    - name: max_depth
      default: '3'
    - name: n_estimators
      default: '200'
  templates:
  - name: main
    metadata:
      labels:
        ai.sap.com/resourcePlan: starter
    inputs:
      artifacts:
      - name: podata
        path: /app/data/
    outputs:
      artifacts:
      - name: delaymodel
        globalName: delaymodel
        path: /app/model/
        archive:
          none: {}
    container:
      image: docker.io/<your-user>/po-delay:1.0
      command:
      - /bin/sh
      - -c
      args:
      - python /app/src/train.py
      env:
      - name: MAX_DEPTH
        value: '{{workflow.parameters.max_depth}}'
      - name: N_ESTIMATORS
        value: '{{workflow.parameters.n_estimators}}'
```

| Rule (SAP Help, *Predictive AI*) | Where |
|---|---|
| `metadata.name` is the **executable ID**, unique in the tenant | All templates |
| Mandatory: annotations `scenarios.ai.sap.com/name`, `executables.ai.sap.com/name`; labels `scenarios.ai.sap.com/id`, `ai.sap.com/version` | All templates |
| One of `ai.sap.com/resourcePlan` or `ai.sap.com/instanceType` | Each workflow step's labels (a map); the serving `template.metadata.labels` (a string) |
| `command: ["/bin/sh", "-c"]`; the Dockerfile's `CMD`/`ENTRYPOINT` are ignored | Workflow containers |
| The image runs as user and group **65534** | All images |
| An output artifact with a `globalName` is the workflow's final output; `artifacts.ai.sap.com/<globalName>.kind` sets its kind | Workflows |
| `archive: none` keeps files unzipped (not supported on HANA Cloud data lake) | Workflows |
| `STORAGE_URI: "{{inputs.artifacts.<name>}}"` mounts the model at `/mnt/models` | Serving |
| `template.metadata` annotations/labels and `template.spec` are **YAML strings** (`|`) | Serving |
| Serving artifact names: letters and digits only (SAP's tutorial) | Serving |
| `minReplicas: 0` allows scale-to-zero (cold starts); `maxReplicas` caps scale-out | Serving |
| `activeDeadlineSeconds` stops runaway training; `volumeClaimTemplates` for data over 30 GB | Workflows |

- **Keep the artifact's `name` and `globalName` the same** (as here). SAP's metrics tutorial uses different values and is then unclear about which one the metric label needs.

**The image** (one image, three entry points), shown but not built (no Docker on this machine):

```dockerfile
FROM python:3.12-slim
COPY requirements.txt /app/src/requirements.txt
RUN pip install --no-cache-dir -r /app/src/requirements.txt
COPY make_data.py train.py serve.py batch_score.py /app/src/
RUN mkdir -p /app/data /app/model /app/result && chgrp -R 65534 /app && chmod -R 770 /app
USER 65534:65534
```

```text
scikit-learn==1.10.0
pandas==3.1.2
joblib==1.6.0
flask==3.1.3
sap-ai-sdk-core==3.5.0
gunicorn
```

- **Pin what you trained with.** A model saved by one scikit-learn version may not load in another, so serving and batch must use the training image's versions.
- `gunicorn` isn't pinned because it wasn't tested here; pin it once you've tested.

**Machines** (SAP Help, *Choose an Instance*: resource plans on AWS; list instance types with `GET /v2/admin/resources/instanceTypes` or SAP Note 3660109):

| Resource plan | GPU | CPU | Memory |
|---|---|---|---|
| `starter` | none | 1 | 3 GB |
| `basic` | none | 3 | 11 GB |
| `basic.8x` | none | 31 | 116 GB |
| `train.l` | 1 V100 | 7 | 55 GB |
| `infer.s` | 1 T4 | 3 | 10 GB |
| `infer.m` | 1 T4 | 7 | 26 GB |
| `infer.l` | 1 T4 | 15 | 58 GB |

- SAP's metering page lists slightly lower "minimum" figures for the same plans (for example 2.5 GB for `starter`, 47 GB and 5 cores for `train.l`). Size with headroom.

## 15.7 From data to deployment in Python

SAP's Core SDK (`AICoreV2Client`) drives the whole chain. The stand-in answers with the response shapes from SAP Help.

```python
# lifecycle.py: dataset -> training execution -> logs and metrics gate -> deployment -> prediction -> retraining
# schedule -> model swap, with SAP's AICoreV2Client (sap-ai-sdk-core 3.5.0). Stand-in replies use the response
# shapes from SAP Help. Run: python lifecycle.py
import json, threading, time
from datetime import datetime, timedelta, timezone
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

T, polls, seen = "2026-12-20T09:00:00Z", {}, []
class StandIn(BaseHTTPRequestHandler):            # a simplified AI API for one scenario
    def send(self, body, code=200):
        self.send_response(code); self.send_header("Content-Type", "application/json"); self.end_headers()
        self.wfile.write(json.dumps(body).encode())
    def step(self, key, states):
        polls[key] = polls.get(key, -1) + 1
        return states[min(polls[key], len(states) - 1)]
    def do_POST(self):
        raw = self.rfile.read(int(self.headers.get("Content-Length", 0)))
        if self.path.startswith("/oauth/token"):
            return self.send({"access_token": "t1", "expires_in": 43199})
        body, path = json.loads(raw or b"{}"), self.path.split("?")[0]
        seen.append("POST " + path.replace("/v2/lm", "").replace("/v2/inference/deployments/dep-1", "<deploymentUrl>"))
        if path.endswith("/artifacts"):
            return self.send({"id": "art-data-1", "message": "Artifact acknowledged", "url": body["url"]}, 201)
        if path.endswith("/configurations"):
            return self.send({"id": f"cfg-{len([s for s in seen if 'configurations' in s])}", "message": "Configuration created"}, 201)
        if path.endswith("/executions"):
            return self.send({"id": "ex-1", "message": "Execution scheduled", "status": "UNKNOWN", "targetStatus": "COMPLETED"}, 202)
        if path.endswith("/deployments"):
            return self.send({"deploymentUrl": "", "id": "dep-1", "message": "Deployment created.", "status": "UNKNOWN"}, 202)
        if path.endswith("/executionSchedules"):
            return self.send({"id": "sched-1", "message": "Execution Schedule created"}, 202)
        if path.endswith("/v2/predict"):                                     # your serve.py behind KServe
            return self.send({"predictions": [9.8, 0.4], "unknown_values": [[], []]})
    def do_PATCH(self):
        self.rfile.read(int(self.headers.get("Content-Length", 0)))
        seen.append("PATCH " + self.path.replace("/v2/lm", ""))
        self.send({"id": "dep-1", "message": "Deployment modification scheduled"}, 202)
    def do_GET(self):
        path = self.path.split("?")[0]
        if path.endswith("/executions/ex-1/logs"):
            return self.send({"data": {"result": [{"container": "main", "msg": "trained on 480 rows: MAE 1.60 days vs baseline 2.52\n",
                                                   "pod": "po-delay-train-x7", "stream": "stdout", "timestamp": T}]}})
        if path.endswith("/executions/ex-1"):
            status = self.step("ex", ["PENDING", "RUNNING", "COMPLETED"])
            out = [{"id": "art-model-1", "name": "delaymodel", "kind": "model", "url": "ai://default/ex-1/delaymodel",
                    "scenarioId": "po-delay", "executionId": "ex-1", "createdAt": T, "modifiedAt": T}] if status == "COMPLETED" else []
            return self.send({"id": "ex-1", "configurationId": "cfg-1", "configurationName": "po-delay-train-d3", "scenarioId": "po-delay",
                              "status": status, "targetStatus": "COMPLETED", "outputArtifacts": out, "createdAt": T, "modifiedAt": T})
        if path.endswith("/metrics"):
            return self.send({"count": 1, "resources": [{"executionId": "ex-1", "metrics": [
                {"name": "mae_days", "value": 1.596, "timestamp": T, "step": 1, "labels": []},
                {"name": "baseline_mae_days", "value": 2.519, "timestamp": T, "step": 1, "labels": []}]}]})
        if path.endswith("/deployments/dep-1"):
            status = self.step("dep", ["PENDING", "PENDING", "RUNNING"])
            url = f"http://127.0.0.1:{server.server_port}/v2/inference/deployments/dep-1" if status == "RUNNING" else ""
            return self.send({"id": "dep-1", "configurationId": "cfg-2", "configurationName": "po-delay-serve", "scenarioId": "po-delay",
                              "status": status, "targetStatus": "RUNNING", "deploymentUrl": url, "createdAt": T, "modifiedAt": T})
    def log_message(self, *args): pass

server = ThreadingHTTPServer(("127.0.0.1", 0), StandIn)
threading.Thread(target=server.serve_forever, daemon=True).start()
BASE = f"http://127.0.0.1:{server.server_port}"

import httpx
from ai_core_sdk.ai_core_v2_client import AICoreV2Client
from ai_core_sdk.models import Artifact, InputArtifactBinding, ParameterBinding
RG, SCENARIO = "delay-models", "po-delay"
aic = AICoreV2Client(base_url=BASE + "/v2", auth_url=BASE + "/oauth/token", client_id="demo", client_secret="demo",
                     resource_group=RG)                 # real code: credentials from the service key (chapter 7)

def wait(get, done: str, failed=("DEAD", "STOPPED"), first=0.01, cap=60.0):
    delay, history = first, []
    while True:
        obj = get()
        if not history or history[-1] != obj.status.value:
            history.append(obj.status.value)
        if obj.status.value == done:
            return obj, history
        if obj.status.value in failed:
            raise RuntimeError(f"{obj.id} is {obj.status.value}: read its logs")
        time.sleep(delay); delay = min(delay * 2, cap)                # real code: start at 15-30 s

# 1. register the dataset: files already sit under the "default" object store secret's bucket/pathPrefix
data = aic.artifact.create(name="po-history-2026-11", kind=Artifact.Kind.DATASET, url="ai://default/po-delay/data",
                           scenario_id=SCENARIO, description="EKKO/EKPO + goods receipts, Jan-Nov 2026")
# 2. train: executable_id = the WorkflowTemplate's metadata.name; binding keys = its parameter and artifact names
train_cfg = aic.configuration.create(name="po-delay-train-d3", scenario_id=SCENARIO, executable_id="po-delay-train",
    parameter_bindings=[ParameterBinding(key="max_depth", value="3"), ParameterBinding(key="n_estimators", value="200")],
    input_artifact_bindings=[InputArtifactBinding(key="podata", artifact_id=data.id)])
run = aic.execution.create(configuration_id=train_cfg.id)
run, history = wait(lambda: aic.execution.get(execution_id=run.id), done="COMPLETED")
logs = aic.execution.query_logs(execution_id=run.id, start=datetime.now(timezone.utc) - timedelta(days=1))  # default: 1 h
print("execution:", " -> ".join(history), "| last log line:", logs.data.result[-1].msg.strip())
# 3. gate on the metrics before anything is deployed
m = {x.name: x.value for x in aic.metrics.query(execution_ids=[run.id]).resources[0].metrics}
if m["mae_days"] > 0.8 * m["baseline_mae_days"]:
    raise SystemExit(f"not deployed: MAE {m['mae_days']} is not 20% better than the baseline {m['baseline_mae_days']}")
model = next(a for a in run.output_artifacts if a.kind == Artifact.Kind.MODEL)
print(f"gate passed: MAE {m['mae_days']} vs baseline {m['baseline_mae_days']} | model artifact {model.id} at {model.url}")
# 4. serve: executable_id = the ServingTemplate's metadata.name; bind the trained model
serve_cfg = aic.configuration.create(name="po-delay-serve", scenario_id=SCENARIO, executable_id="po-delay-serve",
                                     input_artifact_bindings=[InputArtifactBinding(key="delaymodel", artifact_id=model.id)])
dep = aic.deployment.create(configuration_id=serve_cfg.id)          # a test deployment would add ttl="8h"
dep, history = wait(lambda: aic.deployment.get(deployment_id=dep.id), done="RUNNING")
print("deployment:", " -> ".join(history))
# 5. predict: online inference is not part of the SDK; plain HTTP with its token and the resource group
r = httpx.post(dep.deployment_url + "/v2/predict", headers={"Authorization": aic.rest_client.get_token(), "AI-Resource-Group": RG},
               json={"instances": [{"VENDOR": "V103", "MATL_GROUP": "ELEC", "PLANT": "1000", "ORDER_QTY": 120, "LEAD_DAYS": 7},
                                   {"VENDOR": "V101", "MATL_GROUP": "PACK", "PLANT": "2000", "ORDER_QTY": 40, "LEAD_DAYS": 30}]})
print("predictions:", r.json()["predictions"])
# 6. retrain monthly: the SDK has no schedule client, so use its REST client
sched = aic.rest_client.post(path="/lm/executionSchedules", body={"name": "po-delay monthly", "cron": "0 2 1 * *",
                             "configurationId": train_cfg.id, "start": "2027-01-01T00:00:00Z", "end": "2027-12-31T00:00:00Z"})
print("schedule:", sched["message"])
# 7. next month's model: a new serving configuration (same scenario and executable), same deployment and URL
aic.deployment.modify(deployment_id=dep.id, configuration_id="cfg-3")
print("calls:", " | ".join(seen))
server.shutdown()
```

Output:

```text
execution: PENDING -> RUNNING -> COMPLETED | last log line: trained on 480 rows: MAE 1.60 days vs baseline 2.52
gate passed: MAE 1.596 vs baseline 2.519 | model artifact art-model-1 at ai://default/ex-1/delaymodel
deployment: PENDING -> RUNNING
predictions: [9.8, 0.4]
schedule: Execution Schedule created
calls: POST /artifacts | POST /configurations | POST /executions | POST /configurations | POST /deployments | POST <deploymentUrl>/v2/predict | POST /executionSchedules | PATCH /deployments/dep-1
```

✅ *Verified: run with Python 3.12 and sap-ai-sdk-core 3.5.0 against a local stand-in; output as shown (details at the end).*

- **Names connect everything:**
  - `executable_id` is the template's `metadata.name`
  - binding keys are the template's parameter and artifact names
  - a configuration used to update a deployment must keep the same scenario and executable
- **Logs:**
  - the default window is the last hour, so pass `start` for anything older
  - at most 5,000 lines per call
  - SAP stores everything written to STDOUT, so never print personal data
- **Gate before you deploy:** read the execution's metrics and stop if the model doesn't clearly beat the baseline.
- **Online inference isn't in the SDK** (SAP's PyPI page). Call `deploymentUrl` + your route with the SDK's token and the `AI-Resource-Group` header.
- **Swap the model behind the same URL** with a PATCH of the configuration. SAP says requests keep working during the switch, and a failed update can be patched back to `latestRunningConfigurationId`.
- **SDK gap:** there's no client for training schedules, so use its REST client. Schedules run between `start` and `end` (UTC, RFC 3339 without fractions).
- **Lifetime:**
  - `ttl` (`"5h"`, whole numbers of m, h or d) stops and deletes a deployment, which suits test deployments
  - a stopped deployment can't be restarted, and a new one gets a new URL
  - a DEAD deployment can be patched for 7 days, then it's deleted

> [!WARNING]
> **⚠️ SAP's Predictive AI samples, checked before you copy them**
> - **Workflow template sample:** its last lines are indented with tab characters, so it doesn't parse as YAML. *Choose an Instance* shows workflow-step labels as a string (`labels: |`), but they must be a map there.
> - **Start Training:** the curl single-quotes `$AI_API_URL` (no expansion) and sends `--data'{<configurationID>}'` instead of `{"configurationId": "..."}`.
> - **Deploy:** the curl loses its body (a missing `\`) and has spaces inside the configuration ID.
> - **Training schedules:** the curl uses curly quotes, POSTs to a single schedule's URL instead of the collection, and its cron has 5 fields while the JSON example has 6.
> - **Inferencing:** says to POST inference to `/v2/lm/deployments`. The right target is your `deploymentUrl` plus route, with auth and resource-group headers.
> - **Metrics:** the example name "Error Rate" breaks SAP's own name pattern. The manual sync path `/admin/applications/{name}/refresh` is printed without `/v2`.

## 15.8 Your own LLM on a GPU

SAP's tutorial *Using Custom models on SAP AI Core via Ollama* serves an open model:
- the image runs Ollama behind nginx on port 8080
- nginx forwards `/v1/api/*` to Ollama's API and `/v1/chat/*` to its OpenAI-compatible API
- it runs on `infer.s` (one T4 GPU)
- after deployment, the model (`gemma:2b`) is pulled into the running pod

From Python, the OpenAI SDK works once it gets the AI Core token and the resource group:

```python
# custom_llm.py: call your own LLM deployment on AI Core (Ollama behind nginx, the setup in SAP's tutorial) with the
# OpenAI SDK, using the AI Core token and resource group. Local stand-in for AI Core. Run: python custom_llm.py
import json, os, threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

calls = []
class StandIn(BaseHTTPRequestHandler):        # plays XSUAA + a RUNNING custom deployment with the tutorial's routes
    def send(self, body, code=200):
        self.send_response(code); self.send_header("Content-Type", "application/json"); self.end_headers()
        self.wfile.write(json.dumps(body).encode())
    def do_GET(self):
        calls.append(("GET", self.path, self.headers.get("AI-Resource-Group")))
        self.send({"models": [{"name": "gemma:2b", "size": 1678447520}]})          # nginx -> ollama /api/tags
    def do_POST(self):
        raw = self.rfile.read(int(self.headers["Content-Length"]))
        if self.path.endswith("/oauth/token"):                                  # form-encoded, not JSON
            return self.send({"access_token": "t1", "expires_in": 43199})
        calls.append(("POST", self.path, self.headers.get("AI-Resource-Group")))
        if self.path.endswith("/v1/api/pull"):                                  # nginx -> ollama /api/pull
            return self.send({"status": "success"})
        if self.headers.get("Authorization") != "Bearer t1":
            return self.send({"error": "RBAC: access denied"}, 403)
        answer = {"po_number": "4500012345", "reason": "price variance", "next_step": "ask the buyer to confirm the price"}
        self.send({"id": "c1", "object": "chat.completion", "created": 0, "model": json.loads(raw)["model"],  # -> /v1/chat
                   "choices": [{"index": 0, "finish_reason": "stop", "message": {"role": "assistant", "content": json.dumps(answer)}}],
                   "usage": {"prompt_tokens": 61, "completion_tokens": 24, "total_tokens": 85}})
    def log_message(self, *args): pass

server = ThreadingHTTPServer(("127.0.0.1", 0), StandIn)
threading.Thread(target=server.serve_forever, daemon=True).start()
BASE = f"http://127.0.0.1:{server.server_port}"
os.environ["AICORE_SERVICE_KEY"] = json.dumps({"clientid": "demo", "clientsecret": "demo", "url": BASE,
                                               "serviceurls": {"AI_API_URL": BASE}})
os.environ["AICORE_RESOURCE_GROUP"] = "llm-sandbox"
DEPLOYMENT_URL = BASE + "/v2/inference/deployments/d5c1e0a7"     # from deployment.get(...).deployment_url

import httpx
from openai import OpenAI
from gen_ai_hub.proxy import get_proxy_client

proxy = get_proxy_client("gen-ai-hub")         # reads AICORE_SERVICE_KEY; gives Authorization + AI-Resource-Group

def llm() -> OpenAI:                           # build per use: the headers carry a token that expires
    return OpenAI(base_url=DEPLOYMENT_URL + "/v1", api_key="unused", default_headers=proxy.request_header)

# Once per running pod: SAP's image has no model in it, so pull one into the pod (gone after a restart or a new replica)
pull = httpx.post(DEPLOYMENT_URL + "/v1/api/pull", json={"model": "gemma:2b"}, headers=proxy.request_header, timeout=600)
models = httpx.get(DEPLOYMENT_URL + "/v1/api/tags", headers=proxy.request_header).json()["models"]
print("pull:", pull.json()["status"], "| models:", [m["name"] for m in models])
reply = llm().chat.completions.create(
    model="gemma:2b", temperature=0, response_format={"type": "json_object"},
    messages=[{"role": "system", "content": "Explain why an SAP invoice is blocked. Answer as JSON: po_number, reason, next_step."},
              {"role": "user", "content": "Invoice 5105600117 for PO 4500012345 is blocked: price 12.40 vs PO 11.90."}])
print("answer:", json.loads(reply.choices[0].message.content), "| tokens:", reply.usage.total_tokens)
print("calls:", " | ".join(f"{m} {p.split('d5c1e0a7')[1]} rg={rg}" for m, p, rg in calls))
server.shutdown()
```

Output:

```text
pull: success | models: ['gemma:2b']
answer: {'po_number': '4500012345', 'reason': 'price variance', 'next_step': 'ask the buyer to confirm the price'} | tokens: 85
calls: POST /v1/api/pull rg=llm-sandbox | GET /v1/api/tags rg=llm-sandbox | POST /v1/chat/completions rg=llm-sandbox
```

✅ *Verified: run with Python 3.12, openai 2.54 and sap-ai-sdk-gen 7.6.0 (for the token) against a local stand-in that returns fixed JSON; output as shown (details at the end).*

- **A pulled model lives only in that pod.** A restart, a new replica or a new deployment starts empty. For production, put the weights in the image, or in a model artifact mounted through `STORAGE_URI`.
- **Only chat is OpenAI-compatible here.** SAP's nginx forwards only `/v1/chat/*`, so `/v1/models` and `/v1/embeddings` aren't reachable.
- **The headers carry a token,** so build the client per use (or refresh it) rather than once at start-up.
- **When it's worth it:**
  - an open model SAP's catalogue doesn't offer
  - a fine-tuned model, such as the SAP Community example of a DeBERTa classifier for blocked invoices (about 90% accuracy, under 200 ms on CPU)
  - strict control over where inference runs
  - Otherwise SAP's hosted models (chapter 5) are cheaper to run and easier to govern.

> [!WARNING]
> **⚠️ The Ollama tutorials, checked**
> - `ENV ollama_HOST=0.0.0.0` is lowercase. Ollama reads `OLLAMA_HOST`, so the line does nothing; nginx hides it.
> - The notebook code hard-codes a host and deployment ID, leaves `<ai-resource-group>` unquoted (a syntax error), and uses `inference_base_url` and `model` without defining them.
> - The pull body uses `"name"` in the Postman tab and `"model"` in the notebook.
> - The *small language models* tutorial is the same setup; its text names nemotron-mini while its request uses llava-phi3.
> - The SAP Community BYOM repository serves on `/predict` with no `/v<n>` prefix, uses a plan `serve.s` that isn't in SAP's list, and commits a `serve.sh` that only writes itself.

## 15.9 What it costs

SAP Help (*Metering and Pricing for Custom AI*) meters three things:
- **node hours** per machine (resource plan or instance type)
- **storage** in GB hours
- **a baseline** in tenant hours, charged for every hour in which any compute or storage is used, up to 730 hours a month

The bill is in capacity units (CU), and SAP's estimator converts those into money.

```python
# cost_model.py: how SAP meters custom models on AI Core (SAP Help, "Metering and Pricing for Custom AI"): node hours
# per machine, storage in GB hours, and a baseline charged for every hour in which anything ran (max 730 a month).
# The rates are SAP's own FICTITIOUS example values; real prices come from SAP's estimator. Run: python cost_model.py
RATE = {"basic": 0.3900, "infer.m": 1.552, "storage_gb_h": 0.0003, "baseline_h": 1.2241}   # capacity units (CU)

def bill(node_hours: dict, storage_gb_hours: float, baseline_hours: int) -> dict:
    lines = {plan: hours * RATE[plan] for plan, hours in node_hours.items()}
    lines["storage"] = storage_gb_hours * RATE["storage_gb_h"]
    lines["baseline"] = min(baseline_hours, 730) * RATE["baseline_h"]
    return {k: round(v, 2) for k, v in lines.items()}

example = bill({"basic": 300, "infer.m": 100}, 10_000, 400)            # SAP's worked example
print("SAP's example:", example, "| total", round(sum(example.values()), 2), "CU")
print("storage line: SAP prints 1.5 CU, but 10,000 GB hours x 0.0003 =", example["storage"], "CU")

def baseline_hours(usage: list[tuple[int, int]]) -> tuple[int, int]:   # (hour, nodes running in that hour)
    return sum(n for _, n in usage), len({h for h, n in usage if n > 0})
print("two nodes for one hour -> node hours, baseline hours:", baseline_hours([(0, 2)]))

# A serving deployment for one month: always on (minReplicas 1) vs scale to zero, busy 4 hours a day
always = bill({"infer.m": 730}, 0, 730)
scaled = bill({"infer.m": 4 * 30}, 0, 4 * 30)          # only if nothing else runs in the tenant in the idle hours
print(f"infer.m always on: {sum(always.values()):.0f} CU | scale to zero, 4 h/day: {sum(scaled.values()):.0f} CU "
      f"(baseline share {scaled['baseline'] / sum(scaled.values()):.0%})")
```

Output:

```text
SAP's example: {'basic': 117.0, 'infer.m': 155.2, 'storage': 3.0, 'baseline': 489.64} | total 764.84 CU
storage line: SAP prints 1.5 CU, but 10,000 GB hours x 0.0003 = 3.0 CU
two nodes for one hour -> node hours, baseline hours: (2, 1)
infer.m always on: 2027 CU | scale to zero, 4 h/day: 333 CU (baseline share 44%)
```

✅ *Verified: run with Python 3.12, using SAP's fictitious example rates; output as shown (details at the end).*

- **SAP's own example has an arithmetic slip:** 10,000 GB hours × 0.0003 is 3 CU, not the printed 1.5.
- **The baseline doesn't care how many nodes run:** two nodes for one hour is two node hours but one baseline hour. Scale-to-zero saves baseline hours only when nothing else in the tenant runs in those hours.
- **Plans:**
  - standard: pay per resource plus the baseline
  - extended: adds the generative AI hub, charged by model and token use
- **Reserved warm nodes** (`PATCH /v2/admin/resources/nodes`, 0 to 10) shorten cold starts but are billed whether used or not.

## 15.10 In production

| Concern | Practice |
|---|---|
| Reproducibility | Pin image tags (never `latest`), package versions, data artifact and parameters; keep a model card with the model |
| Quality | Holdout metrics plus a baseline, gated in code; compare runs in AI Launchpad (SAP's tutorial: comparison is Launchpad-only) |
| Retraining | Training schedules; register each month's data as a new artifact; swap models by PATCH, keep the URL |
| Serving vs batch | Online only where a user waits; batch steps for lists and reports |
| Cost | Smallest machine that meets latency; `maxReplicas` cap; scale-to-zero where cold starts are acceptable; `ttl` on test deployments |
| Security | Private registry, non-root image (UID 65534), no secrets in Git or images, server-to-server calls only |
| Operations | Log windows, deployment status checks, quotas (templates, pods, deployments) known before go-live |

## 15.11 Added by Claude, not from the sources

- **Record the image tag, scikit-learn version and data artifact ID in the model card.** Together they explain any prediction later; `latest` explains nothing.
- **Shadow before swap.** Run the new model next to the old one on the same requests for a week and compare. A PATCH swap is instant for every caller.
- **Test containers outside AI Core first,** as in 15.3 to 15.5. Each failed round trip on AI Core (build, push, sync, run) costs 10 to 20 minutes.
- **Ask whether it needs AI Core at all.** A small scikit-learn model can also live inside a Python app on BTP (chapter 37). AI Core pays off with GPUs, pipelines, metrics and many models.

## 15.12 Interview corner

**What interviewers listen for:** when *not* to build a custom model, template and artifact mechanics, how a model reaches `/mnt/models`, online versus batch, gating and swapping models, and the cost drivers.

### 🟢 Basic

<details class="qa"><summary>What do you need to train and serve your own model on AI Core?</summary>

- A Docker image, a registry secret, an object store secret named `default`, and templates in a synced Git repository.
- Then: dataset artifact → configuration → execution → model artifact → serving configuration → deployment.
- *Stronger answer:* SAP suggests SAP-RPT or HANA PAL/APL first; custom models for customer-specific training.

</details>

<details class="qa"><summary>How does the serving container get the model?</summary>

- The serving template binds the model artifact to `STORAGE_URI`; KServe copies it to `/mnt/models`.
- The code loads it from there (flat folder) and serves routes with a `/v<number>` prefix.
- *Stronger answer:* load at start-up so a broken model fails the deployment, not a user's request.

</details>

### 🟡 Intermediate

<details class="qa"><summary>Online deployment or batch execution?</summary>

- Online when a user or system waits for one answer; batch for lists over many records.
- Batch is a workflow step with a result artifact and costs node hours only while it runs.
- *Stronger answer:* many "real-time" requests are really daily lists; batch plus a table read is cheaper and simpler.

</details>

<details class="qa"><summary>How do you replace a model without changing the URL?</summary>

- New serving configuration (same scenario and executable) with the new model artifact; PATCH the deployment's `configurationId`.
- Roll back with `latestRunningConfigurationId`; a DEAD deployment can be patched for 7 days.
- *Stronger answer:* gate on metrics first and shadow-test before the swap.

</details>

### 🔴 Senior

<details class="qa"><summary>Design monthly retraining for a delivery-delay model used by buyers.</summary>

- Monthly data export registered as a new artifact; a training schedule runs the workflow with metrics and a baseline.
- A pipeline step deploys only if the model beats baseline and the current model; swap by PATCH; model card with versions.
- Monitoring of prediction errors once goods receipts arrive; batch scoring for the weekly expedite list.
- *Stronger answer:* compare against SAP-RPT once a quarter; if it matches, retire the custom pipeline.

</details>

> [!TIP]
> **🧩 Design question:** AP wants blocked invoices classified by reason (price, quantity, missing PO, three-way match, supplier) from the block text and invoice data, 20,000 a month, results within a second. Choose between a fine-tuned small model on AI Core, an LLM through orchestration and SAP-RPT, and justify training, serving, batch versus online, cost and governance.

## Cheat sheet

| Need | Value |
|---|---|
| Docs | SAP Help, SAP AI Core *Predictive AI* guide |
| SDK | `pip install sap-ai-sdk-core` → `from ai_core_sdk.ai_core_v2_client import AICoreV2Client` |
| Metrics in training | `Tracking().log_metrics([Metric(name, value, timestamp, step)])` |
| Model in serving | `/mnt/models` via `STORAGE_URI: "{{inputs.artifacts.<name>}}"` |
| Routes | `/v<number>/...`, e.g. `POST {deploymentUrl}/v2/predict` |
| Machine label | `ai.sap.com/resourcePlan: starter` or `ai.sap.com/instanceType: ...` (extended plan) |
| Train | configuration → `execution.create` → `COMPLETED` → output artifacts |
| Serve | configuration with the model → `deployment.create(ttl=...)` → `RUNNING` → `deployment_url` |
| Swap | `deployment.modify(deployment_id, configuration_id=new)` |
| Schedule | `rest_client.post("/lm/executionSchedules", {...})` |

## Recap

- Custom models come after SAP-RPT and HANA PAL/APL; AI Core adds training pipelines, GPUs, metrics and serving.
- Training, serving and batch code all run locally first; SAP's tutorial serving code fails on current Flask.
- Templates are checked code: names, labels, string blocks, artifacts and machines.
- Python drives data → execution → metrics gate → deployment → swap; inference is plain HTTP.
- Cost is node hours plus storage plus a baseline for every active hour.

## Practice

1. Add a second metric to `train.py` (the 90th percentile of absolute errors) and gate on it in `lifecycle.py`.
2. Change `templates.py` to emit an instance-type variant and make the checker reject a step with both labels.
3. Add a `/v2/health` route to `serve.py` that returns 503 when the model card is older than 45 days.
4. Use `cost_model.py` to compare a batch run of 2 hours a day on `basic` with an always-on `infer.s` deployment.

## How this chapter was checked

- **Read in full on 20 Dec 2026:**
  - SAP Help, SAP AI Core *Predictive AI* guide:
    - *Workflow Templates*, *Serving Templates*
    - *Add Git Repository*, *Create Application*
    - *Register Object Store Secret*, *Register Your Docker Registry Secret*, *Create Files*
    - both *Choose an Instance* pages, *Create Configurations*
    - *Start Training*, *Retrieve Execution Logs*
    - *Store Metric Data*, *Query Metric Data*
    - *Training Schedules*, *Create Training Schedule*
    - *Deploy Models*, *Inferencing*, *Update Deployment*, both *Efficiency Features* pages
  - SAP Help, AI Core service guide: *Service Plans*, *Metering and Pricing for Custom AI*
  - SAP Developer Center tutorials: *Make Predictions for House Prices* and *Generate Metrics and Compare Models* (updated Aug 2026), *Using Custom models on SAP AI Core via Ollama*, *Using small language models*. Read from their published Markdown source on GitHub and checked against the live pages.
  - SAP Learning, *Introduction to SAP AI Core*: the training and serving lessons
  - SAP Architecture Center, *Classic Machine Learning on SAP Business AI Platform* (Oct 2026)
  - PyPI, `sap-ai-sdk-core` (and the deprecated `ai-core-sdk`)
  - SAP Community, *Bring your own Hugging Face transformers* (Nov 2025) and its repository
  - GitHub, `SAP-samples/aicore-multioutput-regression-restaurant-inspections` and the archived `ai-core-samples`
- **Not read:** *Template Synchronization*, the AI API schema pages, *Using Artifact Signatures*, the stop and delete pages, *Retrieve Deployment Logs*, SAP Note 3660109 (login).
- **Inspected:** the installed `sap-ai-sdk-core` 3.5.0:
  - client and method signatures (there's no execution-schedule client)
  - `Tracking` inside and outside AI Core
  - the log query defaults
- **Run with Python 3.12:**
  - `run_training_locally.py`, `test_serving_locally.py` (test client and real HTTP) and `run_batch_locally.py`
  - `templates.py`, `lifecycle.py`, `custom_llm.py` and `cost_model.py`
  - probes for the local `Tracking` mode, numeric plant codes, and Flask's missing `before_first_request`
  - outputs as shown
- **Not run:** no Docker image was built and nothing ran on a real AI Core tenant. The stand-ins return fixed answers, so the scripts prove code paths and payloads, not AI Core's behaviour.
- **Differences in SAP's material, handled above:**
  - guide move and renames
  - label placement and string-versus-map
  - broken curls (training, deployment, schedules, inferencing)
  - YAML with tabs; a metric name breaking the pattern
  - resource-plan figures differing between pages
  - the metering example's arithmetic
  - tutorial version pins and defects
  - deprecated SDK packages; archived samples

## Sources and further reading

**SAP Help: SAP AI Core, Predictive AI**
- *Workflow Templates*: https://help.sap.com/docs/sap-ai-core/predictive-ai-db13d59d17204c01b3b79c24fb82a19a/workflow-templates
- *Serving Templates*: https://help.sap.com/docs/sap-ai-core/predictive-ai-db13d59d17204c01b3b79c24fb82a19a/serving-templates
- *Choose an Instance*: https://help.sap.com/docs/sap-ai-core/predictive-ai-db13d59d17204c01b3b79c24fb82a19a/choose-instance
- *Store Metric Data*: https://help.sap.com/docs/sap-ai-core/predictive-ai-db13d59d17204c01b3b79c24fb82a19a/store-metric-data
- *Deploy Models*: https://help.sap.com/docs/sap-ai-core/predictive-ai-db13d59d17204c01b3b79c24fb82a19a/deploy-models
- *Update Deployment*: https://help.sap.com/docs/sap-ai-core/predictive-ai-db13d59d17204c01b3b79c24fb82a19a/update-deployment
- *Metering and Pricing for Custom AI*: https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/metering-and-pricing-for-predictive-ai

**SAP tutorials, learning and architecture**
- *Make Predictions for House Prices with SAP AI Core*: https://developers.sap.com/tutorials/ai-core-deploy.html
- *Generate Metrics and Compare Models in SAP AI Core*: https://developers.sap.com/tutorials/ai-core-metrics.html
- *Using Custom models on SAP AI Core via Ollama*: https://developers.sap.com/tutorials/ai-core-custom-llm.html
- SAP Architecture Center, *Classic Machine Learning*: https://architecture.learning.sap.com/docs/golden-path/ai-golden-path/build-and-deliver/classic-ml
- SAP Learning, *Serving an ML Model*: https://learning.sap.com/courses/introduction-to-ai-core/serving-an-ml-model_d19970b5-1a04-436f-bc88-032b4af2ae69

**SDK and community**
- PyPI, *sap-ai-sdk-core*: https://pypi.org/project/sap-ai-sdk-core/
- SAP Community, *Bring your own Hugging Face transformers in SAP AI Foundation*: https://community.sap.com/t5/technology-blog-posts-by-members/bring-your-own-hugging-face-transformers-in-sap-ai-foundation/ba-p/14264748

**In this library**
- SAP AI book, the SAP AI Core tutorial chapters (house price series, TensorFlow on GPU, Ollama, small language models): [SAP AI](../sap-ai/tutorial-ai-core-helloworld.md)

Previous: [Documents: Document AI from Python](documents-document-ai-python.md) · Next: [What changed since ECC](what-changed-since-ecc.md)
