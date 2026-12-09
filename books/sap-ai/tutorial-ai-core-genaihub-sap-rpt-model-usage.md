# Tutorial: Strategic Prediction with SAP RPT-1: A Comprehensive Guide

*In this tutorial, you will learn how to use SAP RPT-1 — SAP's Relational Pretrained Transformer — to run regression and classification predictions on structured business data*

<!-- JavaScript SDK and Bruno parts removed on purpose (9 Dec 2026, at Hitesh's request). When a later pass re-reads SAP's tutorial, do not add them back. -->

> **How this chapter is laid out:** shared steps first (26.1–26.3), then one part per tool, each with all of that tool's steps in order: 26.4 SAP AI Launchpad, 26.5 Python SDK. Follow the part for your tool. The tutorial's JavaScript SDK and Bruno parts are left out at your request.

## You Will Learn

- What SAP RPT-1 is, how it works, and when to use it
- How to deploy SAP RPT-1 using SAP AI Launchpad and the Python SDK
- How to prepare your dataset and run regression and classification predictions simultaneously in a single API call
- How to run predictions programmatically using the Python SDK (`sap-ai-sdk-gen`)

## Prerequisites

1. **BTP Account**
   If you do not already have a commercial SAP Business Technology Platform (BTP) account, you can use **BTP Advanced Trial**.
   [Create a BTP Account](https://developers.sap.com/group.btp-setup.html)
2. **For SAP Developers or Employees**
   Internal SAP stakeholders should refer to the following documentation: [How to create BTP Account For Internal SAP Employee](https://me.sap.com/notes/3493139), [SAP AI Core Internal Documentation](https://help.sap.com/docs/sap-ai-core)
3. **For External Developers, Customers, or Partners**
   Follow this tutorial to set up your environment and entitlements: [External Developer Setup Tutorial](https://developers.sap.com/tutorials/btp-cockpit-entitlements.html), [SAP AI Core External Documentation](https://help.sap.com/docs/sap-ai-core?version=CLOUD)
4. **Create BTP Instance and Service Key for SAP AI Core**
   Follow the steps to create an instance and generate a service key for SAP AI Core. Ensure to use service plan **extended**:
   [Create Service Key and Instance](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/create-service-key?version=CLOUD)
5. **AI Core Setup Guide**
   Step-by-step guide to set up and get started with SAP AI Core:
   [AI Core Setup Tutorial](https://developers.sap.com/tutorials/ai-core-genaihub-provisioning.html)
6. An **Extended** SAP AI Core service plan is required. For more details, refer to
   [SAP AI Core Service Plans](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/service-plans?version=CLOUD)
7. **AI Launchpad Setup Guide**
   Step-by-step guide to set up AI Launchpad:
   [AI Launchpad Tutorial](https://developers.sap.com/tutorials/ai-launchpad-provisioning.html)
8. **Get Service Key**
  To obtain your service key:
    - Navigate to your BTP subaccount overview page.
    - Navigate to your BTP service instance page and Click on the SAP AI Core instance to view the service key details.
    - click the service key name to view it, then click Download to save it as **creds.json** to your local machine.

## Pre-Read

This tutorial provides a complete, practical guide to using **SAP RPT-1** — SAP's first enterprise relational foundation model — for structured business data prediction.

**SAP RPT-1 is a Relational Pretrained Transformer model that delivers accurate predictive insights from structured business data using in-context learning, allowing users to provide data records to generate instant, reliable predictions without any model training.**

The concept is straightforward: rather than training a new AI model for every business question, you send your existing data rows directly to the model. Rows with known values teach the model the pattern. Rows where you want a prediction are marked with `[PREDICT]`. The model fills them in — no pipeline, no training job, no waiting.

Unlike large language models that process text sequences, RPT-1 is designed to detect connections and dependencies across rows and columns using a table-native 2D attention scheme, with optimised processing for the unique semantics and data types found in business data.

RPT-1 supports two prediction task types — and both can be run on the same dataset in a single API call:

- **Classification** — predicts a category label and returns a confidence score (0–1) alongside each prediction. Examples: demand category, payment risk tier, sales group assignment.
- **Regression** — predicts a continuous numeric value. Examples: days late, forecast units, invoice amount.

SAP RPT-1 is available in three variants:

| Variant | Access | Best For |
|---|---|---|
| `sap-rpt-1-small` | SAP Gen AI Hub | Prototyping, high-volume, cost-sensitive workloads |
| `sap-rpt-1-large` | SAP Gen AI Hub | Production deployments requiring highest accuracy |

**Key capabilities at a glance:**

| Feature | What It Means |
|---|---|
| No model training | Send data, get predictions — no pipeline, no wait |
| Multi-target prediction | Up to 10 target columns predicted in one API call |
| `index_column` | Maps each prediction back to its source row reliably |
| Missing data resilience | Handles nulls and incomplete rows — no imputation needed |
| Semantic column awareness | Descriptive column names improve prediction accuracy |
| Ephemeral data processing | Data is never stored or used to modify model weights |

**When to use RPT-1:**

- You have structured tabular data and need predictions without a training cycle
- Your data changes frequently and retraining a traditional model is costly
- You need multiple columns predicted simultaneously
- Audit trail and confidence scores matter for your use case

**Limitations to be aware of:**

- Exclusively for tabular data — does not process text, images, or audio
- Maximum 128 prediction rows per API call
- Classification supports up to 256 classes (`sap-rpt-1-small`) or 1023 classes (`sap-rpt-1-large`)
- Does not produce natural language explanations — pair with an LLM via Orchestration if narrative output is needed

By the end of this tutorial, you will have run your first regression and classification predictions using both access methods: **SAP AI Launchpad** and the **Python SDK**. 

> ⚠️ **Beta notice:** The `@sap-ai-sdk/rpt` package is experimental and subject to change. Do not use in production.

Refer to the [SAP RPT-1 documentation](https://help.sap.com/docs/sap-ai-core/generative-ai/sap-rpt-1) for complete API reference information.

## 26.1 The Dataset Used in This Tutorial

This tutorial uses a single local CSV file. Two prediction targets are demonstrated simultaneously in one API call.

You can access the DATASET from the GitHub repository.  

- [Download Full Dataset](https://github.com/SAP-samples/aicore-genai-samples/tree/main/genai-sample-apps/sap-rpt-tutorials)

**NOTE:** If you download the ZIP file, extract it and navigate to the **DATA** folder. Place the file in your designated location for further use.

**Payment Transaction Dataset — column reference:**

| Column | Role |
|---|---|
| `Transaction ID` | Index column — unique row identifier |
| `Customer ID`, `Customer Type`, `Industry`, `Region` | Feature columns |
| `Currency`, `Invoice Amount`, `Due Days`, `Credit Limit` | Feature columns |
| `Outstanding`, `Credit Usage`, `Relationship Years` | Feature columns |
| `Previous Delays`, `Avg Days Late`, `Payment Method` | Feature columns |
| `Economic Indicator`, `Quarter`, `Contact Attempts` | Feature columns |
| `Has Dispute`, `Dispute Amount` | Feature columns |
| **`Days Late`** | **Regression target** — numeric prediction |
| **`Risk Score`** | **Classification target** — category label + confidence |

Rows where a target column contains `[PREDICT]` are the prediction rows. All other rows with known values act as context rows that teach the model the pattern.

**Sample rows from the dataset:**

```
Transaction ID    Customer Type    Industry    Region           Currency    Invoice Amount    Days Late    Risk Score
TXN AZT67X0T      Small Business   Education   Middle East      USD         30214.02          [PREDICT]    [PREDICT]
TXN SY4HFYMZ      Individual       Healthcare  Middle East      USD         1045.84           14           Medium
TXN RWO7A9Z2      Small Business   Education   Europe           GBP         17920.85          10           Low
TXN C18O8PW7      Small Business   Education   Europe           GBP         12768.45          [PREDICT]    [PREDICT]
```

> **Note:** Rows with known `Days Late` and `Risk Score` values are context rows — the model learns from these. Rows marked `[PREDICT]` are the prediction rows the model will fill in.

## 26.2 Companion Notebooks

This tutorial is accompanied by a Jupyter notebook that provides a complete, executable version of all prediction steps covered in the Python SDK section. Download it from the tutorial's GitHub repository before starting the hands-on sections.

| Notebook | SDK | Runtime | Download |
|---|---|---|---|
| `rpt1_python_sdk.ipynb` | Python (`sap-ai-sdk-gen`) | Jupyter  | [Download from GitHub](#) |

> **Note:** Replace the `#` placeholder above with the actual GitHub repository link once the notebook is published. The notebook follows the same step sequence as the Python SDK section in this tutorial — credentials setup, dataset loading, context/prediction row split, model call, result parsing, and CSV export.

## 26.3 Prepare the Parquet File

This step is run **once**, before you call the `/predict_parquet` endpoint. The Python SDK steps in 26.5 read the Excel file directly and do not need it.

Run the following Python script from your project folder:

```python
import pandas as pd

# Read Excel
df = pd.read_excel("payment-delay-data.xlsx")

# Convert problematic columns to string
df["Days Late"] = df["Days Late"].astype(str)
df["Risk Score"] = df["Risk Score"].astype(str)

# Save as Parquet
df.to_parquet("payment_transactions.parquet", index=False)

print("Parquet file generated successfully!")
```

**Requirements:** `pip install pandas pyarrow openpyxl`

> **Why Parquet?** Parquet preserves column data types natively and is significantly more compact than CSV for large datasets. It is the required format for the `/predict_parquet` endpoint.

> **Row ordering rule:** Context rows must appear **before** `[PREDICT]` rows. The script validates this and warns if the ordering is incorrect.

---

## 26.4 SAP AI Launchpad

### 26.4.1 Deploy SAP RPT-1

**Step 1: Open SAP AI Launchpad.**

Log in to your SAP AI Launchpad instance. In the left navigation panel, go to **Generative AI Hub** → **Model Library**.

![img](images/ai-core-genaihub-sap-rpt-model-usage/img/model_library.png)

**Step 2: Find SAP RPT-1.**

Search for `sap-rpt-1` in the Model Library. You will see the commercial variants:

- `sap-rpt-1-small` — optimised for speed and high throughput
- `sap-rpt-1-large` — optimised for highest accuracy

Select the variant you want to deploy.

> **Already have a running deployment?** Skip Steps 3 and 4. Copy the existing Deployment ID from SAP AI Launchpad (Deployments tab, status must be Running) and use it directly in the Python SDK section.

**Step 3: Deploy the Model.**

Select your desired model variant and you should see a Deploy button on the model page. Click Deploy to start a model deployment. Once the deployment is created, you will see that the count increases by 1.

Monitor the **Deployment Status** page — wait until the status changes to **Running**.

![img](images/ai-core-genaihub-sap-rpt-model-usage/img/deployment_running.png)

![img](images/ai-core-genaihub-sap-rpt-model-usage/img/deployment_running1.png)

**Step 4: Copy the Deployment ID.**

Once the deployment status shows **Running**, open the deployment details and copy the **Deployment ID** (a string such as `da6094b22ee53449`). Keep this value — you will need it in the Python SDK section.

![img](images/ai-core-genaihub-sap-rpt-model-usage/img/deployment_url.png)

> The full predict endpoint URL follows this pattern:
> `https://<AI_API_BASE_URL>/v2/inference/deployments/<DEPLOYMENT_ID>/predict`

### 26.4.2 Run Predictions Using SAP RPT-1

With the deployment running and credentials configured, you are now ready to send prediction requests.

SAP AI Launchpad does not currently provide a direct UI for sending RPT-1 predict payloads.

For production prediction calls, use the **Python SDK** method described in 26.5.

---

## 26.5 Python SDK

### 26.5.1 Deploy SAP RPT-1

You can also create a configuration and deployment programmatically using `ai-core-sdk`.

**Step 1: Install dependencies.**

```bash
pip install ai-core-sdk sap-ai-sdk-gen pandas tabulate
```

**Step 2: Load credentials and create the AI Core client.**

```python
import time
import json
import os
from IPython.display import clear_output
from ai_core_sdk.ai_core_v2_client import AICoreV2Client

# Load credentials from creds.json
with open('creds.json') as f:
    credCF = json.load(f)

# Set environment variables from credentials
def set_environment_vars(credCF):
    env_vars = {
        'AICORE_AUTH_URL'      : credCF['url'] + '/oauth/token',
        'AICORE_CLIENT_ID'     : credCF['clientid'],
        'AICORE_CLIENT_SECRET' : credCF['clientsecret'],
        'AICORE_BASE_URL'      : credCF['serviceurls']['AI_API_URL'] + '/v2',
        'AICORE_RESOURCE_GROUP': '<YOUR_RESOURCE_GROUP>'
    }
    for key, value in env_vars.items():
        os.environ[key] = value

# Create AI Core client instance
def create_ai_core_client(credCF):
    set_environment_vars(credCF)
    return AICoreV2Client(
        base_url      = os.environ['AICORE_BASE_URL'],
        auth_url      = os.environ['AICORE_AUTH_URL'],
        client_id     = os.environ['AICORE_CLIENT_ID'],
        client_secret = os.environ['AICORE_CLIENT_SECRET'],
        resource_group= os.environ['AICORE_RESOURCE_GROUP']
    )

ai_core_client = create_ai_core_client(credCF)
print('AI Core client created successfully')
```
> **Already have a running deployment?** Skip Steps 3 and 4. Your `creds.json` and the Deployment ID from AI Launchpad are all you need. Note the Deployment ID — you will use it in the prediction steps.

**Step 3: Create a configuration for RPT-1.**

```python
from ai_api_client_sdk.models.parameter_binding import ParameterBinding

# Define configuration parameters
scenario_id    = 'foundation-models'
executable_id  = 'aicore-sap'
config_name    = 'sap-rpt-1-small-config'  

config = ai_core_client.configuration.create(
    scenario_id   = scenario_id,
    executable_id = executable_id,
    name          = config_name,
    parameter_bindings = [
        ParameterBinding(key='modelName', value='sap-rpt-1-small')
    ]
)

print(f'Configuration created — ID: {config.id}  Name: {config_name}')
```
![img](images/ai-core-genaihub-sap-rpt-model-usage/img/py_deconfig.png)

**Step 4: Create the deployment and wait until it is Running.**

```python
from ai_api_client_sdk.models.status import Status

deployment = ai_core_client.deployment.create(configuration_id=config.id)
print(f'Deployment created — ID: {deployment.id}')

# Poll until the deployment status is Running
def spinner(check_callback, timeout=300, check_every_n_seconds=10):
    start = time.time()
    while time.time() - start < timeout:
        return_value = check_callback()
        if return_value:
            return return_value
        for char in '|/-\\':
            clear_output(wait=True)
            print(f'Waiting for deployment to become ready... {char}')
            time.sleep(0.2)

def check_ready():
    updated = ai_core_client.deployment.get(deployment.id)
    return updated if updated.status == Status.RUNNING else None

ready_deployment = spinner(check_ready)
print(f'Deployment is ready — Status: {ready_deployment.status}')
print(f'Deployment ID: {ready_deployment.id}')
```
![img](images/ai-core-genaihub-sap-rpt-model-usage/img/py_deploy.png)

> **Note:** Copy the Deployment ID printed above — it is required in the prediction steps.

### 26.5.2 Run Predictions Using SAP RPT-1

With the deployment running and credentials configured, you are now ready to send prediction requests.

**Step 5: Load and prepare the dataset.**

```python
import pandas as pd

# Load your local CSV file — no joins or merging required
df = pd.read_excel('payment-delay-data.xlsx', dtype=str).fillna('')

# Configuration
INDEX_COLUMN  = 'Transaction ID'
TARGET_REG    = 'Days Late'    # regression target — numeric prediction
TARGET_CLS    = 'Risk Score'   # classification target — category + confidence
PREDICT_TOKEN = '[PREDICT]'
RPT_MODEL     = 'sap-rpt-1-small'  # or 'sap-rpt-1-large' for highest accuracy

print(f'Dataset shape : {df.shape}')
print(f'Columns       : {list(df.columns)}')
df.head(3)
```
![img](images/ai-core-genaihub-sap-rpt-model-usage/img/py_dataset.png)

**Step 6: Separate context rows from prediction rows.**

Context rows have known values in both target columns — the model learns from these. Prediction rows contain `[PREDICT]` — the model fills these in.

```python
# Context rows — rows where both targets have known (non-PREDICT) values
context_mask = (
    (df[TARGET_REG] != PREDICT_TOKEN) & (df[TARGET_REG] != '') &
    (df[TARGET_CLS] != PREDICT_TOKEN) & (df[TARGET_CLS] != '')
)
context_df = df[context_mask].copy().reset_index(drop=True)

# Prediction rows — rows where either target contains [PREDICT]
predict_mask = (
    (df[TARGET_REG] == PREDICT_TOKEN) |
    (df[TARGET_CLS] == PREDICT_TOKEN)
)
predict_df = df[predict_mask].copy().reset_index(drop=True)

print(f'Context rows (model learns from these) : {len(context_df)}')
print(f'Prediction rows (model fills these in) : {len(predict_df)}')
```
![img](images/ai-core-genaihub-sap-rpt-model-usage/img/py_cntxtrws.png)

> **How many context rows do you need?** SAP's experiments show that 1,000–2,000 randomly sampled rows are sufficient to outperform narrow AI models trained on millions of rows for most enterprise use cases. For many-class classification targets, use stratified sampling to ensure all classes appear in the context rows.

**Step 5: Build and send the RPT-1 prediction request.**

Both regression and classification targets are predicted in a single API call.

```python
from gen_ai_hub.proxy.native.sap.models import RPTRequest, PredictionConfig, TargetColumn
from gen_ai_hub.proxy.native.sap.client import RPTClient

# Context rows must come first, followed by prediction rows
all_rows = context_df.to_dict(orient='records') + predict_df.to_dict(orient='records')

# Build the prediction request
body = RPTRequest(
    prediction_config=PredictionConfig(
        target_columns=[
            TargetColumn(
                name=TARGET_REG,
                task_type='regression',
                prediction_placeholder=PREDICT_TOKEN
            ),
            TargetColumn(
                name=TARGET_CLS,
                task_type='classification',
                prediction_placeholder=PREDICT_TOKEN
            )
        ]
    ),
    index_column=INDEX_COLUMN,
    rows=all_rows
)

# Call the model
client = RPTClient()
response = client.predict(body=body, model_name=RPT_MODEL)

print(f'Predictions received: {len(response.predictions)}')
```
![img](images/ai-core-genaihub-sap-rpt-model-usage/img/py_prdreq.png)

**Step 6: Parse and display the results.**

```python
from tabulate import tabulate

results = []
for pred in response.predictions:
    results.append({
        INDEX_COLUMN             : pred[INDEX_COLUMN],
        'Predicted Days Late'    : pred[TARGET_REG][0].prediction,
        'Predicted Risk Score'   : pred[TARGET_CLS][0].prediction,
        'Risk Score Confidence'  : round(pred[TARGET_CLS][0].confidence, 4)
    })

print(tabulate(results, headers='keys', tablefmt='grid'))
```
![img](images/ai-core-genaihub-sap-rpt-model-usage/img/py_restab.png)

**Sample output:**

```
+------------------+-----------------------+------------------------+-------------------------+
| Transaction ID   |   Predicted Days Late | Predicted Risk Score   |   Risk Score Confidence |
+==================+=======================+========================+=========================+
| TXN AZT67X0T     |              20.2029  | High                   |                    0.72 |
+------------------+-----------------------+------------------------+-------------------------+
| TXN RWO7A9Z2     |              19.9569  | High                   |                    0.69 |
+------------------+-----------------------+------------------------+-------------------------+
| TXN C18O8PW7     |              18.2233  | High                   |                    0.75 |
+------------------+-----------------------+------------------------+-------------------------+
| TXN MQ5R05JP     |              41.6997  | Medium                 |                    0.62 |
+------------------+-----------------------+------------------------+-------------------------+
| TXN RO3WUTF4     |              10.7311  | High                   |                    0.78 |
+------------------+-----------------------+------------------------+-------------------------+

```

> **Reading the response:**
> - **Regression** — `pred[TARGET_REG][0].prediction` returns the numeric value directly. No confidence score is returned for regression targets.
> - **Classification** — `pred[TARGET_CLS][0].prediction` returns the category label. `pred[TARGET_CLS][0].confidence` returns a score between 0 and 1 — higher means more certain.

**Step 7: Export results to CSV.**

```python
results_df = pd.DataFrame(results)
results_df.to_csv('rpt1_predictions.csv', index=False)
print(f'Results exported to rpt1_predictions.csv ({len(results_df)} rows)')
```
![img](images/ai-core-genaihub-sap-rpt-model-usage/img/py_resexp.png)

**Important Note**

Ensure your RPT-1 deployment status is **Running** in AI Launchpad before executing the prediction steps. Calls to a stopped or pending deployment will return a `404` error.

---

## 26.6 Context Row Best Practices

Regardless of which access method you use, the quality of your context rows directly affects prediction accuracy.

| Practice | Why It Matters |
|---|---|
| Use the recommended context size for your model variant | `sap-rpt-1-small` accepts up to **2048 context rows** and **100 columns** — SAP recommends **500–2,000 rows** for a balanced trade-off between prediction quality, inference speed, and cost. `sap-rpt-1-large` accepts up to **65536 context rows** and **256 columns** — SAP recommends **4,000–8,000 rows** for complex enterprise use cases requiring highest accuracy. Both variants support up to **128 simultaneous prediction rows** and **10 simultaneous target columns** per API call. For further details on model specifications, refer to [SAP Help Portal — SAP RPT-1](https://help.sap.com/docs/sap-ai-core/generative-ai/sap-rpt-1)
| Sample randomly for balanced datasets | For most cases, random sampling from your labeled data works well |
| Use stratified sampling for many-class targets | If your classification target has many distinct categories, ensure all classes appear in the context rows |
| Use recency-biased sampling for drifting data | If your data changes over time, weight sampling toward recent records |
| Use descriptive column names | The model reads column names as semantic signals — `PAYMENT_RISK_LABEL` gives more signal than `COL_7` |

## 26.7 Troubleshooting

| Error | Likely Cause | Fix |
|---|---|---|
| `401 Unauthorized` | Token expired or wrong credentials | Re-run the OAuth token request; verify `clientId` and `clientSecret` |
| `404 Not Found` on predict endpoint | Wrong deployment ID or deployment not running | Verify deployment status is **Running** in AI Launchpad; confirm deployment ID |
| Low confidence scores (below 0.5) | Insufficient or unrepresentative context rows | Increase context rows; use stratified sampling for many-class targets |
| All rows returning the same prediction | All context rows belong to one class | Ensure context rows contain examples of all possible target categories |
| Regression predictions returning `None` | Unparseable value from model | Wrap parsing in `try/except`; check that context rows contain numeric values in the regression target column |

## 26.8 Summary

You have now covered both ways to work with SAP RPT-1: the point-and-click AI Launchpad for deployment management, and the Python SDK for full programmatic control.

| What You Did | Method |
|---|---|
| Deployed the model and obtained a Deployment ID | SAP AI Launchpad |
| Created configuration and deployment programmatically | Python SDK |
| Prepared shared Parquet file from Excel — used by all methods | Python (`pandas` + `pyarrow`) |
| Loaded Excel and ran regression + classification in one API call | Python SDK (`sap-ai-sdk-gen`) |

**Useful references:**

- [SAP RPT-1 Product Page](https://www.sap.com/products/artificial-intelligence/sap-rpt.html)
- [SAP Help Portal — SAP RPT-1](https://help.sap.com/docs/sap-ai-core/generative-ai/sap-rpt-1)
- [SAP Community — Step-by-Step Getting Started Guide](https://community.sap.com/t5/artificial-intelligence-blogs-posts/sap-rpt-1-a-step-by-step-guide-on-getting-started/ba-p/14290171)
- [SAP-samples/sap-rpt-samples on GitHub](https://github.com/SAP-samples/sap-rpt-samples)
- [SAP Community — Building a Hello World with AI Core](https://community.sap.com/t5/artificial-intelligence-blogs-posts/building-an-sap-rpt-1-quot-hello-world-quot-with-ai-core/ba-p/14292100)

Previous: [Tutorial: Optimize Prompts for Tool Calling Using a Custom LLM-as-a-Judge Metric in SAP AI Core](tutorial-prompt-optimization-custom-metric.md) · Next: [Tutorial: Tabular AI Orchestration in SAP AI Core](tutorial-ai-core-tabular-ai-orchestration.md)
