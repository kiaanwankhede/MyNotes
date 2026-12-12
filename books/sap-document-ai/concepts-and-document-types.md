# Concepts: document types, schemas, templates and extraction

*The words SAP uses for how Document AI extracts, checks and learns. The basic UI and the workspace share many of these words, and a few change meaning between them.*

> [!NOTE]
> **📍 At a glance**
> - **You will learn:** standard and custom documents and fields; how pretrained models, extractors, schemas and templates fit together; the four kinds of schema; confidence ranges and instant learning; enrichment and reference data; the workspace's channels, workflows and Schema Studio; and which file types and languages each route accepts.
> - **You will build:** a route finder for a document type, a confidence-range check, a stand-in for matching an extracted value to reference data, and an upload and language pre-check.
> - **Level:** 🟢 Basic.
> - **Time:** 35 minutes.
> - **Builds on:** [chapter 1](what-is-sap-document-ai.md): the two UIs and their APIs (1.2), extraction and enrichment (1.3), checking results (1.4) and data feedback collection (1.5).

**After this chapter you can**

- Say whether a document is standard or custom, and what that changes.
- Explain how a pretrained model, its extractors, a schema and a template fit together.
- Name the four kinds of schema and where each comes from.
- Read an extraction confidence and say what a person should do with it.
- Tell enrichment data from reference data, and an entity from an attribute and a record.
- Map a basic UI term to its workspace counterpart, and spot the words that change meaning.
- Say whether a file type and a language are accepted on a given plan and UI, before anything is uploaded.

## 3.1 How the pieces fit

```mermaid
flowchart TD
    D["Document"] --> T{"Standard<br/>document type?"}
    T -- "yes" --> S["Pretrained model<br/>default extractors (basic UI)<br/>content schema (workspace)"]
    T -- "no: custom" --> C["Your fields<br/>schema + template (basic UI)<br/>user schema (workspace)"]
    S --> X["Extraction<br/>value + confidence per field"]
    C --> X
    X --> K{"Confidence range"}
    K -- "green" --> OK["Likely right<br/>still validated (1.4)"]
    K -- "yellow or red" --> R["A person checks<br/>and corrects"]
    R --> IL["Instant learning<br/>confirmed values improve<br/>the next uploads"]
```

- **SAP keeps two concept lists**, one per UI (see 1.2 for the UIs):
  - the **basic UI and REST APIs**: base, embedded and premium editions;
  - the **workspace and OData V4 APIs**: embedded and premium editions.
- Most terms mean the same in both. A few keep the word and change the meaning (3.7).
- **Extraction** is the automated retrieval of information from documents, based on machine learning.
- What drives extraction is the **document type**: SAP extracts standard types out of the box; for custom types, you say which fields to extract.

## 3.2 Document types and fields: standard or custom

- **Document type:** the classification of a document that information is extracted from. There are two kinds:

| Document | Basic UI (REST APIs) | Workspace (OData V4) |
|---|---|---|
| **Standard** | Has default extractors | Has a content schema |
| **Custom** | No default extractors | No content schema |

- Any document type that isn't supported as standard is custom.
- **Fields are standard or custom too** (basic UI):
  - **Standard field:** has a default extractor. It comes with a name, label, description and type (string, number or date). Some can also be used for enrichment.
  - **Custom field:** has no default extractor.
  - Both kinds occur in both standard and custom document types.

**Standard types in the basic UI and REST APIs**

- SAP provides pretrained machine learning models for these. They extract *out of the box*, with no training first:
  - business card
  - invoice
  - payment advice
  - purchase order
- **Custom types** have no pretrained model managed by SAP. Use these features instead:
  - the SAP schema `SAP_OCROnly_schema`;
  - **Schema Configuration** and **Template** (or the Schema API and Template API).
- **Premium edition:** extraction with generative AI also works for standard and custom documents.
- The workspace supports many more types, one content schema each. SAP lists them on a separate page, below.

**Standard types in the workspace and OData V4 APIs** (embedded and premium editions)

- 35 standard types, each with its own content schema:

| Group | Standard document types |
|---|---|
| Purchasing and finance | invoice, purchase order, order confirmation, payment advice, bank statement, bill of exchange, bordero sheet, service entry sheet, in-house service, gas plant statement |
| Logistics | delivery note, warehouse management delivery note, shipping document |
| Business partners and quality | business card, business partner document, business partner certificate, company registry extract, procurement quality certificate, EU declaration of conformity |
| Civil records and identity | adoption, birth, citizenship, death, divorce, marriage, name change, residency and legal guardianship certificates; national ID |
| HR and people | I-9 form, I-9 section 2 verification, learning certificate, skill certificate, sick note |
| Other | traffic violation notice |

- The groups are this book's; SAP lists the types alphabetically.
- **Two exceptions:** bank statement and national ID don't support data feedback collection or instant learning.
- **Custom types in the workspace:** use generative AI, or the content schema `OCR_STANDARD`.
- The GDPR Article 9 note applies here too: no instant learning or data feedback for custom documents with sensitive personal data (3.4).

> [!WARNING]
> **⚠️ Business cards**
> - Supported at API level only. Since 4 May 2026, `SAP_businessCard_schema` is no longer in the basic UI; it works only through the REST API. The workspace has `BUSINESS_CARD_STANDARD`.
> - A card with more than one contact person isn't supported.
> - Only the first page is extracted, but **every page is metered** (2.6.1). Send single-page documents only.

```python
BASIC_UI_STANDARD = {"business card", "invoice", "payment advice", "purchase order"}

def extraction_route(doc_type, plan, pages=1):
    """What SAP says to use for a document type in the basic UI and REST APIs."""
    if doc_type in BASIC_UI_STANDARD:
        route = ["pretrained model with default extractors"]
    else:  # custom document type
        route = ["SAP_OCROnly_schema", "Schema Configuration", "Template"]
    if plan == "premium_edition":
        route.append("or: generative AI extraction")
    if doc_type == "business card" and pages > 1:
        route.append(f"warning: page 1 is extracted, all {pages} pages are metered")
    return route

print(extraction_route("invoice", "blocks_of_100"))
print(extraction_route("customs declaration", "premium_edition"))
print(extraction_route("business card", "blocks_of_100", pages=3))
```

```text
['pretrained model with default extractors']
['SAP_OCROnly_schema', 'Schema Configuration', 'Template', 'or: generative AI extraction']
['pretrained model with default extractors', 'warning: page 1 is extracted, all 3 pages are metered']
```

✅ *Verified: run in Python 3.13; output as shown (details at the end).*

> [!IMPORTANT]
> **🏭 In production**
> - **Check the type first.** Before designing fields, find out whether the document is a standard type (in the workspace: has a content schema). Standard types need no field set-up.
> - **Custom types are where project time goes:** a schema, then templates, then testing on real layouts.
> - **Split multi-page business-card files** before sending, so you are not billed for pages nobody reads.
>
> *Added by Claude*

## 3.3 How extraction is set up: models, extractors, schemas and templates

- **Pretrained model:** a machine learning model trained to extract field values.
  - SAP manages several. Each is trained on a large volume of data for **one document type**, across many layouts.
- **What the model outputs has a name in each UI:**
  - **Default extractor** (basic UI): a predefined way to extract a common header or line-item field. For example: Due Date, Tax Rate, Buyer Name, Delivery Note Number.
  - **Reference entity** (workspace): a predefined way to extract common fields and tables.
  - Both are the *output terms* of SAP's extraction.
- **Schema:** the collection of what to extract, used when you upload a document.
  - Basic UI: a collection of **header and line-item fields**. It is the basis for templates.
  - Workspace: a collection of **entities**.
  - Schemas cut the effort of managing fields and keep extraction consistent.

**The four kinds of schema**

| Kind | UI | What it is |
|---|---|---|
| SAP schema | Basic | SAP's fields for a standard type. Copy it to make your own |
| Content schema | Workspace | Delivered by SAP, one per type. Name ends in `_STANDARD` |
| User schema | Workspace | Yours: built from scratch, enabled from a content schema, or saved from an AI-generated one |
| AI-generated schema | Workspace | Temporary, made at upload, for that one document |

- `SAP_OCROnly_schema` is the SAP schema for **custom** documents (basic UI).
- Enabling a content schema makes a user schema, **whether or not you change it**.

**An AI-generated schema's life**

```mermaid
flowchart TD
    U["Upload with the option<br/>'Use AI to determine document type<br/>and generate a schema'"] --> G["AI-generated schema<br/>temporary, this document only"]
    G --> RN["Document reaches<br/>Review Needed"]
    RN --> SS["View and refine it<br/>in Schema Studio"]
    SS -- "save changes" --> US["New user schema<br/>reusable with other documents"]
    SS -- "close Schema Studio before<br/>running another extraction with it" --> DEL["Deleted"]
```

**Templates (basic UI)**

- A **template** shows where the fields sit in **one document layout**. It is built on a schema.
- How you build one:
  1. Create the template on a schema.
  2. Associate one or more documents with it.
  3. Edit their extraction results: mark where each field is and its value.
- Templates are **essential for custom types**. For standard types, they can fine-tune results.
- **Associated document** (basic UI): a document added to a template by hand, through the Document feature or the Template API.
  - Upload it, correct its results, then associate it: this helps improve accuracy.

> [!IMPORTANT]
> **🏭 In production**
> - **Count layouts, not suppliers.** A template covers one layout, so ten suppliers with ten layouts can mean ten templates. On the premium edition, compare that effort with generative AI extraction.
> - **Record the schema version with each result.** In the workspace, every Schema Studio edit makes a new version (1.3). Without the version, you can't explain why two similar documents came out differently.
>
> *Added by Claude*

## 3.4 Checking and improving: confidence, instant learning, data feedback

**Extraction confidence range**

- A value range for how likely a result is to be right. SAP colour-codes it:

| Colour | Probability | What to do |
|---|---|---|
| 🔴 Red | Low: 0% to 50% | Check, and correct if needed |
| 🟡 Yellow | Moderate: 51% to 79% | Check, and correct if needed |
| 🟢 Green | High: 80% to 100% | Use, after your own checks (1.4) |

- Both concept pages give these same ranges.
- In the workspace, you can set your own low, medium and high ranges per schema version and per field (added in 2026, see 1.4).

```python
def confidence_range(score):
    """SAP's ranges from its Concepts pages. score is 0 to 1, as in the API result."""
    if score >= 0.80:
        return "green, high"
    if score > 0.50:  # SAP writes 51% to 79%; anything above 50% counts here
        return "yellow, moderate: check and correct"
    return "red, low: check and correct"

for s in (0.97, 0.80, 0.79, 0.51, 0.50, 0.12):
    print(f"{s:.2f} -> {confidence_range(s)}")
```

```text
0.97 -> green, high
0.80 -> green, high
0.79 -> yellow, moderate: check and correct
0.51 -> yellow, moderate: check and correct
0.50 -> red, low: check and correct
0.12 -> red, low: check and correct
```

✅ *Verified: run in Python 3.13; output as shown, plus edge values (details at the end).*

- The hands-on's `check_extraction` uses 0.8 as its threshold ([4.5](tutorial-document-ai-python.md)): the bottom of green.

**Instant learning and data feedback collection**

| | Instant learning | Data feedback collection |
|---|---|---|
| What it does | Your confirmed values improve **your** next extractions | Your confirmed documents help **retrain SAP's** pretrained models |
| When | Immediately | Over time |
| Switch | Workspace: when activated | Opt-in (1.5) |

- **Instant learning:** users edit and confirm a document's results. The next time documents with fields of that type are uploaded, extraction is better.
  - Basic UI: confirming edits has the immediate effect.
  - Workspace: the same, *when instant learning is activated*.
- **Data feedback collection:** what SAP uses, and when to switch it on, are in 1.5.
  - SAP states that customer data isn't used to train models for SAP or for other customers, and that SAP never accesses or views it.

> [!WARNING]
> **⚠️ Not for sensitive personal data**
> - Instant learning and data feedback collection aren't meant for sensitive personal data (GDPR Article 9, or similar laws).
> - Don't use either for custom documents that include such data.

> [!IMPORTANT]
> **🏭 In production**
> - **A green field can still be wrong.** Track, per field, how often people correct green values, and set thresholds from that.
> - **Instant learning learns what people confirm.** A careless confirm teaches the wrong value. Train reviewers, and limit who can confirm.
>
> *Added by Claude*

## 3.5 Enrichment data and reference data

- **Enrichment data** (basic UI): structured data added to what was extracted.
  - SAP's example: an invoice has no vendor number. Matching the vendor-number entity of the enrichment data against the extracted fields adds it.
  - Chapter 1 shows where enrichment sits in the flow (1.3).
- **Reference data** (workspace): master data uploaded through the **Reference Data** feature (added 26 Oct 2026, see 1.3).
- Reference data is organised like a spreadsheet:

| Term | Like | SAP's example |
|---|---|---|
| Data entity | A tab, or a database table | Products, Vendors, Customers |
| Data attribute | A column header | ProductName, SKU, Price |
| Data record | A row | Widget, W-001, EUR 7.00 |

```python
# Reference data: one data entity (a tab), its attributes (columns), its records (rows)
reference_data = {
    "Vendors": [
        {"VendorID": "V-100", "Name": "Acme GmbH", "City": "Berlin"},
        {"VendorID": "V-200", "Name": "Globex AG", "City": "Zurich"},
    ],
}

def match_ids(entity, attribute, value, id_attribute):
    """Stand-in for enrichment: IDs of the records whose attribute equals the value."""
    return [r[id_attribute] for r in reference_data[entity]
            if r[attribute].casefold() == value.casefold()]

extracted = {"senderName": "ACME GmbH", "vendorNumber": None}   # missing on the invoice
extracted["vendorNumber"] = match_ids("Vendors", "Name", extracted["senderName"], "VendorID")
print(extracted)
```

```text
{'senderName': 'ACME GmbH', 'vendorNumber': ['V-100']}
```

✅ *Verified: run in Python 3.13; output as shown, and an unknown name gave `[]` (details at the end).*

- This is a stand-in to show the idea. These pages don't describe how SAP itself matches.
- Matching returns a **list**: zero, one or several records can match.

> [!IMPORTANT]
> **🏭 In production**
> - **Reference data is a copy of master data.** Load it from the system of record (for example S/4HANA) on a schedule; don't edit it by hand in Document AI.
> - **Clean duplicates first.** Two vendor records with the same name make every match ambiguous.
>
> *Added by Claude*

## 3.6 Workspace only: datasets, channels, workflows and Schema Studio

```mermaid
flowchart TD
    M["Email arrives"] --> IN["Inbound channel<br/>uploads it"]
    IN --> WF["Workflow<br/>extraction or classification"]
    MAN["Started by hand"] --> WF
    WF --> ST["Document reaches<br/>a status"]
    ST --> OUT["Outbound channel<br/>notification or callback,<br/>results in the payload when ready"]
    OUT --> TS["Target system acts"]
```

- **Dataset:** documents that share the same schema version and purpose.
- **Associated document** (workspace): a document associated with a **schema version**. Not the basic UI meaning (3.3).
- **Inbound channel:** uploads emails and extracts information from them automatically.
- **Workflow:** automates tasks such as extraction or classification.
  - Started by an inbound channel, or by hand.
- **Outbound channel:** sends notifications when documents reach given statuses.
  - Also used for extensions: **callbacks** that tell a target system to act.
  - Can include the extraction results in the payload, once they are ready.
- **Schema Studio:** on a document's details screen, edit the schema it used, try other schemas and compare their results.

> [!WARNING]
> **⚠️ Callback URLs: no underscores**
> - Since 4 May 2026, callback URLs whose hostname contains an underscore are no longer supported (`my_app` fails, `my-app` works).
> - Underscores aren't valid in hostnames. Fix the destination configuration; no certificate change is needed.

## 3.7 Same word, two UIs

| Idea | Basic UI and REST APIs | Workspace and OData V4 APIs |
|---|---|---|
| SAP's extraction outputs | Default extractor | Reference entity |
| What makes a type standard | Default extractors | A content schema |
| SAP-delivered schema | SAP schema | Content schema (`_STANDARD`) |
| A schema holds | Header and line-item fields | Entities |
| Associated document | Added to a **template** | Associated with a **schema version** |
| Your master data | Enrichment data | Reference data |
| Instant learning | On confirm | When activated |

- **Template** is only in the basic UI's list.
- **Dataset, channels, workflow, Schema Studio, user schema and AI-generated schema** are only in the workspace's list.

## 3.8 What it accepts: file types and languages

- Before any extraction, check two things: is the **file type** accepted, and is the **language** supported?
- Both depend on the route: the UI and API (1.2), the service plan (chapter 2) and, in the basic UI, the document type.

### 3.8.1 Rules for every route

- **Images:** single-page files in JPEG, PNG and TIFF; images with scene text in the same three formats.
- **E-invoices:** PDF and XML hybrid files, in the Factur-X and ZUGFeRD standards (up to version 2.3).
- **Spreadsheets for payment advice:** only the first 1,000 rows and 10 columns of an XLS or XLSX file are extracted.
- **Rotation:** pages turned by a multiple of 90 degrees, and small tilts up to 15 degrees, are deskewed automatically.

> [!WARNING]
> **⚠️ The upload needs a real file name**
> - The *Upload Document* endpoint accepts only multipart-encoded files with a file name and a content type.
> - The name must have an extension: `invoice` alone is not valid.
> - The name can't be empty either: `.pdf` alone is not valid.

### 3.8.2 File types by route

| File types | Basic UI, base edition | Basic UI, embedded or premium | Workspace, embedded or premium |
|---|---|---|---|
| PDF, JPEG, JPG, PNG, TIF, TIFF | All types | All types | Yes |
| XLS, XLSX | Payment advice only | All types | Yes |
| Word (DOC, DOCM, DOCX, DOT, DOTM, DOTX), ODT, PAGES, RTF, TXT | No | All types | Yes |
| Email (EML, EMLX, MSG, OFT, OLM) | No | All types | Yes |
| CSV, TSV, XML, NUMBERS, ODS, other Excel (XLAM, XLSB, XLSM, XLT, XLTM, XLTX) | No | All types except payment advice | Yes |
| BMP, GIF, HEIC, JPEG2000, PSD, SVG, WEBP, JSON | No | No | Yes |

- **Base edition** is the narrowest: images and PDF for all five of its types (business card, invoice, payment advice, purchase order, custom), plus Excel for payment advice.
- **Workspace** is the widest: 42 file types, listed without a per-type split.
- The groups in the table are this book's; SAP lists one file type per row.

```python
from pathlib import PurePath

IMAGES_PDF = {"pdf", "jpeg", "jpg", "png", "tif", "tiff"}
OFFICE = {"doc", "docm", "docx", "dot", "dotm", "dotx", "eml", "emlx", "msg", "odt",
          "oft", "olm", "pages", "rtf", "txt", "xls", "xlsx"}
SHEETS_ONLY = {"csv", "numbers", "ods", "tsv", "xlam", "xlsb", "xlsm", "xlt", "xltm", "xltx", "xml"}
WORKSPACE_EXTRA = {"bmp", "gif", "heic", "jpeg2000", "json", "psd", "svg", "webp"}

def accepted(route, doc_type):
    """File extensions SAP lists per route (2026 pages, DX026-DX028)."""
    if route == "basic_ui_base":
        return IMAGES_PDF | ({"xls", "xlsx"} if doc_type == "payment advice" else set())
    if route == "basic_ui_premium":  # embedded or premium edition
        return IMAGES_PDF | OFFICE | (set() if doc_type == "payment advice" else SHEETS_ONLY)
    if route == "workspace":
        return IMAGES_PDF | OFFICE | SHEETS_ONLY | WORKSPACE_EXTRA
    raise ValueError(route)

def precheck(filename, route, doc_type):
    p = PurePath(filename)
    if not p.stem or p.stem.startswith(".") or not p.suffix:
        return "reject: the file name needs a name and an extension"
    ext = p.suffix[1:].lower()
    return "ok" if ext in accepted(route, doc_type) else f"reject: .{ext} not listed for this route"

print(precheck("invoice", "basic_ui_base", "invoice"))
print(precheck(".pdf", "basic_ui_base", "invoice"))
print(precheck("inv-0042.xlsx", "basic_ui_base", "invoice"))
print(precheck("remit-77.xlsx", "basic_ui_base", "payment advice"))
print(precheck("remit-77.csv", "basic_ui_premium", "payment advice"))
print(precheck("scan.heic", "workspace", "invoice"))
```

```text
reject: the file name needs a name and an extension
reject: the file name needs a name and an extension
reject: .xlsx not listed for this route
ok
reject: .csv not listed for this route
ok
```

✅ *Verified: run in Python 3.13; output as shown (details at the end).*

### 3.8.3 Languages

- SAP's lists are the languages it has **validated**.
- Documents in other languages that use **Latin-1 (ISO-8859-1)** characters can give similar accuracy. Try them on a trial account first.

| | Base edition (basic UI) | Embedded and premium (basic UI and workspace) |
|---|---|---|
| Extraction methods | Pretrained models for the four standard types; templates for custom and standard | All: pretrained models, generative AI and templates |
| Languages | 69 in the list, split by type and method (below) | 110, for all document types, methods and features |
| Examples beyond the base list | | Hausa, Kinyarwanda, Samoan, Somali, Tagalog, Xhosa |

- **Base edition, pretrained models**, per document type:
  - **Invoice (19):** Czech, Danish, Dutch, English, Finnish, French, German, Hungarian, Italian, Japanese, Norwegian, Polish, Portuguese, Romanian, Slovak, Slovenian, Spanish, Swedish, Turkish.
  - **Business card (14):** Chinese (Simplified and Traditional), Dutch, English, French, German, Hebrew, Italian, Japanese, Korean, Polish, Portuguese, Russian, Spanish.
  - **Payment advice and purchase order (2):** English and German only.
- **Base edition, templates:** 68 of the 69 languages. Romanian is the one gap, though the invoice model reads it.
- The embedded and premium page sits under both plans, but its sentence names only premium. SAP's wording, kept as is.

```python
BASE_ML_LANGUAGES = {  # base edition, SAP's pretrained models (DX030)
    "business card": set("zh-Hans zh-Hant nl en fr de he it ja ko pl pt ru es".split()),
    "invoice": set("cs da nl en fi fr de hu it ja no pl pt ro sk sl es sv tr".split()),
    "payment advice": {"en", "de"},
    "purchase order": {"en", "de"},
}
BASE_TEMPLATE_LANGUAGES = set(
    "af sq ar az eu be bs bg ca ceb zh-Hans zh-Hant hr cs da doi nl en eo et fil fi "
    "fr gl de grc el ht he hi hu is id it ga ja kk ky ko la lv lt mk ms mr mn cnr ne "
    "no pl pt ru sa sr sk sl es sw sv th tr uk ur uz vi cy yi zu".split())  # 68: no "ro"

def base_edition_method(doc_type, lang):
    """Which base-edition extraction method SAP lists for this language."""
    if lang in BASE_ML_LANGUAGES.get(doc_type, set()):
        return "pretrained model"
    if lang in BASE_TEMPLATE_LANGUAGES:
        return "template only"
    return "not listed: test it, or look at embedded or premium"

print(base_edition_method("invoice", "ro"))
print(base_edition_method("purchase order", "fr"))
print(base_edition_method("purchase order", "ro"))
print(base_edition_method("invoice", "xh"))
```

```text
pretrained model
template only
not listed: test it, or look at embedded or premium
not listed: test it, or look at embedded or premium
```

✅ *Verified: run in Python 3.13; output as shown (details at the end).*

> [!IMPORTANT]
> **🏭 In production**
> - **Check file names and types before you upload.** A rejected upload in a batch job is cheaper to catch on your side than in an error log.
> - **Convert at the edge.** If senders mail Word, HEIC or CSV files and the route is the base edition, convert to PDF first, or choose a plan and UI that take them.
> - **Prove the language on real samples.** "Validated" lists say what SAP tested, not your layouts. Run a pilot set per language and type before go-live.
>
> *Added by Claude*

## 3.9 Added by Claude, not from the sources

- **Save an AI-generated schema before you scale.** It is temporary and tied to one document, so each upload may get different fields. Save it as a user schema, and run volume on that, so every document is read the same way.
- **Write one decision record per document type:** standard or custom, the schema and its version, templates or generative AI, confidence thresholds, and whether instant learning and data feedback are on. Reviews and audits then start from one page.

## 3.10 Interview corner

**What interviewers listen for:** you keep the basic UI and workspace terms apart, you know custom types need set-up, and you treat confidence as a reason to check, not proof.

### 🟢 Basic

<details class="qa"><summary>1. What is the difference between a standard and a custom document?</summary>

- Standard: SAP has a pretrained model for it, so it extracts out of the box
- In the basic UI that means default extractors; in the workspace, a content schema
- Custom: anything else. You define the fields
- *Stronger answer:* name the basic UI's four standard types: business card, invoice, payment advice and purchase order

</details>

<details class="qa"><summary>2. What do the confidence colours mean?</summary>

- Red is 0% to 50%, yellow 51% to 79%, green 80% to 100%
- Red and yellow fields should be checked and corrected
- *Stronger answer:* green isn't a guarantee; SAP says to validate results before critical use, and the workspace lets you set your own ranges per field

</details>

<details class="qa"><summary>3. What is a template, and when do you need one?</summary>

- It shows where fields sit in one document layout, built on a schema
- You associate documents with it and mark each field's location and value
- Essential for custom types in the basic UI; optional fine-tuning for standard ones
- *Stronger answer:* one template per layout, so count the layouts before you estimate

</details>

### 🟡 Intermediate

<details class="qa"><summary>4. Default extractor or reference entity: what is the difference?</summary>

- Both are predefined ways to extract common fields: SAP's output terms
- Default extractor is the basic UI word; reference entity is the workspace word
- *Stronger answer:* SAP describes reference entities as covering fields and tables, and a workspace schema is a collection of entities, not of header and line-item fields

</details>

<details class="qa"><summary>5. Which kinds of schema are there in the workspace?</summary>

- Content schema: delivered by SAP, one per type, name ends in `_STANDARD`
- User schema: yours, from scratch, from an enabled content schema, or saved from an AI-generated one
- AI-generated schema: temporary, made at upload, for that document only
- *Stronger answer:* enabling a content schema already makes a user schema, even unchanged; an unsaved AI-generated schema is deleted if Schema Studio is closed before another extraction

</details>

<details class="qa"><summary>6. Instant learning or data feedback collection: what is the difference?</summary>

- Instant learning: confirmed values improve your own next extractions, at once
- Data feedback collection: opt-in; confirmed documents help retrain SAP's pretrained models
- *Stronger answer:* neither is for sensitive personal data (GDPR Article 9); say that before a customer switches either on

</details>

<details class="qa"><summary>7. How does enrichment fill a vendor number that is missing from an invoice?</summary>

- It matches the extracted fields, such as the sender name, against your vendor data
- It returns the matching record, with its ID
- In the workspace, that data is reference data: entities, attributes and records
- *Stronger answer:* plan for zero or several matches, and keep the data synced from the system of record

</details>

### 🔴 Senior

<details class="qa"><summary>8. A customer sends business cards as three-page PDFs. What happens, and what do you change?</summary>

- Only the first page is extracted, but all three are metered
- Cards with more than one contact person aren't supported
- In the basic UI the business-card schema is gone since 4 May 2026: REST API only
- *Stronger answer:* split files to one page before sending, and in the workspace use `BUSINESS_CARD_STANDARD`

</details>

<details class="qa"><summary>9. A team uses both UIs and keeps saying "associated document". Why could that cause bugs?</summary>

- In the basic UI, it is a document added to a template
- In the workspace, it is a document associated with a schema version
- Specs and tickets that don't say which UI mean different things
- *Stronger answer:* agree one glossary per project, naming the UI with each term (3.7)

</details>

<details class="qa"><summary>11. A customer on the base edition wants to send invoices as Excel and Word files. What do you tell them?</summary>

- In the basic UI with the base edition, XLS and XLSX are accepted for payment advice only; Word not at all
- Invoices there must be PDF or an image (JPEG, JPG, PNG, TIF, TIFF)
- With embedded or premium, the basic UI takes Word, Excel and email files for invoices; the workspace takes 42 types
- *Stronger answer:* weigh converting to PDF at intake against a plan change, and remember the file name needs an extension or the upload fails

</details>

<details class="qa"><summary>12. Romanian supplier documents on the base edition: invoices and a custom form. What works?</summary>

- Invoices: yes, Romanian is on the invoice model's list
- The custom form needs a template, and Romanian is the one language missing from the base template list
- Embedded and premium list Romanian for all types, methods and features
- *Stronger answer:* the lists are validated languages; Latin-1 languages may work, so test real samples on a trial before deciding on a plan change

</details>

<details class="qa"><summary>10. How would you automate email intake in the workspace?</summary>

- An inbound channel uploads the emails and extracts automatically
- A workflow runs extraction or classification
- An outbound channel notifies or calls back the target system at a status, with the results in the payload
- *Stronger answer:* check that callback hostnames have no underscores, and keep a review step for red and yellow fields

</details>

> [!TIP]
> **🧩 Design question**
> A shared service centre gets supplier invoices and customs declarations (three layouts) by email. Which document types are standard and which custom? Which schemas, templates or generative AI would you use, in which UI? Where do confidence checks and instant learning sit, and what must never be learned from?

## Cheat sheet

| Concept | Remember |
|---|---|
| Standard type | SAP extracts out of the box: default extractors / content schema |
| Basic UI standard types | Business card (API only), invoice, payment advice, purchase order |
| Custom type | `SAP_OCROnly_schema` + Schema Configuration + Template; or generative AI on premium |
| Schema kinds | SAP schema · content schema (`_STANDARD`) · user schema · AI-generated (temporary) |
| Template | One layout; essential for custom types (basic UI) |
| Confidence | Red 0–50% · yellow 51–79% · green 80–100% |
| Instant learning | Confirmed values improve your next uploads |
| Data feedback | Opt-in; retrains SAP's models |
| Reference data | Entity = tab · attribute = column · record = row |
| Workspace only | Dataset · inbound and outbound channel · workflow · Schema Studio |
| Workspace types | 35 standard types; custom: generative AI or `OCR_STANDARD` |
| File types | Base: PDF + images (+ Excel for payment advice) · basic UI premium: + Office, email · workspace: 42 |
| Upload file name | Needs a name and an extension: not `invoice`, not `.pdf` |
| Languages | Base: 69 (models: invoice 19, card 14, PO and payment advice en/de) · embedded and premium: 110 |

## Recap

- A document type is standard (SAP extracts it out of the box) or custom (you set the fields up).
- The basic UI calls SAP's outputs default extractors; the workspace calls them reference entities.
- Schemas say what to extract. SAP delivers some; you make user schemas; AI can generate a temporary one.
- Templates map one layout and are essential for custom types in the basic UI.
- Red and yellow confidence means a person checks. Green is likely right, not certain.
- Instant learning improves your next extractions; data feedback retrains SAP's models. Neither is for sensitive personal data.
- Reference data is organised as entities, attributes and records.
- The workspace has 35 standard types; bank statement and national ID can't use instant learning or data feedback.
- File types and languages depend on plan and UI: the base edition is narrowest, the workspace widest.

## Practice

1. Cover 3.7 and write the workspace word for: default extractor, SAP schema, enrichment data.
2. Add `"credit memo"` to `extraction_route`. Is it standard in the basic UI? What does the function return?
3. Run `confidence_range` on 0.505 and 0.7999. Which colours come out, and would you agree with them?
4. Add a second vendor called "Acme GmbH" to `reference_data`. What does `match_ids` return now, and what should a process do with that?
5. Run `precheck("memo.docx", ...)` on all three routes for an invoice. Which accept it?
6. A Thai purchase order arrives on the base edition. What does `base_edition_method` return, and what does that mean for set-up?

## How this chapter was checked

- **Sources read in full (9 Dec 2026):** SAP Help, both *Concepts* pages: all 16 terms of the basic UI and REST APIs page (DX020) and all 23 of the workspace and OData V4 page (DX021). Used in 3.1 to 3.7.
  - The pages build themselves with script, so they were read in a headless browser.
- **Source read in full (9 Dec 2026):** SAP Help, *Supported Document Types (Basic UI and REST APIs)* (DX023): the standard types, the business-card notes, custom types, the GDPR note and the premium tip. Used in 3.2 and 3.4.
- **Read in full, no teaching content:** SAP Help, *Concepts* (DX019) and *Supported Document Types* (DX022). Each only links to the two pages above.
- **Also used:** SAP's *What's New* (DX011), two entries of 4 May 2026: the business-card schema moving to the REST API only (3.2) and callback hostnames without underscores (3.6).
- **Source read in full (12 Dec 2026):** SAP Help, *Supported Document Types (Workspace and OData V4 APIs)* (DX024): the 35 standard types, the two feature exceptions and custom types. Used in 3.2.
- **Sources read in full (12 Dec 2026):** SAP Help, the four *Supported File Types* pages (DX025 hub, DX026, DX027, DX028) and the three *Supported Languages* pages (DX029 hub, DX030, DX031). Used in 3.8. The two hub pages are not only links: their general rules are in 3.8.1 and 3.8.3.
  - Read as page text from SAP Help's own page-content service, since the pages build themselves with script.
- **Run:** the three snippets, Python 3.13. Output as shown. Edge checks: `confidence_range(0.505)` and `(0.7999)` gave yellow, `(0)` red, `(1)` green; `match_ids` for an unknown name gave `[]`.
- **Run (3.8):** `precheck` and `base_edition_method`, Python 3.13, output as shown. The file-type sets were counted against SAP's tables (23 + 11 types for the basic UI with embedded or premium, 42 for the workspace) and the language sets against the base table (69 rows, 68 for templates).
- **Not checked:** nothing called SAP, and no UI screen was seen. No file was actually uploaded to test the file-name rule.

## Sources and further reading

- SAP Help, *Concepts*: https://help.sap.com/docs/document-ai/sap-document-ai/concepts (DX019)
- SAP Help, *Concepts (Basic UI and REST APIs with Base Edition, Embedded Edition and Premium Edition)*: https://help.sap.com/docs/document-ai/sap-document-ai/concepts-basic-ui-and-rest-apis-with-base-edition-embedded-edition-and-premium-edition (DX020)
- SAP Help, *Concepts (Workspace and ODATA V4 APIs with Embedded Edition and Premium Edition)*: https://help.sap.com/docs/document-ai/sap-document-ai/concepts-workspace-and-odata-v4-apis-with-embedded-edition-and-premium-edition (DX021)
- SAP Help, *Supported Document Types*: https://help.sap.com/docs/document-ai/sap-document-ai/supported-document-types (DX022)
- SAP Help, *Supported Document Types (Basic UI and REST APIs with Base Edition, Embedded Edition and Premium Edition)*: https://help.sap.com/docs/document-ai/sap-document-ai/supported-document-types-base-edition-and-premium-edition (DX023)
- SAP Help, *Supported Document Types (Workspace and ODATA V4 APIs with Embedded Edition and Premium Edition)*: https://help.sap.com/docs/document-ai/sap-document-ai/supported-document-types-embedded-edition-and-premium-edition (DX024)
- SAP Help, *Supported File Types*: https://help.sap.com/docs/document-ai/sap-document-ai/supported-file-types (DX025)
- SAP Help, *Supported File Types (Basic UI and REST APIs with Base Edition)*: https://help.sap.com/docs/document-ai/sap-document-ai/supported-file-types-base-edition (DX026)
- SAP Help, *Supported File Types (Basic UI and REST APIs with Embedded Edition and Premium Edition)*: https://help.sap.com/docs/document-ai/sap-document-ai/supported-file-types-premium-edition-f77d6baeb59d4875a1b7060345ad7dd0 (DX027)
- SAP Help, *Supported File Types (Workspace and ODATA V4 APIs with Embedded Edition and Premium Edition)*: https://help.sap.com/docs/document-ai/sap-document-ai/supported-file-types-premium-edition (DX028)
- SAP Help, *Supported Languages*: https://help.sap.com/docs/document-ai/sap-document-ai/supported-languages (DX029)
- SAP Help, *Supported Languages (Basic UI and REST APIs with Base Edition)*: https://help.sap.com/docs/document-ai/sap-document-ai/supported-languages-base-edition (DX030)
- SAP Help, *Supported Languages (Basic UI and REST APIs and Workspace and ODATA V4 APIs with Embedded Edition and Premium Edition)*: https://help.sap.com/docs/document-ai/sap-document-ai/supported-languages-premium-edition (DX031)
- SAP Help, *What's New for SAP Document AI*: https://help.sap.com/docs/document-ai/sap-document-ai/what-s-new-for-sap-document-ai (DX011, two 2026 entries)

Previous: [Service plans and metering: plan names, metrics and SKUs](service-plans-and-metering.md) · Next: [Hands-on: Extract invoice data with SAP Document AI from Python](tutorial-document-ai-python.md)
