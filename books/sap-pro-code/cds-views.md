# CDS views

*The data models S/4HANA, RAP, OData and ABAP Cloud are built on: view entities, expressions, associations, parameters, access control, SAP's released views and table functions. The purchase order example moves its database source from a hand-written join to CDS views, which are tested with SAP's CDS test double pattern.*

## 19.1 CDS in five bullets

- **A view with meaning.** A CDS view entity is an SQL view defined in source code, with annotations (texts, amounts, authorizations) and associations to related data.
- **View entities replace the old CDS views.** `define view entity` came in 7.55, and `define view` (DDIC-based views with a generated SQL view) is obsolete since 7.57.
- **SAP's data is already modelled.** S/4HANA's virtual data model gives readable views like `I_SalesOrder` on top of its tables. Released ones are the stable way to read SAP data in ABAP Cloud (chapter 3).
- **Access control is declarative.** A role (`define role`) filters every ABAP SQL read of a view by the user's authorizations, with no `AUTHORITY-CHECK` in the code.
- **One model, many consumers.** ABAP SQL, OData services, RAP business objects (chapter 20) and analytics all read the same views.

```mermaid
flowchart BT
    T["Tables<br/>ZPO_HEADER, ZPO_ITEM, ZPO_PRICE"] --> B["Basic views<br/>ZI_PurchaseOrderItem, ZI_AgreedPrice"]
    B --> CO["Composite views<br/>ZI_SupplierOpenQuantity,<br/>ZI_PurchaseOrderItemDue"]
    B --> C["Consumption view<br/>ZC_PurchaseOrderItemCheck"]
    B --> A["ABAP SQL<br/>zcl_po_source_cds"]
    C --> R["OData, RAP, UI<br/>(chapter 20)"]
    D["Roles (DCL)"] -. "filter every<br/>ABAP SQL read" .-> B
```

## 19.2 Anatomy of a view entity

The two basic views of the example read the demo tables from chapter 18, which now carry a currency and a unit:

```sql
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Purchase order item'
@VDM.viewType: #BASIC
define view entity ZI_PurchaseOrderItem
  as select from zpo_item   as Item
    inner join   zpo_header as Header on Header.po_number = Item.po_number
{
  key Item.po_number  as PurchaseOrder,
  key Item.po_item    as PurchaseOrderItem,
      Item.material   as Material,
      Header.supplier as Supplier,
      Header.status   as PurchaseOrderStatus,
      @Semantics.amount.currencyCode: 'DocumentCurrency'
      Item.net_price  as NetPriceAmount,
      Item.currency   as DocumentCurrency,
      @Semantics.quantity.unitOfMeasure: 'OrderQuantityUnit'
      Item.quantity   as OrderQuantity,
      Item.order_unit as OrderQuantityUnit,
      Item.delivery   as DeliveryDate
}
```

```sql
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Agreed price'
@VDM.viewType: #BASIC
define view entity ZI_AgreedPrice
  as select from zpo_price as Price
{
  key Price.material as Material,
  key Price.supplier as Supplier,
      @Semantics.amount.currencyCode: 'DocumentCurrency'
      Price.price    as AgreedPriceAmount,
      Price.currency as DocumentCurrency
}
```

✅ *Verified: both views ran as SQLite views in the unit tests of 19.9 (details at the end).*

- **Names:** the entity name has at most 30 characters, must equal the name of its DDL source, and can't change after transport. CDS sources are edited only in ADT.
- **No `SELECT *`.** List every element. With a join, every element needs its data source prefix (`Item.`, `Header.`), even if the field name is unique.
- **Aliases become the element names** that consumers must use. Literals, expressions, parameters and session variables always need `as`. Inside the view, use `$projection.alias` to refer to one.
- **Keys:**
  - key elements come first, without gaps
  - they document the view and drive access control and `ORDER BY PRIMARY KEY`, but they don't make rows unique
  - if no unique key exists, SAP advises defining none
- **The client is handled for you.** It is never listed, and ABAP SQL adds the condition.
- **Amounts and quantities:**
  - a `CURR` element must name its currency element with `@Semantics.amount.currencyCode` (mandatory in view entities)
  - quantities name their unit with `@Semantics.quantity.unitOfMeasure`
- **Names follow SAP's virtual data model:**
  - CamelCase, no abbreviations
  - a representation term at the end: `NetPriceAmount`, `OrderQuantity`, `DeliveryDate`, `DocumentCurrency`, `OrderIsReleased`
- **`@VDM.viewType: #BASIC`** marks views that read tables directly. Composite views build on basic views, and consumption views on top of those.
- **Migrating old views:**
  - 7.56 brought the reports `RUTDDLS_MIGRATION_CANDIDATES` (can it be migrated?) and `RUTDDLSV2MIGRATION` (migrate), and 7.57 `RUT_WHERE_USE_SQLVIEW`, which finds code still using a generated SQL view name
  - after migration those uses are syntax errors, because view entities have no SQL view

| Release | CDS view entity features (SAP's release news) |
|---|---|
| 7.55 | View entities, `extend view entity`, `$session.user_date` and `user_timezone`, `replace_regexpr` |
| 7.56 | `UNION`, `DISTINCT`, typed literals, `get_numeric_value`, amount and quantity handling in expressions, migration reports |
| 7.57 | DDIC-based views obsolete, view entity buffering, `else null` in `CASE`, more casts, `RUT_WHERE_USE_SQLVIEW` |
| 7.58 | Cardinality in words (`of many to one`), CDS simple and enumerated types, scalar functions |

## 19.3 Expressions and associations

A consumption view that adds the business logic of the price check:

```sql
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Purchase order item check'
@VDM.viewType: #CONSUMPTION
define view entity ZC_PurchaseOrderItemCheck
  as select from ZI_PurchaseOrderItem as Item
  association of many to one ZI_AgreedPrice as _AgreedPrice
    on  _AgreedPrice.Material = Item.Material
    and _AgreedPrice.Supplier = Item.Supplier
{
  key Item.PurchaseOrder,
  key Item.PurchaseOrderItem,
      Item.Material,
      Item.Supplier,
      Item.NetPriceAmount,
      Item.DocumentCurrency,
      Item.OrderQuantity,
      Item.OrderQuantityUnit,
      Item.DeliveryDate,

      -- an amount times a quantity: CURR allows only + and -, so take the numbers and annotate the result
      @Semantics.amount.currencyCode: 'DocumentCurrency'
      get_numeric_value( Item.NetPriceAmount ) * get_numeric_value( Item.OrderQuantity ) as NetAmount,

      case
        when Item.DeliveryDate < $session.system_date then 'X'
        else ' '
      end                                                     as DeliveryIsOverdue,
      dats_days_between( $session.system_date, Item.DeliveryDate ) as DaysUntilDelivery,

      -- path expression: a LEFT OUTER join to the agreed price, built because the field is used
      @Semantics.amount.currencyCode: 'AgreedPriceCurrency'
      _AgreedPrice.AgreedPriceAmount,
      _AgreedPrice.DocumentCurrency                           as AgreedPriceCurrency,

      _AgreedPrice                                            -- exposed: joined only if a consumer asks
}
```

For the two items of 18.8's test, on 12 January 2027, the view returns this (one column per item):

```output
PurchaseOrder        4500000001  4500000001
PurchaseOrderItem    00010       00020
Material             PAPER-A4    TONER
Supplier             0000100042  0000100042
NetPriceAmount       4.70        38.00
DocumentCurrency     EUR         EUR
OrderQuantity        50.000      4.000
OrderQuantityUnit    PAK         PC
DeliveryDate         20270115    20270110
NetAmount            235         152
DeliveryIsOverdue                X
DaysUntilDelivery    3           -2
AgreedPriceAmount    4.40        null
AgreedPriceCurrency  EUR         null
```

✅ *Verified: syntax-checked with abaplint's CDS parser, which rejected a broken copy of each construct. The local test runtime can't execute expressions and associations, so a script rewrote the view as plain SQL, with the association as the `LEFT OUTER` join described below, and SQLite returned these rows (details at the end).*

- **Arithmetic has types:**
  - `/` always returns `DECFLOAT34`
  - `CURR` amounts allow only `+` and `-`, and only with 2 decimals
  - to multiply an amount, take its number with `get_numeric_value( )` (7.56) and annotate the result as an amount again
  - `get_numeric_value( )` accepts only a field of a data source and returns a `DECFLOAT34`, so `NetAmount` has no fixed decimals
- **`CASE`** comes in a simple and a searched form; without `else` the result is null.
- **Date functions** take positional parameters: `dats_days_between( d1, d2 )` is positive when `d2` is later, and `dats_add_days` needs an error mode such as `'FAIL'`.
- **Session variables:**
  - `$session.system_date`, `user`, `system_language`, `user_date`, `user_timezone` and `client`
  - their values are defined only when ABAP SQL reads the view
  - SAP prefers input parameters with `@Environment.systemField` (19.4)
- **Associations are joins on demand:**
  - defining or exposing `_AgreedPrice` creates no join
  - using `_AgreedPrice.AgreedPriceAmount` creates a `LEFT OUTER` join, in the select list and `WHERE`; a path in `FROM` becomes an `INNER` join
  - TONER has no agreed price, so the join keeps its row and fills both price elements with null
- **Cardinality:**
  - write it in words since 7.58 (`of many to one`), or numerically (`[0..1]`, target only) before that
  - leaving it out means many to one
  - it is never checked at runtime, and a wrong one gives undefined results
- **Exposing an association** (naming `_AgreedPrice` in the list) lets consumers follow it. The source fields of its `ON` condition must be in the select list too.
- **To-many paths change the row count.** In `WHERE` the path must be unique: a to-one association, or a filter declared unique with `[1: ...]`.

## 19.4 Aggregation and parameters

```sql
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Open quantity per supplier'
@VDM.viewType: #COMPOSITE
define view entity ZI_SupplierOpenQuantity
  as select from ZI_PurchaseOrderItem as Item
{
  key Item.Supplier,
  key Item.OrderQuantityUnit,
      @Semantics.quantity.unitOfMeasure: 'OrderQuantityUnit'
      sum( Item.OrderQuantity ) as OpenQuantity,
      count( * )                as NumberOfItems
}
where Item.PurchaseOrderStatus = 'R'
group by Item.Supplier, Item.OrderQuantityUnit
```

On 18.4's sample orders, with units added, it returns:

```output
Supplier    OrderQuantityUnit  OpenQuantity  NumberOfItems
0000100042  PAK                50.000        1
0000100042  PC                 14.000        2
0000100077  PC                 80.000        2
```

```sql
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Purchase order items due'
@VDM.viewType: #COMPOSITE
define view entity ZI_PurchaseOrderItemDue
  with parameters
    @Environment.systemField: #SYSTEM_DATE
    P_KeyDate : abap.dats
  as select from ZI_PurchaseOrderItem as Item
{
  key Item.PurchaseOrder,
  key Item.PurchaseOrderItem,
      Item.Supplier,
      Item.DeliveryDate,
      dats_days_between( $parameters.P_KeyDate, Item.DeliveryDate ) as DaysUntilDelivery
}
where Item.DeliveryDate <= $parameters.P_KeyDate
```

With `P_KeyDate` = 15 January 2027, the same orders give (negative days are overdue):

```output
PurchaseOrder  PurchaseOrderItem  Supplier    DeliveryDate  DaysUntilDelivery
4500000001     00010              0000100042  20270115      0
4500000003     00010              0000100077  20270105      -10
4500000003     00020              0000100077  20270106      -9
4500000004     00010              0000100077  20270101      -14
```

✅ *Verified: syntax-checked with abaplint's CDS parser; the rows of both views come from SQLite, like those in 19.3 (details at the end).*

- **Aggregates need aliases,** and every other element must be in `GROUP BY`. Quantities are grouped with their unit, so the sum stays meaningful. That's why supplier 0000100042 has two rows.
- **Parameters:**
  - `with parameters P_KeyDate : abap.dats` is used inside the view as `$parameters.P_KeyDate`
  - parameters may appear on the right side of conditions, in expressions and as elements (with an alias)
- **`@Environment.systemField: #SYSTEM_DATE`** lets ABAP SQL fill the parameter with the system date when the caller leaves it out. A view that reads another view must pass it explicitly. `#CLIENT` parameters can never be passed by hand.

## 19.5 Reading CDS from ABAP

```abap
"! Reading the chapter's CDS views from ABAP: parameters, path expressions, privileged access
CLASS zcl_po_cds_consumer DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    CLASS-METHODS read IMPORTING supplier TYPE zpo_header-supplier
                                 key_date TYPE d.
ENDCLASS.

CLASS zcl_po_cds_consumer IMPLEMENTATION.
  METHOD read.
    " a parameter annotated @Environment.systemField may be left out: ABAP SQL passes sy-datum
    SELECT FROM ZI_PurchaseOrderItemDue( P_KeyDate = @key_date )
      FIELDS PurchaseOrder, PurchaseOrderItem, DaysUntilDelivery
      WHERE Supplier = @supplier
      INTO TABLE @DATA(due_items).

    " path expression in ABAP SQL: backslash before the association, dash before the element
    SELECT FROM ZC_PurchaseOrderItemCheck
      FIELDS PurchaseOrder, PurchaseOrderItem, NetAmount,
             \_AgreedPrice-AgreedPriceAmount AS AgreedPrice
      WHERE Supplier = @supplier
      INTO TABLE @DATA(checked_items).

    " the role is skipped: only for technical access that must see all rows
    SELECT COUNT(*) FROM ZI_PurchaseOrderItem WITH PRIVILEGED ACCESS INTO @DATA(all_items).

    " the CDS table function is read like a view
    SELECT FROM ZI_LatePoItem( P_KeyDate = @key_date )
      FIELDS PurchaseOrder, PurchaseOrderItem, DaysLate
      INTO TABLE @DATA(late_items).
  ENDMETHOD.
ENDCLASS.
```

*Not run: syntax-checked only. The local test runtime rejects view parameters, path expressions and `WITH PRIVILEGED ACCESS`, and the table function needs SAP HANA.*

- **A view entity is a global type and an ABAP SQL source.** It can't be used as a type in dictionary objects, though.
- **Parameters** are passed in parentheses after the view name, separated by commas.
- **Path expressions in ABAP SQL:**
  - a backslash before each association and a dash before the element: `\_AgreedPrice-AgreedPriceAmount`
  - cardinality and join type go in brackets in words, `[ MANY TO ONE WHERE ... ]`; SAP's course calls the numeric form "not recommended"
- **`WITH PRIVILEGED ACCESS`** skips the roles. It's meant for technical access that must see all rows.

## 19.6 Access control

The roles for the two views:

```sql
@EndUserText.label: 'Purchase order items by supplier'
@MappingRole: true
define role ZI_PurchaseOrderItem {
  grant select on ZI_PurchaseOrderItem
    where ( Supplier ) = aspect pfcg_auth( ZPOSUPPL, LIFNR, ACTVT = '03' );
}
```

```sql
@EndUserText.label: 'Purchase order item check'
@MappingRole: true
define role ZC_PurchaseOrderItemCheck {
  grant select on ZC_PurchaseOrderItemCheck
    where inheriting conditions from entity ZI_PurchaseOrderItem;
}
```

*Not checked by any tool here: abaplint checks only the names of access control objects, and the local test runtime ignores them.*

- **How it works:**
  - a role adds its condition with `AND` to every ABAP SQL read of the view, for every user (the extra conditions show in the SQL trace)
  - `pfcg_auth( ZPOSUPPL, LIFNR, ACTVT = '03' )` lets through the suppliers in the user's authorizations for object `ZPOSUPPL` with display activity
- **Roles apply only to direct ABAP SQL reads.** When a view is read through another view, its role is ignored. So `ZC_PurchaseOrderItemCheck` gets its own role, inheriting the conditions of `ZI_PurchaseOrderItem`.
- **`@MappingRole: true` is mandatory.** SAP recommends giving the role the same name as the view.
- **`@AccessControl.authorizationCheck` values:**

| Value | Effect |
|---|---|
| `#NOT_REQUIRED` | Roles apply if they exist; no warning (the default) |
| `#CHECK` | Roles apply; syntax warning while no role exists |
| `#MANDATORY` | Runtime error on ABAP SQL access if no role exists |
| `#NOT_ALLOWED` | Roles are ignored; for technical or client-independent access |
| `#PRIVILEGED_ONLY` | Evaluated by SAP's service layer (SADL); not for customer use |

- **Writes aren't covered.** For changes, `AUTHORITY-CHECK` (or RAP's authorization handling, chapter 20) is still needed; for reads, SAP's course says roles should be the first choice.

## 19.7 SAP's released views, naming and extensions

| Prefix | View type in SAP's virtual data model |
|---|---|
| `I_` | Interface view (basic or composite); candidates for release to customers |
| `C_` | Consumption view, built for one app or query |
| `R_` | Restricted reuse view: SAP-internal, not for customers |
| `A_` | Remote API view (behind SAP's external APIs) |
| `P_` | Private view |
| `X_`, `E_` | View extends, extension include views |

- **Suffixes** describe the use: `TP` transactional processing, `VH` value help, `Text`, `Query`, `Cube`.
- **Stability contracts:** C0 (extend), C1 (use inside the system), C2 (remote API).
  - Views released under C1 for developer extensibility keep working after upgrades.
  - In ADT they're listed in the repository tree `USE_IN_CLOUD_DEVELOPMENT`, and chapter 16 showed how to find successors.
- **Your own views follow the same scheme,** in your namespace: `ZI_` for reusable views, `ZC_` for consumption views. SAP's RAP examples use `ZR_` for the root views of a business object (chapter 20).

Adding a field to a view without changing it:

```sql
extend view entity ZI_PurchaseOrderItem with
{
  Header.order_date as PurchaseOrderDate
}
```

- **Extensions can only add elements and associations:**
  - no keys, parameters, header annotations or inner joins
  - an extension can't be extended itself
- **What the original view must allow:**
  - its `@AbapCatalog.viewEnhancementCategory` must allow extension (`#GROUP_BY` and `#UNION` for views with aggregates or set operators; `#NONE` blocks it)
  - `@AbapCatalog.extensibility.extensible` must not be `false`

## 19.8 CDS table functions

When the logic needs SQLScript (chapter 18), a table function makes the result selectable like a view:

```sql
@EndUserText.label: 'Late purchase order items'
@ClientHandling.type: #CLIENT_DEPENDENT
@ClientHandling.algorithm: #SESSION_VARIABLE
define table function ZI_LatePoItem
  with parameters
    P_KeyDate : abap.dats
  returns
  {
    client            : abap.clnt;
    PurchaseOrder     : abap.char(10);
    PurchaseOrderItem : abap.numc(5);
    DaysLate          : abap.int4;
  }
  implemented by method zcl_po_late_items=>read;
```

```abap
"! Implements the CDS table function ZI_LatePoItem in SQLScript (runs on SAP HANA only)
CLASS zcl_po_late_items DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    INTERFACES if_amdp_marker_hdb.
    CLASS-METHODS read FOR TABLE FUNCTION zi_latepoitem.
ENDCLASS.

CLASS zcl_po_late_items IMPLEMENTATION.
  METHOD read BY DATABASE FUNCTION FOR HDB LANGUAGE SQLSCRIPT
              OPTIONS READ-ONLY
              USING zpo_item.
    RETURN SELECT client,
                  po_number AS PurchaseOrder,
                  po_item   AS PurchaseOrderItem,
                  days_between( to_date( delivery, 'YYYYMMDD' ), to_date( :p_keydate, 'YYYYMMDD' ) ) AS DaysLate
             FROM zpo_item
             WHERE client = session_context( 'CDS_CLIENT' )
               AND delivery < :p_keydate;
  ENDMETHOD.
ENDCLASS.
```

*The ABAP and the CDS definition are syntax-checked. The SQLScript body is not checked by any tool here, and runs only on SAP HANA.*

- **The CDS side declares the elements and names the AMDP method.** The method declares `FOR TABLE FUNCTION`, and one method implements one table function.
- **The client is the developer's job in SQLScript.** The `@ClientHandling` annotations declare it, and the body filters on the session's client.
- **Use one only when a view can't express the logic.** SAP's guideline for AMDP (chapter 18) applies.

## 19.9 Testing CDS, and the source for chapter 17's checker

The checker's source now reads the views:

```abap
"! Chapter 17's source again, now reading CDS views instead of joining tables itself
CLASS zcl_po_source_cds DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    INTERFACES zif_po_source.
ENDCLASS.

CLASS zcl_po_source_cds IMPLEMENTATION.
  METHOD zif_po_source~items_of.
    SELECT PurchaseOrderItem AS po_item, Material AS material, Supplier AS supplier,   " aliases = target names
           NetPriceAmount AS net_price, OrderQuantity AS quantity, DeliveryDate AS delivery
      FROM ZI_PurchaseOrderItem
      WHERE PurchaseOrder = @po_number
      ORDER BY PurchaseOrderItem
      INTO TABLE @result.
  ENDMETHOD.

  METHOD zif_po_source~agreed_price.
    SELECT SINGLE AgreedPriceAmount
      FROM ZI_AgreedPrice
      WHERE Material = @material
        AND Supplier = @supplier
      INTO @result.
    IF sy-subrc <> 0.
      RAISE EXCEPTION NEW zcx_po_check( why    = zcx_po_check=>reason-no_agreed_price
                                        object = |{ material } from { condense( |{ supplier ALPHA = OUT }| ) }| ).
    ENDIF.
  ENDMETHOD.
ENDCLASS.
```

```abap
CLASS ltc_po_source_cds DEFINITION FINAL FOR TESTING RISK LEVEL HARMLESS DURATION SHORT.
  PRIVATE SECTION.
    CLASS-DATA environment TYPE REF TO if_osql_test_environment.
    DATA cut TYPE REF TO zif_po_source.
    CLASS-METHODS class_setup.
    CLASS-METHODS class_teardown.
    METHODS setup.
    METHODS maps_view_elements FOR TESTING.
    METHODS checker_on_cds FOR TESTING RAISING cx_static_check.
ENDCLASS.

CLASS ltc_po_source_cds IMPLEMENTATION.
  METHOD class_setup.                               " the class reads views, so the views are doubled
    environment = cl_osql_test_environment=>create( i_dependency_list = VALUE #( ( 'ZI_PURCHASEORDERITEM' ) ( 'ZI_AGREEDPRICE' ) ) ).
  ENDMETHOD.

  METHOD class_teardown.
    environment->destroy( ).
  ENDMETHOD.

  METHOD setup.
    DATA items TYPE STANDARD TABLE OF zi_purchaseorderitem WITH EMPTY KEY.
    DATA prices TYPE STANDARD TABLE OF zi_agreedprice WITH EMPTY KEY.
    environment->clear_doubles( ).
    items = VALUE #( ( purchaseorder = '4500000001' purchaseorderitem = '00010' material = 'PAPER-A4' supplier = '0000100042'
                       netpriceamount = '4.70' documentcurrency = 'EUR' orderquantity = 50 orderquantityunit = 'PAK'
                       deliverydate = '20270115' ) ).
    prices = VALUE #( ( material = 'PAPER-A4' supplier = '0000100042' agreedpriceamount = '4.40' documentcurrency = 'EUR' ) ).
    environment->insert_test_data( items ).
    environment->insert_test_data( prices ).
    cut = NEW zcl_po_source_cds( ).
  ENDMETHOD.

  METHOD maps_view_elements.                        " view element names -> the interface's fields
    DATA(items) = cut->items_of( '4500000001' ).
    cl_abap_unit_assert=>assert_equals( act = items[ 1 ]-supplier exp = '0000100042' ).
    cl_abap_unit_assert=>assert_equals( act = items[ 1 ]-quantity exp = 50 ).
  ENDMETHOD.

  METHOD checker_on_cds.
    DATA(findings) = zcl_po_checker=>create( source = cut today = '20261220' )->check( '4500000001' ).
    cl_abap_unit_assert=>assert_equals( act = findings[ 1 ]-text exp = `Price 4.70 is 6.8% off the agreed 4.40` ).
  ENDMETHOD.
ENDCLASS.
```

```output
ZCL_PO_SOURCE_CDS: ltc_po_source_cds->maps_view_elements
ZCL_PO_SOURCE_CDS: ltc_po_source_cds->checker_on_cds
ABAP Unit (abaplint transpiler 2.15.6, SQLite): 2 tests, 0 failed
```

The view's own logic, with the CDS test double framework:

```abap
CLASS ltc_purchase_order_item DEFINITION FINAL FOR TESTING RISK LEVEL HARMLESS DURATION SHORT.
  PRIVATE SECTION.
    CLASS-DATA environment TYPE REF TO if_cds_test_environment.
    CLASS-METHODS class_setup.
    CLASS-METHODS class_teardown.
    METHODS setup.
    METHODS joins_header_fields FOR TESTING.
    METHODS item_without_header_is_dropped FOR TESTING.
ENDCLASS.

CLASS ltc_purchase_order_item IMPLEMENTATION.
  METHOD class_setup.                               " doubles the view's data sources: ZPO_ITEM, ZPO_HEADER
    environment = cl_cds_test_environment=>create( i_for_entity = 'ZI_PURCHASEORDERITEM' ).
  ENDMETHOD.

  METHOD class_teardown.
    environment->destroy( ).
  ENDMETHOD.

  METHOD setup.
    DATA headers TYPE STANDARD TABLE OF zpo_header WITH EMPTY KEY.
    DATA items TYPE STANDARD TABLE OF zpo_item WITH EMPTY KEY.
    environment->clear_doubles( ).
    headers = VALUE #( ( po_number = '4500000001' supplier = '0000100042' status = 'R' ) ).
    items = VALUE #( ( po_number = '4500000001' po_item = '00010' material = 'PAPER-A4' quantity = 50 order_unit = 'PAK' )
                     ( po_number = '4500000009' po_item = '00010' material = 'TONER' quantity = 4 order_unit = 'PC' ) ).
    environment->insert_test_data( headers ).
    environment->insert_test_data( items ).
  ENDMETHOD.

  METHOD joins_header_fields.
    SELECT SINGLE Supplier, PurchaseOrderStatus FROM ZI_PurchaseOrderItem
      WHERE PurchaseOrder = '4500000001' AND PurchaseOrderItem = '00010'
      INTO @DATA(item).
    cl_abap_unit_assert=>assert_equals( act = item-supplier exp = '0000100042' ).
    cl_abap_unit_assert=>assert_equals( act = item-purchaseorderstatus exp = 'R' ).
  ENDMETHOD.

  METHOD item_without_header_is_dropped.            " inner join: no header 4500000009, no row
    SELECT COUNT(*) FROM ZI_PurchaseOrderItem INTO @DATA(count).
    cl_abap_unit_assert=>assert_equals( act = count exp = 1 ).
  ENDMETHOD.
ENDCLASS.
```

Result of the full run:

```output
abaplint (ABAP 7.57): abaplint: 0 issue(s) found, 30 file(s) analyzed
ZCL_CDS_SCAFFOLD_CHECK: ltc_generated_view->reads_with_new_names
ZCL_CDS_VIEW_TESTS: ltc_purchase_order_item->joins_header_fields
ZCL_CDS_VIEW_TESTS: ltc_purchase_order_item->item_without_header_is_dropped
ZCL_PO_SOURCE_CDS: ltc_po_source_cds->maps_view_elements
ZCL_PO_SOURCE_CDS: ltc_po_source_cds->checker_on_cds
ABAP Unit (abaplint transpiler 2.15.6, SQLite): 5 tests, 0 failed
abaplint (ABAP Cloud, main objects): abaplint: 0 issue(s) found, 29 file(s) analyzed
abaplint (ABAP 7.57, syntax-only objects): abaplint: 0 issue(s) found, 14 file(s) analyzed
```

✅ *Verified: syntax-checked with abaplint (ABAP 7.57 and ABAP Cloud, CDS parser on), unit tests run with the abaplint transpiler on SQLite (details at the end).*

- **Two frameworks, two questions:**
  - **Does my ABAP read the view correctly?** Use `CL_OSQL_TEST_ENVIRONMENT` with the views in the dependency list. The views themselves are replaced by doubles, so the test inserts rows shaped like the views.
  - **Is the view right?** Use `CL_CDS_TEST_ENVIRONMENT=>create( i_for_entity = ... )`. It doubles the view's first-level data sources (here `ZPO_HEADER` and `ZPO_ITEM`), and the test checks what the view returns.
- **The trap SAP documents:** doubling a table with the SQL framework doesn't redirect a CDS view that reads the same table. The view still reads the real table.
- **The same lifecycle in both:** `create` in `class_setup`, `clear_doubles` in `setup`, `insert_test_data` per test, `destroy` in `class_teardown`.
- **Associations:** `test_associations = 'X'` also doubles their targets.
- **Aliases in the `SELECT`** (`NetPriceAmount AS net_price`) make the mapping from view names to the interface's fields explicit.

## 19.10 A Python CDS scaffolder

It reads a table definition (abapGit XML, as ADT and abapGit store it) and writes a starter view entity:

```python
# cds_scaffold.py: write a starter CDS view entity for a database table (abapGit .tabl.xml)
import re, sys
import xml.etree.ElementTree as ET

# ECC field names and abbreviations -> readable element names in the style of SAP's released views
GLOSSARY = {"EBELN": "PurchaseOrder", "EBELP": "PurchaseOrderItem", "MATNR": "Material", "LIFNR": "Supplier",
            "WERKS": "Plant", "BUKRS": "CompanyCode", "MENGE": "OrderQuantity", "MEINS": "OrderUnit",
            "NETPR": "NetPrice", "WAERS": "DocumentCurrency", "ERDAT": "CreationDate", "EINDT": "DeliveryDate",
            "PO_NUMBER": "PurchaseOrder", "PO_ITEM": "PurchaseOrderItem", "QUANTITY": "OrderQuantity",
            "DELIVERY": "DeliveryDate", "CURRENCY": "DocumentCurrency", "ORDER_UNIT": "OrderQuantityUnit"}
WORDS = {"PO": "PurchaseOrder", "QTY": "Quantity", "NO": "Number", "DT": "Date"}
SKIP = {"CLIENT", "MANDT"}                              # the client is handled by CDS itself

# SAP's VDM names end in a representation term: amounts in ...Amount, quantities in ...Quantity, ...
TERMS = {"CURR": "Amount", "QUAN": "Quantity", "DATS": "Date", "CUKY": "Currency", "UNIT": "Unit"}

def element_name(field: str, datatype: str = "") -> str:
    name = GLOSSARY.get(field) or "".join(WORDS.get(part, part.capitalize()) for part in field.split("_"))
    term = TERMS.get(datatype, "")
    return name if name.endswith(term) else name + term

def scaffold(xml_text: str, view: str) -> str:
    root = ET.fromstring(xml_text)
    table = root.findtext(".//TABNAME").lower()
    label = root.findtext(".//DDTEXT") or view
    fields = [{t.tag: (t.text or "").strip() for t in f} for f in root.iter("DD03P")]
    names = {f["FIELDNAME"]: element_name(f["FIELDNAME"], f.get("DATATYPE", "")) for f in fields}
    keys = [f for f in fields if f.get("KEYFLAG") == "X" and f["FIELDNAME"] not in SKIP]
    width = max(len(f["FIELDNAME"]) for f in fields)
    elements = []
    for f in keys + [f for f in fields if f not in keys and f["FIELDNAME"] not in SKIP]:
        name, prefix = f["FIELDNAME"], ""
        if f.get("REFFIELD"):                           # amounts and quantities name their currency or unit
            kind = "amount.currencyCode" if f["DATATYPE"] == "CURR" else "quantity.unitOfMeasure"
            prefix = f"      @Semantics.{kind}: '{names[f['REFFIELD']]}'\n"
        key = "key " if f in keys else "    "
        elements.append(f"{prefix}  {key}{table}.{name.lower():<{width}} as {names[name]}")
    body = ",\n".join(elements)
    return (f"@AccessControl.authorizationCheck: #CHECK\n"
            f"@EndUserText.label: '{label}'\n"
            f"define view entity {view}\n"
            f"  as select from {table}\n"
            f"{{\n{body}\n}}\n")

if __name__ == "__main__":
    source, view = (sys.argv[1], sys.argv[2]) if len(sys.argv) > 2 else ("ddic/zpo_item.tabl.xml", "ZI_DemoPoItem")
    print(scaffold(open(source, encoding="utf-8").read(), view), end="")
```

```output
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Demo purchase order items'
define view entity ZI_DemoPoItem
  as select from zpo_item
{
  key zpo_item.po_number  as PurchaseOrder,
  key zpo_item.po_item    as PurchaseOrderItem,
      zpo_item.material   as Material,
      @Semantics.amount.currencyCode: 'DocumentCurrency'
      zpo_item.net_price  as NetPriceAmount,
      zpo_item.currency   as DocumentCurrency,
      @Semantics.quantity.unitOfMeasure: 'OrderQuantityUnit'
      zpo_item.quantity   as OrderQuantity,
      zpo_item.order_unit as OrderQuantityUnit,
      zpo_item.delivery   as DeliveryDate
}
```

✅ *Verified: run with Python 3.12; the generated view is compiled with the rest and read by a unit test (details at the end).*

- **It encodes SAP's rules:**
  - the client is left out
  - keys first
  - readable names with a representation term from the dictionary type (`CURR` → `...Amount`, `QUAN` → `...Quantity`)
  - amount and quantity annotations from the dictionary's reference fields
  - `#CHECK`, so a missing role shows as a warning
- **The glossary maps ECC field names** (`EBELN`, `MATNR`, `MENGE`...) to the names SAP's views use, so the same tool helps when wrapping old tables.
- **It's a start, not a design.** Associations, value helps and the right view layer are decisions a developer, or an AI agent with this as a template, still makes.

> [!WARNING]
> **⚠️ Pitfalls with CDS views**
> - **Keys don't make rows unique.** A view with non-unique keys can give duplicate rows through access control and runtime errors when read into a hashed table.
> - **Roles don't protect views read through other views.** Give every view that ABAP reads directly its own role, inheriting conditions where possible.
> - **A wrong cardinality isn't an error.** The optimizer may drop joins it believes are to-one, and the results are then undefined.
> - **Doubling a table doesn't redirect a view.** Test views with the CDS test double framework, and code that reads views by doubling the views.
> - **Old views' generated SQL view names break after migration.** Find them with `RUT_WHERE_USE_SQLVIEW` first.

## 19.11 In production

| Concern | Practice |
|---|---|
| Layers | Basic views on tables, composite views for reuse, consumption views per app; never business logic in the UI that a view can hold |
| SAP data | Read released `I_` views, not tables, in new code; check the contract (C1) in ADT |
| Security | `#CHECK` or `#MANDATORY` with a role for every view that ABAP reads directly; `WITH PRIVILEGED ACCESS` only with a reason |
| Performance | Expose associations and let consumers decide which joins run; correct cardinalities; measure with the SQL trace |
| Testing | CDS test doubles for view logic, SQL test doubles for code that reads views |
| Change | Extend views with `extend view entity` instead of copying them; migrate old `define view` sources with SAP's reports |

## 19.12 Added by Claude, not from the sources

- **Keep basic views thin.** Renaming and annotations only, with logic in composite or consumption views, keeps the reusable layer stable when requirements change.
- **Write the role in the same transport as the view.** A view that goes live with `#CHECK` and no role shows all rows to everyone until someone notices the warning.
- **Look at what the database runs.** ADT's "Show SQL CREATE Statement" and the SQL trace show the joins a view produces. That's the quickest way to see whether an exposed association really stays unjoined.
- **Treat view names as an API.** Consumers, roles and extensions refer to them, and they can't be renamed after transport, so agree on names before the first transport.

## 19.13 Interview corner

**What interviewers listen for:** view entities versus old views, associations versus joins, amounts and quantities, access control limits, VDM layers, and testing.

### 🟢 Basic

<details class="qa"><summary>What's the difference between a CDS view entity and a DDIC-based CDS view?</summary>

- `define view entity` (7.55) creates only the CDS entity; `define view` also generated an SQL view in the dictionary and is obsolete since 7.57.
- View entities check more strictly: no `SELECT *`, prefixes with joins, aliases for expressions, mandatory amount references.
- *Stronger answer:* migrate with `RUTDDLS_MIGRATION_CANDIDATES` and `RUTDDLSV2MIGRATION`, and find code using the old SQL view names with `RUT_WHERE_USE_SQLVIEW` first.

</details>

<details class="qa"><summary>Association or join?</summary>

- A join always runs; an association defines a relationship that becomes a join only when a path uses it.
- Exposed associations let consumers decide which related data they need.
- Paths in the select list become left outer joins; in `FROM`, inner joins.
- *Stronger answer:* state the cardinality correctly; it isn't checked, and the optimizer relies on it to drop joins.

</details>

### 🟡 Intermediate

<details class="qa"><summary>How does CDS access control work, and where does it stop?</summary>

- A role (`define role`, `@MappingRole: true`) adds a condition, often `pfcg_auth`, to every ABAP SQL read of the view.
- It applies only to direct ABAP SQL access, not when the view is read through another view, and not to writes.
- *Stronger answer:* `#MANDATORY` turns a missing role into a runtime error; `WITH PRIVILEGED ACCESS` bypasses roles for technical access.

</details>

<details class="qa"><summary>How do you test a CDS view?</summary>

- `CL_CDS_TEST_ENVIRONMENT=>create( i_for_entity = ... )` doubles the view's first-level sources; insert rows, select from the view, compare.
- Code that reads views is tested with `CL_OSQL_TEST_ENVIRONMENT` doubling the views themselves.
- *Stronger answer:* doubling a table with the SQL framework doesn't redirect a view reading that table; that's why there are two frameworks.

</details>

### 🔴 Senior

<details class="qa"><summary>Design the read model for a purchase order monitoring app on S/4HANA.</summary>

- Start from SAP's released `I_` views for purchase orders where they exist (C1 contract); add own basic views only for own tables.
- Composite views for reusable logic (open quantities, overdue flags), a consumption view for the app with associations exposed, not joined.
- Roles on every view ABAP reads, inheriting conditions upward; CDS test doubles for the views, SQL test doubles for ABAP readers.
- *Stronger answer:* parameters with `@Environment.systemField` instead of session variables, extensions instead of copies, and the view names agreed as an API before transport.

</details>

> [!TIP]
> **🧩 Design question:** Buyers may only see purchase orders of their purchasing group, auditors see all, and a nightly job must read everything. Design the views, the roles and the annotations, and say how each of the three reads works.

## Cheat sheet

```sql
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Purchase order item'
@VDM.viewType: #BASIC
define view entity ZI_Example
  with parameters @Environment.systemField: #SYSTEM_DATE P_KeyDate : abap.dats
  as select from zpo_item as Item
  association of many to one zpo_header as _Header
    on _Header.po_number = Item.po_number
{
  key Item.po_number as PurchaseOrder,                  -- keys first; aliases become element names
  key Item.po_item   as PurchaseOrderItem,
      Item.material  as Material,
      @Semantics.amount.currencyCode: 'DocumentCurrency'
      Item.net_price as NetPriceAmount,                 -- CURR needs its currency reference
      Item.currency  as DocumentCurrency,
      dats_days_between( $parameters.P_KeyDate, Item.delivery ) as DaysUntilDelivery,
      _Header.supplier as Supplier,                     -- path: joined only because it is used
      _Header                                           -- exposed for consumers
}
```

*The cheat sheet view is syntax-checked like the others.*

## Recap

- View entities are the CDS views to write; the old `define view` is obsolete.
- Elements are named, keyed, annotated; amounts and quantities carry their references.
- Associations are joins on demand; exposed ones let consumers choose.
- Roles filter every direct ABAP SQL read, and stop there.
- Released `I_` views are the stable way to read SAP data; own views follow the same layers.
- Test views with CDS test doubles and code that reads views with SQL test doubles.

## Practice

1. Add a filtered association `_LateItems` to a header view that lists only items whose delivery date is before `$session.system_date`, and use it in a count.
2. Write a role for `ZI_SupplierOpenQuantity` that inherits from `ZI_PurchaseOrderItem`, and explain why it's needed.
3. Extend `cds_scaffold.py` to write a matching role skeleton (`define role ... grant select on ...`) next to the view.
4. Add a test to `ltc_purchase_order_item` that checks the amount and currency elements of `ZI_PurchaseOrderItem`.

## How this chapter was checked

- **Read in full on 20 Dec 2026:**
  - ABAP keyword documentation (Standard ABAP):
    - the CDS overview and view entities, `define view entity`, `SELECT` and select list elements
    - associations, cardinality, path expressions and their attributes
    - parameter lists, `@Environment.systemField`, session variables
    - `CAST`, arithmetic, currency and unit conversion, date functions, amount fields
    - `@AccessControl.authorizationCheck`, `define role` and `pfcg_auth` conditions
    - `define table function`, `extend view entity`
    - CDS release news 7.55 to 7.58
  - SAP Help (S/4HANA 2025 FPS02): *VDM Layers and View Types*, *Naming Conventions in the Virtual Data Model*, the stability contract overview and C1
  - SAP Help, ADT user guide: the four CDS test double framework pages
  - GitHub, SAP's CDS view entity cheat sheet and its demo views
  - SAP Learning S4D430, three lessons (basic views, path expressions, access control)
  - SAP Community, the BTP ABAP environment 2605 release post (May 2026)
- **Read partly:** the cheat sheet on authorization checks (CDS access control part) and the cheat sheet demo class.
- **Not read:**
  - keyword documentation pages for `CASE`, string functions, `GROUP BY`/`HAVING`/`UNION`, client handling, compositions, custom entities, metadata extensions and the `@ObjectModel` and `@VDM` annotation pages
  - CDS release news 8.16 and later
  - the AMDP cheat sheet's table function part
- **Run:**
  - `cds_scaffold.py` with Python 3.12, output as shown
  - all ABAP and CDS syntax-checked with abaplint 2.120.149 (ABAP 7.57, main objects also at ABAP Cloud) with its CDS parser on, after confirming it rejects a broken copy of each CDS construct used
  - 5 ABAP Unit tests run with the abaplint transpiler 2.15.6 on SQLite, all passed: the two basic views and the generated view ran as SQLite views
- **Syntax-checked, but not run as CDS or ABAP:**
  - the consumption, aggregation, parameter, extension and table function views, and the ABAP that reads them, because the transpiler's CDS support covers projections, joins and `WHERE` only
- **The rows in 19.3 and 19.4** come from SQLite, where the three views ran as plain SQL on 24 Dec 2026, on top of the basic views from the unit tests:
  - a script left out annotations, comments and `key`, and turned the association into a `LEFT OUTER JOIN` with the same `ON` condition
  - `$session.system_date` and `P_KeyDate` became fixed dates
  - `get_numeric_value` and `dats_days_between` were added to SQLite as functions that follow SAP's description
  - the data: 18.8's two items with their agreed price, in EUR, PAK and PC (19.3), and 18.4's orders in PAK and PC (19.4)
  - the rows match a calculation without SQL
- **Not checked by any tool:** the roles and the SQLScript.
- **Not run on an SAP system.**
- **Stand-ins of my own** for `CL_OSQL_TEST_ENVIRONMENT` and `CL_CDS_TEST_ENVIRONMENT`:
  - like SAP's frameworks, they replace a listed view by a test table, or empty the data sources of the view under test
  - the method names were confirmed on SAP's test double pages
- **The transpiler fills `SELECT` targets by name where ABAP assigns by position,** so the source class uses explicit aliases, which work in both.
- **Differences in SAP's material, handled above:**
  - the CDS overview says DDIC-based views were superseded "from 7.81", while the release news says view entities came in 7.55 (this chapter uses the release news)
  - SAP's course and cheat sheet describe `#MANDATORY` and `#NOT_ALLOWED` slightly differently from the keyword documentation (this chapter follows the documentation)
  - the cheat sheet's ABAP SQL path syntax uses `(*)` where SAP's course recommends words
  - the platform is called "SAP BTP, ABAP environment" in some 2026 sources and "SAP Business AI Platform, ABAP environment" in others

## Sources and further reading

**ABAP keyword documentation (SAP Help)**
- *ABAP CDS - View Entities*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/abap-cds-view-entities
- *DEFINE VIEW ENTITY*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/cds-ddl-define-view-entity
- *Associations*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/cds-ddl-cds-view-entity-association
- *Path Expressions*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/cds-ddl-cds-view-entity-path-expr
- *Amount Fields*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/abap-cds-amount-fields
- *DEFINE ROLE*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/cds-dcl-define-role
- `AccessControl.authorizationCheck`: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/accesscontrol-authorizationcheck
- *EXTEND VIEW ENTITY*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/cds-ddl-extend-view-entity

**SAP Help, S/4HANA and ADT**
- *VDM Layers and View Types*: https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/ee6ff9b281d8448f96b4fe6c89f2bdc8/0a875bc7a005465aad92c08becc11776.html
- *Naming Conventions in the Virtual Data Model*: https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/ee6ff9b281d8448f96b4fe6c89f2bdc8/8a8cee943ef944fe8936f4cc60ba9bc1.html
- *Writing a Test for CDS Entity*: https://help.sap.com/docs/abap-cloud/abap-development-tools-user-guide/writing-test-for-cds-entity
- *ABAP SQL TDF and CDS TDF*: https://help.sap.com/docs/abap-cloud/abap-development-tools-user-guide/abap-sql-tdf-and-cds-tdf

**SAP Learning and GitHub**
- S4D430, *Building Data Models with the ABAP Dictionary and ABAP Core Data Services*: https://learning.sap.com/courses/building-data-models-with-the-abap-dictionary-and-abap-core-data-services
- ABAP cheat sheet, CDS view entities: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/15_CDS_View_Entities.md

Previous: [ABAP SQL and code pushdown](abap-sql-code-pushdown.md) · Next: [RAP](rap.md)
