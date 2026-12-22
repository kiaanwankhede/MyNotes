# Documents: Document AI from Python

*Invoices, delivery notes and custom documents from code: SAP Document AI's REST API with plain HTTP and with SAP's archived Python client, generative-AI schemas, checks before anything is posted, and when an LLM through orchestration is the simpler choice. Tested against local stand-ins.*

## 14.1 Document AI in five bullets

- **What it does:** reads a file (PDF, image, Office, e-mail and more) and returns fields with values, raw text, confidence and the position on the page. Your other book covers the product, plans and UI: [SAP Document AI](../sap-document-ai/what-is-sap-document-ai.md).
- **Two API generations:**
  - **REST API** (basic UI generation): base, embedded and premium editions. Fully documented on SAP Help. Paths still say `document-information-extraction/v1`.
  - **OData V4 APIs** (workspace generation): embedded and premium editions only. Adds model selection, processing instructions, workflows and the Tools Service (14.6).
- **Four ways to extract:**
  - SAP's machine-learning models, for standard types (invoice, purchase order, payment advice, business card)
  - generative AI, which reads your schema's field descriptions as its prompt
  - templates, for fixed forms
  - instant learning, which learns from corrections (workspace)
- **The result is a proposal.** SAP calls the confidence of its machine-learning models usually reliable, but says generative AI confidence can't be relied on and its coordinates may be wrong. Check every result (14.5).
- **Not always the right tool.** For a few document types and moderate volume, an LLM through orchestration (14.7) may be enough.

```mermaid
flowchart LR
    F["File<br/>(PDF, image, mail)"] --> U["POST /document/jobs<br/>file + options"]
    U --> P["PENDING"]
    P -->|"poll GET /document/jobs/{id}<br/>or callback"| D["DONE:<br/>fields, confidence"]
    D --> V{"Checks<br/>(14.5)"}
    V -->|"clean"| S["Post in SAP<br/>(chapter 29)"]
    V -->|"issues"| R["Human review"]
    R --> G["Ground truth<br/>+ confirm"]
    G --> S
```

## 14.2 Which way in from Python

| Route | Editions | Documented | Sign-in | Status (Dec 2026) |
|---|---|---|---|---|
| **REST API** with `httpx` (14.3) | Base, embedded, premium | SAP Help, in full | OAuth client credentials or X.509 | Current |
| SAP's Python client `sap-business-document-processing` (14.4) | Same REST API | GitHub, PyPI | Client secret only | **Archived 16 Jul 2026**; last release 0.4.1 (May 2024), "Alpha" |
| **OData V4 APIs** (14.6) | Embedded, premium | Reference on the SAP Business Accelerator Hub, behind SAP ID sign-in | OAuth / X.509 | Current, where all new features land |
| **LLM through orchestration** (14.7) | Generative AI hub | SAP Help | AI Core key | Current |

**The service key** has two URLs, and mixing them up is the first error everyone hits:

| Key field | Use |
|---|---|
| `url` (outside `uaa`) | API base: `{url}/document-information-extraction/v1/...` |
| `uaa.url` | Token: `{uaa.url}/oauth/token`, with `uaa.clientid` and `uaa.clientsecret` |
| `uaa.certurl` | Token with an X.509 certificate instead of a secret |

## 14.3 The REST flow from plain Python

One class covers the whole lifecycle:
- a token cached for its 12-hour life
- upload with retry on 429 and 503
- polling with backoff
- the result
- ground truth and confirm

The stand-in rejects the first upload with HTTP 429 and keeps the job pending for two polls, so the retry and backoff paths actually run.

```python
# dox_rest_extract.py: SAP Document AI REST API from plain Python (httpx): token, upload with retry on 429,
# polling with backoff, result table, ground truth and confirm. Local stand-in. Run: python dox_rest_extract.py
import json, threading, time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import httpx

calls, jobs = [], {}
RESULT = {"status": "DONE", "documentType": "invoice", "pageCount": 1, "languageCodes": ["de"], "country": "DE",
  "extraction": {"headerFields": [
    {"name": "documentNumber", "value": "RE-2026-2210", "rawValue": "RE-2026-2210", "type": "string", "page": 1, "confidence": 0.97, "model": "ai"},
    {"name": "documentDate", "value": "2026-12-12", "rawValue": "12.12.2026", "type": "date", "page": 1, "confidence": 0.95, "model": "ai"},
    {"name": "senderName", "value": "Brightline Office Supplies GmbH", "rawValue": "Brightline Office Supplies GmbH", "type": "string", "page": 1, "confidence": 0.91, "model": "ai"},
    {"name": "grossAmount", "value": 553.5, "rawValue": "553,50", "type": "number", "page": 1, "confidence": 0.64, "model": "ai"},
    {"name": "currencyCode", "value": "EUR", "rawValue": "", "type": "string", "page": 1, "confidence": 0.99, "model": "ai"}],
   "lineItems": [[{"name": "description", "value": "Printer paper A4, 50 boxes", "confidence": 0.93, "page": 1},
                  {"name": "netAmount", "value": 300.0, "confidence": 0.94, "page": 1}]]}}

class StandIn(BaseHTTPRequestHandler):            # plays XSUAA + the Document AI REST API
    def send(self, code, body, headers=()):
        self.send_response(code); self.send_header("Content-Type", "application/json")
        for k, v in headers: self.send_header(k, v)
        self.end_headers(); self.wfile.write(json.dumps(body).encode())
    def do_POST(self):
        body = self.rfile.read(int(self.headers.get("Content-Length", 0)))
        calls.append(("POST", self.path.split("?")[0].replace("/document-information-extraction/v1", "")))
        if self.path.startswith("/oauth/token"):
            return self.send(200, {"access_token": "t1", "token_type": "bearer", "expires_in": 43199})
        if self.path.endswith("/document/jobs"):
            if sum(1 for c in calls if c[1] == "/document/jobs") == 1:            # first upload: tenant quota hit
                return self.send(429, {"message": "Too many requests"}, [("Retry-After", "1")])
            assert b'name="options"' in body and b'name="file"; filename="invoice.pdf"' in body
            jobs["4f6c0d2e"] = 0
            return self.send(201, {"id": "4f6c0d2e", "status": "PENDING", "processedTime": "2026-12-20T09:00:00+00:00"})
        if self.path.endswith("/confirm"):
            return self.send(200, {"status": "CONFIRMED", "message": "Document confirmed successfully."})
        return self.send(201, {"status": "DONE", "message": "Ground truth / corrected values uploaded successfully"})
    def do_GET(self):
        calls.append(("GET", self.path.split("?")[0].replace("/document-information-extraction/v1", "")))
        jobs["4f6c0d2e"] += 1
        self.send(200, RESULT if jobs["4f6c0d2e"] >= 3 else {"id": "4f6c0d2e", "status": "PENDING"})
    def log_message(self, *args): pass

server = ThreadingHTTPServer(("127.0.0.1", 0), StandIn)
threading.Thread(target=server.serve_forever, daemon=True).start()
BASE = f"http://127.0.0.1:{server.server_port}"
KEY = {"url": BASE, "uaa": {"url": BASE, "clientid": "demo", "clientsecret": "demo"}}   # shape of a Document AI service key

class DocumentAI:
    def __init__(self, key: dict, first_wait: float = 2.0, max_wait: float = 15.0, timeout: float = 600.0):
        self.key, self.first_wait, self.max_wait, self.timeout = key, first_wait, max_wait, timeout
        self.api = key["url"] + "/document-information-extraction/v1"     # base URL: "url" OUTSIDE the uaa section
        self.http, self._token, self._expires = httpx.Client(timeout=60), None, 0.0

    def headers(self) -> dict:
        if time.time() > self._expires - 300:                                 # token lives 12 h; renew early
            uaa = self.key["uaa"]                                             # token URL: "url" INSIDE the uaa section
            r = self.http.post(uaa["url"] + "/oauth/token", data={"grant_type": "client_credentials"},
                               auth=(uaa["clientid"], uaa["clientsecret"]))
            r.raise_for_status()
            self._token, self._expires = r.json()["access_token"], time.time() + r.json()["expires_in"]
        return {"Authorization": f"Bearer {self._token}"}

    def upload(self, path: str, options: dict, mime: str = "application/pdf", attempts: int = 4) -> str:
        for attempt in range(attempts):
            with open(path, "rb") as f:
                r = self.http.post(self.api + "/document/jobs", headers=self.headers(),
                                   files={"file": (path, f, mime)}, data={"options": json.dumps(options)})
            if r.status_code in (429, 503) and attempt < attempts - 1:       # quota or busy: wait, then retry
                wait = float(r.headers.get("Retry-After", 2 ** attempt))
                print(f"upload: HTTP {r.status_code}, retrying in {wait:g}s")
                time.sleep(wait); continue
            r.raise_for_status()
            return r.json()["id"]

    def result(self, job_id: str) -> dict:
        wait, deadline = self.first_wait, time.monotonic() + self.timeout
        while time.monotonic() < deadline:
            r = self.http.get(f"{self.api}/document/jobs/{job_id}", headers=self.headers(),
                              params={"extractedValues": "true"})                  # model output, not ground truth
            r.raise_for_status()
            body = r.json()
            if body["status"] == "DONE":
                return body
            if body["status"] == "FAILED":
                raise RuntimeError(f"extraction failed for {job_id}: {body}")
            time.sleep(wait); wait = min(wait * 2, self.max_wait)                   # PENDING: back off
        raise TimeoutError(f"{job_id} not done after {self.timeout:.0f}s")

    def save_ground_truth(self, job_id: str, header_fields: list[dict]) -> dict:
        r = self.http.post(f"{self.api}/document/jobs/{job_id}", headers=self.headers(),
                           json={"extraction": {"headerFields": header_fields, "lineItems": []}})
        r.raise_for_status(); return r.json()

    def confirm(self, job_id: str) -> dict:                                    # final: values can't change after this
        r = self.http.post(f"{self.api}/document/jobs/{job_id}/confirm", headers=self.headers())
        r.raise_for_status(); return r.json()

open("invoice.pdf", "wb").write(b"%PDF-1.4 stand-in")                      # any file: the stand-in doesn't read it
dox = DocumentAI(KEY, first_wait=0.01)                                       # demo: short waits
job = dox.upload("invoice.pdf", {"clientId": "default", "documentType": "invoice",
                                 "schemaName": "SAP_invoice_schema", "receivedDate": "2026-12-18"})
res = dox.result(job)
print(f"job {job}: {res['status']}, {res['pageCount']} page, language {res['languageCodes']}, country {res['country']}")
for f in res["extraction"]["headerFields"]:
    flag = "  <- review" if f["confidence"] < 0.80 else ""
    print(f"  {f['name']:15} {str(f['value']):32} raw {f['rawValue']!r:34} {f['confidence']:.2f}{flag}")
print(f"  line items: {len(res['extraction']['lineItems'])}")
corrected = [{"name": f["name"], "value": 535.5 if f["name"] == "grossAmount" else f["value"]}
             for f in res["extraction"]["headerFields"]]                        # a clerk fixed grossAmount
print("ground truth:", dox.save_ground_truth(job, corrected)["message"])
print("confirm:", dox.confirm(job)["status"])
print("calls:", " | ".join(f"{m} {p}" for m, p in calls))
server.shutdown()
```

```output
upload: HTTP 429, retrying in 1s
job 4f6c0d2e: DONE, 1 page, language ['de'], country DE
  documentNumber  RE-2026-2210                     raw 'RE-2026-2210'                     0.97
  documentDate    2026-12-12                       raw '12.12.2026'                       0.95
  senderName      Brightline Office Supplies GmbH  raw 'Brightline Office Supplies GmbH'  0.91
  grossAmount     553.5                            raw '553,50'                           0.64  <- review
  currencyCode    EUR                              raw ''                                 0.99
  line items: 1
ground truth: Ground truth / corrected values uploaded successfully
confirm: CONFIRMED
calls: POST /oauth/token | POST /document/jobs | POST /document/jobs | GET /document/jobs/4f6c0d2e | GET /document/jobs/4f6c0d2e | GET /document/jobs/4f6c0d2e | POST /document/jobs/4f6c0d2e | POST /document/jobs/4f6c0d2e/confirm
```

✅ *Verified: run with Python 3.12 and httpx 0.29 against a local stand-in; output as shown (details at the end).*

**Upload options** (the `options` form part, a JSON string):

| Option | Rule |
|---|---|
| `clientId` | Required. A Document AI *client*: a namespace for documents and schemas, not your OAuth client |
| `documentType` | `invoice`, `paymentAdvice`, `purchaseOrder`, `businessCard`, `custom` |
| `schemaName` / `schemaId` | SAP's predefined schemas (`SAP_invoice_schema`, `SAP_purchaseOrder_schema`, `SAP_OCROnly_schema` and others) or your own |
| `schemaVersion` | Optional; version 1 if left out |
| `extraction` | `{"headerFields": [...], "lineItemFields": [...]}`, only when no schema is given |
| `templateId` | A template, or `"detect"` with `candidateTemplateIds`; needs a schema too |
| `receivedDate`, `enrichment`, `customLabel` | Optional. `customLabel` lets you find the document again later |

**Reading the result:**
- `value` is standardised: dates in ISO format, numbers as numbers. `rawValue` is the text as printed, so `12.12.2026` becomes `2026-12-12`, and `553,50` becomes `553.5`.
- `coordinates` are fractions of the page (0 to 1), not pixels.
- Repeated fields such as tax lines share a `group`.
- `lineItems` is a list of rows, and each row is a list of fields.
- Fields with no value are left out unless you pass `returnNullValues=true`.
- `extractedValues=true` returns the model's output. Without it you get the ground truth once someone has saved one.

**Statuses:**
- A job is `PENDING`, then `DONE` or `FAILED`.
- There's no `RUNNING`, despite what generic polling code expects.
- `confirm` moves a job to `CONFIRMED`, after which nothing can change.
- SAP gives about 30 seconds as the average processing time and recommends load tests before time-critical use.

**Ground truth and confirm:**
- Saving ground truth stores the corrected values and sets every field's confidence to 1.0. SAP says to save it only after review.
- `dataForRetraining=true` on confirm only works on enterprise accounts, with the configuration key `dataFeedbackCollection` set. SAP may still reject the document.

**Notifications instead of polling:**
- Create a BTP destination named exactly `document-information-extraction-callback`.
- Set the configuration key `activateDocumentNotifications` to `true`.
- SAP then POSTs `{"id": ..., "status": "DONE" | "FAILED"}` to your endpoint.
- It sends one notification per document and **never retries**, so keep a slow poll as a safety net (14.10).

**X.509 instead of a client secret** (every instance allows it by default). Since httpx 0.28, `httpx.post()` has no `cert=` argument and `httpx.Client(cert=...)` is deprecated, so pass an SSL context:

```python
import ssl, httpx

def x509_token(key: dict, cert_file: str, key_file: str) -> str:
    ctx = ssl.create_default_context()
    ctx.load_cert_chain(cert_file, key_file)                  # certificate + private key from the binding
    r = httpx.post(key["uaa"]["certurl"] + "/oauth/token", verify=ctx,
                   data={"grant_type": "client_credentials", "client_id": key["uaa"]["clientid"]})
    r.raise_for_status()
    return r.json()["access_token"]

token = x509_token(key, "client.pem", "client.key")           # key: the binding as a dict; files: its certificate and private key
print("token received:", len(token), "characters")            # never print the token itself
```

```output
token received: 43 characters
```

✅ *Verified: run with httpx 0.29 against a local HTTPS server that accepts only callers with a test certificate made for this run. The request carried the client ID and no secret (details at the end).*

> [!WARNING]
> **⚠️ SAP's REST pages disagree with their own examples**
> - **Upload options:** the table types `headerFields` as a comma-separated string at the top level, but the example nests JSON arrays under `extraction`. The example's form is the one SAP's Python client sends.
> - **Request headers:** the *Common Request Headers* page swaps the descriptions of `Content-Type` and `Accept`, and marks `application/json` as required, which can't apply to the multipart upload or the form-encoded token call.
> - **`schemaVersion`:** the upload page calls it required in one sentence and optional (default 1) in the next.
> - **Editions:** generative AI extraction is "premium" on the schema pages, and "embedded and premium" on the best-practices page and in the overview.

## 14.4 Generative AI with your own schema

A custom document type (a supplier delivery note) gets its own schema. Fields set to `auto` with an **empty default extractor** go to generative AI. This script uses SAP's own Python client, which builds exactly the field payload SAP documents.

```python
# dox_genai_schema.py: a generative-AI schema for a custom document (supplier delivery note) with SAP's Python
# client sap-business-document-processing 0.4.1 (archived Jul 2026), against a local stand-in.
# Run: python dox_genai_schema.py
import json, math, os, threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

sent = []
class StandIn(BaseHTTPRequestHandler):            # plays XSUAA + the Document AI REST API (generative AI result)
    def send(self, code, body):
        self.send_response(code); self.send_header("Content-Type", "application/json"); self.end_headers()
        self.wfile.write(json.dumps(body).encode())
    def do_POST(self):
        body = self.rfile.read(int(self.headers.get("Content-Length", 0)))
        path = self.path.replace("/document-information-extraction/v1", "")
        if path.startswith("/oauth/token"):
            return self.send(200, {"access_token": "t1", "token_type": "bearer", "expires_in": 43199})
        sent.append((path, body))
        if path == "/schemas":
            return self.send(201, {"id": "5b2e9c1a", "created": "2026-12-20T09:00:00+00:00"})
        if "/fields" in path:
            return self.send(201, {"message": "Schema fields have been uploaded successfully."})
        if path.startswith("/schemas/5b2e9c1a/versions/1/activate"):
            return self.send(201, {"message": "Schema version activated successfully."})
        if sum(1 for p, _ in sent if p.startswith("/document/jobs")) > 1:        # second upload: tenant quota hit
            return self.send(429, {"message": "Too many requests"})
        return self.send(201, {"id": "9d41aa07", "status": "PENDING", "processedTime": "2026-12-20T09:00:05+00:00"})
    def do_GET(self):
        f = lambda n, v: {"name": n, "value": v, "type": "string", "page": 1, "confidence": 0.9, "model": "ai"}
        self.send(200, {"id": "9d41aa07", "status": "DONE", "documentType": "custom", "pageCount": 2,
            "schemaId": "5b2e9c1a", "schemaVersion": "1", "extraction": {
            "headerFields": [f("deliveryNoteNumber", "LS-77120"), f("purchaseOrderNumber", "4500012345"),
                             f("deliveryDate", "2026-12-17"), f("senderName", "Nordwind Logistics AG")],
            "lineItems": [[f("materialDescription", "Pallet wrap 500 mm"), f("quantity", "40"), f("unitOfMeasure", "ROL")]]}})
    def log_message(self, *args): pass

server = ThreadingHTTPServer(("127.0.0.1", 0), StandIn)
threading.Thread(target=server.serve_forever, daemon=True).start()
BASE = f"http://127.0.0.1:{server.server_port}"
KEY = {"url": BASE, "uaa": {"url": BASE, "clientid": "demo", "clientsecret": "demo"}}
os.environ["OAUTHLIB_INSECURE_TRANSPORT"] = "1"    # ONLY for the http:// stand-in; real tenants are https
open("delivery_note.pdf", "wb").write(b"%PDF-1.4 stand-in")

from sap_business_document_processing import DoxApiClient
from sap_business_document_processing.document_information_extraction_client.constants import CONTENT_TYPE_PDF

dox = DoxApiClient(KEY["url"], KEY["uaa"]["clientid"], KEY["uaa"]["clientsecret"], KEY["uaa"]["url"],
                   polling_sleep=0.2)              # default: every 5 s, at most 60 times (5 minutes)

# Field names and descriptions ARE the prompt (SAP's best practice): plain English, no abbreviations,
# other names the document may use, generic roles (sender, not vendor), and the output format.
def field(name, label, description, datatype="string"):
    return {"name": name, "label": label, "description": description, "datatype": datatype}
header = [
    field("deliveryNoteNumber", "Delivery Note Number", "Number of this delivery note. May be printed as "
          "'Delivery No.', 'Lieferschein-Nr.' or 'Despatch Note'. Not the order number."),
    field("purchaseOrderNumber", "Purchase Order Number", "The receiver's purchase order this delivery refers to; "
          "may appear as 'Your Order', 'Ihre Bestellung' or 'PO'. Ten digits, usually starting with 45."),
    field("deliveryDate", "Delivery Date", "Date the goods were shipped or delivered, as YYYY-MM-DD.", "date"),
    field("senderName", "Sender Name", "Company name of the sender of the goods, without address.")]
lines = [
    field("materialDescription", "Material Description", "Description of the delivered item as printed."),
    field("quantity", "Quantity", "Delivered quantity of the item, digits only.", "number"),
    field("unitOfMeasure", "Unit of Measure", "Unit of the delivered quantity, for example PC, KG, ROL.")]

schema = dox.create_schema_with_fields(
    client_id="default", schema_name="delivery_note_genai",
    schema_desc="Supplier delivery notes for goods receipt against purchase orders",   # used in the LLM prompt
    document_type="custom", document_type_desc="Supplier delivery note",
    model_type="llmWorkflow", header_fields=header, line_fields=lines)              # creates version 1
dox.activate_schema_version("default", schema["id"], "1")
result = dox.extract_information_from_document("delivery_note.pdf", client_id="default", document_type="custom",
                                               mime_type=CONTENT_TYPE_PDF, schema_id=schema["id"])

first_field = json.loads(next(b for p, b in sent if "/fields" in p))["headerFields"][0]
print("schema", schema["id"], "| field sent as:", {k: first_field[k] for k in ("setupType", "setup", "defaultExtractor", "formattingType")})
upload = next(b for p, b in sent if p.startswith("/document/jobs"))
print("upload options:", upload.split(b'name="options"')[1].split(b"\r\n\r\n")[1].split(b"\r\n")[0].decode())
print("result:", {f["name"]: f["value"] for f in result["extraction"]["headerFields"]},
      "|", len(result["extraction"]["lineItems"]), "line item")
fields = len(header) + len(lines)
for pages, n in ((result["pageCount"], fields), (result["pageCount"], 60)):        # premium metering rule
    print(f"metered (premium): {pages} pages x ceil({n} fields / 50) = {pages * math.ceil(n / 50)} documents")
try:                                               # the client retries GET on 5xx only: a 429 upload just fails
    dox.extract_information_from_document("delivery_note.pdf", "default", "custom", schema_id=schema["id"])
except Exception as error:
    print(f"2nd upload: {type(error).__name__}, HTTP {error.status_code}; no retry, so wrap uploads yourself")
server.shutdown()
```

```output
schema 5b2e9c1a | field sent as: {'setupType': 'static', 'setup': {'type': 'auto', 'priority': 1}, 'defaultExtractor': {}, 'formattingType': 'string'}
upload options: {"clientId": "default", "documentType": "custom", "schemaId": "5b2e9c1a"}
result: {'deliveryNoteNumber': 'LS-77120', 'purchaseOrderNumber': '4500012345', 'deliveryDate': '2026-12-17', 'senderName': 'Nordwind Logistics AG'} | 1 line item
metered (premium): 2 pages x ceil(7 fields / 50) = 2 documents
metered (premium): 2 pages x ceil(60 fields / 50) = 4 documents
2nd upload: BDPClientException, HTTP 429; no retry, so wrap uploads yourself
```

✅ *Verified: run with Python 3.12 and sap-business-document-processing 0.4.1 against a local stand-in; output as shown (details at the end).*

**The REST calls behind it:**
1. `POST /schemas` with `clientId`, `name`, `schemaDescription` (up to 500 characters, used in the LLM prompt), `documentType` and `documentTypeDescription`.
2. `POST /schemas/{id}/versions/1/fields?clientId=...` with the fields:
   - `"setupType": "static"`, `"setupTypeVersion": "2.0.0"`
   - `"setup": {"type": "auto", "priority": 1}`
   - `"defaultExtractor": {}`
   - `formattingType` is `string`, `number` or `date`
3. `POST /schemas/{id}/versions/1/activate?clientId=...`
4. Upload with `schemaId` (and `schemaVersion` for anything after version 1).

**How the setup type picks the method:**

| `setup.type` | `defaultExtractor` | Method |
|---|---|---|
| `auto` | `{"fieldName": "netAmount"}` (standard types) | SAP's machine-learning model |
| `auto` | `{}` | Generative AI (premium; custom types always) |
| `manual` | `{}` | Template |

**Descriptions are the prompt.** SAP's rules:
- Write in English, even for documents in other languages.
- Use no abbreviations: `purchaseOrderNumber`, not `pon`.
- List the other names a document may use.
- Use generic roles (`senderAddress`, not `vendorAddress`).
- State the output format.
- Add look-alike fields too, so the model can tell them apart.

**Cost: premium metering counts pages and fields** (SAP Help, *Blocks of 100 Documents*):
- Each page is one document per 50 fields, so documents = pages × ⌈fields ÷ 50⌉.
- A 60-field schema doubles the bill against a 50-field one.

> [!WARNING]
> **⚠️ The archived client, tested**
> - **Archived on 16 Jul 2026**, last released in May 2024 and marked "Alpha". It covers the REST API only: no X.509, no OData V4, no processing instructions or model selection.
> - **Uploads aren't retried.** It retries GET calls on 5xx only, so a 429 on upload raises `BDPClientException` at once (tested above). Wrap it yourself, or use the httpx class from 14.3.
> - **Fixed polling:** every 5 seconds, at most 60 times. After 5 minutes it raises `BDPPollingTimeoutException`, even though SAP says large documents take longer.
> - **The convenience call always uses schema version 1**, because `extract_information_from_document` has no version argument. Use `extract_information_from_document_with_options` with `"schemaVersion": "2"`.
> - **The default MIME type is PDF.** Pass `CONTENT_TYPE_PNG` and similar for images.
> - **It refuses `http://` token URLs** (oauthlib); the script sets `OAUTHLIB_INSECURE_TRANSPORT` for the local stand-in only.
> - Fine for a notebook or a migration script. For a service, prefer your own small client (14.3).

## 14.5 Check before you post

Extraction gives you values. Checks decide what happens next:
- post automatically
- send for review
- reject

```python
# dox_validate.py: decide what happens to an extracted invoice before anything is posted in SAP.
# Input: Document AI results (shape as returned by GET /document/jobs/{id}). Run: python dox_validate.py
from datetime import date
from difflib import SequenceMatcher

VENDORS = [  # vendor master excerpt (LFA1/BUT000 via a released API in real life)
    {"id": "100042", "name": "Brightline Office Supplies GmbH", "taxId": "DE811907980"},
    {"id": "100077", "name": "Nordwind Logistics AG", "taxId": "DE129273398"}]
POSTED = {("100042", "RE-2026-1187")}            # vendor + invoice number already posted (duplicate check)
MIN_CONF = {"grossAmount": 0.90, "netAmount": 0.90, "taxAmount": 0.90, "documentNumber": 0.85}  # money is strict
DEFAULT_MIN_CONF = 0.70

def fields(result, name):
    return [f for f in result["extraction"]["headerFields"] if f["name"] == name]
def value(result, name, default=None):
    found = fields(result, name)
    return found[0]["value"] if found else default

def match_vendor(result):
    tax_id, name = value(result, "taxId"), value(result, "senderName", "")
    for v in VENDORS:                                                      # exact tax ID first
        if tax_id and tax_id.replace(" ", "") == v["taxId"]:
            return v, "tax ID"
    best = max(VENDORS, key=lambda v: SequenceMatcher(None, name.lower(), v["name"].lower()).ratio())
    score = SequenceMatcher(None, name.lower(), best["name"].lower()).ratio()
    return (best, f"name {score:.2f}") if score >= 0.85 else (None, f"no match (best name {score:.2f})")

def check(result, today=date(2026, 12, 20)):
    issues = []
    for f in result["extraction"]["headerFields"]:
        if f["confidence"] < MIN_CONF.get(f["name"], DEFAULT_MIN_CONF):
            issues.append(f"low confidence {f['confidence']:.2f}: {f['name']}={f['value']!r} (page {f['page']})")
    for required in ("documentNumber", "documentDate", "grossAmount", "currencyCode"):
        if not fields(result, required):
            issues.append(f"missing {required}")
    net, gross = value(result, "netAmount", 0.0), value(result, "grossAmount", 0.0)
    tax = sum(f["value"] for f in fields(result, "taxAmount"))             # one per tax rate (group)
    if abs(net + tax - gross) > 0.01:
        issues.append(f"net {net:.2f} + tax {tax:.2f} != gross {gross:.2f}")
    lines = sum(next((c["value"] for c in row if c["name"] == "netAmount"), 0.0)
                for row in result["extraction"]["lineItems"])
    if result["extraction"]["lineItems"] and abs(lines - net) > 0.01:
        issues.append(f"line items {lines:.2f} != net {net:.2f}")
    doc_date = date.fromisoformat(value(result, "documentDate", "1900-01-01"))
    if doc_date > today or (today - doc_date).days > 365:
        issues.append(f"implausible document date {doc_date}")
    vendor, how = match_vendor(result)
    if vendor is None:
        issues.append(f"vendor {how}")
    elif (vendor["id"], value(result, "documentNumber")) in POSTED:
        issues.append(f"duplicate: {value(result, 'documentNumber')} already posted for {vendor['id']}")
    decision = "POST" if not issues else ("REJECT" if any(i.startswith("duplicate") for i in issues) else "REVIEW")
    return decision, (vendor["id"] if vendor else None, how), issues

def h(name, val, conf, page=1, group=1):
    return {"name": name, "value": val, "confidence": conf, "page": page, "group": group}
def line(desc, amount, conf=0.95):
    return [h("description", desc, conf), h("netAmount", amount, conf)]
clean = {"id": "doc-1", "status": "DONE", "extraction": {"headerFields": [
    h("documentNumber", "RE-2026-2210", 0.97), h("documentDate", "2026-12-12", 0.96),
    h("senderName", "Brightline Office Supplies GmbH", 0.93), h("taxId", "DE 811907980", 0.91),
    h("currencyCode", "EUR", 0.99), h("netAmount", 450.0, 0.95), h("taxAmount", 85.5, 0.94),
    h("grossAmount", 535.5, 0.96)], "lineItems": [line("Printer paper A4, 50 boxes", 300.0), line("Toner TN-2420", 150.0)]}}
messy = {"id": "doc-2", "status": "DONE", "extraction": {"headerFields": [
    h("documentNumber", "NL-88412", 0.91), h("documentDate", "2026-12-03", 0.88),
    h("senderName", "Nordwind Logistik AG", 0.82), h("currencyCode", "EUR", 0.99),
    h("netAmount", 1200.0, 0.93), h("taxAmount", 228.0, 0.77, page=2), h("grossAmount", 1482.0, 0.62)],
    "lineItems": [line("Freight Hamburg-Munich", 1200.0)]}}
dup = {"id": "doc-3", "status": "DONE", "extraction": {"headerFields": [
    h("documentNumber", "RE-2026-1187", 0.98), h("documentDate", "2026-11-20", 0.97),
    h("senderName", "Brightline Office Supplies GmbH", 0.95), h("taxId", "DE811907980", 0.96),
    h("currencyCode", "EUR", 0.99), h("netAmount", 100.0, 0.97), h("taxAmount", 19.0, 0.96),
    h("grossAmount", 119.0, 0.97)], "lineItems": []}}

for result in (clean, messy, dup):
    decision, (vendor, how), issues = check(result)
    print(f"{result['id']}: {decision} | vendor {vendor} ({how})")
    for issue in issues:
        print(f"  - {issue}")
```

```output
doc-1: POST | vendor 100042 (tax ID)
doc-2: REVIEW | vendor 100077 (name 0.93)
  - low confidence 0.77: taxAmount=228.0 (page 2)
  - low confidence 0.62: grossAmount=1482.0 (page 1)
  - net 1200.00 + tax 228.00 != gross 1482.00
doc-3: REJECT | vendor 100042 (tax ID)
  - duplicate: RE-2026-1187 already posted for 100042
```

✅ *Verified: run with Python 3.12; output as shown (details at the end).*

| Check | Why |
|---|---|
| Confidence per field, stricter for money | A wrong amount costs more than a wrong address line. Useful with SAP's ML models, not with generative AI |
| Required fields present | Fields with no value are simply missing from the result |
| Net + tax = gross; line items = net | Catches misreads that look confident |
| Date plausible | Catches day/month swaps (SAP warns about ambiguous date formats) |
| Vendor by tax ID first, then name | OCR slips ("Logistik" for "Logistics") break exact name matches |
| Duplicate vendor + invoice number | The same invoice arrives by mail and by e-mail |

- **Document AI can match for you.** With enrichment data uploaded (your vendor master), the result carries matched records with a method such as `exactTaxId` or `similarity`.
- **People's corrections go back as ground truth** (14.3), so templates and instant learning improve.

## 14.6 The workspace and OData V4 APIs

These are where SAP's 2026 features land, for the embedded and premium editions. The API reference (service roots, entity sets, payloads) is on the SAP Business Accelerator Hub, which now requires an SAP ID sign-in, so this book shows **no OData code**. What SAP Help and *What's New* say publicly:

| Date | Change |
|---|---|
| 4 May 2026 | **Model selection per schema**; the *Model Service* lists the LLMs |
| 27 May 2026 | **Processing environment** per instance: *best-performing* LLM or *SAP-hosted*; changing it changes results |
| 16 Jun 2026 | `POST /SchemaService/SchemaVersions({ID})/SchemaService.updateSchema` applies a delta from one version to another |
| 16 Jun, 17 Jul 2026 | Processing instructions: 50,000 characters per schema version in total; 2,000 per field |
| 17 Jul 2026 | **Tools Service**: classify, extract, answer questions about and summarise documents (up to 50 pages, 150 dpi) |
| 24 Aug 2026 | **Upload and processing decoupled**: OCR runs on upload, extraction is triggered separately |
| 22 Sep 2026 | Upload a **page range** of a multipage file; attach metadata to files |
| 11 Nov 2026 | `GET /DocumentService/Documents({ID})/DocumentService.instantLearningExport`; new file types (BMP, GIF, HEIC, JPEG2000, JSON, PSD, SVG, WEBP) |

- **When you need it:** model choice, processing instructions, workflows, or the Tools Service.
- **What to do:**
  - Sign in to the Business Accelerator Hub.
  - Download the OData specification and generate or write a thin client.
  - Reuse the token and retry code from 14.3.
- **Workflows** (workspace) can run extraction without code. They expose values such as `Extraction_1.fetchValue("taxName.confidence")` and statuses such as `reviewNeeded` and `confirmed`.

## 14.7 Document AI or an LLM through orchestration

The generative AI hub can read a PDF directly. SAP's orchestration templating takes a `file` part (base64 data URL or web URL) "where supported by the model provider", and a JSON schema forces the shape (chapter 9).

```python
# llm_extract.py: extract an invoice with an LLM through orchestration (file input + JSON schema), real SDK
# (sap-ai-sdk-gen 7.6.0) against a local stand-in. Run: python llm_extract.py
import json, os, threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from typing import Optional
from pydantic import BaseModel, ConfigDict, Field

def invoice_pdf(lines: list[str]) -> bytes:                  # a real one-page text PDF, so the demo needs no files
    text = "BT /F1 11 Tf 50 790 Td 14 TL " + " ".join(f"({l}) '" for l in lines) + " ET"
    objs = ["<< /Type /Catalog /Pages 2 0 R >>", "<< /Type /Pages /Kids [3 0 R] /Count 1 >>",
            "<< /Type /Page /Parent 2 0 R /MediaBox [0 0 595 842] /Resources << /Font << /F1 4 0 R >> >> /Contents 5 0 R >>",
            "<< /Type /Font /Subtype /Type1 /BaseFont /Helvetica >>", f"<< /Length {len(text)} >>\nstream\n{text}\nendstream"]
    out, offsets = b"%PDF-1.4\n", []
    for i, o in enumerate(objs, 1):
        offsets.append(len(out)); out += f"{i} 0 obj\n{o}\nendobj\n".encode()
    xref = len(out)
    out += f"xref\n0 {len(objs) + 1}\n0000000000 65535 f \n".encode() + b"".join(f"{o:010d} 00000 n \n".encode() for o in offsets)
    return out + f"trailer\n<< /Size {len(objs) + 1} /Root 1 0 R >>\nstartxref\n{xref}\n%%EOF\n".encode()

open("invoice.pdf", "wb").write(invoice_pdf([
    "Brightline Office Supplies GmbH, VAT DE811907980", "Invoice RE-2026-2210, 12.12.2026",
    "Printer paper A4, 50 boxes   300.00", "Toner TN-2420   150.00", "Net 450.00  VAT 19% 85.50  Total EUR 535.50"]))

sent = []
class StandIn(BaseHTTPRequestHandler):           # plays AI Core + orchestration; the "model" returns fixed JSON
    def send(self, body):
        self.send_response(200); self.send_header("Content-Type", "application/json"); self.end_headers()
        self.wfile.write(json.dumps(body).encode())
    def do_POST(self):
        body = self.rfile.read(int(self.headers["Content-Length"]))
        if self.path.endswith("/oauth/token"):
            return self.send({"access_token": "t1", "expires_in": 7199})
        sent.append(json.loads(body))
        answer = {"document_number": "RE-2026-2210", "document_date": "2026-12-12",
                  "vendor_name": "Brightline Office Supplies GmbH", "vendor_tax_id": "DE811907980", "currency": "EUR",
                  "net_amount": 450.0, "tax_amount": 85.5, "gross_amount": 535.5,
                  "line_items": [{"description": "Printer paper A4, 50 boxes", "net_amount": 300.0},
                                 {"description": "Toner TN-2420", "net_amount": 150.0}], "unreadable_fields": []}
        self.send({"request_id": "r", "intermediate_results": {}, "final_result": {
            "id": "c", "object": "chat.completion", "created": 0, "model": "gpt-4o",
            "usage": {"prompt_tokens": 1650, "completion_tokens": 120, "total_tokens": 1770},
            "choices": [{"index": 0, "finish_reason": "stop", "message": {"role": "assistant", "content": json.dumps(answer)}}]}})
    def log_message(self, *args): pass

server = ThreadingHTTPServer(("127.0.0.1", 0), StandIn)
threading.Thread(target=server.serve_forever, daemon=True).start()
BASE = f"http://127.0.0.1:{server.server_port}"
os.environ["AICORE_SERVICE_KEY"] = json.dumps({"clientid": "demo", "clientsecret": "demo", "url": BASE,
                                               "serviceurls": {"AI_API_URL": BASE}})
os.environ["AICORE_RESOURCE_GROUP"] = "finance-invoice-ai"

from gen_ai_hub.orchestration_v2 import (FileItem, JSONResponseSchema, LLMModelDetails, ModuleConfig,
    OrchestrationConfig, OrchestrationService, PromptTemplatingModuleConfig, ResponseFormatJsonSchema,
    SystemMessage, Template, UserMessage)

class Line(BaseModel):
    model_config = ConfigDict(extra="forbid")
    description: str
    net_amount: float
class Invoice(BaseModel):                         # the schema the model must fill: your "document type"
    model_config = ConfigDict(extra="forbid")
    document_number: str
    document_date: str = Field(pattern=r"^\d{4}-\d{2}-\d{2}$", description="ISO date YYYY-MM-DD")
    vendor_name: str
    vendor_tax_id: Optional[str] = Field(description="VAT ID exactly as printed, or null")
    currency: str = Field(pattern=r"^[A-Z]{3}$")
    net_amount: float
    tax_amount: float
    gross_amount: float
    line_items: list[Line]
    unreadable_fields: list[str] = Field(description="names of fields you could not read with certainty")

config = OrchestrationConfig(modules=ModuleConfig(prompt_templating=PromptTemplatingModuleConfig(
    prompt=Template(template=[
        SystemMessage(content="Extract the invoice. Copy values exactly; never compute or guess a value. "
                              "Use null for a missing optional field and list unclear fields in unreadable_fields."),
        UserMessage(content=["Extract this supplier invoice.", FileItem.from_file("invoice.pdf", filename="invoice.pdf")])],
        response_format=ResponseFormatJsonSchema(json_schema=JSONResponseSchema(
            name="invoice", schema=Invoice.model_json_schema(), strict=True))),
    model=LLMModelDetails(name="gpt-4o", params={"temperature": 0, "max_completion_tokens": 800}))))
service = OrchestrationService(api_url=BASE + "/v2/inference/deployments/orch-1", config=config)

result = service.run()
invoice = Invoice.model_validate_json(result.final_result.choices[0].message.content)   # raises if the shape is wrong
usage = result.final_result.usage
print(f"{invoice.document_number} {invoice.document_date} {invoice.vendor_name} | gross {invoice.gross_amount} "
      f"{invoice.currency} | {len(invoice.line_items)} lines | tokens {usage.prompt_tokens}+{usage.completion_tokens}")
sums_ok = abs(invoice.net_amount + invoice.tax_amount - invoice.gross_amount) < 0.01 and \
          abs(sum(l.net_amount for l in invoice.line_items) - invoice.net_amount) < 0.01
print("checks:", "sums ok" if sums_ok else "sums FAIL", "| unreadable:", invoice.unreadable_fields or "none")
part = sent[0]["config"]["modules"]["prompt_templating"]["prompt"]["template"][1]["content"][1]
print(f"sent: {part['type']} part, {part['file']['file_data'][:28]}... ({len(part['file']['file_data'])} chars "
      f"for a {os.path.getsize('invoice.pdf')}-byte PDF) | response_format "
      f"{sent[0]['config']['modules']['prompt_templating']['prompt']['response_format']['type']}")
server.shutdown()
```

```output
RE-2026-2210 2026-12-12 Brightline Office Supplies GmbH | gross 535.5 EUR | 2 lines | tokens 1650+120
checks: sums ok | unreadable: none
sent: file part, data:application/pdf;base64,... (1072 chars for a 781-byte PDF) | response_format json_schema
```

✅ *Verified: run with Python 3.12 and sap-ai-sdk-gen 7.6.0 against a local stand-in that returns fixed JSON, so this shows the request path, not an LLM's accuracy (details at the end).*

| | Document AI | LLM through orchestration |
|---|---|---|
| Confidence per field | Yes (reliable for ML models) | No; `unreadable_fields` is self-reported, not calibrated |
| Position on the page | Yes, for review UIs | No |
| Review, ground truth, learning | Built in | Build it yourself |
| Billing | Documents (pages × fields) | Tokens; a 781-byte PDF became 1,072 base64 characters |
| Limits | 50 MB, 100 pages, 10,000 uploads an hour | Model context and provider file support |
| Setup | Service instance, schema | An orchestration deployment you may already have |

- **Pick Document AI** for volume, standard documents, review workflows and position-based checking.
- **Pick an LLM** for a few odd document types, prototypes, or when the document feeds an agent anyway.
- **Either way, run the 14.5 checks** and evaluate on your own documents (chapter 12).

> [!WARNING]
> **⚠️ Two image formats in the generative AI hub**
> - Orchestration takes `image_url` with a data URL (`data:image/jpeg;base64,...`) and `file` with `file_data` for PDFs.
> - Prompt optimization datasets take `{"mime_type", "data"}` with raw base64 and **no** `data:` prefix, at most 300 KB per image, and reject PDF.
> - SAP's templating page also says the image URL may be "a web-based URL of the PDF", a copy-paste slip, and its first JSON sample is missing commas.

## 14.8 Into SAP

- **Check what SAP already integrates** before you build:
  - the embedded edition integrates with SAP S/4HANA Cloud Private Edition for incoming documents (7 Oct 2026)
  - SAP Learning lists a recorded live session on document inbound processing in SAP Cloud ERP with Document AI, so check the standard flow first
- **Posting:** create the supplier invoice or goods receipt through released APIs (chapter 29), never by writing tables.
- **Matching:**
  - a delivery note's `purchaseOrderNumber` links to the PO for goods receipt
  - an invoice's PO and amounts feed the three-way match
- **Documents as knowledge:** pull connectors feed SharePoint, Google Drive and similar into document grounding for Joule and agents. That is retrieval, not extraction (chapter 11).

## 14.9 In production

| Concern | Practice |
|---|---|
| Limits | 50 MB and 100 pages per file; 10,000 uploads per hour per tenant; 20 versions per schema; 1,000 schemas per client |
| Throughput | Upload in parallel within the hourly limit; retry 429 and 503 with backoff; poll with backoff or use callbacks |
| Idempotence | Hash the file, keep hash → job ID, and set `customLabel`, so a re-sent mail doesn't create a second job |
| Cost | Count pages × ⌈fields ÷ 50⌉ (premium); keep schemas lean; page ranges (OData V4) process only the pages you choose, but confirm with SAP that metering follows |
| Quality | A labelled test set per document type; field-level accuracy before and after any schema, model or environment change (chapter 12) |
| Personal data | Invoices hold names and bank details; delete jobs after your retention period; leave `dataForRetraining` off unless approved |
| Audit | Keep file, result, corrections and the confirmed values together |

## 14.10 Added by Claude, not from the sources

- **Keep schemas in Git.** Fields and descriptions are prompt and contract at once. Create them through the API in your pipeline (chapter 42), not by hand in the UI.
- **Pair callbacks with a sweeper.** Callbacks are sent once with no retry, so poll every few minutes for jobs still `PENDING` after twice the usual time.
- **Measure per field, not per document.** "95% of documents correct" hides that `taxAmount` is wrong on every third one. Track accuracy and review rate per field and per supplier.
- **Expect a new layout to raise the review rate.** A jump for one supplier usually means a new layout. Add a template or review the descriptions rather than lowering thresholds.

## 14.11 Interview corner

**What interviewers listen for:** knowing both API generations, request and result handling, honest treatment of confidence, checks before posting, cost by pages and fields, and when an LLM is the better tool.

### 🟢 Basic

<details class="qa"><summary>Walk through extracting an invoice with Document AI from code.</summary>

- Token from `uaa.url` + `/oauth/token`; upload file + options to `{url}/document-information-extraction/v1/document/jobs`.
- Poll `GET /document/jobs/{id}` until `DONE` or `FAILED` (or use the callback destination), then read header fields and line items.
- *Stronger answer:* add retry on 429/503, backoff, checks before posting, and ground truth + confirm after review.

</details>

<details class="qa"><summary>What is the difference between value and rawValue?</summary>

- `rawValue` is the text as printed; `value` is standardised (ISO dates, numbers).
- Use `value` for processing, `rawValue` for showing a reviewer what was read.
- *Stronger answer:* a correct `value` with an odd `rawValue` (like `553,50`) is normal; checks belong on `value`.

</details>

### 🟡 Intermediate

<details class="qa"><summary>Can you trust the confidence score?</summary>

- For SAP's machine-learning models, SAP calls it usually reliable; for generative AI, not reliable, and coordinates may be wrong.
- Use business checks (sums, master data, duplicates) as the real gate.
- *Stronger answer:* calibrate thresholds per field on a labelled set and watch the review rate over time.

</details>

<details class="qa"><summary>How do you extract a document type SAP has no model for?</summary>

- A custom schema with `auto` fields and an empty default extractor (generative AI, premium), or a template for fixed forms.
- Write field descriptions as prompts: plain English, synonyms, format.
- *Stronger answer:* compare with an LLM through orchestration on the same test set, and count cost as pages × ⌈fields ÷ 50⌉.

</details>

### 🔴 Senior

<details class="qa"><summary>Design inbound invoice processing for 20,000 invoices a month.</summary>

- Channels (mail, upload) → hash and dedupe → Document AI with SAP's invoice schema → callback plus sweeper.
- Checks: sums, tax ID match, duplicates, PO match; clean invoices posted via released APIs, others to review with ground truth fed back.
- Metrics per field and supplier; cost by pages; retention and deletion for personal data.
- *Stronger answer:* start with S/4HANA's own inbound integration if it fits, and build only the gaps.

</details>

> [!TIP]
> **🧩 Design question:** Logistics receives 3,000 delivery notes a week from 200 suppliers, half as photos from drivers' phones. Goods receipts must be posted against POs the same day. Choose the extraction method, schema fields, checks and review flow, and estimate the monthly document count.

## Cheat sheet

| Need | Value |
|---|---|
| Token | `POST {uaa.url}/oauth/token` (client credentials, 12 h) or `{uaa.certurl}` with X.509 |
| Upload | `POST {url}/document-information-extraction/v1/document/jobs`, multipart `file` + `options` |
| Result | `GET .../document/jobs/{id}?extractedValues=true` → `PENDING` / `DONE` / `FAILED` |
| Correct and close | `POST .../document/jobs/{id}` (ground truth), `POST .../document/jobs/{id}/confirm` |
| Gen-AI schema | `POST /schemas` → `POST .../versions/1/fields` (`setup.type` `auto`, `defaultExtractor` `{}`) → `.../activate` |
| Callback | Destination `document-information-extraction-callback`, config `activateDocumentNotifications=true` |
| Limits | 50 MB, 100 pages, 10,000 uploads/hour/tenant |
| Premium cost | documents = pages × ⌈fields ÷ 50⌉ |

## Recap

- Two API generations: REST (all editions, documented) and OData V4 (embedded and premium, new features, reference behind sign-in).
- From Python: a small httpx client with token caching, retries and backoff; SAP's Python client is archived.
- Custom documents: schema fields with `auto` and an empty default extractor go to generative AI; descriptions are prompts.
- Confidence helps with ML models; business checks decide what gets posted.
- An LLM through orchestration is a valid alternative without positions, calibrated confidence or a review loop.

## Practice

1. Change `dox_rest_extract.py` to upload two files in parallel with a thread pool, keeping the 429 retry.
2. In `dox_genai_schema.py`, add a field `carrierName` with a description that tells it apart from `senderName`.
3. Add a check to `dox_validate.py` that rejects invoices whose currency differs from the vendor's usual currency.
4. Estimate the monthly premium documents for 5,000 two-page invoices with a 45-field schema, then with 55 fields.

## How this chapter was checked

- **Read in full on 20 Dec 2026:**
  - SAP Help, SAP Document AI, REST API:
    - the overview and *Development*
    - *Get Access Token*, *Capabilities API*
    - *Upload Document*, *Get Result*, *Save Ground Truth*, *Confirm Document*
    - *Create Schema*, *Add Fields to Schema Version*, *Activate Schema Version*
    - *Common Request Headers*, *Common Status and Error Codes*
    - *Notifications*, *Callback Request Examples*, *Supported Authentication Methods*
    - *Technical Constraints*
    - *General Recommendations and Limitations* (templates)
    - the best practices for machine-learning and generative AI extraction
  - SAP Help, workspace and OData V4:
    - the overview, *Concepts*, *Enable X.509 Authentication*
    - the *Extraction* and *Extraction Result* workflow nodes
    - *Pull Connectors and Document Grounding*
    - *What's New* (all 2026 entries)
  - SAP Help, generative AI hub: *Templating* (image and PDF input), *Image Support* (prompt optimization)
  - GitHub, `SAP-archive/business-document-processing` (README, API reference, showcase notebook); PyPI, `sap-business-document-processing`
  - SAP Community post on Document AI extraction (Sep 2026)
- **Reused** from pages read fully on 9 Dec 2026 for the SAP Document AI book: the metering rules (*Blocks of 100 Documents*, base and premium).
- **Not read:**
  - the OData V4 API reference on the SAP Business Accelerator Hub (needs SAP ID sign-in)
  - *Processing Settings*
  - *Delete Document*, *Post Catalog*, *Enrichment Parameter*
  - SAP's Document AI PDF (a download)
  - SAP Learning had no lesson with Document AI code; only two recorded live sessions turned up
- **Inspected:** the installed client `sap-business-document-processing` 0.4.1 (endpoints, payload builders, polling, retry, exceptions) and `gen_ai_hub.orchestration_v2` file and image items in SDK 7.6.0.
- **Run with Python 3.12:**
  - `dox_rest_extract.py` (httpx 0.29), `dox_genai_schema.py` (the client) and `llm_extract.py` (SDK 7.6.0) against local stand-ins
  - `dox_validate.py` on made-up results
  - outputs as shown
  - The stand-ins return fixed answers, so the scripts prove request shapes and control flow, not extraction quality.
- **Run on 22 Dec 2026:** the X.509 snippet in 14.3, with httpx 0.29, against a local HTTPS server. A throwaway certificate authority signed both the server's and the client's certificate, and the server refused a caller without one. The call and the print were added. It was not tried against SAP.
- **Corrected on 22 Dec 2026:** httpx 0.28 took `cert=` out of `httpx.post()` but only deprecated it in `httpx.Client()` (changelog, source code, and a test). The chapter first said it was dropped.
- **Differences in SAP's material, handled above:**
  - upload option types versus examples
  - swapped header descriptions
  - `schemaVersion` wording
  - editions for generative AI
  - no `RUNNING` status
  - `documentNumber` typed as number in one example and string in the capabilities
  - the templating page's PDF wording and broken JSON
  - product naming: SAP Document AI, with old *Document Information Extraction* paths

## Sources and further reading

**SAP Help: SAP Document AI**
- *SAP Document AI Basic UI and REST APIs*: https://help.sap.com/docs/document-ai/sap-document-ai/sap-document-ai-version-1-base-edition-and-premium-edition
- *Upload Document*: https://help.sap.com/docs/document-ai/sap-document-ai/upload-document
- *Get Result*: https://help.sap.com/docs/document-ai/sap-document-ai/get-result
- *Add Fields to Schema Version*: https://help.sap.com/docs/document-ai/sap-document-ai/add-fields-to-schema-version
- *Extraction Using Generative AI: Best Practices*: https://help.sap.com/docs/document-ai/sap-document-ai/extraction-using-generative-ai-premium-edition-best-practices
- *Technical Constraints*: https://help.sap.com/docs/document-ai/sap-document-ai/technical-constraints
- *Notifications*: https://help.sap.com/docs/document-ai/sap-document-ai/notifications
- *Enable X.509 Authentication*: https://help.sap.com/docs/document-ai/sap-document-ai/enable-x-509-authentication
- *SAP Document AI Workspace and ODATA V4 APIs*: https://help.sap.com/docs/document-ai/sap-document-ai/sap-document-ai-version-2-embedded-edition-and-premium-edition
- *What's New for SAP Document AI*: https://help.sap.com/docs/document-ai/sap-document-ai/what-s-new-for-sap-document-ai

**Generative AI hub**
- SAP Help, orchestration *Templating* (image and PDF input): https://help.sap.com/docs/sap-ai-core/generative-ai/templating-3e2ea66d870043c6b0046ce41850c87e

**Python client**
- GitHub, *business-document-processing* (archived): https://github.com/SAP-archive/business-document-processing
- PyPI, *sap-business-document-processing*: https://pypi.org/project/sap-business-document-processing/
- httpx, *Changelog* (0.28: the `cert` argument): https://github.com/encode/httpx/blob/master/CHANGELOG.md

**In this library**
- [SAP Document AI](../sap-document-ai/what-is-sap-document-ai.md): product, plans, metering and UI

Previous: [Tabular AI: SAP-RPT and TabPFN](tabular-ai-rpt-tabpfn.md) · Next: [Custom models on AI Core](custom-models-ai-core.md)
