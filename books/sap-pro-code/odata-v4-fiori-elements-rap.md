# OData V4 services and Fiori elements from RAP

*Chapter 20's purchase order business object becomes two services: a draft-enabled OData V4 UI service that Fiori elements turns into a list report and object page, and a stable non-draft Web API for other programs. Then a Python client calls the Web API, with CSRF tokens, ETags and the release action, tested against a local stand-in.*

## 21.1 The service stack in five bullets

- **Projection first:**
  - the business object stays service-agnostic
  - each service gets a projection with the elements, behavior and UI details it needs
  - one business object can have several: here a UI service and a Web API
- **A service definition says what is exposed,** independent of the protocol.
- **A service binding adds the protocol:**
  - OData V2 or V4, as a UI service or a Web API (and InA or SQL)
  - SAP says to use OData V4 for transactional services wherever possible
- **Fiori elements builds the app from annotations:** a list report and object page from `@UI` annotations, with no UI code. On OData V4 it fully supports only draft-enabled business objects.
- **Other programs use the Web API:** the same business logic, without UI annotations, under the release contract C2 instead of C1.

```mermaid
flowchart BT
    BO["Business object<br/>ZR_PurchaseOrderTP (draft)"] --> UI["UI projection<br/>ZC_PurchaseOrder + use draft"]
    BO --> API["API projection<br/>ZA_PurchaseOrder (no draft)"]
    UI --> SU["Service definition<br/>ZUI_PurchaseOrder"]
    API --> SA["Service definition<br/>ZPurchaseOrder_API"]
    SU --> BU["Binding: OData V4 - UI"] --> F["Fiori elements<br/>list report + object page"]
    SA --> BA["Binding: OData V4 - Web API"] --> P["Python client<br/>po_client.py"]
```

## 21.2 The projection layer

The UI projection, on the draft-enabled version of chapter 20's business object:

```sql
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Purchase order'
@Metadata.allowExtensions: true
@ObjectModel.semanticKey: ['PurchaseOrder']
@Search.searchable: true
define root view entity ZC_PurchaseOrder
  provider contract transactional_query
  as projection on ZR_PurchaseOrderTP
{
      @Search.defaultSearchElement: true
  key PurchaseOrder,
      @Search.defaultSearchElement: true
      Supplier,
      PurchaseOrderDate,
      PurchaseOrderStatus,
      LocalLastChangedAt,
      _Item : redirected to composition child ZC_PurchaseOrderItem
}
```

```sql
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Purchase order item'
@Metadata.allowExtensions: true
define view entity ZC_PurchaseOrderItem
  as projection on ZR_PurchaseOrderItemTP
{
  key PurchaseOrder,
  key PurchaseOrderItem,
      Material,
      NetPriceAmount,
      DocumentCurrency,
      OrderQuantity,
      OrderQuantityUnit,
      DeliveryDate,
      LocalLastChangedAt,
      _PurchaseOrder : redirected to parent ZC_PurchaseOrder
}
```

```sql
projection;
strict ( 2 );
use draft;

define behavior for ZC_PurchaseOrder alias PurchaseOrder
{
  use create;
  use update;
  use delete;
  use etag;

  use action release;

  use action Edit;
  use action Activate;
  use action Discard;
  use action Resume;
  use action Prepare;

  use association _Item { create; with draft; }
}

define behavior for ZC_PurchaseOrderItem alias Item
{
  use update;
  use delete;
  use etag;

  use association _PurchaseOrder { with draft; }
}
```

*Syntax-checked at ABAP Cloud with abaplint, together with the business object below it. Not run: there's no RAP or OData runtime outside an SAP system (details at the end).*

- **`as projection on`** builds on a business object entity. It creates no extra SQL view.
  - The root stays a root (`define root view entity`), and every parent of a projected entity is projected too.
  - The keys must be the same, in the same order.
- **Provider contract:**
  - `provider contract transactional_query` marks the projection layer of a RAP business object; SAP recommends always stating it
  - child views must not have one, because they inherit the parent's
- **Redirects:**
  - compositions are redirected to the new children (`redirected to composition child`), and the child points back with `redirected to parent`
  - add the redirects once all projection views of the tree exist
- **Annotations:**
  - element annotations of the base views are inherited; header annotations aren't
  - giving an element a new alias breaks annotations that refer to it, such as the currency of an amount, so repeat them with the alias
- **The UI needs a few extras:**
  - `@ObjectModel.semanticKey` is required for draft indicators in OData V4 Fiori elements
  - `@Search.searchable` with `@Search.defaultSearchElement` enables the search field
  - `@Metadata.allowExtensions: true` lets a metadata extension (21.3) carry the UI annotations
- **The projection behavior definition offers only what it lists:**
  - nothing is inherited from the base by itself: forget `use etag` and OData loses optimistic locking
  - with `use draft`, the draft actions (`Edit`, `Activate`, `Discard`, `Resume`, `Prepare`) must be listed, and the associations need `with draft`
  - locking, authorization and feature control come from the business object and can't be overridden

The Web API projection is the same shape without draft, as SAP's guide and an SAP author's May 2026 post on reusing RAP services show:

```sql
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Purchase order (API)'
define root view entity ZA_PurchaseOrder
  provider contract transactional_query
  as projection on ZR_PurchaseOrderTP
{
  key PurchaseOrder,
      Supplier,
      PurchaseOrderDate,
      PurchaseOrderStatus,
      LocalLastChangedAt,
      _Item : redirected to composition child ZA_PurchaseOrderItem
}
```

```sql
projection;
strict ( 2 );

define behavior for ZA_PurchaseOrder alias PurchaseOrder
{
  use create;
  use update;
  use delete;
  use etag;

  use action release;

  use association _Item { create; }
}

define behavior for ZA_PurchaseOrderItem alias Item
{
  use update;
  use delete;
  use etag;

  use association _PurchaseOrder;
}
```

- **`ZA_`** follows the virtual data model's prefix for remote API views (chapter 19).
- **No UI annotations here:** a Web API's metadata carries none.

## 21.3 UI annotations in metadata extensions

```sql
@Metadata.layer: #CUSTOMER
@UI.headerInfo: { typeName: 'Purchase Order',
                  typeNamePlural: 'Purchase Orders',
                  title: { type: #STANDARD, value: 'PurchaseOrder' } }
annotate entity ZC_PurchaseOrder with
{
  @UI.facet: [ { id: 'General', purpose: #STANDARD, type: #IDENTIFICATION_REFERENCE, label: 'General', position: 10 },
               { id: 'Items', purpose: #STANDARD, type: #LINEITEM_REFERENCE, label: 'Items', position: 20, targetElement: '_Item' } ]

  @UI.lineItem: [ { position: 10, importance: #HIGH },
                  { type: #FOR_ACTION, dataAction: 'release', label: 'Release' } ]
  @UI.identification: [ { position: 10 },
                        { type: #FOR_ACTION, dataAction: 'release', label: 'Release' } ]
  @UI.selectionField: [ { position: 10 } ]
  PurchaseOrder;

  @UI.lineItem: [ { position: 20, importance: #HIGH } ]
  @UI.identification: [ { position: 20 } ]
  @UI.selectionField: [ { position: 20 } ]
  Supplier;

  @UI.lineItem: [ { position: 30 } ]
  @UI.identification: [ { position: 30 } ]
  PurchaseOrderDate;

  @UI.lineItem: [ { position: 40, importance: #HIGH } ]
  @UI.identification: [ { position: 40 } ]
  @UI.selectionField: [ { position: 30 } ]
  PurchaseOrderStatus;

  @UI.hidden: true
  LocalLastChangedAt;
}
```

```sql
@Metadata.layer: #CUSTOMER
@UI.headerInfo: { typeName: 'Item',
                  typeNamePlural: 'Items',
                  title: { type: #STANDARD, value: 'PurchaseOrderItem' } }
annotate entity ZC_PurchaseOrderItem with
{
  @UI.facet: [ { id: 'Item', purpose: #STANDARD, type: #IDENTIFICATION_REFERENCE, label: 'Item', position: 10 } ]

  @UI.lineItem: [ { position: 10, importance: #HIGH } ]
  @UI.identification: [ { position: 10 } ]
  PurchaseOrderItem;

  @UI.lineItem: [ { position: 20, importance: #HIGH } ]
  @UI.identification: [ { position: 20 } ]
  Material;

  @UI.lineItem: [ { position: 30 } ]
  @UI.identification: [ { position: 30 } ]
  NetPriceAmount;

  @UI.lineItem: [ { position: 40 } ]
  @UI.identification: [ { position: 40 } ]
  OrderQuantity;

  @UI.lineItem: [ { position: 50 } ]
  @UI.identification: [ { position: 50 } ]
  DeliveryDate;

  @UI.hidden: true
  LocalLastChangedAt;
}
```

- **`annotate entity ... with`** is stored as a metadata extension (DDLX):
  - `@Metadata.layer` is mandatory; `#CUSTOMER` has the highest priority
  - annotations in a metadata extension override those in the view
  - arrays need brackets, and only annotations SAP allows in metadata extensions may be used
- **What each annotation does:**

| Annotation | Fiori elements shows it as |
|---|---|
| `@UI.headerInfo` (before `annotate`) | Object page title (`typeName`, `title`) and list table header (`typeNamePlural`) |
| `@UI.lineItem` | A column in the list report table, in `position` order |
| `@UI.selectionField` | A field in the filter bar |
| `@UI.identification` | A field on the object page (with a `#IDENTIFICATION_REFERENCE` facet) |
| `@UI.facet` | Object page sections: `#IDENTIFICATION_REFERENCE` as a form, `#LINEITEM_REFERENCE` with `targetElement` as a table of related items |
| `{ type: #FOR_ACTION, dataAction: 'release' }` | A button for the action: in the table toolbar (`lineItem`) or the object page header (`identification`) |
| `@UI.hidden` | Not shown |

- **Action buttons:** `dataAction` is the action's name in the behavior definition. It sits on any element; the button's place is fixed.
- **Value helps:** they come from `@Consumption.valueHelpDefinition` in the projection view, pointing to a value help view, and the service definition exposes that view too.

## 21.4 Service definition and binding

```sql
@EndUserText.label: 'Purchase orders (Fiori UI)'
@ObjectModel.leadingEntity.name: 'ZC_PurchaseOrder'
define service ZUI_PurchaseOrder provider contracts odata_v4_ui {
  expose ZC_PurchaseOrder     as PurchaseOrder;
  expose ZC_PurchaseOrderItem as Item;
}
```

```sql
@EndUserText.label: 'Purchase orders (Web API)'
@ObjectModel.leadingEntity.name: 'ZA_PurchaseOrder'
define service ZPurchaseOrder_API provider contracts odata_v4_webapi {
  expose ZA_PurchaseOrder     as PurchaseOrder;
  expose ZA_PurchaseOrderItem as Item;
}
```

*abaplint checks only the names of service definitions; 21.7 checks what they expose.*

- **What a service definition does:**
  - it exposes entities under alias names, which become the entity sets
  - it should expose the whole composition tree; no syntax check enforces this
  - `provider contracts odata_v4_ui` or `odata_v4_webapi` switches on stricter checks and must match the binding
- **The service binding is created in ADT,** not written as source:
  - choose the binding type (OData V4 - UI here, OData V4 - Web API for the API), activate, then **Publish**
  - the type can't be changed later
  - SAP's naming is `UI_..._O4` and `API_..._O4`
- **Publishing makes the service local to the current system.**
  - The binding editor then shows the entity sets and a **Service URL** link to `$metadata`.
  - On premise, bindings and their generated objects can't be transported; quality and production systems use SAP Gateway's tools.
- **Preview:** select an entity set and choose **Preview** for a Fiori elements preview, a lightweight list report with search, filters, draft and actions. It's for testing, not a deployable app.

| | UI service | Web API |
|---|---|---|
| UI annotations, value helps, side effects, feature control in metadata | Yes | No |
| Fiori elements preview | Yes | No |
| Release contract | C1 | C2 |
| Consumers | Fiori elements and other UIs | Other programs, unknown consumers |

- **For external consumers:**
  - in ABAP Cloud a communication scenario and communication arrangement give the endpoint and the user
  - always use the URLs the arrangement shows
- **Delta queries (`$deltatoken`)** aren't supported out of the box.

## 21.5 OData V4 from the outside

| Request | Form | Notes |
|---|---|---|
| Metadata | `GET $metadata` | Entity types, keys, navigation, actions (XML) |
| Collection | `GET PurchaseOrder?$filter=Supplier eq '0000100042'&$orderby=PurchaseOrder desc&$top=20&$count=true` | `@odata.count` counts all matches, ignoring `$top` and `$skip` |
| One entity | `GET PurchaseOrder('4500000001')?$expand=_Item` | Single key: the value only; composite: `Item(PurchaseOrder='…',PurchaseOrderItem='…')` |
| Change | `PATCH PurchaseOrder('…')` with `If-Match: <etag>` | 200 or 204; read-only values are ignored |
| Bound action | `POST PurchaseOrder('…')/<namespace>.release` with body `{}` | `If-Match` makes it run only on the version you saw |
| Create | `POST PurchaseOrder` | 201 with a `Location` header |

- **Literals and options:**
  - strings are quoted, and a quote inside one is doubled: `('O''Neil')`
  - `$skip` is applied before `$top`
  - a service must reject query options it doesn't support
- **ETags:**
  - every entity carries `@odata.etag`
  - a change without `If-Match` gets 428 Precondition Required, and one with an outdated ETag gets 412 Precondition Failed
  - in both cases nothing is changed
- **CSRF tokens (SAP Gateway):**
  - send `X-CSRF-Token: Fetch` on a GET and keep the session cookie
  - send the token with every change; without it the answer is 403 with `X-CSRF-Token: Required`
  - tokens exist only after authentication
- **Errors** come as JSON: `{"error": {"code": ..., "message": ..., "target": ..., "details": [...]}}`.
- **The action name** is qualified with the service's namespace. In RAP services SAP's samples show the pattern `com.sap.gateway.srvd.<service definition>.v0001`. The client below reads it from `$metadata` instead of hard-coding it.

## 21.6 A Python client for the Web API

```python
# po_client.py: a Python client for the purchase order Web API (OData V4) of chapter 21
import xml.etree.ElementTree as ET
import httpx

class ODataError(Exception):
    def __init__(self, status: int, code: str, message: str):
        super().__init__(f"{status} {code}: {message}")
        self.status, self.code, self.message = status, code, message

class PurchaseOrderAPI:
    """service_root: the Service URL shown in the service binding (or the communication arrangement)."""

    def __init__(self, service_root: str, auth=None, http: httpx.Client | None = None):
        self.http = http or httpx.Client(base_url=service_root.rstrip("/") + "/", auth=auth,
                                         headers={"Accept": "application/json", "OData-Version": "4.0"})
        self.token = None
        schema = ET.fromstring(self.http.get("$metadata").content).find(".//{*}Schema")
        self.namespace = schema.get("Namespace")            # e.g. com.sap.gateway.srvd.<service>.v0001
        self.actions = [a.get("Name") for a in schema.findall("{*}Action") if a.get("IsBound") == "true"]

    @staticmethod
    def key(value: str) -> str:                             # OData key predicate: quotes doubled inside strings
        return "('" + value.replace("'", "''") + "')"

    def _check(self, response: httpx.Response) -> httpx.Response:
        if response.status_code >= 400:
            err = response.json().get("error", {}) if response.content else {}
            raise ODataError(response.status_code, err.get("code", ""), err.get("message", response.reason_phrase))
        return response

    def _fetch_token(self):
        response = self.http.get("", headers={"X-CSRF-Token": "Fetch"})   # session cookie is kept by the client
        self.token = response.headers["X-CSRF-Token"]

    def _change(self, method: str, url: str, **kwargs) -> httpx.Response:
        for attempt in (1, 2):
            if self.token is None:
                self._fetch_token()
            headers = {"X-CSRF-Token": self.token, **kwargs.pop("headers", {})}
            response = self.http.request(method, url, headers=headers, **kwargs)
            if response.status_code == 403 and response.headers.get("X-CSRF-Token", "").lower() == "required" and attempt == 1:
                self.token = None                           # token expired with the session: fetch once more
                kwargs["headers"] = {k: v for k, v in headers.items() if k != "X-CSRF-Token"}
                continue
            return self._check(response)

    def orders(self, filter: str | None = None, select: list[str] | None = None, orderby: str | None = None,
               top: int | None = None, count: bool = False):
        params = {"$filter": filter, "$select": ",".join(select) if select else None,
                  "$orderby": orderby, "$top": top, "$count": "true" if count else None}
        data = self._check(self.http.get("PurchaseOrder", params={k: v for k, v in params.items() if v is not None})).json()
        return data["value"], data.get("@odata.count")

    def order(self, purchase_order: str, items: bool = False) -> dict:
        params = {"$expand": "_Item"} if items else {}
        return self._check(self.http.get("PurchaseOrder" + self.key(purchase_order), params=params)).json()

    def change(self, order: dict, **fields) -> dict:        # PATCH with the ETag the order was read with
        url = "PurchaseOrder" + self.key(order["PurchaseOrder"])
        return self._change("PATCH", url, json=fields, headers={"If-Match": order["@odata.etag"]}).json()

    def release(self, order: dict) -> dict:                 # bound action: POST .../Namespace.release, body {}
        url = f"PurchaseOrder{self.key(order['PurchaseOrder'])}/{self.namespace}.release"
        return self._change("POST", url, json={}, headers={"If-Match": order["@odata.etag"]}).json()
```

It ran against a local stand-in for the service (shown below), with this script:

```python
# try_client.py: runs po_client.py against the local stand-in service (test tooling)
import logging, threading
from werkzeug.serving import make_server
import httpx
import odata_standin
from po_client import ODataError, PurchaseOrderAPI

logging.getLogger("werkzeug").setLevel(logging.ERROR)
server = make_server("127.0.0.1", 0, odata_standin.app)
threading.Thread(target=server.serve_forever, daemon=True).start()
api = PurchaseOrderAPI(f"http://127.0.0.1:{server.server_port}/service/")

print("namespace:", api.namespace, "| bound actions:", api.actions)
rows, total = api.orders(filter="Supplier eq '0000100042'", select=["PurchaseOrder", "PurchaseOrderStatus"],
                         orderby="PurchaseOrder desc", count=True)
print(f"orders of 0000100042: {total} ->", [(r["PurchaseOrder"], r["PurchaseOrderStatus"]) for r in rows])
order = api.order("4500000001", items=True)
print("4500000001 items:", [(i["Material"], i["NetPriceAmount"]) for i in order["_Item"]])

changed = api.change(order, PurchaseOrderDate="2026-12-02", PurchaseOrderStatus="R")   # status is read-only
print("changed date:", changed["PurchaseOrderDate"], "| status still:", changed["PurchaseOrderStatus"])
try:
    api.change(order, PurchaseOrderDate="2026-12-03")        # the old ETag from before the change
except ODataError as e:
    print("stale ETag:", e)
raw = httpx.patch(f"http://127.0.0.1:{server.server_port}/service/PurchaseOrder('4500000001')",
                  json={}, headers={"X-CSRF-Token": "none"})
print("no CSRF token:", raw.status_code, "X-CSRF-Token:", raw.headers.get("X-CSRF-Token"))
no_etag = api.http.patch("PurchaseOrder('4500000001')", json={}, headers={"X-CSRF-Token": api.token})
print("no If-Match:", no_etag.status_code, no_etag.json()["error"]["code"])

for po in ("4500000002", "4500000001", "4500000003"):
    try:
        released = api.release(api.order(po))
        print(f"release {po}: status {released['PurchaseOrderStatus']}")
    except ODataError as e:
        print(f"release {po}: refused, {e}")

api.token = "expired"                                       # as after a session timeout
api.change(api.order("4500000002"), PurchaseOrderDate="2026-12-06")
print("after an expired token: change worked, tokens fetched:", odata_standin.stats["token_fetches"])
try:
    api.orders(filter="Supplier eq 0000100042")             # string literal without quotes
except ODataError as e:
    print("malformed filter:", e)
server.shutdown()
```

Output:

```text
namespace: com.sap.gateway.srvd.zpurchaseorder_api.v0001 | bound actions: ['release']
orders of 0000100042: 2 -> [('4500000002', 'N'), ('4500000001', 'N')]
4500000001 items: [('PAPER-A4', 4.4)]
changed date: 2026-12-02 | status still: N
stale ETag: 412 PRECONDITION_FAILED: The purchase order was changed by someone else
no CSRF token: 403 X-CSRF-Token: Required
no If-Match: 428 PRECONDITION_REQUIRED
release 4500000002: refused, 400 RELEASE_REFUSED: 1 error(s), first in item 10: Price 5.50 is 25.0% off the agreed 4.40
release 4500000001: status R
release 4500000003: refused, 400 RELEASE_REFUSED: Purchase order is already released
after an expired token: change worked, tokens fetched: 2
malformed filter: 400 INVALID_FILTER: Invalid filter expression: Supplier eq 0000100042
```

✅ *Verified: run with Python 3.12 against the local stand-in, every request and error path (details at the end).*

- **The CSRF handling is automatic:**
  - the first change fetches a token, and httpx keeps the session cookie
  - a 403 with `X-CSRF-Token: Required` (an expired session) fetches a new token once and retries
- **ETags travel with the data:**
  - `change` and `release` take the order as read, so its `@odata.etag` goes into `If-Match`
  - a 412 means "read again, then decide"; the client never retries a change blindly
- **Errors become one exception type** with the HTTP status, the service's error code and its message, so the caller can show the reason, as with the price check from chapter 17.
- **The service root comes from outside:** paste the Service URL from the binding, or the communication arrangement's URL. None of SAP's pages read for this chapter state the OData V4 URL format, so the client doesn't assume one.

The stand-in service used for the run, as test tooling:

```python
# odata_standin.py: a local stand-in for the purchase order Web API service (test tooling, not SAP code).
# It follows the OData V4 standard (keys, query options, ETags, bound actions, errors) and SAP Gateway's
# CSRF handshake, and applies chapter 20's release rules, so a client can be tested without an SAP system.
import hashlib, json, re, secrets
from flask import Flask, Response, request

NS = "com.sap.gateway.srvd.zpurchaseorder_api.v0001"       # the namespace pattern of RAP V4 services
AGREED = {("PAPER-A4", "0000100042"): 4.40, ("TONER", "0000100077"): 36.50}
ORDERS = {
    "4500000001": {"Supplier": "0000100042", "PurchaseOrderDate": "2026-12-01", "PurchaseOrderStatus": "N",
                   "_Item": [{"PurchaseOrderItem": "00010", "Material": "PAPER-A4", "NetPriceAmount": 4.40, "OrderQuantity": 50}]},
    "4500000002": {"Supplier": "0000100042", "PurchaseOrderDate": "2026-12-05", "PurchaseOrderStatus": "N",
                   "_Item": [{"PurchaseOrderItem": "00010", "Material": "PAPER-A4", "NetPriceAmount": 5.50, "OrderQuantity": 20}]},
    "4500000003": {"Supplier": "0000100077", "PurchaseOrderDate": "2026-12-07", "PurchaseOrderStatus": "R",
                   "_Item": [{"PurchaseOrderItem": "00010", "Material": "TONER", "NetPriceAmount": 36.50, "OrderQuantity": 4}]},
}
FIELDS = ["PurchaseOrder", "Supplier", "PurchaseOrderDate", "PurchaseOrderStatus"]
READ_ONLY = {"PurchaseOrder", "PurchaseOrderStatus"}
METADATA = f"""<?xml version="1.0" encoding="utf-8"?>
<edmx:Edmx Version="4.0" xmlns:edmx="http://docs.oasis-open.org/odata/ns/edmx"><edmx:DataServices>
<Schema Namespace="{NS}" xmlns="http://docs.oasis-open.org/odata/ns/edm">
 <EntityType Name="PurchaseOrderType"><Key><PropertyRef Name="PurchaseOrder"/></Key>
  {''.join(f'<Property Name="{f}" Type="Edm.String"/>' for f in FIELDS)}
  <NavigationProperty Name="_Item" Type="Collection({NS}.ItemType)"/></EntityType>
 <EntityType Name="ItemType"><Key><PropertyRef Name="PurchaseOrderItem"/></Key>
  <Property Name="PurchaseOrderItem" Type="Edm.String"/><Property Name="Material" Type="Edm.String"/>
  <Property Name="NetPriceAmount" Type="Edm.Decimal"/><Property Name="OrderQuantity" Type="Edm.Decimal"/></EntityType>
 <Action Name="release" IsBound="true"><Parameter Name="_it" Type="{NS}.PurchaseOrderType"/>
  <ReturnType Type="{NS}.PurchaseOrderType"/></Action>
 <EntityContainer Name="Container"><EntitySet Name="PurchaseOrder" EntityType="{NS}.PurchaseOrderType"/></EntityContainer>
</Schema></edmx:DataServices></edmx:Edmx>"""

app = Flask(__name__)
sessions = {}                                              # cookie value -> CSRF token
stats = {"token_fetches": 0}

def reply(body=None, status=200, headers=None):
    response = Response(json.dumps(body) if body is not None else "", status=status,
                        content_type="application/json" if body is not None else None)
    response.headers["OData-Version"] = "4.0"
    for k, v in (headers or {}).items():
        response.headers[k] = v
    return response

def error(status, code, message):
    return reply({"error": {"code": code, "message": message}}, status)

def etag(po):
    data = json.dumps(ORDERS[po], sort_keys=True).encode()
    return 'W/"' + hashlib.sha1(data).hexdigest()[:12] + '"'

def entity(po, expand=False, select=None):
    row = {"@odata.etag": etag(po), "PurchaseOrder": po, **{k: v for k, v in ORDERS[po].items() if k != "_Item"}}
    if select:
        row = {k: v for k, v in row.items() if k in select or k.startswith("@")}
    if expand:
        row["_Item"] = ORDERS[po]["_Item"]
    return row

def matches(row, expression):                              # supports: prop eq|ne|gt|lt 'value' [and ...]
    for part in re.split(r"\s+and\s+", expression):
        m = re.fullmatch(r"(\w+)\s+(eq|ne|gt|lt)\s+'((?:[^']|'')*)'", part.strip())
        if not m:
            raise ValueError(part)
        name, op, value = m.group(1), m.group(2), m.group(3).replace("''", "'")
        left = str(row.get(name, ""))
        if not {"eq": left == value, "ne": left != value, "gt": left > value, "lt": left < value}[op]:
            return False
    return True

@app.before_request
def csrf():                                                 # SAP Gateway: fetch on GET, required on changes
    cookie = request.cookies.get("sap-XSRF_DEV_100")
    if request.method == "GET" and request.headers.get("X-CSRF-Token", "").lower() == "fetch":
        return None
    if request.method in ("POST", "PATCH", "PUT", "DELETE"):
        if cookie not in sessions or request.headers.get("X-CSRF-Token") != sessions[cookie]:
            return reply(None, 403, {"X-CSRF-Token": "Required"})

@app.after_request
def hand_out_token(response):
    if request.method == "GET" and request.headers.get("X-CSRF-Token", "").lower() == "fetch":
        cookie, token = secrets.token_hex(8), secrets.token_hex(12)
        sessions[cookie] = token
        stats["token_fetches"] += 1
        response.headers["X-CSRF-Token"] = token
        response.set_cookie("sap-XSRF_DEV_100", cookie)
    return response

@app.get("/service/")
def root():
    return reply({"value": [{"name": "PurchaseOrder", "url": "PurchaseOrder"}]})

@app.get("/service/$metadata")
def metadata():
    return Response(METADATA, content_type="application/xml", headers={"OData-Version": "4.0"})

@app.get("/service/PurchaseOrder")
def collection():
    allowed = {"$filter", "$select", "$orderby", "$top", "$skip", "$count", "$expand"}
    if set(request.args) - allowed:                         # OData: reject unsupported system query options
        return error(400, "UNSUPPORTED_OPTION", f"Query option {sorted(set(request.args) - allowed)[0]} is not supported")
    rows = [entity(po) for po in sorted(ORDERS)]
    try:
        if "$filter" in request.args:
            rows = [r for r in rows if matches(r, request.args["$filter"])]
    except ValueError as e:
        return error(400, "INVALID_FILTER", f"Invalid filter expression: {e}")
    for key in reversed(request.args.get("$orderby", "").split(",")):
        if key.strip():
            name, *direction = key.split()
            rows.sort(key=lambda r: r.get(name, ""), reverse=direction == ["desc"])
    total = len(rows)
    skip, top = int(request.args.get("$skip", 0)), request.args.get("$top")
    rows = rows[skip:skip + int(top)] if top else rows[skip:]
    select = request.args.get("$select", "").split(",") if "$select" in request.args else None
    rows = [entity(r["PurchaseOrder"], request.args.get("$expand") == "_Item", select) for r in rows]
    body = {"@odata.context": "$metadata#PurchaseOrder", "value": rows}
    if request.args.get("$count") == "true":
        body["@odata.count"] = total
    return reply(body)

@app.route("/service/PurchaseOrder('<po>')", methods=["GET", "PATCH"])
def single(po):
    if po not in ORDERS:
        return error(404, "NOT_FOUND", f"Purchase order {po} not found")
    if request.method == "GET":
        return reply(entity(po, request.args.get("$expand") == "_Item"), headers={"ETag": etag(po)})
    if "If-Match" not in request.headers:                   # OData: ETag required but not sent
        return error(428, "PRECONDITION_REQUIRED", "This entity requires an If-Match header")
    if request.headers["If-Match"] not in (etag(po), "*"):
        return error(412, "PRECONDITION_FAILED", "The purchase order was changed by someone else")
    changes = {k: v for k, v in request.get_json().items() if k in FIELDS and k not in READ_ONLY}
    ORDERS[po].update(changes)                               # read-only values are ignored, as the standard says
    return reply(entity(po), headers={"ETag": etag(po)})

@app.post(f"/service/PurchaseOrder('<po>')/{NS}.release")
def release(po):                                            # chapter 20's release rules
    if po not in ORDERS:
        return error(404, "NOT_FOUND", f"Purchase order {po} not found")
    if "If-Match" in request.headers and request.headers["If-Match"] not in (etag(po), "*"):
        return error(412, "PRECONDITION_FAILED", "The purchase order was changed by someone else")
    order = ORDERS[po]
    if order["PurchaseOrderStatus"] == "R":
        return error(400, "RELEASE_REFUSED", "Purchase order is already released")
    errors = []
    for item in order["_Item"]:
        agreed = AGREED.get((item["Material"], order["Supplier"]))
        deviation = (item["NetPriceAmount"] - agreed) * 100 / agreed if agreed else 0
        if abs(deviation) > 20:
            errors.append(f"item {int(item['PurchaseOrderItem'])}: Price {item['NetPriceAmount']:.2f} is "
                          f"{deviation:.1f}% off the agreed {agreed:.2f}")
    if errors:
        return error(400, "RELEASE_REFUSED", f"{len(errors)} error(s), first in {errors[0]}")
    order["PurchaseOrderStatus"] = "R"
    return reply(entity(po), headers={"ETag": etag(po)})
```

- **What the stand-in reproduces:**
  - OData V4 keys, `$filter` (with `eq`/`ne`/`gt`/`lt` and `and`), `$select`, `$orderby`, `$top`, `$skip`, `$count`, `$expand`
  - ETags with 412 and 428, the error JSON, the bound action, and the 400 for unsupported options
  - SAP Gateway's CSRF handshake
  - chapter 20's release rules
- **What it simplifies:**
  - its `$metadata` is a shortened CSDL, not SAP's generated document
  - authentication, `$batch`, paging links and draft are left out
- **Not confirmed on SAP's pages:**
  - the 428 for a missing `If-Match`, which comes from the OData standard and was not confirmed for RAP
  - SAP's CSRF pages read are from older releases (7.40 and 1709)

## 21.7 A consistency check for the service layer

abaplint checks the syntax of projections and metadata extensions, but on this service layer it let six mistakes through: an annotation on an element that doesn't exist, a button for an action with a typo, a projection using an action the business object lacks, a redirect to a view that doesn't exist, a projected element the base view lacks, and a service that exposes an order without its items. This check reuses the parsers of chapter 20's `rap_consistency.py`:

```python
# service_consistency.py: cross-check RAP projections, metadata extensions and service definitions
# against the business object below them (uses the parsers of chapter 20's rap_consistency.py)
import glob, os, re
from rap_consistency import cds_elements, cds_targets, parse_bdef

REDIRECT = r"\s*:\s*redirected to (?:composition child |parent )?\w+"

def read(pattern):
    return {os.path.basename(p).split(".")[0]: open(p, encoding="utf-8").read() for p in glob.glob(pattern)}

def check_service(bo: str, service: str) -> list[str]:
    problems = []
    sources = {**read(f"{bo}/*.ddls.asddls"), **read(f"{service}/*.ddls.asddls")}
    elements = {name: {e.lower() for e in cds_elements(re.sub(REDIRECT, "", text, flags=re.I))} for name, text in sources.items()}
    base_bdef = parse_bdef("".join(read(f"{bo}/*.bdef.asbdef").values()))
    base_by_view = {e["view"]: e for e in base_bdef.values()}
    base_text = "".join(read(f"{bo}/*.bdef.asbdef").values())
    projected = {}

    for name, text in read(f"{service}/*.ddls.asddls").items():      # projection views
        m = re.search(r"as projection on (\w+)", text, re.I)
        if not m:
            continue
        base = projected[name] = m.group(1).lower()
        if base not in elements:
            problems.append(f"{name}: projects {m.group(1)}, which does not exist")
            continue
        redirects = dict(re.findall(r"(_\w+)\s*:\s*redirected to (?:composition child |parent )?(\w+)", text, re.I))
        for element in cds_elements(re.sub(REDIRECT, "", text, flags=re.I)):
            if element.lower() not in elements[base]:
                problems.append(f"{name}: {element} is not an element or association of {m.group(1)}")
        for assoc, target in redirects.items():
            if target.lower() not in sources:
                problems.append(f"{name}: {assoc} is redirected to {target}, which does not exist")

    for text in read(f"{service}/*.bdef.asbdef").values():               # projection behavior definitions
        if re.search(r"^\s*use draft;", text, re.M) and not re.search(r"with draft;", base_text):
            problems.append("projection uses draft, but the business object has no draft")
        for m in re.finditer(r"define behavior for (\w+)(?: alias \w+)?\s*\{(.*?)\n\}", text, re.S | re.I):
            view, body = m.group(1).lower(), m.group(2)
            base = base_by_view.get(projected.get(view, ""))
            if base is None:
                problems.append(f"behavior for {m.group(1)}: no base behavior found")
                continue
            for op in re.findall(r"use (create|update|delete);", body):
                if not re.search(rf"^\s*{op};", base["body"], re.M):
                    problems.append(f"{m.group(1)}: use {op}, but the business object doesn't offer {op}")
            for action in re.findall(r"use action (\w+)", body):
                draft = re.search(rf"draft (?:determine )?action \w*\s*{action}\b|draft (?:determine )?action {action}\b", base["body"])
                if ("action", action.lower()) not in base["ops"] and not draft:
                    problems.append(f"{m.group(1)}: use action {action}, but the business object has no such action")
            for assoc in re.findall(r"use association (_\w+)", body):
                if assoc.lower() not in {a.lower() for a in base["associations"]}:
                    problems.append(f"{m.group(1)}: use association {assoc}, but the business object doesn't declare it")
            if "use etag;" in body and not base["etag"]:
                problems.append(f"{m.group(1)}: use etag, but the business object has no ETag")

    used_actions = {view.lower(): set(re.findall(r"use action (\w+)", body))
                    for text in read(f"{service}/*.bdef.asbdef").values()
                    for view, body in re.findall(r"define behavior for (\w+)(?: alias \w+)?\s*\{(.*?)\n\}", text, re.S | re.I)}
    for text in read(f"{service}/*.ddlx.asddlxs").values():              # metadata extensions
        entity = re.search(r"annotate (?:entity|view) (\w+)", text, re.I).group(1)
        if entity.lower() not in elements:
            problems.append(f"metadata extension for {entity}: no such entity")
            continue
        body = re.sub(r"@[^;]*?(?=\n\s*\w+;)", "", text[text.index("{") + 1:])
        for element in re.findall(r"^\s*(\w+);", body, re.M):
            if element.lower() not in elements[entity.lower()]:
                problems.append(f"metadata extension for {entity}: {element} is not an element")
        for action in sorted(set(re.findall(r"dataAction:\s*'(\w+)'", text))):
            if action not in used_actions.get(entity.lower(), set()):
                problems.append(f"metadata extension for {entity}: button for action '{action}', which the service doesn't offer")
        for target in re.findall(r"targetElement:\s*'(\w+)'", text):
            if target.lower() not in elements[entity.lower()]:
                problems.append(f"metadata extension for {entity}: facet target {target} is not an association")

    for name, text in read(f"{service}/*.srvd.srvdsrv").items():          # service definitions
        exposed = [v.lower() for v in re.findall(r"expose (\w+)", text, re.I)]
        for view in exposed:
            if view not in sources:
                problems.append(f"{name}: exposes {view}, which does not exist")
        for view in exposed:                                             # SAP: expose the whole composition tree
            for target in re.findall(r"redirected to composition child (\w+)", sources.get(view, ""), re.I):
                if target.lower() not in exposed:
                    problems.append(f"{name}: exposes {view} but not its composition child {target}")
    return problems

MISTAKES = [
    ("service/zc_purchaseorder.ddlx.asddlxs", "  Supplier;", "  Suppliers;"),
    ("service/zc_purchaseorder.ddlx.asddlxs", "dataAction: 'release', label: 'Release' } ]\n  @UI.identification",
                                              "dataAction: 'releas', label: 'Release' } ]\n  @UI.identification"),
    ("service/zc_purchaseorder.bdef.asbdef", "  use action release;", "  use action approve;"),
    ("service/zc_purchaseorder.ddls.asddls", "redirected to composition child ZC_PurchaseOrderItem",
                                             "redirected to composition child ZC_PurchaseOrderItemX"),
    ("service/za_purchaseorder.ddls.asddls", "      Supplier,", "      SupplierName,"),
    ("service/zpurchaseorder_api.srvd.srvdsrv", "  expose ZA_PurchaseOrderItem as Item;\n", ""),
]

if __name__ == "__main__":
    print("service layer as written:", check_service("rap", "service") or "no problems")
    import shutil, tempfile
    for path, good, bad in MISTAKES:
        with tempfile.TemporaryDirectory() as tmp:
            for d in ("rap", "service"):
                shutil.copytree(d, f"{tmp}/{d}")
            target = f"{tmp}/{path}"
            text = open(target, encoding="utf-8").read()
            assert good in text, good
            open(target, "w", encoding="utf-8").write(text.replace(good, bad, 1))
            label = bad.strip().splitlines()[0][:48] if bad.strip() else f"removed: {good.strip()}"
            print(f"after '{label}':", "; ".join(check_service(f"{tmp}/rap", f"{tmp}/service")) or "NOT FOUND")
```

Output:

```text
service layer as written: no problems
after 'Suppliers;': metadata extension for ZC_PurchaseOrder: Suppliers is not an element
after 'dataAction: 'releas', label: 'Release' } ]': metadata extension for ZC_PurchaseOrder: button for action 'releas', which the service doesn't offer
after 'use action approve;': ZC_PurchaseOrder: use action approve, but the business object has no such action; metadata extension for ZC_PurchaseOrder: button for action 'release', which the service doesn't offer
after 'redirected to composition child ZC_PurchaseOrder': zc_purchaseorder: _Item is redirected to ZC_PurchaseOrderItemX, which does not exist; zui_purchaseorder: exposes zc_purchaseorder but not its composition child ZC_PurchaseOrderItemX
after 'SupplierName,': za_purchaseorder: SupplierName is not an element or association of ZR_PurchaseOrderTP
after 'removed: expose ZA_PurchaseOrderItem as Item;': zpurchaseorder_api: exposes za_purchaseorder but not its composition child ZA_PurchaseOrderItem
```

✅ *Verified: run with Python 3.12; each mistake was also confirmed to pass abaplint unnoticed (details at the end).*

- **Run it after every generator or AI change.** It cross-checks:
  - projection views against the business object below
  - `use` statements against what the business object offers
  - metadata extensions against elements and actions
  - service definitions against their composition trees
- **Activation in ADT remains the real check.** This one finds these mistakes before a system sees them.

> [!WARNING]
> **⚠️ Pitfalls when exposing RAP services**
> - **`use` inherits nothing.** A missing `use etag` silently drops optimistic locking from the service, and a missing draft action breaks the Fiori app.
> - **Aliases break annotation references.** Re-annotate amounts and units after renaming the currency or unit element.
> - **OData V4 Fiori elements wants draft.** A non-draft UI service on V4 isn't fully supported; keep non-draft for Web APIs.
> - **Published local services don't travel.** On premise, plan the Gateway steps for quality and production systems.
> - **A client without CSRF and ETag handling breaks in production.** It gets 403 and 428 on the first change.

## 21.8 In production

| Concern | Practice |
|---|---|
| Layers | One business object, one projection per service; UI annotations only in UI projections, in metadata extensions |
| Versions | Web APIs versioned and released (C2) before external use; additions as new versions, not breaking changes |
| Security | Communication arrangements with technical users, authentication the scenario supports; HTTPS; authorization in the business object |
| Clients | CSRF token handling, ETag on every change, error messages surfaced, no blind retries of changes |
| UI | Draft-enabled V4 UI services, semantic keys, value helps; the preview for testing, a deployed app for users |
| Checks | ADT activation, the service layer consistency check, tests of the client against a stand-in in CI |

## 21.9 Added by Claude, not from the sources

- **Keep one client class per service, not per screen.** The CSRF, ETag and error handling then live in one place.
- **Test clients against a stand-in in CI, and against the real service in a test system.** The stand-in catches client bugs early; the real service catches the stand-in's simplifications.
- **Log the OData error code, not just the message.** Codes are stable and language-independent, so alerts and dashboards can group by them.
- **Design the Web API for its consumers.** Fewer fields, stable names and explicit actions age better than exposing the UI projection as an API.

## 21.10 Interview corner

**What interviewers listen for:** the projection layer's purpose, UI versus Web API bindings, draft with OData V4, CSRF and ETags, and how annotations become a UI.

### 🟢 Basic

<details class="qa"><summary>What do the service definition and the service binding do?</summary>

- The service definition exposes entities under alias names, independent of protocol.
- The binding adds the protocol (OData V2/V4, UI or Web API, InA, SQL), is published, and gives the service URL.
- *Stronger answer:* one service definition can have several bindings; the binding type can't be changed after creation.

</details>

<details class="qa"><summary>How does Fiori elements know what to show?</summary>

- From UI annotations in the service metadata: `@UI.lineItem` columns, `@UI.selectionField` filters, `@UI.headerInfo` titles, `@UI.facet` sections, `#FOR_ACTION` buttons.
- They're written in metadata extensions on the projection views.
- *Stronger answer:* only UI services carry them; Web APIs don't, which keeps API metadata stable.

</details>

### 🟡 Intermediate

<details class="qa"><summary>Why a projection layer, and why two of them here?</summary>

- The business object stays service-agnostic; each projection exposes what one service needs, with its own annotations and behavior subset.
- Here a draft-enabled UI projection for Fiori elements (V4 needs draft) and a non-draft Web API for programs.
- *Stronger answer:* projections can't add persistent fields or override locking and authorization; nothing is inherited without `use`.

</details>

<details class="qa"><summary>A client's change fails with 403, then 412. What happened?</summary>

- 403 with `X-CSRF-Token: Required`: no valid token; fetch one with `X-CSRF-Token: Fetch` on a GET and keep the cookie.
- 412: the `If-Match` ETag is outdated; someone changed the order; read again, then decide.
- *Stronger answer:* 428 means no `If-Match` at all; the client must always send the ETag it read.

</details>

### 🔴 Senior

<details class="qa"><summary>Expose purchase orders to an external procurement platform. What do you build?</summary>

- A separate non-draft Web API projection and service definition (`odata_v4_webapi`), an OData V4 Web API binding, released under C2.
- A communication scenario and arrangement with a technical user; HTTPS; authorization enforced in the business object.
- A client contract: CSRF, ETags, error codes, versioning rules; a stand-in for the partner's tests.
- *Stronger answer:* check SAP's released purchase order API first (chapter 16) before building your own.

</details>

> [!TIP]
> **🧩 Design question:** Buyers need a Fiori app to create and release orders, and a nightly job must import orders from a supplier portal. Design the projections, services and bindings, say which uses draft, and how each side handles concurrent changes.

## Cheat sheet

| Need | Form |
|---|---|
| Projection root | `define root view entity ZC_X provider contract transactional_query as projection on ZR_X` |
| Child redirects | `_Item : redirected to composition child ZC_Item` / `_Parent : redirected to parent ZC_X` |
| Projection behavior | `projection; strict ( 2 ); use draft;` then `use create; use update; use etag; use action ...;` |
| UI columns / filters / buttons | `@UI.lineItem: [{ position: 10 }]`, `@UI.selectionField`, `{ type: #FOR_ACTION, dataAction: 'a' }` |
| Service | `define service Z_X provider contracts odata_v4_ui { expose ZC_X as X; }` |
| Token | `GET` with `X-CSRF-Token: Fetch`, then send the token and cookie on changes |
| Change | `PATCH X('key')` with `If-Match: <@odata.etag>`; 412 stale, 428 missing |
| Action | `POST X('key')/<namespace>.action` with `{}` |

## Recap

- Projections shape one business object into several services; nothing passes through without `use`.
- Metadata extensions carry the UI; Fiori elements builds list report and object page from them, on OData V4 with draft.
- Service definitions expose, bindings add the protocol and the URL; Web APIs serve other programs.
- OData clients handle CSRF tokens, ETags and error JSON, and read names from `$metadata`.
- Check the service layer's names across files; abaplint checks only syntax.

## Practice

1. Add a value help for `Supplier`: a small view of suppliers, `@Consumption.valueHelpDefinition` in `ZC_PurchaseOrder`, and the view exposed in the UI service.
2. Add a `create` method to `po_client.py` that posts a new order with items, and a create endpoint to the stand-in that returns 201 with `Location`.
3. Extend `service_consistency.py` to warn when a UI projection's behavior definition lacks `use etag` while the business object has an ETag.
4. Change `try_client.py` so that a 412 makes the caller read the order again and repeat the change only if the field it changes is still unchanged.

## How this chapter was checked

- **Read in full on 20 Dec 2026:**
  - SAP Help, RAP development guide:
    - business service, business object projection, CDS projection view, projection behavior definition
    - service definition, service binding, Fiori elements app preview
    - complete UI annotation example, facets, actions for UI consumption
    - projecting draft behavior and data model, publishing a draft UI service, publishing locally, draft actions, draft business object
    - publishing and developing Web APIs
  - ABAP keyword documentation: projection views (transactional query, provider contract, projection list and elements, redirects), `define service`, service provider contracts, `annotate entity`, projection behavior definitions (header, `use`, actions)
  - OASIS OData 4.01 Part 1 (Protocol), Part 2 (URL Conventions) and JSON Format, sections listed in the reader notes
  - SAP Help:
    - *Cross-Site Request Forgery Protection* (SAP Gateway, NW 7.40 SPS19, no longer updated), *CSRF Protection* (ABAP REST library, S/4HANA 1709)
    - *How to Create a Communication Arrangement*
  - SAPUI5 documentation: Fiori elements overview, floorplans, list report, object page, header actions
  - SAP Learning, RAP course: architecture lesson (partly) and *Defining OData UI Services*
  - SAP Community, reusing OData V4 services from RAP for mobile (SAP author, May 2026)
- **Not read:**
  - SAP's pages on value helps, selection fields, header setup, tables and messages in OData V4
  - the UI5 pages on filter bars, sections and table actions
  - any page stating the OData V4 service URL format or confirming RAP's response to a missing `If-Match`
- **Run:**
  - `try_client.py` (client against the stand-in) and `service_consistency.py` with Python 3.12, outputs as shown
- **Syntax-checked with abaplint 2.120.149 at ABAP Cloud** (CDS and behavior definition rules on), with no findings:
  - the two projections, the projection behavior definitions, the metadata extensions and the business object below them
  - abaplint rejected a broken copy of the projection view, projection behavior definition and metadata extension, but let the six mistakes in 21.7 through, confirmed one by one
- **Name-checked only:** the service definitions (abaplint checks only their names; `service_consistency.py` checks their content).
- **Not built:** the service bindings and the Fiori app, which are created in ADT.
- **Not run on an SAP system:** neither the services nor the app.
- **Differences in SAP's material, handled above:**
  - the RAP guide says projection behavior definitions have no implementation, while the keyword documentation allows one, required for new actions
  - the guide's older example uses `annotate view`, the newer `annotate entity`
  - the only service URL format given is OData V2's

## Sources and further reading

**SAP Help, RAP development guide**
- *Business Object Projection*: https://help.sap.com/docs/abap-cloud/abap-rap/business-object-projection
- *Projection Behavior Definition*: https://help.sap.com/docs/abap-cloud/abap-rap/projection-behavior-definition
- *Service Binding*: https://help.sap.com/docs/abap-cloud/abap-rap/service-binding
- *Using Facets to Change the Object Page Layout*: https://help.sap.com/docs/abap-cloud/abap-rap/using-facets-to-change-object-page-layout
- *Enabling Actions for UI Consumption*: https://help.sap.com/docs/abap-cloud/abap-rap/enabling-actions-for-ui-consumption
- *Defining and Publishing a UI Service with Draft Capabilities*: https://help.sap.com/docs/abap-cloud/abap-rap/defining-and-publishing-ui-service-with-draft-capabilities
- *Publishing a Web API*: https://help.sap.com/docs/abap-cloud/abap-rap/publishing-web-api

**ABAP keyword documentation**
- *Projection views, transactional query*: https://help.sap.com/docs/abap-cloud/abap-keywords/cds-ddl-define-view-entity-as-projection-on-transactional-query
- *DEFINE SERVICE*: https://help.sap.com/docs/abap-cloud/abap-keywords/cds-sdl-define-service
- *use, projection and interface BDEF*: https://help.sap.com/docs/abap-cloud/abap-keywords/rap-use-projection-and-interface-bdef

**Standards and UI5**
- OData 4.01 Part 1, Protocol: https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part1-protocol.html
- OData 4.01 Part 2, URL Conventions: https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part2-url-conventions.html
- SAPUI5, *Enabling Actions in the Object Page Header*: https://ui5.sap.com/#/topic/5fe439613f9c4e259015951594c423dc

Previous: [RAP](rap.md) · Next: [Working in ADT and Git](working-in-adt-and-git.md)
