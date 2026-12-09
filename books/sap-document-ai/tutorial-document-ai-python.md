# Hands-on: Extract invoice data with SAP Document AI from Python

*Send an invoice PDF to SAP Document AI, get its header fields and line items back as JSON, then check the result in code before anyone pays.*

## 4.1 What Document AI does

```mermaid
flowchart TD
    PDF["Invoice PDF<br/>or image"] --> API["SAP Document AI<br/>(REST API)"]
    API --> OCR["OCR + AI models<br/>(SAP-DOC-1)"]
    OCR --> R["result.json<br/>fields, confidence, positions"]
    R --> CHK["Your checks<br/>(sums, thresholds)"]
    CHK -- "pass" --> ERP["Post to ERP"]
    CHK -- "fail" --> HUM["Person reviews"]
```

- **SAP Document AI** reads business documents (invoices, purchase orders, quality certificates and more) and returns structured data.
- Its REST API was called *Document Information Extraction*. The Python library still uses that path: `document-information-extraction/v1/`.
  - The old service ran on SAP's own OCR models; Document AI replaced it with an LLM-based one (trainer). Translation Hub kept both engines side by side ([SAP AI 6.3](../sap-ai/tutorial-translation-hub-python.md)).
- SAP's product page lists **35+ file formats** and **100+ languages**, a foundation model trained on business documents (**SAP-DOC-1**), and *instant learning* from user corrections.
- It's also built into SAP products: Ariba Central Invoice Management, sales-order automation in S/4HANA Cloud, quality certificates and SAP Concur receipts.
- **Pricing (SAP, 21 Nov 2026):** the premium edition is sold in blocks of 100 documents, through Pay-As-You-Go or a BTP Enterprise Agreement. Plans are listed in Discovery Center.
  - SAP Help (9 Dec 2026) shows premium is also metered by requests and users. All plans and metrics: [chapter 2.2](service-plans-and-metering.md).

> [!NOTE]
> **Free tier: check before you plan a lab**
> - SAP's two free-tier setup tutorials for Document AI (*Use Free Tier to Set Up Account for SAP Document AI…*) returned "page not found" on 21 Nov 2026.
> - Look up the current plans in SAP Discovery Center before you plan any free practice.

- **In class (Lecture 17), the demo was postponed.** In the course tenant the Document AI service plan was free, but its UI application needed a paid subscription. The trainer will show it on a trial account or from code.
  - As with Translation Hub, the API and the UI are separate plans, paid for separately (trainer).

## 4.2 Set up

1. Create a Document AI instance and a **service key** in your subaccount.
2. Install the library and helpers:

```bash
pip install sap-business-document-processing python-dotenv
```

3. Put the key's values in a `.env` file next to the script:

```bash
# .env — the field each value comes from in the service key
URL=<url>
CLIENT_ID=<uaa.clientid>
CLIENT_SECRET=<uaa.clientsecret>
UAADOMAIN=<uaa.url>
```

> [!CAUTION]
> **🔒 Two kinds of secret here**
> - `.env` holds the client secret. Add `.env` to `.gitignore`, and share a `.env.example` with placeholders instead.
> - **The results are personal data too.** An invoice result contains names, addresses and tax IDs: the course's `result.json` did. Store results like the documents themselves, and never commit them.

## 4.3 Extract an invoice

```python
import json, os
from dotenv import load_dotenv
from sap_business_document_processing import DoxApiClient
from sap_business_document_processing.document_information_extraction_client.constants import CONTENT_TYPE_PDF

load_dotenv()
api = DoxApiClient(os.getenv("URL"), os.getenv("CLIENT_ID"),
                   os.getenv("CLIENT_SECRET"), os.getenv("UAADOMAIN"))

# What can this tenant extract? Document types and their fields.
capabilities = api.get_capabilities()
print(capabilities["documentTypes"])

result = api.extract_information_from_document(
    document_path="bills/invoice.pdf",
    client_id="default",                 # a Document AI "client": a namespace for documents, not your OAuth client
    document_type="invoice",
    mime_type=CONTENT_TYPE_PDF,
    header_fields=["documentNumber", "documentDate", "taxId", "purchaseOrderNumber",
                   "senderName", "receiverName", "currencyCode",
                   "netAmount", "taxAmount", "taxRate", "grossAmount"],
    line_item_fields=["description", "quantity", "unitPrice", "netAmount"],
)
with open("result.json", "w", encoding="utf-8") as f:
    json.dump(result, f, indent=2)
```

- `extract_information_from_document` uploads the file, then **polls** until the job is done. By default it checks every 5 seconds, up to 60 times.
- `client_id="default"` is a Document AI client, which groups documents. The course uses the one called `default`; the commented-out lines in its script show `get_clients()` and `create_client()` for more.
- Ask only for the fields you need: fewer fields, a smaller result, less to check.

## 4.4 Read the result

A trimmed result, with made-up values but the same structure as the course run:

```json
{
  "status": "DONE", "documentType": "invoice", "pageCount": 2, "country": "IN",
  "dataForRetrainingStatus": "notUsedForTraining",
  "extraction": {
    "headerFields": [
      { "name": "taxAmount", "value": 270.0, "rawValue": "270.00", "type": "number",
        "confidence": 0.77, "page": 2, "group": 1,
        "coordinates": { "x": 0.41, "y": 0.48, "w": 0.04, "h": 0.01 }, "model": "ai" }
    ],
    "lineItems": [
      [ { "name": "description", "value": "Intemet Access Services", "confidence": 0.90, "page": 2 },
        { "name": "netAmount", "value": 3540.0, "rawValue": "3.540.00", "confidence": 0.90, "page": 2 } ]
    ]
  }
}
```

| Key | Meaning |
|---|---|
| `value` / `rawValue` | The cleaned value, and the text exactly as read. A date `23/12/2024` becomes `2024-12-23` |
| `confidence` | 0 to 1. In the course run, header fields ranged from **0.58 to 0.93** |
| `page`, `coordinates` | Where the value was found. `x`, `y`, `w`, `h` are **fractions of the page**, not pixels |
| `group` | Repeated fields belong together, for example each tax line's rate and amount |
| `lineItems` | A list of rows; each row is a list of fields |
| `dataForRetrainingStatus` | Whether the document may be used to train SAP's models |

**What the course's real result shows** (values not copied):

- **OCR slips:** "Internet" came back as *Intemet*, and `3,540.00` as the raw text `3.540.00`. The number was still parsed correctly.
- **Totals that don't add up:** the gross amount was read from page 1 with low confidence, and didn't equal net plus the tax lines from page 2.
- So a result is a **proposal**, not a fact. The next section checks it.

## 4.5 Check before you trust *(added by Claude)*

```python
def header(result, name):
    """All values of one header field (tax lines repeat, one per group)."""
    return [f for f in result["extraction"]["headerFields"] if f["name"] == name]

def check_extraction(result, min_confidence=0.8, tolerance=0.01):
    problems = []
    for f in result["extraction"]["headerFields"]:
        if f["confidence"] < min_confidence:
            problems.append(f"low confidence {f['confidence']:.2f}: {f['name']} = {f['value']!r}")
    net = sum(f["value"] for f in header(result, "netAmount"))
    tax = sum(f["value"] for f in header(result, "taxAmount"))
    gross = sum(f["value"] for f in header(result, "grossAmount"))
    if abs(net + tax - gross) > tolerance:
        problems.append(f"sum check failed: net {net} + tax {tax} != gross {gross}")
    return problems

for p in check_extraction(result):
    print("-", p)
```

✅ *Verified: run on a made-up result shaped like the course's; it flagged four low-confidence fields and the failed sum (details at the end).*

- Anything flagged goes to a person; clean results can flow on. This is the same rule as SAP's own *instant learning*: corrections come from people.
- Tune `min_confidence` per field. A wrong amount costs more than a wrong address line.

## 4.6 See what was extracted, on the page

The course's `utils.py` draws a box around each value on a copy of the PDF, so a reviewer can see it in place. The key step converts Document AI's fractions into PDF points:

```python
def to_points(box, page_width, page_height):
    """Document AI gives x, y, w, h as fractions of the page; PDF tools need points."""
    return (box["x"] * page_width, box["y"] * page_height,
            box["w"] * page_width, box["h"] * page_height)

print(to_points({"x": 0.64, "y": 0.12, "w": 0.12, "h": 0.01}, 595, 842))   # A4 page
```

- `display_capabilities(capabilities)` in the same file prints each document type with its header and line-item fields. It's a quick way to see what your tenant supports.

> [!WARNING]
> **⚠️ Pitfall: the overlay code uses old PyPDF2 calls**
> - `utils.py` calls `getPage()` and `mergePage()`. The PyPDF2 project is no longer maintained, and its successor **pypdf** spells these `pages[n]` and `merge_page()`.
> - If the overlay fails on a fresh install, switch to pypdf with those names.
>
> *Added by Claude; not run here*

## 4.7 Things to watch

- **Throughput:** one call per document, each polling until done. For volume, run documents in parallel and respect the service's limits.
- **Language and country:** the result reports both (`languageCodes`, `country`). Tax fields differ by country, for example the GST lines in the course invoice.
- **Containers:** the course folder's Dockerfile is five lines: start from `python:3.12-slim`, copy the folder into `/app`, `pip install .` (the dependencies from `pyproject.toml`), and run `python document_ai.py`. Pass the `.env` values as container environment variables at run time instead of copying the file into the image.

> [!IMPORTANT]
> **🏭 In production**
> - Keep the original file, the result and the person's corrections together, so every posted value can be traced to the page it came from.
> - Delete results on a schedule. They contain personal data, and they also show what was billed to whom.
> - Watch the share of documents that need review. A rising share means a new supplier layout, not a bad day.
>
> *Added by Claude*

## Check yourself

<details class="qa"><summary>Why check an extraction in code when the service already gives confidence scores?</summary>

- Confidence is per field; it can't see that the fields contradict each other.
- A sum check (net + tax = gross) catches a confident but wrong amount.
- **Stronger answer:** route anything that fails either check to a person, and post only clean results automatically.

</details>

<details class="qa"><summary>What is the "client" in client_id="default"?</summary>

- A Document AI client: a namespace that groups documents and settings inside your tenant.
- It is not the OAuth client ID from your service key.
- **Stronger answer:** list clients with `get_clients()` and create one per business unit or test set with `create_client()`, so documents and settings stay apart.

</details>

## How this page was checked

- **Course files read in full on 21 Nov 2026:** `README.md`, `document_ai.py`, `utils.py`, `result.json`.
  - `result.json` comes from a real bill and contains a person's name, address and tax IDs. Only its structure is used here; all values shown are made up.
- **Not read:** `pyproject.toml` (Drive shows no preview). **Never opened:** `.env`.
- **Read on 9 Dec 2026, at your request:** the `Dockerfile` (5 lines), summarised in 4.7.
- **Library checked on 21 Nov 2026:** `sap-business-document-processing` 0.4.1 installed in a throwaway folder.
  - Checked: the `DoxApiClient` parameters, the default path `document-information-extraction/v1/`, `get_capabilities`, and `CONTENT_TYPE_PDF`.
  - Nothing called SAP.
- **Run:** `check_extraction` and `to_points`, on a made-up result.
- **Not run:** the extraction itself (needs a Document AI instance) and the PDF overlay.
- **SAP's product page read on 21 Nov 2026** (main sections). The two free-tier tutorial addresses returned 404.
- **Lecture 17 recording (BT194, 5 Dec 2026):** captions 2:03 to 2:21 read in full: Document AI explained and the postponed demo (4.1). No frames.
  - **Review (8 Dec 2026), at your request:** re-read in full against this page. Added the classic-to-LLM note (4.1).
- **SAP Help, Service Plans and Metering (DX002), 9 Dec 2026, at your request:** one sub-bullet added under the pricing line in 4.1 (premium is also metered by requests and users).
- **Moved on 9 Dec 2026, at your request:** from the SAP AI book (chapter 6) into this book as chapter 3. Sections renumbered from 6.x to 3.x; the text is unchanged. The diagram in 4.1 now runs top to bottom so it is readable on a phone.
- **Renumbered on 9 Dec 2026, at your request:** a new concepts chapter became chapter 3, so this page is now chapter 4. Sections renumbered from 3.x to 4.x; the text is unchanged.

## Sources

- Mentors Pool course Drive: `document-ai` (README, `document_ai.py`, `utils.py`, `result.json`) (BT054)
- Mentors Pool course, Lecture 17 recording (BT194)
- SAP, *SAP Document AI*: https://www.sap.com/products/artificial-intelligence/document-ai.html
- `sap-business-document-processing` 0.4.1, the installed Python library (inspected, not its website); project home: https://github.com/SAP/business-document-processing

Previous: [Concepts: document types, schemas, templates and extraction](concepts-and-document-types.md)
