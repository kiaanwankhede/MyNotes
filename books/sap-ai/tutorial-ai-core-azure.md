# Tutorial: Setup Azure Data Bucket with AI Core

*Set up azure bucket (Azure Blob Storage) with SAP AI Core.*

> [!TIP]
> **🧪 Do it hands-on in MyBTP**
> - [Setup Azure Data Bucket with AI Core](https://kiaanwankhede.github.io/MyBTP/#/practice/item/ai-core-azure): this SAP tutorial as a guided practice, with a check at each step
> - MyBTP is a clickable imitation of the SAP screens: the data, models and SDKs are stand-ins, so results differ from a real SAP AI Core.

## Prerequisites
- A BTP global account
If you are an SAP Developer or SAP employee, please refer to the following links ( **for internal SAP stakeholders only** ) - 
[How to create a BTP Account (internal)](https://me.sap.com/notes/3493139)
[SAP AI Core](https://help.sap.com/docs/sap-ai-core?version=INTERNAL&locale=en-US&state=PRODUCTION)
If you are an external developer or a customer or a partner kindly refer to this [tutorial](https://developers.sap.com/tutorials/btp-cockpit-entitlements.html)
- An existing Azure account with Admin access to create and use Azure Data store.
- TODO establish the setup prerequisites for SAP AI Core 
![image](images/ai-core-azure/img/azure-dashboard.png)

>**IMPORTANT** Before you start this tutorial with SAP AI Launchpad, it is recommended that you should set up at least one other tool, either Postman or Python (SAP AI Core SDK) because some steps of this tutorial cannot be performed with SAP AI Launchpad.

## You will learn
- About Azure data store
- To setup Azure for use with AI core
- Setup Azure data buckets for use with AI Core.

 ## Intro
**What is Azure Data Store?**

Azure Data Store refers to a collection of data storage solutions offered by Microsoft Azure, including Azure Blob Storage, Azure Data Lake Storage, Azure Queue Storage, and Azure Table Storage. These solutions provide scalable, highly available, and secure data storage options for a variety of use cases, such as big data analytics, `NoSQL` databases, content delivery, and message queuing.

## 39.1 System Setup
For Detailed docs refer : [AI Core Setup](https://developers.sap.com/tutorials/ai-core-setup.html)

- Downloading `config` for Postman

Go to [AI core API](https://api.sap.com/api/AI_CORE_API/overview) and download the JSON File.

![image](images/ai-core-azure/img/download-json.png)

- Open Postman and in the Top right corner click on Import.

![image](images/ai-core-azure/img/create-collection.png)

- Under file click on Choose file and Select the Json that you just downloaded.

![image](images/ai-core-azure/img/import-json.png)

- Once the Import is done you will be able to see the Postman `config`.

![image](images/ai-core-azure/img/postman.png)

## 39.2 Creating Object store Secret

At Postman at AI core API Go to admin > Object store secret > create object store secret.
And set the following json as body
```Python
{
	"name": "default",
	"type": "azure",
	"pathPrefix": "<path prefix to be appended>",
	"data": {
		"CONTAINER_URI": "https://account_name.blob.core.windows.net/container_name",  
		"REGION": "<region-name>",                  
		"CLIENT_ID": "<azure-client-id>",         
		"CLIENT_SECRET": "<azure-client-secret>",  
		"STORAGE_ACCESS_KEY": "sas_token",          
		"TENANT_ID": "azure tenant id",             
		"SUBSCRIPTION_ID": "subscription id",      
	}
}
```

Once Its done click on Send

![image](images/ai-core-azure/img/postman-call.png)

Hence Your Object Store secret for Azure Data buckets is created.

Previous: [Tutorial: Set Up the Metaflow Library for SAP AI Core](tutorial-ai-core-metaflow-setup.md) · Next: [Tutorial: Configure Your SAP S/4HANA System for ISLM](tutorial-abap-islm-setup-prepare.md)
