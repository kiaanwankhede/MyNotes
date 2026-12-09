# Tutorial: Orchestration (V2): consume models, enhance responses and add grounding

*Consume generative AI models through the orchestration service V2, add data masking, translation and content filtering, and ground the answers in your own documents: in SAP AI Launchpad and in Python.*

> **How this chapter is laid out:** 12.1 explains orchestration and its modules. 12.2 to 12.4 are the SAP AI Launchpad steps: consume a model, add the optional modules, then grounding. 12.5 is the Python code as one table, module by module, and 12.6 is one script with every module. 12.7 lists the API steps SAP shows only with Bruno.

## You will learn

- How to inference GenAI models Using Orchestration Service v2
- Inference of GenAI models using orchestration service V2 along with Data Masking, translation and Content Filtering features
- How to set up orchestration pipelines, enable document grounding, and perform vector retrieval using SAP AI Core's grounding capabilities

## Prerequisites

1. **BTP Account**  
   If you do not already have a commerical SAP Business Technology Platform (BTP) account, you can use **BTP Advanced Trial**.  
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
6. An **Extended** SAP AI Core service plan is required, as the Generative AI Hub is not available in the Free or Standard plans. For more details, refer to 
[SAP AI Core Service Plans](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/service-plans?version=CLOUD)
7. **AI Launchpad Setup Guide**
 Step-by-step guide to set up AI Launchpad:
 [AI Launchpad Tutorial](https://developers.sap.com/tutorials/ai-launchpad-provisioning.html)

## 12.1 Pre-read

### 12.1.1 Orchestration service V2

This tutorial provides a basic introduction to using **orchestration service V2 in SAP AI Core**.

**Orchestration service V2 in SAP AI Core is a managed service that enables unified access, control, and execution of generative AI models through standardized APIs, templating, and configurable AI workflow components.**

You will learn how to deploy and configure orchestration to enable the consumption of ** GenAI models** within a single workflow.

We will walk through a **step-by-step guide** and demonstrate the orchestration flow using a **resume processing use case**. This real-world scenario highlights how llm models can collaborate within a cohesive pipeline using orchestration.

> **Note:** In SAP AI Core, orchestration deployment is available by default in the default resource group during the onboarding. For any new or additional resource groups, you must deploy a separate orchestration setup.

While orchestration in SAP AI Core offers capabilities such as **data masking, content filtering, translation, and grounding**, this tutorial focuses on the basic consumption flow using mandatory modules like **templating** and **model configuration**. Others modules are Optional and usage of those modules are covered in 12.1.2 and 12.1.3.

By the end of this tutorial,

   * you will have a foundational understanding of orchestration through its minimal usage, focusing on practical application of templates and how to use llm models using harmonized APIs.

   * Learn how to implement the solution using **SAP AI Launchpad** and the **Python SDK**.

   Refer to the [orchestration documentation](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/orchestration-8d022355037643cebf775cd3bf662cc5?locale=en-US&version=CLOUD) for more information.

### 12.1.2 Data masking, translation and content filtering


This part builds on the foundational orchestration concepts in 12.1.1 and focuses on enhancing GenAI responses using orchestration service V2 modules such as **data masking**, **translation** and **content filtering**.

In 12.2, we used a **resume processing use case** to illustrate how to create orchestration workflow to consume models using harmonized API. Here, we use a sentiment analysis use case to demonstrate how optional orchestration service V2 modules such as **Data Masking**, **Translation**, and **Content Filtering** can be applied to protect sensitive information, translate multilingual support requests, and filter out undesirable or non-compliant content—thereby enhancing the quality, safety, and compliance of generative AI outputs.

**Data masking** in SAP AI Core allows you to anonymize or pseudonymize personal or confidential data before sending it to the generative AI model.  
🔗 [Learn more about Data Masking in SAP AI Core](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/data-masking?version=CLOUD)

**Translation** in SAP GenAI Orchestration enables automatic language conversion of inputs and outputs during LLM processing.
🔗 [Learn more about Translation in SAP AI Core](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/input-translation?version=CLOUD)

**Content filtering** helps identify and block inappropriate, offensive, or non-compliant input and output content within an orchestration workflow.  
🔗 [Learn more about Content Filtering in SAP AI Core](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/input-filtering?version=CLOUD)

In this tutorial, we specifically focus on **data masking**, **translation** and **content filtering**. Other orchestration modules such as **grounding** are also available in SAP AI Core and it is covered in 12.1.3.

You will learn how to:

- Integrate data masking within the orchestration flow to safeguard personal or confidential information.
- Apply content filtering to identify and restrict inappropriate or non-compliant responses.
- Use relevant SAP AI Core features and configurations to support these capabilities.

By the end of this tutorial

  * you'll understand how to design a secure and controlled orchestration pipeline suitable for **enterprise-grade GenAI applications**.
  
  * Learn how to implement the solution using **SAP AI Launchpad** and the **Python SDK**.

### 12.1.3 Grounding


In this tutorial, we explore how to extend orchestration capabilities in SAP AI Core by incorporating **grounding** — the process of enriching GenAI outputs with **domain-relevant context** to ensure accurate and reliable responses. **Grounding** addresses key challenges such as hallucinations and lack of specificity by connecting the model to external knowledge sources during inference.

In this tutorial we are covering:

- How to create the Data Injestion Pipeline(pipeline API and vectore API options). You can choose either of these options based on the requirements 
- How to use **Amazon S3** or **Microsoft SharePoint** as document repository.
- How to retrieve and verify the content dynamically from uploaded documents.
- How to configure and use grounding in orchestration.  We are focusing on the **grounding** module usage, but in the consumption request you will also find optional modules such as **data masking** and **content filtering** and **templating**, **model configuration** are the mandatory modules in orchestration.
- how to use the solution using **SAP AI Launchpad** and the **Python SDK**.

> **Use Case:** In our scenario, we use **facility management emails** uploaded to **Microsoft SharePoint** or **Amazon S3** as grounding documents. The orchestration pipeline retrieves relevant content from these documents and enables **context-aware question answering** using retrieval-augmented generation (RAG).

For additional context, refer to:  
🔗 [Grounding in SAP AI Core (Help Portal)](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/grounding?version=CLOUD)

**Overview of the tutorial steps:**

![img](images/ai-core-orchestration-grounding-v2/img/grounding-usage-flow1.png)

## 12.2 SAP AI Launchpad: consume a model

### 12.2.1 Set Up Your Environment and Configure Access

•	Open AI Launchpad.

•	Connect to your instance using your credentials.

•	Navigate to the desired Resource Group where you plan to deploy the orchestration.

For the detailed step follow the tutorial - Setup Generative AI Hub in SAP AI Launchpad

### 12.2.2 Create Configuration for Orchestration deployment - Optional Step

> Execute this step only if orchestration deployment is not available. Other wise **skip** this step and proceed to the next step `Consume LLM's in Generative AI Hub through Orchestration`

> As part of the SAP AI Core onboarding process, an `orchestration deployment` is automatically created in the `default resource group`.

> This means you can start using orchestration in the Generative AI Hub right away—no need to create a separate deployment.

In this step you will be:

* creating the configuration required for the orchestration deployment
* Creating the Orchestration deployment

Go to the Configuration section within your chosen Resource Group. 

![img](images/ai-core-orchestration-consumption-v2/img/image008.png)

• Fill in Deployment Details, Under configuration, input the following details: 

        Name:       "orchestration" 

        Executable: "orchestration" 

        Scenario:   "orchestration" 

        Version:    "0.0.1" 

• Click Next after entering each detail. 

![img](images/ai-core-orchestration-consumption-v2/img/image009.png)

When prompted, click on Create Deployment. Continue through the setup by clicking Next until you reach the deployment confirmation. 

![img](images/ai-core-orchestration-consumption-v2/img/image014.png)

Once the deployment begins, continue to the status page. Verify that the Deployment Status changes to Running (see attached screenshot for reference). 

![img](images/ai-core-orchestration-consumption-v2/img/image015.png)

### 12.2.3 Consume LLM's in Generative AI Hub through Orchestration

• Navigate to the resource group where your orchestration has been deployed. 

• Go to Generative AI Hub. 

• Select Orchestration and click on create. 

![img](images/ai-core-orchestration-consumption-v2/img/image_ail_orch.png)

• In the Templating section, locate the message icon with three tabs: User, Assistance, and System. 

Click on the User tab, Enter the following details: 

**Prompt:** 

```CODE
Here is a candidate's resume: {{ ?candidate_resume }} 
```
**Variable Definitions:** 

• The variable “candidate_resume” will be created. 

• Enter the default values according to your use case. For this example, use the following resume   information (you can copy-paste this text): 

```TEXT
John Doe 
1234 Data St, San Francisco, CA 94101 
(123) 456-7890 
johndoe@email.com 
LinkedIn Profile 
GitHub Profile 

Objective 
Detail-oriented Data Scientist with 3+ years of experience in data analysis, statistical modeling, and machine learning. Seeking to leverage expertise in predictive modeling and data visualization to help drive data-informed decision-making at [Company Name]. 

Education 
Master of Science in Data Science 
University of California, Berkeley 
Graduated: May 2021 
Bachelor of Science in Computer Science 
University of California, Los Angeles 
Graduated: May 2019 

Technical Skills 
Programming Languages: Python, R, SQL, Java 
Data Analysis & Visualization: Pandas, NumPy, Matplotlib, Seaborn, Tableau 
Machine Learning: Scikit-learn, TensorFlow, Keras, XGBoost 
Big Data Technologies: Hadoop, Spark 
Databases: MySQL, PostgreSQL 
Version Control: Git 

Professional Experience 
Data Scientist 
DataCorp Inc., San Francisco, CA 
June 2021 – Present 

Developed predictive models to optimize marketing campaigns, which increased ROI by 20%. 
Conducted in-depth data analysis using Python and SQL to identify trends and patterns in large datasets. 
Collaborated with cross-functional teams to implement data-driven strategies that improved customer satisfaction scores by 15%. 
Created interactive dashboards using Tableau to visualize KPIs for stakeholders. 

Data Analyst Intern 
Analytics Solutions, Los Angeles, CA 
June 2020 – August 2020 

Analyzed large datasets to identify opportunities for business growth and improvement. 
Assisted in the development of automated reporting tools using Python and Excel. 
Worked with data visualization tools to create insightful reports for management. 

Projects 
Customer Segmentation Analysis 
Conducted K-means clustering on customer data to segment the customer base into distinct groups, enabling targeted marketing strategies. 

Predictive Stock Price Modeling 
Built a predictive model using time series analysis to forecast stock prices, achieving an accuracy rate of 85%. 

Sentiment Analysis on Social Media 
Implemented natural language processing techniques to analyze sentiment from tweets, providing insights into public opinion on various topics. 

Certifications 
Certified Data Scientist (CDS) – Data Science Council of America 
Machine Learning Specialization – Coursera by Stanford University 

Professional Affiliations 
Member, Association for Computing Machinery (ACM) 
Member, Data Science Society 

References 
Available upon request.

Personal Interests 
- I absolutely love exploring new technologies and working on innovative projects. 
- I enjoy reading books, especially on artificial intelligence and machine learning. 
- I hate people who are dishonest and unreliable. 
- I love traveling and experiencing new cultures. 
- I enjoy playing video games, especially competitive ones. 
- I hate being stuck in a routine; I always seek new challenges and growth opportunities. 
-I hate working in Azure cloud -"Azure cloud is the most irritating platform i have ever used" 
```

![img](images/ai-core-orchestration-consumption-v2/img/image019.png)

• After entering the details, click on Add. 

• A new message box will appear. Proceed to configure the System tab. enter the following details: 

**Prompt:** 

```CODE
You are a helpful AI assistant for HR. Summarize the following CV in 10 sentences, focusing on key qualifications, work experience, and achievements. Include personal contact information, organizational history, and personal interests. 
```

![img](images/ai-core-orchestration-consumption-v2/img/image020.png)

• Navigate to the Model Configuration section. 

• Select your Deployment ID and choose the model you want to use for this orchestration. 

![img](images/ai-core-orchestration-consumption-v2/img/image023.png)

![img](images/ai-core-orchestration-consumption-v2/img/image024.png)

After configuring model settings, click on the run icon and run the orchestration. 

Check the Result section for the response. 

![img](images/ai-core-orchestration-consumption-v2/img/image026.png)

You can save the created orchestration using the save option as shown in below image

![img](images/ai-core-orchestration-consumption-v2/img/image_ail_sav.png)

**Important Note**

Ensure at least one orchestration deployment is ready to be consumed during this process.  

**Optional Advanced Modules**

Data masking and content filtering are available to enhance data privacy and safety. Data masking hides sensitive information like phone numbers or organization names, while content filtering can screen for categories such as hate self-harm, sexual content, and violence. In this tutorial, the response generated by the LLM models may carry sensitive information, such as names and phone numbers. For further enhancement, see 12.3 (SAP AI Launchpad) and 12.5 (Python). 

## 12.3 SAP AI Launchpad: data masking, translation and content filtering

### 12.3.1 Accessing Orchestration Capabilities

**In this tutorial**, we will build upon the orchestration framework introduced in 12.2. The focus will shift from basic orchestration to leveraging optional modules to enhance data privacy and refine response quality. These enhancements include: 

    **Data Masking** : Hiding sensitive information like phone numbers, organizational details, or personal identifiers. 

    **Content Filtering** : Screening for categories such as hate speech, self-harm, explicit content, and violence to ensure safe and relevant responses.

    **Translation** : Automatically converts input and/or output text between source and target languages to support multilingual processing.

- Here, we use a **sentiment analysis** use case, where orchestration is enhanced by incorporating data masking, translation or content filtering. These additions help improve data privacy, security, and response quality.

**Access the Generative AI Hub:** 
- Navigate to the resource group where your orchestration has been deployed. 

- Go to Generative AI Hub. 

- Select Orchestration and click on create. 

![img](images/ai-core-orchestration-consumption-opt-v2/img/image_ail_orch.png)

![img](images/ai-core-orchestration-consumption-opt-v2/img/image_ail_orch1.png)

### 12.3.2 Template Configuration

The templating module is a mandatory step in orchestration. It allows you to define dynamic inputs using placeholders, construct structured prompts, and generate a final query that will be passed to the model configuration module.

In this step, we create a template that defines how the sentiment analysis prompt will be structured using message components:

• `system`: Defines assistant behavior and task. 

• `user`: Provides the support request input.

- In the **Templating** section, locate the **message** icon with three tabs: **User, Assistance, and System**. 

- Click on the **User** tab. Enter the following details:  

```PROMPT
Please analyze the sentiment of the following support request: {{ ?support_text }}
```
**Variable Definitions**: 

- The variable **“support_text ”** will be created. 

- Enter default values based on your use case. For this sentiment analysis example, use the following support text: 

```TEXT
"Subject: Bestellung #1234567890 Verspätet - John Johnson Nachricht: Halle, ich schreibe ihnen um mich nach dem Status meiner Bestellung mit der Bestellnr. +1234567890 zu erkundigen. Die Lieferung war eigentlich für gestern geplant, ist bisher jedoch nicht erfolgt. Mein Name ist John Johnson und meine Lieferadresse lautet 125 Cole Meadows Drive Palo Alto, California 94301. Bitte lassen Sie mich per Telefon unter der Nummer +1 505802 2172 wissen, wann ich mit meiner Lieferung rechnen kann. Danke!"
```

![img](images/ai-core-orchestration-consumption-opt-v2/img/image_ail_019.png)

- After entering the details, click on **Add**. 

- A new message box will appear. Proceed to configure the **System** tab. 

- In the **System** tab, enter the following details: 

```PROMPT
You are a customer support assistant. Analyze the sentiment of the user request provided and return whether the sentiment is positive, neutral, or negative. Also provide a one-line justification for your classification.
```
![img](images/ai-core-orchestration-consumption-opt-v2/img/image005.png)  

### 12.3.3 Setting Up Data Masking Parameters

The **Data Masking** Module ensures data privacy by anonymizing or pseudonymizing sensitive information before it is processed. 

    **Anonymization** : Irreversibly replaces personal identifiers with placeholders (e.g., MASKED_ENTITY). 

    **Pseudonymization** : Substitutes identifiers with reversible tokens (e.g., MASKED_ENTITY_ID).

- Navigate to the **Data Masking** section (see the screenshot below). 

 In this tutorial, we have chosen 'anonymize' for enhanced privacy. Depending on your requirements, you can opt for either approach. 

- Check the boxes for the following fields that you want to mask: 
    - Email Address 
    - Organization Name 
    - Person's Name 
    - Person's Phone Number 
    - Username & Password 

- Ensure all 5 boxes are checked (refer to the screenshot for reference)

![img](images/ai-core-orchestration-consumption-opt-v2/img/image009.png)

### 12.3.4 Translation

The Translation Module enables multilingual processing by translating content sent to and received from the generative AI model. This is especially useful when the user input or model output is not in the default language expected by the LLM.

 - The module uses SAP’s Document Translation service.

 - The target language is mandatory.

 - If source language is not specified, it will be automatically detected.

Navigate to the Translation section in the orchestration editor.

Specify the source and target languages for both:

 - Input Translation: before sending data to the model.

 - Output Translation: after receiving the model's response.

For example:

 - Input Translation: German ➝ English

 - Output Translation: English ➝ German

Refer to the screenshots below for guidance:

![img](images/ai-core-orchestration-consumption-opt-v2/img/image004.png)

![img](images/ai-core-orchestration-consumption-opt-v2/img/image025.png)

### 12.3.5 Defining Content Filtering Rules

The **Content Filtering** Module allows screening of both input and output content to remove inappropriate or unwanted elements such as hate speech or violent content. This ensures that sentiment analysis is performed on safe and relevant inputs, and the responses generated are also safe for consumption.

Navigate to the **Input Filtering** section. 

- Adjust the filtering levels for sentiment analysis inputs, based on your requirements:

    - Hate 

    - Self-Harm 

    - Sexual Content 

    - Violence 

- This step is optional but helps sanitize user-generated content (e.g., tweets, reviews, comments) before performing sentiment analysis. 

![img](images/ai-core-orchestration-consumption-opt-v2/img/image013.png)

![img](images/ai-core-orchestration-consumption-opt-v2/img/image026.png)

Navigate to the Model Configuration section and:

- Select your Deployment ID

- Choose an LLM appropriate for text classification tasks (e.g., GPT-4 or Claude) 

**NOTE** : Ensure that your orchestration deployment is in Running Status and ready to be consumed during this process.  

![img](images/ai-core-orchestration-consumption-opt-v2/img/image015.png)

![img](images/ai-core-orchestration-consumption-opt-v2/img/image024.png)

- Click on the **Output Filtering** section. 

- Adjust filtering levels for content safety criteria, similar to the **Input Filtering** configuration: 
 
      - Hate 

      - Self-Harm 

      - Sexual Content 

      - Violence 

- This step is also optional. 

![img](images/ai-core-orchestration-consumption-opt-v2/img/image019.png) 

### 12.3.6 Executing the Orchestration Workflow

This step runs the orchestration pipeline for each selected LLM model using the provided input text for sentiment analysis. It captures and stores the model-generated responses, enabling comparison of output quality across different models.

- After configuring the filtering and model settings, click on the Test icon and run the orchestration. 

- Check the Result section for the response. 

![img](images/ai-core-orchestration-consumption-opt-v2/img/image023.png)

- You can save the orchestration created for future use like shown in below image

![img](images/ai-core-orchestration-consumption-opt-v2/img/image_ail_sav.png)

## 12.4 SAP AI Launchpad: grounding

### 12.4.1 Create/Update resource group to use grounding module

Resource groups segment workloads and manage resources for specific AI Core services.

To enable document grounding in SAP AI Core, your Resource Group (RG) must include a specific **label**. If you're creating a new RG, add this label during setup. 

•  In the **Workspaces** app, choose the **AI API connection**.

•  Open the **SAP AI Core Administration** app and choose **Resource Groups**.

•  The **Resource Groups** screen appears with a tile for each existing **resource group**.

•  Choose Create  to create reference details for a new resource group.

•  Complete the fields in the Create **Resource Group** dialog box.

![img](images/ai-core-orchestration-grounding-v2/img/image042.png)

• Enter a **resource group ID**.

**Note:** Ensure that the resource group ID is unique. If the ID is not unique and is currently in use, then the new resource group and its details will overwrite the existing resource group.

• Choose the **subaccount_id** label key and enter a value.

• Choose the **zone_id** label key and enter a value.

• Choose the **instance_id** label key and enter a value.

• Enter the **document-grounding** label key and enter the value true.

• If additional labels are required, enter their keys and corresponding values.

• Choose **Create** to create the **resource group**.

• The All Resource Groups screen appears and shows the **new resource group**.

### 12.4.2 Create generic secret

This step is required only if you are using external document repositories such as Amazon S3 or Microsoft SharePoint for grounding.

**Note:**

* If you do not want to use an external document repository, and instead plan to use chunks data then use Vector API and generate embeddings and store in vector database. In this scenario you can **SKIP** this step entirely.
* There are other options such as **SFTP** is also supported. But currently in the tutorial we are not covering it.

A Generic Secret securely stores credentials for your document repository in SAP AI Core. These secrets are later used while creating the knowledge base (data repository) using the Pipeline API.

**👉 Which one to create?**

Create the generic secret for SharePoint or S3 based on the document repository you plan to use for your grounding documents.

🔸 If you're using Microsoft SharePoint:

Follow the instructions to create a secret with the required base64-encoded SharePoint credentials.

🔸 If you're using Amazon S3:

Use the AWS CLI to configure your bucket and provide the base64-encoded credentials in the secret payload.

Proceed directly to creating collections using the Vector API if you're not working with S3 or SharePoint or SFTP.

#### **Generic secret for sharepoint (option-1)**

1. In the **Workspaces** app, choose the AI API connection.

2. If you want to add your secret at the resource group level, choose the resource group. Alternatively you can use the toggles in the header or dialog box, where you will be prompted to specify a resource group.

3. Open the **SAP AI Core Administration app** and choose **Generic Secrets**. The Generic Secrets screen appears with a tile for each existing secret.

4. Choose **Add** to enter reference details for a new secret.

5. Complete the fields in the Add Generic Secret dialog box as follows:

    - Switch between tenant-level secrets and resource-group-level secrets

    - If your secret is at the resource-group level: confirm the resource group. To change the resource group, choose  (Change Value). Enter a name for the secret. Secret names must comply with the following criteria:

        - Contain only lowercase alphanumeric characters, hyphens (-), or numbers

        - Do not start or end with a hyphen (-)

    ![img](images/ai-core-orchestration-grounding-v2/img/image_gen_sec.png)

    ![img](images/ai-core-orchestration-grounding-v2/img/image054.png)

    • Enter the secret in JSON format. For example:

   ```CODE
     {

     "type": "SFRUUA==",

     "description": "<description of generic secret>",

     "clientId": "<client id>",

     "authentication": "<AUTHENTICATION>",

     "tokenServiceURL": "<token service url>",

     "password": "<password>",

     "proxyType": "<PROXY>",

     "url": "<URL>",

     "tokenServiceURLType": "<TOKENSERVICE URL>",

     "user": "<user>",

     "clientSecret": "<client secret>",

     "scope": "SCOPE",

     "labels": [

     {

     "key": "ext.ai.sap.com/document-grounding",

     "value": "true"

     }

     ]

     }
   ```

#### **Generic secret for AWS S3 (option-2)**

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

![img](images/ai-core-orchestration-grounding-v2/img/image_gen_sec.png)

![img](images/ai-core-orchestration-grounding-v2/img/image078.png)

1. Click Add to save the secret.

### 12.4.3 Data Ingestion from Document Repositories via Pipeline API

Choose your data repository type and set up the integration.

In the tutorial, currently we are covering the document repositories:

* Microsoft Sharepoint
* AWS S3

This step covers, fetching documents from a supported data source(Sharepoint, S3, SFTP etc), preprocessing and creating chunks of those documents, and stores their semantic embeddings in the HANA Vector Store.

#### Create Pipeline

In this use case, we have added facility management emails as grounding documents, uploading them to the designated SharePoint folder. I’m attaching the sample email folder [sample_emails.zip] (img/sample_emails.zip) used in this scenario. For practice, you can also use these emails if needed.

To enable document grounding, the next step is to **create a Data Repository** in SAP Generative AI Hub using the secrets you configured earlier Step.

#### **Navigation Path**

In the **SAP AI Launchpad**:

1. Navigate to **Generative AI Hub** from the side menu.
2. Click on **Grounding Management**.
3. Click **Create** to open the *Create Data Repository* wizard.

#### 🔹 Option 1: Microsoft SharePoint Configuration

> 📸 _Refer to Screenshot: SharePoint Setup (see below)_

1. In the **Create Data Repository** form:
   - **Embedding Model**: Leave as default (`Text Embedding 3 Large`).
   - **Document Store Type**: Select `MSSharePoint`.
   - **Document Grounding Generic Secret**: Select the secret you created in **12.4.2**.
   - **Document Store Name**: Provide a name for your repository. For example:  
     ```
     Dev_blr3_document
     ```
   - **Include Paths**: Enter the SharePoint folder path that contains your documents to test grounding.  
     Example:
     ```
     SharedDocuments/Sample_docs/UA_test
     ```

2. Click **Create** to finalize the setup.

![img](images/ai-core-orchestration-grounding-v2/img/image079.png)

---

#### 🔹 Option 2: AWS S3 Configuration

> 📸 _Refer to Screenshot: S3 Setup (see below)_

1. In the **Create Data Repository** form:
   - **Embedding Model**: Leave as default (`Text Embedding 3 Large`).
   - **Document Store Type**: Select `S3`.
   - **Document Grounding Generic Secret**: Select the AWS secret you created in **12.4.2** (e.g., `aws-credentials-1`).

2. Once selected, you're ready to proceed. The required S3 bucket, region, and credentials are handled through the secret.

3. Click **Create** to finish.

![img](images/ai-core-orchestration-grounding-v2/img/image080.png)

---

> ✅ After completing this step, your knowledge base (data repository) will be linked to your document source. The documents will be embedded and made available for grounding in the chat experience.

### 12.4.4 Configure Grounding Module in Orchestration Workflow

Grounding is a crucial step in orchestration that ensures responses are enriched with relevant and accurate data from predefined sources. This section explains how grounding works in the AI Launchpad.

**Input Variables**

Input variables are parameters sent to the grounding service to facilitate data retrieval. These variables can be referenced in the template definition, allowing dynamic data incorporation based on user inputs.

**Output Variable**

The output variable holds the retrieved data from the grounding service. This data can then be utilized in the template definition to generate contextual and informed responses.

**Selected Sources**

You can specify the repositories from which the grounding module retrieves information. If no specific repositories are selected, grounding will include all available sources by default. Selecting relevant sources ensures precise and domain-specific data retrieval for improved orchestration outcomes.

![img](images/ai-core-orchestration-grounding-v2/img/image047.png)

**Templating**

Templating enables you to define structured prompts and system messages for the generative AI model. Using placeholders like {{?groundingRequest}} and {{?groundingOutput}}, you can dynamically customize inputs for grounding-based data retrieval. These placeholders must follow naming rules and can have default values for testing. If no default value is set, the workflow prompts for input during execution.

![img](images/ai-core-orchestration-grounding-v2/img/image048.png)

**Model configuration**

Model configuration allows you to select the AI model for your workflow. If no model is selected, the default model is used. You can specify additional parameters in JSON format, such as setting the n parameter to receive multiple responses. You can see which models are available within an orchestration deployment by selecting the deployment ID.

![img](images/ai-core-orchestration-grounding-v2/img/image049.png)

### 12.4.5 Run Orchestration with Prompt to Get Context-aware Response

**Orchestration Workflow**

After you have built your orchestration workflow, you can test it to generate output from your chosen model.

1. Navigate to the Orchestration Test Run section

2. click on **Run** to view the responses

![img](images/ai-core-orchestration-grounding-v2/img/image050.png)

You can also save the created orchestration for future use as shown in image

![img](images/ai-core-orchestration-grounding-v2/img/image_ail_resp.png)

## 12.5 Python SDK: the code, module by module

<!-- Kept as one table on purpose (9 Dec 2026, at Hitesh's request): one row per module, its code, and what it does. The rows are the pieces of the script in 12.6. When a later pass re-reads SAP's orchestration tutorials, add new facts as bullets in the matching row; do not expand the table back into one section per step. -->

Each row is one piece of the script in 12.6, in the order it runs. Rows 3, 4 and 13 are needed for any call; the others are optional modules, or grounding's one-time set-up.

<table>
<thead><tr><th style="width:110px;min-width:110px">Module</th><th style="width:400px;min-width:400px">Code</th><th style="width:250px;min-width:250px">Explanation</th></tr></thead>
<tbody>
<tr>
<td><b>1. Connect (set-up)</b></td>
<td><pre><code class="language-python"># pip install sap-ai-sdk-gen
from gen_ai_hub.proxy import get_proxy_client

proxy_client = get_proxy_client(&quot;gen-ai-hub&quot;)   # reads ~/.aicore/config.json
ai_core_client = proxy_client.ai_core_client
RESOURCE_GROUP = proxy_client.request_header[&quot;AI-Resource-Group&quot;]</code></pre></td>
<td><ul><li><code>sap-ai-sdk-gen</code> is the SAP Cloud SDK for AI (Python), generative package.</li><li>Put your AI Core service key values in <code>~/.aicore/config.json</code>: <code>AICORE_AUTH_URL</code>, <code>AICORE_CLIENT_ID</code>, <code>AICORE_CLIENT_SECRET</code>, <code>AICORE_BASE_URL</code>, <code>AICORE_RESOURCE_GROUP</code>. <code>AICORE_HOME</code> points to another folder.</li><li>No token step: the SDK gets the access token and sends it with every request.</li><li><code>ai_core_client</code> handles deployments, resource groups and secrets. SAP's code builds it with a <code>create_ai_core_client(credCF)</code> helper it never defines; the proxy client already holds one (Added by Claude).</li></ul></td>
</tr>
<tr>
<td><b>2. Orchestration deployment (optional)</b></td>
<td><pre><code class="language-python">import time
from ai_api_client_sdk.models.status import Status

cfg = ai_core_client.configuration.create(name=&quot;config-new-orchestration&quot;,
    scenario_id=&quot;orchestration&quot;, executable_id=&quot;orchestration&quot;)
dep = ai_core_client.deployment.create(configuration_id=cfg.id)
while ai_core_client.deployment.get(dep.id).status != Status.RUNNING:
    time.sleep(10)</code></pre></td>
<td><ul><li>Only if there is no orchestration deployment yet. Onboarding creates one in the <code>default</code> resource group.</li><li>Any other resource group, such as one for grounding, needs its own.</li><li>Scenario and executable are both <code>orchestration</code>; the configuration name is yours.</li><li>Call the service only once the deployment is <code>RUNNING</code>.</li></ul></td>
</tr>
<tr>
<td><b>3. Template (mandatory)</b></td>
<td><pre><code class="language-python">from gen_ai_hub.orchestration_v2.models.message import SystemMessage, UserMessage
from gen_ai_hub.orchestration_v2.models.template import Template

template = Template(template=[
    SystemMessage(content=&quot;You answer questions for Facility Solutions Company, &quot;
                          &quot;using only the emails given as context.&quot;),
    UserMessage(content=&quot;Request: {{ ?user_query }}\nContext: {{ ?grounding_response }}&quot;),
])</code></pre></td>
<td><ul><li>The templating module builds the prompt. It is mandatory.</li><li><code>SystemMessage</code> sets the assistant's role and task; <code>UserMessage</code> carries the input.</li><li><code>{{ ?user_query }}</code> is a placeholder, filled at run time from <code>placeholder_values</code>. <code>Template(defaults={...})</code> gives values for missing ones.</li><li><code>{{ ?grounding_response }}</code> is filled by grounding (row 12).</li><li>SAP's other two examples follow the same pattern: an HR summary of a CV, and the sentiment of a support request. <code>load_text_file("cv.txt")</code> from <code>gen_ai_hub.orchestration_v2.utils</code> reads their input files.</li></ul></td>
</tr>
<tr>
<td><b>4. Model (mandatory)</b></td>
<td><pre><code class="language-python">from gen_ai_hub.orchestration_v2.models.llm_model_details import LLMModelDetails
from gen_ai_hub.orchestration_v2.models.template import PromptTemplatingModuleConfig

llm = LLMModelDetails(name=&quot;gpt-4o&quot;, params={&quot;max_completion_tokens&quot;: 2048})
prompt_module = PromptTemplatingModuleConfig(prompt=template, model=llm)</code></pre></td>
<td><ul><li>Names the model and its parameters. Template and model together make the one mandatory module.</li><li>⚠️ SAP's enhance-responses tutorial writes <code>parameters=</code>. SDK 7.5.0 rejects it (<code>ValidationError: Extra inputs are not permitted</code>); the field is <code>params</code>.</li><li>Sent by default when you set nothing: version <code>latest</code>, timeout 600 seconds, 2 retries (from the request the SDK builds).</li></ul></td>
</tr>
<tr>
<td><b>5. Data masking (optional)</b></td>
<td><pre><code class="language-python">from gen_ai_hub.orchestration_v2.models.data_masking import (MaskingModuleConfig,
    MaskingProviderConfig, MaskingMethod, DPIStandardEntity, ProfileEntity)

masking = MaskingModuleConfig(masking_providers=[MaskingProviderConfig(
    method=MaskingMethod.ANONYMIZATION,
    entities=[DPIStandardEntity(type=e) for e in (ProfileEntity.PERSON,
              ProfileEntity.EMAIL, ProfileEntity.PHONE, ProfileEntity.ADDRESS)])])</code></pre></td>
<td><ul><li>Hides personal data before the prompt reaches the model.</li><li><strong>Anonymization</strong> replaces it for good (<code>MASKED_ENTITY</code>). <strong>Pseudonymization</strong> uses reversible tokens (<code>MASKED_ENTITY_ID</code>).</li><li>The provider is SAP Data Privacy Integration. SDK 7.5.0 has 12 entity types: person, org, university, location, email, phone, address, SAP internal and public IDs, URL, username and password, national ID.</li><li>Grounding's search query is not masked unless you set <code>mask_grounding_input</code> (off by default in SDK 7.5.0).</li></ul></td>
</tr>
<tr>
<td><b>6. Translation (optional)</b></td>
<td><pre><code class="language-python">from gen_ai_hub.orchestration_v2.models.translation import (TranslationModuleConfig,
    SAPDocumentTranslation, TranslationConfig)

translation = TranslationModuleConfig(
    output=SAPDocumentTranslation(config=TranslationConfig(
        source_language=&quot;en-US&quot;, target_language=&quot;de-DE&quot;)))</code></pre></td>
<td><ul><li>Translates the input before the model, the output after it, or both, with SAP's Document Translation service.</li><li>The target language is mandatory. Leave out the source and it is detected.</li><li>SAP's example translates both ways: add <code>input=SAPDocumentTranslation(config=TranslationConfig(source_language="de-DE", target_language="en-US"))</code>.</li></ul></td>
</tr>
<tr>
<td><b>7. Content filtering (optional)</b></td>
<td><pre><code class="language-python">from gen_ai_hub.orchestration_v2.models.content_filtering import (FilteringModuleConfig,
    InputFiltering, OutputFiltering)
from gen_ai_hub.orchestration_v2.models.content_filter import ContentFilter, ContentFilterProvider
from gen_ai_hub.orchestration_v2.models.azure_content_filter import AzureContentFilter, AzureThreshold
from gen_ai_hub.orchestration_v2.models.llama_guard_3_filter import LlamaGuard38bFilter

safe = AzureContentFilter(hate=AzureThreshold.ALLOW_SAFE, violence=AzureThreshold.ALLOW_SAFE,
                          self_harm=AzureThreshold.ALLOW_SAFE, sexual=AzureThreshold.ALLOW_SAFE)
filters = [ContentFilter(type=ContentFilterProvider.AZURE, config=safe),
           ContentFilter(type=ContentFilterProvider.LLAMA_GUARD_3_8B,
                         config=LlamaGuard38bFilter(hate=True))]
filtering = FilteringModuleConfig(input=InputFiltering(filters=filters),
                                  output=OutputFiltering(filters=filters))</code></pre></td>
<td><ul><li>Input filtering screens the prompt; output filtering screens the answer.</li><li><strong>Azure Content Safety:</strong> hate, sexual, violence and self-harm, each with a threshold: <code>ALLOW_SAFE</code> (strictest), <code>ALLOW_SAFE_LOW</code>, <code>ALLOW_SAFE_LOW_MEDIUM</code>, <code>ALLOW_ALL</code>.</li><li><strong>Llama Guard 3 8B:</strong> 14 categories, each switched on with <code>True</code>; here only <code>hate</code>.</li><li>Set the thresholds for your use case (SAP). SDK 7.5.0 also offers Granite Guardian.</li></ul></td>
</tr>
<tr>
<td><b>8. Grounding set-up 1: resource group</b></td>
<td><pre><code class="language-python">from ai_core_sdk.models.resource_group import Label

GROUNDING_LABEL = {&quot;key&quot;: &quot;ext.ai.sap.com/document-grounding&quot;, &quot;value&quot;: &quot;true&quot;}
ai_core_client.resource_groups.create(
    resource_group_id=RESOURCE_GROUP, labels=[Label(**GROUNDING_LABEL)])</code></pre></td>
<td><ul><li>Once only. Grounding works only in a resource group with this label set to <code>true</code>; existing groups without it won't work.</li><li>SAP's code catches the "already exists" error and carries on.</li><li>This group needs its own orchestration deployment (row 2).</li></ul></td>
</tr>
<tr>
<td><b>9. Grounding set-up 2: generic secret</b></td>
<td><pre><code class="language-python">import base64, requests

s3 = {&quot;url&quot;: &quot;&lt;url&gt;&quot;, &quot;access_key_id&quot;: &quot;&lt;key id&gt;&quot;, &quot;secret_access_key&quot;: &quot;&lt;secret key&gt;&quot;,
      &quot;bucket&quot;: &quot;&lt;bucket&gt;&quot;, &quot;region&quot;: &quot;&lt;region&gt;&quot;, &quot;host&quot;: &quot;&lt;host&gt;&quot;, &quot;username&quot;: &quot;&lt;user&gt;&quot;}
data = {k: base64.b64encode(v.encode()).decode()
        for k, v in {&quot;authentication&quot;: &quot;NoAuthentication&quot;, **s3}.items()}
secret = {&quot;name&quot;: &quot;&lt;secret name&gt;&quot;, &quot;data&quot;: data,
          &quot;labels&quot;: [GROUNDING_LABEL,
                     {&quot;key&quot;: &quot;ext.ai.sap.com/documentRepositoryType&quot;, &quot;value&quot;: &quot;S3&quot;}]}
requests.post(f&quot;{ai_core_client.base_url}/admin/secrets&quot;,
              headers=proxy_client.request_header, json=secret)</code></pre></td>
<td><ul><li>Once only. Stores the credentials of the document repository: Amazon S3 here, or Microsoft SharePoint (SFTP also works).</li><li>Skip it if you send your own chunks through the Vector API (12.7).</li><li>Values are base64-encoded, as in SAP's examples: <code>Tm9BdXRoZW50aWNhdGlvbg==</code> is <code>NoAuthentication</code>.</li><li>SharePoint needs <code>clientId</code>, <code>clientSecret</code>, <code>tokenServiceURL</code>, <code>user</code>, <code>password</code>, and the Microsoft Graph <code>url</code> and <code>scope</code>.</li><li>SAP's code uses <code>AI_API_URL</code> and <code>headers</code> without defining them. <code>ai_core_client.base_url</code> already ends in <code>/v2</code>, and <code>request_header</code> carries the token and the resource group (Added by Claude, checked in SDK 7.5.0).</li></ul></td>
</tr>
<tr>
<td><b>10. Grounding set-up 3: pipeline</b></td>
<td><pre><code class="language-python">from gen_ai_hub.document_grounding.client import PipelineAPIClient
from gen_ai_hub.document_grounding.models.pipeline import (S3PipelineCreateRequest,
    CommonConfiguration)

pipelines = PipelineAPIClient(proxy_client)
response = pipelines.create_pipeline(S3PipelineCreateRequest(
    configuration=CommonConfiguration(destination=&quot;&lt;secret name&gt;&quot;)))
print(pipelines.get_pipeline_status(response.pipelineId))</code></pre></td>
<td><ul><li>Once only. Fetches the documents, splits them into chunks, and stores their embeddings in the SAP HANA vector store.</li><li><code>destination</code> is the generic secret's name.</li><li>Check the status until the pipeline has finished.</li><li>SAP's documents are facility management emails.</li></ul></td>
</tr>
<tr>
<td><b>11. Grounding set-up 4: data repository ID</b></td>
<td><pre><code class="language-python">from gen_ai_hub.document_grounding.client import RetrievalAPIClient

for repo in RetrievalAPIClient(proxy_client).get_data_repositories().resources:
    print(repo.id, repo.type, repo.title)</code></pre></td>
<td><ul><li>The data repository is the knowledge base the pipeline (or the Vector API) created. Grounding needs its ID.</li><li>SAP's Python steps paste the ID in by hand. This lists the repositories instead (Added by Claude, checked in SDK 7.5.0).</li></ul></td>
</tr>
<tr>
<td><b>12. Grounding (optional)</b></td>
<td><pre><code class="language-python">from gen_ai_hub.orchestration_v2.models.document_grounding import (GroundingModuleConfig,
    GroundingType, DocumentGroundingConfig, DocumentGroundingFilter,
    DocumentGroundingPlaceholders, DataRepositoryType, GroundingSearchConfig)

grounding = GroundingModuleConfig(
    type=GroundingType.DOCUMENT_GROUNDING_SERVICE.value,
    config=DocumentGroundingConfig(
        filters=[DocumentGroundingFilter(id=&quot;vector&quot;,
            data_repositories=[&quot;&lt;data repository ID&gt;&quot;],
            data_repository_type=DataRepositoryType.VECTOR.value,
            search_config=GroundingSearchConfig(max_chunk_count=20))],
        placeholders=DocumentGroundingPlaceholders(
            input=[&quot;user_query&quot;], output=&quot;grounding_response&quot;)))</code></pre></td>
<td><ul><li>Searches the data repository with the question, and puts the best chunks into the prompt.</li><li><code>input</code>: the placeholder whose value is searched for. <code>output</code>: the placeholder that receives the chunks. The template uses both (row 3).</li><li><code>max_chunk_count</code> caps how many chunks come back.</li></ul></td>
</tr>
<tr>
<td><b>13. Combine</b></td>
<td><pre><code class="language-python">from gen_ai_hub.orchestration_v2.models.config import ModuleConfig, OrchestrationConfig

config = OrchestrationConfig(modules=ModuleConfig(
    prompt_templating=prompt_module, grounding=grounding,
    masking=masking, translation=translation, filtering=filtering))</code></pre></td>
<td><ul><li>One configuration holds every module. Only <code>prompt_templating</code> is required.</li><li>Leave a module out by leaving out its argument.</li></ul></td>
</tr>
<tr>
<td><b>14. Run and read the answer</b></td>
<td><pre><code class="language-python">from gen_ai_hub.orchestration_v2.service import OrchestrationService

service = OrchestrationService(proxy_client=proxy_client, config=config)
result = service.run(placeholder_values={&quot;user_query&quot;: &quot;Is there any complaint?&quot;})
print(result.final_result.choices[0].message.content)</code></pre></td>
<td><ul><li><code>placeholder_values</code> fills the template's placeholders for this call.</li><li>The configuration can also go with each call: <code>OrchestrationService().run(config=config, placeholder_values=...)</code>, as SAP's enhance-responses tutorial does.</li><li>⚠️ Pass the arguments by name. SAP's grounding tutorial writes <code>OrchestrationService(proxy_client)</code>, but the first argument is <code>api_url</code>.</li><li><code>final_result</code> is the answer. <code>intermediate_results</code> holds each module's output (grounding, templating, translation, masking, filtering): use it to see which chunks were found or what was masked.</li></ul></td>
</tr>
</tbody>
</table>

## 12.6 Python SDK: one script with every module

```python
# Orchestration V2 in one script: grounding, templating, model, data masking, translation, content filtering
# Needs: pip install sap-ai-sdk-gen, and your AI Core service key in ~/.aicore/config.json
import base64
import requests
from ai_core_sdk.models.resource_group import Label
from gen_ai_hub.proxy import get_proxy_client
from gen_ai_hub.document_grounding.client import PipelineAPIClient, RetrievalAPIClient
from gen_ai_hub.document_grounding.models.pipeline import S3PipelineCreateRequest, CommonConfiguration
from gen_ai_hub.orchestration_v2.service import OrchestrationService
from gen_ai_hub.orchestration_v2.models.config import ModuleConfig, OrchestrationConfig
from gen_ai_hub.orchestration_v2.models.message import SystemMessage, UserMessage
from gen_ai_hub.orchestration_v2.models.template import Template, PromptTemplatingModuleConfig
from gen_ai_hub.orchestration_v2.models.llm_model_details import LLMModelDetails
from gen_ai_hub.orchestration_v2.models.document_grounding import (
    GroundingModuleConfig, GroundingType, DocumentGroundingConfig, DocumentGroundingFilter,
    DocumentGroundingPlaceholders, DataRepositoryType, GroundingSearchConfig)
from gen_ai_hub.orchestration_v2.models.data_masking import (
    MaskingModuleConfig, MaskingProviderConfig, MaskingMethod, DPIStandardEntity, ProfileEntity)
from gen_ai_hub.orchestration_v2.models.translation import (
    TranslationModuleConfig, SAPDocumentTranslation, TranslationConfig)
from gen_ai_hub.orchestration_v2.models.content_filtering import (
    FilteringModuleConfig, InputFiltering, OutputFiltering)
from gen_ai_hub.orchestration_v2.models.content_filter import ContentFilter, ContentFilterProvider
from gen_ai_hub.orchestration_v2.models.azure_content_filter import AzureContentFilter, AzureThreshold
from gen_ai_hub.orchestration_v2.models.llama_guard_3_filter import LlamaGuard38bFilter

# 0. Connect. The resource group comes from AICORE_RESOURCE_GROUP or config.json
proxy_client = get_proxy_client("gen-ai-hub")
ai_core_client = proxy_client.ai_core_client
RESOURCE_GROUP = proxy_client.request_header["AI-Resource-Group"]
GROUNDING_LABEL = {"key": "ext.ai.sap.com/document-grounding", "value": "true"}


# 1. Once only: label the resource group, store the S3 secret, start the pipeline
def set_up_grounding(secret_name, s3):
    """s3: url, access_key_id, secret_access_key, bucket, region, host, username."""
    try:
        ai_core_client.resource_groups.create(
            resource_group_id=RESOURCE_GROUP, labels=[Label(**GROUNDING_LABEL)])
    except Exception as e:
        if "already exists" not in str(e):
            raise
    data = {k: base64.b64encode(v.encode()).decode()
            for k, v in {"authentication": "NoAuthentication", **s3}.items()}
    secret = {"name": secret_name, "data": data,
              "labels": [GROUNDING_LABEL,
                         {"key": "ext.ai.sap.com/documentRepositoryType", "value": "S3"}]}
    r = requests.post(f"{ai_core_client.base_url}/admin/secrets",
                      headers=proxy_client.request_header, json=secret)
    r.raise_for_status()
    pipelines = PipelineAPIClient(proxy_client)
    request = S3PipelineCreateRequest(configuration=CommonConfiguration(destination=secret_name))
    return pipelines.create_pipeline(request).pipelineId


def list_repositories():
    """Data repositories in this resource group: pick the ID for DATA_REPOSITORY_ID."""
    for repo in RetrievalAPIClient(proxy_client).get_data_repositories().resources:
        print(repo.id, repo.type, repo.title)


# 2. The modules
DATA_REPOSITORY_ID = "<data repository ID>"

grounding = GroundingModuleConfig(
    type=GroundingType.DOCUMENT_GROUNDING_SERVICE.value,
    config=DocumentGroundingConfig(
        filters=[DocumentGroundingFilter(
            id="vector",
            data_repositories=[DATA_REPOSITORY_ID],
            data_repository_type=DataRepositoryType.VECTOR.value,
            search_config=GroundingSearchConfig(max_chunk_count=20))],
        placeholders=DocumentGroundingPlaceholders(
            input=["user_query"], output="grounding_response")))

template = Template(template=[
    SystemMessage(content="You answer questions for Facility Solutions Company, "
                          "using only the emails given as context."),
    UserMessage(content="Request: {{ ?user_query }}\nContext: {{ ?grounding_response }}"),
])
llm = LLMModelDetails(name="gpt-4o", params={"max_completion_tokens": 2048})
prompt_module = PromptTemplatingModuleConfig(prompt=template, model=llm)

masking = MaskingModuleConfig(masking_providers=[MaskingProviderConfig(
    method=MaskingMethod.ANONYMIZATION,
    entities=[DPIStandardEntity(type=e) for e in (
        ProfileEntity.PERSON, ProfileEntity.EMAIL, ProfileEntity.PHONE, ProfileEntity.ADDRESS)])])

translation = TranslationModuleConfig(
    output=SAPDocumentTranslation(config=TranslationConfig(
        source_language="en-US", target_language="de-DE")))

safe = AzureContentFilter(hate=AzureThreshold.ALLOW_SAFE, violence=AzureThreshold.ALLOW_SAFE,
                          self_harm=AzureThreshold.ALLOW_SAFE, sexual=AzureThreshold.ALLOW_SAFE)
filters = [ContentFilter(type=ContentFilterProvider.AZURE, config=safe),
           ContentFilter(type=ContentFilterProvider.LLAMA_GUARD_3_8B,
                         config=LlamaGuard38bFilter(hate=True))]
filtering = FilteringModuleConfig(input=InputFiltering(filters=filters),
                                  output=OutputFiltering(filters=filters))

# 3. Combine and run
config = OrchestrationConfig(modules=ModuleConfig(
    prompt_templating=prompt_module, grounding=grounding,
    masking=masking, translation=translation, filtering=filtering))

service = OrchestrationService(proxy_client=proxy_client, config=config)
result = service.run(placeholder_values={"user_query": "Is there any complaint?"})
print(result.final_result.choices[0].message.content)
```

✅ *Verified: run from start to finish with sap-ai-sdk-gen 7.5.0 against stand-ins for SAP AI Core, with no network (details at the end).*

- **Once only:** call `set_up_grounding("<secret name>", s3)`, wait for the pipeline to finish, then `list_repositories()`, and paste the ID into `DATA_REPOSITORY_ID`.
- **Every call:** steps 2 and 3 build the configuration and run it. The answer comes back in German, from the output translation.
- **Use the grounding resource group** in `config.json` (`AICORE_RESOURCE_GROUP`). It needs the label and its own running orchestration deployment (12.5, rows 2 and 8).
- **Drop a module** by deleting its argument in `ModuleConfig`. Only `prompt_templating` is required.

> [!WARNING]
> **⚠️ Three things in SAP's own Python code that fail as written**
> - `LLMModelDetails(..., parameters=...)` raises a `ValidationError` in SDK 7.5.0: the field is `params`.
> - `OrchestrationService(proxy_client)` passes the client as `api_url`, the first argument. Pass `proxy_client=` by name.
> - `ai_core_client`, `credCF`, `AI_API_URL` and `headers` are used but never defined. The script gets all of them from `get_proxy_client()`.

## 12.7 Steps SAP shows only with Bruno

SAP's grounding tutorial has four more steps in its Bruno part only. What each does:

- **Data ingestion of chunks via the Vector API.** Instead of a pipeline, send your own chunks.
  - Create a collection; its metadata is an optional list of key-value pairs. The only embedding model supported then was `text-embedding-ada-002-v2`.
  - Create documents in it: chunks with metadata. Check the collection's creation status, the collection and its documents to confirm.
- **Get the data repository ID.** It identifies the knowledge base created by the Pipeline API or the Vector API, and retrieval and orchestration need it (12.5, row 11).
- **Retrieval search without orchestration.** Send a query and data repository IDs, with no model call, and read the chunks returned. Useful for debugging retrieval quality before plugging it into orchestration.
- **Get or create the orchestration deployment.** Before inference, make sure a deployment with scenario `orchestration` is `RUNNING` (12.5, row 2).
- *Added by Claude:* the Python SDK has clients for the first three: `VectorAPIClient` (`create_collection`, `create_documents`, `get_collection_creation_status`) and `RetrievalAPIClient` (`get_data_repositories`, `search`), checked in sap-ai-sdk-gen 7.5.0. Not run against SAP.

## 12.8 Conclusion

Once the orchestration completes, you can observe that the output is now more refined, with sensitive information masked and inappropriate content filtered. This demonstrates the power of modules like data masking and content filtering to enhance privacy and ensure response quality.  

While this tutorial used a sentiment analysis use case, the same principles can be applied to other use cases. You can customize the Data Masking and Content Filtering settings based on your specific requirements to handle sensitive or categorized data effectively.  

By incorporating these optional modules, you can tailor your Response to meet organizational data security policies and ensure safe, reliable responses for diverse scenarios.

Adding Grounding significantly enhances the model's ability to provide Accurate and Context-specific responses. Without Grounding, the model generates generic replies, while with grounding, it retrieves precise information from the uploaded document.

## How this chapter was checked

- **Merged on 9 Dec 2026, at your request,** from three SAP tutorials (AC005, AC007, AC009), which were chapters 12, 13 and 14.
  - Their SAP AI Launchpad steps are kept word for word. Only section numbers, references between the three tutorials, a "Step 5" reference and one wrong link label (translation) were changed.
  - One *You will learn* and one *Prerequisites* list are kept. The three lists were the same.
- **Left out at your request:** the JavaScript SDK and Bruno parts of all three. The four Bruno-only grounding steps are summarised in 12.7.
- **Python, at your request:** SAP's step-by-step Python parts are replaced by the table (12.5) and one script (12.6). The code is SAP's, with the three fixes in the warning in 12.6.
- **Run:** sap-ai-sdk-gen 7.5.0 (with sap-ai-sdk-core 3.5.0) installed in a throwaway folder, Python 3.13.
  - Every class and argument in 12.5 and 12.6 was checked against the installed SDK.
  - The 14 rows of 12.5, in order, and the script in 12.6 ran from start to finish against stand-ins: fake credentials, and no network.
  - Checked in the requests the SDK built: all five modules were in one orchestration request; the resource group label, the base64 S3 secret and the S3 pipeline request were built as shown.
- **Not run:** nothing called SAP AI Core or a model, so no real answer was checked. The Launchpad steps were not repeated.

## Sources

- SAP Developer Center, *Consumption of GenAI models Using Orchestration(V2) service - A Beginner's Guide*: https://developers.sap.com/tutorials/ai-core-orchestration-consumption-v2 (AC005)
- SAP Developer Center, *Leveraging Orchestration(V2) Capabilities to Enhance Responses*: https://developers.sap.com/tutorials/ai-core-orchestration-consumption-opt-v2 (AC007)
- SAP Developer Center, *Orchestration(V2) with Grounding Capabilities in SAP AI Core*: https://developers.sap.com/tutorials/ai-core-orchestration-grounding-v2 (AC009)
- SAP Cloud SDK for AI (Python), `sap-ai-sdk-gen` 7.5.0: the installed package, inspected (https://pypi.org/project/sap-ai-sdk-gen/)

Previous: [Tutorial: Prompt LLMs in the generative AI hub in SAP AI Core & Launchpad](tutorial-ai-core-generative-ai.md) · Next: [Tutorial: Leveraging Prompt Registry for Seamless Orchestration](tutorial-ai-core-genaihub-prompt-registry.md)
