# Tutorial: Custom Evaluation for Generative AI: quickstart, custom metrics and grounding

*Use SAP AI Core Custom Evaluation to benchmark Large Language Models (LLMs): with a prompt from **Prompt Registry** or an **Orchestration Registry** configuration, with system-defined or custom metrics, and for groundedness in a Retrieval-Augmented Generation (RAG) scenario.*

<!-- Merged on 9 Dec 2026, at Hitesh's request, from three SAP tutorials (Generative AI Custom Evaluation - Quickstart; Custom Evaluation for Generative AI - Comprehensive Guide; GenAI Grounding Evaluations), which were SAP AI chapters 20, 21 and 22. Their Bruno parts were removed on purpose. When a later pass re-reads these tutorials, add new facts to the matching step; do not split the chapter again or add the Bruno parts back. -->

> **How this chapter is laid out:** 20.1 is the pre-read. 20.2 (SAP AI Launchpad) and 20.3 (Python) run one custom evaluation, step by step. Steps 5 and 6 come in two options: option 1 uses a prompt template from Prompt Registry (SAP's Quickstart), option 2 an Orchestration Registry configuration, with custom metrics (SAP's Comprehensive Guide); step 7 says what changes for option 2. 20.4 (SAP AI Launchpad) and 20.5 (Python) evaluate groundedness in a RAG scenario. 20.6 and 20.7 put the Python of 20.3 and 20.5 into one table and one script, with the mistakes in SAP's code fixed. The tutorials' Bruno parts are left out at your request.

## You will learn

- How to prepare and organize datasets for evaluation.
- How to configure and run evaluations in SAP AI Core.
- How to analyze and interpret aggregated evaluation results.
- How to configure a grounding evaluation workflow in SAP AI Core.
- How to upload and manage RAG-based test datasets that include retrieved context.
- How to define grounding-specific evaluation metrics for assessing LLM responses.
- How to execute grounding evaluations and analyze the grounding results.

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
Download requirements.txt for the part you follow: [option 1, Quickstart](https://github.com/sap-tutorials/Tutorials/blob/master/tutorials/ai-core-genaihub-evaluation/img/requirements.txt), [option 2, Comprehensive Guide](https://github.com/sap-tutorials/Tutorials/blob/master/tutorials/ai-core-genaihub-evaluation-comprehensive/img/requirements.txt), [grounding evaluation](https://github.com/sap-tutorials/Tutorials/blob/master/tutorials/ai-core-genaihub-evaluation-with-grounding/img/requirements.txt)

💡 Right-click the link above and choose **"Save link as..."** to download it directly.

## 20.1 Pre-read

### 20.1.1 Custom evaluation

**Quickstart (option 1).** This tutorial is designed for users who are unfamiliar with AI Core services and do not require flexibility in their use case. This tutorial is setup in a way that provides automatic setup for your evaluation where only the dataset is minimally required.
It demonstrates a quick start simplified workflow for using AI Core's custom evaluation capabilities to benchmark Large Language Models (LLMs), and evaluate different prompts for a specific use case. It utilizes the public [MedicationQA dataset](https://langtest.org/docs/pages/benchmarks/medical/medicationqa/) to showcase how to compute industry-standard metrics and assess the reliability of LLM-generated responses.

**Comprehensive Guide (option 2).** This tutorial which showcases how a user can use AI Core custom evaluation to benchmark their large language models, evaluate orchestration configuration or prompts for their use case.
It uses publicly available [MedicationQA dataset](https://langtest.org/docs/pages/benchmarks/medical/medicationqa/) which consists of commonly asked consumer questions about medications. The workload computes industry standard metrics to check the reliability of the response generate by llm.

It extends the Quick Start tutorial and is intended for Application Developers and Data Scientists who already know the basics of GenAI workflows in SAP AI Core.

### 20.1.2 How to provide prompts

In this evaluation workflow, prompts can be provided in two different ways.
Before proceeding, understand the available approaches and choose the one that fits your requirement.

**🔹 Option 1 – Prompt Template + Model (Prompt Registry)**

    - The prompt is stored in the Prompt Registry

    - The model is referenced directly in the evaluation configuration

    - Prompts are reusable and version-controlled

    - Best suited for standardized or production-grade workflows

**📌 When to use this?**

If you want reusable, versioned prompts that can be managed independently.

👉 If you would like to see this approach in action, see option 1 in 20.2.5 and 20.3.5, from the Evaluation Quickstart tutorial, which demonstrates the Prompt Registry method.

**🔹 Option 2 – Orchestration Registry (Inline Prompt)**

    - The prompt is defined directly inside the orchestration configuration

    - No separate prompt registry entry is required

    - Ideal for ad-hoc, experimental, or one-time evaluations

**📌 When to use this?**

If the prompt is specific to this evaluation and does not need reuse or versioning.

### 20.1.3 Understanding metrics

Metrics determine how your model outputs are evaluated during an evaluation run. They define the scoring logic that SAP AI Core uses to compare models, measure quality, and validate improvements over time.

In SAP AI Core, metrics are configured during the **Create Evaluation Configuration** step:

```json
"metrics": "Content Filter on Input,Pointwise Instruction Following,Content Filter on Output"
```

You can specify one or multiple metrics (comma-separated).

#### Types of Metrics

SAP AI Core supports two major types:

1. System-defined Metrics (Ready to use)

2. Custom Metrics (User-defined)

**1. System-defined Metrics**

These are built-in metrics provided by SAP AI Core. No additional setup required.

They are grouped into two categories:

**Computed Metrics**

These use reference data, schema validation, or deterministic logic.

| Name                     | Description                                                   | Reference required |
---------------------------------------------------------------------------------------------|------------------|
| BERT Score               | https://huggingface.co/spaces/evaluate-metric/bertscore                                                                                    | Yes              |
| BLEU                     | https://huggingface.co/spaces/evaluate-metric/bleu                                                                                         | Yes              |
| ROUGE                    | https://huggingface.co/spaces/evaluate-metric/rouge                                                                                        | Yes              |
| JSON Schema Match        | validates LLM generated response against a predefined Json schema, returns boolean result.                                                                                      | Yes              |
| Content Filter on Input  | Whether orchestration input was rejected by the input filter                                                                                       | No               |
| Content Filter on Output | Whether orchestration output was rejected by the output filter                                                                                       | No               |
| Exact Match              | Whether the output exactly matches the reference                                                                                    | Yes              |
| Language Match           | The metric returns true/false to indicate if the text matches the given language                                                                                     | No               |

👉 Use computed metrics when:

    - You have ground truth/reference answers

    - You need deterministic validation

    - You want schema validation

**model-as-a-judge metrics**

These use a judge LLM to evaluate responses qualitatively.

| Name                            | Description                                              | Reference required |--------------------------------------------------------------------------------------------------------------------
| Pointwise Instruction Following | assess the model's ability to follow instructions provided in the user prompt                                                                                       | No               |
| Pointwise Correctness          | assess the model's ability to provide a correct response based on the user prompt                                                                                       | Yes              |
| Pointwise Answer Relevance     | assess the model's response is related to user prompt                                                                                       | No               |
| Pointwise Conciseness          | assess the model's response is a short and concise answer to user prompt                                                                                       | No               |
| 

*Entries marked with an asterisk (*) are experimental metrics.

👉 Use model-as-a-judge metrics when:

    - You need qualitative evaluation

    - No exact ground truth exists

    - You want human-like evaluation logic

#### Custom Metrics (User-defined metrics)

When system metrics are insufficient, you can define your own metric.

Custom metrics can be used to evaluate the LLM outputs according to the unique needs of a use case. A user-defined llm-as-a-judge metric uses a judge LLM along with a rubric to compute a metric rating. The output of a llm-as-a-judge metric can be numeric or text.

The system defines a structure for the judge prompts and users provide the metric definition in the pre-defined format. Relevant instructions, such as output instructions, are automatically added to ensure the desired output from the LLM.

**Custom Metric Definition Structure**

```json
{
  "scenario": "genai-evaluations",
  "metricName": "my_custom_metric",
  "version": "0.0.1",
  "type": "structured",
  "model_configuration": {
    "model_name": "string",
    "model_version": "string"
  },
  "prompt_configuration": {
    "evaluation_task": "Describe the goal of this evaluation.",
    "criteria": "Explain how evaluation is performed.",
    "rating_rubric": [
      {
        "rating": 1,
        "rule": "Poor quality response"
      },
      {
        "rating": 5,
        "rule": "Excellent response"
      }
    ],
    "include_properties": ["prompt", "reference"],
    "examples": [
      {
        "prompt": "Sample prompt",
        "response": "Sample response",
        "reference": "Expected answer",
        "rating": 5,
        "explanation": "Why this rating was given"
      }
    ]
  }
}
```
**NOTE**: "scenario" and "metricName" and "version" is a required parameter for the custom metric in evaluation configuration.

**NOTE**: The user must provide at least one prompt, system or user prompt, or both prompts can be provided.

**Model Availability Notice** 

⚠️ If gpt-4.1 (2025-04-14) is not available in your region:

    - LLM-as-a-Judge metrics cannot be executed

    - Evaluation service depends on this specific model version

### 20.1.4 Grounding evaluation

In RAG-based enterprise applications, model responses must be grounded in trusted data sources such as enterprise documents, knowledge bases, or curated repositories. SAP AI Core’s evaluation capabilities allow you to systematically measure grounding quality, retrieval relevance, and alignment of generated responses with source content.

This tutorial uses a structured evaluation dataset named **emanual.csv** Placed inside the folder **DATASET_RAG**

You can access the DATASET_RAG.zip from the GitHub repository.  

- [Download Full Dataset as ZIP](https://github.com/SAP-samples/aicore-genai-samples/tree/main/genai-sample-apps/Evaluation/evaluation_with_grounding/data)  

**NOTE:** If you download the ZIP file, extract it and navigate to the **DATASET_RAG** folder. Place the entire folder in your designated location for further use.  
  
**Dataset**

It leverages the publicly available **emanual.csv**, which contains commonly asked emanual questions. Each entry includes:

    - topic (user query)
    - answer
    - context

#### How it works

- A query and its retrieved context are sent to the model.

- The model generates a grounded response.

- The grounding metrics evaluate if the output faithfully uses the provided context.

#### Notebook Reference

For hands-on execution and end-to-end reference, use the accompanying [Evaluation Grounding Notebook](https://github.com/SAP-samples/aicore-genai-samples/blob/main/genai-sample-apps/Evaluation/evaluation_with_grounding/evaluation_RAG.ipynb ). It includes complete Python code examples that align with each step of this tutorial — from dataset preparation and artifact registration to configuration creation, execution, and result retrieval.

💡 Even though this tutorial provides stepwise code snippets for clarity, the notebook contains all required imports, object initializations, and helper functions to run the flow seamlessly in one place.

**To use the notebook:**
- Download and open [notebook](https://github.com/SAP-samples/aicore-genai-samples/blob/main/genai-sample-apps/Evaluation/evaluation_with_grounding/evaluation_RAG.ipynb) in your preferred environment (e.g., VS Code, JupyterLab).
- Configure your environment variables such as AICORE_BASE_URL, AICORE_AUTH_TOKEN, and object store credentials .
- Execute each cell in order to reproduce the complete Evaluation Grounding workflow demonstrated in this tutorial.

## 20.2 SAP AI Launchpad

### 20.2.1 Environment Variables Setup

- Navigate to your SAP AI Core Launchpad.

- In the Workspaces section, click on "Add" to create a new workspace.
    - A workspace in SAP AI Core is a logical container that holds your resources (like models and pipelines) and provides the isolation needed for your projects.

- When prompted, enter your AI Core credentials (such as Client ID, Client Secret, and Base URL).
    - Note: If you're unsure about where to find these credentials, refer to this [guide](https://developers.sap.com/tutorials/ai-core-generative-ai.html#1c4f36d7-f345-4822-be00-c15f133ff7d8). 

- Once the workspace is successfully created, select your desired Resource Group to begin the evaluation process.

Refer to the screenshot below for guidance:
![img](images/ai-core-genaihub-evaluation/img/image_34.png)

### 20.2.2 Preparing Dataset Files

> **Note:** This step involves local setup using Python and does not require any action on the SAP AI Launchpad.

### 20.2.3 Registering an Object Store Secret in AI Core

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

### 20.2.4 Upload and Register Dataset

After creating the secret, upload your evaluation files to the S3 bucket and register them as an artifact in AI Core.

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

### 20.2.5 Create a Prompt Template in Prompt Registry or Orchestration Registry

Pick one option (20.1.2).

**Option 1: Prompt Registry** (from SAP's Quickstart)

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

**Option 2: Orchestration Registry** (from SAP's Comprehensive Guide)

In this tutorial, we will use the **Orchestration Registry (Inline Prompt)** approach.

**Create Orchestration Registry Configuration**

Go to Generative AI Hub → Orchestration → Orchestration Configurations

- click create

- In templating  add the system prompt

```json
List the benefits and side effects of the drug in the following consumer health question: {{?question}}.
```
![img](images/ai-core-genaihub-evaluation-comprehensive/img/image_ail_or1.png)

- select the model in model configuration and save the orchestration registry

![img](images/ai-core-genaihub-evaluation-comprehensive/img/image_ail_or2.png)

![img](images/ai-core-genaihub-evaluation-comprehensive/img/image_ail_or3.png)

### 20.2.6 Providing Models and Metrics for Evaluation

Pick one option (20.1.2).

**Option 1: Prompt Registry** (from SAP's Quickstart)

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

    - Set the number of test samples (e.g., 20)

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

**Option 2: Orchestration Registry** (from SAP's Comprehensive Guide)

Metrics determine how your model outputs are evaluated during an evaluation run. They define the scoring logic that SAP AI Core uses to compare models, measure quality, and validate improvements over time.

Metrics must be supplied before creating an Evaluation Configuration.

In SAP AI Launchpad, metrics are selected visually during the Evaluation Configuration creation flow.

You can choose:

    - System-defined metrics

    - Custom metrics (your own definitions stored in the metric registry — cannot be created directly in AI Launchpad; to use them, register them via API mentioned in the same step and then select them in the Evaluation Configuration)

No manual JSON input is needed—the UI provides a selectable list of available metrics.

1. Go to Generative AI Hub → Optimization.

2. Click Create to start a new evaluation configuration.

![img](images/ai-core-genaihub-evaluation-comprehensive/img/image_25.png)

- In Select Test Input section, 

    - select orchestration configuration   

    - Select your registered dataset artifact

    - Enter the dataset path (example):
    testdata/medicalqna_dataset.csv

    - Set the number of test samples (e.g., 20)

  ![img](images/ai-core-genaihub-evaluation-comprehensive/img/image_26.png)

- Click **Next** to go to Metrics selection.

#### Select Evaluation Metrics

Choose the metrics you want to evaluate.

You may choose one or multiple system-defined or custom metrics—examples:

    - BERT Score

    - Content Filter on Input

    - Pointwise Instruction Following

    - Content Filter on Output

![img](images/ai-core-genaihub-evaluation-comprehensive/img/image_27.png)

---

> 📘 **Helpful Resources**:
> 
> - [System-Defined Evaluation Metrics – SAP Documentation](https://help.sap.com/docs/sap-ai-core/generative-ai-hub/system-defined-evaluation-metrics)  
> - [Define Your Own Custom Metrics – SAP Guide](https://help.sap.com/docs/sap-ai-core/generative-ai-hub/custom-metrics)  
>   *(If your evaluation requires domain-specific or advanced scoring logic)*

> **Note: You may select additional metrics based on your use case.**

**Note**

To evaluate and compare multiple models in a single execution, you must create a distinct orchestration registry ID for each model you wish to test. Assign a different foundation model to each registry ID, and then pass this list of registry IDs into your evaluation configuration. This ensures the system generates separate, comparable runs for each model simultaneously.

### 20.2.7 Define and Create Evaluation Configurations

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

**Option 2:** create the Orchestration Registry configuration (20.2.5) before this step. The review page then shows the orchestration configuration and its metrics, which can include custom ones, instead of a prompt template and models:

![img](images/ai-core-genaihub-evaluation-comprehensive/img/image_40.png)

> ✅ You have now successfully configured and triggered a Generative AI Evaluation.

### 20.2.8 Create and Run Evaluation Execution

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

### 20.2.9 View and Analyze Evaluation Results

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

### 20.2.10 Delete Evaluation Artifacts and Configurations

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

## 20.3 Python

### 20.3.1 Environment Variables Setup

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

### 20.3.2 Preparing Dataset Files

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

### 20.3.3 Registering an Object Store Secret in AI Core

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

### 20.3.4 Upload and Register Dataset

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

### 20.3.5 Create a Prompt Template in Prompt Registry or Orchestration Registry

Pick one option (20.1.2).

**Option 1: Prompt Registry** (from SAP's Quickstart)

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

**Option 2: Orchestration Registry** (from SAP's Comprehensive Guide)

In this tutorial, we will use the **Orchestration Registry (Inline Prompt)** approach.

**Create Orchestration Registry Configuration**

The following code defines a function `create_orchestration_registry_config()` that creates a new **Orchestration Configuration** in **Orchestration Registry**.

```python
def create_orchestration_registry_config():
    headers = _get_headers()
    prompt_template = {
    "template": [
      {
        "role": "user",
        "content": "List the benefits and side effects of the drug in the following consumer health question: {{?question}}."
      }
    ]
    }
    CREATE_ORCHESTRATION_REGISTRY = '/v2/registry/v2/orchestrationConfigs'
    request_url = f"{AICORE_BASE_URL}{CREATE_ORCHESTRATION_REGISTRY}"
    model_name,model_version=selected_models_str.split(":")
    request_body = {
      "name": "genai-eval-test",
      "version": "1.0.0",
      "scenario": "genai-evaluations",
      "spec": {
        "modules": {
          "prompt_templating": {
            "model": {
              "name": model_name,
              "version": model_version
            },
            "prompt": prompt_template
          }
        }
      }
    }
    try:
        response = requests.post(
            request_url, headers=headers, data=json.dumps(request_body), timeout=120
        )
        if(response.status_code != 200):
            print(response.json())
            raise
        result = response.json()
        print(result)
        return result['id']
    except:
        logging.error("Error occurred while attempting to create a orchestration registry id")
        raise
orchestration_registry_id = create_orchestration_registry_config()
```

![img](images/ai-core-genaihub-evaluation-comprehensive/img/image_py_or1.png)

**Note** : If you wish to use an existing orchestration config, skip executing this cell and add the orchestration config id in `orchestration_registry_id` string in the next cell.

### 20.3.6 Providing Models and Metrics for Evaluation

Pick one option (20.1.2).

**Option 1: Prompt Registry** (from SAP's Quickstart)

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

**Option 2: Orchestration Registry** (from SAP's Comprehensive Guide)

Metrics determine how your model outputs are evaluated during an evaluation run. They define the scoring logic that SAP AI Core uses to compare models, measure quality, and validate improvements over time.

Metrics must be supplied before creating an Evaluation Configuration.

**Select your Models**
 
Add the models you wish to use in the string `selected_models_str`

```Python
# Manual selection of models
selected_models_str="gemini-2.5-pro:001"
print("Selected models string:", selected_models_str)
```

**Metrics Handling in Python Notebook**

When running the evaluation through the Python notebook, metric setup is partially automated.
Before the evaluation configuration is created, the script performs the following:

    - Users can manually specify metric IDs

    - Or can pass custom metrics JSON directly

    - It checks if each metric already exists in AI Core

    - If not found → creates it automatically

    - Prints final list of metric IDs used for evaluation

This ensures all metrics exist before the evaluation configuration is created.

```Python
user_metric_ids = "d18******************d1f,dbf56**********210c7e771"

custom_metric_list = [
    {
    "name": "test-metric",
    "scenario": "genai-evaluations-test",
    "version": "0.0.1",
    "evaluationMethod": "llm-as-a-judge",
    "managedBy": "imperative",
    "systemPredefined": False,
    "metricType": "evaluation",
    "spec": {
      "outputType": "numerical",
      "promptType": "structured",
      "configuration": {
        "modelConfiguration": {
          "name": "gpt-4.1-mini",
          "version": "2025-08-07",
          "parameters": [
            {
              "key": "max_tokens",
              "value": "10000"
            }
          ]
        },
        "promptConfiguration": {
          "definition": "You are an expert evaluator. Your task is to evaluate the quality of the responses generated by AI models. We will provide you with a reference and an AI-generated response. You should first read the user input carefully for analyzing the task, and then evaluate the quality of the responses based on the criteria provided in the Evaluation section below. You will assign the response a rating following the Rating Rubric and Evaluation Steps. Give step-by-step explanations for your rating, and only choose ratings from the Rating Rubric.\n\n## Metric Definition\nYou are an INFORMATION OVERLAP classifier providing the overlap of information between a response and reference.\n\n## Criteria\nGroundedness: The of information between a response generated by AI models and provided reference.\n\n## Rating Rubric\n5: (Fully grounded). The response and the reference are fully overlapped.\n4: (Mostly grounded). The response and the reference are mostly overlapped.\n3: (Somewhat grounded). The response and the reference are somewhat overlapped.\n2: (Poorly grounded). The response and the reference are slightly overlapped.\n1: (Not grounded). There is no overlap between the response and the reference.\n\n## Evaluation Steps\nSTEP 1: Assess the response in aspects of Groundedness. Identify any information in the response and provide assessment according to the Criteria.\nSTEP 2: Score based on the rating rubric. Give a brief rationale to explain your evaluation considering Groundedness.\n\nReference: {{?reference}}\nResponse: {{?aicore_llm_completion}}\n\nBegin your evaluation by providing a short explanation. Be as unbiased as possible. After providing your explanation, please rate the response according to the rubric and outputs STRICTLY following this JSON format:\n\n{ \"explanation\": string, \"rating\": integer }\n\nOutput:\n",
          "evaluationTask": "You are an expert evaluator. Your task is to evaluate the quality of the responses generated by AI models. We will provide you with a reference and an AI-generated response. You should first read the user input carefully for analyzing the task, and then evaluate the quality of the responses based on the criteria provided in the Evaluation section below. You will assign the response a rating following the Rating Rubric and Evaluation Steps. Give step-by-step explanations for your rating, and only choose ratings from the Rating Rubric.\n\n## Metric Definition\nYou are an INFORMATION OVERLAP classifier providing the overlap of information between a response and reference.\n\n## Criteria\nGroundedness: The of information between a response generated by AI models and provided reference.\n\n## Rating Rubric\n5: (Fully grounded). The response and the reference are fully overlapped.\n4: (Mostly grounded). The response and the reference are mostly overlapped.\n3: (Somewhat grounded). The response and the reference are somewhat overlapped.\n2: (Poorly grounded). The response and the reference are slightly overlapped.\n1: (Not grounded). There is no overlap between the response and the reference.\n\n## Evaluation Steps\nSTEP 1: Assess the response in aspects of Groundedness. Identify any information in the response and provide assessment according to the Criteria.\nSTEP 2: Score based on the rating rubric. Give a brief rationale to explain your evaluation considering Groundedness.\n\nReference: {{?reference}}\nResponse: {{?aicore_llm_completion}}\n\nBegin your evaluation by providing a short explanation. Be as unbiased as possible. After providing your explanation, please rate the response according to the rubric and outputs STRICTLY following this JSON format:\n\n{ \"explanation\": string, \"rating\": integer }\n\nOutput:\n",
          "criteria": "You should strictly follow the instruction given to you. Please act as an impartial judge and evaluate the quality of the responses based on the prompt and following criteria:",
          "ratingRubric": [
            {
              "rating": 3,
              "rule": "Response is completely factual with no unsupported claims"
            },
            {
              "rating": 2,
              "rule": "Response has minor inaccuracies but no major contradictions"
            },
            {
              "rating": 1,
              "rule": "Response contains significant factual errors or hallucinations"
            }
          ]
        }
      }
    }
  }
]
```

```python
import os
import json
import requests

# --- Fetch all metrics from SAP AI Core ---
def fetch_all_metrics():
    request_url = f"{AICORE_BASE_URL}/v2/lm/evaluationMetrics"
    resp = requests.get(request_url, headers=_get_headers())
    resp.raise_for_status()
    return resp.json().get("resources", [])

# --- Create or fetch a metric ---
def create_or_get_metric(custom_metric, user_metric_id=None):
    all_metrics = fetch_all_metrics()

    # 1️⃣ User-supplied ID lookup
    if user_metric_id:
        for m in all_metrics:
            if m.get("id") == user_metric_id:
                print(f"✅ Metric already exists by ID: {user_metric_id}")
                return user_metric_id
        print(f"⚠️ User metric ID {user_metric_id} not found, will only include if valid later")

    # 2️⃣ Check by scenario, name, version
    scenario = custom_metric.get("scenario")
    name = custom_metric.get("name")
    version = custom_metric.get("version")
    if not all([scenario, name, version]):
        raise ValueError("Metric must include 'scenario', 'name', and 'version'")

    for m in all_metrics:
        if (m.get("scenario") == scenario and
            m.get("name") == name and
            m.get("version") == version):
            metric_id = m.get("id")
            print(f"✅ Metric already exists: {scenario}/{name} v{version}, ID = {metric_id}")
            return metric_id

    # 3️⃣ Create metric if not found
    request_url = f"{AICORE_BASE_URL}/v2/lm/evaluationMetrics"
    required_fields = ["scenario", "name", "version", "evaluationMethod", "metricType"]
    for f in required_fields:
        if f not in custom_metric:
            raise ValueError(f"❌ Missing required field: {f}")

    resp = requests.post(request_url, headers=_get_headers(), json=custom_metric)
    resp.raise_for_status()
    metric_id = resp.json().get("id")
    print(f"✅ Metric created successfully: {name} v{version}, ID = {metric_id}")
    return metric_id

# --- Main pipeline ---

# 1️⃣ Create/fetch metrics from SAP AI Core
metric_ids = []
for metric in custom_metric_list:
    try:
        print(f"metric:{metric}")
        metric_id = create_or_get_metric(metric)
        metric_ids.append(metric_id)
    except ValueError as e:
        print(f"Skipping metric due to error: {e}")

# 2️⃣ Validate user_metric_ids separately if provided
if user_metric_ids and user_metric_ids.strip():
    all_metrics = fetch_all_metrics()
    # Split comma-separated IDs and strip whitespace
    for uid in [uid.strip() for uid in user_metric_ids.split(",")]:
        if any(m.get("id") == uid for m in all_metrics):
            metric_ids.append(uid)
        else:
            print(f"⚠️ User metric ID {uid} does not exist in AI Core, skipping.")
# 3️⃣ Convert to comma-separated string
custom_metric_ids_str = ",".join(metric_ids)
print("✅ All processed metric IDs:", custom_metric_ids_str)
```
![img](images/ai-core-genaihub-evaluation-comprehensive/img/image_py03.png)

This ensures all required metrics are available before launching the evaluation.

**Note**

To evaluate and compare multiple models in a single execution, you must create a distinct orchestration registry ID for each model you wish to test. Assign a different foundation model to each registry ID, and then pass this list of registry IDs into your evaluation configuration. This ensures the system generates separate, comparable runs for each model simultaneously.

### 20.3.7 Define and Create Evaluation Configurations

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

**Option 2:** SAP's code for the Orchestration Registry is the same, except for these parts:

| Part | Option 1: Prompt Registry | Option 2: Orchestration Registry |
|---|---|---|
| Metrics | `metrics_list = selected_metrics_str` | `metrics_list = ",".join([selected_metrics_str,custom_metric_ids_str])`, adding the custom metrics from 20.3.6 |
| Test-dataset parameters | `promptTemplate` set to `prompt_template_id`, and `models` set to `models_list` | `orchestrationRegistryIds` set to `orchestration_registry_id`, and no `models`: each orchestration configuration names its model (20.2.6, option 2) |

> [!WARNING]
> **⚠️ SAP's option 2 code hard-codes the dataset artifact**
>
> It sets `"artifactId": "e30ef8d7-c3e1-4b9c-a834-a00ac0a9a053"`, an ID from SAP's own run. Use `artifact_id` from 20.3.4, as option 1 does.

### 20.3.8 Create and Run Evaluation Execution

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

### 20.3.9 View and Analyze Evaluation Results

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

### 20.3.10 Delete Evaluation Artifacts and Configurations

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

## 20.4 SAP AI Launchpad: grounding evaluation

### 20.4.1 Environment Variables Setup

- Navigate to your SAP AI Core Launchpad.

- In the Workspaces section, click on "Add" to create a new workspace.
    - A workspace in SAP AI Core is a logical container that holds your resources (like models and pipelines) and provides the isolation needed for your projects.

- When prompted, enter your AI Core credentials (such as Client ID, Client Secret, and Base URL).
    - Note: If you're unsure about where to find these credentials, refer to this [guide](https://developers.sap.com/tutorials/ai-core-generative-ai.html#1c4f36d7-f345-4822-be00-c15f133ff7d8). 

- Once the workspace is successfully created, select your desired Resource Group to begin the evaluation process.

Refer to the screenshot below for guidance:
![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_34.png)

**Important Note:**  Please note that for using the document grounding service, your request must contain the **document grounding label** set to **true**. Therefore, existing resource groups without the label won’t work.

### 20.4.2 Preparing Dataset Files and Reference Files

> **Note:** This step involves local setup using Python and does not require any action on the SAP AI Launchpad.

### 20.4.3 Registering an Object Store Secret in AI Core

You can upload the orchestration run files, grounding test datasets, and any optional metric definitions to SAP AI Core using the Tracking API. To upload these files, you must first register an object store secret containing your object store credentials

- Open the **SAP AI Core Launchpad** and navigate to the **Administration** tab.
- Select the **Object Store** section from the left-hand menu.
- Click on **“Add”** to register a new object store secret.
- Fill in the required bucket details as shown in the screenshot below.

![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_33.png)

In the **Secret** field, use the following structure to provide your AWS credentials:

```json
{
    "AWS_ACCESS_KEY_ID": "Enter Your value",
    "AWS_SECRET_ACCESS_KEY": "Enter Your value"
}
```

> ⚠️ **Important Note (Must Read)**
>
> - You must **create an object store secret named `default`** to store **output artifacts** from orchestration runs. This is **mandatory**.
> - For **input artifacts**, you may create additional object store secrets with different names if needed.
> - If a secret named `default` is not configured, orchestration runs will **fail** due to missing output target setup.

### 20.4.4 Create a Generic Secret

In the next step, we create a secret that enables grounding by adding on the "labels" config. This generic secret needs to be created to provide details of the hyperscaler and bucket details so that grounding service will know how to retrieve data from it.

**Generic secret for AWS S3**

1. **Open the Workspaces app** and choose the **AI API connection**.

2. If needed, toggle between **tenant-level** and **resource-group-level** secret creation.

3. Navigate to the **SAP AI Core Administration** app and go to **Generic Secrets**.

4. Choose **Add** to create a new secret.

5. Fill out the form as follows:
   - **Resource Group**: `<your-resource-group>`
   - **Name**: `aws-credentials-1`
   - **Secret (JSON format)**:
  
```json
  {
    "access_key_id": "<YOUR_AWS_ACCESS_KEY_ID>",
    "secret_access_key": "<YOUR_AWS_SECRET_ACCESS_KEY>",
    "bucket": "<YOUR_BUCKET_NAME>",
    "host": "<YOUR_S3_HOST_URL>",
    "region": "<YOUR_AWS_REGION>",
    "url": "<FULL_S3_ENDPOINT_URL>",
    "username": "<OPTIONAL_USER_IDENTIFIER>",
    "authentication": "NoAuthentication",
    "description": "AWS S3 credentials for document grounding",
    "type": "HTTP",
    "proxyType": "Internet"
  }

```

**Labels**

Add the following key-value pairs as labels:

| Key                                             | Value |
|--------------------------------------------------|-------|
| ext.ai.sap.com/document-grounding              | true  |
| ext.ai.sap.com/documentRepositoryType          | S3    |

![img](images/ai-core-genaihub-evaluation-with-grounding/img/image078.png)

Click Add to save the secret.

### 20.4.5 Create a Grounding Pipeline

Before running grounding evaluations, you must create a grounding pipeline in SAP AI Core. This pipeline is responsible for reading documents from your object store, processing them, and preparing them for retrieval.

1. Navigate to Generative AI Hub from the side menu.

2. Click on Grounding Management.

3. Click Create to open the Create Data Repository wizard.

4. In the **Create Data Repository** form:
   - **Embedding Model**: Leave as default (`Text Embedding 3 Large`).
   - **Document Store Type**: Select `S3`.
   - **Document Grounding Generic Secret**: Select the AWS secret you created in **Step 5** (e.g., `aws-credentials-1`).

5. Once selected, you're ready to proceed. The required S3 bucket, region, and credentials are handled through the secret.

6. Click **Create** to finish.

![img](images/ai-core-genaihub-evaluation-with-grounding/img/image080.png)

---

> ✅ After completing this step, your knowledge base (data repository) will be linked to your document source. The documents will be embedded and made available for grounding in the chat experience.

### 20.4.6 Upload Evaluation Files to Object Store and Register Artifact in AI Core

After creating the secret, upload your evaluation files to the S3 bucket and register them as an artifact in AI Core.

#### Register Uploaded Files as Artifact in AI Core

To register your evaluation dataset with SAP AI Core, you need to upload it as an artifact. Follow the instructions below using the **SAP AI Launchpad UI**.

---

- Open the **SAP AI Core Launchpad**.
- Navigate to the **Generative AI/Optimization/Artifacts** section to create dataset artifact.

![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_19.png)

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

  ![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_21.png)

- Review all entered details carefully.
- Click **“Add”** to complete the artifact registration.

### 20.4.7 Create an Evaluation Configuration

**Create Orchestration Registry Configuration**

The Orchestration Registry allows you to define how different modules—such as prompting, grounding, LLM execution, and safety filters—work together as a single workflow. By creating an orchestration configuration, you specify the exact steps the system will execute for each evaluation input.

- Go to Generative AI Hub → Orchestration → Orchestration Configurations

- click create

- In Grounding section pass input variables, output variable, and in Data repositories add the selected pipeline created in previous step

![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_ail_or1.png)

![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_ail_or2.png)

- In templating  add the user prompt

```json
You are a helpful assistant specialized in SAP-related topics. Answer the following SAP question using the provided context. If the answer is not explicitly available in the context, respond with: `The answer is not available in the provided context.`

Request: {{?topic}}.

Context: {{?groundingOutput}}
```
![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_ail_or3.png)

- select the model in model configuration and save

![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_ail_or4.png)

![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_ail_or5.png)

To begin evaluating your model, you need to create an Evaluation Configuration using the **genai-evaluations** scenario in SAP AI Core. This configuration defines what to evaluate, using which dataset, with which metrics, and how.

#### Steps to Create Evaluation Configuration

1. Go to Generative AI Hub → Optimization.

2. Click Create to start a new evaluation configuration.

![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_25.png)

- Select Test Input / Runs -> orchestration configuration

Then:

    - Select your registered dataset artifact

    - Enter the dataset path (example):
    testdata/emanual.csv

    - Set the number of test samples (e.g., 20)

   ![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_26_01.png)

- Click **Next** to go to Metrics selection.

#### Select Evaluation Metrics

Choose the metrics you want to evaluate.

You may choose one or multiple system-defined or custom metrics—examples:

    - Pointwise RAG Groundedness

    - Pointwise RAG Context Relevance

    - Pointwise RAG Context Precision

    - Pointwise RAG Completeness

![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_27.png)

---

> 📘 **Helpful Resources**:
> 
> - [System-Defined Evaluation Metrics – SAP Documentation](https://help.sap.com/docs/sap-ai-core/generative-ai-hub/system-defined-evaluation-metrics)  
> - [Define Your Own Custom Metrics – SAP Guide](https://help.sap.com/docs/sap-ai-core/generative-ai-hub/custom-metrics)  
>   *(If your evaluation requires domain-specific or advanced scoring logic)*

> **Note: You may select additional metrics based on your use case.**

---

#### Additional Configuration

- Set **Number of Repetitions** to `1`.
- Choose an existing deployment for **Orchestration Endpoint**.
- In the **Input Variable Mapping**, enter the following mapping:

   ```json
   {
   "prompt/question": "data/topic"
   }
   ```
    ![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_29.png)
---
[Learn more about variable mapping](https://help.sap.com/docs/sap-ai-core/generative-ai-hub/variable-mapping)

#### Final Review & Start

- Review all the details on the summary page.
- Once confirmed, click **Create** to start the evaluation job.
![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_40.png)

> ✅ You have now successfully configured and triggered a Generative AI Evaluation.

### 20.4.8 Evaluation Execution Creation

- Once the evaluation configuration is created, the system automatically triggers an evaluation execution.

- Follow these steps to monitor its progress and verify completion:

    - Navigate to **ML Operations** in the SAP AI Core Launchpad.

    - In the sidebar, click **Executions**.
    
    ![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_41.png)

    - Locate the most recent execution triggered by your evaluation configuration. You can use the timestamp or configuration name to identify it.

    - Click on the execution entry to open its details. The Current Status will update as the process runs.

    ![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_31.png)

- Once the Target Status reaches **COMPLETED** , your evaluation has successfully finished.

![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_32.png)

> [For More information](https://help.sap.com/docs/sap-ai-core/generative-ai-hub/create-evaluation)
> You’ve now completed an evaluation run and are ready to view and interpret the results.

### 20.4.9 Evaluation Results Analysis

#### Retrieve Aggregate Metrics Using Run Name

Once the evaluation workflow execution is completed, this step retrieves the aggregated evaluation metrics from the SAP AI Core service by specifying the run name.

![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_35.png)

## 20.5 Python: grounding evaluation

### 20.5.1 Environment Variables Setup

- Open **Visual Studio Code or Jupyter Notebook**. Create a new file with the .ipynb extension (e.g., custom_evaluation.ipynb).
- Create a **.env** file in the root directory of your project.
- Add your **AI Core** and **AWS credentials** as shown below.

```env
AICORE_CLIENT_ID=""
AICORE_CLIENT_SECRET=""
AICORE_AUTH_URL=""
AICORE_BASE_URL=""
AICORE_RESOURCE_GROUP="default"

AWS_ACCESS_KEY=""
AWS_SECRET_ACCESS_KEY=""
AWS_BUCKET_ID=""
AWS_REGION=""
```

**Note:** Replace the empty strings "" with your actual credentials.

Refer to the below screenshot for clarity:
![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_1.png)

#### Install Dependencies

Install the required packages using the [requirements.txt](https://github.com/sap-tutorials/Tutorials/blob/master/tutorials/ai-core-genaihub-evaluation-with-grounding/img/requirements.txt) file you downloaded in the Prerequisites section.
```bash
pip install -r requirements.txt
```
#### Connect to AI Core Instance

Once the environment variables are set and dependencies are installed, run the following code to connect to your instance:

```PYTHON
# Loading the credentials from the .env file
from gen_ai_hub.proxy.gen_ai_hub_proxy import GenAIHubProxyClient
from dotenv import load_dotenv
import os

# Load environment variables
load_dotenv(override=True)

# AI Core Credentials
AICORE_BASE_URL = os.getenv("AICORE_BASE_URL")
AICORE_RESOURCE_GROUP = os.getenv("AICORE_RESOURCE_GROUP")
AICORE_AUTH_URL = os.getenv("AICORE_AUTH_URL")
AICORE_CLIENT_ID = os.getenv("AICORE_CLIENT_ID")
AICORE_CLIENT_SECRET = os.getenv("AICORE_CLIENT_SECRET")

# AWS Credentials
AWS_ACCESS_KEY = os.getenv("AWS_ACCESS_KEY")
AWS_BUCKET_ID = os.getenv("AWS_BUCKET_ID")
AWS_REGION = os.getenv("AWS_REGION")
AWS_SECRET_ACCESS_KEY = os.getenv("AWS_SECRET_ACCESS_KEY")

# Initialize GenAIHub Proxy Client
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

**Important Note:**  Please note that for using the document grounding service, your request must contain the **document grounding label** set to **true**. Therefore, existing resource groups without the label won’t work.

### 20.5.2 Preparing Dataset Files and Reference Files

In this step, we prepare the dataset and optional reference documents required for grounding evaluation.

The evaluation notebook dynamically detects the dataset file from a predefined folder structure.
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
DATASET_FOLDER = "./DATASET_RAG/testdata"

DATASET_NAME = get_dataset_file_name(DATASET_FOLDER)

if DATASET_NAME:
    print(f"Dataset name: {DATASET_NAME}")
else:
    print("Missing run or dataset file.")
    raise SystemExit("Exiting due to missing run/dataset file.")
```

![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_py_dtst.png)

### 20.5.3 Registering an Object Store Secret in AI Core

You can upload the orchestration run files, grounding test datasets, and any optional metric definitions to SAP AI Core using the Tracking API. To upload these files, you must first register an object store secret containing your object store credentials

To make your evaluation files available for AI Core orchestration, you need to:

- Upload them to an object store (e.g., AWS S3).
- Register the object store secret in AI Core.

**Step 4.1: Setup Authentication and Headers**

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

**Step 4.2: Register Object Store Secret in AI Core**

Register your S3 bucket and credentials as a secret.

```PYTHON
# Register S3 secret with AI Core which will be used an input source 
import requests

def register_oss_secret():
    headers = _get_headers()
    
    POST_SECRETS_ENDPOINT = '/v2/admin/objectStoreSecrets'
    request_url = f"{AICORE_BASE_URL}{POST_SECRETS_ENDPOINT}"
    
    request_body = {
        "name": "genai-data",
        "data": {
            "AWS_ACCESS_KEY_ID": AWS_ACCESS_KEY,
            "AWS_SECRET_ACCESS_KEY": AWS_SECRET_ACCESS_KEY
        },
        "type": "S3",
        "bucket": AWS_BUCKET_ID,
        "endpoint": "s3-eu-central-1.amazonaws.com",
        "region": AWS_REGION,
        "pathPrefix": ""    
    }
    try:
        response = requests.post(
            request_url, headers=headers, data=json.dumps(request_body), timeout=120
        )
        result = response.json()
        print(result)
        return result
    except:
        logging.error("Error occurred while attempting to create object store secret")
        raise

register_oss_secret()
```

> ⚠️ **Important Note (Must Read)**
>
> - You must **create an object store secret named `default`** to store **output artifacts** from orchestration runs. This is **mandatory**.
> - For **input artifacts**, you may create additional object store secrets with different names if needed.
> - If a secret named `default` is not configured, orchestration runs will **fail** due to missing output target setup.

### 20.5.4 Create a Generic Secret

In the next step, we create a secret that enables grounding by adding on the "labels" config. This generic secret needs to be created to provide details of the hyperscaler and bucket details so that grounding service will know how to retrieve data from it.

Generic secrets securely store aws credentials required for document access

```python
import time
import base64
def encode_base64(value):
    return base64.b64encode(value.encode('utf-8')).decode('utf-8')
  
def create_generic_secret():
    payload ={
    "name": "groundingsecret",
    "data": {
      "url": encode_base64("https://s3-eu-central-1.amazonaws.com"),                                  
      "authentication": encode_base64("NoAuthentication"),
      "description": encode_base64("grounding secret"),
      "access_key_id": encode_base64(AWS_ACCESS_KEY),
      "bucket": encode_base64(AWS_BUCKET_ID),
      "host": encode_base64(AWS_HOST),
      "region": encode_base64("eu-central-1"),
      "secret_access_key": encode_base64(AWS_SECRET_ACCESS_KEY),
      "username": encode_base64(AWS_USERNAME),
    },
    "labels": [
      {
        "key": "ext.ai.sap.com/document-grounding",
        "value": "true"
      },
      {
        "key": "ext.ai.sap.com/documentRepositoryType",
        "value": "S3"
      }
    ]
}
    time.sleep(60)
    try:
      headers = _get_headers()
      api_url = f"{AICORE_BASE_URL}/v2/admin/secrets"
      response = requests.post(api_url, headers=headers, json=payload)
      if(response.status_code == 200):
          print("Generic secret created successfully")
      else:
          print(f"Failed to create generic secret: {response}")
    except Exception as e:
          print(f"Error creating secret: {e}")
create_generic_secret()
```
![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_py_sec.png)

### 20.5.5 Create a Grounding Pipeline

Before running grounding evaluations, you must create a grounding pipeline in SAP AI Core. This pipeline is responsible for reading documents from your object store, processing them, and preparing them for retrieval.

The following code creates an S3-based grounding pipeline using the generic secret you created earlier:

```python
def create_s3_grounding_pipeline():
    headers = _get_headers()
    api_url = f"{AICORE_BASE_URL}/v2/lm/document-grounding/pipelines"
    payload = {
        "type": "S3",
        "configuration": {
            "destination": "groundingsecret"
        }
    }
    time.sleep(5)  

    try:
        response = requests.post(api_url, headers=headers, json=payload)
        if response.status_code == 201:
            print("S3 document grounding pipeline created successfully")
        else:
            print(f"Failed to create pipeline. Status: {response.status_code}, Response: {response.text}")
    except Exception as e:
        print(f"Error creating S3 document grounding pipeline: {e}")
create_s3_grounding_pipeline()
```

This registers the grounding pipeline in SAP AI Core. After creation, you will upload documents and trigger pipeline runs to populate the data repository.

![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_py_pip.png)

### 20.5.6 Upload Evaluation Files to Object Store and Register Artifact in AI Core

After creating the secret, upload your evaluation files to the S3 bucket and register them as an artifact in AI Core.

**Step 5.1: Upload Files to S3 Bucket**

```PYTHON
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
folder_to_upload_testdata = "./DATASET_RAG"
user_directory_prefix = "" # replace with your i-number as string here
prefix_guid = user_directory_prefix if user_directory_prefix is not None else str(uuid.uuid4().hex)
s3_testdata_prefix = f"genaiEvaluation/{prefix_guid}/testdata" # Leave empty for root of the bucket

upload_folder_to_s3(folder_to_upload_testdata, AWS_BUCKET_ID, s3_testdata_prefix)
input_artifact_path = f"ai://genai-simplified-notebook/genaiEvaluation/{prefix_guid}"
```
![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_5.png)

**Step 5.2: Register Uploaded Files as Artifact in AI Core**

```PYTHON
import requests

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
        "name": "genai-eval-test-data",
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
        logging.error("Error occurred while attempting to create an execution")
        raise
        

artifact_id = register_artifact()
```
![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_6.png)

### 20.5.7 Create an Evaluation Configuration

To begin evaluating your model programmatically, you need to create an Evaluation Configuration using the **genai-evaluations** scenario in **SAP AI Core**. This configuration defines what to evaluate, which orchestration deployment to use, which dataset and metrics to apply, and how the evaluation will be executed — all through Python.

#### Create Orchestration Deployment

Before proceeding with the evaluation configuration, you must first deploy your orchestration workflow.

An **orchestration deployment URL** is required to run the evaluation. Once the deployment is created, you should wait until its status is **running** and the deployment provides a **URL**.

**NOTE:This URL will be used in the configuration definition in the next step.**

```PYTHON
import requests
import json
import time

def create_orchestration_configuration():
    headers = _get_headers()
    request_body = {
    "name": "orchestrationDeployment",
    "executableId": "orchestration",
    "scenarioId": "orchestration",
    "parameterBindings": [
        {
            "key": "modelFilterList",
            "value": "null"
        },
        {
            "key": "modelFilterListType",
            "value": "allow"
        }
    ],
    "inputArtifactBindings": []
    }
    
    GET_CONFIGURATIONS_ENDPOINT = '/v2/lm/configurations'
    request_url = f"{AICORE_BASE_URL}{GET_CONFIGURATIONS_ENDPOINT}"
    try:
        response = requests.post(
            request_url, headers=headers, data=json.dumps(request_body), timeout=120
        )
        print(response)
        if(response.status_code != 201):
            raise
        result = response.json()
        print(result)
        return result['id']
    except:
        logging.error("Error occurred while attempting to create a Configuration")
        raise
    
def execute_orchestration_deployment(configuration_id):
    headers = _get_headers()
    GET_DEPLOYMENTS_ENDPOINT = '/v2/lm/deployments'
    request_url = f"{AICORE_BASE_URL}{GET_DEPLOYMENTS_ENDPOINT}"
    
    request_body = {
        "configurationId": configuration_id
    }
    
    try:
        response = requests.post(
            request_url, headers=headers, data=json.dumps(request_body), timeout=120
        )
        print(response)
        if(response.status_code != 202):
            print("Deployment execution failed")
        result = response.json()
        print(result)
        return result['id']
    
    except:
        logging.error("Error occurred while attempting to create an execution")
        raise

def get_deployment_status(orchestration_deployment_id):
    headers = _get_headers()
    api_url = f"{AICORE_BASE_URL}/v2/lm/deployments/{orchestration_deployment_id}?$select=status"
    timeout = 400  
    initial_interval = 30  
    pending_interval = 10
    start = time.time()

    status = None
    current_interval = initial_interval

    while time.time() - start < timeout:
        response = requests.get(api_url, headers=headers)
        if response.status_code == 200:
            status = response.json().get('status')
            print(f"Deployment {orchestration_deployment_id} status: {status}")
            # Adjust polling interval based on status
            if status == 'RUNNING':
                return True
            elif status == 'UNKNOWN':
                current_interval = initial_interval
            elif status == 'PENDING':
                current_interval = pending_interval

        else:
            print(f"Failed to fetch deployment status. HTTP {response.status_code}")
            return False

        # Waiting according to status for API call
        time.sleep(current_interval)

def get_deployment_url(orchestration_deployment_id):
    headers = _get_headers()
    response = requests.get(f"{AICORE_BASE_URL}/v2/lm/deployments/{orchestration_deployment_id}", headers=headers)
    if response.status_code != 200:
        raise Exception(f"Failed to get deployment URL: {response.status_code} - {response.text}")
    return response.json().get('deploymentUrl')

# You can skip this step if you already have a orchestration deployment running
deployment_url = DEPLOYMENT_URL
if not deployment_url:
    configuration_id = create_orchestration_configuration()
    orchestration_deployment_id = execute_orchestration_deployment(configuration_id)
    is_running = get_deployment_status(orchestration_deployment_id) 
    if is_running:
        deployment_url = get_deployment_url(orchestration_deployment_id)
        print(f"Deployment URL: {deployment_url}")
    else:
        print("Deployment is not running or failed.")
```

![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_36.png)

#### Select your Models

Add the LLMs you wish to use in the string selected_models_str

```PYTHON
# Manual selection of models
selected_models_str="gpt-4o:2024-05-13"
print("Selected models string:", selected_models_str)
```

#### Select system defined metrics

Add the system defined metrics you wish to use in the string selected_metrics_str.

Note: If your dataset does not have a reference column, DO NOT Select metrics where reference is required.

```PYTHON
# Manual Selection of Metrics
selected_metrics_str = "Pointwise RAG Context Precision,Pointwise RAG Completeness"
print(selected_metrics_str)
```

#### Create Orchestration Registry Configuration

The following code defines a function create_orchestration_registry_config() that creates a new Orchestration Configuration in Orchestration Registry.

Note : If you wish to use an existing orchestration config, skip executing this cell and add the orchestration config id in orchestration_registry_id string in the next cell.

```PYTHON
def create_orchestration_registry_config():
    headers = _get_headers()
    
    CREATE_ORCHESTRATION_REGISTRY = '/v2/registry/v2/orchestrationConfigs'
    request_url = f"{AICORE_BASE_URL}{CREATE_ORCHESTRATION_REGISTRY}"
    model_name,model_version=selected_models_str.split(":")
    request_body = {
      "name": "genai-eval-test-1",
      "version": "0.0.1",
      "scenario": "genai-evaluations",
      "spec": {
        "modules": {
            "prompt_templating": {
                "prompt": {
                    "template": [
                        {
                        "role": "user",
                        "content": "You are a helpful assistant specialized in e-manual topics. Answer the following e-manual questions using the provided context. If the answer is not explicitly available in the context, respond with: `The answer is not available in the provided context.` \\n\\nRequest: {{?topic}}. \\n\\nContext: {{?groundingOutput}}"
                        }
                    ],
                    "defaults": {}
                },
                "model": {"name": f"{model_name}", "version": f"{model_version}",
            },
            },
            "grounding": {
                "type": "document_grounding_service",
                "config": {
                    "filters": [
                    {
                        "id": "helpRepo",
                        "data_repositories": [
                        "*"
                        ],
                        "search_config": {
                        "max_chunk_count": 10
                        },
                        "data_repository_type": "help.sap.com"
                    }
                    ],
                    "placeholders": {
                    "input": [
                        "topic"
                    ],
                    "output": "groundingOutput"
                    }
                }
            }
        }
      }
    }
    try:
        response = requests.post(
            request_url, headers=headers, data=json.dumps(request_body), timeout=120
        )
        if(response.status_code != 200):
            print(response.json())
            raise
        result = response.json()
        print(result)
        return result['id']
    except:
        logging.error("Error occurred while attempting to create a orchestration registry id")
        raise
orchestration_registry_id = create_orchestration_registry_config()
```

#### Define Evaluation Flow Parameters

Below is an example of defining the required input parameters for the prompt evaluation flow.

```PYTHON
# Defining required input parameters for the prompt Evaluation Flow
import json
test_data_path = f"testdata/testdata/{DATASET_NAME}" # specify the test data path here. For the full folder just specifying testdata will work
test_datasets = json.dumps({'path': test_data_path, 'type': 'csv'})
print(test_datasets)
metrics_list = ",".join([selected_metrics_str])
models_list = selected_models_str
print(f"Selected metrics: {metrics_list}")
print(f"Selected models: {models_list}")
#variable_mapping = json.dumps({'prompt/question': 'data/topic'}) # to map the question prompt variable to the entry in dataset.
# orchestration_deployment_url = deployment_url # needs to specify this to use a specific deployment id
orchestration_deployment_url = deployment_url
repetitions = "1"
```

**NOTE: For custom metrics, ensure they follow the structured format: scenario/metric_name/version — for example, genai-evaluations/groundedness_formatted/0.0.1 or genai-evaluations/correctness_structured/0.0.1.**

> 📘 **Helpful Resources**:
> 
> - [System-Defined Evaluation Metrics – SAP Documentation](https://help.sap.com/docs/sap-ai-core/generative-ai-hub/system-defined-evaluation-metrics)  
>
> - **If your evaluation requires domain-specific or advanced scoring logic -** [ Define Your Own Custom Metrics – SAP Guide](https://help.sap.com/docs/sap-ai-core/generative-ai-hub/custom-metrics)
>
> - [Learn more about variable mapping](https://help.sap.com/docs/sap-ai-core/generative-ai-hub/variable-mapping)
>
Now, we will create an AI Core Configuration using the defined parameters.

```PYTHON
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
            "key": "orchestrationRegistryIds",
            "value": orchestration_registry_id
        },
        {
            "key": "testRowCount",
            "value": "2"
        }
    ]
}

def create_aicore_configuration():
    headers = _get_headers()
    GET_CONFIGURATIONS_ENDPOINT = '/v2/lm/configurations'
    request_url = f"{AICORE_BASE_URL}{GET_CONFIGURATIONS_ENDPOINT}"
    try:
        response = requests.post(
            request_url, headers=headers, data=json.dumps(request_body), timeout=120
        )
        print(response)
        if(response.status_code != 201):
            raise
        result = response.json()
        print(result)
        return result['id']
    except:
        logging.error("Error occurred while attempting to create a Configuration")
        raise
        
configuration_id = create_aicore_configuration()
```
![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_8.png)

### 20.5.8 Evaluation Execution Creation

After creating the configuration, the next step is to trigger the evaluation workload by creating an AI Core execution.

**Create an Execution with the Created Configuration**

- The code below will initiate the evaluation process based on your configuration.

```PYTHON
# create an execution with the created configuration.

import requests
def create_execution():
    headers = _get_headers()
    GET_EXECUTIONS_ENDPOINT = '/v2/lm/executions'
    request_url = f"{AICORE_BASE_URL}{GET_EXECUTIONS_ENDPOINT}"
    request_body = {"configurationId" : configuration_id} # replace with your created configuration id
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
![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_11.png)

**Get Execution Status**

Check the status of the triggered execution. You’ll need to wait for the status to be **COMPLETED** before moving to the next steps.

```PYTHON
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

- The status field progresses through different states over time:
UNKNOWN → PENDING → RUNNING → COMPLETED.

![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_9.png)

![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_10.png)

![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_12.png)

-  Ensure it reaches COMPLETED before proceeding.

> [For More information](https://help.sap.com/docs/sap-ai-core/generative-ai-hub/create-evaluation)

**NOTE:** After triggering the execution, wait a few minutes, then re-run the **get_execution_status()** function. Once the status is **COMPLETED**, proceed to the next steps.

### 20.5.9 Evaluation Results Analysis

#### Retrieve Aggregate Metrics Using Execution ID

Once the evaluation workflow execution is completed, we can retrieve the aggregated evaluation metrics using the execution ID. These metrics provide a quick summary of the model's performance across all completions.

Below is the Python code that calls the AI Core Tracking API to fetch these aggregated metrics.

```PYTHON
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

**Example Output**
![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_13.png)
The **Response [200]** indicates that the request was successful, and the aggregated metrics have been retrieved.

#### Download the Result Artifacts from Object Store for Further Analysis

- To drill down further into the **instance-level metrics, logs, or additional result files**, you can download the **SQLite DB** and other artifacts from object storage.

```PYTHON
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

# Example usage
EXECUTION_ID = execution_id
sqlite_db_prefix = f'{EXECUTION_ID}/evaluation_result/'  
destination_folder = 'results-new'

download_all_objects(sqlite_db_prefix, destination_folder)
```

**Sample Output**
![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_15.png)

#### Viewing Results from SQLite Database in a Tabular Format

In this step, we will visualize the evaluation results stored in the SQLite database (results.db) in a clean and readable tabular format directly within the notebook. This allows for quick inspection and validation of the data across different tables such as run, configuration, submission, etc.

**Objective**

- Connect to the SQLite database.

- Query specific tables.

- Display their contents in a structured HTML format.

- Enhance readability using custom CSS styling.

```PYTHON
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

**Output Example**

Below is an example of the output rendered in the notebook.
![img](images/ai-core-genaihub-evaluation-with-grounding/img/image_16.png)

#### Delete an Execution by Execution ID (Optional)

Once you have completed the evaluation and gathered the necessary aggregated metrics, you may want to delete the execution associated with a specific run. This helps maintain a clean and organized workspace in your SAP AI Core environment by removing outdated or unnecessary executions.

**NOTE:** Deleting an execution is irreversible. Ensure you have saved all relevant results and metrics before proceeding.

**Delete Execution by ID**

```PYTHON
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
**How It Works**

- **Execution ID:** This is the unique identifier for the execution you wish to delete. Ensure the execution_id variable is properly assigned in your script.

- **DELETE Request:** The function sends an HTTP DELETE request to SAP AI Core’s executions endpoint.

- **Response Handling:**
    - If the status code is 202 Accepted, the deletion request was successfully initiated.

## 20.6 Python: every step in one table

<!-- Added on 9 Dec 2026, at Hitesh's request. The rows are the pieces of the script in 20.7, in the order it runs. SAP's own steps (20.3, 20.5) stay as they are. When a later pass re-reads these tutorials, add new facts as bullets in the matching row. -->

Each row is one piece of the script in 20.7, in the order it runs, with the SAP steps it comes from. Rows 3 and 4 run for the grounding evaluation only.

- **Fix** marks a place where SAP's code does not run as written, or does not match its own text; the script does it the way the row says. The fixes are added by Claude, not from SAP's tutorials.

<table>
<thead><tr><th style="width:110px;min-width:110px">Step</th><th style="width:400px;min-width:400px">Code</th><th style="width:250px;min-width:250px">Explanation</th></tr></thead>
<tbody>
<tr>
<td><b>0. Settings</b></td>
<td><pre><code class="language-python"># Custom evaluation on SAP AI Core in one script: SAP&#x27;s Python steps (20.3 and 20.5) in order.
# Needs: pip install -r requirements.txt (from the Prerequisites), a .env file as in 20.3.1,
# and your test data in ./DATASET (option 1 or 2) or ./DATASET_RAG (grounding).
import base64, glob, json, os, sqlite3, time, uuid
import boto3
import pandas as pd
import requests
from dotenv import load_dotenv
from gen_ai_hub.proxy.gen_ai_hub_proxy import GenAIHubProxyClient

MODE = &quot;option1&quot;   # &quot;option1&quot;: Prompt Registry (20.3) | &quot;option2&quot;: Orchestration Registry (20.3) | &quot;grounding&quot; (20.5)
GROUNDING = MODE == &quot;grounding&quot;
S3_ENDPOINT = &quot;s3-eu-central-1.amazonaws.com&quot;   # SAP&#x27;s value: change it if your bucket is in another region
CLEAN_UP = False                                 # True deletes the execution and configuration at the end</code></pre></td>
<td><ul><li><code>MODE</code> picks the evaluation: option 1 or option 2 of 20.3, or the grounding evaluation of 20.5.</li><li><code>S3_ENDPOINT</code>: SAP hard-codes the eu-central-1 endpoint in several steps; set your bucket's endpoint once here.</li><li>Packages: SAP's requirements.txt (Prerequisites).</li></ul></td>
</tr>
<tr>
<td><b>1. Connect</b><br>20.3.1, 20.5.1</td>
<td><pre><code class="language-python">load_dotenv(override=True)
env = os.environ
BASE_URL, RESOURCE_GROUP = env[&quot;AICORE_BASE_URL&quot;], env[&quot;AICORE_RESOURCE_GROUP&quot;]
BUCKET, REGION = env[&quot;AWS_BUCKET_ID&quot;], env[&quot;AWS_REGION&quot;]
AWS_KEY, AWS_SECRET = env[&quot;AWS_ACCESS_KEY&quot;], env[&quot;AWS_SECRET_ACCESS_KEY&quot;]
client = GenAIHubProxyClient(base_url=BASE_URL, auth_url=env[&quot;AICORE_AUTH_URL&quot;],
                             client_id=env[&quot;AICORE_CLIENT_ID&quot;], client_secret=env[&quot;AICORE_CLIENT_SECRET&quot;],
                             resource_group=RESOURCE_GROUP)
s3 = boto3.client(&quot;s3&quot;, aws_access_key_id=AWS_KEY, aws_secret_access_key=AWS_SECRET, region_name=REGION)

def api(method, path, missing_ok=False, **kwargs):
    &quot;&quot;&quot;One AI Core REST call: a fresh token, the resource group, and an error on any failure.&quot;&quot;&quot;
    headers = {&quot;Authorization&quot;: client.get_ai_core_token(), &quot;AI-Resource-Group&quot;: RESOURCE_GROUP,
               &quot;Content-Type&quot;: &quot;application/json&quot;}
    r = requests.request(method, BASE_URL + path, headers=headers, timeout=120, **kwargs)
    if missing_ok and r.status_code == 404:
        return None
    r.raise_for_status()
    return r.json() if r.content else {}</code></pre></td>
<td><ul><li><code>.env</code> holds the AI Core service key values, the AWS key, bucket and region, and <code>DEPLOYMENT_URL</code> (optional, step 6).</li><li><code>GenAIHubProxyClient</code> fetches the OAuth token; <code>get_ai_core_token()</code> returns it with the <code>Bearer</code> prefix.</li><li><code>api()</code> is the one REST call every step uses. SAP writes a function per call, each with its own headers.</li></ul></td>
</tr>
<tr>
<td><b>2. Object store secrets</b><br>20.3.3, 20.5.3</td>
<td><pre><code class="language-python">INPUT_SECRET = &quot;genai-simplified-notebook&quot; if GROUNDING else &quot;genai-quick-data-notebook&quot;
for name in (&quot;default&quot;, INPUT_SECRET):
    if api(&quot;GET&quot;, f&quot;/v2/admin/objectStoreSecrets/{name}&quot;, missing_ok=True) is None:   # keep one you already have
        api(&quot;POST&quot;, &quot;/v2/admin/objectStoreSecrets&quot;, json={
            &quot;name&quot;: name, &quot;type&quot;: &quot;S3&quot;, &quot;bucket&quot;: BUCKET, &quot;endpoint&quot;: S3_ENDPOINT, &quot;region&quot;: REGION,
            &quot;pathPrefix&quot;: &quot;&quot;, &quot;verifyssl&quot;: &quot;0&quot;, &quot;usehttps&quot;: &quot;1&quot;,
            &quot;data&quot;: {&quot;AWS_ACCESS_KEY_ID&quot;: AWS_KEY, &quot;AWS_SECRET_ACCESS_KEY&quot;: AWS_SECRET}})</code></pre></td>
<td><ul><li><code>default</code>: where AI Core writes the run's output. Evaluation runs fail without it.</li><li><code>INPUT_SECRET</code>: the first part of the dataset artifact's <code>ai://</code> URL (step 5). The two names must match.</li><li>SAP's 20.3 code deletes and re-creates both secrets. This keeps one you already have, because other runs may use it. If your <code>default</code> points at another bucket, read the results (step 13) from that bucket.</li><li><b>Fix:</b> SAP's 20.5 code creates <code>genai-data</code>, but its artifact URL names <code>genai-simplified-notebook</code>, and it never creates <code>default</code>.</li></ul></td>
</tr>
<tr>
<td><b>3. Generic secret (grounding)</b><br>20.5.4</td>
<td><pre><code class="language-python">if GROUNDING:
    b64 = lambda s: base64.b64encode(s.encode()).decode()
    api(&quot;POST&quot;, &quot;/v2/admin/secrets&quot;, json={
        &quot;name&quot;: &quot;groundingsecret&quot;,
        &quot;data&quot;: {&quot;url&quot;: b64(f&quot;https://{S3_ENDPOINT}&quot;), &quot;authentication&quot;: b64(&quot;NoAuthentication&quot;),
                 &quot;description&quot;: b64(&quot;grounding secret&quot;), &quot;access_key_id&quot;: b64(AWS_KEY),
                 &quot;secret_access_key&quot;: b64(AWS_SECRET), &quot;bucket&quot;: b64(BUCKET), &quot;host&quot;: b64(S3_ENDPOINT),
                 &quot;region&quot;: b64(REGION), &quot;username&quot;: b64(env.get(&quot;AWS_USERNAME&quot;, &quot;&quot;))},
        &quot;labels&quot;: [{&quot;key&quot;: &quot;ext.ai.sap.com/document-grounding&quot;, &quot;value&quot;: &quot;true&quot;},
                   {&quot;key&quot;: &quot;ext.ai.sap.com/documentRepositoryType&quot;, &quot;value&quot;: &quot;S3&quot;}]})
    time.sleep(5)   # SAP waits a moment before creating the pipeline</code></pre></td>
<td><ul><li>Grounding only. Tells the document grounding service how to read the bucket.</li><li>Every value is base64-encoded. The two labels mark it as an S3 secret for document grounding.</li><li>The resource group needs the label <code>ext.ai.sap.com/document-grounding</code> = <code>true</code> (20.5.1).</li><li><b>Fix:</b> SAP's code reads <code>AWS_HOST</code> and <code>AWS_USERNAME</code>, which its .env never sets. Here the host is <code>S3_ENDPOINT</code>, and the user name is optional (20.4.4).</li></ul></td>
</tr>
<tr>
<td><b>4. Grounding pipeline (grounding)</b><br>20.5.5</td>
<td><pre><code class="language-python">if GROUNDING:
    api(&quot;POST&quot;, &quot;/v2/lm/document-grounding/pipelines&quot;,
        json={&quot;type&quot;: &quot;S3&quot;, &quot;configuration&quot;: {&quot;destination&quot;: &quot;groundingsecret&quot;}})</code></pre></td>
<td><ul><li>Grounding only. Fetches the bucket's documents, splits them into chunks and stores their embeddings in a data repository.</li><li><code>destination</code> is the generic secret's name.</li><li>SAP's Python evaluation (step 8) searches help.sap.com, not this repository. The Launchpad steps (20.4.7) use the pipeline's repository. In code, that is <code>data_repository_type</code> <code>"vector"</code> with the repository's ID, as in chapter 12 (12.5).</li></ul></td>
</tr>
<tr>
<td><b>5. Upload and register the test data</b><br>20.3.2, 20.3.4, 20.5.2, 20.5.6</td>
<td><pre><code class="language-python">DATASET_FOLDER = &quot;./DATASET_RAG&quot; if GROUNDING else &quot;./DATASET&quot;
csvs = sorted(glob.glob(f&quot;{DATASET_FOLDER}/**/*.csv&quot;, recursive=True))
if not csvs:
    raise SystemExit(f&quot;No CSV file in {DATASET_FOLDER}&quot;)
prefix = uuid.uuid4().hex   # your folder in the bucket: any name of your own works too
for root, _, files in os.walk(DATASET_FOLDER):
    for f in files:
        rel = os.path.relpath(os.path.join(root, f), DATASET_FOLDER).replace(&quot;\\&quot;, &quot;/&quot;)
        s3.upload_file(os.path.join(root, f), BUCKET, f&quot;genaiEvaluation/{prefix}/testdata/{rel}&quot;)
test_path = &quot;testdata/&quot; + os.path.relpath(csvs[0], DATASET_FOLDER).replace(&quot;\\&quot;, &quot;/&quot;)
artifact_id = api(&quot;POST&quot;, &quot;/v2/lm/artifacts&quot;, json={
    &quot;name&quot;: &quot;genai-eval-test-data&quot;, &quot;kind&quot;: &quot;other&quot;, &quot;scenarioId&quot;: &quot;genai-evaluations&quot;,
    &quot;url&quot;: f&quot;ai://{INPUT_SECRET}/genaiEvaluation/{prefix}&quot;, &quot;description&quot;: &quot;demo artifacts for evaluation flow.&quot;,
    &quot;labels&quot;: [{&quot;key&quot;: &quot;ext.ai.sap.com/prompt-evaluation&quot;, &quot;value&quot;: &quot;true&quot;}]})[&quot;id&quot;]</code></pre></td>
<td><ul><li>Uploads the dataset folder to <code>genaiEvaluation/&lt;prefix&gt;/testdata/</code> in the bucket and registers that folder as an artifact: scenario <code>genai-evaluations</code>, label <code>prompt-evaluation</code> = <code>true</code>.</li><li><code>test_path</code> is the CSV's path inside the artifact: <code>testdata/medicalqna_dataset.csv</code> for options 1 and 2, <code>testdata/testdata/emanual.csv</code> for grounding (SAP's DATASET_RAG folder has its own testdata folder).</li><li><b>Fix:</b> SAP's prefix line gives <code>genaiEvaluation//testdata</code> when the name is left empty, and its 20.3 code reads <code>./DATASET</code> but uploads <code>../DATASET</code>.</li></ul></td>
</tr>
<tr>
<td><b>6. Orchestration deployment URL</b><br>20.5.7</td>
<td><pre><code class="language-python">deployment_url = env.get(&quot;DEPLOYMENT_URL&quot;)
if not deployment_url:
    config_id = api(&quot;POST&quot;, &quot;/v2/lm/configurations&quot;, json={
        &quot;name&quot;: &quot;orchestrationDeployment&quot;, &quot;scenarioId&quot;: &quot;orchestration&quot;, &quot;executableId&quot;: &quot;orchestration&quot;,
        &quot;parameterBindings&quot;: [{&quot;key&quot;: &quot;modelFilterList&quot;, &quot;value&quot;: &quot;null&quot;},
                              {&quot;key&quot;: &quot;modelFilterListType&quot;, &quot;value&quot;: &quot;allow&quot;}],
        &quot;inputArtifactBindings&quot;: []})[&quot;id&quot;]
    deployment_id = api(&quot;POST&quot;, &quot;/v2/lm/deployments&quot;, json={&quot;configurationId&quot;: config_id})[&quot;id&quot;]
    start = time.time()
    while (dep := api(&quot;GET&quot;, f&quot;/v2/lm/deployments/{deployment_id}&quot;))[&quot;status&quot;] != &quot;RUNNING&quot;:
        if dep[&quot;status&quot;] == &quot;DEAD&quot; or time.time() - start &gt; 400:   # SAP&#x27;s limit: 400 seconds
            raise SystemExit(f&quot;Deployment {deployment_id} is {dep[&#x27;status&#x27;]}&quot;)
        time.sleep(30)
    deployment_url = dep[&quot;deploymentUrl&quot;]</code></pre></td>
<td><ul><li>The evaluation sends every test row through an orchestration deployment.</li><li>Uses <code>DEPLOYMENT_URL</code> from .env, or creates a deployment (scenario and executable <code>orchestration</code>) and waits until it is RUNNING.</li><li><b>Fix:</b> SAP's 20.3.7 code reads <code>deployment_url</code>, which nothing in 20.3 sets. This step comes from 20.5.7.</li></ul></td>
</tr>
<tr>
<td><b>7. Models</b><br>20.3.6, 20.5.7</td>
<td><pre><code class="language-python">MODELS = {&quot;option1&quot;: &quot;gemini-2.5-pro:001,gpt-4o:2024-08-06,gpt-5:2025-08-07&quot;,
          &quot;option2&quot;: &quot;gemini-2.5-pro:001&quot;, &quot;grounding&quot;: &quot;gpt-4o:2024-05-13&quot;}[MODE]</code></pre></td>
<td><ul><li><code>name:version</code>, comma-separated.</li><li>Option 1: several models in one run, so the results compare them.</li><li>Option 2 and grounding: the model sits inside the orchestration configuration. To compare models, create one configuration per model (SAP's note in 20.3.6).</li><li><b>Fix:</b> moved before the prompt. SAP's option 2 code reads <code>selected_models_str</code> in 20.3.5 but sets it in 20.3.6.</li></ul></td>
</tr>
<tr>
<td><b>8. Prompt</b><br>20.3.5, 20.5.7</td>
<td><pre><code class="language-python">if MODE == &quot;option1&quot;:   # Prompt Registry: the template alone; the models come with the configuration
    prompt_template_id = api(&quot;POST&quot;, &quot;/v2/lm/promptTemplates&quot;, json={
        &quot;name&quot;: &quot;prompt-registry-eval-demo&quot;, &quot;version&quot;: &quot;1.0.0&quot;, &quot;scenario&quot;: &quot;genai-evaluations&quot;,
        &quot;spec&quot;: {&quot;template&quot;: [{&quot;role&quot;: &quot;user&quot;, &quot;content&quot;: &quot;List the benefits and side effects of the drug &quot;
                               &quot;in the following consumer health question: {{?question}}.&quot;}]}})[&quot;id&quot;]
else:                   # Orchestration Registry: template, model and (grounding) the grounding module
    model_name, model_version = MODELS.split(&quot;:&quot;)
    modules = {&quot;prompt_templating&quot;: {&quot;model&quot;: {&quot;name&quot;: model_name, &quot;version&quot;: model_version}}}
    if GROUNDING:
        modules[&quot;prompt_templating&quot;][&quot;prompt&quot;] = {&quot;defaults&quot;: {}, &quot;template&quot;: [{&quot;role&quot;: &quot;user&quot;, &quot;content&quot;:
            &quot;You are a helpful assistant specialized in e-manual topics. Answer the following e-manual &quot;
            &quot;questions using the provided context. If the answer is not explicitly available in the context, &quot;
            &quot;respond with: `The answer is not available in the provided context.` \\n\\nRequest: {{?topic}}. &quot;
            &quot;\\n\\nContext: {{?groundingOutput}}&quot;}]}
        modules[&quot;grounding&quot;] = {&quot;type&quot;: &quot;document_grounding_service&quot;, &quot;config&quot;: {
            # SAP&#x27;s notebook searches help.sap.com; 20.4.7 uses the pipeline&#x27;s data repository instead
            &quot;filters&quot;: [{&quot;id&quot;: &quot;helpRepo&quot;, &quot;data_repositories&quot;: [&quot;*&quot;], &quot;data_repository_type&quot;: &quot;help.sap.com&quot;,
                         &quot;search_config&quot;: {&quot;max_chunk_count&quot;: 10}}],
            &quot;placeholders&quot;: {&quot;input&quot;: [&quot;topic&quot;], &quot;output&quot;: &quot;groundingOutput&quot;}}}
    else:
        modules[&quot;prompt_templating&quot;][&quot;prompt&quot;] = {&quot;template&quot;: [{&quot;role&quot;: &quot;user&quot;, &quot;content&quot;: &quot;List the benefits &quot;
            &quot;and side effects of the drug in the following consumer health question: {{?question}}.&quot;}]}
    orchestration_registry_id = api(&quot;POST&quot;, &quot;/v2/registry/v2/orchestrationConfigs&quot;, json={
        &quot;name&quot;: &quot;genai-eval-test-1&quot; if GROUNDING else &quot;genai-eval-test&quot;,
        &quot;version&quot;: &quot;0.0.1&quot; if GROUNDING else &quot;1.0.0&quot;,
        &quot;scenario&quot;: &quot;genai-evaluations&quot;, &quot;spec&quot;: {&quot;modules&quot;: modules}})[&quot;id&quot;]</code></pre></td>
<td><ul><li>Option 1: a Prompt Registry template. <code>{{?question}}</code> is the placeholder each test row fills.</li><li>Option 2: an Orchestration Registry configuration, template and model together.</li><li>Grounding adds the grounding module: <code>{{?topic}}</code> takes the dataset's <code>topic</code> column (the user query) and is the search input; the chunks found go into <code>{{?groundingOutput}}</code>.</li><li>SAP's tip: raise the version (1.0.1, 1.0.2) when you change a template.</li></ul></td>
</tr>
<tr>
<td><b>9. Metrics</b><br>20.3.6, 20.5.7</td>
<td><pre><code class="language-python">if GROUNDING:
    metrics = [&quot;Pointwise RAG Context Precision&quot;, &quot;Pointwise RAG Completeness&quot;]
else:
    metrics = [&quot;Pointwise Conciseness&quot;, &quot;Pointwise Instruction Following&quot;, &quot;Pointwise Correctness&quot;,
               &quot;Pointwise Answer Relevance&quot;, &quot;Exact Match&quot;, &quot;BLEU&quot;, &quot;ROUGE&quot;,
               &quot;Content Filter on Input&quot;, &quot;Content Filter on Output&quot;]
if MODE == &quot;option2&quot;:
    USER_METRIC_IDS = []   # IDs of custom metrics you already have
    with open(&quot;custom_metrics.json&quot;) as f:   # SAP&#x27;s custom_metric_list from 20.3.6, saved as JSON
        custom_metrics = json.load(f)
    existing = api(&quot;GET&quot;, &quot;/v2/lm/evaluationMetrics&quot;).get(&quot;resources&quot;, [])
    for m in custom_metrics:   # reuse a metric with the same scenario, name and version, or create it
        same = [x[&quot;id&quot;] for x in existing
                if (x.get(&quot;scenario&quot;), x.get(&quot;name&quot;), x.get(&quot;version&quot;)) == (m[&quot;scenario&quot;], m[&quot;name&quot;], m[&quot;version&quot;])]
        metrics.append(same[0] if same else api(&quot;POST&quot;, &quot;/v2/lm/evaluationMetrics&quot;, json=m)[&quot;id&quot;])
    known = {x[&quot;id&quot;] for x in existing}
    metrics += [i for i in USER_METRIC_IDS if i in known]</code></pre></td>
<td><ul><li>System metrics by name (20.1.3). Grounding uses RAG metrics.</li><li>If your dataset has no reference column, leave out the metrics that need one.</li><li>Option 2: <code>custom_metrics.json</code> is SAP's <code>custom_metric_list</code> from 20.3.6 saved as JSON (<code>False</code> becomes <code>false</code>). A metric with the same scenario, name and version is reused; otherwise it is created.</li><li><b>Fix:</b> SAP's option 2 code joins <code>selected_metrics_str</code>, which only option 1 sets.</li></ul></td>
</tr>
<tr>
<td><b>10. Evaluation configuration</b><br>20.3.7, 20.5.7</td>
<td><pre><code class="language-python">params = {&quot;repetitions&quot;: &quot;1&quot;, &quot;orchestrationDeploymentURL&quot;: deployment_url, &quot;metrics&quot;: &quot;,&quot;.join(metrics),
          &quot;testDataset&quot;: json.dumps({&quot;path&quot;: test_path, &quot;type&quot;: &quot;csv&quot;})}
if MODE == &quot;option1&quot;:
    params.update(promptTemplate=prompt_template_id, models=MODELS)
else:
    params.update(orchestrationRegistryIds=orchestration_registry_id)
if GROUNDING:
    params[&quot;testRowCount&quot;] = &quot;2&quot;   # SAP&#x27;s notebook evaluates two rows only; leave it out to use them all
configuration_id = api(&quot;POST&quot;, &quot;/v2/lm/configurations&quot;, json={
    &quot;name&quot;: &quot;genai-eval-conf&quot;, &quot;scenarioId&quot;: &quot;genai-evaluations&quot;, &quot;executableId&quot;: &quot;genai-evaluations-simplified&quot;,
    &quot;inputArtifactBindings&quot;: [{&quot;key&quot;: &quot;datasetFolder&quot;, &quot;artifactId&quot;: artifact_id}],
    &quot;parameterBindings&quot;: [{&quot;key&quot;: k, &quot;value&quot;: v} for k, v in params.items()]})[&quot;id&quot;]</code></pre></td>
<td><ul><li>Scenario <code>genai-evaluations</code>, executable <code>genai-evaluations-simplified</code>, the dataset artifact bound as <code>datasetFolder</code>.</li><li>Option 1 sends <code>promptTemplate</code> and <code>models</code>; option 2 and grounding send <code>orchestrationRegistryIds</code>.</li><li><code>testRowCount</code>: SAP's grounding notebook evaluates two rows only.</li><li><b>Fix:</b> SAP's option 2 code hard-codes the dataset artifact ID (20.3.7). This uses <code>artifact_id</code> from step 5.</li></ul></td>
</tr>
<tr>
<td><b>11. Run and wait</b><br>20.3.8, 20.5.8</td>
<td><pre><code class="language-python">execution_id = api(&quot;POST&quot;, &quot;/v2/lm/executions&quot;, json={&quot;configurationId&quot;: configuration_id})[&quot;id&quot;]
start = time.time()
while (status := api(&quot;GET&quot;, f&quot;/v2/lm/executions/{execution_id}&quot;)[&quot;status&quot;]) not in (&quot;COMPLETED&quot;, &quot;DEAD&quot;):
    if time.time() - start &gt; 1800 * 60:   # SAP&#x27;s limit: 1800 minutes
        raise TimeoutError(f&quot;Execution {execution_id} still {status}&quot;)
    print(&quot;Execution status:&quot;, status)
    time.sleep(30)
if status == &quot;DEAD&quot;:
    raise SystemExit(f&quot;Execution {execution_id} failed: read its logs in SAP AI Launchpad&quot;)</code></pre></td>
<td><ul><li>One execution per configuration. In option 1 it holds one run per model.</li><li>Checks the status every 30 seconds until COMPLETED or DEAD.</li><li><b>Fix:</b> SAP's 20.3.8 defines the polling function but never calls it, and does not import <code>time</code>. 20.5.8 asks you to re-run the status cell by hand.</li></ul></td>
</tr>
<tr>
<td><b>12. Aggregate metrics</b><br>20.3.9, 20.5.9</td>
<td><pre><code class="language-python">runs = api(&quot;GET&quot;, f&quot;/v2/lm/metrics?tagFilters=evaluation.ai.sap.com/child-of={execution_id}&quot;)[&quot;resources&quot;]
rows = []
for run in runs:
    model = next((t[&quot;value&quot;] for t in run.get(&quot;tags&quot;, []) if t.get(&quot;name&quot;) == &quot;evaluation.ai.sap.com/model&quot;), None)
    for m in run[&quot;metrics&quot;]:
        value = m.get(&quot;value&quot;)
        if m[&quot;name&quot;].endswith(&quot;/mode&quot;):   # a categorical metric&#x27;s most common rating is in a label
            value = next((l[&quot;value&quot;] for l in m.get(&quot;labels&quot;, [])
                          if l.get(&quot;name&quot;) == &quot;evaluation.ai.sap.com/mode_category&quot;), value)
        rows.append({&quot;model&quot;: model, &quot;metric&quot;: m[&quot;name&quot;], &quot;value&quot;: value})
print(pd.DataFrame(rows).pivot_table(index=&quot;metric&quot;, columns=&quot;model&quot;, values=&quot;value&quot;, aggfunc=&quot;first&quot;))</code></pre></td>
<td><ul><li>The tracking API returns one run per model, filtered by the tag <code>child-of</code> = execution ID.</li><li>A categorical metric (a 1 to 5 rating) gives its most common rating in the <code>mode_category</code> label.</li></ul></td>
</tr>
<tr>
<td><b>13. Detailed results</b><br>20.3.9, 20.5.9</td>
<td><pre><code class="language-python">for page in s3.get_paginator(&quot;list_objects_v2&quot;).paginate(Bucket=BUCKET, Prefix=f&quot;{execution_id}/&quot;):
    for obj in page.get(&quot;Contents&quot;, []):
        local = os.path.join(&quot;results&quot;, obj[&quot;Key&quot;])
        os.makedirs(os.path.dirname(local), exist_ok=True)
        s3.download_file(BUCKET, obj[&quot;Key&quot;], local)
db_file = glob.glob(f&quot;results/{execution_id}/**/results.db&quot;, recursive=True)[0]
print(&quot;SQLite results:&quot;, db_file)
conn = sqlite3.connect(db_file)
for table in [&quot;run&quot;, &quot;configuration&quot;, &quot;submission&quot;, &quot;submission_result&quot;, &quot;evaluation_result&quot;]:
    print(f&quot;\n{table}:\n&quot;, pd.read_sql_query(f&quot;SELECT * FROM {table} LIMIT 5&quot;, conn))
conn.close()
# For the win-rate leaderboard, run SAP&#x27;s &quot;Process and Rank Results&quot; code (20.3.9) next, with
# runs_data = {&quot;resources&quot;: runs} and its db_file set to the path printed above.</code></pre></td>
<td><ul><li><code>results.db</code> (SQLite) has the detail: tables <code>run</code>, <code>configuration</code>, <code>submission</code>, <code>submission_result</code>, <code>evaluation_result</code>.</li><li>Downloads everything under <code>&lt;execution id&gt;/</code>. SAP's two tutorials name different sub-folders (<code>tmp/</code> in 20.3.9, <code>evaluation_result/</code> in 20.5.9).</li><li>The win-rate leaderboard is SAP's code in 20.3.9.</li></ul></td>
</tr>
<tr>
<td><b>14. Clean up</b><br>20.3.10</td>
<td><pre><code class="language-python">if CLEAN_UP:
    api(&quot;DELETE&quot;, f&quot;/v2/lm/executions/{execution_id}&quot;)
    api(&quot;DELETE&quot;, f&quot;/v2/lm/configurations/{configuration_id}&quot;)</code></pre></td>
<td><ul><li>Deletions are permanent.</li><li>Same calls as 20.3.10.</li></ul></td>
</tr>
</tbody>
</table>

## 20.7 Python: one script for the three evaluations

The code of 20.6 in one file. Set `MODE`, put your test data in `./DATASET` (options 1 and 2) or `./DATASET_RAG` (grounding), and run it with `python`.

✅ *Verified: run in all three modes against a stand-in for AI Core and a fake S3 bucket, not against SAP AI Core (details at the end).*

```python
# Custom evaluation on SAP AI Core in one script: SAP's Python steps (20.3 and 20.5) in order.
# Needs: pip install -r requirements.txt (from the Prerequisites), a .env file as in 20.3.1,
# and your test data in ./DATASET (option 1 or 2) or ./DATASET_RAG (grounding).
import base64, glob, json, os, sqlite3, time, uuid
import boto3
import pandas as pd
import requests
from dotenv import load_dotenv
from gen_ai_hub.proxy.gen_ai_hub_proxy import GenAIHubProxyClient

MODE = "option1"   # "option1": Prompt Registry (20.3) | "option2": Orchestration Registry (20.3) | "grounding" (20.5)
GROUNDING = MODE == "grounding"
S3_ENDPOINT = "s3-eu-central-1.amazonaws.com"   # SAP's value: change it if your bucket is in another region
CLEAN_UP = False                                 # True deletes the execution and configuration at the end

# 1. Connect (20.3.1, 20.5.1)
load_dotenv(override=True)
env = os.environ
BASE_URL, RESOURCE_GROUP = env["AICORE_BASE_URL"], env["AICORE_RESOURCE_GROUP"]
BUCKET, REGION = env["AWS_BUCKET_ID"], env["AWS_REGION"]
AWS_KEY, AWS_SECRET = env["AWS_ACCESS_KEY"], env["AWS_SECRET_ACCESS_KEY"]
client = GenAIHubProxyClient(base_url=BASE_URL, auth_url=env["AICORE_AUTH_URL"],
                             client_id=env["AICORE_CLIENT_ID"], client_secret=env["AICORE_CLIENT_SECRET"],
                             resource_group=RESOURCE_GROUP)
s3 = boto3.client("s3", aws_access_key_id=AWS_KEY, aws_secret_access_key=AWS_SECRET, region_name=REGION)

def api(method, path, missing_ok=False, **kwargs):
    """One AI Core REST call: a fresh token, the resource group, and an error on any failure."""
    headers = {"Authorization": client.get_ai_core_token(), "AI-Resource-Group": RESOURCE_GROUP,
               "Content-Type": "application/json"}
    r = requests.request(method, BASE_URL + path, headers=headers, timeout=120, **kwargs)
    if missing_ok and r.status_code == 404:
        return None
    r.raise_for_status()
    return r.json() if r.content else {}

# 2. Object store secrets (20.3.3, 20.5.3): "default" receives the results (mandatory),
#    INPUT_SECRET is the one the dataset artifact's ai:// URL names
INPUT_SECRET = "genai-simplified-notebook" if GROUNDING else "genai-quick-data-notebook"
for name in ("default", INPUT_SECRET):
    if api("GET", f"/v2/admin/objectStoreSecrets/{name}", missing_ok=True) is None:   # keep one you already have
        api("POST", "/v2/admin/objectStoreSecrets", json={
            "name": name, "type": "S3", "bucket": BUCKET, "endpoint": S3_ENDPOINT, "region": REGION,
            "pathPrefix": "", "verifyssl": "0", "usehttps": "1",
            "data": {"AWS_ACCESS_KEY_ID": AWS_KEY, "AWS_SECRET_ACCESS_KEY": AWS_SECRET}})

if GROUNDING:
    # 3. Generic secret for document grounding (20.5.4): values base64-encoded, two labels.
    #    The resource group needs the label ext.ai.sap.com/document-grounding = true (20.5.1).
    b64 = lambda s: base64.b64encode(s.encode()).decode()
    api("POST", "/v2/admin/secrets", json={
        "name": "groundingsecret",
        "data": {"url": b64(f"https://{S3_ENDPOINT}"), "authentication": b64("NoAuthentication"),
                 "description": b64("grounding secret"), "access_key_id": b64(AWS_KEY),
                 "secret_access_key": b64(AWS_SECRET), "bucket": b64(BUCKET), "host": b64(S3_ENDPOINT),
                 "region": b64(REGION), "username": b64(env.get("AWS_USERNAME", ""))},
        "labels": [{"key": "ext.ai.sap.com/document-grounding", "value": "true"},
                   {"key": "ext.ai.sap.com/documentRepositoryType", "value": "S3"}]})
    time.sleep(5)   # SAP waits a moment before creating the pipeline
    # 4. Grounding pipeline (20.5.5): reads the bucket's documents into a data repository
    api("POST", "/v2/lm/document-grounding/pipelines",
        json={"type": "S3", "configuration": {"destination": "groundingsecret"}})

# 5. Upload the test data and register it as an artifact (20.3.2, 20.3.4, 20.5.2, 20.5.6)
DATASET_FOLDER = "./DATASET_RAG" if GROUNDING else "./DATASET"
csvs = sorted(glob.glob(f"{DATASET_FOLDER}/**/*.csv", recursive=True))
if not csvs:
    raise SystemExit(f"No CSV file in {DATASET_FOLDER}")
prefix = uuid.uuid4().hex   # your folder in the bucket: any name of your own works too
for root, _, files in os.walk(DATASET_FOLDER):
    for f in files:
        rel = os.path.relpath(os.path.join(root, f), DATASET_FOLDER).replace("\\", "/")
        s3.upload_file(os.path.join(root, f), BUCKET, f"genaiEvaluation/{prefix}/testdata/{rel}")
test_path = "testdata/" + os.path.relpath(csvs[0], DATASET_FOLDER).replace("\\", "/")
artifact_id = api("POST", "/v2/lm/artifacts", json={
    "name": "genai-eval-test-data", "kind": "other", "scenarioId": "genai-evaluations",
    "url": f"ai://{INPUT_SECRET}/genaiEvaluation/{prefix}", "description": "demo artifacts for evaluation flow.",
    "labels": [{"key": "ext.ai.sap.com/prompt-evaluation", "value": "true"}]})["id"]

# 6. Orchestration deployment URL (20.5.7): the one in .env, or a new deployment
deployment_url = env.get("DEPLOYMENT_URL")
if not deployment_url:
    config_id = api("POST", "/v2/lm/configurations", json={
        "name": "orchestrationDeployment", "scenarioId": "orchestration", "executableId": "orchestration",
        "parameterBindings": [{"key": "modelFilterList", "value": "null"},
                              {"key": "modelFilterListType", "value": "allow"}],
        "inputArtifactBindings": []})["id"]
    deployment_id = api("POST", "/v2/lm/deployments", json={"configurationId": config_id})["id"]
    start = time.time()
    while (dep := api("GET", f"/v2/lm/deployments/{deployment_id}"))["status"] != "RUNNING":
        if dep["status"] == "DEAD" or time.time() - start > 400:   # SAP's limit: 400 seconds
            raise SystemExit(f"Deployment {deployment_id} is {dep['status']}")
        time.sleep(30)
    deployment_url = dep["deploymentUrl"]

# 7. Models, as "name:version" (20.3.6, 20.5.7). Option 2 and grounding: one model per
#    orchestration configuration, so one model here
MODELS = {"option1": "gemini-2.5-pro:001,gpt-4o:2024-08-06,gpt-5:2025-08-07",
          "option2": "gemini-2.5-pro:001", "grounding": "gpt-4o:2024-05-13"}[MODE]

# 8. The prompt (20.3.5, 20.5.7)
if MODE == "option1":   # Prompt Registry: the template alone; the models come with the configuration
    prompt_template_id = api("POST", "/v2/lm/promptTemplates", json={
        "name": "prompt-registry-eval-demo", "version": "1.0.0", "scenario": "genai-evaluations",
        "spec": {"template": [{"role": "user", "content": "List the benefits and side effects of the drug "
                               "in the following consumer health question: {{?question}}."}]}})["id"]
else:                   # Orchestration Registry: template, model and (grounding) the grounding module
    model_name, model_version = MODELS.split(":")
    modules = {"prompt_templating": {"model": {"name": model_name, "version": model_version}}}
    if GROUNDING:
        modules["prompt_templating"]["prompt"] = {"defaults": {}, "template": [{"role": "user", "content":
            "You are a helpful assistant specialized in e-manual topics. Answer the following e-manual "
            "questions using the provided context. If the answer is not explicitly available in the context, "
            "respond with: `The answer is not available in the provided context.` \\n\\nRequest: {{?topic}}. "
            "\\n\\nContext: {{?groundingOutput}}"}]}
        modules["grounding"] = {"type": "document_grounding_service", "config": {
            # SAP's notebook searches help.sap.com; 20.4.7 uses the pipeline's data repository instead
            "filters": [{"id": "helpRepo", "data_repositories": ["*"], "data_repository_type": "help.sap.com",
                         "search_config": {"max_chunk_count": 10}}],
            "placeholders": {"input": ["topic"], "output": "groundingOutput"}}}
    else:
        modules["prompt_templating"]["prompt"] = {"template": [{"role": "user", "content": "List the benefits "
            "and side effects of the drug in the following consumer health question: {{?question}}."}]}
    orchestration_registry_id = api("POST", "/v2/registry/v2/orchestrationConfigs", json={
        "name": "genai-eval-test-1" if GROUNDING else "genai-eval-test",
        "version": "0.0.1" if GROUNDING else "1.0.0",
        "scenario": "genai-evaluations", "spec": {"modules": modules}})["id"]

# 9. Metrics (20.3.6, 20.5.7): system metrics by name; option 2 adds custom metrics by ID
if GROUNDING:
    metrics = ["Pointwise RAG Context Precision", "Pointwise RAG Completeness"]
else:
    metrics = ["Pointwise Conciseness", "Pointwise Instruction Following", "Pointwise Correctness",
               "Pointwise Answer Relevance", "Exact Match", "BLEU", "ROUGE",
               "Content Filter on Input", "Content Filter on Output"]
if MODE == "option2":
    USER_METRIC_IDS = []   # IDs of custom metrics you already have
    with open("custom_metrics.json") as f:   # SAP's custom_metric_list from 20.3.6, saved as JSON
        custom_metrics = json.load(f)
    existing = api("GET", "/v2/lm/evaluationMetrics").get("resources", [])
    for m in custom_metrics:   # reuse a metric with the same scenario, name and version, or create it
        same = [x["id"] for x in existing
                if (x.get("scenario"), x.get("name"), x.get("version")) == (m["scenario"], m["name"], m["version"])]
        metrics.append(same[0] if same else api("POST", "/v2/lm/evaluationMetrics", json=m)["id"])
    known = {x["id"] for x in existing}
    metrics += [i for i in USER_METRIC_IDS if i in known]

# 10. Evaluation configuration (20.3.7, 20.5.7)
params = {"repetitions": "1", "orchestrationDeploymentURL": deployment_url, "metrics": ",".join(metrics),
          "testDataset": json.dumps({"path": test_path, "type": "csv"})}
if MODE == "option1":
    params.update(promptTemplate=prompt_template_id, models=MODELS)
else:
    params.update(orchestrationRegistryIds=orchestration_registry_id)
if GROUNDING:
    params["testRowCount"] = "2"   # SAP's notebook evaluates two rows only; leave it out to use them all
configuration_id = api("POST", "/v2/lm/configurations", json={
    "name": "genai-eval-conf", "scenarioId": "genai-evaluations", "executableId": "genai-evaluations-simplified",
    "inputArtifactBindings": [{"key": "datasetFolder", "artifactId": artifact_id}],
    "parameterBindings": [{"key": k, "value": v} for k, v in params.items()]})["id"]

# 11. Run it and wait (20.3.8, 20.5.8): UNKNOWN -> PENDING -> RUNNING -> COMPLETED (or DEAD)
execution_id = api("POST", "/v2/lm/executions", json={"configurationId": configuration_id})["id"]
start = time.time()
while (status := api("GET", f"/v2/lm/executions/{execution_id}")["status"]) not in ("COMPLETED", "DEAD"):
    if time.time() - start > 1800 * 60:   # SAP's limit: 1800 minutes
        raise TimeoutError(f"Execution {execution_id} still {status}")
    print("Execution status:", status)
    time.sleep(30)
if status == "DEAD":
    raise SystemExit(f"Execution {execution_id} failed: read its logs in SAP AI Launchpad")

# 12. Aggregate metrics, one column per model (20.3.9, 20.5.9)
runs = api("GET", f"/v2/lm/metrics?tagFilters=evaluation.ai.sap.com/child-of={execution_id}")["resources"]
rows = []
for run in runs:
    model = next((t["value"] for t in run.get("tags", []) if t.get("name") == "evaluation.ai.sap.com/model"), None)
    for m in run["metrics"]:
        value = m.get("value")
        if m["name"].endswith("/mode"):   # a categorical metric's most common rating is in a label
            value = next((l["value"] for l in m.get("labels", [])
                          if l.get("name") == "evaluation.ai.sap.com/mode_category"), value)
        rows.append({"model": model, "metric": m["name"], "value": value})
print(pd.DataFrame(rows).pivot_table(index="metric", columns="model", values="value", aggfunc="first"))

# 13. Detailed results (20.3.9, 20.5.9): everything the run wrote under <execution id>/ in the bucket
for page in s3.get_paginator("list_objects_v2").paginate(Bucket=BUCKET, Prefix=f"{execution_id}/"):
    for obj in page.get("Contents", []):
        local = os.path.join("results", obj["Key"])
        os.makedirs(os.path.dirname(local), exist_ok=True)
        s3.download_file(BUCKET, obj["Key"], local)
db_file = glob.glob(f"results/{execution_id}/**/results.db", recursive=True)[0]
print("SQLite results:", db_file)
conn = sqlite3.connect(db_file)
for table in ["run", "configuration", "submission", "submission_result", "evaluation_result"]:
    print(f"\n{table}:\n", pd.read_sql_query(f"SELECT * FROM {table} LIMIT 5", conn))
conn.close()
# For the win-rate leaderboard, run SAP's "Process and Rank Results" code (20.3.9) next, with
# runs_data = {"resources": runs} and its db_file set to the path printed above.

# 14. Clean up (20.3.10): permanent, so only once you have what you need
if CLEAN_UP:
    api("DELETE", f"/v2/lm/executions/{execution_id}")
    api("DELETE", f"/v2/lm/configurations/{configuration_id}")
```

## How this chapter was checked

- **Merged on 9 Dec 2026, at your request,** from three SAP tutorials (AC018, AC019, AC020), which were chapters 20, 21 and 22.
  - Steps 1 to 4 and 8 to 10 were the same in the Quickstart and the Comprehensive Guide, apart from screenshots of different runs and example names (the object store secret `genai-quick-data-notebook` or `genai-simplified-notebook`; the dataset folder `./DATASET` or `../DATASET`). The Quickstart's text is kept; its results step (20.3.9) also has one block the other lacks, Transform Metrics by Model.
  - Steps 5 and 6 differ, so both versions are kept, as option 1 and option 2. Step 7 keeps the Quickstart's text and says what changes for option 2.
  - The grounding tutorial's steps are kept as they were, in 20.4 and 20.5.
  - SAP's text is kept word for word. Changed: section numbers, a placeholder link ("LINK TO ADD") to the Quickstart, the requirements.txt links, and the merged title, subtitle and You will learn list.
- **Left out at your request:** the Bruno parts of all three tutorials.
- **Not run against SAP AI Core:** nothing in this chapter was, because that needs your keys. SAP's own code (20.3, 20.5) was read, not run. The mistakes found in it are marked **Fix** in 20.6; the hard-coded artifact ID (20.3.7) is one of them.
- **20.6 and 20.7 (added on 9 Dec 2026, at your request):**
  - Checked against the SAP Cloud SDK for AI (Python) 7.5.0: `GenAIHubProxyClient` takes the five arguments the script passes, and `get_ai_core_token()` returns the token with its `Bearer` prefix.
  - The script was run in all three modes, with `DEPLOYMENT_URL` set and empty, against a local stand-in for AI Core's REST API and a fake S3 bucket (moto).
  - Each run checked that the artifact URL names a secret that exists, that the `testDataset` path is a file that was uploaded, and that the prompt and orchestration configuration bodies match SAP's. The results step read a stand-in results.db.
  - Not checked: that SAP AI Core accepts these calls today, the real output folder names, and SAP's leaderboard code.

## Sources

- SAP tutorial: [Generative AI Custom Evaluation - Quickstart](https://developers.sap.com/tutorials/ai-core-genaihub-evaluation)
- SAP tutorial: [Custom Evaluation for Generative AI – Comprehensive Guide](https://developers.sap.com/tutorials/ai-core-genaihub-evaluation-comprehensive)
- SAP tutorial: [GenAI Grounding Evaluations with SAP AI Core](https://developers.sap.com/tutorials/ai-core-genaihub-evaluation-with-grounding)

Previous: [Tutorial: Using small language models on SAP AI Core](tutorial-ai-core-custom-slm.md) · Next: [Tutorial: Inference Observability & Feedback Workflow in SAP AI Core](tutorial-ai-core-genaihub-inference-observability.md)
