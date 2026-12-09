# Tutorial: Inference Observability & Feedback Workflow in SAP AI Core

*In this tutorial, you will learn how to execute AI inferences and leverage Inference Observability in SAP AI Core to track, analyze, and improve model responses using feedback and labeling mechanisms.*

<!-- Bruno steps removed on purpose (9 Dec 2026, at Hitesh's request). When a later pass re-reads SAP's tutorial, do not add them back. -->

> **How this chapter is laid out:** the pre-read, what must be in place (21.1) and cleanup (21.2). SAP does every hands-on step of this tutorial in Bruno: run an inference with observability turned on, retrieve inferences, add and retrieve feedback, and add labels. Those steps are left out at your request.

## You will learn

- What inference observability records, and what must be in place first: a deployment, an S3 object store and a persistence mode
- What the cleanup API deletes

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
6. An **Extended** SAP AI Core service plan is required, as the Generative AI Hub is not available in the Free or Standard plans. For more details, refer to 
[SAP AI Core Service Plans](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/service-plans?version=CLOUD)

## Pre-Read

In real-world AI applications, executing a model is only the first step. Once deployed, it becomes essential to monitor how the model behaves with actual user inputs, identify issues, and continuously improve the system.

Inference Observability in SAP AI Core provides this capability by recording inference requests, responses, metadata, and feedback for later analysis.

This feature works with both:

    - Orchestration services
    - Foundation model deployments

By enabling observability, AI systems move from being black-box models to transparent and trackable systems.

**Note:** Inference data is recorded only when explicitly enabled using observability headers in the request. 

## 21.1 Initial Setup Overview

Before working with inference observability, certain foundational components must be in place.

**Setup & Authentication**

You must first authenticate your API requests using an access token generated from your SAP AI Core service key. This ensures all subsequent API calls are securely authorized.

**Resource & Deployment Setup**

Inference execution requires an active deployment. You can use either:

    - An orchestration service
    - A foundation model deployment

This deployment acts as the endpoint where inference requests are sent and processed.

**Object Store (S3) Setup**

To store complete inference data (request, response, and feedback), an **Amazon S3 object store** must be configured.

    - Required when using **full persistence mode**
    - Not required if storing **metadata only**

**Important:** Only **S3 object stores** are supported by inference observability

## 21.2 Cleanup (Optional)

Cleanup is performed using the delete inference API, where you can specify filters such as time range and labels.

> **Important:** Only metadata is deleted. Request, response, and feedback stored in the object store (S3) are not removed.

Previous: [Tutorial: Custom Evaluation for Generative AI: quickstart, custom metrics and grounding](tutorial-ai-core-genaihub-evaluation.md) · Next: [Tutorial: Prompt optimization](tutorial-ai-core-genaihub-prompt-optimization.md)
