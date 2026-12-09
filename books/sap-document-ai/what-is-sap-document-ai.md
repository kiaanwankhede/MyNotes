# What SAP Document AI is: features, UIs and where it runs

*A service that turns piles of business documents into structured data. This chapter covers what it does, the three ways to use it, and the rules SAP attaches to its results and to your data.*

> [!NOTE]
> **📍 At a glance**
> - **You will learn:** what Document AI does, its three ways in (UIs and APIs) and which editions unlock them, its three features and the 2026 additions, why every result needs checking, and what data feedback collection shares with SAP.
> - **You will build:** a small Python lookup that answers "which UI and API does my edition give me?"
> - **Level:** 🟢 Basic. No Document AI knowledge needed.
> - **Time:** 15 minutes.
> - **Builds on:** SAP BTP [8.3](../sap-btp/btp-subaccount-walkthrough.md) (environments) and [8.11](../sap-btp/btp-subaccount-walkthrough.md) (multitenancy). For Python code against the service, see the hands-on in [chapter 4](tutorial-document-ai-python.md).

**After this chapter you can**

- Explain in two lines what SAP Document AI does.
- Name its three ways in, and which editions give each one.
- Say what extraction, enrichment and multitenancy mean here.
- Explain why results must be checked, and what data feedback collection shares with SAP.

## 1.1 What it does

- **SAP Document AI** reads business documents and returns their data in structured form.
- It is built for volume: large numbers of documents, with many kinds of content and structure.
- You upload a file. It extracts data across sections and layouts, however the document is organised.
- **Why companies use it** (SAP's list):
  - more documents processed, with fewer errors and less difficulty
  - stronger quality and compliance checks
  - less time per document
  - people freed for work that needs their expertise
- Its REST API used to be called *Document Information Extraction*. The hands-on in [4.1](tutorial-document-ai-python.md) shows where that old name still appears.
  - The BTP cockpit keeps it too. Since 7 Jul 2026 the Service Marketplace has one Document AI tile, named `sap-document-information-extraction`.

## 1.2 Three ways in: UIs, APIs and editions

| Way in | What it is | Editions (service plans) |
|---|---|---|
| **Basic UI and REST APIs** | The basic UI app, plus REST APIs for code | Base, embedded (charged in AI units), premium |
| **Workspace and OData V4 APIs** | The workspace app, plus OData V4 APIs for code | Embedded (charged in AI units), premium |
| **Joule Admin Center for Joule Work** | Document AI inside SAP-managed Joule | Embedded (charged in AI units) |

- **The edition decides the way in.** The base edition gets only the basic UI and REST APIs.
- **Only the embedded edition covers all three.** It is charged in AI units, SAP's shared currency for premium AI (see [SAP Joule 2.8](../sap-joule/joule-family.md)).
- The premium edition gives both apps, but not the Joule route.
- **What the Joule route does** (21 Oct 2026): it connects document sources to document grounding, applies retrieval metadata, and makes the documents available to your AI agents.
- **Also embedded only** (7 Oct 2026): integration with SAP S/4HANA Cloud Private Edition, for automated processing of incoming documents.
- The free plan and the trial plan also give only the basic UI and REST APIs ([chapter 2.4](service-plans-and-metering.md)).
- Each plan's BTP cockpit name, and what it is billed on: [chapter 2](service-plans-and-metering.md).

```python
WAYS_IN = {
    "basic UI + REST APIs":            {"base", "embedded", "premium"},
    "workspace + OData V4 APIs":       {"embedded", "premium"},
    "Joule Admin Center (Joule Work)": {"embedded"},
}

def ways_in(plan: str) -> list[str]:
    """Which UIs and APIs a Document AI edition gives you."""
    return [way for way, plans in WAYS_IN.items() if plan in plans]

for plan in ("base", "premium", "embedded"):
    print(f"{plan:9} -> {ways_in(plan)}")
```

```text
base      -> ['basic UI + REST APIs']
premium   -> ['basic UI + REST APIs', 'workspace + OData V4 APIs']
embedded  -> ['basic UI + REST APIs', 'workspace + OData V4 APIs', 'Joule Admin Center (Joule Work)']
```

✅ *Verified: run with Python 3.13; output as shown (details at the end).*

## 1.3 The three features

```mermaid
flowchart TD
    D["Business document"] --> X["Extraction<br/>values from every section"]
    X --> E["Enrichment (optional)<br/>match to your records, get their IDs"]
    E --> V{"Checked?"}
    V -- "yes" --> S["Your system"]
    V -- "no" --> P["A person corrects"]
    P --> S
```

- **Automate information extraction.** Documents go in; extraction results come out, for data found across sections and layouts.
- **Automate data enrichment.** The service matches a document to your own *enrichment data records*, using what it extracted.
  - It returns the **ID of the matching records**.
  - For example, the supplier named on an invoice can be matched to the supplier record you uploaded.
- **Multitenancy support.** Use Document AI inside tenant-aware (multitenant) apps.
  - Several consumers (tenants) share one compute unit.
  - SAP has a separate guide, *Run SAP Document AI in a Multitenant Application*. What multitenancy means on BTP: [SAP BTP 8.11](../sap-btp/btp-subaccount-walkthrough.md).
- SAP may keep improving these core features for the customer, including automation, transaction processing and machine learning.

**Added in 2026: generative AI in the workspace and OData V4 APIs** (SAP's *What's New*)

| Feature (since) | What it does |
|---|---|
| Model selection for schemas (4 May) | Pick the LLM a schema uses. The Model Service OData V4 API lists the models |
| Processing environment (27 May) | Per instance: *best-performing* (the highest-performing LLM) or *SAP-hosted* (SAP's managed infrastructure) |
| AI document type and schema (17 Jul) | Upload without choosing a type. Document AI picks the type and generates a schema |
| Schema Studio (17 Jul) | On a document, edit or swap its schema. Each edit is a new schema version; AI-generated schemas can be saved for reuse |
| Tools Service OData V4 API (17 Jul) | For apps and agents: classify documents, extract information, answer questions, summarize text |
| Reference Data (26 Oct) | Create, import and manage reference data (entities, attributes, records), in the workspace or by OData V4 API |

## 1.4 Always check the results

> [!WARNING]
> **SAP's own rule: validate before you use**
> - Validate extracted data before you use it in critical applications.
> - Results may not be error-free. This holds for standard and custom document types.
> - It holds for every extraction method: SAP's machine learning models, generative AI and templates.

- Quality depends on many factors. SAP collects them in its *Best Practices* pages.
- In code, the usual checks are confidence thresholds and sums. Both are shown in Python in [4.5](tutorial-document-ai-python.md).
- In the workspace, you set low, medium and high confidence ranges per schema version and per field (added during 2026).
  - SAP's colour ranges, and what to do with each: [3.4](concepts-and-document-types.md).
- **A model change changes results.** SAP warns that switching the processing environment changes the LLM, so the same documents can come out differently.

> [!IMPORTANT]
> **🏭 In production**
> - Treat an extraction as a proposal, not a posting. Put a review step between Document AI and any system that books money.
> - Start strict: send everything below your confidence threshold, or failing a check, to a person. Loosen the threshold only for fields that people rarely correct.
> - Keep the corrections. They show which fields and suppliers cause errors, and how much review you can safely drop.
> - Keep a fixed test set of documents, and run it again after any change of model or processing environment.
>
> *Added by Claude*

## 1.5 Data feedback collection

- **An opt-in feature.** Switch it on to let SAP use your **confirmed** documents to improve Document AI.
- **What SAP uses:** the identity and position of the document-specific fields, as a feedback signal.
- **Why:** to keep retraining the machine learning models, so field predictions make fewer errors over time.
- It is platform functionality, reused by other applications.
- SAP may reject documents submitted for retraining.
- SAP's *Concepts* pages add: customer data isn't used to train models for SAP or for other customers, and SAP never accesses or views it. How it differs from instant learning: [3.4](concepts-and-document-types.md).

> [!CAUTION]
> **🔒 Before you switch it on**
> - It lets SAP use data from your confirmed documents to retrain its models. Decide this deliberately, not by default.
> - SAP's rules are on its *Data Protection and Privacy* page and in its *Data Use: Frequently Asked Questions*.

## 1.6 Where it runs

- **Environments:** Cloud Foundry and Kyma, both on SAP BTP (see [SAP BTP 8.3](../sap-btp/btp-subaccount-walkthrough.md)).
- **Regions:** SAP Discovery Center shows availability by region, infrastructure provider and release status.
- **Set-up and limits:** SAP's *Initial Setup* and *Technical Constraints* pages.
- **New basic UI subscriptions need SAP Cloud Identity Services** (since 7 Jul 2026): an Identity Authentication tenant. The default or a custom identity provider no longer works; existing subscriptions are not affected.
- **Trial:**
  - A BTP trial account is free and open to everyone.
  - It is for personal exploration, not for productive use or team development, and resources are restricted.
  - Document AI runs on the trial in Cloud Foundry, under extra limits. SAP lists them on its *Free Tier Option and Trial Account Technical Constraints* page.

## 1.7 Added by Claude, not from the sources

- **The review step** (the 🏭 box in 1.4): SAP says "validate" but does not say how. A threshold, a few checks and a review queue are the usual way. SAP's basic UI works this way too: a user confirms a document before it counts as final.
- **Decide on data feedback per document type, and write the decision down.**
  - SAP's *Supported Document Types* pages add a hard rule here. Don't use data feedback collection or instant learning for documents that contain sensitive personal data (GDPR Article 9).

## 1.8 Interview corner

**What interviewers listen for:** you tie each way in to an edition, you keep extraction and enrichment apart, and you raise checking and data feedback without being asked.

### 🟢 Basic

<details class="qa"><summary>1. What is SAP Document AI?</summary>

- A service on SAP BTP that extracts structured data from business documents, whatever their layout
- Used through the basic UI with REST APIs, the workspace with OData V4 APIs, or Joule Work
- *Stronger answer:* name its three features: extraction, enrichment and multitenancy

</details>

<details class="qa"><summary>2. What is the difference between extraction and enrichment?</summary>

- Extraction reads values from the document
- Enrichment uses those values to find matching records in your own data, and returns their IDs
- *Stronger answer:* enrichment links the document to your master data, so the result can be posted against the right record

</details>

<details class="qa"><summary>3. Where does Document AI run?</summary>

- On SAP BTP, in the Cloud Foundry and Kyma environments
- It also runs on a free BTP trial account, in Cloud Foundry, under extra limits
- *Stronger answer:* check its region and release status in SAP Discovery Center before you promise it to a customer

</details>

### 🟡 Intermediate

<details class="qa"><summary>4. A customer on the base edition wants the workspace. What do you tell them?</summary>

- The workspace and its OData V4 APIs need the embedded or premium edition
- The base edition gives only the basic UI and the REST APIs
- *Stronger answer:* if they also want Document AI inside Joule Work, only the embedded edition includes it, and it is charged in AI units

</details>

<details class="qa"><summary>5. Are generative AI results safer to use unchecked than machine learning results?</summary>

- No. SAP says results from every method can be wrong: machine learning models, generative AI and templates
- That holds for standard and custom documents alike
- *Stronger answer:* design the review step first, then decide what can skip it

</details>

<details class="qa"><summary>6. What does data feedback collection share, and why?</summary>

- It is opt-in. Confirmed documents are used to retrain SAP's models
- SAP uses the identity and position of the fields as the signal, and may reject documents
- *Stronger answer:* it is a data protection decision. Make it per document type, and never for documents that contain sensitive personal data

</details>

<details class="qa"><summary>7. After an admin changed a setting, the same invoices extract differently. What happened?</summary>

- Likely the processing environment (best-performing or SAP-hosted) or the schema's model was changed
- SAP warns that this changes the underlying LLM, so results can differ for the same documents
- *Stronger answer:* keep a fixed test set and re-run it after any model or environment change, before production documents go through

</details>

### 🔴 Senior

<details class="qa"><summary>8. You build a BTP app that many customers use to process their invoices. Which Document AI properties matter?</summary>

- Multitenancy: Document AI works in tenant-aware apps, with tenants sharing compute
- The edition, for the UI and API your app needs
- A review step, and one data-feedback decision for each customer
- *Stronger answer:* confirm regional availability for each customer's region in Discovery Center before you commit

</details>

<details class="qa"><summary>9. The business wants invoices posted with no person involved. How do you answer?</summary>

- SAP itself says to validate before critical use
- Offer straight-through posting only when confidence is above a threshold and the checks pass. Everything else goes to review
- *Stronger answer:* run a pilot, measure how often each field is corrected, then automate the fields that are rarely wrong

</details>

> [!TIP]
> **🧩 Design question**
> Design the intake of 5,000 supplier invoices a day into S/4HANA with Document AI. Which way in and edition would you pick? Where does the review step sit? What, if anything, goes back to SAP as feedback? How do you show the business the error rate?

## Cheat sheet

| Topic | Remember |
|---|---|
| Ways in | Basic UI + REST (base, embedded, premium) · workspace + OData V4 (embedded, premium) · Joule Admin Center for Joule Work (embedded) |
| Features | Extraction · enrichment (returns record IDs) · multitenancy |
| Results | Always validate: ML models, generative AI and templates can all be wrong |
| Data feedback | Opt-in; field identity and position retrain SAP's models; SAP may reject documents |
| Runs on | Cloud Foundry, Kyma; regions in SAP Discovery Center |
| Trial | Personal exploration, not production; Cloud Foundry, with limits |

## Recap

- Document AI turns business documents into structured data, across layouts.
- There are three ways in, and the edition decides which you get. Only the embedded edition gives all three.
- Its features are extraction, enrichment (match to your records) and multitenancy.
- Every result needs checking, whatever method produced it.
- In 2026 the workspace gained model choice, AI-generated schemas, Schema Studio and a Tools Service API. Changing the model can change results.
- Data feedback collection is opt-in and sends a training signal to SAP. Decide it deliberately.

## Practice

1. From memory, list the three ways in and the editions for each. Check against 1.2.
2. Change `ways_in` so it raises a `ValueError` for an edition name it does not know.
3. Write the two sentences you would say to a customer who asks whether to switch on data feedback collection.
4. Look up SAP Document AI in SAP Discovery Center and note which regions offer it.

## How this chapter was checked

- **Source read in full (9 Dec 2026):** SAP Help, *What Is SAP Document AI?* (DX001). The page builds itself with script, so it was read in a headless browser.
- **Run:** the `ways_in` lookup in 1.2, Python 3.13. The output is as shown.
- **Source read in full (9 Dec 2026):** SAP Help, *What's New for SAP Document AI* (DX011), all 115 entries from 18 Jan to 11 Nov 2026. Used in 1.1, 1.2, 1.3, 1.4 and 1.6; the rest are workspace details for later chapters.
- **Not run:** nothing in this chapter calls SAP.
- **Cross-checked:** the AI units link against SAP Joule 2.8; the code checks against 4.5.
- **Review (9 Dec 2026), at your request:** facts re-checked against DX001, the `ways_in` snippet run again, and a second point added to interview answer 3 (from 1.6).
- **Not from DX001:** the 🏭 box in 1.4 and section 1.7 (Added by Claude), and the 2026 additions (from DX011). Two facts in 1.7 come from other SAP pages read on 9 Dec 2026:
  - the GDPR Article 9 rule, from *Supported Document Types (Basic UI and REST APIs)* (DX023)
  - the basic UI's confirm step, from the tutorial *Use Machine Learning to Extract Information from Documents with the SAP Document AI Basic UI* (DX362)

## Sources and further reading

- SAP Help, *What Is SAP Document AI?*: https://help.sap.com/docs/document-ai/sap-document-ai/what-is-sap-document-ai (DX001)
- SAP Help, *Supported Document Types (Basic UI and REST APIs)*: https://help.sap.com/docs/document-ai/sap-document-ai/supported-document-types-base-edition-and-premium-edition (DX023, used in 1.7 only)
- SAP Developer Center, *Use Machine Learning to Extract Information from Documents with the SAP Document AI Basic UI*: https://developers.sap.com/tutorials/cp-aibus-dox-ui.html (DX362, used in 1.7 only)
- SAP Discovery Center, SAP Document AI (the link SAP gives on DX001): https://discovery-center.cloud.sap/protected/index.html#/serviceCatalog/sap-document-ai?tab=service_plan&region=all
- SAP BTP trial: https://cockpit.hanatrial.ondemand.com/cockpit/#/home/trial
- SAP Help, *What's New for SAP Document AI*: https://help.sap.com/docs/document-ai/sap-document-ai/what-s-new-for-sap-document-ai (DX011, 2026 entries)

Next: [Service plans and metering: plan names, metrics and SKUs](service-plans-and-metering.md)
