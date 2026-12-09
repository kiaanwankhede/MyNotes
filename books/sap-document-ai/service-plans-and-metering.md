# Service plans and metering: plan names, metrics and SKUs

*Every Document AI plan has two names and its own way of being billed. This chapter matches the names, shows what each plan is metered on, and says where SAP publishes prices and contract terms.*

> [!NOTE]
> **📍 At a glance**
> - **You will learn:** the two names of each plan, the metrics each plan is billed on, their SKUs, where SAP publishes prices and terms, what each plan includes and its limits, and which upgrades SAP allows.
> - **You will build:** a Python lookup from either plan name to its metrics and SKUs, and a check of which upgrades SAP allows.
> - **Level:** 🟢 Basic.
> - **Time:** 15 minutes.
> - **Builds on:** [chapter 1](what-is-sap-document-ai.md) (editions and ways in), [SAP BTP 9.6](../sap-btp/btp-directories-tiers-commercial-models.md) (commercial models), [SAP BTP 4.4](../sap-btp/btp-account-model-first-subscription.md) (entitlements) and [SAP Joule 2.8](../sap-joule/joule-family.md) (AI units).

**After this chapter you can**

- Turn a Discovery Center plan name into its BTP cockpit name, and back.
- Say what each plan is metered on, and find the SKU for each metric.
- Point a customer to SAP's price pages and contract terms.
- Say what each plan includes, its limits, and which upgrades are allowed.

## 2.1 Two names for every plan

- **SAP Discovery Center** is where you compare and price services. It uses product names.
- **The SAP BTP cockpit** uses technical plan names. You pick one of these when you create a service instance.

| SAP Discovery Center | SAP BTP cockpit | Billing model |
|---|---|---|
| Free | `free` | Consumption-based |
| Base Edition | `blocks_of_100` | Consumption-based |
| Premium Edition | `premium_edition` | Consumption-based |
| Embedded Edition | `embedded_edition` | AI features, charged in AI units |
| Base Edition, on a trial account | `blocks_of_100` | Trial account, for trying out |

- **Watch the base edition.** Its technical name, `blocks_of_100`, sounds like a metric, not an edition.
  - The trial plan has the same name. Only the account type, enterprise or trial, tells them apart.
- Consumption-based means you pay for what you use. How SAP bills consumption in general: [SAP BTP 9.6](../sap-btp/btp-directories-tiers-commercial-models.md).

## 2.2 How each plan is metered

**Consumption-based plans**

| Plan (cockpit name) | Metric | SKU |
|---|---|---|
| `free` | Blocks of 100 documents | 8011066 |
| `blocks_of_100` (base) | Blocks of 100 documents | 8008952 |
| `blocks_of_100` (base) | Compute hours | 8011284 |
| `premium_edition` | Blocks of 100 documents | 8017365 |
| `premium_edition` | Requests | 8020401 |
| `premium_edition` | Users | 8020363 |

**The embedded edition: AI features, charged in AI units**

```mermaid
flowchart TD
    P["Embedded Edition<br/>(cockpit: embedded_edition)"] --> F1["AI feature:<br/>Embedded Edition"]
    P --> F2["AI feature:<br/>Workspace"]
    F1 --> M1["Metric: requests"]
    F2 --> M2["Metric: users"]
    M1 --> AIU["Charged in AI units<br/>SKU 8019164"]
    M2 --> AIU
```

- The plan reaches you as two **AI features**: *Embedded Edition*, metered by **requests**, and *Workspace*, metered by **users**.
- Both are charged in **AI units**, under one SKU, 8019164. AI units are SAP's shared currency for premium AI: [SAP Joule 2.8](../sap-joule/joule-family.md).
- SKUs as shown on SAP's diagrams on 9 Dec 2026.
- What counts as a document, a compute hour, a request or a user is defined on SAP's *Metering and Pricing* pages.

**Which UI each metric belongs to** (SAP's *Metering and Pricing* page)

- SAP's metering details cover only the three paid plans: base, premium and embedded.
- **Base edition:** blocks of 100 documents and compute hours, both for the basic UI and REST APIs.
- **Premium edition:**
  - blocks of 100 documents, documented once for the basic UI and REST APIs and once for the workspace and OData V4 APIs
  - requests and users, for the workspace and OData V4 APIs
- **Embedded edition:** requests and users, for the workspace and OData V4 APIs, charged in AI units.

```python
PLANS = {  # Discovery Center name: (BTP cockpit name, {metric: SKU})
    "Free":             ("free",             {"blocks of 100 documents": "8011066"}),
    "Base Edition":     ("blocks_of_100",    {"blocks of 100 documents": "8008952",
                                              "compute hours": "8011284"}),
    "Premium Edition":  ("premium_edition",  {"blocks of 100 documents": "8017365",
                                              "requests": "8020401",
                                              "users": "8020363"}),
    "Embedded Edition": ("embedded_edition", {"requests and users, in AI units": "8019164"}),
}

def metering(name: str) -> dict[str, str]:
    """Metrics and SKUs of a plan, by its Discovery Center or BTP cockpit name."""
    for dc_name, (cockpit_name, metrics) in PLANS.items():
        if name in (dc_name, cockpit_name):
            return metrics
    raise ValueError(f"unknown plan: {name!r}")

print(metering("blocks_of_100"))
print(metering("Premium Edition"))
```

```text
{'blocks of 100 documents': '8008952', 'compute hours': '8011284'}
{'blocks of 100 documents': '8017365', 'requests': '8020401', 'users': '8020363'}
```

✅ *Verified: run with Python 3.13; output as shown, and an unknown name raises `ValueError` (details at the end).*

## 2.3 Where prices and contract terms live

- **Prices:** three SAP Discovery Center pages.
  - *SAP Document AI*: the service and its plans.
  - *SAP Document AI, Embedded Edition*: the AI feature.
  - *SAP Document AI Workspace*: the AI feature.
- **Estimates:** SAP's *Service Estimator* and *AI Estimator*, both in SAP Discovery Center.
- **Contract terms** (supplemental terms and conditions):
  - the *SAP Business Technology Platform Service Description Guide*, sections **SAP DOCUMENT AI** and **SAP DOCUMENT AI, PREMIUM EDITION**
  - the *SAP AI Services List*, for the Document AI workspace
- **Billing words:** SAP's *Commercial Models* page, and its *Commercial Information Glossary*.

> [!IMPORTANT]
> **🏭 In production**
> - Never quote a Document AI price from memory or from notes. Open Discovery Center on the day you quote.
> - Write down, for each plan you quote: its cockpit name, every metric with its SKU, and the date you checked.
> - For premium, estimate all three metrics (documents, requests, users), not just documents.
>
> *Added by Claude*

## 2.4 What each plan includes, and its limits

- The plan decides pricing, conditions of use, resources, features and regions.
- **Productive use needs a paid enterprise account.** The free and trial plans are for trying things out.

| Plan (cockpit) | Account and use | UIs and APIs | Features | Limits |
|---|---|---|---|---|
| `free` | Enterprise; development and try-out | Basic UI and REST | Full basic UI scope, including generative AI extraction and instant learning | 50 document pages per tenant in a rolling 30 days |
| `blocks_of_100` (base) | Enterprise; productive use | Basic UI and REST | Core basic UI features; **no** generative AI extraction, **no** instant learning | 10,000 documents per hour per tenant; up to 100 pages each |
| `premium_edition` | Enterprise; productive use | Basic UI and REST, workspace and OData V4 | All features of both; all premium features, including generative AI extraction, Channels, Workflows and Transports | 10,000 documents per hour per tenant; up to 100 pages each |
| `embedded_edition` | Enterprise; productive use | Basic UI and REST, workspace and OData V4 | Same as premium, plus the integration of Document AI, document grounding and SAP-managed Joule (this plan only) | 10,000 documents per hour per tenant; up to 100 pages each |
| `blocks_of_100` (trial) | Trial; trying out, open to everyone after registration | Basic UI and REST | Full basic UI scope, including generative AI extraction and instant learning | 50 document pages per tenant in a rolling 30 days |

- **The surprise:** free and trial include generative AI and instant learning, but the paid base edition does not.
- Free and trial count **pages** per 30 days. The paid plans cap **documents** per hour.
- More limits are on SAP's *Technical Constraints* and *Free Tier Option and Trial Account Technical Constraints* pages.
- Trial accounts in general, and their traps: [SAP BTP 4.7](../sap-btp/btp-account-model-first-subscription.md).

## 2.5 Upgrading a plan

- You change plan by **updating the service instance** in your enterprise account.
- **Upgrades go one way.** After the update, you can't go back to the plan you had before.

```mermaid
stateDiagram-v2
    free --> blocks_of_100
    free --> premium_edition
    free --> embedded_edition
    blocks_of_100 --> premium_edition
    blocks_of_100 --> embedded_edition
    premium_edition --> embedded_edition
```

- The subaccount needs the new plan's entitlement first, assigned from the global account: [SAP BTP 4.4](../sap-btp/btp-account-model-first-subscription.md).
- SAP's *Updating Service Instances* pages show the steps, one for Cloud Foundry and one for Kyma.
- Upgraded to premium or embedded and want the workspace? Subscribing to it is a separate step (SAP's *Subscribing to the SAP Document AI Workspace*).

```python
UPGRADES = {  # enterprise accounts only; cockpit plan names
    "free":             {"blocks_of_100", "premium_edition", "embedded_edition"},
    "blocks_of_100":    {"premium_edition", "embedded_edition"},
    "premium_edition":  {"embedded_edition"},
    "embedded_edition": set(),
}

def can_upgrade(current: str, target: str) -> bool:
    """True if SAP lets you update a service instance from `current` to `target`."""
    return target in UPGRADES.get(current, set())

print(can_upgrade("free", "premium_edition"))           # True
print(can_upgrade("premium_edition", "blocks_of_100"))  # False: there is no way back
```

```text
True
False
```

✅ *Verified: run with Python 3.13; output as shown (details at the end).*

## 2.6 Added by Claude, not from the sources

- **Quote checklist** (the 🏭 box in 2.3): the plan has more than one metric, so a "price per document" alone understates premium.
- **SKUs are the shared language with purchasing.** SAP's price lists and order documents name a service by its SKU (material number), not by either plan name. Give both the plan name and the SKU when you talk to procurement.
- **Pilot on the free plan, not on production.** Upgrades can't be undone, and the free plan already has generative AI and instant learning. Try features there before you update a productive instance.

## 2.7 Interview corner

**What interviewers listen for:** you map the product names to the cockpit names without hesitating, you know premium has three metrics, and you send people to Discovery Center for prices.

### 🟢 Basic

<details class="qa"><summary>1. What is <code>blocks_of_100</code>?</summary>

- The BTP cockpit name of the Base Edition plan
- It is metered by blocks of 100 documents and by compute hours
- *Stronger answer:* the name sounds like a metric, so say "base edition" to customers and `blocks_of_100` to admins

</details>

<details class="qa"><summary>2. Which plan is charged in AI units?</summary>

- The embedded edition (`embedded_edition`)
- It comes as two AI features: Embedded Edition, metered by requests, and Workspace, metered by users
- *Stronger answer:* both sit under one SKU, 8019164, and AI units are shared with SAP's other premium AI

</details>

<details class="qa"><summary>3. What is the difference between the free plan and the trial plan?</summary>

- Free is `free` on an enterprise account, for development and try-out
- Trial is `blocks_of_100` on a trial account, open to everyone, not for productive use
- Both give the basic UI with its full scope, including generative AI and instant learning, and 50 pages per tenant in a rolling 30 days
- *Stronger answer:* the trial plan shares its name with the paid base edition, so always say which account you mean

</details>

### 🟡 Intermediate

<details class="qa"><summary>4. A customer asks what the premium edition costs per document. What do you say?</summary>

- Premium is metered on blocks of 100 documents, but also on requests and users
- So a per-document price is only part of the cost
- *Stronger answer:* estimate all three metrics, then price them in Discovery Center on the day

</details>

<details class="qa"><summary>5. Where are Document AI's contract terms?</summary>

- In the SAP BTP Service Description Guide, sections SAP DOCUMENT AI and SAP DOCUMENT AI, PREMIUM EDITION
- The workspace is covered in the SAP AI Services List
- *Stronger answer:* prices are in Discovery Center; terms are in the service description, so check both before signing

</details>

<details class="qa"><summary>6. A base-edition customer wants generative AI extraction. What are the options?</summary>

- The base edition includes neither generative AI extraction nor instant learning
- Update the service instance to premium or embedded, after the subaccount gets that plan's entitlement
- *Stronger answer:* the change can't be undone, so try the feature on the free plan first

</details>

<details class="qa"><summary>7. A premium customer uses both the basic UI and the workspace. Which metrics apply?</summary>

- Blocks of 100 documents, which SAP documents separately for each of the two UIs
- Requests and users, counted for the workspace and OData V4 APIs
- *Stronger answer:* read both document-block pages before you estimate, then run the numbers through SAP's Service Estimator

</details>

### 🔴 Senior

<details class="qa"><summary>8. A base-edition customer wants the workspace. How does their billing change?</summary>

- The workspace needs premium or embedded (chapter 1)
- Premium bills blocks of 100 documents, requests and users. Embedded bills requests and users in AI units
- *Stronger answer:* compare both with the customer's real volumes and user count. Embedded also brings the Joule route

</details>

<details class="qa"><summary>9. Finance sees SKU 8011284 on the bill. What is it?</summary>

- Compute hours for the base edition (`blocks_of_100`)
- The base edition's other metric is blocks of 100 documents (SKU 8008952), so its bill can show two lines
- *Stronger answer:* look up what counts as a compute hour on SAP's Metering and Pricing pages, then check which apps drive it

</details>

<details class="qa"><summary>10. After a pilot on the embedded edition, the customer wants to step back to premium. Can they?</summary>

- No. Upgrades go one way, and the earlier plan can't be restored
- So decide the edition before go-live: compare real volumes (2.2) and what each plan includes (2.4)
- *Stronger answer:* run pilots on the free plan, so a productive instance is only ever upgraded on purpose

</details>

> [!TIP]
> **🧩 Design question**
> A customer will process 20,000 invoices a month with 15 reviewers, and is choosing between the premium and the embedded edition. Which numbers do you collect, where do you price them, and how do you present the comparison?

## Cheat sheet

| Discovery Center | Cockpit | Metrics (SKU) |
|---|---|---|
| Free | `free` | Blocks of 100 documents (8011066) |
| Base Edition | `blocks_of_100` | Blocks of 100 documents (8008952), compute hours (8011284) |
| Premium Edition | `premium_edition` | Blocks of 100 documents (8017365), requests (8020401), users (8020363) |
| Embedded Edition | `embedded_edition` | Requests and users, in AI units (8019164) |

| Plan | Account | Generative AI and instant learning | Limit |
|---|---|---|---|
| `free` | Enterprise | Yes | 50 pages per tenant, rolling 30 days |
| `blocks_of_100` | Enterprise (base) | No | 10,000 documents per hour per tenant; 100 pages each |
| `premium_edition`, `embedded_edition` | Enterprise | Yes | 10,000 documents per hour per tenant; 100 pages each |
| `blocks_of_100` | Trial | Yes | 50 pages per tenant, rolling 30 days |

Upgrades, one way only: `free` → base, premium or embedded · base → premium or embedded · premium → embedded

Metrics by UI: base → basic UI and REST · premium → document blocks for both UIs, requests and users for the workspace · embedded → requests and users for the workspace. Estimate with SAP's Service Estimator and AI Estimator.

## Recap

- Each plan has a Discovery Center name and a BTP cockpit name.
- Free, base and premium are consumption-based. Embedded is charged in AI units.
- Premium has three metrics: documents, requests and users.
- Prices are in Discovery Center; contract terms are in the Service Description Guide and the AI Services List.
- Free and trial give the full basic UI, generative AI included, for 50 pages per tenant in a rolling 30 days. The paid base edition has no generative AI or instant learning.
- Upgrades go one way, by updating the service instance.

## Practice

1. Cover the cheat sheet and write the cockpit name for each Discovery Center name.
2. Add a function `plans_with(metric)` that lists the plans metered by a given metric. Try `"users"`.
3. Open the Discovery Center page for SAP Document AI and note today's price for one premium metric.
4. Use `can_upgrade` to list every plan you can reach from `free`.

## How this chapter was checked

- **Source read in full (9 Dec 2026):** SAP Help, *Service Plans and Metering* (DX002), with both of its diagrams.
  - The page builds itself with script, so it was read in a headless browser. The diagrams were downloaded and read.
  - The plan names, metrics and SKUs in 2.1, 2.2 and the cheat sheet are copied from the diagrams.
- **Run:** the `metering` lookup in 2.2, Python 3.13. The output is as shown; `metering("premium")` raised `ValueError: unknown plan: 'premium'`.
- **Source read in full (9 Dec 2026):** SAP Help, *Service Plans* (DX003): the plan list, its five-row table and the upgrade note. Used in 2.1 (the trial row), 2.4 and 2.5.
- **Source read in full (9 Dec 2026):** SAP Help, *Metering and Pricing* (DX004): which metric belongs to which plan and UI, and the two estimators. Used in 2.2 and 2.3.
- **Run:** `can_upgrade` in 2.5, Python 3.13: `True`, then `False`, as shown. `can_upgrade("embedded_edition", "premium_edition")` also gave `False`.
- **Review (9 Dec 2026), at your request:** every SKU re-checked against the two diagrams, the limits against DX003, and both snippets run again. Fixed: the recap's "50 pages a month" now says per tenant in a rolling 30 days, as SAP does; a second point added to interview answer 9 (from 2.2).
- **Not run:** nothing in this chapter calls SAP.
- **Not from SAP's pages:** the 🏭 box in 2.3 and section 2.6 (Added by Claude).

## Sources and further reading

- SAP Help, *Service Plans and Metering*: https://help.sap.com/docs/document-ai/sap-document-ai/commercial-information (DX002)
- SAP Discovery Center, *SAP Document AI*: https://discovery-center.cloud.sap/serviceCatalog/sap-document-ai?tab=service_plan&region=all
- SAP Discovery Center, *SAP Document AI, Embedded Edition*: https://discovery-center.cloud.sap/protected/index.html#/ai-feature/f9000cc5-4a1a-4c59-9dcd-a343c167d75d/
- SAP Discovery Center, *SAP Document AI Workspace*: https://discovery-center.cloud.sap/protected/index.html#/ai-feature/41b32187-96c9-4780-aa15-fc3cdfac1006/
- SAP, *SAP Business Technology Platform Service Description Guide* (search page): https://www.sap.com/about/trust-center/agreements/cloud/cloud-services.html?sort=latest_desc&search=SAP%20Business%20Technology%20Platform%20Service%20Description%20Guide&tag=language:english
- SAP, *SAP AI Services List* (search page): https://www.sap.com/about/agreements/policies/cloud-service-specifications.html?search=ai%20services&sort=latest_desc
- SAP Help, *Service Plans*: https://help.sap.com/docs/document-ai/sap-document-ai/service-plans (DX003)
- SAP Help, *Metering and Pricing*: https://help.sap.com/docs/document-ai/sap-document-ai/metering-and-pricing (DX004)
- SAP Discovery Center, *Service Estimator*: https://discovery-center.cloud.sap/estimator/
- SAP Discovery Center, *AI Estimator*: https://discovery-center.cloud.sap/ai-estimator-v1
- SAP Help, *Updating Service Instances* (Cloud Foundry): https://help.sap.com/docs/service-manager/sap-service-manager/updating-service-instances?version=Cloud
- SAP Help, *Updating Service Instances* (Kyma): https://help.sap.com/docs/btp/sap-business-technology-platform/updating-service-instances-dbf7960f2b9d44c0a5b29b398d9f6dd5?version=Cloud
- SAP Help, *Configure Assignments and Quotas from Your Global Account*: https://help.sap.com/docs/btp/sap-business-technology-platform/configure-entitlements-and-quotas-for-subaccounts?version=Cloud#configure-assignments-and-quotas-from-your-global-account
- SAP Help, *Commercial Models* (SAP BTP): https://help.sap.com/docs/btp/sap-business-technology-platform/commercial-models
- SAP Help, *Commercial Information Glossary*: https://help.sap.com/docs/help/5d771150f8f547c6bc604c7d674cf30d/7014f9db099148f1897c1bda5db21f39.html

Previous: [What SAP Document AI is: features, UIs and where it runs](what-is-sap-document-ai.md) · Next: [Hands-on: Extract invoice data with SAP Document AI from Python](tutorial-document-ai-python.md)
