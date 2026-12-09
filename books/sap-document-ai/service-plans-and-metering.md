# Service plans and metering: plan names, metrics and SKUs

*Every Document AI plan has two names and its own way of being billed. This chapter matches the names, shows what each plan is metered on, and says where SAP publishes prices and contract terms.*

> [!NOTE]
> **📍 At a glance**
> - **You will learn:** the two names of each plan, the metrics each plan is billed on, their SKUs, where SAP publishes prices and terms, how each metric is counted and priced, what each plan includes and its limits, and which upgrades SAP allows.
> - **You will build:** a Python lookup from either plan name to its metrics and SKUs, a check of which upgrades SAP allows, and a price calculator for each metric.
> - **Level:** 🟢 Basic.
> - **Time:** 35 minutes.
> - **Builds on:** [chapter 1](what-is-sap-document-ai.md) (editions and ways in), [SAP BTP 9.6](../sap-btp/btp-directories-tiers-commercial-models.md) (commercial models), [SAP BTP 4.4](../sap-btp/btp-account-model-first-subscription.md) (entitlements) and [SAP Joule 2.8](../sap-joule/joule-family.md) (AI units).

**After this chapter you can**

- Turn a Discovery Center plan name into its BTP cockpit name, and back.
- Say what each plan is metered on, and find the SKU for each metric.
- Point a customer to SAP's price pages and contract terms.
- Say what each plan includes, its limits, and which upgrades are allowed.
- Work out a monthly bill for the base, premium and embedded editions from SAP's metric rules.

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
- SAP's embedded metering page adds a third AI feature, *administrator option*, metered by users, for Document AI provisioned by SAP-managed Joule (2.6.5).
- SKUs as shown on SAP's diagrams on 9 Dec 2026.
- What counts as a document, a compute hour, a request or a user is defined on SAP's *Metering and Pricing* pages.
  - Those definitions, one metric at a time: 2.6.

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

- Upgrading to `embedded_edition` has been possible since 27 Mar 2026 (SAP's *What's New*).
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

## 2.6 What each metric counts, and what it costs

- SAP defines each metric on its own page under *Metering and Pricing*, with a price example. This section takes them one at a time.
- The embedded edition has no blocks: its documents are requests, priced in AI units (2.6.5).
- SAP warns that the prices on those pages can be out of date. Discovery Center has the current ones (2.3).

```mermaid
flowchart TD
    F["Each file:<br/>count its pages"] --> D["Documents<br/>(base: up to 3 pages each;<br/>premium: 1 page and 50 fields each)"]
    D --> S["Add up the month's documents"]
    S --> B["Blocks = documents ÷ 100"]
    B --> T["The total picks the tier"]
    T --> P["Price = every block × that tier's rate<br/>(premium: EUR 290 fixed up to 5 blocks)"]
```

### 2.6.1 Blocks of 100 documents (base edition)

**What counts as a document**

- A document is a unique record processed by the service.
- For metering, a document is at most **3 pages**.
- On longer files, SAP's page says: "each additional page, or portion thereof, is metered and charged as an additional document."

> [!WARNING]
> **⚠️ Two ways to read the page rule**
> - **As written:** every page after the third is one more document. A 10-page file is 1 + 7 = **8 documents**.
> - **As "1 document = 3 pages":** the heading of SAP's own price table says this, and so does Discovery Center's older 1,000-block metric ("each additional 3 pages"). A 10-page file is then **4 documents**.
> - The gap grows with length. Before you estimate long files, get SAP to confirm the rule; the contract wording is in the SAP BTP Service Description Guide.

**Blocks and tiers**

- 1 block = 100 documents. Blocks are priced per month.
- The month's total picks the tier, and **every** block is charged at that tier's rate.

| Blocks per month | SAP BTPEA, EUR per block | Pay-as-you-go, EUR per block |
|---|---|---|
| 1–300 | 20.00 | 26.00 |
| 301–600 | 17.00 | 22.10 |
| 601 and more | 14.00 | 18.20 |

- SAP's examples: 7 blocks × EUR 20 = EUR 140; 310 × EUR 17 = EUR 5,270; 610 × EUR 14 = EUR 8,540.
- Prices as shown on 9 Dec 2026. SAP Help gives the SAP BTPEA column, and Discovery Center shows the same; the pay-as-you-go column is from Discovery Center.
- Pay-as-you-go costs 30% more at every tier.

**Where SAP's page leaves gaps**

- **Block 601.** The top tier reads "More than 601 blocks", which leaves 601 itself out. Discovery Center's price data ends the tiers at 300 and 600, so 601 blocks already get EUR 14.
- **Part blocks.** The page doesn't say how 150 documents are billed. The code below rounds up to 2 blocks; that is an assumption.

```python
import math

def metered_documents(pages: int, rule: str = "as_written") -> int:
    """Documents SAP meters for one file of `pages` pages (3 pages per document)."""
    if rule == "as_written":   # "each additional page ... charged as an additional document"
        return max(1, pages - 2)
    if rule == "per_3_pages":  # "1 document = 3 pages"
        return math.ceil(pages / 3)
    raise ValueError(f"unknown rule: {rule!r}")

TIERS = [(300, 20.00), (600, 17.00), (math.inf, 14.00)]  # (up to blocks, EUR per block per month), 9 Dec 2026

def base_price(blocks: int) -> float:
    """Monthly price of the base edition's document blocks: every block at its tier's rate."""
    return blocks * next(rate for upto, rate in TIERS if blocks <= upto)

for blocks in (7, 310, 610):                      # SAP's three examples
    print(f"{blocks} blocks: EUR {base_price(blocks):,.2f}")

docs = 5_000 * metered_documents(6)               # 5,000 six-page contracts a month
blocks = math.ceil(docs / 100)                    # part blocks rounded up: an assumption
print(docs, "documents,", blocks, "blocks:", f"EUR {base_price(blocks):,.2f}")
docs = 5_000 * metered_documents(6, "per_3_pages")
blocks = math.ceil(docs / 100)
print(docs, "documents,", blocks, "blocks:", f"EUR {base_price(blocks):,.2f}")
```

```text
7 blocks: EUR 140.00
310 blocks: EUR 5,270.00
610 blocks: EUR 8,540.00
20000 documents, 200 blocks: EUR 4,000.00
10000 documents, 100 blocks: EUR 2,000.00
```

✅ *Verified: run with Python 3.13; SAP's three examples come out as on its page (details at the end).*

> [!IMPORTANT]
> **🏭 In production**
> - **Count pages, not files.** Take a real month of documents and look at their page counts. Files over 3 pages count more than once.
> - **Watch the tier boundaries.** Every block takes one rate, so 301 blocks (EUR 5,117) cost less than 300 (EUR 6,000), and 601 (EUR 8,414) less than 600 (EUR 10,200).
> - **Send only the pages you need.** If the data always sits on known pages and the rest is terms and conditions, sending just those pages cuts the count.
> - **Price for the customer's commercial model.** Pay-as-you-go and SAP BTPEA rates differ.
>
> *Added by Claude*

### 2.6.2 Compute hours (base edition)

- The base edition's second metric. It counts only work done with **templates**: the Template API and the Template UI feature.
- **A compute hour** is one hour, or portion thereof, that the service spends processing documents with a template.
- Discovery Center describes the metric in BTP's general words instead: a build on a virtual machine with at least 1.4 cores and 4 GB RAM.

| What you do | Compute hours |
|---|---|
| Activate a template | 5, once per activation |
| Use a template on one document (a template transaction) | 1 second |
| The month's template seconds | Added up, then rounded up to whole hours |

- **Price:** EUR 1.00 per compute hour for SAP BTPEA, EUR 1.30 pay-as-you-go (Discovery Center, 9 Dec 2026).
- **SAP's estimates:** 500 or 1,000 documents a month take 1 compute hour; 5,000 take 2; 10,000 take 3. SAP says these come from experiments and can vary slightly.

**SAP's example: HR onboarding**

- An HR shared service center onboards 200 people a month, with five document types each.
- That is 1,000 documents a month, five custom templates, and each template used 200 times.

| Cost | Consumption | Price |
|---|---|---|
| Document upload | 1,000 documents = 10 blocks (2.6.1) | EUR 200 a month |
| Template activation | 5 templates × 5 compute hours | EUR 25, once |
| Template use | 1,000 × 1 second = 0.3 compute hours, rounded up to 1 | EUR 1 a month |

- Total: EUR 201 a month, plus EUR 25 once. Templates add EUR 1 to EUR 200 of document blocks.

```python
import math

def compute_hours(transactions: int, activations: int = 0) -> int:
    """Base-edition compute hours: 5 per template activation, 1 second per transaction, rounded up."""
    return 5 * activations + math.ceil(transactions / 3600)

print([compute_hours(n) for n in (500, 1_000, 5_000, 10_000)])   # SAP's estimates
once = compute_hours(0, activations=5) * 1.00                     # HR example: 5 templates
monthly = 10 * 20.00 + compute_hours(1_000) * 1.00                # 10 blocks (2.6.1) + template use
print(f"one-time EUR {once:.2f}, monthly EUR {monthly:.2f}")
```

```text
[1, 1, 2, 3]
one-time EUR 25.00, monthly EUR 201.00
```

✅ *Verified: run with Python 3.13; the output matches SAP's estimates and its HR example (details at the end).*

### 2.6.3 Blocks of 100 documents (premium edition)

- SAP documents this metric twice: once for the basic UI and REST APIs, once for the workspace and OData V4 APIs.
- Both pages give the same page rule and prices. Only the field count differs.
- SAP's diagram gives premium document blocks one SKU, 8017365 (2.2).

**What counts as a document**

- **1 page** per document, not 3 as in the base edition. A file of n pages is n documents.
- **At most 50 fields** per metered document. Every further 50 fields, or part of 50, adds one more document.
- So, per file: documents = pages × ⌈fields ÷ 50⌉.
- Which fields count:
  - **Basic UI and REST:** schema fields (header and line items, list fields included), plus schema field categories, plus the values of list fields.
  - **Workspace and OData V4:** schema fields.
- Technical limit: 500 fields per schema (SAP's *Technical Constraints* page).
- **Page ranges** (OData V4 API, since 22 Sep 2026): upload a multipage file with a page range, and only those pages are processed. The metering pages don't mention it, so confirm with SAP before you count on it to cut cost.

| SAP's basic UI examples, 1-page files | Fields | Documents |
|---|---|---|
| 30 schema fields + 20 categories | 50 | 1 |
| 30 schema fields + 21 categories | 51 | 2 |
| 1 list field with 100 values | 101 | 3 |
| 30 schema fields + 10 categories + 10 list fields with 5 values each | 100 | 2 |

**Tiers**

| Blocks per month | SAP BTPEA, EUR | Pay-as-you-go, EUR |
|---|---|---|
| 1–5 | 290 for the month (fixed) | 377 (fixed) |
| 6–10 | 58 per block | 75.40 |
| 11–100 | 40 | 52.00 |
| 101–500 | 24 | 31.20 |
| 501–3,000 | 20 | 26.00 |
| 3,001–8,000 | 15 | 19.50 |
| 8,001 and more | 11 | 14.30 |

- SAP's examples: 1, 3 or 5 blocks cost EUR 290; 10 blocks cost 10 × EUR 58 = EUR 580.
- As in the base edition, the month's total picks one rate for every block.
- The ranges come from Discovery Center's price data; SAP Help labels them "Up to 5", "Up to 10" and so on. Prices as shown on 9 Dec 2026.

```python
import math

def premium_documents(pages: int, fields: int) -> int:
    """Premium documents for one file: 1 per page, times 1 per 50 fields (or part)."""
    return pages * max(1, math.ceil(fields / 50))

TIERS = [(5, None), (10, 58.0), (100, 40.0), (500, 24.0), (3_000, 20.0), (8_000, 15.0), (math.inf, 11.0)]

def premium_price(blocks: int) -> float:
    """Monthly EUR (SAP BTPEA, 9 Dec 2026): EUR 290 fixed up to 5 blocks, then every block at its tier's rate."""
    rate = next(r for upto, r in TIERS if blocks <= upto)
    return 290.0 if rate is None else blocks * rate

print([premium_documents(1, f) for f in (50, 51, 100, 101)])   # SAP's workspace table
print([premium_price(b) for b in (1, 3, 5, 10)])                  # SAP's examples
blocks = math.ceil(5_000 * premium_documents(2, 30) / 100)        # 5,000 two-page files, 30 fields
print(blocks, "blocks:", f"EUR {premium_price(blocks):,.2f}")
```

```text
[1, 2, 2, 3]
[290.0, 290.0, 290.0, 580.0]
100 blocks: EUR 4,000.00
```

✅ *Verified: run with Python 3.13; the output matches SAP's tables and examples (details at the end).*

> [!IMPORTANT]
> **🏭 In production**
> - **Premium counts every page.** A 2-page invoice is 2 documents on premium and 1 on base.
> - **Trim the schema.** On the basic UI, categories and list values count as fields. A schema over 50 fields doubles the count.
> - **The tier steps are steep.** 10 blocks cost EUR 580 but 11 cost EUR 440; 100 cost EUR 4,000 but 101 cost EUR 2,424.
>
> *Added by Claude*

### 2.6.4 Requests and users (premium edition)

- Both metrics belong to the workspace and OData V4 APIs.

**Requests**

- 1 request = up to **50 executions per day** of workflows, inbound channels and outbound channels.
- SAP's examples of executions:
  - workflows: separating email attachments from the email body, or classifying a document
  - inbound channels: reading from an email inbox
  - outbound channels: sending notifications to target systems
- **Price:** EUR 0.55 per request for SAP BTPEA, EUR 0.71 pay-as-you-go.

**Users**

- A **metered user** has at least one of these admin authorization policies in an instance:
  - Admin, DiscoveryAdmin, DocumentAdmin, SchemaAdmin, TransportAdmin, WorkflowAdmin
- Each counts as 1 user a month **per instance**. A metered admin in two instances is 2 users.
- Other policies, such as ChannelAdmin and FileAdmin, are unmetered: free, in any number. SAP's *Authorization Policies* page lists them all.
- **Price:** EUR 700 per user a month for SAP BTPEA, EUR 910 pay-as-you-go.

**Storage becomes users**

- Each metered user includes **100 GB** of storage a month.
- Above that, each further 100 GB, or part of it, bills as **1 more user**. With no metered users, every 100 GB or part is 1 user.
- Storage counts only for documents kept **more than 30 days**.

> [!WARNING]
> **⚠️ By default, documents are kept forever**
> - The workspace's *Document Retention Time* is empty by default, so documents are never deleted.
> - Once they are older than 30 days, they count as storage. Set 1 to 10,000 days in *Manage Configuration* or with the Configuration Service API.
> - Since 17 Jul 2026, a schema version can set its own retention time, which overrides the instance's.

**SAP's example**

- 5,000 two-page documents a month. The inbox is checked twice an hour.
- Each document sends 4 status notifications through 1 outbound channel.

- **Documents:** 5,000 × 2 pages = 10,000 documents = 100 blocks (2.6.3).
- **Requests:** inbound, 48 checks a day = 1 request, so 30 a month; outbound, 20,000 ÷ 50 = 400. Total 430.
- **Users:** scenario A has 1 metered admin; scenario B has 2, a primary and a deputy. 50 unmetered users cost nothing.
- **Storage:** A stays under 100 GB. B uses 250 GB, 50 GB over the 200 included, so 1 more user.

| Cost per month | Scenario A | Scenario B |
|---|---|---|
| Documents | EUR 4,000 | EUR 4,000 |
| Requests | EUR 236.50 | EUR 236.50 |
| Metered users | EUR 700 | EUR 1,400 |
| Storage | EUR 0 | EUR 700 |
| **Total** | **EUR 4,936.50** | **EUR 6,336.50** |

- **A gap in SAP's example:** the rule says 50 executions *per day*, but the example divides the month's 20,000 outbound executions by 50.
  - Counted per day (about 667 a day), the same volume is 14 requests a day, 420 a month. Ask SAP which count applies.

```python
import math

def requests(executions_per_day: list[int]) -> int:
    """Premium requests: each day, up to 50 workflow or channel executions = 1 request."""
    return sum(math.ceil(n / 50) for n in executions_per_day)

def billed_users(metered_admins: int, storage_gb: float, kept_over_30_days: bool = True) -> int:
    """Users on the bill: metered admins, plus 1 per 100 GB (or part) above their 100 GB each."""
    extra = max(0.0, storage_gb - 100 * metered_admins) if kept_over_30_days else 0.0
    return metered_admins + math.ceil(extra / 100)

print(requests([48] * 30))                                   # inbound channel: 48 checks a day
for admins, gb in ((1, 80), (2, 250), (0, 150)):
    print(f"admins={admins}, storage={gb} GB -> users billed: {billed_users(admins, gb)}")
total_b = 4_000 + 430 * 0.55 + billed_users(2, 250) * 700.00  # SAP's scenario B
print(f"Scenario B: EUR {total_b:,.2f}")
```

```text
30
admins=1, storage=80 GB -> users billed: 1
admins=2, storage=250 GB -> users billed: 3
admins=0, storage=150 GB -> users billed: 2
Scenario B: EUR 6,336.50
```

✅ *Verified: run with Python 3.13; scenario B matches SAP's total (details at the end).*

> [!IMPORTANT]
> **🏭 In production**
> - **Set the retention time on day one.** The empty default slowly turns storage into EUR 700 users.
> - **Give metered admin policies only to people who configure.** Each costs EUR 700 a month in every instance they hold it.
>
> *Added by Claude*

### 2.6.5 Requests and users in AI units (embedded edition)

- The embedded edition is charged in **AI units**, through up to three AI features:

| AI feature | Metric | AI units |
|---|---|---|
| *Administrator option* | Users: metered admins, counted per **subaccount** | 50 per user |
| *Embedded edition* | Requests: documents and executions | Tiered, below |
| *Workspace* | Users: metered admins per instance, plus storage, as in 2.6.4 | 100 per user |

- The administrator option exists only if Document AI was provisioned by SAP-managed Joule. It is not on SAP's plan diagram (2.2).

**What counts as a request**

- **1 document processed = 1 request**: for example, extraction from 1 page, or classification of 1 page.
- A document is 1 page with at most 50 fields, as in premium (2.6.3).
- Workflow and channel executions count too: up to 50 a day = 1 request, as in 2.6.4.
- So on the embedded edition, documents are requests, not blocks.

**Request tiers:** the month's total picks one factor for every request.

| Requests per month | AI units per request |
|---|---|
| Up to 1,000 | 0.086 |
| Up to 10,000 | 0.057 |
| Up to 50,000 | 0.033 |
| Up to 300,000 | 0.029 |
| Up to 800,000 | 0.026 |
| From 800,000 | 0.020 |

**SAP's example** (the 2.6.4 use case, without the administrator option)

- Requests: inbound 30 + documents 5,000 × 2 pages = 10,000 + outbound 400 = 10,430.
- That falls in the "up to 50,000" tier: 10,430 × 0.033 = 344.19 AI units.
- 1 metered workspace user = 100 AI units. **Total: 444.19 AI units a month.**
- SAP's page also puts a metered user at EUR 700 a month. That matches 100 AI units at SAP's list example of EUR 7 per AI unit ([SAP Joule 1.6](../sap-joule/joule-for-consultants.md)).

```python
FACTORS = [(1_000, 0.086), (10_000, 0.057), (50_000, 0.033),
           (300_000, 0.029), (800_000, 0.026), (float("inf"), 0.020)]

def embedded_ai_units(requests: int, workspace_users: int = 0, admin_option_users: int = 0) -> float:
    """Monthly AI units: every request at its tier's factor, 100 per workspace user, 50 per administrator-option user."""
    factor = next(f for upto, f in FACTORS if requests <= upto)
    return requests * factor + 100 * workspace_users + 50 * admin_option_users

requests = 30 + 5_000 * 2 + 5_000 * 4 // 50   # inbound + documents (2 pages each) + outbound
print(requests, "requests:", round(embedded_ai_units(requests, workspace_users=1), 2), "AI units")
```

```text
10430 requests: 444.19 AI units
```

✅ *Verified: run with Python 3.13; the output matches SAP's example (details at the end).*

> [!IMPORTANT]
> **🏭 In production**
> - **Compare editions on the same volumes.** For SAP's use case, premium scenario A costs EUR 4,936.50 a month. Embedded is 444.19 AI units, about EUR 3,109 at EUR 7 per AI unit.
> - **Small volumes favour embedded.** For documents alone, 100 pages a month are 8.6 AI units (about EUR 60), against premium's EUR 290 minimum.
> - **Your AI unit price is in your contract.** Use SAP's AI Estimator, not the list example, for a quote.
>
> *Added by Claude*

## 2.7 Added by Claude, not from the sources

- **Quote checklist** (the 🏭 box in 2.3): the plan has more than one metric, so a "price per document" alone understates premium.
- **SKUs are the shared language with purchasing.** SAP's price lists and order documents name a service by its SKU (material number), not by either plan name. Give both the plan name and the SKU when you talk to procurement.
- **Pilot on the free plan, not on production.** Upgrades can't be undone, and the free plan already has generative AI and instant learning. Try features there before you update a productive instance.

## 2.8 Interview corner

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

<details class="qa"><summary>4. How many documents is a 4-page invoice on the base edition, and on premium?</summary>

- Base: 2, under either reading of the page rule (2.6.1)
- Premium: 4, because a premium document is 1 page (2.6.3)
- *Stronger answer:* on premium, also count the schema's fields; over 50 doubles the count again

</details>

### 🟡 Intermediate

<details class="qa"><summary>5. A customer asks what the premium edition costs per document. What do you say?</summary>

- Premium is metered on blocks of 100 documents, but also on requests and users
- So a per-document price is only part of the cost
- *Stronger answer:* estimate all three metrics, then price them in Discovery Center on the day

</details>

<details class="qa"><summary>6. Where are Document AI's contract terms?</summary>

- In the SAP BTP Service Description Guide, sections SAP DOCUMENT AI and SAP DOCUMENT AI, PREMIUM EDITION
- The workspace is covered in the SAP AI Services List
- *Stronger answer:* prices are in Discovery Center; terms are in the service description, so check both before signing

</details>

<details class="qa"><summary>7. A base-edition customer wants generative AI extraction. What are the options?</summary>

- The base edition includes neither generative AI extraction nor instant learning
- Update the service instance to premium or embedded, after the subaccount gets that plan's entitlement
- *Stronger answer:* the change can't be undone, so try the feature on the free plan first

</details>

<details class="qa"><summary>8. A premium customer uses both the basic UI and the workspace. Which metrics apply?</summary>

- Blocks of 100 documents, which SAP documents separately for each of the two UIs
- Requests and users, counted for the workspace and OData V4 APIs
- *Stronger answer:* read both document-block pages before you estimate, then run the numbers through SAP's Service Estimator

</details>

<details class="qa"><summary>9. Which workspace admins appear on a premium bill?</summary>

- People with a metered admin policy: Admin, DiscoveryAdmin, DocumentAdmin, SchemaAdmin, TransportAdmin or WorkflowAdmin
- Each is 1 user a month per instance; ChannelAdmin and FileAdmin are free
- *Stronger answer:* storage above 100 GB per metered user, kept over 30 days, also bills as users

</details>

### 🔴 Senior

<details class="qa"><summary>10. A base-edition customer wants the workspace. How does their billing change?</summary>

- The workspace needs premium or embedded (chapter 1)
- Premium bills blocks of 100 documents, requests and users. Embedded bills requests and users in AI units
- *Stronger answer:* compare both with the customer's real volumes and user count. Embedded also brings the Joule route

</details>

<details class="qa"><summary>11. Finance sees SKU 8011284 on the bill. What is it?</summary>

- Compute hours for the base edition (`blocks_of_100`)
- The base edition's other metric is blocks of 100 documents (SKU 8008952), so its bill can show two lines
- It counts template use only: 5 hours per activation and 1 second per document, rounded up each month (2.6.2)
- *Stronger answer:* look up what counts as a compute hour on SAP's Metering and Pricing pages, then check which apps drive it

</details>

<details class="qa"><summary>12. After a pilot on the embedded edition, the customer wants to step back to premium. Can they?</summary>

- No. Upgrades go one way, and the earlier plan can't be restored
- So decide the edition before go-live: compare real volumes (2.2) and what each plan includes (2.4)
- *Stronger answer:* run pilots on the free plan, so a productive instance is only ever upgraded on purpose

</details>

<details class="qa"><summary>13. A customer will send 5,000 six-page contracts a month on the base edition. What will the document blocks cost?</summary>

- Read as written, each file is 4 documents: 20,000 documents, 200 blocks, EUR 4,000 a month at the SAP BTPEA rate
- Read as "1 document = 3 pages", each file is 2 documents: 100 blocks, EUR 2,000
- The page rule doubles or halves the estimate, so get SAP to confirm it first
- *Stronger answer:* add the compute hours, use the rate for the customer's commercial model, and check whether only some pages need extracting

</details>

<details class="qa"><summary>14. A premium customer's bill grows every month although volumes are flat. What do you check?</summary>

- Storage: the workspace keeps documents forever unless a retention time is set
- Documents older than 30 days count; every 100 GB above the included storage is 1 more user, EUR 700
- Also check who holds metered admin policies, in how many instances
- *Stronger answer:* set the retention time on day one, and review admin assignments each quarter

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

| Metric (plan) | What counts | Price per month, SAP BTPEA (9 Dec 2026) |
|---|---|---|
| Document blocks (base) | 100 documents; a document is up to 3 pages | EUR 20, 17 or 14 per block (1–300, 301–600, 601+) |
| Compute hours (base) | Templates: 5 hours per activation, 1 second per document | EUR 1 per hour |
| Document blocks (premium) | 100 documents; 1 page and 50 fields each | EUR 290 fixed up to 5 blocks, then EUR 58 down to 11 per block |
| Requests (premium) | Up to 50 workflow or channel executions a day | EUR 0.55 |
| Users (premium) | Metered admins per instance; 100 GB storage each | EUR 700 |
| Requests (embedded) | 1 document page, or up to 50 executions a day | 0.086 down to 0.020 AI units |
| Users (embedded) | Workspace: per instance; administrator option: per subaccount | 100 or 50 AI units |

The month's total picks one rate for every block or request. Pay-as-you-go is about 30% higher.

Metrics by UI: base → basic UI and REST · premium → document blocks for both UIs, requests and users for the workspace · embedded → requests and users for the workspace. Estimate with SAP's Service Estimator and AI Estimator.

## Recap

- Each plan has a Discovery Center name and a BTP cockpit name.
- Free, base and premium are consumption-based. Embedded is charged in AI units.
- Premium has three metrics: documents, requests and users.
- Prices are in Discovery Center; contract terms are in the Service Description Guide and the AI Services List.
- Free and trial give the full basic UI, generative AI included, for 50 pages per tenant in a rolling 30 days. The paid base edition has no generative AI or instant learning.
- Upgrades go one way, by updating the service instance.
- Base edition documents are at most 3 pages each, billed in blocks of 100. The month's total picks one rate for every block. SAP's wording on longer files reads two ways.
- Base compute hours count template use only. Premium documents are 1 page and 50 fields each, with a EUR 290 minimum.
- Premium requests are 50 executions a day; metered admins are users per instance, and storage kept over 30 days becomes users.
- Embedded bills documents and executions as requests, and users, in AI units.

## Practice

1. Cover the cheat sheet and write the cockpit name for each Discovery Center name.
2. Add a function `plans_with(metric)` that lists the plans metered by a given metric. Try `"users"`.
3. Open the Discovery Center page for SAP Document AI and note today's price for one premium metric.
4. Use `can_upgrade` to list every plan you can reach from `free`.
5. Use `base_price` for 290 and 310 blocks. Which costs less, and why?
6. Price SAP's premium example (2.6.4) for 3 metered admins and 420 GB of storage kept over 30 days.
7. With `embedded_ai_units`, compare 1,000 and 1,001 requests. What happens at the tier step?

## How this chapter was checked

- **Source read in full (9 Dec 2026):** SAP Help, *Service Plans and Metering* (DX002), with both of its diagrams.
  - The page builds itself with script, so it was read in a headless browser. The diagrams were downloaded and read.
  - The plan names, metrics and SKUs in 2.1, 2.2 and the cheat sheet are copied from the diagrams.
- **Run:** the `metering` lookup in 2.2, Python 3.13. The output is as shown; `metering("premium")` raised `ValueError: unknown plan: 'premium'`.
- **Source read in full (9 Dec 2026):** SAP Help, *Service Plans* (DX003): the plan list, its five-row table and the upgrade note. Used in 2.1 (the trial row), 2.4 and 2.5.
- **Source read in full (9 Dec 2026):** SAP Help, *Metering and Pricing* (DX004): which metric belongs to which plan and UI, and the two estimators. Used in 2.2 and 2.3.
- **Run:** `can_upgrade` in 2.5, Python 3.13: `True`, then `False`, as shown. `can_upgrade("embedded_edition", "premium_edition")` also gave `False`.
- **Review (9 Dec 2026), at your request:** every SKU re-checked against the two diagrams, the limits against DX003, and both snippets run again. Fixed: the recap's "50 pages a month" now says per tenant in a rolling 30 days, as SAP does; a second point added to interview answer 9 (from 2.2).
- **Source read in full (9 Dec 2026):** SAP Help, *Blocks of 100 Documents for Base Edition* (DX005): the page rule, block size, tiers and three examples. Used in 2.6.1.
- **Also checked (9 Dec 2026):** SAP Discovery Center's plan page for SAP Document AI, read in a headless browser together with its price data.
  - Its SAP BTPEA rates match SAP Help. It gave the tier bounds (300 and 600) and the pay-as-you-go rates.
  - "Each additional 3 pages" comes from its older *Documents in 1,000 Blocks* metric. Its current *Blocks of 100 Documents* metric points to the Service Description Guide, which was not read.
- **Run:** the 2.6.1 snippet, Python 3.13. Output as shown. Edge checks: 300 blocks gave EUR 6,000 and 301 gave EUR 5,117; 1 to 3 pages gave 1 document under both rules; an unknown rule raised `ValueError`.
- **Sources read in full (9 Dec 2026):** SAP Help, the five remaining metric pages, all used in 2.6.2 to 2.6.5:
  - *Compute Hours for Base Edition* (DX006)
  - *Blocks of 100 Documents for Premium Edition*, basic UI and REST (DX007), and workspace and OData V4 (DX008)
  - *Requests and Users for Premium Edition* (DX009)
  - *Requests and Users for Embedded Edition* (DX010)
- **Also checked (9 Dec 2026):** Discovery Center's price data for compute hours, premium blocks, requests and users. The SAP BTPEA prices match SAP Help; the tier ranges and pay-as-you-go prices come from it. The embedded AI-unit factors were not checked there.
- **Run:** the 2.6.2 to 2.6.5 snippets, Python 3.13. Each reproduces SAP's own figures: compute hours 1, 1, 2, 3 and the HR example's EUR 201 plus EUR 25; premium EUR 290 and EUR 580; scenario B EUR 6,336.50; embedded 444.19 AI units.
  - Edge checks: 11 premium blocks gave EUR 440 and 101 gave EUR 2,424; 1,000 embedded requests gave 86 AI units and 1,001 gave 57.06; storage not kept over 30 days added no users.
- **Source read in full (9 Dec 2026):** SAP Help, *What's New for SAP Document AI* (DX011). Used in 2.5 (upgrade to embedded), 2.6.3 (page ranges) and 2.6.4 (retention per schema version).
- **Not run:** nothing in this chapter calls SAP.
- **Not from SAP's pages:** the 🏭 boxes in 2.3, 2.6.1, 2.6.3, 2.6.4 and 2.6.5, and section 2.7 (Added by Claude).

## Sources and further reading

- SAP Help, *Service Plans and Metering*: https://help.sap.com/docs/document-ai/sap-document-ai/commercial-information (DX002)
- SAP Discovery Center, *SAP Document AI*: https://discovery-center.cloud.sap/serviceCatalog/sap-document-ai?tab=service_plan&region=all
- SAP Discovery Center, *SAP Document AI, Embedded Edition*: https://discovery-center.cloud.sap/protected/index.html#/ai-feature/f9000cc5-4a1a-4c59-9dcd-a343c167d75d/
- SAP Discovery Center, *SAP Document AI Workspace*: https://discovery-center.cloud.sap/protected/index.html#/ai-feature/41b32187-96c9-4780-aa15-fc3cdfac1006/
- SAP, *SAP Business Technology Platform Service Description Guide* (search page): https://www.sap.com/about/trust-center/agreements/cloud/cloud-services.html?sort=latest_desc&search=SAP%20Business%20Technology%20Platform%20Service%20Description%20Guide&tag=language:english
- SAP, *SAP AI Services List* (search page): https://www.sap.com/about/agreements/policies/cloud-service-specifications.html?search=ai%20services&sort=latest_desc
- SAP Help, *Service Plans*: https://help.sap.com/docs/document-ai/sap-document-ai/service-plans (DX003)
- SAP Help, *Metering and Pricing*: https://help.sap.com/docs/document-ai/sap-document-ai/metering-and-pricing (DX004)
- SAP Help, *Blocks of 100 Documents for Base Edition (Basic UI and REST APIs)*: https://help.sap.com/docs/document-ai/sap-document-ai/blocks-of-100-documents-for-base-edition (DX005)
- SAP Help, *Compute Hours for Base Edition (Basic UI and REST APIs)*: https://help.sap.com/docs/document-ai/sap-document-ai/compute-hours-for-base-edition (DX006)
- SAP Help, *Blocks of 100 Documents for Premium Edition (Basic UI and REST APIs)*: https://help.sap.com/docs/document-ai/sap-document-ai/blocks-of-100-documents-for-premium-edition (DX007)
- SAP Help, *Blocks of 100 Documents for Premium Edition (Workspace and ODATA V4 APIs)*: https://help.sap.com/docs/document-ai/sap-document-ai/blocks-of-100-documents-for-premium-edition-version-2 (DX008)
- SAP Help, *Requests and Users for Premium Edition (Workspace and ODATA V4 APIs)*: https://help.sap.com/docs/document-ai/sap-document-ai/requests-and-users-for-premium-edition (DX009)
- SAP Help, *Requests and Users for Embedded Edition (Workspace and ODATA V4 APIs)*: https://help.sap.com/docs/document-ai/sap-document-ai/ai-features-for-embedded-edition (DX010)
- SAP Help, *What's New for SAP Document AI*: https://help.sap.com/docs/document-ai/sap-document-ai/what-s-new-for-sap-document-ai (DX011, 2026 entries)
- SAP Discovery Center, *Service Estimator*: https://discovery-center.cloud.sap/estimator/
- SAP Discovery Center, *AI Estimator*: https://discovery-center.cloud.sap/ai-estimator-v1
- SAP Help, *Updating Service Instances* (Cloud Foundry): https://help.sap.com/docs/service-manager/sap-service-manager/updating-service-instances?version=Cloud
- SAP Help, *Updating Service Instances* (Kyma): https://help.sap.com/docs/btp/sap-business-technology-platform/updating-service-instances-dbf7960f2b9d44c0a5b29b398d9f6dd5?version=Cloud
- SAP Help, *Configure Assignments and Quotas from Your Global Account*: https://help.sap.com/docs/btp/sap-business-technology-platform/configure-entitlements-and-quotas-for-subaccounts?version=Cloud#configure-assignments-and-quotas-from-your-global-account
- SAP Help, *Commercial Models* (SAP BTP): https://help.sap.com/docs/btp/sap-business-technology-platform/commercial-models
- SAP Help, *Commercial Information Glossary*: https://help.sap.com/docs/help/5d771150f8f547c6bc604c7d674cf30d/7014f9db099148f1897c1bda5db21f39.html

Previous: [What SAP Document AI is: features, UIs and where it runs](what-is-sap-document-ai.md) · Next: [Hands-on: Extract invoice data with SAP Document AI from Python](tutorial-document-ai-python.md)
