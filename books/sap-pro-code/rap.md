# RAP

*The ABAP RESTful Application Programming Model turns CDS views into business objects that can be created, changed, checked and saved through one interface. This chapter builds a managed purchase order business object with items, a validation, a determination, an action guarded by chapter 17's checker, and dynamic feature control. It covers EML, draft and testing, and adds a Python checker for the mistakes abaplint doesn't catch.*

## 20.1 RAP in five bullets

- **A business object has three parts:**
  - a CDS data model (a root view entity and its compositions)
  - a behavior definition that says what can be done with it
  - a behavior pool, an ABAP class with the custom logic
- **Managed or unmanaged:**
  - in a managed business object the framework handles create, update, delete, locks, ETags and saving, and you write validations, determinations, actions and feature control
  - an unmanaged one gets all of that from your code, for wrapping existing logic
- **EML (Entity Manipulation Language)** is how ABAP reads and changes business objects: `READ ENTITIES`, `MODIFY ENTITIES`, `COMMIT ENTITIES`. OData services (chapter 21) use the same business object.
- **Two phases:**
  - in the interaction phase, changes go into a transactional buffer
  - `COMMIT ENTITIES` starts the save sequence, where on-save determinations and validations run before anything reaches the database
- **Draft** lets a user keep unfinished changes across sessions and devices. SAP's framework handles it, even for unmanaged business objects.

```mermaid
flowchart LR
    C["Consumer<br/>EML or OData"] -->|"MODIFY ENTITIES"| I["Interaction phase<br/>handlers + transactional buffer"]
    I -->|"determinations on modify,<br/>actions, feature control"| I
    C -->|"COMMIT ENTITIES"| E["Early save<br/>on-save determinations,<br/>validations"]
    E -->|"failed: sy-subrc 4,<br/>buffer kept"| C
    E --> L["Late save<br/>save to tables"]
    L --> D[("ZPO_HEADER<br/>ZPO_ITEM")]
```

## 20.2 The data model

The root entity and its child, on the demo tables of chapters 18 and 19, now with administrative fields:

```sql
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Purchase order (transactional)'
define root view entity ZR_PurchaseOrderTP
  as select from zpo_header as Header
  composition [0..*] of ZR_PurchaseOrderItemTP as _Item
{
  key Header.po_number        as PurchaseOrder,
      Header.supplier         as Supplier,
      Header.order_date       as PurchaseOrderDate,
      Header.status           as PurchaseOrderStatus,
      @Semantics.user.createdBy: true
      Header.created_by       as CreatedBy,
      @Semantics.systemDateTime.createdAt: true
      Header.created_at       as CreatedAt,
      @Semantics.user.lastChangedBy: true
      Header.last_changed_by  as LastChangedBy,
      @Semantics.systemDateTime.lastChangedAt: true
      Header.last_changed_at  as LastChangedAt,
      @Semantics.systemDateTime.localInstanceLastChangedAt: true
      Header.local_changed_at as LocalLastChangedAt,
      _Item
}
```

```sql
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Purchase order item (transactional)'
define view entity ZR_PurchaseOrderItemTP
  as select from zpo_item as Item
  association to parent ZR_PurchaseOrderTP as _PurchaseOrder
    on $projection.PurchaseOrder = _PurchaseOrder.PurchaseOrder
{
  key Item.po_number        as PurchaseOrder,
  key Item.po_item          as PurchaseOrderItem,
      Item.material         as Material,
      @Semantics.amount.currencyCode: 'DocumentCurrency'
      Item.net_price        as NetPriceAmount,
      Item.currency         as DocumentCurrency,
      @Semantics.quantity.unitOfMeasure: 'OrderQuantityUnit'
      Item.quantity         as OrderQuantity,
      Item.order_unit       as OrderQuantityUnit,
      Item.delivery         as DeliveryDate,
      @Semantics.systemDateTime.localInstanceLastChangedAt: true
      Item.local_changed_at as LocalLastChangedAt,
      _PurchaseOrder
}
```

- **The root uses `define root view entity`.**
  - Children are reached by `composition`, and each child points back with `association to parent`.
  - One behavior definition belongs to exactly one root entity.
- **The admin field annotations let the managed framework fill these fields itself:**
  - `@Semantics.user.createdBy`, `@Semantics.systemDateTime.lastChangedAt` and `@Semantics.systemDateTime.localInstanceLastChangedAt`
  - the last two drive the ETags (20.3) and the draft's total ETag (20.8)
- **Names follow SAP's RAP conventions:**
  - `R_` for the base (root) view entities, with the suffix `TP` for transactional processing
  - `C_` for projections (chapter 21), `BP_` for the behavior pool, `LHC_`/`LSC_` for handler and saver classes
  - SAP suggests `A_` and `D_` prefixes for active and draft tables

## 20.3 The behavior definition

```sql
managed implementation in class zbp_r_purchaseordertp unique;
strict ( 2 );

define behavior for ZR_PurchaseOrderTP alias PurchaseOrder
persistent table zpo_header
lock master
authorization master ( instance )
etag master LocalLastChangedAt
{
  create;
  update;
  delete;
  association _Item { create; }

  field ( mandatory : create, readonly : update ) PurchaseOrder;
  field ( mandatory ) Supplier;
  field ( readonly ) PurchaseOrderStatus, CreatedBy, CreatedAt, LastChangedBy, LastChangedAt, LocalLastChangedAt;

  determination setInitialStatus on modify { create; }
  validation validateSupplier on save { create; field Supplier; }
  action ( features : instance ) release result [1] $self;

  mapping for zpo_header
  {
    PurchaseOrder       = po_number;
    Supplier            = supplier;
    PurchaseOrderDate   = order_date;
    PurchaseOrderStatus = status;
    CreatedBy           = created_by;
    CreatedAt           = created_at;
    LastChangedBy       = last_changed_by;
    LastChangedAt       = last_changed_at;
    LocalLastChangedAt  = local_changed_at;
  }
}

define behavior for ZR_PurchaseOrderItemTP alias Item
persistent table zpo_item
lock dependent by _PurchaseOrder
authorization dependent by _PurchaseOrder
etag master LocalLastChangedAt
{
  update;
  delete;
  association _PurchaseOrder;

  field ( readonly ) PurchaseOrder, LocalLastChangedAt;
  field ( mandatory : create, readonly : update ) PurchaseOrderItem;
  field ( mandatory ) Material, OrderQuantity;

  validation validateQuantity on save { create; field OrderQuantity; }

  mapping for zpo_item
  {
    PurchaseOrder      = po_number;
    PurchaseOrderItem  = po_item;
    Material           = material;
    NetPriceAmount     = net_price;
    DocumentCurrency   = currency;
    OrderQuantity      = quantity;
    OrderQuantityUnit  = order_unit;
    DeliveryDate       = delivery;
    LocalLastChangedAt = local_changed_at;
  }
}
```

- **Header:**
  - `managed` with the class that implements the custom parts; `unique` means each operation is implemented exactly once
  - `strict ( 2 )` must be the second statement and turns outdated syntax into errors. SAP's course says to keep it for new code, and it's a prerequisite for releasing the business object under the C0 contract.
- **Locks, authorization and ETags:**
  - the root is lock master and authorization master; every child is dependent `by _PurchaseOrder`, so a lock on an item locks the whole order
  - `etag master` names the field that changes with every update, so a stale copy can't overwrite newer data
- **Operations:**
  - in a managed business object, `create` belongs on the root only; items are created through `association _Item { create; }`
  - `delete` cascades down the composition
  - `read` is always there and isn't declared
- **Field characteristics:**

| Characteristic | Effect |
|---|---|
| `readonly` | EML can't set it: a syntax error when you try |
| `mandatory` | Marked on the UI only; no runtime check, so `validateSupplier` enforces it |
| `mandatory : create` | Runtime error if missing on create |
| `readonly : update` | Settable on create only; with `mandatory : create` the pattern for keys the caller assigns |
| `features : instance` | Decided per instance in code; breaches are ignored silently |

- **Validations, determinations and actions:**
  - **Validations** run `on save` and are triggered by create, update or delete, or by changes to listed fields (`update` only together with `create`). One failed instance rejects the whole transactional buffer.
  - **Determinations** run `on modify` or `on save`, must be idempotent, and have no `failed` response.
  - **Actions** are non-standard operations. `release result [1] $self` returns the changed order, and `( features : instance )` lets code enable or disable it per order.
- **`mapping for`** connects element names to table fields. `mapping for ... corresponding` would map the names that match.

## 20.4 The behavior implementation

```abap
"! Behavior pool of the purchase order business object: the logic is in the local handler classes
CLASS zbp_r_purchaseordertp DEFINITION PUBLIC ABSTRACT FINAL FOR BEHAVIOR OF zr_purchaseordertp.
ENDCLASS.

CLASS zbp_r_purchaseordertp IMPLEMENTATION.
ENDCLASS.
```

```abap
"! Chapter 17's data source, reading the business object's transactional buffer (incl. unsaved changes)
CLASS lcl_buffer_source DEFINITION FINAL.
  PUBLIC SECTION.
    INTERFACES zif_po_source.
ENDCLASS.

CLASS lcl_buffer_source IMPLEMENTATION.
  METHOD zif_po_source~items_of.
    READ ENTITIES OF zr_purchaseordertp IN LOCAL MODE
      ENTITY PurchaseOrder
        FIELDS ( Supplier ) WITH VALUE #( ( PurchaseOrder = po_number ) )
        RESULT DATA(orders)
      ENTITY PurchaseOrder BY \_Item
        FIELDS ( PurchaseOrderItem Material NetPriceAmount OrderQuantity DeliveryDate )
        WITH VALUE #( ( PurchaseOrder = po_number ) )
        RESULT DATA(items).
    DATA(supplier) = VALUE #( orders[ 1 ]-Supplier OPTIONAL ).
    result = VALUE #( FOR item IN items ( po_item   = item-PurchaseOrderItem
                                          material  = item-Material
                                          supplier  = supplier
                                          net_price = item-NetPriceAmount
                                          quantity  = item-OrderQuantity
                                          delivery  = item-DeliveryDate ) ).
    SORT result BY po_item.
  ENDMETHOD.

  METHOD zif_po_source~agreed_price.
    SELECT SINGLE AgreedPriceAmount FROM ZI_AgreedPrice
      WHERE Material = @material AND Supplier = @supplier
      INTO @result.
    IF sy-subrc <> 0.
      RAISE EXCEPTION NEW zcx_po_check( why    = zcx_po_check=>reason-no_agreed_price
                                        object = |{ material } from { condense( |{ supplier ALPHA = OUT }| ) }| ).
    ENDIF.
  ENDMETHOD.
ENDCLASS.

CLASS ltc_purchaseorder DEFINITION DEFERRED FOR TESTING.
CLASS lhc_purchaseorder DEFINITION INHERITING FROM cl_abap_behavior_handler FRIENDS ltc_purchaseorder.
  PRIVATE SECTION.
    METHODS get_instance_authorizations FOR INSTANCE AUTHORIZATION
      IMPORTING keys REQUEST requested_authorizations FOR PurchaseOrder RESULT result.
    METHODS get_instance_features FOR INSTANCE FEATURES
      IMPORTING keys REQUEST requested_features FOR PurchaseOrder RESULT result.
    METHODS setinitialstatus FOR DETERMINE ON MODIFY
      IMPORTING keys FOR PurchaseOrder~setInitialStatus.
    METHODS validatesupplier FOR VALIDATE ON SAVE
      IMPORTING keys FOR PurchaseOrder~validateSupplier.
    METHODS release FOR MODIFY
      IMPORTING keys FOR ACTION PurchaseOrder~release RESULT result.
ENDCLASS.

CLASS lhc_purchaseorder IMPLEMENTATION.
  METHOD get_instance_authorizations.               " change rights per supplier (authorization object from chapter 19)
    READ ENTITIES OF zr_purchaseordertp IN LOCAL MODE
      ENTITY PurchaseOrder FIELDS ( Supplier ) WITH CORRESPONDING #( keys )
      RESULT DATA(orders).
    LOOP AT orders INTO DATA(order).
      AUTHORITY-CHECK OBJECT 'ZPOSUPPL' ID 'LIFNR' FIELD order-Supplier ID 'ACTVT' FIELD '02'.
      DATA(auth) = COND #( WHEN sy-subrc = 0 THEN if_abap_behv=>auth-allowed ELSE if_abap_behv=>auth-unauthorized ).
      APPEND VALUE #( %tky = order-%tky %update = auth %delete = auth %action-release = auth %assoc-_Item = auth ) TO result.
    ENDLOOP.
  ENDMETHOD.

  METHOD get_instance_features.                     " offer "release" only while the order isn't released
    READ ENTITIES OF zr_purchaseordertp IN LOCAL MODE
      ENTITY PurchaseOrder FIELDS ( PurchaseOrderStatus ) WITH CORRESPONDING #( keys )
      RESULT DATA(orders).
    result = VALUE #( FOR order IN orders
                      ( %tky                     = order-%tky
                        %features-%action-release = COND #( WHEN zcl_po_release_policy=>release_enabled( order-PurchaseOrderStatus )
                                                  THEN if_abap_behv=>fc-o-enabled ELSE if_abap_behv=>fc-o-disabled ) ) ).
  ENDMETHOD.

  METHOD setinitialstatus.
    MODIFY ENTITIES OF zr_purchaseordertp IN LOCAL MODE
      ENTITY PurchaseOrder UPDATE FIELDS ( PurchaseOrderStatus )
      WITH VALUE #( FOR key IN keys ( %tky = key-%tky PurchaseOrderStatus = zcl_po_release_policy=>status-new ) ).
  ENDMETHOD.

  METHOD validatesupplier.
    READ ENTITIES OF zr_purchaseordertp IN LOCAL MODE
      ENTITY PurchaseOrder FIELDS ( Supplier ) WITH CORRESPONDING #( keys )
      RESULT DATA(orders).
    LOOP AT orders INTO DATA(order) WHERE Supplier IS INITIAL.
      APPEND VALUE #( %tky = order-%tky ) TO failed-purchaseorder.
      APPEND VALUE #( %tky              = order-%tky
                      %element-Supplier = if_abap_behv=>mk-on
                      %msg              = new_message_with_text( severity = if_abap_behv_message=>severity-error
                                                                 text     = `Enter a supplier` ) ) TO reported-purchaseorder.
    ENDLOOP.
  ENDMETHOD.

  METHOD release.                                   " chapter 17's checker decides, the policy says yes or no
    READ ENTITIES OF zr_purchaseordertp IN LOCAL MODE
      ENTITY PurchaseOrder FIELDS ( PurchaseOrderStatus ) WITH CORRESPONDING #( keys )
      RESULT DATA(orders).
    LOOP AT orders INTO DATA(order).
      TRY.
          DATA(findings) = zcl_po_checker=>create( source = NEW lcl_buffer_source( ) )->check( order-PurchaseOrder ).
          DATA(decision) = zcl_po_release_policy=>decide( current_status = order-PurchaseOrderStatus findings = findings ).
        CATCH zcx_po_check INTO DATA(error).
          decision = VALUE #( allowed = abap_false reason = error->get_text( ) ).
      ENDTRY.
      IF decision-allowed = abap_false.
        APPEND VALUE #( %tky = order-%tky ) TO failed-purchaseorder.
        APPEND VALUE #( %tky = order-%tky
                        %msg = new_message_with_text( severity = if_abap_behv_message=>severity-error
                                                      text     = decision-reason ) ) TO reported-purchaseorder.
        CONTINUE.
      ENDIF.
      MODIFY ENTITIES OF zr_purchaseordertp IN LOCAL MODE
        ENTITY PurchaseOrder UPDATE FIELDS ( PurchaseOrderStatus )
        WITH VALUE #( ( %tky = order-%tky PurchaseOrderStatus = zcl_po_release_policy=>status-released ) ).
    ENDLOOP.
    READ ENTITIES OF zr_purchaseordertp IN LOCAL MODE
      ENTITY PurchaseOrder ALL FIELDS WITH CORRESPONDING #( keys )
      RESULT DATA(released).
    result = VALUE #( FOR r IN released ( %tky = r-%tky %param = r ) ).
  ENDMETHOD.
ENDCLASS.

CLASS lhc_item DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    METHODS validatequantity FOR VALIDATE ON SAVE
      IMPORTING keys FOR Item~validateQuantity.
ENDCLASS.

CLASS lhc_item IMPLEMENTATION.
  METHOD validatequantity.
    READ ENTITIES OF zr_purchaseordertp IN LOCAL MODE
      ENTITY Item FIELDS ( OrderQuantity ) WITH CORRESPONDING #( keys )
      RESULT DATA(items).
    LOOP AT items INTO DATA(item) WHERE OrderQuantity <= 0.
      APPEND VALUE #( %tky = item-%tky ) TO failed-item.
      APPEND VALUE #( %tky                   = item-%tky
                      %element-OrderQuantity = if_abap_behv=>mk-on
                      %msg                   = new_message_with_text( severity = if_abap_behv_message=>severity-error
                                                                      text     = `Quantity must be positive` ) ) TO reported-item.
    ENDLOOP.
  ENDMETHOD.
ENDCLASS.
```

*Syntax-checked at ABAP Cloud with abaplint's behavior definition rules on; not run, because no RAP runtime exists outside an SAP system (details at the end).*

- **The global class stays empty.** The logic lives in local handler classes that inherit from `CL_ABAP_BEHAVIOR_HANDLER`, one per entity here.
- **Handler methods are declared by purpose,** for example `FOR VALIDATE ON SAVE`, `FOR DETERMINE ON MODIFY`, `FOR MODIFY ... FOR ACTION`, `FOR INSTANCE AUTHORIZATION` and `FOR INSTANCE FEATURES`.
  - `keys` comes in.
  - `failed`, `reported` and `mapped` are implicit, with fixed names.
  - Methods can't raise exceptions: errors go into `failed` (which instances) and `reported` (messages).
- **`%tky` identifies an instance everywhere.** It contains the key plus the draft indicator, so the same code keeps working after draft is switched on (20.8).
- **`IN LOCAL MODE` skips feature control and authorization.** The business object's own code may set a field that's read-only for users, like the status. It's allowed only inside the business object's implementation.
- **Chapter 17's checker, reused:**
  - `release` builds the checker with `lcl_buffer_source`, a third implementation of `zif_po_source` after chapters 17 to 19
  - it reads through EML, so it sees unsaved changes in the transactional buffer, and passes the findings to the release policy (20.5)
- **No state between calls.** SAP's guide says never to keep data in member variables: handler instances are reused and re-created on nested calls.

## 20.5 The release policy, tested

The business decision sits in a plain class, so it can be unit-tested without RAP:

```abap
"! When may a purchase order be released? Plain ABAP, so it can be unit-tested without RAP
CLASS zcl_po_release_policy DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    CONSTANTS: BEGIN OF status,
                 new      TYPE c LENGTH 1 VALUE 'N',
                 released TYPE c LENGTH 1 VALUE 'R',
               END OF status.
    TYPES: BEGIN OF decision,
             allowed TYPE abap_bool,
             reason  TYPE string,
           END OF decision.
    "! Release is refused for released orders and for orders with errors from the purchase order checker
    CLASS-METHODS decide IMPORTING current_status TYPE c
                                   findings       TYPE zcl_po_checker=>findings
                         RETURNING VALUE(result)  TYPE decision.
    "! Feature control: offer the action only while it can succeed on status alone
    CLASS-METHODS release_enabled IMPORTING current_status TYPE c RETURNING VALUE(result) TYPE abap_bool.
ENDCLASS.

CLASS zcl_po_release_policy IMPLEMENTATION.
  METHOD decide.
    IF current_status = status-released.
      result = VALUE #( allowed = abap_false reason = `Purchase order is already released` ).
      RETURN.
    ENDIF.
    DATA(errors) = zcl_po_checker=>errors( findings ).
    IF errors > 0.
      DATA(first) = findings[ severity = 'E' ].
      result = VALUE #( allowed = abap_false
                        reason  = |{ errors } error(s), first in item { condense( |{ first-po_item ALPHA = OUT }| ) }: { first-text }| ).
      RETURN.
    ENDIF.
    result = VALUE #( allowed = abap_true ).
  ENDMETHOD.

  METHOD release_enabled.
    result = xsdbool( current_status <> status-released ).
  ENDMETHOD.
ENDCLASS.
```

```abap
"! Test double for the checker's data source (as in chapter 17)
CLASS ltd_po_source DEFINITION FINAL FOR TESTING.
  PUBLIC SECTION.
    INTERFACES zif_po_source.
    DATA items TYPE zif_po_source=>items.
ENDCLASS.

CLASS ltd_po_source IMPLEMENTATION.
  METHOD zif_po_source~items_of.
    result = items.
  ENDMETHOD.

  METHOD zif_po_source~agreed_price.
    result = '4.40'.
  ENDMETHOD.
ENDCLASS.

CLASS ltc_release_policy DEFINITION FINAL FOR TESTING RISK LEVEL HARMLESS DURATION SHORT.
  PRIVATE SECTION.
    DATA source TYPE REF TO ltd_po_source.
    METHODS setup.
    METHODS findings RETURNING VALUE(result) TYPE zcl_po_checker=>findings RAISING zcx_po_check.
    METHODS clean_new_order_is_allowed FOR TESTING RAISING cx_static_check.
    METHODS released_order_is_refused FOR TESTING RAISING cx_static_check.
    METHODS order_with_errors_is_refused FOR TESTING RAISING cx_static_check.
    METHODS feature_control FOR TESTING.
ENDCLASS.

CLASS ltc_release_policy IMPLEMENTATION.
  METHOD setup.
    source = NEW #( ).
    source->items = VALUE #( ( po_item = '00010' material = 'PAPER-A4' supplier = '0000100042'
                               net_price = '4.40' quantity = 50 delivery = '20270115' ) ).
  ENDMETHOD.

  METHOD findings.                                  " chapter 17's checker on the test data
    result = zcl_po_checker=>create( source = source today = '20261220' )->check( '4500000001' ).
  ENDMETHOD.

  METHOD clean_new_order_is_allowed.
    DATA(decision) = zcl_po_release_policy=>decide( current_status = zcl_po_release_policy=>status-new findings = findings( ) ).
    cl_abap_unit_assert=>assert_equals( act = decision-allowed exp = abap_true ).
  ENDMETHOD.

  METHOD released_order_is_refused.
    DATA(decision) = zcl_po_release_policy=>decide( current_status = zcl_po_release_policy=>status-released findings = findings( ) ).
    cl_abap_unit_assert=>assert_equals( act = decision-reason exp = `Purchase order is already released` ).
  ENDMETHOD.

  METHOD order_with_errors_is_refused.               " 5.50 is 25% above the agreed 4.40: an error
    source->items[ 1 ]-net_price = '5.50'.
    DATA(decision) = zcl_po_release_policy=>decide( current_status = zcl_po_release_policy=>status-new findings = findings( ) ).
    cl_abap_unit_assert=>assert_equals( act = decision-allowed exp = abap_false ).
    cl_abap_unit_assert=>assert_equals( act = decision-reason
                                        exp = `1 error(s), first in item 10: Price 5.50 is 25.0% off the agreed 4.40` ).
  ENDMETHOD.

  METHOD feature_control.
    cl_abap_unit_assert=>assert_true( zcl_po_release_policy=>release_enabled( zcl_po_release_policy=>status-new ) ).
    cl_abap_unit_assert=>assert_false( zcl_po_release_policy=>release_enabled( zcl_po_release_policy=>status-released ) ).
  ENDMETHOD.
ENDCLASS.
```

Result of the run:

```output
abaplint (ABAP 7.57): abaplint: 0 issue(s) found, 22 file(s) analyzed
ZCL_PO_RELEASE_POLICY: ltc_release_policy->clean_new_order_is_allowed
ZCL_PO_RELEASE_POLICY: ltc_release_policy->released_order_is_refused
ZCL_PO_RELEASE_POLICY: ltc_release_policy->order_with_errors_is_refused
ZCL_PO_RELEASE_POLICY: ltc_release_policy->feature_control
ABAP Unit (abaplint transpiler 2.15.6, SQLite): 4 tests, 0 failed
abaplint (ABAP Cloud, main objects): abaplint: 0 issue(s) found, 7 file(s) analyzed
abaplint (ABAP Cloud, RAP business object): abaplint: 0 issue(s) found, 9 file(s) analyzed
abaplint (ABAP Cloud, with the ABAP Unit include): abaplint: 4 issue(s) found, 10 file(s) analyzed
   Statement does not exist in the configured ABAP version(or a parser error), "CLASS" (parser_error) [E]
   Friend class LTC_PURCHASEORDER does not exist (check_syntax) [E]
   Statement does not exist in the configured ABAP version(or a parser error), "CREATE" (parser_error) [E]
   Method changing parameter "FAILED" does not exist (check_syntax) [E]
abaplint (ABAP Cloud, draft variant): abaplint: 0 issue(s) found, 9 file(s) analyzed
```

✅ *Verified: the policy and chapter 17's checker ran as ABAP Unit on the local runtime; the business object was syntax-checked (details at the end).*

- **The handler is a thin adapter:** it reads the buffer, calls the checker and the policy, and writes `failed` and `reported`. What's worth testing runs here without a business object.
- **The four abaplint findings in the run** are on the test include of 20.10: statements from SAP's testing guide that abaplint 2.120.149 doesn't support.

## 20.6 EML from outside the business object

```abap
"! Using the purchase order business object from outside: create with items, save, release
CLASS zcl_po_eml_demo DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    CLASS-METHODS create_and_release RETURNING VALUE(result) TYPE string.
ENDCLASS.

CLASS zcl_po_eml_demo IMPLEMENTATION.
  METHOD create_and_release.
    " 1. create an order and its item in one request; %cid links them before keys exist
    MODIFY ENTITIES OF zr_purchaseordertp
      ENTITY PurchaseOrder
        CREATE FIELDS ( PurchaseOrder Supplier PurchaseOrderDate )
        WITH VALUE #( ( %cid              = 'ORDER'
                        PurchaseOrder     = '4500000100'
                        Supplier          = '0000100042'
                        PurchaseOrderDate = cl_abap_context_info=>get_system_date( ) ) )
        CREATE BY \_Item
        FIELDS ( PurchaseOrderItem Material NetPriceAmount DocumentCurrency OrderQuantity OrderQuantityUnit DeliveryDate )
        WITH VALUE #( ( %cid_ref = 'ORDER'
                        %target  = VALUE #( ( %cid              = 'ITEM10'
                                              PurchaseOrderItem = '00010'
                                              Material          = 'PAPER-A4'
                                              NetPriceAmount    = '4.40'
                                              DocumentCurrency  = 'EUR'
                                              OrderQuantity     = 50
                                              OrderQuantityUnit = 'PAK'
                                              DeliveryDate      = '20270115' ) ) ) )
      MAPPED DATA(mapped)
      FAILED DATA(failed)
      REPORTED DATA(reported).
    IF failed IS NOT INITIAL.
      result = `create refused`.
      RETURN.
    ENDIF.

    " 2. save: determinations and validations on save run now; a failed validation stops the save
    COMMIT ENTITIES RESPONSE OF zr_purchaseordertp
      FAILED DATA(failed_save)
      REPORTED DATA(reported_save).
    IF sy-subrc <> 0.
      result = `save refused`.
      RETURN.
    ENDIF.

    " 3. run the action, then save again
    MODIFY ENTITIES OF zr_purchaseordertp
      ENTITY PurchaseOrder
        EXECUTE release FROM VALUE #( ( PurchaseOrder = '4500000100' ) )
      RESULT DATA(released)
      FAILED failed
      REPORTED reported.
    IF failed IS NOT INITIAL.
      ROLLBACK ENTITIES.                            " drop the refused change from the buffer
      result = `release refused`.
      RETURN.
    ENDIF.
    COMMIT ENTITIES.
    result = COND #( WHEN sy-subrc = 0 THEN `released` ELSE `save refused` ).
  ENDMETHOD.
ENDCLASS.
```

*Not run: syntax-checked at ABAP Cloud only, because no RAP runtime exists outside an SAP system (details at the end).*

- **Long form:**
  - `MODIFY ENTITIES OF` the root, then `ENTITY` per alias and operation
  - several operations and entities go in one request
  - without `FAILED` you get a syntax warning
- **`FIELDS ( ... ) WITH` sets `%control` for you.** Only the listed fields count; on create the others stay initial. `FROM` needs `%control` filled by hand.
- **Creating related instances together:**
  - `%cid` names a new instance before it has a key
  - `CREATE BY \_Item` with `%cid_ref` and `%target` creates its items in the same request
  - `%cid` is valid only within one request
- **`COMMIT ENTITIES` starts the save sequence:**

| `sy-subrc` | Meaning |
|---|---|
| 0 | Saved |
| 4 | Refused in the early phase (a validation failed): `failed` is filled and the buffer is kept, so fix the data or `ROLLBACK ENTITIES` |
| 8 | Failed in the late phase: the buffer is cleared, and `ROLLBACK ENTITIES` is needed before continuing |

- **`COMMIT ENTITIES` is forbidden inside behavior pools.** OData services commit implicitly.

## 20.7 What code may do in which phase

| Where | Allowed | Not allowed |
|---|---|---|
| All handler methods | EML reads | `COMMIT`/`ROLLBACK WORK` or `ENTITIES`, writes to the database, update-task function modules, raising events |
| Validations, feature control, authorization | Reading | EML `MODIFY` |
| On-save determinations and validations | EML reads | Authorization checks |
| Saver: `save`, `save_modified`, `adjust_numbers` | Database writes, update-task function modules, raising events | EML `MODIFY` (only in `finalize` and `cleanup_finalize`) |

- **Managed with additional or unmanaged save:**
  - `managed with additional save` adds your own `save_modified` (change documents, an application log)
  - `with unmanaged save` replaces the framework's database writes
  - there's one saver class (`LSC_`, inheriting from `CL_ABAP_BEHAVIOR_SAVER`) per business object
- **Unmanaged business objects** implement the buffer, create, update, delete, read and lock, and the save methods themselves. That's the route for existing function modules, and the managed route for new applications.

## 20.8 Draft

The same behavior definition with draft switched on:

```sql
managed implementation in class zbp_r_purchaseordertp unique;
strict ( 2 );
with draft;

define behavior for ZR_PurchaseOrderTP alias PurchaseOrder
persistent table zpo_header
draft table zpo_header_d
lock master total etag LastChangedAt
authorization master ( instance )
etag master LocalLastChangedAt
{
  create;
  update;
  delete;
  association _Item { create; with draft; }

  field ( mandatory : create, readonly : update ) PurchaseOrder;
  field ( mandatory ) Supplier;
  field ( readonly ) PurchaseOrderStatus, CreatedBy, CreatedAt, LastChangedBy, LastChangedAt, LocalLastChangedAt;

  determination setInitialStatus on modify { create; }
  validation validateSupplier on save { create; field Supplier; }
  action ( features : instance ) release result [1] $self;

  draft action Edit;
  draft action Activate optimized;
  draft action Discard;
  draft action Resume;
  draft determine action Prepare
  {
    validation validateSupplier;
    validation Item~validateQuantity;
  }

  mapping for zpo_header
  {
    PurchaseOrder       = po_number;
    Supplier            = supplier;
    PurchaseOrderDate   = order_date;
    PurchaseOrderStatus = status;
    CreatedBy           = created_by;
    CreatedAt           = created_at;
    LastChangedBy       = last_changed_by;
    LastChangedAt       = last_changed_at;
    LocalLastChangedAt  = local_changed_at;
  }
}

define behavior for ZR_PurchaseOrderItemTP alias Item
persistent table zpo_item
draft table zpo_item_d
lock dependent by _PurchaseOrder
authorization dependent by _PurchaseOrder
etag master LocalLastChangedAt
{
  update;
  delete;
  association _PurchaseOrder { with draft; }

  field ( readonly ) PurchaseOrder, LocalLastChangedAt;
  field ( mandatory : create, readonly : update ) PurchaseOrderItem;
  field ( mandatory ) Material, OrderQuantity;

  validation validateQuantity on save { create; field OrderQuantity; }

  mapping for zpo_item
  {
    PurchaseOrder      = po_number;
    PurchaseOrderItem  = po_item;
    Material           = material;
    NetPriceAmount     = net_price;
    DocumentCurrency   = currency;
    OrderQuantity      = quantity;
    OrderQuantityUnit  = order_unit;
    DeliveryDate       = delivery;
    LocalLastChangedAt = local_changed_at;
  }
}
```

*Syntax-checked like the plain version. The draft tables it names were not created (see below).*

- **`with draft;` applies to the whole business object.**
  - Each entity gets a `draft table` next to its persistent table.
  - The associations get `with draft`.
  - `%is_draft` in `%tky` tells draft and active instances apart.
- **Draft tables:**
  - ADT generates them with a quick fix from the behavior definition: every element plus SAP's admin include `sych_bdl_draft_admin_inc`
  - regenerating overwrites them, so keep them in sync after model changes
  - never read or write them with SQL; always go through EML
- **`total etag LastChangedAt` is mandatory with draft.** It comes directly after `lock master` and is checked when a draft is resumed after its lock expired. SAP recommends a separate field from the `etag master`.
- **Draft actions:**
  - with `strict ( 2 )` they're declared explicitly, on the lock master only
  - `Edit` copies the active instance into a draft
  - `Activate optimized` runs `Prepare` and saves the draft as active
  - `Discard` deletes the draft; `Resume` re-creates an expired lock
  - the framework implements all of them; `with additional implementation` adds a method of your own (`FOR MODIFY ... FOR ACTION`)
- **`Prepare` runs the validations assigned to it.** SAP strongly recommends assigning validations, so their messages reach the user before activation.
- **Authorization:** `Edit` and `Resume` check authorization, while `Activate`, `Discard` and `Prepare` don't. Block activation with a validation.

## 20.9 Projections, and where the service comes in

- **The layer above:**
  - a projection layer (`C_` views with `provider contract transactional_query`, and a projection behavior definition with `use create`, `use action release`) exposes a subset of the business object to one service
  - chapter 21 builds it with the service definition, binding and Fiori elements app
- **SAP's ADT wizard** can generate the full stack (tables, views, behavior, projection, service) from scratch, with manual input or Joule. Review what it generates as you would hand-written code.

## 20.10 Testing RAP

SAP's guide says not to test handler logic through EML from the consumer side, because a `MODIFY ... CREATE` also fires determinations, validations, feature control and authorization. Instead, instantiate the handler class and call its method directly:

```abap
"! @testing BDEF:ZR_PURCHASEORDERTP
CLASS ltc_purchaseorder DEFINITION FINAL FOR TESTING RISK LEVEL HARMLESS DURATION SHORT.
  PRIVATE SECTION.
    CLASS-DATA cut TYPE REF TO lhc_purchaseorder.            " the handler class, reachable as a friend
    CLASS-DATA environment TYPE REF TO if_botd_txbufdbl_bo_test_env.
    CLASS-METHODS class_setup.
    CLASS-METHODS class_teardown.
    METHODS setup.
    METHODS missing_supplier_fails FOR TESTING.
ENDCLASS.

CLASS ltc_purchaseorder IMPLEMENTATION.
  METHOD class_setup.                               " a transactional buffer double replaces the BO's buffer
    CREATE OBJECT cut FOR TESTING.
    environment = cl_botd_txbufdbl_bo_test_env=>create(
      environment_config = cl_botd_txbufdbl_bo_test_env=>prepare_environment_config(
                             )->set_bdef_dependencies( bdef_dependencies = VALUE #( ( 'ZR_PURCHASEORDERTP' ) ) ) ).
  ENDMETHOD.

  METHOD class_teardown.
    environment->destroy( ).
  ENDMETHOD.

  METHOD setup.
    environment->clear_doubles( ).
  ENDMETHOD.

  METHOD missing_supplier_fails.                    " call the validation directly, not through EML
    DATA orders TYPE TABLE FOR CREATE zr_purchaseordertp\\PurchaseOrder.
    DATA failed TYPE RESPONSE FOR FAILED LATE zr_purchaseordertp.
    DATA reported TYPE RESPONSE FOR REPORTED LATE zr_purchaseordertp.
    orders = VALUE #( ( %cid                   = 'ORDER'
                        PurchaseOrder          = '4500000001'
                        Supplier               = ''
                        %control-PurchaseOrder = if_abap_behv=>mk-on
                        %control-Supplier      = if_abap_behv=>mk-on ) ).
    environment->get_test_double( 'ZR_PURCHASEORDERTP' )->insert_test_data( instances = orders ).

    cut->validatesupplier( EXPORTING keys     = VALUE #( ( PurchaseOrder = '4500000001' ) )
                           CHANGING  failed   = failed
                                     reported = reported ).

    cl_abap_unit_assert=>assert_equals( act = lines( failed-purchaseorder ) exp = 1 ).
    cl_abap_unit_assert=>assert_equals( act = lines( reported-purchaseorder ) exp = 1 ).
  ENDMETHOD.
ENDCLASS.
```

*Not checkable here: abaplint 2.120.149 doesn't parse `DEFINITION DEFERRED FOR TESTING` or `CREATE OBJECT ... FOR TESTING` at any ABAP version, and doesn't know the implicit `failed` parameter of handler methods. Both statements are SAP's documented forms. Not run.*

- **Calling the handler directly:**
  - the handler class names the test class as a friend (`FRIENDS ltc_purchaseorder`, after `DEFINITION DEFERRED FOR TESTING`) so the test can call its private methods
  - `CREATE OBJECT ... FOR TESTING` creates it
  - validations get responses typed `RESPONSE FOR FAILED LATE` and `REPORTED LATE`
- **SAP's two RAP test doubles:**
  - `CL_BOTD_TXBUFDBL_BO_TEST_ENV` gives a transactional buffer double, filled with `insert_test_data( instances = ... )`, so the handler's EML reads find test data
  - `CL_BOTD_MOCKEMLAPI_BO_TEST_ENV` mocks EML calls instead: `configure_call( )->for_read( )->when_input( ... )->then_set_output( ... )`, with `verify( )` for call counts
- **SAP's RAP guide shows another route:** `CL_CDS_TEST_ENVIRONMENT` for the tables behind the EML reads, and `ROLLBACK ENTITIES` in `teardown`.
- **`"! @testing BDEF:ZR_PURCHASEORDERTP`** links the tests to the behavior definition, so they can be run from it in ADT.
- **Keep decisions in plain classes,** as with the release policy. They run with any ABAP Unit setup and need no business object.

## 20.11 A Python consistency checker for RAP

abaplint checks the syntax of behavior definitions and EML, but on this business object it let five real mistakes through: a wrong field in `READ ENTITIES`, a wrong entity in `failed-...`, a handler method for a validation that doesn't exist, a mapping to an unknown element, and a table that doesn't exist. This checker cross-references the behavior definition, the CDS views, the tables and the ABAP code:

```python
# rap_consistency.py: cross-check a RAP business object's behavior definition, CDS views, tables and ABAP code
import glob, os, re
import xml.etree.ElementTree as ET

def cds_elements(source: str):
    """Element and association names of a CDS view entity."""
    body = source[source.index("{") + 1:source.rindex("}")]
    body = re.sub(r"--[^\n]*|@[^\n]*", "", body)
    names = set()
    for part in re.split(r",\s*\n", body):
        tokens = part.split()
        if not tokens:
            continue
        names.add(tokens[-1].split(".")[-1])          # "Header.supplier as Supplier" -> Supplier, "_Item" -> _Item
    return names

def cds_targets(source: str):
    """Association name -> target view, from 'composition ... of X as _A' and 'association ... to [parent] X as _A'."""
    return {name.lower(): target.lower() for target, name in
            re.findall(r"(?:composition|association)\b[^\n]*?\b(?:of|to)\s+(?:parent\s+)?(\w+)\s+as\s+(_\w+)", source, re.I)}

def table_fields(xml_text: str):
    return {f.findtext("FIELDNAME").lower() for f in ET.fromstring(xml_text).iter("DD03P")}

def own_operations(body: str) -> str:
    """The body without what the framework implements: Prepare, and draft actions without an additional implementation."""
    body = re.sub(r"draft determine action \w+[^;{]*(?:\{.*?\}|;)", "", body, flags=re.S)
    return re.sub(r"draft action (?![^;]*with additional implementation)[^;]*;", "", body)

def parse_bdef(text: str):
    entities = {}
    for m in re.finditer(r"define behavior for (\w+)(?: alias (\w+))?(.*?)\{(.*?)\n\}", text, re.S | re.I):
        view, alias, head, body = m.group(1), m.group(2) or m.group(1), m.group(3), m.group(4)
        entities[alias.lower()] = {
            "alias": alias, "view": view.lower(), "head": head, "body": body,
            "tables": re.findall(r"(?:persistent|draft) table (\w+)", head),
            "ops": {(kind.lower(), name.lower()) for kind, name in
                    re.findall(r"\b(validation|determination|action)\b(?:\s*\([^)]*\))?\s+(\w+)", own_operations(body))},
            "mappings": re.findall(r"mapping for (\w+)\s*\{(.*?)\}", body, re.S),
            "fields": [n for group in re.findall(r"field\s*\([^)]*\)\s*([^;]+);", body) for n in re.split(r"[\s,]+", group) if n],
            "etag": re.findall(r"etag (?:master|dependent by \w+) (\w+)|total etag (\w+)", head),
            "associations": re.findall(r"association (_\w+)", body),
        }
    return entities

def check(folder: str, ddic: str) -> list[str]:
    problems = []
    views = {os.path.basename(p).split(".")[0]: cds_elements(open(p, encoding="utf-8").read())
             for p in glob.glob(f"{folder}/*.ddls.asddls")}
    targets = {os.path.basename(p).split(".")[0]: cds_targets(open(p, encoding="utf-8").read())
               for p in glob.glob(f"{folder}/*.ddls.asddls")}
    tables = {os.path.basename(p).split(".")[0]: table_fields(open(p, encoding="utf-8").read())
              for p in glob.glob(f"{ddic}/*.tabl.xml")}
    bdef = parse_bdef("".join(open(p, encoding="utf-8").read() for p in glob.glob(f"{folder}/*.bdef.asbdef")))
    code = "\n".join(open(p, encoding="utf-8").read() for p in glob.glob(f"{folder}/*.abap"))
    elements = {a: views.get(e["view"], set()) for a, e in bdef.items()}
    lower = {a: {n.lower() for n in names} for a, names in elements.items()}

    for alias, e in bdef.items():
        for t in e["tables"]:
            if t.lower() not in tables:
                problems.append(f"{e['alias']}: table {t} does not exist")
        for table, pairs in e["mappings"]:
            for element, field in re.findall(r"(\w+)\s*=\s*(\w+)", pairs):
                if element.lower() not in lower[alias]:
                    problems.append(f"{e['alias']}: mapping names {element}, which is not an element of {e['view']}")
                if field.lower() not in tables.get(table.lower(), set()):
                    problems.append(f"{e['alias']}: mapping names {table}-{field}, which does not exist")
        for name in e["fields"] + [n for pair in e["etag"] for n in pair if n] + e["associations"]:
            if name.lower() not in lower[alias]:
                problems.append(f"{e['alias']}: {name} is not an element or association of {e['view']}")
        for kind, name in sorted(e["ops"]):           # every validation, determination and action needs a handler method
            word = {"validation": "VALIDATE", "determination": "DETERMINE", "action": "ACTION"}[kind]
            if not re.search(rf"FOR\s+{word}\b[^.]*?\b{e['alias']}~{name}\b", code, re.I | re.S):
                problems.append(f"{e['alias']}: {kind} {name} has no handler method")
        if re.search(r"authorization master\s*\(\s*instance", e["head"], re.I) and \
                not re.search(rf"FOR INSTANCE AUTHORIZATION[^.]*FOR {e['alias']}\b", code, re.I | re.S):
            problems.append(f"{e['alias']}: instance authorization has no handler method")
        if "features : instance" in e["body"] and \
                not re.search(rf"FOR INSTANCE FEATURES[^.]*FOR {e['alias']}\b", code, re.I | re.S):
            problems.append(f"{e['alias']}: instance features have no handler method")

    # handler methods must name operations the behavior definition has
    for alias, name in re.findall(r"FOR\s+(?:VALIDATE ON SAVE|DETERMINE ON (?:MODIFY|SAVE))\s+IMPORTING\s+keys\s+FOR\s+(\w+)~(\w+)", code, re.I):
        if alias.lower() not in bdef or not any(n == name.lower() for _, n in bdef[alias.lower()]["ops"]):
            problems.append(f"handler method for {alias}~{name}: no such validation or determination")
    # EML: field lists after ENTITY alias [BY \_assoc] ... FIELDS ( ... )
    for alias, assoc, fields in re.findall(r"ENTITY\s+(\w+)\s+(?:BY\s+\\(\w+)\s+)?(?:UPDATE\s+|CREATE\s+)?FIELDS\s*\(([^)]*)\)", code, re.I):
        target = alias.lower()
        if assoc and alias.lower() in bdef:           # fields belong to the association's target entity
            view = targets.get(bdef[alias.lower()]["view"], {}).get(assoc.lower())
            target = next((a for a, e in bdef.items() if e["view"] == view), target)
        for f in fields.split():
            if target in lower and f.lower() not in lower[target]:
                problems.append(f"EML: {f} is not an element of entity {bdef[target]['alias']}")
    for kind, alias in re.findall(r"\b(failed|reported|mapped)-(\w+)", code, re.I):
        if alias.lower() not in bdef:
            problems.append(f"EML: {kind}-{alias} names no entity of the business object")
    return problems

MISTAKES = [  # the kinds of mistake abaplint 2.120.149 let through in this chapter's checks
    ("rap/zbp_r_purchaseordertp.clas.locals_imp.abap", "FIELDS ( Supplier ) WITH VALUE", "FIELDS ( Suplier ) WITH VALUE"),
    ("rap/zbp_r_purchaseordertp.clas.locals_imp.abap", "TO failed-purchaseorder.", "TO failed-purchaseordr."),
    ("rap/zbp_r_purchaseordertp.clas.locals_imp.abap", "FOR PurchaseOrder~validateSupplier.", "FOR PurchaseOrder~validateSuplier."),
    ("rap/zr_purchaseordertp.bdef.asbdef", "Supplier            = supplier;", "Suppliers           = supplier;"),
    ("rap/zr_purchaseordertp.bdef.asbdef", "persistent table zpo_item", "persistent table zpo_items"),
]

if __name__ == "__main__":
    print("business object as written:", check("rap", "ddic") or "no problems")
    import shutil, tempfile
    with tempfile.TemporaryDirectory() as tmp:        # the same files with 20.8's behavior definition
        shutil.copytree("rap", f"{tmp}/rap")
        shutil.copy("rap_draft/zr_purchaseordertp.bdef.asbdef", f"{tmp}/rap")
        print("draft version of 20.8:", "; ".join(check(f"{tmp}/rap", "ddic")) or "no problems")
    for path, good, bad in MISTAKES:
        with tempfile.TemporaryDirectory() as tmp:
            shutil.copytree("rap", f"{tmp}/rap")
            target = f"{tmp}/{path}"
            text = open(target, encoding="utf-8").read()
            assert good in text, good
            open(target, "w", encoding="utf-8").write(text.replace(good, bad, 1))
            print(f"after '{bad.strip()}':", "; ".join(check(f"{tmp}/rap", "ddic")) or "NOT FOUND")
```

```output
business object as written: no problems
draft version of 20.8: PurchaseOrder: table zpo_header_d does not exist; Item: table zpo_item_d does not exist
after 'FIELDS ( Suplier ) WITH VALUE': EML: Suplier is not an element of entity PurchaseOrder
after 'TO failed-purchaseordr.': EML: failed-purchaseordr names no entity of the business object
after 'FOR PurchaseOrder~validateSuplier.': PurchaseOrder: validation validatesupplier has no handler method; handler method for PurchaseOrder~validateSuplier: no such validation or determination
after 'Suppliers           = supplier;': PurchaseOrder: mapping names Suppliers, which is not an element of zr_purchaseordertp
after 'persistent table zpo_items': Item: table zpo_items does not exist
```

✅ *Verified: run with Python 3.12; each mistake was also confirmed to pass abaplint unnoticed (details at the end).*

- **What it checks:**
  - tables exist
  - mappings name real elements and fields
  - fields, ETags and associations named in the behavior definition exist
  - every validation, determination and action has a handler method, and every handler names a real one
  - draft actions need a handler method only `with additional implementation` (20.8)
  - instance authorization and features have handlers
  - EML field lists and response entities match the model
- **What it doesn't:**
  - types and dynamic EML
  - draft tables generated by ADT (it reports them as missing, as in the second line of the output)
  - names inside `Prepare` (abaplint doesn't notice a wrong one either)
  - anything only the ABAP compiler or the RAP runtime knows

  Activation in ADT remains the real check; this catches the mistakes earlier, and in code an AI agent wrote.

> [!WARNING]
> **⚠️ Pitfalls when building RAP business objects**
> - **`field ( mandatory )` checks nothing at runtime.** Enforce it with a validation.
> - **One failed validation rejects the whole buffer.** Until the data is fixed or `ROLLBACK ENTITIES` runs, nothing can be saved.
> - **`COMMIT WORK` in a behavior pool is a runtime error.** So are database writes outside the save methods.
> - **`%key` instead of `%tky` breaks when draft comes.** Use `%tky` from the start.
> - **Draft activation skips authorization methods.** Block it with a validation.
> - **Handler state doesn't survive.** Member variables aren't a cache between calls.

## 20.12 In production

| Concern | Practice |
|---|---|
| Design | Managed for new objects; unmanaged or additional save to wrap existing logic; `strict ( 2 )` always |
| Logic | Business decisions in plain classes; handlers read, delegate and report |
| Messages | `reported` with `%element` so the UI marks the field; texts from message classes in real code |
| Security | Instance authorization per object (chapter 19's authorization object here); feature control for what the state allows; both must agree for a UI button |
| Draft | Validations assigned to `Prepare`; draft tables regenerated after model changes; separate total ETag field |
| Testing | Handler methods called directly with SAP's test doubles; decisions in plain unit tests; the consistency check in the pipeline |

## 20.13 Added by Claude, not from the sources

- **Write the release reason in the message.** "1 error, first in item 10: price 25% off the agreed price" saves a support call that a bare "release failed" causes.
- **Run the consistency checker on generated code.** Wizards and AI agents produce behavior definitions and handlers quickly; names drift exactly where abaplint looks away.
- **Keep validations about data and actions about state changes.** A validation that changes data, or an action that only checks, makes the order of events hard to follow.

## 20.14 Interview corner

**What interviewers listen for:** managed versus unmanaged, the transactional phases, what validations and determinations may do, EML responses, draft, and testing.

### 🟢 Basic

<details class="qa"><summary>What are the parts of a RAP business object?</summary>

- A CDS data model (root view entity, compositions), a behavior definition (operations, locks, authorization, validations, determinations, actions), and a behavior pool with the handler classes.
- Managed: the framework does create, update, delete, locks and save; unmanaged: your code does.
- *Stronger answer:* a projection layer and service definition expose it as OData; the same business object is used by EML in ABAP.

</details>

<details class="qa"><summary>Validation or determination?</summary>

- A validation checks and reports: `failed` and `reported`, no EML `MODIFY`, runs on save.
- A determination computes values: on modify or on save, idempotent, no `failed` response.
- *Stronger answer:* one failed validation rejects the whole transactional buffer; with draft, validations are assigned to `Prepare` so users see messages before activation.

</details>

### 🟡 Intermediate

<details class="qa"><summary>What happens on COMMIT ENTITIES?</summary>

- The save sequence runs: early phase (on-save determinations, validations), then late phase (save).
- `sy-subrc` 4: refused early, buffer kept; 8: failed late, buffer cleared and `ROLLBACK ENTITIES` needed; 0: saved.
- *Stronger answer:* it's forbidden inside behavior pools; OData commits implicitly; check `sy-subrc` and `failed` every time.

</details>

<details class="qa"><summary>Why %tky and IN LOCAL MODE?</summary>

- `%tky` is the key plus the draft indicator (and preliminary IDs with late numbering), so code works with and without draft.
- `IN LOCAL MODE` lets the business object's own code skip feature control and authorization, for example to set a read-only status.
- *Stronger answer:* local mode exists only inside the implementation; external callers always go through the checks.

</details>

### 🔴 Senior

<details class="qa"><summary>Wrap an existing ECC purchase order BAPI into RAP. Which route and why?</summary>

- Unmanaged, or managed with unmanaged save, because the business logic already lives in the BAPI.
- The save sequence calls the BAPI in the late phase; failures there need the failed-saver handling and `ROLLBACK ENTITIES`.
- Validations and feature control where the UI needs early feedback; the BAPI's checks remain the final word.
- *Stronger answer:* for clean core, prefer SAP's released business objects (such as the purchase order successor from chapter 16) over wrapping the BAPI at all.

</details>

> [!TIP]
> **🧩 Design question:** Add a two-step approval to the purchase order: orders over 10,000 need a manager's approval before release. Design the fields, the behavior definition (actions, feature control, validations), who may run which action, and how you test it without an SAP system.

## Cheat sheet

| Need | Where | Form |
|---|---|---|
| Check data before saving | Behavior definition + handler | `validation v on save { create; field F; }` + `FOR VALIDATE ON SAVE` |
| Set values automatically | Behavior definition + handler | `determination d on modify { create; }` + `FOR DETERMINE ON MODIFY` |
| A business operation | Behavior definition + handler | `action ( features : instance ) a result [1] $self;` + `FOR MODIFY ... FOR ACTION` |
| Enable/disable per instance | Handler | `FOR INSTANCE FEATURES`, `%features-%action-a = if_abap_behv=>fc-o-enabled` |
| Read the buffer in the BO | Handler | `READ ENTITIES OF root IN LOCAL MODE ENTITY e FIELDS ( ... ) WITH CORRESPONDING #( keys ) RESULT ...` |
| Report an error | Handler | `failed-e` (keys) and `reported-e` (`%tky`, `%element-F`, `%msg`) |
| Change from outside | Consumer | `MODIFY ENTITIES OF root ENTITY e CREATE FIELDS ( ... ) WITH ... MAPPED ... FAILED ... REPORTED ...` |
| Save | Consumer | `COMMIT ENTITIES ...` and check `sy-subrc` (0/4/8) |
| Test a handler | Test include | `CREATE OBJECT cut FOR TESTING`, buffer double, call the method directly |

## Recap

- A business object is a CDS model, a behavior definition and a behavior pool; managed for new, unmanaged to wrap.
- Validations check, determinations compute, actions change state, feature control and authorization gate the UI.
- EML is the API; `%tky`, `%cid` and the responses `failed`, `reported`, `mapped` carry the conversation.
- Save happens in phases, and behavior pools never commit.
- Draft is a header line plus tables, a total ETag and draft actions.
- Keep decisions in plain classes, call handlers directly in tests, and check names across the model.

## Practice

To try this on a system: SAP ended the ABAP Cloud Developer Trial on 17 Nov 2026 (SAP Community post, updated Nov 2026). SAP Learning's RAP course offers a paid practice system on the SAP BTP ABAP environment.

1. Add a determination that copies the order date from `cl_abap_context_info=>get_system_date( )` on create when it's empty, and say why it must be idempotent.
2. Add a validation `validateDeliveryDate` on the item that refuses dates in the past, and assign it to `Prepare` in the draft variant.
3. Extend `rap_consistency.py` to check that every field named in a validation's trigger list (`field F`) exists.
4. Write a test for `validatequantity` in the style of `ltc_purchaseorder`, with an item in the buffer double.

## How this chapter was checked

- **Read in full on 20 Dec 2026:**
  - ABAP keyword documentation (Standard ABAP), RAP:
    - the behavior definition header, `strict` and `strict ( 2 )`, entity definition and characteristics
    - locking, authorization, ETag, early and late numbering, field characteristics
    - standard operations and operations for associations, non-factory actions, validations, determinations, draft actions, feature control
    - handler methods, the saver class, the restrictions in handler and saver methods
    - `MODIFY ENTITIES` (both forms), `READ ENTITIES`, `COMMIT ENTITIES`, keys in RAP
    - release news for the behavior definition language in 7.56
  - SAP Help, RAP development guide:
    - business object, implementation types
    - draft business object, draft table, total ETag, draft actions
    - modelling, validations, determinations, actions, feature control
    - test concepts, unit tests, the managed scenario test class
    - naming conventions
  - GitHub, SAP's EML cheat sheet (Aug 2026) and the RAP part of the unit test cheat sheet
  - SAP Learning, the RAP course page and the lesson *Defining Business Objects and their Behavior*
  - SAP Community, the ABAP Cloud Developer Trial 2025 post (Aug 2026, updated Nov 2026)
- **Not read:**
  - keyword documentation pages on `with draft`, draft tables, type mapping, side effects, factory actions, parameters, the behavior pool class statements and the transactional phase pages
  - release news beyond 7.56
  - the RAP guide's integration test and what's-new pages
  - the course lessons on EML and on actions
  - SAP's separate behavior definition cheat sheet (Jan 2026)
- **Run:**
  - `rap_consistency.py` with Python 3.12, output as shown
  - its draft handling, corrected on 24 Dec 2026, on eight more variants of 20.8's behavior definition:
    - `Edit` and `Activate` `with additional implementation`, without and with a method
    - `Prepare` without a block, `extensible`, and with a wrong name inside
    - `release` without its method
  - 4 ABAP Unit tests (release policy with chapter 17's checker) on the abaplint transpiler 2.15.6, all passed
- **Syntax-checked with abaplint 2.120.149 at ABAP Cloud** (behavior definition and CDS rules on), with no findings:
  - the business object (views, behavior definition, behavior pool), the EML consumer and the draft variant
  - abaplint rejected a broken behavior definition keyword, but let through the five mistakes in 20.11, confirmed one by one
- **Not checked by any tool:**
  - the test include (four findings, all on statements abaplint doesn't support)
  - the names inside EML beyond what `rap_consistency.py` covers
  - the draft tables, which weren't created
- **Not run:** the business object itself, since no RAP runtime exists outside an SAP system.
- **Differences in SAP's material, handled above:**
  - SAP's guide tests with the CDS test double framework and `ROLLBACK ENTITIES`, while the cheat sheet uses the RAP business object test doubles (both shown)
  - the cheat sheet once names the wrong base class for saver failures (`CL_ABAP_BEHAVIOR_SAVER_FAILED` is right)
  - one keyword documentation page says global feature control depends on instance state, contradicting its overview

## Sources and further reading

**ABAP keyword documentation (SAP Help)**
- *RAP BDL, strict ( 2 )*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/rap-strict-2
- *Field characteristics*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/rap-fieldcharacteristics
- *Validations*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/rap-validation
- *Draft actions*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/rap-draft-action
- *Restrictions in RAP handler and saver methods*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/restrictions-in-rap-handler-and-saver-methods
- *COMMIT ENTITIES*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/commit-entities

**SAP Help, RAP development guide**
- *Business Object*: https://help.sap.com/docs/abap-cloud/abap-rap/business-object
- *Draft Business Object*: https://help.sap.com/docs/abap-cloud/abap-rap/draft-business-object
- *Developing Unit Tests for Behavior Implementation*: https://help.sap.com/docs/abap-cloud/abap-rap/developing-unit-tests-for-behavior-implementation
- *Naming Conventions for Development Objects*: https://help.sap.com/docs/abap-cloud/abap-rap/naming-conventions-for-development-objects

**SAP Learning and GitHub**
- *Building Transactional Apps with the ABAP RESTful Application Programming Model*: https://learning.sap.com/courses/building-transactional-apps-with-the-abap-restful-application-programming-model
- ABAP cheat sheet, EML: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/08_EML_ABAP_for_RAP.md

Previous: [CDS views](cds-views.md) · Next: [OData V4 services and Fiori elements from RAP](odata-v4-fiori-elements-rap.md)
