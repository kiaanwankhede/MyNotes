# Modern ABAP syntax and object-oriented ABAP

*From ECC habits to the ABAP that S/4HANA, ABAP Cloud and the rest of this book use: expressions, internal tables with the right keys, classes and interfaces, class-based exceptions and ABAP Unit. One worked example, a purchase order checker, runs through the chapter. Its ABAP is syntax-checked, and its unit tests actually ran.*

## 17.1 Modern ABAP in five bullets

- **Expressions instead of statements.** `VALUE`, `REDUCE`, `FILTER`, `COND`, `CORRESPONDING`, table expressions and string templates replace helper variables and chains of `READ`, `MOVE` and `CONCATENATE`.
- **The right table and key.** Sorted and hashed tables and secondary keys replace `SORT` plus `BINARY SEARCH`.
- **Classes, not subroutines.** Logic lives in methods behind interfaces, so it can be replaced and tested.
- **Exceptions, not return codes.** A failure is an exception object with a text, caught where someone can act on it.
- **Tested code.** ABAP Unit tests with test doubles run in seconds and need no data in the system.

```mermaid
flowchart LR
    T["ltc_po_checker<br/>(ABAP Unit)"] -->|"create( source = double )"| C["zcl_po_checker"]
    C -->|"items_of( )<br/>agreed_price( )"| I(["zif_po_source"])
    I -.-> D["ltd_po_source<br/>test double"]
    I -.-> P["production source<br/>(ABAP SQL, chapter 18)"]
    C -->|"RAISE EXCEPTION"| X["zcx_po_check"]
```

## 17.2 Classic to modern, side by side

| ECC habit | Modern ABAP | Since | Note |
|---|---|---|---|
| `DATA` declarations at the top | `DATA(x) = ...`, `FINAL(x) = ...` | 7.40 SP02; `FINAL` 7.57 | Declared at compile time, no block scope |
| `MOVE a TO b.` | `b = a.` | | `MOVE` is obsolete |
| `ADD 1 TO n.` | `n += 1.` | 7.54 | `ADD`, `SUBTRACT`, `MULTIPLY`, `DIVIDE` are obsolete |
| `CONCATENATE` | `&&`, string templates `\|...\|` | Before 7.40 | `CONCATENATE` isn't obsolete |
| `READ TABLE ... INTO` | `itab[ ... ]`, `VALUE #( itab[ ... ] OPTIONAL )` | 7.40 SP02; `OPTIONAL` SP08 | `READ TABLE` isn't obsolete either |
| `READ TABLE ... TRANSPORTING NO FIELDS` | `line_exists( )`, `line_index( )` | 7.40 SP02 | |
| `SORT` + `READ ... BINARY SEARCH` | Sorted or hashed table, or a secondary key | | A table expression can't force a binary search |
| `MOVE-CORRESPONDING` | `CORRESPONDING #( BASE ( t ) s )` | 7.40 SP05 | Without `BASE` it clears unmatched fields |
| Loop filling a helper table | `VALUE #( FOR ... )`, `FILTER` | SP05, SP08 | |
| Loop adding up values | `REDUCE` | SP08 | |
| `AT NEW` group levels | `LOOP AT ... GROUP BY` | | |
| `IF`/`ELSE` to set one value | `COND`, `SWITCH` | 7.40 SP02 | |
| `CREATE OBJECT` | `NEW` | 7.40 SP02 | `CREATE OBJECT` only for dynamic types |
| `CALL METHOD obj->m` | `obj->m( )` | | Static `CALL METHOD` is obsolete |
| `FORM` / `PERFORM` | Methods | | Subroutines are obsolete |
| `sy-subrc`, classic `EXCEPTIONS` | `RAISE EXCEPTION NEW zcx_...( )` | `NEW` here 7.52 | Classic exceptions not allowed in ABAP Cloud |
| `'X'` and `space` as flags | `abap_true`, `abap_false`, `xsdbool( )` | `xsdbool` SP08 | |
| Header lines, `OCCURS`, `RANGES`, `REFRESH` | Explicit work areas and table types, `CLEAR` | | All obsolete |

- **Which release you have matters.** The table shows when each form came. Obsolete statements are mostly forbidden in classes, and in ABAP Cloud most are not allowed at all.
- **Fallback:** where your release lacks a form, the classic statement still works.

**Where the meaning changes.** These tests run each classic statement and its replacement on the same data, and all five pass:

```abap
CLASS ltc_classic_vs_modern DEFINITION FINAL FOR TESTING RISK LEVEL HARMLESS DURATION SHORT.
  PRIVATE SECTION.
    TYPES: BEGIN OF item,
             ebelp TYPE n LENGTH 5,
             matnr TYPE c LENGTH 18,
             menge TYPE i,
           END OF item,
           BEGIN OF out,
             ebelp TYPE n LENGTH 5,
             menge TYPE i,
             note  TYPE string,
           END OF out.
    TYPES strings TYPE STANDARD TABLE OF string WITH EMPTY KEY.     " like SAP's STRING_TABLE
    DATA items TYPE STANDARD TABLE OF item WITH EMPTY KEY.
    METHODS setup.
    METHODS read_table_vs_optional FOR TESTING.
    METHODS read_table_vs_expression FOR TESTING.
    METHODS move_corr_vs_corresponding FOR TESTING.
    METHODS concatenate_vs_operator FOR TESTING.
    METHODS separator_literals FOR TESTING.
ENDCLASS.

CLASS ltc_classic_vs_modern IMPLEMENTATION.
  METHOD setup.
    items = VALUE #( ( ebelp = '00010' matnr = 'PAPER-A4' menge = 50 )
                     ( ebelp = '00020' matnr = 'TONER' menge = 4 ) ).
  ENDMETHOD.

  METHOD read_table_vs_optional.                    " line 99999 doesn't exist
    DATA(classic) = items[ 1 ].
    READ TABLE items INTO classic WITH KEY ebelp = '99999'.
    cl_abap_unit_assert=>assert_equals( act = sy-subrc exp = 4 ).
    cl_abap_unit_assert=>assert_equals( act = classic-matnr exp = 'PAPER-A4' ).     " unchanged

    DATA(modern) = items[ 1 ].
    modern = VALUE #( items[ ebelp = '99999' ] OPTIONAL ).
    cl_abap_unit_assert=>assert_equals( act = modern-matnr exp = '' ).              " cleared
  ENDMETHOD.

  METHOD read_table_vs_expression.                  " the same miss, without OPTIONAL
    DATA(raised) = abap_false.
    TRY.
        DATA(modern) = items[ ebelp = '99999' ].
      CATCH cx_sy_itab_line_not_found.
        raised = abap_true.
    ENDTRY.
    cl_abap_unit_assert=>assert_true( raised ).
  ENDMETHOD.

  METHOD move_corr_vs_corresponding.
    DATA(classic) = VALUE out( note = `keep me` ).
    MOVE-CORRESPONDING items[ 1 ] TO classic.
    cl_abap_unit_assert=>assert_equals( act = classic-note exp = `keep me` ).

    DATA(modern) = VALUE out( note = `keep me` ).
    modern = CORRESPONDING #( items[ 1 ] ).
    cl_abap_unit_assert=>assert_equals( act = modern-note exp = `` ).               " no BASE: cleared

    DATA(with_base) = VALUE out( note = `keep me` ).
    with_base = CORRESPONDING #( BASE ( with_base ) items[ 1 ] ).
    cl_abap_unit_assert=>assert_equals( act = with_base-note exp = `keep me` ).
    cl_abap_unit_assert=>assert_equals( act = with_base-menge exp = 50 ).
  ENDMETHOD.

  METHOD concatenate_vs_operator.                   " c fields: trailing blanks ignored by both
    DATA first TYPE c LENGTH 10 VALUE 'PAPER'.
    DATA classic TYPE string.
    CONCATENATE first '-' 'A4' INTO classic.
    cl_abap_unit_assert=>assert_equals( act = classic exp = `PAPER-A4` ).
    cl_abap_unit_assert=>assert_equals( act = first && '-' && 'A4' exp = `PAPER-A4` ).
    cl_abap_unit_assert=>assert_equals( act = |{ first }-A4| exp = `PAPER-A4` ).
  ENDMETHOD.

  METHOD separator_literals.                        " CONCATENATE keeps the blank of a ' ' separator
    DATA classic TYPE string.
    CONCATENATE 'Paper' 'A4' INTO classic SEPARATED BY ' '.
    cl_abap_unit_assert=>assert_equals( act = classic exp = `Paper A4` ).
    DATA(parts) = VALUE strings( ( `Paper` ) ( `A4` ) ).   " functions need ` `: sep = ' ' would lose its blank
    cl_abap_unit_assert=>assert_equals( act = concat_lines_of( table = parts sep = ` ` ) exp = `Paper A4` ).
    cl_abap_unit_assert=>assert_equals( act = |{ 'Paper' } { 'A4' }| exp = `Paper A4` ).
  ENDMETHOD.
ENDCLASS.
```

```output
ZCL_CLASSIC_VS_MODERN: ltc_classic_vs_modern->read_table_vs_optional
ZCL_CLASSIC_VS_MODERN: ltc_classic_vs_modern->read_table_vs_expression
ZCL_CLASSIC_VS_MODERN: ltc_classic_vs_modern->move_corr_vs_corresponding
ZCL_CLASSIC_VS_MODERN: ltc_classic_vs_modern->concatenate_vs_operator
ZCL_CLASSIC_VS_MODERN: ltc_classic_vs_modern->separator_literals
ABAP Unit (abaplint transpiler 2.15.6): 5 tests, 0 failed
```

✅ *Verified: ran as ABAP Unit with the abaplint transpiler; 5 of 5 passed (details at the end).*

- **A missing line, three outcomes:**
  - `READ TABLE ... INTO wa` sets `sy-subrc` to 4 and leaves `wa` unchanged
  - `VALUE #( itab[ ... ] OPTIONAL )` gives an initial value
  - a plain `itab[ ... ]` raises `CX_SY_ITAB_LINE_NOT_FOUND`
- **Table expressions don't set `sy-subrc` or `sy-tabix`.** The exception is `ASSIGN itab[ ... ]`, which sets `sy-subrc` to 0 or 4.
- **`CORRESPONDING` without `BASE` builds a new value,** so target fields without a partner become initial. `MOVE-CORRESPONDING` leaves them alone, and `CORRESPONDING #( BASE ( t ) s )` is SAP's stated equivalent.
- **Trailing blanks:**
  - `&&` and embedded `c` fields (`|{ c_field }|`) drop the trailing blanks of fixed-length fields
  - text string literals in backquotes keep all blanks
  - `CONCATENATE ... SEPARATED BY ' '` keeps the separator's blank, but `concat_lines_of( sep = ' ' )` loses it, so write `` sep = ` ` ``
  - SAP's guideline: no trailing blanks in `'...'` literals
- **Numbers in text:** `&&` and templates put the minus sign in front (`-1`), while `CONV string( -1 )` gives `1-`.

## 17.3 Expressions on real data

The purchase order items as a class, one method per expression:

```abap
CLASS zcl_po_expressions DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    TYPES: BEGIN OF item,
             po_item       TYPE n LENGTH 5,
             material      TYPE c LENGTH 40,                 " 40: the extended material number (chapter 16)
             supplier      TYPE c LENGTH 10,
             net_price     TYPE p LENGTH 11 DECIMALS 2,
             quantity      TYPE p LENGTH 13 DECIMALS 3,
             delivery_date TYPE d,
           END OF item,
           items TYPE STANDARD TABLE OF item WITH EMPTY KEY
                 WITH NON-UNIQUE SORTED KEY by_supplier COMPONENTS supplier,
           materials TYPE STANDARD TABLE OF item-material WITH EMPTY KEY,
           amount TYPE p LENGTH 15 DECIMALS 2,
           BEGIN OF supplier_value,
             supplier TYPE c LENGTH 10,
             value    TYPE amount,
           END OF supplier_value,
           supplier_values TYPE STANDARD TABLE OF supplier_value WITH EMPTY KEY.
    CLASS-METHODS sample RETURNING VALUE(result) TYPE items.
    CLASS-METHODS order_value IMPORTING po_items TYPE items RETURNING VALUE(result) TYPE amount.
    CLASS-METHODS items_of IMPORTING po_items TYPE items for_supplier TYPE item-supplier RETURNING VALUE(result) TYPE items.
    CLASS-METHODS bulk_materials IMPORTING po_items TYPE items RETURNING VALUE(result) TYPE materials.
    CLASS-METHODS urgency IMPORTING order_value TYPE amount RETURNING VALUE(result) TYPE string.
    CLASS-METHODS headline IMPORTING po_item TYPE item RETURNING VALUE(result) TYPE string.
    CLASS-METHODS value_by_supplier IMPORTING po_items TYPE items RETURNING VALUE(result) TYPE supplier_values.
ENDCLASS.

CLASS zcl_po_expressions IMPLEMENTATION.
  METHOD sample.                                    " VALUE: a table in one statement
    result = VALUE #(
      ( po_item = '00010' material = 'PAPER-A4'     supplier = '0000100042' net_price = '4.40'  quantity = 50 delivery_date = '20261201' )
      ( po_item = '00020' material = 'TONER-TN2420' supplier = '0000100042' net_price = '38.00' quantity = 4  delivery_date = '20270110' )
      ( po_item = '00030' material = 'PALLET-WRAP'  supplier = '0000100077' net_price = '12.90' quantity = 40 delivery_date = '20270105' ) ).
  ENDMETHOD.

  METHOD order_value.                               " REDUCE: one value from a loop
    result = REDUCE #( INIT sum = CONV amount( 0 )
                       FOR line IN po_items
                       NEXT sum = sum + line-net_price * line-quantity ).
  ENDMETHOD.

  METHOD items_of.                                  " FILTER: needs a sorted or hashed key
    result = FILTER #( po_items USING KEY by_supplier WHERE supplier = for_supplier ).
  ENDMETHOD.

  METHOD bulk_materials.                            " FOR in VALUE: a new table from an old one
    result = VALUE #( FOR line IN po_items WHERE ( quantity > 10 ) ( line-material ) ).
  ENDMETHOD.

  METHOD urgency.                                   " COND: without ELSE the result would be initial
    result = COND #( WHEN order_value > 1000 THEN `needs approval`
                     WHEN order_value > 0    THEN `auto-release`
                     ELSE `empty order` ).
  ENDMETHOD.

  METHOD headline.                                  " string templates with formatting options
    " ALPHA = OUT keeps the field length (trailing blanks), so condense( ) removes the padding
    result = |Supplier { condense( |{ po_item-supplier ALPHA = OUT }| ) }, |
          && |item { condense( |{ po_item-po_item ALPHA = OUT }| ) }, due { po_item-delivery_date DATE = ISO }|.
  ENDMETHOD.

  METHOD value_by_supplier.                         " GROUP BY: one pass per supplier
    LOOP AT po_items INTO DATA(line) GROUP BY line-supplier INTO DATA(supplier).
      DATA(value) = CONV amount( 0 ).
      LOOP AT GROUP supplier INTO DATA(member).
        value += member-net_price * member-quantity.
      ENDLOOP.
      APPEND VALUE #( supplier = supplier value = value ) TO result.
    ENDLOOP.
  ENDMETHOD.
ENDCLASS.
```

A console class calls each method on the sample order. In ADT, F9 runs it:

```abap
CLASS zcl_po_expressions_demo DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    INTERFACES if_oo_adt_classrun.                  " its method main gets the console as out
ENDCLASS.

CLASS zcl_po_expressions_demo IMPLEMENTATION.
  METHOD if_oo_adt_classrun~main.
    DATA(po_items) = zcl_po_expressions=>sample( ).
    DATA(total) = zcl_po_expressions=>order_value( po_items ).
    DATA(of_supplier) = zcl_po_expressions=>items_of( po_items = po_items for_supplier = '0000100042' ).
    out->write( |order_value:       { total }| ).
    out->write( |items_of:          { lines( of_supplier ) } items| ).
    LOOP AT zcl_po_expressions=>bulk_materials( po_items ) INTO DATA(material).
      out->write( |bulk_materials:    { material }| ).
    ENDLOOP.
    out->write( |urgency:           { zcl_po_expressions=>urgency( total ) }| ).
    out->write( |headline:          { zcl_po_expressions=>headline( po_items[ 1 ] ) }| ).
    LOOP AT zcl_po_expressions=>value_by_supplier( po_items ) INTO DATA(supplier).
      out->write( |value_by_supplier: { supplier-supplier } { supplier-value }| ).
    ENDLOOP.
  ENDMETHOD.
ENDCLASS.
```

```output
order_value:       888.00
items_of:          2 items
bulk_materials:    PAPER-A4
bulk_materials:    PALLET-WRAP
urgency:           auto-release
headline:          Supplier 100042, item 10, due 2026-12-01
value_by_supplier: 0000100042 372.00
value_by_supplier: 0000100077 516.00
```

✅ *Verified: run in the abaplint transpiler 2.15.6, with a small stand-in for ADT's console (details at the end).*

- **`VALUE` overwrites its target first.** `itab = VALUE #( BASE itab ( ... ) )` appends instead. A duplicate on a unique key raises `CX_SY_ITAB_DUPLICATE_KEY`, where `INSERT` would only set `sy-subrc`.
- **`REDUCE`:**
  - the first `INIT` variable is the result
  - `NEXT` runs once per pass of the last `FOR`
  - `REDUCE` doesn't clear its target, unlike `VALUE`
  - `NEXT` accepts `+=` since 7.55
- **`FILTER` needs a sorted or hashed key**, which is why `items` declares the secondary key `by_supplier`. Conditions join with `AND` only, and a hash key allows only `=`.
- **A sorted key after `USING KEY` also sets the order of the result.** Sort the result if you need the table's own order.
- **`COND` without `ELSE`** returns an initial value. `COND` and `SWITCH` can also `THROW` an exception.
- **`FOR` iterations can't be debugged step by step** like a `LOOP`. Keep them short, and use a `LOOP` when the logic grows.
- **Inline declarations have no block scope.** `DATA(value)` inside the group loop is one variable for the whole method, declared at compile time. The `CONV amount( 0 )` resets it on every pass.
- **`GROUP BY` works in two phases:**
  - first every line gets its group key
  - then the loop runs once per group, in the order the keys first appeared (`ASCENDING` sorts them)
  - `WITHOUT MEMBERS` is faster when you don't need the lines
- **String templates format raw by default.** A date shows as `20261201` without `DATE = ISO` (or `USER`), and numbers use `.` with no thousands separator.
- **`ALPHA = OUT` keeps the field length.** `|{ supplier ALPHA = OUT }|` on a 10-character field gives `100042` plus four blanks. Hence the `condense( )` in `headline`.

## 17.4 Table expressions and keys

The same missing line, five ways (from the unit tests of `zcl_po_expressions`):

```abap
METHOD missing_line_forms.                        " the same missing line, five ways (17.4)
  DATA(raised) = abap_false.
  TRY.
      DATA(line) = po_items[ po_item = '99999' ].
    CATCH cx_sy_itab_line_not_found.
      raised = abap_true.
  ENDTRY.
  cl_abap_unit_assert=>assert_true( raised ).
  cl_abap_unit_assert=>assert_equals( act = VALUE #( po_items[ po_item = '99999' ] OPTIONAL ) exp = line ).
  cl_abap_unit_assert=>assert_equals( act = xsdbool( line_exists( po_items[ po_item = '99999' ] ) ) exp = abap_false ).
  cl_abap_unit_assert=>assert_equals( act = line_index( po_items[ po_item = '99999' ] ) exp = 0 ).
  ASSIGN po_items[ po_item = '99999' ] TO FIELD-SYMBOL(<line>).
  cl_abap_unit_assert=>assert_equals( act = sy-subrc exp = 4 ).
ENDMETHOD.
```

```output
ZCL_PO_EXPRESSIONS: ltc_expressions->missing_line_forms
ABAP Unit (abaplint transpiler 2.15.6): 1 test, 0 failed
```

✅ *Verified: ran as ABAP Unit with the abaplint transpiler; all five forms behave as asserted (details at the end).*

| Table kind | Key access | Use when |
|---|---|---|
| `STANDARD` | Linear search (index access is fast) | Small tables, index access, sequential processing |
| `SORTED` | Binary search, when the key is given from the left without gaps | Large tables that must stay sorted or are filled piece by piece |
| `HASHED` | Constant time, full key only | Large tables filled once and read by key |

- **Always state the key.**
  - The default key of a standard table is every character-like component, which surprises `SORT` and `DELETE ADJACENT DUPLICATES`.
  - With only numeric components the default key is empty, and `SORT` on an empty key does nothing.
  - Write `WITH EMPTY KEY` or a real key.
- **Secondary keys:**
  - up to 15 per table
  - never chosen automatically: name them with `USING KEY` or `KEY ... COMPONENTS`
  - best for large tables filled once and read often
  - a non-unique sorted key is the safe one to add to existing code; a unique one can break it
  - they replace `BINARY SEARCH`
- **Read once, then point.** Repeating `itab[ ... ]` searches again each time. Use `ASSIGN itab[ ... ] TO FIELD-SYMBOL(<line>)` (or a reference) once.
- **No whole-line writes through a table expression on sorted or hashed tables:** that raises an exception, because their key fields are read-only.
- **`READ TABLE ... ASSIGNING <fs>` keeps the old assignment when nothing is found.** Check `sy-subrc`, not `IS ASSIGNED`, or add `ELSE UNASSIGN`.

## 17.5 A class behind an interface

The checker never reads the database itself. It asks an interface, so a test can hand it a double and production code a real source:

```abap
INTERFACE zif_po_source PUBLIC.
  TYPES: BEGIN OF item,
           po_item   TYPE n LENGTH 5,
           material  TYPE c LENGTH 40,
           supplier  TYPE c LENGTH 10,
           net_price TYPE p LENGTH 11 DECIMALS 2,
           quantity  TYPE p LENGTH 13 DECIMALS 3,
           delivery  TYPE d,
         END OF item,
         items TYPE STANDARD TABLE OF item WITH EMPTY KEY.
  "! Items of one purchase order; empty if it doesn't exist
  METHODS items_of IMPORTING po_number TYPE csequence RETURNING VALUE(result) TYPE items.
  "! Agreed price from the contract or info record; raises if none exists
  METHODS agreed_price IMPORTING material TYPE item-material supplier TYPE item-supplier
                       RETURNING VALUE(result) TYPE item-net_price
                       RAISING   zcx_po_check.
ENDINTERFACE.
```

```abap
CLASS zcl_po_checker DEFINITION PUBLIC FINAL CREATE PRIVATE.
  PUBLIC SECTION.
    TYPES: BEGIN OF finding,
             po_item  TYPE zif_po_source=>item-po_item,
             severity TYPE c LENGTH 1,                  " E = error, W = warning
             text     TYPE string,
           END OF finding,
           findings TYPE STANDARD TABLE OF finding WITH EMPTY KEY.
    CONSTANTS tolerance_percent TYPE p LENGTH 5 DECIMALS 2 VALUE '5.00'.

    "! The only way to get a checker: the caller passes the data source (dependency injection)
    CLASS-METHODS create IMPORTING source        TYPE REF TO zif_po_source
                                   today         TYPE d DEFAULT sy-datum
                         RETURNING VALUE(result) TYPE REF TO zcl_po_checker.
    METHODS check IMPORTING po_number     TYPE csequence
                  RETURNING VALUE(result) TYPE findings
                  RAISING   zcx_po_check.
    CLASS-METHODS errors IMPORTING all_findings TYPE findings RETURNING VALUE(result) TYPE i.

  PRIVATE SECTION.
    DATA source TYPE REF TO zif_po_source.
    DATA today TYPE d.
    METHODS check_item IMPORTING item TYPE zif_po_source=>item RETURNING VALUE(result) TYPE findings.
ENDCLASS.

CLASS zcl_po_checker IMPLEMENTATION.
  METHOD create.
    result = NEW #( ).
    result->source = source.
    result->today = today.
  ENDMETHOD.

  METHOD check.
    DATA(items) = source->items_of( po_number ).
    IF items IS INITIAL.
      RAISE EXCEPTION NEW zcx_po_check( why = zcx_po_check=>reason-po_not_found object = po_number ).
    ENDIF.
    LOOP AT items INTO DATA(item).
      APPEND LINES OF check_item( item ) TO result.
    ENDLOOP.
  ENDMETHOD.

  METHOD check_item.
    IF item-quantity <= 0.
      APPEND VALUE #( po_item = item-po_item severity = 'E' text = `Quantity must be positive` ) TO result.
    ENDIF.
    IF item-delivery < today.
      APPEND VALUE #( po_item = item-po_item severity = 'E'
                      text = |Delivery date { item-delivery DATE = ISO } is in the past| ) TO result.
    ENDIF.
    TRY.
        DATA(agreed) = source->agreed_price( material = item-material supplier = item-supplier ).
        DATA(deviation) = CONV decfloat34( ( item-net_price - agreed ) * 100 / agreed ).
        IF abs( deviation ) > tolerance_percent.
          APPEND VALUE #( po_item = item-po_item
                          severity = COND #( WHEN abs( deviation ) > 4 * tolerance_percent THEN 'E' ELSE 'W' )
                          text = |Price { item-net_price } is { deviation DECIMALS = 1 }% off the agreed { agreed }| ) TO result.
        ENDIF.
      CATCH zcx_po_check INTO DATA(no_price).               " a missing price is a finding, not a failure
        APPEND VALUE #( po_item = item-po_item severity = 'W' text = no_price->get_text( ) ) TO result.
    ENDTRY.
  ENDMETHOD.

  METHOD errors.
    result = REDUCE #( INIT n = 0 FOR f IN all_findings WHERE ( severity = 'E' ) NEXT n = n + 1 ).
  ENDMETHOD.
ENDCLASS.
```

- **`CREATE PRIVATE` plus `FINAL`:**
  - `create( )` is the only way to get a checker
  - SAP recommends making `CREATE PRIVATE` classes `FINAL`, because their subclasses can't be instantiated anyway
  - in a global class an explicit `constructor` must be public
- **Dependency injection:**
  - the caller passes the source in
  - `today` defaults to `sy-datum`, so a test can fix the date
  - Clean ABAP allows only this kind (constructor injection); SAP's unit test cheat sheet also lists setter, parameter and friend injection
- **One `RETURNING` parameter, passed by value, called `result`:** SAP's style guide, and it allows calls inside expressions like `lines( cut->check( ... ) )`.
- **Interfaces:**
  - all components are public, and an interface has no constructor
  - `"!` lines are ABAP Doc comments, shown in ADT
  - Clean ABAP wants public instance methods in an interface: a `zif_po_checker` would let the checker's own callers swap it out in their tests
- **Inheritance is single.**
  - SAP's style guide prefers composition: the checker *has* a source rather than *being* one.
  - From release 8.16, the syntax check warns when a global class in an inheritance tree lacks `PROTECTED SECTION` and `PRIVATE SECTION`, even empty ones. That's why `zcx_po_check` below has them.
- **Downcasts:** use `CAST zcl_x( ref )` or `?=`, checked at runtime. Test first with `IS INSTANCE OF` or `CASE TYPE OF` (7.50).

## 17.6 Class-based exceptions

```abap
CLASS zcx_po_check DEFINITION PUBLIC FINAL INHERITING FROM cx_static_check CREATE PUBLIC.
  PUBLIC SECTION.
    CONSTANTS: BEGIN OF reason,
                 po_not_found    TYPE i VALUE 1,
                 no_agreed_price TYPE i VALUE 2,
               END OF reason.
    DATA why TYPE i READ-ONLY.
    DATA object TYPE string READ-ONLY.
    METHODS constructor IMPORTING why      TYPE i
                                  object   TYPE csequence
                                  previous LIKE previous OPTIONAL.
    METHODS get_text REDEFINITION.
  PROTECTED SECTION.                                  " empty, but required in inheritance trees from 8.16
  PRIVATE SECTION.
ENDCLASS.

CLASS zcx_po_check IMPLEMENTATION.
  METHOD constructor.
    super->constructor( previous = previous ).
    me->why = why.
    me->object = object.
  ENDMETHOD.

  METHOD get_text.
    result = SWITCH #( why
               WHEN reason-po_not_found    THEN |Purchase order { object } not found|
               WHEN reason-no_agreed_price THEN |No agreed price for { object }|
               ELSE |Purchase order check failed| ).
  ENDMETHOD.
ENDCLASS.
```

| Superclass | Must be declared in `RAISING` | Use for |
|---|---|---|
| `CX_STATIC_CHECK` | Yes, checked at compile time (a warning only) | Errors the direct caller should handle or pass on |
| `CX_DYNAMIC_CHECK` | Yes, checked only at runtime | Errors a caller can prevent by checking first |
| `CX_NO_CHECK` | No; may be declared since 7.55 | Errors that can happen anywhere or can't be handled |

- **What happens if no one catches it:**
  - an undeclared static or dynamic exception that leaves a method becomes `CX_SY_NO_HANDLER`, with the original in `previous`
  - an exception no one catches at all is a runtime error (short dump)
- **Raising:**
  - `RAISE EXCEPTION NEW zcx_...( )` works since 7.52
  - `RAISE EXCEPTION TYPE` creates the object only when it's needed (`CATCH ... INTO`, or a short dump)
  - `COND`/`SWITCH` can `THROW`
- **Wrap, don't leak.** The test double catches `CX_SY_ITAB_LINE_NOT_FOUND` and raises its own exception with `previous = not_found`, so callers see one exception type and nothing is lost.
- **When a method ends with an exception,** pass-by-value parameters are not copied back to the caller.
- **`CLEANUP`, `RETRY`, `RESUME`:**
  - `CLEANUP` runs when the exception is handled further up
  - `RETRY` reruns the `TRY` block, so remove the cause first
  - `RESUME` needs an exception raised with `RESUMABLE`
- **One class or several?** `zcx_po_check` carries a `why` attribute. Clean ABAP prefers subclasses of one abstract exception, so callers can catch just `zcx_po_not_found`.

**In production, exception texts come from message classes**, so they are translatable. With `IF_T100_DYN_MSG` (7.50), a message is attached when raising:

```abap
CLASS zcx_po_message DEFINITION PUBLIC FINAL INHERITING FROM cx_static_check CREATE PUBLIC.
  PUBLIC SECTION.
    INTERFACES if_t100_dyn_msg.                     " texts come from a message class: translatable
    CLASS-METHODS check_po IMPORTING po_number TYPE csequence RAISING zcx_po_message.
  PROTECTED SECTION.
  PRIVATE SECTION.
ENDCLASS.

CLASS zcx_po_message IMPLEMENTATION.
  METHOD check_po.                                  " message 001 of class ZPO: "Purchase order &1 not found"
    IF po_number IS INITIAL.
      RAISE EXCEPTION TYPE zcx_po_message MESSAGE e001(zpo) WITH po_number.
    ENDIF.
  ENDMETHOD.
ENDCLASS.
```

- **This one is syntax-checked only,** because it needs the message class `ZPO` in a real system.
- **In ABAP Cloud** the `MESSAGE` statement is only allowed as `MESSAGE ... INTO`.

## 17.7 ABAP Unit with a test double

```abap
"! Test double: answers from tables filled by each test, no database
CLASS ltd_po_source DEFINITION FINAL FOR TESTING.
  PUBLIC SECTION.
    INTERFACES zif_po_source.
    TYPES: BEGIN OF price,
             material TYPE zif_po_source=>item-material,
             supplier TYPE zif_po_source=>item-supplier,
             price    TYPE zif_po_source=>item-net_price,
           END OF price.
    DATA items TYPE zif_po_source=>items.
    DATA prices TYPE SORTED TABLE OF price WITH UNIQUE KEY material supplier.
ENDCLASS.

CLASS ltd_po_source IMPLEMENTATION.
  METHOD zif_po_source~items_of.
    result = items.
  ENDMETHOD.

  METHOD zif_po_source~agreed_price.
    TRY.
        result = prices[ material = material supplier = supplier ]-price.
      CATCH cx_sy_itab_line_not_found INTO DATA(not_found).
        RAISE EXCEPTION NEW zcx_po_check( why      = zcx_po_check=>reason-no_agreed_price
                                          object   = |{ material } from { condense( |{ supplier ALPHA = OUT }| ) }|
                                          previous = not_found ).
    ENDTRY.
  ENDMETHOD.
ENDCLASS.

CLASS ltc_po_checker DEFINITION FINAL FOR TESTING RISK LEVEL HARMLESS DURATION SHORT.
  PRIVATE SECTION.
    DATA source TYPE REF TO ltd_po_source.
    DATA cut TYPE REF TO zcl_po_checker.                   " cut = class under test
    METHODS setup.
    METHODS clean_order_has_no_findings FOR TESTING RAISING cx_static_check.
    METHODS small_deviation_is_warning FOR TESTING RAISING cx_static_check.
    METHODS large_deviation_is_error FOR TESTING RAISING cx_static_check.
    METHODS missing_price_is_warning FOR TESTING RAISING cx_static_check.
    METHODS past_date_and_zero_quantity FOR TESTING RAISING cx_static_check.
    METHODS unknown_order_raises FOR TESTING.
ENDCLASS.

CLASS ltc_po_checker IMPLEMENTATION.
  METHOD setup.                                            " runs before every test method
    source = NEW #( ).
    source->prices = VALUE #( ( material = 'PAPER-A4' supplier = '0000100042' price = '4.40' ) ).
    source->items = VALUE #( ( po_item = '00010' material = 'PAPER-A4' supplier = '0000100042'
                               net_price = '4.40' quantity = 50 delivery = '20270115' ) ).
    cut = zcl_po_checker=>create( source = source today = '20261220' ).
  ENDMETHOD.

  METHOD clean_order_has_no_findings.
    cl_abap_unit_assert=>assert_equals( act = lines( cut->check( '4500000001' ) ) exp = 0 ).
  ENDMETHOD.

  METHOD small_deviation_is_warning.                       " 4.70 is 6.8% above 4.40
    source->items[ 1 ]-net_price = '4.70'.
    DATA(findings) = cut->check( '4500000001' ).
    cl_abap_unit_assert=>assert_equals( act = findings[ 1 ]-severity exp = 'W' ).
    cl_abap_unit_assert=>assert_equals( act = findings[ 1 ]-text exp = `Price 4.70 is 6.8% off the agreed 4.40` ).
  ENDMETHOD.

  METHOD large_deviation_is_error.                         " 5.50 is 25% above 4.40
    source->items[ 1 ]-net_price = '5.50'.
    cl_abap_unit_assert=>assert_equals( act = zcl_po_checker=>errors( cut->check( '4500000001' ) ) exp = 1 ).
  ENDMETHOD.

  METHOD missing_price_is_warning.
    source->items[ 1 ]-supplier = '0000100077'.
    DATA(findings) = cut->check( '4500000001' ).
    cl_abap_unit_assert=>assert_equals( act = findings[ 1 ]-text exp = `No agreed price for PAPER-A4 from 100077` ).
  ENDMETHOD.

  METHOD past_date_and_zero_quantity.
    source->items[ 1 ]-delivery = '20261201'.
    source->items[ 1 ]-quantity = 0.
    DATA(findings) = cut->check( '4500000001' ).
    cl_abap_unit_assert=>assert_equals( act = zcl_po_checker=>errors( findings ) exp = 2 ).
    cl_abap_unit_assert=>assert_equals( act = findings[ 2 ]-text exp = `Delivery date 2026-12-01 is in the past` ).
  ENDMETHOD.

  METHOD unknown_order_raises.
    CLEAR source->items.
    TRY.
        cut->check( '4599999999' ).
        cl_abap_unit_assert=>fail( `exception expected` ).
      CATCH zcx_po_check INTO DATA(error).
        cl_abap_unit_assert=>assert_equals( act = error->get_text( ) exp = `Purchase order 4599999999 not found` ).
    ENDTRY.
  ENDMETHOD.
ENDCLASS.
```

Result of the full run (all test classes of this chapter):

```output
abaplint (ABAP 7.57): abaplint: 0 issue(s) found, 19 file(s) analyzed
ZCL_CHEAT_SHEET: ltc_cheat_sheet->runs
ZCL_CLASSIC_VS_MODERN: ltc_classic_vs_modern->read_table_vs_optional
ZCL_CLASSIC_VS_MODERN: ltc_classic_vs_modern->read_table_vs_expression
ZCL_CLASSIC_VS_MODERN: ltc_classic_vs_modern->move_corr_vs_corresponding
ZCL_CLASSIC_VS_MODERN: ltc_classic_vs_modern->concatenate_vs_operator
ZCL_CLASSIC_VS_MODERN: ltc_classic_vs_modern->separator_literals
ZCL_MODERNIZE_CHECK: ltc_equivalence->all_lines_found
ZCL_MODERNIZE_CHECK: ltc_equivalence->nothing_found
ZCL_PO_CHECKER: ltc_po_checker->clean_order_has_no_findings
ZCL_PO_CHECKER: ltc_po_checker->small_deviation_is_warning
ZCL_PO_CHECKER: ltc_po_checker->large_deviation_is_error
ZCL_PO_CHECKER: ltc_po_checker->missing_price_is_warning
ZCL_PO_CHECKER: ltc_po_checker->past_date_and_zero_quantity
ZCL_PO_CHECKER: ltc_po_checker->unknown_order_raises
ZCL_PO_EXPRESSIONS: ltc_expressions->reduce_sums_the_order
ZCL_PO_EXPRESSIONS: ltc_expressions->filter_uses_the_key
ZCL_PO_EXPRESSIONS: ltc_expressions->for_builds_a_table
ZCL_PO_EXPRESSIONS: ltc_expressions->cond_picks_a_branch
ZCL_PO_EXPRESSIONS: ltc_expressions->template_formats
ZCL_PO_EXPRESSIONS: ltc_expressions->group_by_supplier
ZCL_PO_EXPRESSIONS: ltc_expressions->missing_line_forms
ABAP Unit (abaplint transpiler 2.15.6): 21 tests, 0 failed
abaplint (ABAP Cloud, main objects): abaplint: 0 issue(s) found, 7 file(s) analyzed
```

✅ *Verified: syntax-checked with abaplint (ABAP 7.57, and ABAP Cloud for the main objects); unit tests run with the abaplint transpiler (details at the end).*

- **Test classes:**
  - `FOR TESTING` classes live in the class's test include and aren't generated in production systems
  - `RISK LEVEL` defaults to `CRITICAL`, which system settings may refuse to run, so state `HARMLESS` when true
  - `DURATION SHORT` means a few seconds
- **Fixtures and test methods:**
  - `setup` runs before every test method, and `class_setup` once per class
  - test methods have no parameters and run in no fixed order, so each builds its own data
- **Expected and unexpected exceptions:**
  - `unknown_order_raises` calls `fail( )` if the exception doesn't come
  - the other tests declare `RAISING cx_static_check`, so an unexpected exception fails the test instead of being caught and hidden
- **`ltd_po_source` is a hand-written double.** `INTERFACES ... PARTIALLY IMPLEMENTED` (test classes only) saves stubbing methods a test doesn't need.
- **SAP's double frameworks:**
  - `CL_ABAP_TESTDOUBLE` configures doubles instead of writing them: global interfaces since 7.40 SP09, global classes since 7.53. It can't double `FINAL`, `CREATE PRIVATE` or local classes, another reason to depend on interfaces.
  - For the database, `CL_OSQL_TEST_ENVIRONMENT` redirects ABAP SQL and `CL_CDS_TEST_ENVIRONMENT` doubles CDS views (chapters 18 and 19).
- **Asserts:**
  - `CL_ABAP_UNIT_ASSERT` has `assert_equals` (deep comparison of tables and structures), `assert_differs`, `assert_bound`, `assert_initial`, `assert_char_cp`, `assert_text_matches`, `assert_table_contains`, `assert_number_between`, `assert_subrc` and `fail`
  - each takes an optional `msg`
- **In ADT:** Ctrl+Shift+F10 runs the tests, and Ctrl+Shift+F11 runs them with coverage.

## 17.8 Modernizing classic code, with Python

A rewriter for the statements ECC code is full of. Each suggestion says whether the behaviour stays the same:

```python
# modernize.py: suggest modern ABAP for classic ECC statements, and say where the meaning changes
import re
from dataclasses import dataclass

@dataclass
class Suggestion:
    line_no: int
    old: str
    new: str
    note: str        # what changes in behaviour - the part a blind rewrite gets wrong
    same: bool       # True: same behaviour, safe to apply as it is

ID = r"[\w~\-]+"     # ABAP names, incl. structure components (ls_x-field) and interface names (zif~m)

def _if_block(lines, start):
    """Lines of the IF sy-subrc = 0 block that follows a statement, or None if there is none."""
    if start >= len(lines) or not re.match(r"IF\s+sy-subrc\s*(=|EQ)\s*0\s*\.", lines[start].strip(), re.I):
        return None
    depth, body = 1, []
    for line in lines[start + 1:]:
        word = line.strip().split(" ")[0].upper().rstrip(".")
        depth += word == "IF"
        depth -= word == "ENDIF"
        if depth == 0:
            return body
        body.append(line)
    return body

def _read_table(m, lines, i):
    itab, keys, target = m["itab"], m["keys"], m["target"]
    if re.search(r"\bBINARY\s+SEARCH\b", keys, re.I):
        return ("(no one-line replacement)",
                f"a table expression on a standard table searches linearly: give {itab} a sorted key "
                f"(primary or secondary) and read with KEY ... COMPONENTS", False)
    pairs = re.findall(rf"({ID})\s*=\s*({ID}|'[^']*')", keys)
    comps = " ".join(f"{k} = {v}" for k, v in pairs)
    expr = (f"{itab}[ KEY primary_key COMPONENTS {comps} ]" if m["tablekey"] else f"{itab}[ {comps} ]")
    block = _if_block(lines, i + 1)
    end = i + 1 + (len(block) + 2 if block is not None else 0)          # first line after the IF block
    used = lambda part: any(re.search(rf"(?<![\w<-]){re.escape(target)}\b", l, re.I) for l in part)
    if used(lines[end:]):
        return ("(keep READ TABLE)", f"{target} is used after this point: READ TABLE is not obsolete, and a table "
                "expression would change what happens when no line is found", True)
    if block is not None and not used(block):
        return (f"IF line_exists( {expr} ).", f"{target} is never used: only the check is needed", False)
    if block is not None:
        return (f"ASSIGN {expr} TO FIELD-SYMBOL(<{target}>).",
                f"ASSIGN sets sy-subrc (0 or 4), so IF sy-subrc = 0 stays; use <{target}> in the block - it points "
                "into the table, so writing to it changes the table", False)
    return ("(delete the statement)", f"{target} is never used", False)

def _call_method(m, lines, i):
    args = m["args"]
    keep = re.search(r"\b(IMPORTING|CHANGING|RECEIVING|EXCEPTIONS)\b", args, re.I)
    inner = f"EXPORTING {args}" if keep else args
    return (f"{m['obj']}{m['arrow']}{m['meth']}( {inner} ).",
            "same call; CALL METHOD is only needed for dynamic calls" +
            ("; EXPORTING stays because other parameter kinds follow" if keep else ""), True)

def _concatenate(m, lines, i):
    parts = m["parts"].split()
    if not m["sep"]:
        return (f"{m['dst']} = {' && '.join(parts)}.",
                "same result: && also ignores trailing blanks of c fields (17.2)", True)
    # a literal separator becomes template text: escape the characters templates treat specially
    sep = re.sub(r"([|{}\\])", r"\\\1", m["s"][1:-1]) if m["s"].startswith("'") else "{ " + m["s"] + " }"
    new = f"{m['dst']} = |" + sep.join("{ " + p + " }" for p in parts) + "|."
    if not m["s"].startswith("'"):
        return (new, f"check {m['s']}: CONCATENATE keeps the trailing blanks of a separator, an embedded "
                     "c field loses them (a separator of one blank would vanish)", False)
    return (new, "same result: the parts lose trailing blanks as in CONCATENATE, the separator is literal text", True)

RULES = [
    # (pattern, builder) - each builder returns (new statement, behaviour note)
    (rf"MOVE\s+(?P<src>{ID})\s+TO\s+(?P<dst>{ID})\s*\.",
     lambda m, l, i: (f"{m['dst']} = {m['src']}.", "same result; MOVE is obsolete and not allowed in ABAP Cloud", True)),
    (rf"MOVE-CORRESPONDING\s+(?P<src>{ID})\s+TO\s+(?P<dst>{ID})\s*\.",
     lambda m, l, i: (f"{m['dst']} = CORRESPONDING #( BASE ( {m['dst']} ) {m['src']} ).",
                      "BASE keeps the components that have no partner, as MOVE-CORRESPONDING did; "
                      "without BASE they are cleared", True)),
    (rf"ADD\s+(?P<val>{ID})\s+TO\s+(?P<dst>{ID})\s*\.",
     lambda m, l, i: (f"{m['dst']} += {m['val']}.", "same result; += needs ABAP 7.54 or later", True)),
    (rf"CONCATENATE\s+(?P<parts>.+?)\s+INTO\s+(?P<dst>{ID})(?P<sep>\s+SEPARATED\s+BY\s+(?P<s>'[^']*'|{ID}))?\s*\.",
     _concatenate),
    (rf"READ\s+TABLE\s+(?P<itab>{ID})\s+INTO\s+(?P<target>{ID})\s+WITH\s+(?P<tablekey>TABLE\s+)?KEY\s+(?P<keys>.+?)\s*\.",
     _read_table),
    (rf"DESCRIBE\s+TABLE\s+(?P<itab>{ID})\s+LINES\s+(?P<dst>{ID})\s*\.",
     lambda m, l, i: (f"{m['dst']} = lines( {m['itab']} ).", "same result", True)),
    (rf"CALL\s+METHOD\s+(?P<obj>{ID})(?P<arrow>->|=>)(?P<meth>{ID})\s+EXPORTING\s+(?P<args>.+?)\s*\.", _call_method),
    (rf"CREATE\s+OBJECT\s+(?P<ref>{ID})\s*\.",
     lambda m, l, i: (f"{m['ref']} = NEW #( ).", "same result when the reference is typed with the class itself", True)),
    (rf"PERFORM\s+(?P<form>{ID})",
     lambda m, l, i: ("(no one-line replacement)", f"subroutine {m['form']}: obsolete; move the logic into a method", False)),
]

def modernize(source: str) -> list[Suggestion]:
    lines = source.splitlines(); found = []
    for i, line in enumerate(lines):
        code = line.strip()
        if not code or code.startswith(("*", '"')):
            continue
        for pattern, build in RULES:
            m = re.match(pattern, code, re.I)
            if m:
                new, note, same = build(m, lines, i)
                found.append(Suggestion(i + 1, code, new, note, same))
                break
    return found

CLASSIC = """\
* ECC report fragment
READ TABLE lt_items INTO ls_line WITH KEY ebelp = lv_item.
IF sy-subrc = 0.
  ADD ls_line-menge TO lv_total.
ENDIF.
READ TABLE lt_items INTO ls_hit WITH KEY ebelp = '00020'.
IF sy-subrc = 0.
  lv_found = abap_true.
ENDIF.
READ TABLE lt_items INTO ls_item WITH KEY ebelp = '00010'.
READ TABLE lt_prices INTO ls_price WITH TABLE KEY matnr = ls_item-matnr lifnr = ls_item-lifnr.
READ TABLE lt_log INTO ls_log WITH KEY ebeln = ls_item-ebeln BINARY SEARCH.
MOVE ls_price-netpr TO lv_price.
MOVE-CORRESPONDING ls_item TO ls_out.
CONCATENATE ls_item-ebeln ls_item-ebelp INTO lv_key.
CONCATENATE lv_first lv_last INTO lv_name SEPARATED BY ' '.
DESCRIBE TABLE lt_items LINES lv_count.
CREATE OBJECT lo_helper.
CALL METHOD lo_helper->check EXPORTING po_number = ls_item-ebeln RECEIVING result = lv_checked.
PERFORM send_mail USING ls_item-ebeln.
"""

if __name__ == "__main__":
    found = modernize(CLASSIC)
    for s in found:
        print(f"line {s.line_no:>2}: {s.old}\n     -> {s.new}\n        {s.note}")
    print(f"{len(found)} statements: {sum(s.same for s in found)} same behaviour, {sum(not s.same for s in found)} to check")
```

```output
line  2: READ TABLE lt_items INTO ls_line WITH KEY ebelp = lv_item.
     -> ASSIGN lt_items[ ebelp = lv_item ] TO FIELD-SYMBOL(<ls_line>).
        ASSIGN sets sy-subrc (0 or 4), so IF sy-subrc = 0 stays; use <ls_line> in the block - it points into the table, so writing to it changes the table
line  4: ADD ls_line-menge TO lv_total.
     -> lv_total += ls_line-menge.
        same result; += needs ABAP 7.54 or later
line  6: READ TABLE lt_items INTO ls_hit WITH KEY ebelp = '00020'.
     -> IF line_exists( lt_items[ ebelp = '00020' ] ).
        ls_hit is never used: only the check is needed
line 10: READ TABLE lt_items INTO ls_item WITH KEY ebelp = '00010'.
     -> (keep READ TABLE)
        ls_item is used after this point: READ TABLE is not obsolete, and a table expression would change what happens when no line is found
line 11: READ TABLE lt_prices INTO ls_price WITH TABLE KEY matnr = ls_item-matnr lifnr = ls_item-lifnr.
     -> (keep READ TABLE)
        ls_price is used after this point: READ TABLE is not obsolete, and a table expression would change what happens when no line is found
line 12: READ TABLE lt_log INTO ls_log WITH KEY ebeln = ls_item-ebeln BINARY SEARCH.
     -> (no one-line replacement)
        a table expression on a standard table searches linearly: give lt_log a sorted key (primary or secondary) and read with KEY ... COMPONENTS
line 13: MOVE ls_price-netpr TO lv_price.
     -> lv_price = ls_price-netpr.
        same result; MOVE is obsolete and not allowed in ABAP Cloud
line 14: MOVE-CORRESPONDING ls_item TO ls_out.
     -> ls_out = CORRESPONDING #( BASE ( ls_out ) ls_item ).
        BASE keeps the components that have no partner, as MOVE-CORRESPONDING did; without BASE they are cleared
line 15: CONCATENATE ls_item-ebeln ls_item-ebelp INTO lv_key.
     -> lv_key = ls_item-ebeln && ls_item-ebelp.
        same result: && also ignores trailing blanks of c fields (17.2)
line 16: CONCATENATE lv_first lv_last INTO lv_name SEPARATED BY ' '.
     -> lv_name = |{ lv_first } { lv_last }|.
        same result: the parts lose trailing blanks as in CONCATENATE, the separator is literal text
line 17: DESCRIBE TABLE lt_items LINES lv_count.
     -> lv_count = lines( lt_items ).
        same result
line 18: CREATE OBJECT lo_helper.
     -> lo_helper = NEW #( ).
        same result when the reference is typed with the class itself
line 19: CALL METHOD lo_helper->check EXPORTING po_number = ls_item-ebeln RECEIVING result = lv_checked.
     -> lo_helper->check( EXPORTING po_number = ls_item-ebeln RECEIVING result = lv_checked ).
        same call; CALL METHOD is only needed for dynamic calls; EXPORTING stays because other parameter kinds follow
line 20: PERFORM send_mail USING ls_item-ebeln.
     -> (no one-line replacement)
        subroutine send_mail: obsolete; move the logic into a method
14 statements: 10 same behaviour, 4 to check
```

✅ *Verified: run with Python 3.12; the rewritten fragment was also compiled and run against the original in ABAP on the same data, with identical results (details at the end).*

- **Four suggestions need a look:**
  - `ASSIGN` changes how the block reads the line
  - `line_exists( )` drops the copy
  - `BINARY SEARCH` needs a new key
  - `PERFORM` needs a redesign
- **Where the target is used decides the rewrite of `READ TABLE`:**
  - only inside the `IF sy-subrc = 0` block: a field symbol
  - never: `line_exists( )`
  - after the block too: keep `READ TABLE`, because a table expression would change what happens when no line is found
- **The proof:** a generated ABAP class runs the classic fragment and the rewrite as two methods. With every line found and with nothing found, both return the same values.
- **Limits:**
  - one statement per line; chained statements (`:`), multi-line statements and dynamic code are skipped
  - ADT quick fixes and ATC remain the tools for real migrations (chapter 16)
  - the "to check" list is what a reviewer, or an AI agent (chapter 3), should look at

> [!WARNING]
> **⚠️ Pitfalls when switching to modern ABAP**
> - **`itab[ ... ]` raises where `READ TABLE` set `sy-subrc`.** An uncaught `CX_SY_ITAB_LINE_NOT_FOUND` is a short dump in production.
> - **`CORRESPONDING` without `BASE` wipes fields** that `MOVE-CORRESPONDING` kept.
> - **`VALUE` clears the target before it reads the old content.** `itab = VALUE #( ( ... ) )` loses the existing lines; use `BASE`.
> - **`' '` is not a blank in functions.** `concat_lines_of( sep = ' ' )` has no separator; use `` ` ` ``.
> - **`ALPHA = OUT` pads to the field length**, so wrap it in `condense( )` inside longer texts.
> - **A `CX_STATIC_CHECK` that isn't declared** is only a warning when you compile, and `CX_SY_NO_HANDLER` at runtime.

## 17.9 In production

| Concern | Practice |
|---|---|
| New code | Classes behind interfaces, class-based exceptions, a unit test class from the start |
| Old code | Change it when you touch it: whole procedures, with unit tests first, not mixed styles in one method |
| Performance | Choose the table kind and key; read a line once and point at it; secondary keys for large read-mostly tables |
| Exceptions | One exception class family per component, texts from message classes, `previous` when wrapping |
| Tests | Interfaces at every outside dependency; SQL and CDS test doubles for database code; ATC runs tests in bulk |
| Style | SAP's Clean ABAP guide as the team standard, checked in code review |

## 17.10 Added by Claude, not from the sources

- **Your ECC system may already have most of this.** ECC 6.0 EhP7 runs on ABAP 7.40 and EhP8 on 7.50, so expressions, table expressions and `REDUCE` are available there. You can modernize before moving to S/4HANA.
- **Pin old behaviour before refactoring.** Write a test that records what a legacy method returns today (a characterization test), then modernize until it passes again, as 17.8 does with the classic fragment.
- **Make `FINAL( )` the default** on 7.57 and later, and use `DATA( )` only for variables that change. Readers then know which values stay fixed.
- **SAP's ABAP Cleaner** (an open-source ADT plug-in on GitHub) applies many of 17.2's rewrites automatically and in bulk. Review its diff like any other change.

## 17.11 Interview corner

**What interviewers listen for:** behaviour differences rather than syntax lists, the right table kind and key, designing for testability with interfaces, and the exception categories.

### 🟢 Basic

<details class="qa"><summary>What's the difference between READ TABLE and a table expression?</summary>

- `READ TABLE` sets `sy-subrc` and leaves the work area unchanged on a miss; `itab[ ... ]` raises `CX_SY_ITAB_LINE_NOT_FOUND`.
- `VALUE #( itab[ ... ] OPTIONAL )` or `DEFAULT` returns a fallback; `line_exists( )` only checks.
- Table expressions set neither `sy-subrc` nor `sy-tabix`, except with `ASSIGN`.
- *Stronger answer:* `READ TABLE` isn't obsolete; keep it where the code relies on `sy-subrc` or an unchanged work area.

</details>

<details class="qa"><summary>When do you use a sorted, hashed or standard table?</summary>

- Standard for small tables and index access; sorted when the content must stay sorted or the key is given from the left; hashed for large tables read by the full key.
- Always state the key; the default key of a standard table rarely means what you want.
- *Stronger answer:* add a non-unique sorted secondary key to a large standard table instead of `SORT` plus `BINARY SEARCH`.

</details>

### 🟡 Intermediate

<details class="qa"><summary>How do you make a class testable?</summary>

- Put outside dependencies (database, other components, the date) behind interfaces and inject them through a factory or constructor.
- In tests, pass a double: hand-written, or `CL_ABAP_TESTDOUBLE` for global interfaces.
- For SQL and CDS code, use `CL_OSQL_TEST_ENVIRONMENT` and `CL_CDS_TEST_ENVIRONMENT`.
- *Stronger answer:* test seams only as a temporary workaround in legacy code; `FINAL` and `CREATE PRIVATE` classes can't be doubled, so depend on interfaces.

</details>

<details class="qa"><summary>Which exception category do you choose?</summary>

- `CX_STATIC_CHECK` when the caller should handle it; `CX_DYNAMIC_CHECK` when a precondition check can prevent it; `CX_NO_CHECK` when it can happen anywhere or can't be handled.
- Undeclared static or dynamic exceptions become `CX_SY_NO_HANDLER` at runtime.
- *Stronger answer:* wrap foreign exceptions in your own with `previous`, and take texts from message classes through `IF_T100_DYN_MSG`.

</details>

### 🔴 Senior

<details class="qa"><summary>A team wants to modernize a 3,000-line ECC report. How do you run it?</summary>

- Characterization tests first: extract logic into a class behind interfaces and pin today's results with ABAP Unit.
- Rewrite procedure by procedure; check each change against the behaviour differences (`sy-subrc`, `BASE`, trailing blanks); use ADT quick fixes and a tool like 17.8 to find candidates.
- Fix data access separately (chapter 18), measure before and after.
- *Stronger answer:* agree the target release first, since `+=` needs 7.54 and `FINAL` 7.57, and set Clean ABAP rules in ATC so the result stays modern.

</details>

> [!TIP]
> **🧩 Design question:** Purchase order checks today live in a user exit with `PERFORM`s, `sy-subrc` checks and direct `SELECT`s. Design the replacement: the classes and interfaces, where exceptions are raised and caught, how the checks are unit-tested without data, and how a new check is added without touching the others.

## Cheat sheet

```abap
DATA target TYPE item.
DATA(source) = VALUE item( po_item = '00010' ).
DATA(items) = VALUE po_items( ( po_item = '00010' quantity = 5 ) ).          " build
items = VALUE #( BASE items ( po_item = '00020' quantity = 3 ) ).             " append
DATA(total) = REDUCE i( INIT s = 0 FOR l IN items NEXT s += l-quantity ).     " sum (+= in NEXT: 7.55)
DATA(big) = VALUE po_items( FOR l IN items WHERE ( quantity > 4 ) ( l ) ).   " select
DATA(line) = VALUE #( items[ po_item = '00030' ] OPTIONAL ).                 " missing: initial
IF line_exists( items[ po_item = '00010' ] ).                                 " check only
  ASSIGN items[ po_item = '00010' ] TO FIELD-SYMBOL(<item>).                 " sy-subrc 0 or 4
ENDIF.
target = CORRESPONDING #( BASE ( target ) source ).                           " = MOVE-CORRESPONDING
DATA(text) = |{ lines( big ) } of { lines( items ) } items, total { total }|.  " string template
IF line IS NOT INITIAL.
  RAISE EXCEPTION NEW zcx_po_check( why = zcx_po_check=>reason-po_not_found object = `4500000030` ).  " 7.52
ENDIF.
result = |{ text }; item { <item>-po_item ALPHA = OUT }; target { target-po_item }|.
```

## Recap

- Expressions, the right table keys, classes behind interfaces, class-based exceptions and unit tests are modern ABAP.
- The replacements don't always behave the same: `sy-subrc`, `BASE`, trailing blanks and `ALPHA = OUT` are where code breaks.
- Interfaces and injection make classes testable; doubles replace the database in tests.
- Each form has a release; check yours before you use it.

## Practice

1. Add a rule to `zcl_po_checker` that warns when the delivery date is more than 90 days away, with a unit test that fixes `today`.
2. Split `zcx_po_check` into an abstract superclass and two subclasses, and change one test to catch only one of them.
3. Remove the `by_supplier` key from the `items` type, read the syntax error that `FILTER` now gives, and put the key back.
4. Teach `modernize.py` the `LOOP AT itab INTO wa WHERE ... EXIT` pattern, which can become `READ TABLE ... WHERE` from 8.16.

## How this chapter was checked

- **Read in full on 20 Dec 2026:**
  - ABAP keyword documentation (Standard ABAP):
    - inline declarations `DATA` and `FINAL`
    - constructor operators, `VALUE` for internal tables, `CORRESPONDING` (basic form and mapping), `REDUCE`, `FOR ... IN`, `FILTER`, `COND`/`SWITCH` results
    - table expressions and their defaults; embedded expressions (format options and predefined formats), `&&`, trailing blanks, `concat_lines_of`
    - calculation assignments, `LOOP AT ... GROUP BY`, `READ TABLE` results
    - obsolete language elements (overview and list), exception categories, `RAISE EXCEPTION`, `TRY`, class options, `FOR TESTING`, *Modern ABAP*
    - release news for 7.54 and 7.57
  - ADT, *Managing Dependencies with ABAP Unit*
  - SAP Help:
    - *Methods of Class* `CL_ABAP_UNIT_ASSERT` (2023 FPS02)
    - in the ADT for VS Code guide: the ABAP OO, ABAP SQL and CDS test double frameworks
  - GitHub, SAP's ABAP cheat sheets (2026): constructor expressions, exceptions, ABAP Unit, performance notes
  - SAP Learning, two S4D400 lessons
- **Read on 23 Dec 2026** for the row order of `FILTER`: ABAP keyword documentation, *itab - Secondary Table Key* in full and *LOOP AT itab, cond* in part
- **Read partly:**
  - the cheat sheets on internal tables, object orientation and release news
  - SAP's Clean ABAP guide (rule headings and gist for the sections used)
  - two SAP Community posts (ABAP Platform 2025, Devtoberfest 2026)
- **Not read:**
  - keyword documentation pages for `NEW`, `CONV`, `CAST`, `METHODS`, interfaces, messages as exception texts
  - the 7.40 and 7.52 release news (those releases come from SAP's release news cheat sheet and the Clean ABAP guide)
- **Run:**
  - `modernize.py` with Python 3.12, output as shown
  - all ABAP in 17.2 to 17.7 and the cheat sheet syntax-checked with abaplint 2.120.149 at ABAP 7.57 with no findings. The main objects and the message example were also checked at the ABAP Cloud level, after confirming both checks reject invalid code.
  - 21 ABAP Unit tests (one runs the cheat sheet) run with the abaplint transpiler 2.15.6 on Node.js, all passed
  - the console class in 17.3, added on 23 Dec 2026 to show what each method returns: syntax-checked at ABAP 7.57 and ABAP Cloud, and run in the transpiler, with stand-ins for `IF_OO_ADT_CLASSRUN` and its output object
  - `CL_ABAP_UNIT_ASSERT` and the SAP exception superclasses were replaced by minimal stand-ins of my own
  - a rewrite of the classic fragment from 17.8, generated by a script, returned the same values as the original in both test cases
- **Not run on an SAP system.**
- **Where the transpiler and SAP differ:**
  - it keeps the blank of `concat_lines_of( sep = ' ' )`, which SAP's documentation says is dropped, so 17.2 states SAP's rule and the test doesn't rely on it
  - it couldn't run `FOR ... IN GROUP` inside `REDUCE`, so `value_by_supplier` uses `LOOP AT GROUP`
  - it returned the two lines with the same secondary key in reverse order. The SAP pages read here name no order for such lines, so 17.3 shows only how many there are
- **Differences in SAP's material, handled above:**
  - the calculation assignment page says `+=` isn't allowed after `NEXT`, while the `REDUCE` page and the 7.55 release news allow it
  - Clean ABAP (Mar 2025) says `CX_NO_CHECK` can't be declared, which changed in 7.55
  - Clean ABAP allows only constructor injection, while the cheat sheet lists four kinds
  - the assert method lists differ by release

## Sources and further reading

**ABAP keyword documentation (SAP Help)**
- *Table Expressions*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/itab-table-expressions-table-exp
- *VALUE, Internal Tables*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/value-internal-tables
- *CORRESPONDING, Basic Form*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/corresponding-basic-form
- *REDUCE*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/reduce-reduction-operator
- *Format Options*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/embd-exp-format-options
- *Trailing Blanks in Character String Processing*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/trailing-blanks-in-character-string-processing
- *Secondary Table Key*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/itab-secondary-table-key
- *Exception Categories*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/exception-categories
- *Obsolete Language Elements*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/abap-obsolete-language-elements
- *Modern ABAP*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/modern-abap
- *FOR TESTING*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/class-for-testing

**SAP Help, testing**
- *Methods of Class* `CL_ABAP_UNIT_ASSERT`: https://help.sap.com/docs/ABAP_PLATFORM_NEW/ba879a6e2ea04d9bb94c7ccd7cdac446/49268dc67b6716b4e10000000a42189d.html
- *ABAP OO Test Double Framework*: https://help.sap.com/docs/abap-cloud/abap-development-tools-for-visual-studio-code/abap-oo-test-double-framework

**GitHub**
- ABAP cheat sheets: https://github.com/SAP-samples/abap-cheat-sheets
- Clean ABAP: https://github.com/SAP/styleguides/blob/main/clean-abap/CleanABAP.md

Previous: [What changed since ECC](what-changed-since-ecc.md) · Next: [ABAP SQL and code pushdown](abap-sql-code-pushdown.md)
