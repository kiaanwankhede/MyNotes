# Tutorial: Set Up Tools to Connect With and Operate SAP AI Core

*Use SAP AI Launchpad to connect with SAP AI Core.*

## Prerequisites
- A BTP global account
If you are an SAP Developer or SAP employee, please refer to the following links ( **for internal SAP stakeholders only** ) - 
[How to create a BTP Account (internal)](https://me.sap.com/notes/3493139)
[SAP AI Core](https://help.sap.com/docs/sap-ai-core?version=INTERNAL&locale=en-US&state=PRODUCTION)
If you are an external developer or a customer or a partner kindly refer to this [tutorial](https://developers.sap.com/tutorials/btp-cockpit-entitlements.html)
- You have created an SAP AI Core instance.

## You will learn
- How to create a connection between SAP AI Core and SAP AI Launchpad
- How to explore SAP AI Launchpad for SAP AI Core

## Intro
Get your SAP AI Core keys (8.1), then connect with SAP AI Launchpad (8.2). Other ways to connect are listed in 8.3.

---

## 8.1 Get your SAP AI Core keys

Using your SAP Business Technology Platform (BTP), to generate keys for the SAP AI Core instance, using [Provision SAP AI Core](https://help.sap.com/docs/AI_CORE/2d6c5984063c40a59eda62f4a9135bee/38c4599432d74c1d94e70f7c955a717d.html)

The following is a set of keys for **example reference only**. Please generate keys for your own SAP AI Core instance.

```JSON
{
  "clientid": "ss-2222-aaa-4444-888-8555!bbb|aicore!bbb",
  "appname": "2222-aaa-4444-888-8555!bbb|aicore!bbb",
  "identityzone": "tutorial",
  "identityzoneid": "11111-dddd-444-888-888888",
  "clientsecret": "qwertyuiop",
  "serviceurls": {
  "AI_API_URL": "https://api.ai.prod.us-east-1.aws.ml.hana.ondemand.com"
  },
  "url": "https://tutorial.authentication.us10.hana.ondemand.com"
}
```

---

## 8.2 SAP AI Launchpad

### 8.2.1 Get SAP AI Launchpad

Subscribe to SAP AI Launchpad on your SAP BTP Cockpit, and add **SAP AI Launchpad** to the **Entitlements** of your subaccount.

Access the app through your SAP BTP Cockpit.

![image](images/ai-core-setup/img/ail/launch.png)

### 8.2.2 Set up SAP AI Launchpad for usage with SAP AI Core

Click on the **Workspaces** app. Click **Add** to create connection to your SAP AI Core instance.

![image](images/ai-core-setup/img/ail/add.png)

Enter the name `my-ai-core` for the connection . Fill other details from your SAP AI Core service key as marked in the image.

> **INFORMATION** If you find that a connection already exists in your SAP AI Launchpad then you may add your connection under a different name. You may add any number of connections to SAP AI Core instances in your SAP AI Launchpad (this may not be case if you are using Free Tier).

![image](images/ai-core-setup/img/ail/key.png)

### 8.2.3 Connect with SAP AI Core

Click on `my-ai-core` under the **Workspaces** app. You will observe the connection name on the header. You can find new apps on the side navigation bar, like **SAP AI Core Administration** and **ML Operations**.

![image](images/ai-core-setup/img/ail/connection.png)

Select `default` from the **Resource Groups** Pane. Again this selection is updated in the header.

![image](images/ai-core-setup/img/ail/connection2.png)

The screenshots above show the menu closed, and without **Generative AI Hub**. Here is the full left menu with every group open:

![SAP AI Launchpad left menu, all groups open. The menu scrolls, so this joins two class screenshots (Lectures 13 and 15).](images/launchpad-left-menu.png)

### 8.2.4 Perform an action in SAP AI Core

Click on **Scenarios** in the **ML Operations** app. The term Scenario refers to a use case. You may not have any scenario listed. You will learn how to add workflows (AI pipelines) to SAP AI Core in future tutorials, which can then be used to create scenarios.

![image](images/ai-core-setup/img/ail/scn.png)

### 8.2.5 Discover SAP AI Launchpad nuances

If you are don't have apps (like **SAP AI Core Administration** and **ML Operations**) on the navigations pane, please check that you are assigned the required role collections in the SAP BTP Cockpit for SAP AI Launchpad.

If you have assigned the roles and the sections are still not visible then please clear your browser cache and relaunch.

> **INFORMATION**: **New role collections** introduced in new releases of SAP AI Launchpad are not auto-assigned to existing users. The administrator of your SAP BTP Cockpit must ensure that the  correct users are assigned new roles. New role collections and other feature releases can be found in [Release Notes for SAP AI Launchpad](https://help.sap.com/doc/43b304f99a8145809c78f292bfc0bc58/Cloud/en-US/98bf747111574187a7c76f8ced51cfeb.html?sel1=SAP%20AI%20Launchpad).

---

## 8.3 Other ways to connect

The same keys also work from code or a REST client:

- **Python:** `pip install ai-core-sdk` (or the generic `ai-api-client-sdk`), then connect with `base_url` = `AI_API_URL` + `/v2`, `auth_url` = `url` + `/oauth/token`, `clientid` and `clientsecret`.
- **Postman (or any REST client):** import the [SAP AI Core API](https://api.sap.com/api/AI_CORE_API/overview), get a client-credentials token from `url` + `/oauth/token`, and call `AI_API_URL` + `/v2`.

---

## 8.4 The SAP AI Core help page

For support, look at the [Troubleshooting Guide for SAP AI Core](https://help.sap.com/docs/AI_CORE/2d6c5984063c40a59eda62f4a9135bee/3da90ba77bcb401496028d8bd6e819dd.html?locale=en-US). If this does not help resolve your issue, please raise a ticket.

Previous: [Hands-on: RAG and document grounding with the generative AI hub](tutorial-rag-grounding-genai-hub.md) · Next: [Tutorial: Use Boosters for Use of SAP AI Core and SAP AI Launchpad](tutorial-ai-core-launchpad-provisioning.md)
