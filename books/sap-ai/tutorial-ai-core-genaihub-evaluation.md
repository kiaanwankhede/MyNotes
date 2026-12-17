# Tutorial: Generative AI Custom Evaluation - Quickstart

*This tutorial demonstrates how to use SAP AI Core Custom Evaluation to benchmark Large Language Models (LLMs) using **Prompt Registry**. It guides you through  environment setup, configuration creation, execution, and result analysis in a unified and simplified workflow.*

> [!TIP]
> **🧪 Do it hands-on in MyBTP**
> - [Generative AI Custom Evaluation - Quickstart](https://kiaanwankhede.github.io/MyBTP/#/practice/item/ai-core-genaihub-evaluation): this SAP tutorial as a guided practice, with a check at each step
> - MyBTP is a clickable imitation of the SAP screens: the data, models and SDKs are stand-ins, so results differ from a real SAP AI Core.

<!-- Restored as its own chapter on 17 Dec 2026, at Hitesh's request (it was merged into one evaluation chapter on 9 Dec 2026). SAP's pre-read stays out (his 9 Dec decision); any dataset links from it sit in the dataset steps. -->

<!-- Bruno part removed on purpose (9 Dec 2026, at Hitesh's request). When a later pass re-reads SAP's tutorial, do not add it back. -->

> **How this chapter is laid out:** one part per tool, each with all of that tool's steps in order: 19.1 SAP AI Launchpad, 19.2 Python. Follow the part for your tool. The tutorial's Bruno part is left out at your request.

## You will learn

- How to prepare and organize datasets for evaluation.
- How to configure and run evaluations in SAP AI Core.
- How to analyze and interpret aggregated evaluation results.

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
7. **Orchestration Deployment**
   Ensure at least one orchestration deployment is ready to be consumed during this process. 
Refer to [this tutorial understand the basic consumption of GenAI models using orchestration.](https://developers.sap.com/tutorials/ai-core-orchestration-consumption.html)
8. **Basic Knowledge**
    Familiarity with the orchestration workflow is recommended
9. **Install Dependencies**
    Install the required Python packages using the requirements.txt file provided.
Download [requirements.txt](https://github.com/sap-tutorials/Tutorials/blob/master/tutorials/ai-core-genaihub-evaluation/img/requirements.txt)

💡 Right-click the link above and choose **"Save link as..."** to download it directly.

## 19.1 SAP AI Launchpad

### 19.1.1 Environment Variables Setup

- Navigate to your SAP AI Core Launchpad.

- In the Workspaces section, click on "Add" to create a new workspace.
    - A workspace in SAP AI Core is a logical container that holds your resources (like models and pipelines) and provides the isolation needed for your projects.

- When prompted, enter your AI Core credentials (such as Client ID, Client Secret, and Base URL).
    - Note: If you're unsure about where to find these credentials, refer to this [guide](https://developers.sap.com/tutorials/ai-core-generative-ai.html#1c4f36d7-f345-4822-be00-c15f133ff7d8). 

- Once the workspace is successfully created, select your desired Resource Group to begin the evaluation process.

Refer to the screenshot below for guidance:
![img](images/ai-core-genaihub-evaluation/img/image_34.png)

### 19.1.2 Preparing Dataset Files

> **Note:** This step involves local setup using Python and does not require any action on the SAP AI Launchpad.

*SAP's tutorial says nothing more for SAP AI Launchpad here. The details below come from SAP's own Python steps (19.2.2, 19.2.4), the other options of this tutorial, the Comprehensive Guide's metric list (chapter 20) and SAP's Quickstart notebook. Steps and the example file are added by Claude.*

**What this step is for**
- You prepare the **test dataset**: the questions every model answers during the evaluation.
- It happens on your computer, not in AI Launchpad. AI Launchpad only meets the file again in 19.1.4, when you register it as an artifact.

**The dataset SAP uses**
- The tutorial uses the publicly available [MedicationQA dataset](https://langtest.org/docs/pages/benchmarks/medical/medicationqa/), which consists of commonly asked consumer questions about medications.
- SAP's code calls the file `medicalqna_dataset.csv` (19.2.4 and the API paths).
- SAP's samples repository has no file for this tutorial, only a placeholder (`genai-sample-apps/Evaluation/evaluation_quick_start/data/dummy.txt`). You build or download the CSV yourself.

**What the file must contain**

| Part | Rule | Where SAP says it |
|---|---|---|
| Format | A **CSV** file. SAP's Dataset API supports CSV uploads, to S3 object stores only. | The tutorial's API option |
| Question column | One column per variable in your prompt template. The template in 19.1.5 uses `{{?question}}`, so the file needs a column named `question`. | 19.1.5 |
| Reference column | Optional. Add the expected answer only if you choose metrics that compare against one. | SAP's notebook: *"If your dataset does not have a reference column, do not select metrics where reference is required."* |
| Metrics that need a reference | BERT Score, BLEU, ROUGE, Exact Match, Pointwise Correctness | Chapter 20, metric table |
| Metrics that don't | Pointwise Instruction Following, Answer Relevance, Conciseness, Content Filter on Input and on Output, Language Match | Chapter 20, metric table |

- SAP's custom-metric example reads the properties `prompt` and `reference` (chapter 20), so `reference` is the name to use for the expected answer.

**Example file** *(Added by Claude: a few rows in SAP's shape, not SAP's data)*

```csv
question,reference
"What are the benefits and side effects of ibuprofen for back pain?","Ibuprofen reduces pain and inflammation. Common side effects are stomach upset and heartburn."
"What is paracetamol used for and what are its side effects?","Paracetamol relieves mild pain and lowers fever. Too much can damage the liver."
"What does amoxicillin treat and what side effects can it have?","Amoxicillin treats bacterial infections. Side effects include diarrhoea, nausea and rash."
```

**Steps** *(Added by Claude)*
1. **Make the CSV.** Use MedicationQA questions, or your own questions for your use case. Keep the header row `question` (plus `reference` if you want reference metrics).
2. **Save it in a folder named `DATASET`** as `medicalqna_dataset.csv`.
   - Keep only this one file in the folder: SAP's Python code takes the first file it finds there (19.2.2).
   - SAP's code reads `./DATASET` in 19.2.2 but uploads `../DATASET` in 19.2.4. Put the folder where both paths reach it, or fix one of the two paths.
3. **Upload it to your object store bucket, into a `testdata` folder:** `genaiEvaluation/<your-user-id>/testdata/medicalqna_dataset.csv`. In 19.1.4 you register the folder **above** it (`genaiEvaluation/<your-user-id>`); the evaluation then reads `testdata/medicalqna_dataset.csv` inside that folder. SAP's Python code uses the same layout (19.2.4).
   - SAP's AI Launchpad steps don't say how. Use the Python cell of 19.2.4, the AWS console, or the AWS command line:

```bash
# Not run (needs your AWS credentials): copy the dataset into the bucket of your object store secret
aws s3 cp DATASET/medicalqna_dataset.csv s3://<your-bucket>/genaiEvaluation/<your-user-id>/testdata/medicalqna_dataset.csv
```

4. **Continue with 19.1.3** (object store secret), then **19.1.4**, where you register that sub-folder as the dataset artifact.

> [!TIP]
> **In MyBTP** the practice for this chapter gives you a ready `medicalqna_dataset.csv`, and you can upload it in the artifact wizard instead of a real bucket.

### 19.1.3 Registering an Object Store Secret in AI Core

- Open the **SAP AI Core Launchpad** and navigate to the **Administration** tab.
- Select the **Object Store** section from the left-hand menu.
- Click on **“Add”** to register a new object store secret.
- Fill in the required bucket details as shown in the screenshot below.

![img](images/ai-core-genaihub-evaluation/img/image_33.png)

In the **Secret** field, use the following structure to provide your AWS credentials:

```json
{
    "AWS_ACCESS_KEY_ID": "Enter Your value",
    "AWS_SECRET_ACCESS_KEY": "Enter Your value"
}
```

> ⚠️ **Important Note (Must Read)**
>
> - You must **create an object store secret** with a user defined name (for eg: default) to store **output artifacts** from orchestration runs. This is **mandatory**.
> - For **input artifacts**, you may create additional object store secrets with different names if needed.
> - If a user defined name (for eg: default) is not configured, orchestration runs will **fail** due to missing output target setup.

> [!NOTE]
> **What the form needs** *(Added by Claude, from SAP's screenshot above)*
> - **Resource Group:** the one you run the evaluation in (SAP's screenshot uses `default`).
> - **Name:** your choice, for example `default`. Note it down: in 19.1.4 you select this secret by name.
> - **Type:** `Amazon S3`. **Path Prefix:** leave it empty.
> - **Secret**, in table view: **Bucket** (your bucket's name), **Endpoint** (for example `s3.eu-central-1.amazonaws.com`), **Region** (for example `eu-central-1`), **AWS Access Key ID** and **AWS Secret Access Key**.
>   - SAP's JSON above shows only the two keys; the form asks for all five.

### 19.1.4 Upload and Register Dataset

After creating the secret, upload your evaluation files to the S3 bucket and register them as an artifact in AI Core.

> [!NOTE]
> **Before you start** *(Added by Claude)*
> - **Upload first.** SAP's AI Launchpad steps don't say how to upload the file: see 19.1.2, step 3 (Python, the AWS console or the AWS command line).
> - **The folder layout the evaluation expects:**
>   ```text
>   <your bucket>
>   └── genaiEvaluation/
>       └── <your-user-id>/            ← register this folder as the artifact (Sub-folder path)
>           └── testdata/
>               └── medicalqna_dataset.csv   ← the evaluation reads testdata/medicalqna_dataset.csv
>   ```
> - **Select Object Store:** pick the secret **you** created in 19.1.3. SAP's screenshot shows `genai-data`, its own secret; 19.1.3's screenshot names one `default`, and SAP's Python code uses `genai-quick-data-notebook`. Any name works if it is yours.

#### **Register Uploaded Files as Artifact in AI Core**

To register your evaluation dataset with SAP AI Core, you need to upload it as an artifact. Follow the instructions below using the **SAP AI Launchpad UI**.

---

- Open the **SAP AI Core Launchpad**.
- Navigate to the **Generative AI/Optimization/Artifacts** section to create dataset artifact.

![img](images/ai-core-genaihub-evaluation/img/image_19.png)

- On the **Artifacts** section, click **add**.

---

- On the **General Information** screen, enter the following:

  - **Select Scenario:** `genai-evaluations`  
  - **Name:** `genai-eval-test-data`  
  - **Description:** `Demo artifacts for evaluation flow.`
  - **Select Object Store:** `genai-data`
  - **Sub-folder path:** `genaiEvaluation/<your-user-id>`

   > 💡 Replace `<your-user-id>` with your **SAP BTP user ID** or the folder path in your object store where the evaluation files are uploaded.

- On the **Labels** screen, click **“Add Label”** and provide the following:

  - **Key:** `prompt-evaluation`  
  - **Value:** `true`  
  *(Note: The prefix `ext.ai.sap.com/` is automatically pre-filled in the UI.)*

  ![img](images/ai-core-genaihub-evaluation/img/image_21.png)

- Review all entered details carefully.
- Click **“Add”** to complete the artifact registration.

> [!TIP]
> **Check before you click Add** *(Added by Claude)*
> - **Registration Mode** and **Type: Dataset** are filled in for you.
> - The dialog shows the **Constructed artifact URL**, `ai://<your secret>/genaiEvaluation/<your-user-id>`. It must name your secret and the folder that holds `testdata/`, not the CSV file itself.

### 19.1.5 Create a Prompt Template in Prompt Registry

A Prompt Template defines:

    - The message roles (system, user, etc.)

    - Variables that get substituted from your dataset (e.g., questions)

    - Optional model configuration (temperature, max tokens, etc.)

We’ll create a prompt template to guide the model to answer the questions 

**create the Prompt Template**

- In SAP AI Launchpad, go to the left-hand menu and select Generative AI Hub → Prompt Management.

- click on Templates → create

- This is where you can define reusable templates with variables for evaluations.

![img](images/ai-core-genaihub-evaluation/img/image_007.png)

**Define the Prompt**

In the Message Blocks section:

- Add a System role message:
```json
{
  "template": [
    {
      "role": "user",
      "content": "List the benefits and side effects of the drug in the following consumer health question: {{?question}}."
    }
  ]
}
```

**Configure Variables**

Scroll down to Variable Definitions and add entries for each variable:

- question

    - Default Value: leave empty or set to en for fallback

This ensures the placeholders are dynamically substituted during evaluation.

![img](images/ai-core-genaihub-evaluation/img/image_008.png)

**Save the Template**

Click Save Template (top right):

- Scenario → genai-evaluations

- Name → prompt-registry-eval-acc-test

- Version → 1.0.0

Click Save to persist the template.

**Verify the Template**

Go to Generative AI Hub → Prompt Management → Templates and confirm:

- The template appears with the correct name, scenario, and version.

- Managed By → shows how the template is stored.

- Versioning is tracked automatically

![img](images/ai-core-genaihub-evaluation/img/image_10.png)

🔑 Tip: Always increment the version (e.g., 1.0.1, 1.0.2) when updating a template. This ensures reproducibility across evaluations.

### 19.1.6 Providing Models and Metrics for Evaluation

Metrics determine how your model outputs are evaluated during an evaluation run. They define the scoring logic that SAP AI Core uses to compare models, measure quality, and validate improvements over time.

Metrics must be supplied before creating an Evaluation Configuration.

In SAP AI Launchpad, metrics are selected visually during the Evaluation Configuration creation flow, the UI provides a selectable list of available metrics.

1. Go to Generative AI Hub → Optimization.

2. Click Create to start a new evaluation configuration.

![img](images/ai-core-genaihub-evaluation/img/image_25.png)

- Select Test Input, then:

    - Select the prompt and select more than one model

    - Select your registered dataset artifact

    - Enter the dataset path (example):
    testdata/medicalqna_dataset.csv

    - Set the number of test samples (e.g., 19)

  ![img](images/ai-core-genaihub-evaluation/img/image_ail_26.png)

- Click **Next** to go to Metrics selection.

#### Select Evaluation Metrics

Choose the metrics you want to evaluate.

You may choose one or multiple system-defined metrics—examples:

    - BERT Score

    - Pointwise Answer Relevance

    - Pointwise Correctness

    - Pointwise Instruction Following

![img](images/ai-core-genaihub-evaluation/img/image_27.png)

---

> 📘 **Helpful Resources**:
> 
> - [System-Defined Evaluation Metrics – SAP Documentation](https://help.sap.com/docs/sap-ai-core/generative-ai-hub/system-defined-evaluation-metrics)  

> **Note: You may select additional metrics based on your use case.**

**Note:** 

To compare different models and generate a leaderboard, you must select more than one model. 
When multiple models are provided, the evaluation system automatically creates separate 
evaluation runs for each model within the same execution. This enables the evaluation workflow 
to compare the runs and compute head-to-head win rates across the selected models.

### 19.1.7 Define and Create Evaluation Configurations

Once your dataset artifact is registered, the next step is to create an Evaluation Configuration.

An Evaluation Configuration tells SAP AI Core:

    - which dataset to evaluate

    - which prompt/model or orchestration config to use

    - which metrics to compute

    - which orchestration deployment endpoint to call

    - how many repetitions to run

    - which test dataset file to load

This configuration becomes the blueprint for your evaluation execution.

**Steps to Create Evaluation Configuration**

In Additional Configuration

- Set **Number of Repetitions** to `1`.
- Choose an existing deployment for **Orchestration Endpoint**.

    ![img](images/ai-core-genaihub-evaluation/img/image_29.png)
---

#### Final Review & Start

- Review all the details on the summary page.
- Once confirmed, click **Create** to start the evaluation job.

![img](images/ai-core-genaihub-evaluation/img/image_40.png)

> ✅ You have now successfully configured and triggered a Generative AI Evaluation.

### 19.1.8 Create and Run Evaluation Execution

After creating the Evaluation Configuration, the next step is to execute it.

Execution triggers the evaluation workflow, which:

    - Reads the test dataset

    - Generates submissions to the orchestration service

    - Collects model outputs

    - Computes all selected metrics

    - Produces aggregate and raw evaluation results

The process is identical for SAP AI Launchpad and Python, with only the invocation method differing.

- Once the evaluation configuration is created, the system automatically triggers an evaluation execution.

- Follow these steps to monitor its progress and verify completion:

    - Navigate to **ML Operations** in the SAP AI Core Launchpad.

    - In the sidebar, click **Executions**.
    
    ![img](images/ai-core-genaihub-evaluation/img/image_41.png)

    - Locate the most recent execution triggered by your evaluation configuration. You can use the timestamp or configuration name to identify it.

    - Click on the execution entry to open its details. The Current Status will update as the process runs.

    ![img](images/ai-core-genaihub-evaluation/img/image_31.png)

- Once the Target Status reaches **COMPLETED** , your evaluation has successfully finished.

> [For More information](https://help.sap.com/docs/sap-ai-core/generative-ai-hub/create-evaluation)

Track Execution Status

The execution page will show:

    - Unknown

    - Pending

    - Running

    - Completed

Once completed, you can navigate to:

    - Outputs → Tracking Metrics (aggregate results)

    - Output Artifacts (raw results stored in the SQLite DB)

### 19.1.9 View and Analyze Evaluation Results

Once the evaluation execution is complete, SAP AI Core generates both aggregated metrics and detailed instance-level results.
These results help compare model performance, understand quality metrics, and debug issues.

Once the evaluation workflow execution is completed, this step retrieves the aggregated evaluation metrics from the SAP AI Core service by specifying the run name.

1. Go to Optimizations 

2. In the runs section , select the runs you created

3. you can View detailed results of a runs across your selected metrics and models

This is the easiest way to visually inspect evaluation outcomes and compare multiple model runs.

![img](images/ai-core-genaihub-evaluation/img/image_46_01.png)

- Compare run performance across your selected metrics. Metrics are aggregated at run level.

![img](images/ai-core-genaihub-evaluation/img/image_46.png)

![img](images/ai-core-genaihub-evaluation/img/image_46a.png)

### 19.1.10 Delete Evaluation Artifacts and Configurations

Over time, your workspace may accumulate old configurations, executions, and metrics.
SAP AI Core allows you to safely delete these resources once they are no longer needed.

This section explains how to delete:

    - Evaluation Executions

    - Evaluation Configurations

⚠️ Important:

Deletions are permanent and cannot be undone.

**Delete Executions**

1. Go to ML Operations → Executions

2. Select the execution

3. Click Delete

4. Confirm the deletion

**Delete Evaluation Configurations**

1. Go to ML Operations → Configurations

2. Select the configuration you created

3. Click Delete

---

## 19.2 Python

### 19.2.1 Environment Variables Setup

- Open **Visual Studio Code or Jupyter Notebook**. Create a new file with the .ipynb extension (e.g., custom_evaluation.ipynb).
- Create a **.env** file in the root directory of your project.
- Add your **AI Core** and **AWS credentials** as shown below.

```env
# AICORE CREDENTIALS
AICORE_CLIENT_ID=<AICORE CLIENT ID>  
AICORE_CLIENT_SECRET=<AICORE CLIENT SECRET>
AICORE_AUTH_URL=<AICORE AUTH URL>
AICORE_BASE_URL=<AICORE BASE URL>
AICORE_RESOURCE_GROUP=<AICORE RESOURCE GROUP>

# AWS CREDENTIALS
AWS_ACCESS_KEY=<AWS ACCESS KEY>
AWS_BUCKET_ID=<AWS BUCKET ID>
AWS_REGION=<AWS REGION>
AWS_SECRET_ACCESS_KEY=<AWS SECRET ACCESS KEY> 

# ORCHESTRATION DEPLOYMENT URL
DEPLOYMENT_URL=<DEPLOYMENT URL>
```

**Note:** Replace placeholders (e.g., CLIENT_ID, CLIENT_SECRET, etc) with your actual environment credentials.

Refer to the below screenshot for clarity:
![img](images/ai-core-genaihub-evaluation/img/image_1.png)

#### Install Dependencies

Install the required packages using the [requirements.txt](https://github.com/sap-tutorials/Tutorials/blob/master/tutorials/ai-core-genaihub-evaluation/img/requirements.txt) file you downloaded in the Prerequisites section.
```bash
pip install -r requirements.txt
```
#### Connect to AI Core Instance

Once the environment variables are set and dependencies are installed, run the following code to connect to your instance:

```PYTHON
# Loading the credentials from the env file
from gen_ai_hub.proxy.gen_ai_hub_proxy import GenAIHubProxyClient
from dotenv import load_dotenv
import os

load_dotenv(override=True)

# Fetching environment variables
AICORE_BASE_URL = os.getenv("AICORE_BASE_URL")
AICORE_RESOURCE_GROUP = os.getenv("AICORE_RESOURCE_GROUP")
AICORE_AUTH_URL = os.getenv("AICORE_AUTH_URL")
AICORE_CLIENT_ID = os.getenv("AICORE_CLIENT_ID")
AICORE_CLIENT_SECRET = os.getenv("AICORE_CLIENT_SECRET")

AWS_ACCESS_KEY = os.getenv("AWS_ACCESS_KEY")
AWS_BUCKET_ID = os.getenv("AWS_BUCKET_ID")
AWS_REGION = os.getenv("AWS_REGION")
AWS_SECRET_ACCESS_KEY = os.getenv("AWS_SECRET_ACCESS_KEY")
DEPLOYMENT_URL = os.getenv("DEPLOYMENT_URL")

# Initializing the GenAIHubProxyClient
client = GenAIHubProxyClient(
    base_url=AICORE_BASE_URL,
    auth_url=AICORE_AUTH_URL,
    client_id=AICORE_CLIENT_ID,
    client_secret=AICORE_CLIENT_SECRET,
    resource_group=AICORE_RESOURCE_GROUP
)
```

**NOTE:** 
- Ensure the **requirements.txt** installation completes successfully before running the code.
- If you face any issues, recheck your **.env** values and installed packages.

### 19.2.2 Preparing Dataset Files

In this step, the evaluation notebook dynamically detects the dataset file from a predefined folder structure.
You are not required to hardcode the dataset filename.

```Python
import os
import json

def get_dataset_file_name(folder_path):
    """
    Retrieves the name of the first file in the specified folder.
    """
    if not os.path.isdir(folder_path):
        print(f"The folder path '{folder_path}' does not exist.")
        return None

    items_in_folder = os.listdir(folder_path)

    for item in items_in_folder:
        item_path = os.path.join(folder_path, item)
        if os.path.isfile(item_path):
            return item

    print(f"No files were found in the folder '{folder_path}'.")
    return None

# --- MAIN EXECUTION ---
DATASET_FOLDER = "./DATASET"

DATASET_NAME = get_dataset_file_name(DATASET_FOLDER)

if  DATASET_NAME:
    print(f"Dataset name: {DATASET_NAME}")
else:
    print("Missing run or dataset file.")
    raise SystemExit("Exiting due to missing run/dataset file.")
```

![img](images/ai-core-genaihub-evaluation/img/image_py_dtst.png)

### 19.2.3 Registering an Object Store Secret in AI Core

To make your evaluation files available for AI Core orchestration, you need to:

- Upload them to an object store (e.g., AWS S3).
- Register the object store secret in AI Core.

#### **Setup Authentication and Headers**

First, define the authentication headers for AI Core REST API calls.

```PYTHON
def _get_headers():
    headers = {
        "Authorization": client.get_ai_core_token(),
        "AI-Resource-Group": AICORE_RESOURCE_GROUP,
        "Content-Type": "application/json",
    }
    return headers
```

#### **Register Object Store Secret in AI Core**

Register your S3 bucket and credentials as a secret.

```PYTHON
# Register S3 secret with AI Core which will be used an input source 
import requests
import json
import logging

def delete_oss_secret(oss_name=""):
    headers = _get_headers()
    
    DELETE_SECRETS_ENDPOINT = f'/v2/admin/objectStoreSecrets/{oss_name}'
    request_url = f"{AICORE_BASE_URL}{DELETE_SECRETS_ENDPOINT}"
    
    try:
        response = requests.delete(request_url, headers=headers, timeout=120)
        if response.status_code == 202:
            print(f"Successfully deleted object store secret: {oss_name}")
        elif response.status_code == 404:
            print(f"Object store secret not found: {oss_name}. It may not exist.")
        else:
            logging.error(f"Failed to delete object store secret: {oss_name}, Status Code: {response.status_code}")
    except Exception as e:
        logging.error(f"Error occurred while attempting to delete object store secret: {e}")
        raise

def register_oss_secret(oss_name="", path_prefix=""):
    headers = _get_headers()
    
    POST_SECRETS_ENDPOINT = '/v2/admin/objectStoreSecrets'
    request_url = f"{AICORE_BASE_URL}{POST_SECRETS_ENDPOINT}"
    
    request_body = {
        "name": oss_name,
        "data": {
            "AWS_ACCESS_KEY_ID": AWS_ACCESS_KEY,
            "AWS_SECRET_ACCESS_KEY": AWS_SECRET_ACCESS_KEY
        },
        "type": "S3",
        "bucket": AWS_BUCKET_ID,
        "endpoint": "s3-eu-central-1.amazonaws.com",
        "region": AWS_REGION,
        "pathPrefix": path_prefix,
        "verifyssl": "0",
        "usehttps": "1",
    }
    try:
        response = requests.post(
            request_url, headers=headers, data=json.dumps(request_body), timeout=120
        )
        result = response.json()
        return result
    except:
        logging.error("Error occurred while attempting to create object store secret")
        raise
        
delete_oss_secret(oss_name="default")
delete_oss_secret(oss_name="genai-quick-data-notebook")
        
register_oss_secret(oss_name="default", path_prefix="")
register_oss_secret(oss_name="genai-quick-data-notebook", path_prefix="")
```

![img](images/ai-core-genaihub-evaluation/img/image_objsec.png)

> ⚠️ **Important Note (Must Read)**
>
> - You must **create an object store secret** with a user defined name (for eg: default) to store **output artifacts** from orchestration runs. This is **mandatory**.
> - For **input artifacts**, you may create additional object store secrets with different names if needed.
> - If a user defined name (for eg: default) is not configured, orchestration runs will **fail** due to missing output target setup.

### 19.2.4 Upload and Register Dataset

After creating the secret, organize your evaluation files into the eval/ folder testdata. Upload them to S3 and register as artifacts in AI Core.

#### **Upload Files to S3 Bucket**
```python
# uploading these files to Object store to register as an artifact inside ai core

import boto3
import os
import uuid

def upload_folder_to_s3(folder_path, bucket_name, s3_prefix=""):
    """
    Upload a folder to an S3 bucket recursively.

    :param folder_path: The local folder path to upload.
    :param bucket_name: The name of the S3 bucket.
    :param s3_prefix: Optional prefix to use for the S3 keys (e.g., subfolder in the bucket).
    """
    s3_client = boto3.client(
            's3',
            aws_access_key_id=AWS_ACCESS_KEY,
            aws_secret_access_key=AWS_SECRET_ACCESS_KEY,
            region_name=AWS_REGION
            )

    for root, dirs, files in os.walk(folder_path):
        for file_name in files:
            print("val of root is ", file_name)
            local_path = os.path.join(root, file_name)
            # Compute the relative path for the S3 key
            relative_path = os.path.relpath(local_path, folder_path)
            s3_key = os.path.join(s3_prefix, relative_path).replace("\\", "/")  # Ensure S3-compatible paths
            print("val of s3 key is ", s3_key)
            print(f"Uploading {local_path} to s3://{bucket_name}/{s3_key}")
            
            # Upload the file
            s3_client.upload_file(local_path, bucket_name, s3_key)

# Example usage
folder_to_upload_testdata = "../DATASET"
user_directory_prefix = "" # replace with your i-number as string here
prefix_guid = user_directory_prefix if user_directory_prefix is not None else str(uuid.uuid4().hex)
s3_testdata_prefix = f"genaiEvaluation/{prefix_guid}/testdata" # Leave empty for root of the bucket

upload_folder_to_s3(folder_to_upload_testdata, AWS_BUCKET_ID, s3_testdata_prefix)
input_artifact_path = f"ai://genai-quick-data-notebook/genaiEvaluation/{prefix_guid}"
```
 ![img](images/ai-core-genaihub-evaluation/img/image_5.png)

#### **Register Uploaded Files as Artifact in AI Core**

```Python
import requests
import logging
# Registering the uploaded files from AWS as artifacts to use inside configuration.

def register_artifact():
    headers = _get_headers()
    
    GET_ARTIFACTS_ENDPOINT = '/v2/lm/artifacts'
    request_url = f"{AICORE_BASE_URL}{GET_ARTIFACTS_ENDPOINT}"
    
    request_body = {
        "labels": [
            {
            "key": "ext.ai.sap.com/prompt-evaluation",
            "value": "true"
            }
        ],
        "name": "genai-eval-simplified-test-data",
        "kind": "other",
        "url": input_artifact_path, # input artifact path
        "description": "demo artifacts for evaluation flow.",
        "scenarioId": "genai-evaluations"
    }
    try:
        response = requests.post(
            request_url, headers=headers, data=json.dumps(request_body), timeout=120
        )
        result = response.json()
        print(result)
        return result['id']
    except:
        print("Error occurred while attempting to register artifact")
        raise
        
artifact_id = register_artifact()
```
![img](images/ai-core-genaihub-evaluation/img/image_6.png)

### 19.2.5 Create a Prompt Template in Prompt Registry

The following code defines a function `create_prompt_template()` that creates a new **Prompt Template** in the SAP AI Core **Prompt Registry**.

```python
def create_prompt_template():
    headers = _get_headers()
    GET_PROMPT_TEMPLATES_ENDPOINT = '/v2/lm/promptTemplates'
    request_url = f"{AICORE_BASE_URL}{GET_PROMPT_TEMPLATES_ENDPOINT}"
    
    
    prompt_template = {
    "template": [
        {
        "role": "user",
        "content": "List the benefits and side effects of the drug in the following consumer health question: {{?question}}."
        }
    ]
    }

    request_body = {
    "name": "prompt-registry-eval-demo",
    "version": "1.0.0",
    "scenario": "genai-evaluations",
    "spec": prompt_template
    }
    try:
        response = requests.post(
            request_url, headers=headers, data=json.dumps(request_body), timeout=120
        )
        if(response.status_code != 200):
            raise
        result = response.json()
        print(result)
        return result['id']
    except:
        logging.error("Error occurred while attempting to create a prompt template")
        raise

prompt_template_id = create_prompt_template()
```
![img](images/ai-core-genaihub-evaluation/img/image__py_pmtreg.png)

**Note**

If you wish to use a prompt template that already exists in prompt registry, you can manually set prompt_template_id in the next cell and skip executing this cell

If you already have an existing template set the ID manually:

```python
prompt_template_id = "<your_template_id>"
```

🔑 Tip: Always increment the version (e.g., 1.0.1, 1.0.2) when updating a template. This ensures reproducibility across evaluations.

### 19.2.6 Providing Models and Metrics for Evaluation

Metrics determine how your model outputs are evaluated during an evaluation run. They define the scoring logic that SAP AI Core uses to compare models, measure quality, and validate improvements over time.

Metrics must be supplied before creating an Evaluation Configuration.

**Select your Models**
 
Add the models you wish to use in the string `selected_models_str`

```Python
# Manual selection of models
selected_models_str="gemini-2.5-pro:001,gpt-4o:2024-08-06,gpt-5:2025-08-07"
print("Selected models string:", selected_models_str)
```

**Metrics Handling in Python Notebook (Automatic Detection & Creation)**

When running the evaluation through the Python notebook, metric setup is partially automated.
Before the evaluation configuration is created, the script performs the following:

    - Users can manually specify metric IDs

    - It checks if each metric already exists in AI Core

    - If not found → creates it automatically

    - Prints final list of metric IDs used for evaluation

This ensures all metrics exist before the evaluation configuration is created.

```python
# Manual Selection of Metrics
selected_metrics_str = "Pointwise Conciseness,Pointwise Instruction Following,Pointwise Correctness,Pointwise Answer Relevance,Exact Match,BLEU,ROUGE,Content Filter on Input,Content Filter on Output"
print(selected_metrics_str)
```
![img](images/ai-core-genaihub-evaluation/img/image_py03.png)

This ensures all required metrics are available before launching the evaluation.

**Note:** 

To compare different models and generate a leaderboard, you must select more than one model. 
When multiple models are provided, the evaluation system automatically creates separate 
evaluation runs for each model within the same execution. This enables the evaluation workflow 
to compare the runs and compute head-to-head win rates across the selected models.

### 19.2.7 Define and Create Evaluation Configurations

When using the Python notebook, the evaluation configuration is created automatically based on your selections.
Before creating the configuration, the notebook will:

    - Load the dataset artifact ID

    - Resolve metric IDs 

    - Load prompt template IDs

    - Validate all required parameters

**Sample parameter setup:**

```Python
import json
test_data_path = f"testdata/{DATASET_NAME}" # specify the test data path here. For the full folder just specifying testdata will work
test_datasets = json.dumps({'path': test_data_path, 'type': 'csv'})
metrics_list = selected_metrics_str
models_list = selected_models_str
print(f"Selected metrics: {metrics_list}")
print(f"Selected models: {models_list}")
orchestration_deployment_url = deployment_url # needs to specify this to use a specific deployment id
repetitions = "1"
```

#### Create Configuration Body

The notebook builds the configuration using the required SAP AI Core fields:

    - scenarioId

    - executableId

    - dataset artifact binding

    - selected metrics

    - test dataset details

    - repetitions

    - orchestration deployment URL

    - promptTemplate

    - models.

The following function dynamically creates the configuration body for AI Core. 

```Python
#  creating an AICORE Configuration.
import requests

request_body = {
    "name": "genai-eval-conf",
    "scenarioId": "genai-evaluations",
    "executableId": "genai-evaluations-simplified",
    "inputArtifactBindings": [
        {
            "key": "datasetFolder",
            "artifactId": artifact_id
        }
    ],
    "parameterBindings": [
        {
            "key": "repetitions",
            "value": repetitions
        },
        {
            "key": "orchestrationDeploymentURL",
            "value": orchestration_deployment_url
        },
        {
            "key": "metrics",
            "value": metrics_list
        },
        {
            "key": "testDataset",
            "value": test_datasets
        },
        {
            "key": "promptTemplate",
            "value": prompt_template_id
        },
        {
            "key": "models",
            "value": models_list
        }
    ]
}

def create_aicore_configuration():
    headers = _get_headers()
    GET_CONFIGURATIONS_ENDPOINT = '/v2/lm/configurations'
    request_url = f"{AICORE_BASE_URL}{GET_CONFIGURATIONS_ENDPOINT}"
    try:
        print(request_body)
        response = requests.post(
            request_url, headers=headers, data=json.dumps(request_body), timeout=120
        )
        print(response)
        if(response.status_code != 201):
            raise Exception(f"Failed to create configuration: {response.status_code} - {response.text}")
        result = response.json()
        print(result)
        print(request_body)
        return result['id']
    except:
        logging.error("Error occurred while attempting to create a Configuration")
        raise
        
configuration_id = create_aicore_configuration()
```

You will receive a configuration ID, which is required for the next step (Execution).

![img](images/ai-core-genaihub-evaluation/img/image_py_con.png)

SAP AI Core returns a configuration ID, which is used to trigger the evaluation execution.

### 19.2.8 Create and Run Evaluation Execution

After creating the Evaluation Configuration, the next step is to execute it.

Execution triggers the evaluation workflow, which:

    - Reads the test dataset

    - Generates submissions to the orchestration service

    - Collects model outputs

    - Computes all selected metrics

    - Produces aggregate and raw evaluation results

The process is identical for SAP AI Launchpad and Python, with only the invocation method differing.

Once the configuration is ready, the next step is to trigger an execution.
An execution is a single evaluation run based on the configuration you defined.

**Create Execution**

The following function starts the evaluation in SAP AI Core using the configuration ID:

```python
# create an execution with the created configuration.

import requests
def create_execution():
    headers = _get_headers()
    GET_EXECUTIONS_ENDPOINT = '/v2/lm/executions'
    request_url = f"{AICORE_BASE_URL}{GET_EXECUTIONS_ENDPOINT}"
    request_body = {"configurationId" : configuration_id} 
    try:
        response = requests.post(
            request_url, headers=headers, data=json.dumps(request_body), timeout=120
        )
        print("response received is ", response)
        result = response.json()
        print(result)
        return result['id']
    except:
        logging.error("Error occurred while attempting to create an execution")
        raise
 

execution_id = create_execution()
```
![img](images/ai-core-genaihub-evaluation/img/image_44.png)

#### Monitor Execution Status

The execution progresses through states:

UNKNOWN → PENDING → RUNNING → COMPLETED

```python
# get execution status
import requests
def get_execution_status(execution_id):
    headers = _get_headers()
    LOG_EXECUTIONS_ENDPOINT = f'/v2/lm/executions/{execution_id}'
    request_url = f"{AICORE_BASE_URL}{LOG_EXECUTIONS_ENDPOINT}"
    try:
        response = requests.get(
            request_url, headers=headers, timeout=120
        )
        print("response received is ", response)
        result = response.json()
        return result
    except:
        logging.error("Error occurred while attempting to get execution status")
        raise
 

get_execution_status(execution_id)
```

#### Automatic Polling

To continuously monitor until the evaluation finishes:

```python
# Polling the execution status until it is COMPLETED or DEAD or timeout occurs
def poll_execution_status(execution_id, timeout_minutes=1800, poll_interval=30):
    start_time = time.time()
    while True:
        result = get_execution_status(execution_id)
        print(f"Execution Status: {result.get('status')}")
        if result.get("status") == "COMPLETED":
            print(f"Execution completed successfully in {time.time() - start_time} seconds, proceed to fetch results.")
            break
        if result.get("status") == "DEAD":
            print(f"Execution failed with status DEAD in {time.time() - start_time} seconds. Check the logs for more details.")
            break
        if time.time() - start_time > timeout_minutes * 60:
            raise TimeoutError(f"Execution status polling timed out after {timeout_minutes} minutes.")
        time.sleep(poll_interval)

```

![img](images/ai-core-genaihub-evaluation/img/image_45.png)

✅ Once the execution status shows COMPLETED, the evaluation results are available and can be analyzed in the next step.

### 19.2.9 View and Analyze Evaluation Results

Once the evaluation execution is complete, SAP AI Core generates both aggregated metrics and detailed instance-level results.
These results help compare model performance, understand quality metrics, and debug issues.

The notebook includes utility scripts to retrieve aggregated metrics, download detailed artifacts, and inspect SQLite results.This returns all metric values per evaluated run, which your notebook then:

    - Aggregated evaluation metrics 

    - Raw instance-level results 

    - Prepares for ranking and scoring

**Retrieve Aggregate Metrics (Tracking API)**

Aggregated metrics summarize performance across all test samples.
To fetch them using execution ID:

```Python
# Get aggregate metrics using execution id
import requests
def retrieve_aggregate_metrics(execution_id):
    headers = _get_headers()
    GET_METRICS_ENDPOINT = f'/v2/lm/metrics?tagFilters=evaluation.ai.sap.com/child-of={execution_id}'
    request_url = f"{AICORE_BASE_URL}{GET_METRICS_ENDPOINT}"
    try:
        response = requests.get(request_url, headers=headers, timeout=120)
        print("response received is ", response)
        result = response.json()
        return result
    except:
        logging.error("Error occurred while attempting to retreive aggeregate metrics for the run")
        raise

runs_data = retrieve_aggregate_metrics(execution_id)
```

**Transform Metrics by Model**

Each run contains tags that identify the evaluated model.

```python
import pandas as pd

def get_model_from_run(run):
    for tag in run.get("tags", []):
        if tag.get("name") == "evaluation.ai.sap.com/model":
            return tag.get("value")

def aggregate_metrics_by_model(runs_list):
    transformed_data = []
    for run in runs_list:
        model = get_model_from_run(run)
        for metric in run["metrics"]:
            metric_value = metric.get("value")

            # Override only for /mode
            if metric.get("name").endswith("/mode"):
                for label in metric.get("labels", []):
                    if label.get("name") == "evaluation.ai.sap.com/mode_category":
                        metric_value = label.get("value")
                        break
            output_json = {
                "model": model,
                "metrics_name": metric.get("name"),
                "metric_value": metric_value
            }
            transformed_data.append(output_json)
    return transformed_data

def create_metrics_pivot_table(transformed_data):
    """
    Creates a pivot table where rows are models and columns are metrics.
    
    Args:
        transformed_data: List of dictionaries with 'model', 'metrics_name', 'metric_value'
    
    Returns:
        DataFrame with models as rows and metrics as columns
    """
    # Convert list of dictionaries to DataFrame
    df = pd.DataFrame(transformed_data)
    
    # Create pivot table
    pivot_table = df.pivot_table(
        index='model',
        columns='metrics_name',
        values='metric_value',
        aggfunc='first'  # Use 'first' to get the single value, or 'mean' if there are duplicates
    )
    
    return pivot_table

transformed_data = aggregate_metrics_by_model(runs_data['resources'])
metrics_pivot = create_metrics_pivot_table(transformed_data)

HTML(metrics_pivot.to_html())
```
![img](images/ai-core-genaihub-evaluation/img/image_47.png)

**Download Raw Results (Output Artifact)**

All detailed evaluation outputs are stored as an output artifact in your object store. To download all output files programmatically:

```python
# download the result artifacts from Object store.
import boto3

def download_all_objects(prefix, destination_folder):
    """
    Recursively download all objects from an S3 bucket starting with a specific prefix.

    :param bucket_name: Name of the S3 bucket.
    :param prefix: Prefix to filter objects in the bucket.
    :param destination_folder: Local folder to save the downloaded files.
    """
    s3_client = boto3.client(
            's3',
            aws_access_key_id=AWS_ACCESS_KEY,
            aws_secret_access_key=AWS_SECRET_ACCESS_KEY,
            region_name=AWS_REGION
            )

    # Ensure the destination folder exists
    if not os.path.exists(destination_folder):
        os.makedirs(destination_folder)

    # Paginate through objects
    paginator = s3_client.get_paginator('list_objects_v2')
    pages = paginator.paginate(Bucket=AWS_BUCKET_ID, Prefix=prefix)

    for page in pages:
        if 'Contents' in page:
            for obj in page['Contents']:
                key = obj['Key']
                local_file_path = os.path.join(destination_folder, os.path.relpath(key, prefix))

                # Ensure the local directory structure exists
                local_directory = os.path.dirname(local_file_path)
                if not os.path.exists(local_directory):
                    os.makedirs(local_directory)

                # Download the object
                print(f"Downloading {key} to {local_file_path}")
                s3_client.download_file(AWS_BUCKET_ID, key, local_file_path)

# Download the evaluation results from the object store. Look at execution status under "outputArtifacts" key to see the 'url'
# which shows the data path of where your output results are stored
EXECUTION_ID = execution_id
sqlite_db_prefix = f'{EXECUTION_ID}/tmp/'  # change the prefix based on where your output artifact is stored in the bucket.
destination_folder = 'results-new'

download_all_objects(sqlite_db_prefix, destination_folder)
```

![img](images/ai-core-genaihub-evaluation/img/image_48.png)

**View Detailed Results (SQLite DB)**

The evaluation stores detailed instance-level results in results.db.

Example: Reading SQLite tables:

```python
# viewing the results from sqlite db in tabular format..
import sqlite3
import pandas as pd
from IPython.display import display, HTML

# Path to your SQLite database file
db_file = 'results-new/results.db'

connection = sqlite3.connect(db_file)

# Specify the table names you want to display
table_names = ['run','configuration', 'submission', 'submission_result', 'evaluation_result'] 

# Create the CSS and HTML container
html_content = """
<style>
/* Container to hold all tables */
.fixed-container {
    max-height: 600px;  /* Total container height */
    overflow-y: auto;   /* Vertical scroll for container */
    border: 2px solid #ddd;
    padding: 10px;
}

/* Table styling */
.table-container table {
    border-collapse: collapse; /* Merge table borders */
    width: 100%; /* Full width for tables */
    margin-bottom: 20px; /* Space between tables */
}

.table-container th, .table-container td {
    border: 1px solid #ddd; /* Add gridlines */
    text-align: left;       /* Align text to the left */
    padding: 8px;           /* Cell padding */
    white-space: nowrap;    /* Prevent text wrapping */
}

.table-container th {
    font-weight: bold;         /* Bold header text */
}

/* Allow dynamic column widths */
.table-container td {
    white-space: nowrap;   /* Prevent wrapping for long text */
}

</style>
<div class="fixed-container">
"""

for table_name in table_names:
    query = f"SELECT * FROM {table_name};"
    df = pd.read_sql_query(query, connection)
    # If you want to see all the rows across all tables, remove/comment the next line
    df = df.head(5)  # Limiting the number of rows displayed
    table_html = df.to_html(classes='table-container', index=False)
    html_content += f"""
    <div class="table-container">
        <h3>Table: {table_name}</h3>
        {table_html}
    </div>
    """

html_content += "</div>"

display(HTML(html_content))

# Close the connection
connection.close()
```

![img](images/ai-core-genaihub-evaluation/img/image_py_rk.png)

#### Process and Rank Results

This step generates a leaderboard ranking models by their Win Rate (percentage of pairwise victories), providing a robust, comparative measure of the best-performing model and prompt configuration.

```Python

import pandas as pd
import numpy as np
import sqlite3
import json
import os
from IPython.display import display, HTML

# ==========================================
# 1. CONFIGURATION (Separated Groups)
# ==========================================
METRIC_GROUPS = {
    "Categorical": {
        "type": "categorical",
        "description": "Weighted Average (1-5 scale)",
        "metrics": [
            "Pointwise Conciseness", 
            "Pointwise Instruction Following", 
            "Pointwise Correctness", 
            "Pointwise Answer Relevance"
        ]
    },
    "Boolean": {
        "type": "categorical", # Uses same weighted avg logic (0 or 1)
        "description": "Pass Rate (0-1 scale)",
        "metrics": [
            "Exact Match",
            "Content Filter on Input",
            "Content Filter on Output",
            "Language Match",
            "JSON Schema Match"
        ]
    },
    "Numerical": {
        "type": "numerical",
        "description": "Mean Value",
        "metrics": [
            "BLEU", 
            "ROUGE", 
            "BERT Score",
            "test-metric"
        ]
    }
}

# ==========================================
# 2. DATA EXTRACTION
# ==========================================
def extract_db_metadata(db_path):
    if not os.path.exists(db_path): return pd.DataFrame()
    conn = sqlite3.connect(db_path)
    df_runs = pd.read_sql_query("SELECT id, name, tags, config FROM run", conn)
    conn.close()
    
    meta_data = []
    for _, row in df_runs.iterrows():
        run_id = str(row["id"])
        run_name = str(row["name"])
        tags = {}
        config = {}
        try: tags = json.loads(row["tags"]) if isinstance(row["tags"], str) else row["tags"]
        except: pass
        try: config = json.loads(row["config"]) if isinstance(row["config"], str) else row["config"]
        except: pass

        model = "Unknown"
        try: model = config["modules"]["prompt_templating"]["model"]["name"]
        except:
            if isinstance(tags, dict): model = tags.get("evaluation.ai.sap.com/model", "Unknown")
            elif isinstance(tags, list):
                for t in tags: 
                    if t.get("key") == "evaluation.ai.sap.com/model": model = t.get("value")

        meta_data.append({"run_id": run_id, "run_name": run_name, "model": model})
    return pd.DataFrame(meta_data)

def extract_api_metrics(runs_data_resource):
    flat_data = []
    for run in runs_data_resource:
        model = "Unknown"
        for t in run.get("tags", []):
            if t.get("name") == "evaluation.ai.sap.com/model":
                model = t.get("value")
                break
        for m in run.get("metrics", []):
            clean_name = m.get("name", "").replace('"', '').strip()
            flat_data.append({
                "model": model,
                "metrics_name_clean": clean_name,
                "metric_value": m.get("value")
            })
    df = pd.DataFrame(flat_data)
    df['metric_value'] = pd.to_numeric(df['metric_value'], errors='coerce')
    return df

# ==========================================
# 3. SCORING & HELM LOGIC
# ==========================================
def calculate_weighted_avg_score(row, cols):
    """ Returns a score based on counts. 
        Categorical: 1-5 scale. 
        Boolean: 0-1 scale (Pass Rate). 
    """
    total_score = 0
    total_count = 0
    # Check counts 0-5 (covers Boolean 0/1 and Categorical 1-5)
    for rating in range(0, 6):
        col_name = next((c for c in cols if f"/{rating}/count" in c), None)
        if col_name and not pd.isna(row[col_name]):
            count = row[col_name]
            total_score += count * rating
            total_count += count
    return total_score / total_count if total_count > 0 else 0.0

def get_metric_score_series(df_metrics, metric_name, group_type):
    """ Returns a Series of SCORES (Scalar) for each model for a specific metric """
    subset = df_metrics[df_metrics['metrics_name_clean'].str.startswith(metric_name)]
    if subset.empty: return None

    # Pivot to get columns for this metric
    pivot = subset.pivot_table(index='model', columns='metrics_name_clean', values='metric_value', aggfunc='first')
    cols = pivot.columns.tolist()
    
    if group_type == "categorical":
        # Calculate Weighted Average (or Pass Rate for Boolean)
        return pivot.apply(lambda row: calculate_weighted_avg_score(row, cols), axis=1)
    else:
        # Calculate Mean (Numerical)
        c_mean = next((c for c in cols if "mean" in c), None)
        if c_mean: return pivot[c_mean]
        return None

def calculate_group_win_rate(score_table):
    """
    Calculates HELM Win Rate: % of times a model beats another model across all metrics in this group.
    """
    models = score_table.index.tolist()
    metrics = score_table.columns.tolist()
    win_rates = {}

    for model_a in models:
        wins = 0
        comparisons = 0
        
        for model_b in models:
            if model_a == model_b: continue
            
            # Compare across ALL metrics in this table
            for metric in metrics:
                score_a = score_table.at[model_a, metric]
                score_b = score_table.at[model_b, metric]
                
                # Only compare valid scores
                if pd.isna(score_a) or pd.isna(score_b): continue
                
                comparisons += 1
                if score_a > score_b:
                    wins += 1
        
        win_rates[model_a] = wins / comparisons if comparisons > 0 else 0.0
        
    return pd.Series(win_rates)

# ==========================================
# 4. EXECUTION
# ==========================================
db_file = 'results-new/results.db'

# A. Metadata
df_db_meta = extract_db_metadata(db_file)
df_db_unique = df_db_meta.drop_duplicates(subset=['model'], keep='last')

# B. CSS
html_content = """
<style>
.fixed-container {
    max-height: 600px;
    overflow-y: auto;
    border: 2px solid #ddd;
    padding: 10px;
}
.table-container table {
    border-collapse: collapse;
    width: 100%;
    margin-bottom: 20px;
}
.table-container th, .table-container td {
    border: 1px solid #ddd;
    text-align: left;
    padding: 8px;
    white-space: nowrap;
}
.table-container th {
    font-weight: bold;
}
.table-container td {
    white-space: nowrap;
}
</style>
<div class="fixed-container">
"""
if 'runs_data' in locals() and runs_data:
    df_metrics_all = extract_api_metrics(runs_data['resources'])
    
    for group_name, config in METRIC_GROUPS.items():
        
        # 1. Build Score Table
        score_table = pd.DataFrame(index=df_db_unique['model'].unique())
        score_table.index.name = 'model'
        
        valid_metrics = []
        
        # 2. Calculate Scores
        for metric in config["metrics"]:
            scores = get_metric_score_series(df_metrics_all, metric, config["type"])
            if scores is not None:
                score_table[metric] = scores
                valid_metrics.append(metric)
        
        if not valid_metrics:
            continue

        # 3. Calculate HELM Win Rate (Specific to this group)
        score_table['Win Rate'] = calculate_group_win_rate(score_table[valid_metrics])
        
        # 4. Calculate Final Rank
        score_table['Final Rank'] = score_table['Win Rate'].rank(ascending=False, method='min')
        
        # 5. Merge & Format
        df_final = pd.merge(df_db_unique, score_table, on='model', how='inner')
        df_final = df_final.sort_values('Final Rank')
        
        # Rounding
        for c in valid_metrics: df_final[c] = df_final[c].fillna(0.0).astype(float).round(4)
        df_final['Win Rate'] = df_final['Win Rate'].fillna(0.0).astype(float).round(4)
        df_final['Final Rank'] = df_final['Final Rank'].fillna(0).astype(int)
        
        # Columns
        meta_cols = ['run_id', 'run_name', 'model']
        final_cols = meta_cols + ['Win Rate', 'Final Rank'] + valid_metrics
        
        # 6. Generate HTML
        table_html = df_final[final_cols].to_html(classes='table-container', index=False)
        
        html_content += f"""
        <div class="table-container">
            <h3>{group_name} Comparison</h3>
            <p><i>Values: {config['description']}. Win Rate based on head-to-head performance.</i></p>
            {table_html}
        </div>
        """

    html_content += "</div>"
    display(HTML(html_content))
    
else:
    print("'runs_data' missing.")
```
![img](images/ai-core-genaihub-evaluation/img/image_py_rnk1.png)

### 19.2.10 Delete Evaluation Artifacts and Configurations

Over time, your workspace may accumulate old configurations, executions, and metrics.
SAP AI Core allows you to safely delete these resources once they are no longer needed.

This section explains how to delete:

    - Evaluation Executions

    - Evaluation Configurations

⚠️ Important:

Deletions are permanent and cannot be undone.

**1. Delete an Evaluation Execution**

```python
#Delete Execution Id
def delete_execution():
    headers = _get_headers()
    EXEC_ID = execution_id
    GET_EXECUTIONS_ENDPOINT = '/v2/lm/executions/'
    request_url = f"{AICORE_BASE_URL}{GET_EXECUTIONS_ENDPOINT}{EXEC_ID}"
    try:
        response = requests.delete(
                request_url, headers=headers, params={"AI-Resource-Group":AICORE_RESOURCE_GROUP}, timeout=120
            )
        print(response)
        if(response.status_code != 202):
            raise
        result = response.json()
        print(result)
    except:
        logging.error("Error occurred while attempting to delete a Configuration")
        raise
    
delete_execution()
```
**2. Delete an Evaluation Configuration**

```python
def delete_configuration(configuration_id):
    headers = _get_headers()
    endpoint = f"/v2/lm/configurations/{configuration_id}"
    url = f"{AICORE_BASE_URL}{endpoint}"

    response = requests.delete(url, headers=headers)
    print("Status:", response.status_code)
    print(response.text)

# Example:
delete_configuration(configuration_id)
```


## 19.3 Using evaluation in real projects

*Added by Claude, from our discussion on 17 Dec 2026. Not from SAP's tutorial. SAP facts are marked with where they come from.*

### 19.3.1 AI Launchpad or Python: which one to learn

- 19.1 and 19.2 are **two ways to do the same evaluation**, not two steps. Pick one per run.
  - Doing both on a real system creates everything twice: secrets, artifacts, runs.
  - SAP's Python code names its secret `genai-quick-data-notebook`, not the one from 19.1.3.

| | 19.1 SAP AI Launchpad | 19.2 Python |
|---|---|---|
| How | Clicks in AI Launchpad | Notebook code calling SAP AI Core's REST API, boto3 for the upload |
| Dataset upload | Not covered by SAP; see 19.1.2, step 3 | In code (19.2.4) |
| Results | Runs and the compare view | Also `results.db`, a table per model and a leaderboard (19.2.9) |

- **For a developer, the Python path matters more.** AI Launchpad is enough to learn the objects and for a one-off check.
- Code is needed to:
  - rerun the same test set after every prompt or model change
  - gate a release in CI/CD (stop it if scores drop)
  - build, upload and version test data
  - analyse results beyond the compare view
- **Learning order:** run 19.1 once to see the flow, then learn 19.2 properly.

### 19.3.2 When you need evaluation

| Scenario | The question it answers | Example |
|---|---|---|
| Choosing a model | Which model is good enough at the lowest cost? | A support assistant: three models on 200 real customer questions |
| Changing a prompt | Did the new prompt really get better? | Old vs new system prompt of an HR policy bot, on the same test set |
| Switching or upgrading a model | Does the new version break anything? | A model version is retired, or a newer one appears in the hub |
| Release gate (CI/CD) | Can this change go to production? | The pipeline runs the evaluation and stops below a threshold |
| RAG quality | Are answers grounded in our documents? | Groundedness metrics on known questions (chapter 21) |
| Format and safety | Does the output follow the rules? | JSON schema match, content filters, language match |
| Proof for the business | Can we show it is reliable before go-live? | Scores on a reviewed test set, for the customer or audit |
| Monitoring | Has quality drifted? | The same test set every month, next to inference observability (chapter 22) |

- **Not needed for:** quick prototypes, one-off scripts where you read every answer, features where a wrong answer does no harm.
- **The rule:** evaluate as soon as a feature goes to real users, and again on every model or prompt change.

### 19.3.3 What an evaluation costs

- An evaluation is a batch of real model calls. It is billed like any generative AI hub use: per token in and out, converted to SAP's capacity units (SAP Note 3437766; see [SAP AI 3.12](sap-ai-core-launchpad.md)).

| Cost driver | Why |
|---|---|
| Generating answers | Test rows × models × repetitions. 200 rows × 3 models × 1 repetition = 600 calls |
| LLM-as-a-judge metrics | Each judge metric adds roughly one more call per answer |
| Computed metrics (BLEU, ROUGE, BERT Score, exact match, JSON schema, language match) | Calculated, not asked of an LLM, so little or no token cost |
| Grounding evaluation | Retrieved context makes every prompt longer |
| Storage | The dataset and `results.db` in S3 cost very little |

- **Not confirmed:** whether the evaluation job itself is billed separately from the model calls.
- **Keep it cheap:**
  - 20 to 50 good questions to compare prompts; more only for release gates
  - one repetition unless you measure how much answers vary
  - two or three candidate models, not all of them
  - computed metrics where you have references; judge metrics only where you need judgement
  - a cheaper judge model where you can choose it (custom metrics, chapter 20)

### 19.3.4 Not only questions and answers: summarizing resumes

- Evaluation works for any prompt that turns an input into an output: summarization, extraction, classification, translation, email drafting, SQL generation.
- Questions and answers are only SAP's example.

| Part | SAP's example | Resume summaries |
|---|---|---|
| Dataset column | `question` | `resume`, the resume text |
| Reference column (optional) | `reference`, the expected answer | `reference`, a summary written or approved by a recruiter |
| Template | `…consumer health question: {{?question}}` | `Summarize this resume in 5 bullets: total experience, key skills, last role, education, notable achievements. Use only facts from the resume. {{?resume}}` |

```csv
resume,reference
"Priya S. Data engineer, 6 years. Python, Spark, Azure. Led migration of 40 pipelines to Databricks. B.Tech CSE 2018.","- 6 years as a data engineer
- Skills: Python, Spark, Azure
- Led migration of 40 pipelines to Databricks
- B.Tech CSE (2018)"
```

| Metric | Checks | Needs a reference? |
|---|---|---|
| ROUGE, BERT Score | How close the summary is to the recruiter's | Yes |
| Pointwise Instruction Following | 5 bullets, the required fields, the format | No |
| Pointwise Conciseness | Short enough | No |
| Pointwise Correctness | Facts right | Yes |
| Custom LLM-as-a-judge (chapter 20) | Your own rule, for example no invented facts, scored 1 to 5 | Optional |

> [!WARNING]
> **⚠️ Resumes are personal data**
> - Use anonymized or synthetic test resumes.
> - Evaluate with an orchestration configuration that has **data masking** on (option 2 in chapter 20; masking in [chapter 11](tutorial-ai-core-orchestration-consumption-v2.md), 11.2).
> - Long inputs mean many input tokens: start with 20 to 30 resumes.
> - Put long text in double quotes in the CSV, as above.

### 19.3.5 Evaluating without reference answers

- **No reference, no:** ROUGE, BLEU, BERT Score, Exact Match, Pointwise Correctness.
- **Still available:** Instruction Following, Conciseness, Answer Relevance, JSON Schema Match, Content Filter on Input and Output, Language Match.
- **The key check for summaries is faithfulness, and it needs no reference:**
  - a custom LLM-as-a-judge metric (chapter 20) that gets the prompt, which holds the resume, and the summary
  - send only the prompt, without `reference`
  - Definition: "Check the summary against the resume in the prompt."
  - Criteria: every fact appears in the resume; no invented skills, employers or years; all 5 fields covered.
  - Rating rubric: 1 = invented facts, 3 = correct but incomplete, 5 = complete and faithful.
- **Make the judge trustworthy:**
  - use a judge from a different model family than the models you test
  - read 10 to 20 judged answers yourself; if you agree, trust the rest
  - without references, compare relatively (prompt A vs B, model X vs Y), not as absolute grades
- **Build references over time:** a strong model drafts summaries for 20 to 30 resumes, a recruiter corrects them, and you can then add ROUGE and Correctness.

### 19.3.6 The metrics: how they are computed, and which to choose

*Added by Claude: the standard definitions. SAP's metric list (chapter 20) links BLEU, ROUGE and BERT Score to the Hugging Face `evaluate` implementations; which ROUGE variant, embedding model and judge model SAP uses, and how it averages, are not confirmed here.*

**Computed metrics** (code, no LLM call)

| Metric | How it is computed | Score | Needs a reference |
|---|---|---|---|
| **BLEU** | Share of the output's word sequences (1 to 4 words) that also appear in the reference (precision), with a penalty if the output is too short | 0 to 1 | Yes |
| **ROUGE** | Share of the reference's words (ROUGE-1), word pairs (ROUGE-2) or longest common word sequence (ROUGE-L) found in the output (recall-oriented, often reported as F1) | 0 to 1 | Yes |
| **BERT Score** | Each word of output and reference becomes an embedding; each word is matched to its most similar word on the other side (cosine similarity); averaged into precision, recall and F1 | about 0 to 1 | Yes |
| **Exact Match** | Output identical to the reference (after trimming) | true / false | Yes |
| **JSON Schema Match** | Output parses as JSON and passes your schema (fields, types, allowed values) | true / false | No (a schema) |
| **Language Match** | Detected language of the output equals the expected one | true / false | No |
| **Content Filter on Input / Output** | Whether orchestration's filter blocked the prompt or the answer | true / false | No |

**Worked example: one question, two generated answers**

| | Text |
|---|---|
| **Question** | What does ibuprofen do? |
| **Expected answer** (reference, from your dataset) | Ibuprofen reduces pain and inflammation |
| **Generated answer A** (correct, other words) | Ibuprofen **lowers** pain and inflammation |
| **Generated answer B** (wrong fact) | Ibuprofen **increases** pain and inflammation |

**Step 1: compare word by word** (the same for A and B, since only one word differs)

| Expected | Ibuprofen | reduces | pain | and | inflammation |
|---|---|---|---|---|---|
| **Answer A** | Ibuprofen ✅ | lowers ❌ | pain ✅ | and ✅ | inflammation ✅ |
| **Answer B** | Ibuprofen ✅ | increases ❌ | pain ✅ | and ✅ | inflammation ✅ |

**Step 2: each metric's score**

| Metric | How it counts here | Answer A (correct) | Answer B (wrong) |
|---|---|---|---|
| **ROUGE-1** | Matching single words: 4 of the 5 expected words appear | **0.8** | **0.8** |
| **BLEU** (shown with 1- and 2-word pieces) | Single words: 4 of 5 match (0.8). Word pairs: 2 of 4 match ("pain and", "and inflammation"; "Ibuprofen lowers" and "lowers pain" don't). Combined: √(0.8 × 0.5) | **0.63** | **0.63** |
| **BERT Score** | Compares meaning word by word through embeddings: "lowers" is close to "reduces"; "increases" is further away, but the rest of the sentence still matches | **High**, close to 1 | **Still fairly high** |
| **Exact Match** | Is the text identical? | **false** | **false** |
| **Pointwise Correctness** (judge) | A judge model reads question, expected answer and generated answer | **High** (same meaning) | **Low** (opposite meaning) |

**What the example teaches**
- ROUGE and BLEU give the right answer and the wrong answer **the same score**: they count words, not meaning.
- BERT Score separates them a little, because it compares meaning; one wrong word in a long answer barely moves it.
- Exact Match fails both, although A is correct.
- Only the **judge** (Correctness, or a custom faithfulness metric) sees that B says the opposite. That is why facts need a judge metric.
- *The BLEU value uses only 1- and 2-word pieces to keep it readable; standard BLEU also uses 3- and 4-word pieces and is lower still. The BERT Score and judge results are described, not computed.*

**LLM-as-a-judge metrics** (a judge model rates each answer)

| Metric | What the judge checks | Score | Needs a reference |
|---|---|---|---|
| **Pointwise Instruction Following** | Did the answer follow the instructions in the prompt (format, length, steps)? | Rubric rating, e.g. 1 to 5 | No |
| **Pointwise Correctness** | Is the answer correct, compared with the reference? | Rubric rating | Yes |
| **Pointwise Answer Relevance** | Is the answer about what was asked? | Rubric rating | No |
| **Pointwise Conciseness** | Is the answer short and to the point? | Rubric rating | No |
| **Custom metric** (chapter 20) | Your own definition, criteria, rubric and examples | Your rubric | Optional |

| Step | What happens |
|---|---|
| 1. Judge prompt | For each answer, the judge model gets the metric's definition, criteria and rating rubric, plus the user prompt, the answer, and the reference if the metric uses one |
| 2. Rating | It returns a rating and an explanation |
| 3. Aggregation | Ratings are averaged per run (one run per model) |
| "Pointwise" | Each answer is judged on its own, not against another model's answer |

**Which metric when**

| Your task or question | Choose | Why |
|---|---|---|
| Facts must be right (QA, policy answers) | Pointwise Correctness (with references), or a custom faithfulness judge | Overlap metrics can't see an invented fact |
| Summaries | ROUGE (coverage) + BERT Score (meaning) with references; a custom faithfulness judge without | Summaries are paraphrased: BERT Score tolerates it, the judge catches invented facts |
| Translation, fixed wording | BLEU (+ BERT Score) | Rewards matching phrasing |
| Classification, IDs, yes/no | Exact Match | One right answer |
| Structured output for an agent or API | JSON Schema Match | Deterministic format check |
| Did it follow the instructions (format, length, bullets)? | Pointwise Instruction Following, Conciseness | No reference needed |
| Is the answer on topic? | Pointwise Answer Relevance | No reference needed |
| Multilingual app | Language Match | Cheap, deterministic |
| Safety | Content Filter on Input / Output | Shows how often the filters fire |
| RAG: is it grounded in the documents? | The grounding metrics of chapter 21 | Built for retrieved context |
| Your own business rule | A custom LLM-as-a-judge metric | Your definition and rubric |

| Rule of thumb | Why |
|---|---|
| Prefer **computed** metrics where you have references | Cheap, repeatable, no judge bias |
| Use **judge** metrics for quality you can't count | Correctness, relevance, tone, faithfulness need judgement |
| Combine **one quality metric with one format or safety metric** | Selecting everything adds judge calls and cost (19.3.3) |
| No references? | See 19.3.5 |

<details class="qa"><summary>Interview: BLEU, ROUGE or BERT Score for evaluating summaries?</summary>

- ROUGE measures how much of the reference summary's content the output covers.
- BERT Score compares meaning through embeddings, so paraphrases still score well.
- BLEU suits translation-like tasks with fixed wording, not summaries.
- *Stronger answer:* none of them catches invented facts, so add a correctness or custom faithfulness judge.

</details>

<details class="qa"><summary>Interview: computed metric or LLM-as-a-judge: how do you decide?</summary>

- Computed when there is a reference or a rule (schema, exact value, language): cheap, deterministic, repeatable.
- Judge when quality needs judgement (correctness, relevance, faithfulness) or there is no single right answer.
- Judges cost a call per answer and can be biased.
- *Stronger answer:* use a judge from a different model family, calibrate it on 10 to 20 answers you rate yourself, and keep computed checks for format and safety.

</details>

<details class="qa"><summary>Interview: how would you evaluate a resume summarizer before release?</summary>

- A test set of 20 to 30 anonymized resumes, rerun on every prompt or model change.
- Reference-free checks: instruction following, conciseness, and a custom judge for faithfulness (no invented facts).
- Reference metrics (ROUGE, Correctness) once a recruiter has approved summaries.
- *Stronger answer:* run it in CI as a release gate, with data masking on and a judge from another model family.

</details>

---

Previous: [Tutorial: Using small language models on SAP AI Core](tutorial-ai-core-custom-slm.md) · Next: [Tutorial: Custom Evaluation for Generative AI – Comprehensive Guide](tutorial-ai-core-genaihub-evaluation-comprehensive.md)
