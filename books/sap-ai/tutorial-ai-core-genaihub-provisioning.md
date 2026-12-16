# Tutorial: Set up Generative AI Hub in SAP AI Core

*Set up Generative AI Hub in SAP AI Core.*

> [!TIP]
> **🧪 Do it hands-on in MyBTP**
> - [Set up Generative AI Hub in SAP AI Core](https://kiaanwankhede.github.io/MyBTP/#/practice/item/ai-core-genaihub-provisioning): this SAP tutorial as a guided practice, with a check at each step
> - MyBTP is a clickable imitation of the SAP screens: the data, models and SDKs are stand-ins, so results differ from a real SAP AI Core.

## Prerequisites
- A BTP global account
If you are an SAP Developer or SAP employee, please refer to the following links ( **for internal SAP stakeholders only** ) - 
[How to create a BTP Account (internal)](https://me.sap.com/notes/3493139)
[SAP AI Core](https://help.sap.com/docs/sap-ai-core?version=INTERNAL&locale=en-US&state=PRODUCTION)
If you are an external developer or a customer or a partner kindly refer to this [tutorial](https://developers.sap.com/tutorials/btp-cockpit-entitlements.html)
- A BTP global account, For more details, refer to: [BTP global account](https://statics.teams.cdn.office.net/evergreen-assets/safelinks/1/atp-safelinks.html)
- To continue this tutorial, you should have a BTP subaccount

## You will learn
- How to setup SAP AI Core to get started with Generative AI Hub.
- How to get  your Orchestration URL 

<!-- SAP's pre-read removed on purpose (9 Dec 2026, at Hitesh's request). When a later pass re-reads SAP's tutorial, do not add it back. -->

> SAP's pre-read is left out at your request.

## 9.1 Add SAP AI Core Entitlements to your subaccount

Entitlements and quota are managed at the global account and directory levels, distributed to directories and subaccounts, and consumed by the subaccounts. See also [Entitlements and Quotas](https://help.sap.com/viewer/65de2977205c403bbc107264b8eccf4b/Cloud/en-US/00aa2c23479d42568b18882b1ca90d79.html).

- **Entitlements** are your right to provision and consume a resource. They refer to what you’re entitled to use (for example, which services and service plans).

- **Quota** is the numeric quantity that defines the maximum allowed consumption of that resource. In other words, how much of a service plan you’re entitled to use.

Open the SAP BTP cockpit, access your global account and go to your subaccount.

![BTP Cockpit](images/ai-core-genaihub-provisioning/img/btpcockpit.png)

Check the entitlements for your subaccount by clicking `Entitlements` and searching for SAP AI Core.

Your current SAP AI Core entitlements will be shown. In this screenshot, you can find only standard plan is available

![Check Entitlements](images/ai-core-genaihub-provisioning/img/checkentitlements.png)

Click `Configure Entitlements` > `Add Service Plans`.

![Set SAP AI Core as an entitlement](images/ai-core-genaihub-provisioning/img/configureentitlements.png)
![Set SAP AI Core as an entitlement](images/ai-core-genaihub-provisioning/img/addserviceplan.png)

Select SAP AI Core and the `extended` service plan.

![Set SAP AI Core as an entitlement](images/ai-core-genaihub-provisioning/img/select_aicore_extended_plan.png)

Save your new entitlement.

![Save](images/ai-core-genaihub-provisioning/img/save_aicore_extended_entitlement.png)

## 9.2 Run the booster for SAP AI Core

Choose `Boosters` from the navigation pane. Find and choose the booster for `SAP AI Core` from the selection. 

![Locate the SAP AI Core booster](images/ai-core-genaihub-provisioning/img/boostercore.png)

The booster tile contains information about SAP AI Core.  Click `Start` when you are ready. 

When you start a booster, a wizard opens up which guides you through the required steps.

![Start the booster](images/ai-core-genaihub-provisioning/img/coreboosterstart.png)

Choose the scenario `Select Subaccount` and click `Next`

![Choose Scenario select subaccount](images/ai-core-genaihub-provisioning/img/aicore_booster_select_scenario.png)

In the Configure Subaccount, select `extended` plan and your subaccount in which you want to provision SAP AI Core and click `Next`.

**Note:**

If you are SAP employee select the plan `sap-internal` instead of `extended`

![configure entitlements and subaccount](images/ai-core-genaihub-provisioning/img/aicore_booster_configure_subaccount.png)

Review your configuration and click `Finish`.

![review configuration](images/ai-core-genaihub-provisioning/img/aicore_booster_review_selections.png)

![booster execution inprogess](images/ai-core-genaihub-provisioning/img/aicore_create_instance_inprogress.png)

After the execution completes, follow the steps shown to navigate to your subaccount.

![booster execution success](images/ai-core-genaihub-provisioning/img/aicore_booster_successful_execution.png)

## 9.3 View your instances and create your keys

In the subaccount section of SAP BTP Cockpit, choose `Services` from the left navigation menu and `Instances and subscriptions` from the page. 

![View instances and subscriptions](images/ai-core-genaihub-provisioning/img/instancesandsubscriptions.png)

To see the details of your new SAP AI Core extended plan instance, click the chevron on the entry.

To create the keys that you need to access your instance, click the three dots > `Create Service Key`.

![Create keys](images/ai-core-genaihub-provisioning/img/create_service_key.png)

Enter a `Key Name` of your choice and click `Create`.

![Create keys](images/ai-core-genaihub-provisioning/img/createkeys2.png)
![View new keys](images/ai-core-genaihub-provisioning/img/keys.png)

Once your keys have been created, you can view or download them at any time by locating the key and clicking the three dots and choosing from the available options.

![Locate the keys in SAP AI Cockpit](images/ai-core-genaihub-provisioning/img/viewkeys.png)

## 9.4 Get Started with Orchestration

As part of the SAP AI Core onboarding process, an `orchestration deployment` is automatically created in the `default resource group`.

This means you can start using orchestration in the Generative AI Hub right away—no need to create a separate deployment.

### Retrieve Orchestration URL

Get Auth Token:

> **Note:**  Refer to the fields such as `url`, `clientid`, `clientsecret`, and `AI_API_URL` in your SAP AI Core service key, and replace the corresponding placeholder values in the curl requests below.

```
curl --request POST \
  --url <replace with the url field from your SAP AI Core service key>/oauth/token \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data grant_type=client_credentials \
  --data 'client_id=<replace with the clientid from your service key>' \
  --data 'client_secret=<replace with the clientsecret from your service key>'
```

From the response, note the value of the `access_token`. You’ll use this token in the next step to `retrieve your deployments` using the following example curl request:

```
curl --request GET \
  --url <replace with the AI_API_URL from your SAP AI Core service key>/v2/lm/deployments \
  --header 'AI-Resource-Group: default' \
  --header 'Authorization: Bearer <replace with the access_token from get token response>'
```

In the response, search for the deployment where the `configurationName is defaultOrchestrationConfig`, and note the `deploymentUrl` associated with this deployment. The `deploymentUrl` is your `orchestration Url`.

![Get Orchestration Deployment response](images/ai-core-genaihub-provisioning/img/aicore_get_orchestration_deployment.png)

Once you have the `Orchestration Url` you can proceed to the [Orchestration Tutorial](https://developers.sap.com/tutorials/ai-core-orchestration-consumption.html) to learn `how to consume generative AI models using the orchestration capabilities available in the Generative AI Hub`.

Previous: [Tutorial: Use Boosters for Use of SAP AI Core and SAP AI Launchpad](tutorial-ai-core-launchpad-provisioning.md) · Next: [Tutorial: Prompt LLMs in the generative AI hub in SAP AI Core & Launchpad](tutorial-ai-core-generative-ai.md)
