# ABAP SQL and code pushdown

*From ECC Open SQL to ABAP SQL that lets SAP HANA do the work: the new syntax, expressions in the database, joins instead of loops, safe writes, SAP's performance rules, and AMDP when nothing else fits. Chapter 17's purchase order checker gets its real database source here. The SQL ran against a local database, and its tests use SAP's SQL test double pattern.*

## 18.1 Code pushdown in five bullets

- **Send the work to the data.** SAP's documentation says that to use HANA's in-memory strengths, application logic must be passed down to it: first joins and SQL expressions in ABAP SQL or CDS, and only then anything else.
- **Sets, not loops.** One `SELECT` with a join and `GROUP BY` replaces a loop that sends one `SELECT` per row.
- **ABAP SQL, not Open SQL.** Commas, `@` in front of ABAP data, and `INTO` at the end. Using any newer feature switches the whole statement to strict mode.
- **CDS views next.** Chapter 19 moves reusable joins and calculations out of single programs into views.
- **AMDP last.** SAP doesn't recommend SQLScript in ABAP classes when ABAP SQL or CDS can do the job.

```mermaid
flowchart LR
    subgraph Before["ECC style"]
      A1["SELECT orders"] --> L["LOOP"]
      L --> A2["SELECT items<br/>(once per order)"]
      A2 --> S["Add up in ABAP"]
    end
    subgraph After["Code pushdown"]
      P["One SELECT:<br/>JOIN, WHERE,<br/>GROUP BY, SUM"] --> R["Result rows only"]
    end
    Before -. "4 SELECTs for 3 orders" .-> After
```

## 18.2 From Open SQL to ABAP SQL

```abap
REPORT zpo_old_new.
DATA lt_items TYPE STANDARD TABLE OF zpo_item.
DATA lv_po TYPE zpo_item-po_number VALUE '4500000001'.

" ECC Open SQL: blank-separated list, no @, INTO before WHERE
SELECT po_item material quantity FROM zpo_item INTO CORRESPONDING FIELDS OF TABLE lt_items
  WHERE po_number = lv_po.

" ABAP SQL: commas, @ in front of ABAP data, INTO last, inline declaration (7.40 SP08)
SELECT po_item, material, quantity
  FROM zpo_item
  WHERE po_number = @lv_po
  ORDER BY po_item
  INTO TABLE @DATA(items).

" FROM first with FIELDS (7.50), an immutable result (FINAL, 7.57), a host expression @( ... ) (7.50)
SELECT FROM zpo_item
  FIELDS po_item, material, quantity
  WHERE po_number = @( condense( lv_po ) )
  ORDER BY po_item
  INTO TABLE @FINAL(items_final).

" All three statements read the same rows
WRITE / |Open SQL: { lines( lt_items ) } rows, ABAP SQL: { lines( items ) }, FROM first: { lines( items_final ) }|.
LOOP AT items_final INTO DATA(item).
  WRITE / |{ item-po_item } { item-material WIDTH = 10 } { item-quantity }|.
ENDLOOP.
```

```output
Open SQL: 2 rows, ABAP SQL: 2, FROM first: 2
00010 PAPER-A4   50.000
00020 TONER      4.000
```

✅ *Verified: run with the abaplint transpiler on SQLite; `ZPO_ITEM` holds the two items of 18.8's test (details at the end).*

- **Strict mode is switched on by the statement itself.** Any feature from 7.40 SP05 onwards (commas, `@`, SQL expressions, inline declarations, `INTO` last) puts the whole statement under strict rules:
  - syntax warnings become errors
  - every list needs commas, and every ABAP variable needs `@`
  - obsolete short forms are forbidden

  abaplint, like ABAP, rejects a new-style statement with one `@` missing.
- **Clause order:** `INTO` comes after `WHERE`, `GROUP BY`, `HAVING` and `ORDER BY`, and `UP TO` comes after `INTO`. Since 7.50, `FROM` can come first, with the column list after `FIELDS`.
- **`INTO TABLE @DATA(...)` always creates a standard table with an empty key.** Declare the table yourself when you need key access afterwards.
- **Inline declarations:** every SQL expression and aggregate in a multi-row result needs an alias, which becomes the component name.
- **Host expressions `@( ... )` (7.50)** compute a value in ABAP before the statement goes to the database.
- **The client is added for you.** A condition on the client column is a syntax error, and `CLIENT SPECIFIED` is obsolete.

| Release | ABAP SQL features (SAP's release news) |
|---|---|
| 7.40 SP05 | Commas and `@`, SQL expressions, `RIGHT OUTER JOIN`, `SELECT` on CDS entities, strict modes |
| 7.40 SP08 | Inline declarations, searched `CASE`, expressions in `GROUP BY` and aggregates, `INTO` last |
| 7.50 | `FROM` first with `FIELDS`, `UNION`, host expressions, string functions (`CONCAT`, `SUBSTRING`...), `COALESCE`, `COUNT` returns `INT8`, `INSERT ... FROM ( SELECT ... )` |
| 7.51 | `WITH` (common table expressions), `CROSS JOIN`, `OFFSET`, `DIVISION`, `UPPER`/`LOWER`, date functions (`DATS_DAYS_BETWEEN`...) |
| 7.52 | `SELECT ... FROM @itab`, `ORDER BY` and `UP TO` in subqueries |
| 7.54 | Window functions, `STRING_AGG`, aggregates inside expressions, `INTO ... NEW`, `USING [ALL] CLIENTS` |

## 18.3 The database does the work

These run in the database: arithmetic inside an aggregate, `CASE` on an aggregate, an internal table joined to a database table, window functions, and a common table expression:

```abap
"! SQL features that run in the database (syntax-checked; see the chapter for which ran locally)
CLASS zcl_po_sql_features DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    TYPES: BEGIN OF supplier_value,
             supplier TYPE zpo_header-supplier,
             value    TYPE p LENGTH 16 DECIMALS 2,
             size     TYPE c LENGTH 6,
           END OF supplier_value,
           supplier_values TYPE STANDARD TABLE OF supplier_value WITH EMPTY KEY,
           BEGIN OF item_share,
             po_number TYPE zpo_item-po_number,
             po_item   TYPE zpo_item-po_item,
             value     TYPE p LENGTH 16 DECIMALS 2,
             po_value  TYPE p LENGTH 16 DECIMALS 2,
             rank      TYPE int8,
           END OF item_share,
           shares TYPE STANDARD TABLE OF item_share WITH EMPTY KEY,
           po_numbers TYPE STANDARD TABLE OF zpo_item-po_number WITH EMPTY KEY.
    CLASS-METHODS value_by_supplier RETURNING VALUE(result) TYPE supplier_values.
    CLASS-METHODS item_shares IMPORTING po_numbers TYPE po_numbers RETURNING VALUE(result) TYPE shares.
    CLASS-METHODS late_orders IMPORTING today TYPE d RETURNING VALUE(result) TYPE po_numbers.
ENDCLASS.

CLASS zcl_po_sql_features IMPLEMENTATION.
  METHOD value_by_supplier.                         " arithmetic in an aggregate; aggregate in CASE (7.54)
    SELECT h~supplier,
           SUM( i~net_price * i~quantity ) AS value,
           CASE WHEN SUM( i~net_price * i~quantity ) > 10000 THEN 'large' ELSE 'small' END AS size
      FROM zpo_header AS h
      INNER JOIN zpo_item AS i ON i~po_number = h~po_number
      WHERE h~status = 'R'
      GROUP BY h~supplier
      HAVING SUM( i~quantity ) > 0
      ORDER BY value DESCENDING
      INTO TABLE @result.
  ENDMETHOD.

  METHOD item_shares.                               " internal table as data source, window functions (7.54)
    SELECT i~po_number, i~po_item,
           i~net_price * i~quantity AS value,
           SUM( i~net_price * i~quantity ) OVER( PARTITION BY i~po_number ) AS po_value,
           RANK( ) OVER( PARTITION BY i~po_number ORDER BY i~net_price DESCENDING ) AS rank
      FROM @po_numbers AS k
      INNER JOIN zpo_item AS i ON i~po_number = k~table_line
      ORDER BY i~po_number, i~po_item
      INTO TABLE @result.
  ENDMETHOD.

  METHOD late_orders.                               " common table expression (7.51)
    WITH +late AS ( SELECT DISTINCT po_number FROM zpo_item WHERE delivery < @today )
      SELECT h~po_number
        FROM zpo_header AS h
        INNER JOIN +late AS l ON l~po_number = h~po_number
        WHERE h~status = 'R'
        ORDER BY h~po_number
        INTO TABLE @result.
  ENDMETHOD.
ENDCLASS.
```

On 18.4's sample orders, with net prices added, the SQL of the three methods returns:

```output
value_by_supplier
supplier    value     size
0000100042  12387.00  large
0000100077  516.00    small

item_shares for orders 4500000001 and 4500000003
po_number   po_item  value   po_value  rank
4500000001  00010    235.00  387.00    2
4500000001  00020    152.00  387.00    1
4500000003  00010    258.00  516.00    1
4500000003  00020    258.00  516.00    1

late_orders on 2027-01-10
po_number
4500000003
```

✅ *Verified: the class passes the syntax check at ABAP 7.57 and ABAP Cloud. The local ABAP runtime can't execute these features, so a script rewrote the three statements as plain SQL (`h~supplier` as `h.supplier`), and SQLite returned these rows (details at the end).*

- **Arithmetic has four categories,** so that every database gives the same result:
  - `/` is not allowed for integer or decimal operands
  - divide with `DIV` (integers), `DIVISION( a, b, decimals )` (7.51), or a `CAST` to `DECFLOAT`
  - SQL `DIV` and `MOD` treat signs differently from ABAP's
- **Null is real in the database:**
  - outer joins fill missing columns with null, not initial values
  - arithmetic with a null gives null
  - `CASE` without `ELSE` can give null
  - aggregates skip nulls, except `COUNT(*)`
  - `coalesce( )` turns null into a value
- **Aggregates:**
  - `COUNT` returns `INT8`, so size the target
  - `AVG` returns a binary float unless you add `AS DEC( ... )`
  - `STRING_AGG` stops at 1,333 characters
- **Window functions (7.54) keep the rows** that `GROUP BY` would collapse. `ORDER BY` inside `OVER( )` takes column names only, not expressions.
  - in the output, both items of order 4500000001 (50 at 4.70 and 4 at 38.00) stay, each with the order's total
  - the rank goes by price, and equal prices share a rank
- **`WITH` (7.51)** names an intermediate result, which plain ABAP SQL can't select from as a subquery. Every common table expression must be used, and its name starts with `+`.

This one ran as ABAP against the local database, together with the write rules of 18.5:

```abap
METHOD outer_join_and_coalesce.                  " no price for CABLE: null from the join, 0 from coalesce
  TYPES: BEGIN OF row,
           material TYPE zpo_item-material,
           price    TYPE zpo_price-price,
         END OF row.
  DATA rows TYPE STANDARD TABLE OF row WITH EMPTY KEY.
  SELECT i~material, coalesce( p~price, 0 ) AS price
    FROM zpo_item AS i
    LEFT OUTER JOIN zpo_price AS p ON p~material = i~material AND p~supplier = '0000100042'
    ORDER BY i~material
    INTO TABLE @rows.
  DATA expected LIKE rows.
  expected = VALUE #( ( material = 'CABLE' price = 0 ) ( material = 'PAPER-A4' price = '4.40' ) ).
  cl_abap_unit_assert=>assert_equals( act = rows exp = expected ).
ENDMETHOD.
```

```output
ZCL_SQL_RULES: ltc_sql_rules->outer_join_and_coalesce
ABAP Unit (abaplint transpiler 2.15.6, SQLite): 1 test, 0 failed
```

✅ *Verified: ran as ABAP Unit with the abaplint transpiler on SQLite (details at the end).*

## 18.4 Joins instead of loops, and the FOR ALL ENTRIES trap

The same report, open quantities per supplier for released orders, written three ways:

```abap
"! Open quantities per supplier for released orders, written three ways
CLASS zcl_po_open_quantities DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    TYPES: BEGIN OF row,
             supplier TYPE zpo_header-supplier,
             items    TYPE int8,                     " COUNT returns INT8 since 7.50
             quantity TYPE p LENGTH 15 DECIMALS 3,
           END OF row,
           rows TYPE STANDARD TABLE OF row WITH EMPTY KEY.
    "! ECC style: one SELECT for the orders, then one more per order
    CLASS-METHODS select_in_loop IMPORTING due TYPE d RETURNING VALUE(result) TYPE rows.
    "! Two SELECTs: the orders, then all their items with FOR ALL ENTRIES
    CLASS-METHODS for_all_entries IMPORTING due TYPE d RETURNING VALUE(result) TYPE rows.
    "! Code pushdown: one SELECT; the database joins, filters, groups and adds up
    CLASS-METHODS pushdown IMPORTING due TYPE d RETURNING VALUE(result) TYPE rows.
  PRIVATE SECTION.
    TYPES: BEGIN OF order,
             po_number TYPE zpo_header-po_number,
             supplier  TYPE zpo_header-supplier,
           END OF order,
           orders TYPE STANDARD TABLE OF order WITH EMPTY KEY,
           BEGIN OF item,
             po_number TYPE zpo_item-po_number,
             po_item   TYPE zpo_item-po_item,
             quantity  TYPE zpo_item-quantity,
           END OF item,
           items TYPE STANDARD TABLE OF item WITH EMPTY KEY.
    CLASS-METHODS add IMPORTING supplier TYPE row-supplier quantity TYPE item-quantity CHANGING result TYPE rows.
ENDCLASS.

CLASS zcl_po_open_quantities IMPLEMENTATION.
  METHOD select_in_loop.
    DATA orders TYPE orders.
    DATA items TYPE items.
    SELECT po_number, supplier FROM zpo_header WHERE status = 'R' INTO TABLE @orders.
    LOOP AT orders INTO DATA(order).
      SELECT po_number, po_item, quantity FROM zpo_item               " one round trip per order
        WHERE po_number = @order-po_number AND delivery <= @due
        INTO TABLE @items.
      LOOP AT items INTO DATA(item).
        add( EXPORTING supplier = order-supplier quantity = item-quantity CHANGING result = result ).
      ENDLOOP.
    ENDLOOP.
    SORT result BY supplier.
  ENDMETHOD.

  METHOD for_all_entries.
    DATA orders TYPE orders.
    DATA items TYPE items.
    SELECT po_number, supplier FROM zpo_header WHERE status = 'R' INTO TABLE @orders.
    IF orders IS INITIAL.                                             " an empty table would select ALL items
      RETURN.
    ENDIF.
    SELECT po_number, po_item, quantity FROM zpo_item                 " po_item keeps duplicates apart
      FOR ALL ENTRIES IN @orders
      WHERE po_number = @orders-po_number AND delivery <= @due
      INTO TABLE @items.
    LOOP AT items INTO DATA(item).
      add( EXPORTING supplier = orders[ po_number = item-po_number ]-supplier quantity = item-quantity
           CHANGING  result   = result ).
    ENDLOOP.
    SORT result BY supplier.
  ENDMETHOD.

  METHOD pushdown.
    SELECT h~supplier, COUNT(*) AS items, SUM( i~quantity ) AS quantity
      FROM zpo_header AS h
      INNER JOIN zpo_item AS i ON i~po_number = h~po_number
      WHERE h~status = 'R'
        AND i~delivery <= @due
      GROUP BY h~supplier
      ORDER BY h~supplier
      INTO TABLE @result.
  ENDMETHOD.

  METHOD add.
    ASSIGN result[ supplier = supplier ] TO FIELD-SYMBOL(<row>).
    IF sy-subrc <> 0.
      APPEND VALUE #( supplier = supplier ) TO result ASSIGNING <row>.
    ENDIF.
    <row>-items += 1.
    <row>-quantity += quantity.
  ENDMETHOD.
ENDCLASS.
```

```abap
CLASS ltc_open_quantities DEFINITION FINAL FOR TESTING RISK LEVEL HARMLESS DURATION SHORT.
  PRIVATE SECTION.
    CONSTANTS due TYPE d VALUE '20270131'.
    METHODS setup.
    METHODS same_result_three_ways FOR TESTING.
    METHODS round_trips FOR TESTING.
    METHODS empty_table_trap FOR TESTING.
ENDCLASS.

CLASS ltc_open_quantities IMPLEMENTATION.
  METHOD setup.                                     " local SQLite database: safe to overwrite
    DATA headers TYPE STANDARD TABLE OF zpo_header WITH EMPTY KEY.
    DATA items TYPE STANDARD TABLE OF zpo_item WITH EMPTY KEY.
    DELETE FROM zpo_header.
    DELETE FROM zpo_item.
    headers = VALUE #( ( po_number = '4500000001' supplier = '0000100042' status = 'R' )
                       ( po_number = '4500000002' supplier = '0000100042' status = 'R' )
                       ( po_number = '4500000003' supplier = '0000100077' status = 'R' )
                       ( po_number = '4500000004' supplier = '0000100077' status = 'N' ) ).
    items = VALUE #( ( po_number = '4500000001' po_item = '00010' quantity = 50 delivery = '20270115' )
                     ( po_number = '4500000001' po_item = '00020' quantity = 4  delivery = '20270210' )
                     ( po_number = '4500000002' po_item = '00010' quantity = 10 delivery = '20270120' )
                     ( po_number = '4500000003' po_item = '00010' quantity = 40 delivery = '20270105' )
                     ( po_number = '4500000003' po_item = '00020' quantity = 40 delivery = '20270106' )
                     ( po_number = '4500000004' po_item = '00010' quantity = 99 delivery = '20270101' ) ).
    INSERT zpo_header FROM TABLE @headers.
    INSERT zpo_item FROM TABLE @items.
  ENDMETHOD.

  METHOD same_result_three_ways.
    DATA(expected) = VALUE zcl_po_open_quantities=>rows( ( supplier = '0000100042' items = 2 quantity = 60 )
                                                         ( supplier = '0000100077' items = 2 quantity = 80 ) ).
    cl_abap_unit_assert=>assert_equals( act = zcl_po_open_quantities=>select_in_loop( due ) exp = expected ).
    cl_abap_unit_assert=>assert_equals( act = zcl_po_open_quantities=>for_all_entries( due ) exp = expected ).
    cl_abap_unit_assert=>assert_equals( act = zcl_po_open_quantities=>pushdown( due ) exp = expected ).
  ENDMETHOD.

  METHOD round_trips.                               " SELECTs sent to the database for 3 released orders
    zcl_sql_trace=>reset( ).
    zcl_po_open_quantities=>select_in_loop( due ).
    cl_abap_unit_assert=>assert_equals( act = zcl_sql_trace=>selects( ) exp = 4 ).
    zcl_sql_trace=>reset( ).
    zcl_po_open_quantities=>for_all_entries( due ).
    DATA(fae) = zcl_sql_trace=>selects( ).
    zcl_sql_trace=>reset( ).
    zcl_po_open_quantities=>pushdown( due ).
    cl_abap_unit_assert=>assert_equals( act = zcl_sql_trace=>selects( ) exp = 1 ).
    zcl_sql_trace=>print( |SELECTs: in a loop 4, FOR ALL ENTRIES { fae }, pushdown 1| ).
  ENDMETHOD.

  METHOD empty_table_trap.                          " FOR ALL ENTRIES with an empty table
    DATA orders TYPE STANDARD TABLE OF zpo_header WITH EMPTY KEY.
    SELECT po_number, po_item FROM zpo_item
      FOR ALL ENTRIES IN @orders
      WHERE po_number = @orders-po_number
      INTO TABLE @DATA(items).
    cl_abap_unit_assert=>assert_equals( act = lines( items ) exp = 6 ).            " all rows, not none
  ENDMETHOD.
ENDCLASS.
```

```output
ZCL_PO_OPEN_QUANTITIES: ltc_open_quantities->same_result_three_ways
ZCL_PO_OPEN_QUANTITIES: ltc_open_quantities->round_trips
    SELECTs: in a loop 4, FOR ALL ENTRIES 2, pushdown 1
ZCL_PO_OPEN_QUANTITIES: ltc_open_quantities->empty_table_trap
ABAP Unit (abaplint transpiler 2.15.6, SQLite): 3 tests, 0 failed
```

✅ *Verified: run as ABAP Unit on a local SQLite database; same result three ways, 4, 2 and 1 `SELECT` statements (details at the end).*

- **Round trips multiply.** For three released orders, the loop sends 4 statements, `FOR ALL ENTRIES` 2, and the join 1. With 3,000 orders, the loop sends 3,001.
- **`FOR ALL ENTRIES` (FAE):**
  - runs the `WHERE` once per row of the internal table and unites the results
  - removes duplicate rows over all selected columns, which is why `po_item` is in the list
  - has no `GROUP BY`, no expressions, and `ORDER BY PRIMARY KEY` only
- **The trap:** with an empty internal table, the whole `WHERE` condition is ignored and every row of the client is read. The test proves it: no orders, all 6 items. Always check for an empty table first, as `for_all_entries` does.
- **SAP's ABAP cheat sheets call FAE "considered deprecated"** and join with the internal table instead (`FROM @itab AS k INNER JOIN ...`, 7.52). The keyword documentation still notes that FAE can stay in the table buffer where a join can't.
- **`SELECT ... FROM @itab`** runs on the application server when the in-memory engine can do it. Otherwise the table is copied to the database, one per statement. For internal-table-only work, `READ TABLE` and `LOOP AT` are usually faster.

## 18.5 Writing, and what the system fields tell you

```abap
CLASS ltc_sql_rules DEFINITION FINAL FOR TESTING RISK LEVEL HARMLESS DURATION SHORT.
  PRIVATE SECTION.
    CLASS-DATA environment TYPE REF TO if_osql_test_environment.
    CLASS-METHODS class_setup.
    CLASS-METHODS class_teardown.
    METHODS setup.
    METHODS empty_result_keeps_or_clears FOR TESTING.
    METHODS duplicate_key_on_insert FOR TESTING.
    METHODS update_set_counts_rows FOR TESTING.
    METHODS up_to_with_order_by FOR TESTING.
    METHODS outer_join_and_coalesce FOR TESTING.
    METHODS exists_subquery FOR TESTING.
    METHODS modify_inserts_or_updates FOR TESTING.
ENDCLASS.

CLASS ltc_sql_rules IMPLEMENTATION.
  METHOD class_setup.
    environment = cl_osql_test_environment=>create( i_dependency_list = VALUE #( ( 'ZPO_PRICE' ) ( 'ZPO_ITEM' ) ) ).
  ENDMETHOD.

  METHOD class_teardown.
    environment->destroy( ).
  ENDMETHOD.

  METHOD setup.
    DATA prices TYPE STANDARD TABLE OF zpo_price WITH EMPTY KEY.
    environment->clear_doubles( ).
    prices = VALUE #( ( material = 'PAPER-A4' supplier = '0000100042' price = '4.40' )
                      ( material = 'TONER'    supplier = '0000100042' price = '38.00' )
                      ( material = 'TONER'    supplier = '0000100077' price = '36.50' ) ).
    environment->insert_test_data( prices ).
    DATA items TYPE STANDARD TABLE OF zpo_item WITH EMPTY KEY.
    items = VALUE #( ( po_number = '4500000001' po_item = '00010' material = 'PAPER-A4' quantity = 50 delivery = '20270115' )
                     ( po_number = '4500000001' po_item = '00020' material = 'CABLE'    quantity = 10 delivery = '20261130' ) ).
    environment->insert_test_data( items ).
  ENDMETHOD.

  METHOD empty_result_keeps_or_clears.              " no row found: sy-subrc = 4 either way
    DATA(price) = CONV zpo_price-price( '99.99' ).
    SELECT SINGLE price FROM zpo_price WHERE material = 'NONE' INTO @price.
    cl_abap_unit_assert=>assert_equals( act = sy-subrc exp = 4 ).
    cl_abap_unit_assert=>assert_equals( act = price exp = '99.99' ).         " single target: unchanged

    DATA prices TYPE STANDARD TABLE OF zpo_price WITH EMPTY KEY.
    prices = VALUE #( ( material = 'OLD' ) ).
    SELECT * FROM zpo_price WHERE material = 'NONE' INTO TABLE @prices.
    cl_abap_unit_assert=>assert_equals( act = lines( prices ) exp = 0 ).    " INTO TABLE: emptied
  ENDMETHOD.

  METHOD duplicate_key_on_insert.
    DATA(row) = VALUE zpo_price( material = 'TONER' supplier = '0000100042' price = '1.00' ).
    INSERT zpo_price FROM @row.                                              " single row: sy-subrc 4
    cl_abap_unit_assert=>assert_equals( act = sy-subrc exp = 4 ).
    DATA rows TYPE STANDARD TABLE OF zpo_price WITH EMPTY KEY.
    rows = VALUE #( ( row ) ( material = 'CABLE' supplier = '0000100042' price = '2.00' ) ).
    INSERT zpo_price FROM TABLE @rows ACCEPTING DUPLICATE KEYS.              " skips the duplicate
    cl_abap_unit_assert=>assert_equals( act = sy-subrc exp = 4 ).
    cl_abap_unit_assert=>assert_equals( act = sy-dbcnt exp = 1 ).
    TRY.
        INSERT zpo_price FROM TABLE @rows.                                   " table without ACCEPTING: exception
        cl_abap_unit_assert=>fail( `exception expected` ).
      CATCH cx_sy_open_sql_db.
    ENDTRY.
  ENDMETHOD.

  METHOD update_set_counts_rows.
    UPDATE zpo_price SET price = price + '0.50' WHERE material = 'TONER'.
    cl_abap_unit_assert=>assert_equals( act = sy-dbcnt exp = 2 ).
    SELECT SINGLE price FROM zpo_price WHERE material = 'TONER' AND supplier = '0000100077' INTO @DATA(price).
    cl_abap_unit_assert=>assert_equals( act = price exp = '37.00' ).
  ENDMETHOD.

  METHOD up_to_with_order_by.                       " the cheapest TONER offer, not just any row
    SELECT supplier, price FROM zpo_price WHERE material = 'TONER'
      ORDER BY price ASCENDING
      INTO TABLE @DATA(cheapest) UP TO 1 ROWS.
    cl_abap_unit_assert=>assert_equals( act = cheapest[ 1 ]-supplier exp = '0000100077' ).
  ENDMETHOD.
  METHOD outer_join_and_coalesce.                  " no price for CABLE: null from the join, 0 from coalesce
    TYPES: BEGIN OF row,
             material TYPE zpo_item-material,
             price    TYPE zpo_price-price,
           END OF row.
    DATA rows TYPE STANDARD TABLE OF row WITH EMPTY KEY.
    SELECT i~material, coalesce( p~price, 0 ) AS price
      FROM zpo_item AS i
      LEFT OUTER JOIN zpo_price AS p ON p~material = i~material AND p~supplier = '0000100042'
      ORDER BY i~material
      INTO TABLE @rows.
    DATA expected LIKE rows.
    expected = VALUE #( ( material = 'CABLE' price = 0 ) ( material = 'PAPER-A4' price = '4.40' ) ).
    cl_abap_unit_assert=>assert_equals( act = rows exp = expected ).
  ENDMETHOD.

  METHOD exists_subquery.                           " prices only for materials that are on an order
    DATA ordered TYPE STANDARD TABLE OF zpo_price-material WITH EMPTY KEY.
    SELECT material FROM zpo_price AS p
      WHERE EXISTS ( SELECT po_number FROM zpo_item WHERE material = p~material )
      INTO TABLE @ordered.
    cl_abap_unit_assert=>assert_equals( act = lines( ordered ) exp = 1 ).
    cl_abap_unit_assert=>assert_equals( act = ordered[ 1 ] exp = 'PAPER-A4' ).
  ENDMETHOD.

  METHOD modify_inserts_or_updates.                 " MODIFY: update if the key exists, insert if not
    DATA rows TYPE STANDARD TABLE OF zpo_price WITH EMPTY KEY.
    rows = VALUE #( ( material = 'TONER' supplier = '0000100042' price = '35.00' )
                    ( material = 'CABLE' supplier = '0000100042' price = '2.10' ) ).
    MODIFY zpo_price FROM TABLE @rows.
    SELECT COUNT(*) FROM zpo_price INTO @DATA(count).
    cl_abap_unit_assert=>assert_equals( act = count exp = 4 ).
  ENDMETHOD.
ENDCLASS.
```

```output
ZCL_SQL_RULES: ltc_sql_rules->empty_result_keeps_or_clears
ZCL_SQL_RULES: ltc_sql_rules->duplicate_key_on_insert
ZCL_SQL_RULES: ltc_sql_rules->update_set_counts_rows
ZCL_SQL_RULES: ltc_sql_rules->up_to_with_order_by
ZCL_SQL_RULES: ltc_sql_rules->outer_join_and_coalesce
ZCL_SQL_RULES: ltc_sql_rules->exists_subquery
ZCL_SQL_RULES: ltc_sql_rules->modify_inserts_or_updates
ABAP Unit (abaplint transpiler 2.15.6, SQLite): 7 tests, 0 failed
```

✅ *Verified: run as ABAP Unit on a local SQLite database (details at the end).*

- **An empty result doesn't always clear the target:** `SELECT SINGLE` (or `INTO` a structure) leaves it unchanged, and `INTO TABLE` empties it. `sy-subrc` is 4 either way, so check it right after the `SELECT`.
- **`SELECT SINGLE` without the full key returns any matching row.** For "the first" row, use `UP TO 1 ROWS` with `ORDER BY`.
- **Duplicate keys:**
  - a single-row `INSERT` sets `sy-subrc` to 4
  - `INSERT ... FROM TABLE` raises `CX_SY_OPEN_SQL_DB` and keeps the rows inserted before; an unhandled exception rolls back the whole database LUW
  - `ACCEPTING DUPLICATE KEYS` skips duplicates (`sy-subrc` 4, `sy-dbcnt` = rows inserted). It's not an update; `MODIFY` is.
- **`UPDATE ... SET`** allows `col = f`, `col = col + f` and `col = col - f`; other arithmetic needs a `CAST`. A column on the right side has its value from before the update, and `sy-dbcnt` counts the changed rows.
- **Changes are final at the database commit.** Until then they hold exclusive locks and a rollback undoes them. No commit may happen inside a `SELECT ... ENDSELECT` loop.
- **Chapter 20 covers how RAP saves and commits.**

## 18.6 SAP's performance rules and tools

The five rules of SAP's *ABAP SQL - Performance Notes*, in SAP's words, with what each means:

| Rule | In practice |
|---|---|
| Keep the number of hits low | Precise `WHERE`; never move rows you don't need |
| Keep the data volume low | Name the columns (no `SELECT *`); aggregate in the database |
| Keep the number of reads low | No ABAP SQL in loops; joins, views or subqueries instead |
| Use local buffers | Don't read the same data twice; buffer tables that are read often and changed rarely |
| Efficient search using indexes | Secondary indexes where the access paths need them |

- **Which rule matters most depends on the data and the database,** SAP adds.
- **Table buffering:**
  - keeps table contents on the application server, 50 to 500 times faster to read
  - suits customizing tables that are rarely changed: not tables with more than 1% writes, and not tables that AMDP or native SQL change
  - bypassed by joins with database tables, `FOR UPDATE`, AMDP and native SQL
- **Tools:**

| Tool | What it shows |
|---|---|
| SQL trace (ST05) | Every statement one user or the system sends: parameters, rows, runtime, the calling code |
| SQL Monitor | System-wide statement statistics over days or weeks, with the ABAP entry point; under 3% overhead, built into the kernel, fit for production |
| ATC / Code Inspector variants `FUNCTIONAL_DB`, `FUNCTIONAL_DB_ADDITION`, `PERFORMANCE_DB` (SAP Note 1912445) | Code relying on implicit sort order, SQL without `WHERE`, FAE on an unfilled table, static performance findings |
| SQL Performance Tuning Worklist | ATC findings combined with SQL Monitor runtime data, so you fix what actually runs |

## 18.7 AMDP: SQLScript inside an ABAP class

```abap
"! AMDP in classic ABAP: the body is SQLScript, runs only on SAP HANA, and handles the client itself
CLASS zcl_po_amdp DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    INTERFACES if_amdp_marker_hdb.
    TYPES: BEGIN OF late_item,
             po_number TYPE zpo_item-po_number,
             po_item   TYPE zpo_item-po_item,
             days_late TYPE i,
           END OF late_item,
           late_items TYPE STANDARD TABLE OF late_item WITH EMPTY KEY.
    METHODS find_late_items IMPORTING VALUE(iv_client) TYPE mandt
                                 VALUE(iv_today)  TYPE d
                       EXPORTING VALUE(et_items)  TYPE late_items.
ENDCLASS.

CLASS zcl_po_amdp IMPLEMENTATION.
  METHOD find_late_items BY DATABASE PROCEDURE FOR HDB LANGUAGE SQLSCRIPT
                    OPTIONS READ-ONLY
                    USING zpo_item.
    et_items = SELECT po_number, po_item,
                      days_between( to_date( delivery, 'YYYYMMDD' ), to_date( :iv_today, 'YYYYMMDD' ) ) AS days_late
                 FROM zpo_item
                 WHERE client = :iv_client
                   AND delivery < :iv_today;
  ENDMETHOD.
ENDCLASS.
```

*Not run: it needs SAP HANA. The ABAP around the method is syntax-checked. abaplint doesn't check SQLScript at all: a body of nonsense passed too. Only HANA checks the body.*

- **The class implements `IF_AMDP_MARKER_HDB`,** and the method body is SQLScript after `BY DATABASE PROCEDURE FOR HDB LANGUAGE SQLSCRIPT`. AMDP runs on SAP HANA only, and its classes are edited only in ADT.
- **Parameter rules for procedures:**
  - pass by value, never generic, no `RETURNING`
  - elementary types or tables of flat rows
  - the name `client` is reserved
- **`USING` lists every table, view or AMDP method the body reads.**
- **The body may not:**
  - commit or roll back
  - run DDL
  - write buffered tables

  The table buffer is always bypassed.
- **No implicit client handling.** That's why the method takes the client as a parameter. In ABAP Cloud, AMDP must be read-only, client-safe and use released sources only, so this direct table read is classic ABAP.
- **When:** SAP's guideline is to use AMDP only for database functions ABAP SQL lacks, or to move large calculations that would otherwise ship large data volumes. CDS table functions (chapter 19) are the usual way to make AMDP results selectable.

## 18.8 The production source for chapter 17's checker

The demo tables used here are three small client-dependent tables:

| Table | Fields |
|---|---|
| `ZPO_HEADER` | key `PO_NUMBER`; `SUPPLIER`, `ORDER_DATE`, `STATUS` |
| `ZPO_ITEM` | key `PO_NUMBER`, `PO_ITEM`; `MATERIAL`, `NET_PRICE`, `QUANTITY`, `DELIVERY` |
| `ZPO_PRICE` | key `MATERIAL`, `SUPPLIER`; `PRICE` |

```abap
"! The production source for chapter 17's checker: reads purchase orders with ABAP SQL
CLASS zcl_po_source_db DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    INTERFACES zif_po_source.
ENDCLASS.

CLASS zcl_po_source_db IMPLEMENTATION.
  METHOD zif_po_source~items_of.
    SELECT i~po_item, i~material, h~supplier, i~net_price, i~quantity, i~delivery
      FROM zpo_item AS i
      INNER JOIN zpo_header AS h ON h~po_number = i~po_number
      WHERE i~po_number = @po_number
      ORDER BY i~po_item
      INTO TABLE @result.
  ENDMETHOD.

  METHOD zif_po_source~agreed_price.
    SELECT SINGLE price
      FROM zpo_price
      WHERE material = @material
        AND supplier = @supplier
      INTO @result.
    IF sy-subrc <> 0.
      RAISE EXCEPTION NEW zcx_po_check( why    = zcx_po_check=>reason-no_agreed_price
                                        object = |{ material } from { condense( |{ supplier ALPHA = OUT }| ) }| ).
    ENDIF.
  ENDMETHOD.
ENDCLASS.
```

```abap
CLASS ltc_po_source_db DEFINITION FINAL FOR TESTING RISK LEVEL HARMLESS DURATION SHORT.
  PRIVATE SECTION.
    CLASS-DATA environment TYPE REF TO if_osql_test_environment.
    DATA cut TYPE REF TO zif_po_source.
    CLASS-METHODS class_setup.
    CLASS-METHODS class_teardown.
    METHODS setup.
    METHODS reads_items_with_supplier FOR TESTING.
    METHODS unknown_order_is_empty FOR TESTING.
    METHODS reads_agreed_price FOR TESTING RAISING cx_static_check.
    METHODS missing_price_raises FOR TESTING.
    METHODS checker_end_to_end FOR TESTING RAISING cx_static_check.
ENDCLASS.

CLASS ltc_po_source_db IMPLEMENTATION.
  METHOD class_setup.                               " ABAP SQL now reads doubles, not the real tables
    environment = cl_osql_test_environment=>create( i_dependency_list = VALUE #( ( 'ZPO_HEADER' ) ( 'ZPO_ITEM' ) ( 'ZPO_PRICE' ) ) ).
  ENDMETHOD.

  METHOD class_teardown.
    environment->destroy( ).
  ENDMETHOD.

  METHOD setup.
    DATA headers TYPE STANDARD TABLE OF zpo_header WITH EMPTY KEY.
    DATA items TYPE STANDARD TABLE OF zpo_item WITH EMPTY KEY.
    DATA prices TYPE STANDARD TABLE OF zpo_price WITH EMPTY KEY.
    environment->clear_doubles( ).
    headers = VALUE #( ( po_number = '4500000001' supplier = '0000100042' status = 'R' ) ).
    items = VALUE #( ( po_number = '4500000001' po_item = '00020' material = 'TONER'    net_price = '38.00' quantity = 4  delivery = '20270110' )
                     ( po_number = '4500000001' po_item = '00010' material = 'PAPER-A4' net_price = '4.70'  quantity = 50 delivery = '20270115' ) ).
    prices = VALUE #( ( material = 'PAPER-A4' supplier = '0000100042' price = '4.40' ) ).
    environment->insert_test_data( headers ).
    environment->insert_test_data( items ).
    environment->insert_test_data( prices ).
    cut = NEW zcl_po_source_db( ).
  ENDMETHOD.

  METHOD reads_items_with_supplier.                 " the join adds the supplier, ORDER BY sorts by item
    DATA(items) = cut->items_of( '4500000001' ).
    cl_abap_unit_assert=>assert_equals( act = lines( items ) exp = 2 ).
    cl_abap_unit_assert=>assert_equals( act = items[ 1 ]-po_item exp = '00010' ).
    cl_abap_unit_assert=>assert_equals( act = items[ 1 ]-supplier exp = '0000100042' ).
  ENDMETHOD.

  METHOD unknown_order_is_empty.
    cl_abap_unit_assert=>assert_equals( act = lines( cut->items_of( '4599999999' ) ) exp = 0 ).
  ENDMETHOD.

  METHOD reads_agreed_price.
    cl_abap_unit_assert=>assert_equals( act = cut->agreed_price( material = 'PAPER-A4' supplier = '0000100042' ) exp = '4.40' ).
  ENDMETHOD.

  METHOD missing_price_raises.
    TRY.
        cut->agreed_price( material = 'TONER' supplier = '0000100042' ).
        cl_abap_unit_assert=>fail( `exception expected` ).
      CATCH zcx_po_check INTO DATA(error).
        cl_abap_unit_assert=>assert_equals( act = error->get_text( ) exp = `No agreed price for TONER from 100042` ).
    ENDTRY.
  ENDMETHOD.

  METHOD checker_end_to_end.                        " chapter 17's checker on the database source
    DATA(findings) = zcl_po_checker=>create( source = cut today = '20261220' )->check( '4500000001' ).
    cl_abap_unit_assert=>assert_equals( act = lines( findings ) exp = 2 ).
    cl_abap_unit_assert=>assert_equals( act = findings[ 1 ]-text exp = `Price 4.70 is 6.8% off the agreed 4.40` ).
    cl_abap_unit_assert=>assert_equals( act = findings[ 2 ]-text exp = `No agreed price for TONER from 100042` ).
  ENDMETHOD.
ENDCLASS.
```

```output
ZCL_PO_SOURCE_DB: ltc_po_source_db->reads_items_with_supplier
ZCL_PO_SOURCE_DB: ltc_po_source_db->unknown_order_is_empty
ZCL_PO_SOURCE_DB: ltc_po_source_db->reads_agreed_price
ZCL_PO_SOURCE_DB: ltc_po_source_db->missing_price_raises
ZCL_PO_SOURCE_DB: ltc_po_source_db->checker_end_to_end
ABAP Unit (abaplint transpiler 2.15.6, SQLite): 5 tests, 0 failed
```

Result of the full run (all test classes of this chapter):

```output
abaplint (ABAP 7.57): abaplint: 0 issue(s) found, 23 file(s) analyzed
ZCL_PO_OPEN_QUANTITIES: ltc_open_quantities->same_result_three_ways
ZCL_PO_OPEN_QUANTITIES: ltc_open_quantities->round_trips
    SELECTs: in a loop 4, FOR ALL ENTRIES 2, pushdown 1
ZCL_PO_OPEN_QUANTITIES: ltc_open_quantities->empty_table_trap
ZCL_PO_SOURCE_DB: ltc_po_source_db->reads_items_with_supplier
ZCL_PO_SOURCE_DB: ltc_po_source_db->unknown_order_is_empty
ZCL_PO_SOURCE_DB: ltc_po_source_db->reads_agreed_price
ZCL_PO_SOURCE_DB: ltc_po_source_db->missing_price_raises
ZCL_PO_SOURCE_DB: ltc_po_source_db->checker_end_to_end
ZCL_SQL_RULES: ltc_sql_rules->empty_result_keeps_or_clears
ZCL_SQL_RULES: ltc_sql_rules->duplicate_key_on_insert
ZCL_SQL_RULES: ltc_sql_rules->update_set_counts_rows
ZCL_SQL_RULES: ltc_sql_rules->up_to_with_order_by
ZCL_SQL_RULES: ltc_sql_rules->outer_join_and_coalesce
ZCL_SQL_RULES: ltc_sql_rules->exists_subquery
ZCL_SQL_RULES: ltc_sql_rules->modify_inserts_or_updates
ABAP Unit (abaplint transpiler 2.15.6, SQLite): 15 tests, 0 failed
abaplint (ABAP Cloud, main objects): abaplint: 0 issue(s) found, 11 file(s) analyzed
abaplint (ABAP 7.57, syntax-only objects): abaplint: 0 issue(s) found, 4 file(s) analyzed
```

✅ *Verified: syntax-checked with abaplint (ABAP 7.57, and ABAP Cloud for the main objects), unit tests run with the abaplint transpiler on SQLite (details at the end).*

- **The interface pays off now.** Chapter 17 tested the checker with a hand-written double. Here the same checker runs on real SQL in `checker_end_to_end`, and nothing in the checker changed.
- **`CL_OSQL_TEST_ENVIRONMENT` redirects ABAP SQL to doubles** of the listed tables, so tests never touch real data:
  - `create( )` once in `class_setup`
  - `clear_doubles( )` in `setup`
  - `insert_test_data( )` for each test's rows
  - `destroy( )` in `class_teardown`

  Reads and writes are redirected, and CDS access control is off during the test. Key fields need valid test data.
- **On a real system, read released CDS views (chapter 19)** rather than tables, so the source keeps working when SAP changes the tables underneath.

## 18.9 A Python linter for ABAP SQL

It checks an ECC report and the class from 18.4, saved as `abap/zcl_po_open_quantities.clas.abap` next to the script:

```python
# abap_sql_lint.py: find the ABAP SQL patterns that cost performance or give wrong results
import re
from dataclasses import dataclass

@dataclass
class Finding:
    line: int
    rule: str
    text: str

def statements(source: str):
    """Split ABAP source into (first line number, statement) pairs; comments removed."""
    out, buf, start, quote = [], "", None, None
    for no, raw in enumerate(source.splitlines(), 1):
        if raw.lstrip().startswith("*"):
            continue
        for ch in raw:
            if quote:
                quote = None if ch == quote else quote
            elif ch in "'`|":
                quote = ch
            elif ch == '"':
                break                                  # rest of the line is a comment
            elif ch == ".":
                if buf.strip():
                    out.append((start, " ".join(buf.split())))
                buf, start = "", None
                continue
            if start is None and not ch.isspace():
                start = no
            buf += ch
        buf += " "
    return out

LOOPS = {"LOOP": "ENDLOOP", "DO": "ENDDO", "WHILE": "ENDWHILE"}

def lint(source: str) -> list[Finding]:
    found, open_loops, guarded = [], [], set()
    for no, stmt in statements(source):
        up = stmt.upper()
        word = up.split(" ")[0]
        if word in LOOPS:
            open_loops.append(LOOPS[word])
        elif word in LOOPS.values() or word == "ENDSELECT":
            if open_loops:
                open_loops.pop()
        m = re.match(r"(IF|CHECK|ELSEIF)\s+(NOT\s+)?(@?[\w\-]+)\s+IS\s+(NOT\s+)?INITIAL", up)
        if m:
            guarded.add(m.group(3).lstrip("@"))        # an emptiness check before FOR ALL ENTRIES
        if not re.match(r"(WITH\s+\+\w+\s+AS\s+\(\s*)?SELECT\b", up):
            continue
        if open_loops:
            found.append(Finding(no, "SQL01", "SELECT inside a loop: one round trip per pass; "
                                              "read all rows before the loop or join"))
        if re.match(r"SELECT\s+(SINGLE\s+)?\*", up):
            found.append(Finding(no, "SQL02", "SELECT *: name the columns you need"))
        if " WHERE " not in up and "FROM @" not in up and not re.search(r"SELECT\s+(SINGLE\s+)?(COUNT|SUM|MAX|MIN|AVG)\(", up):
            found.append(Finding(no, "SQL03", "no WHERE clause: reads the whole table"))
        fae = re.search(r"FOR ALL ENTRIES IN @?([\w\-]+)", up)
        if fae and fae.group(1) not in guarded:
            found.append(Finding(no, "SQL04", f"FOR ALL ENTRIES without an emptiness check on {fae.group(1).lower()}: "
                                              "an empty table selects every row"))
        if " UP TO " in up and " ORDER BY " not in up:
            found.append(Finding(no, "SQL05", "UP TO n ROWS without ORDER BY: which rows you get is not defined"))
        is_loop = not re.search(r"SELECT\s+SINGLE|INTO\s+(CORRESPONDING\s+FIELDS\s+OF\s+)?TABLE|APPENDING", up) \
            and not re.search(r"SELECT\s+(COUNT|SUM|MAX|MIN|AVG)\([^)]*\)\s+(AS\s+\w+\s+)?FROM", up)
        if is_loop:
            found.append(Finding(no, "SQL06", "SELECT ... ENDSELECT fetches row by row: use INTO TABLE"))
            open_loops.append("ENDSELECT")
        target = re.search(r"\bINTO\s+(?:CORRESPONDING\s+FIELDS\s+OF\s+)?(?:TABLE\s+)?(\S+)", up)
        if (target and not target.group(1).startswith(("@", "("))) or re.search(r"\bWHERE\s+\w+\s*=\s*(?!@|')[a-z_]\w*-", stmt):
            found.append(Finding(no, "SQL07", "host variables without @: old syntax, no strict mode"))
    return found

ECC_REPORT = """\
REPORT zmm_open_po.
SELECT * FROM ekko INTO TABLE lt_ekko WHERE bsart = 'NB'.
LOOP AT lt_ekko INTO ls_ekko.
  SELECT SINGLE name1 FROM lfa1 INTO lv_name WHERE lifnr = ls_ekko-lifnr.
ENDLOOP.
SELECT ebeln, ebelp, menge FROM ekpo
  FOR ALL ENTRIES IN @lt_ekko
  WHERE ebeln = @lt_ekko-ebeln
  INTO TABLE @DATA(lt_ekpo).
SELECT ebeln FROM ekpo WHERE loekz = @space INTO @DATA(lv_ebeln).
  WRITE / lv_ebeln.
ENDSELECT.
SELECT matnr FROM mara INTO TABLE @DATA(lt_mara) UP TO 10 ROWS.
"""

if __name__ == "__main__":
    for title, source in [("ECC report", ECC_REPORT),
                          ("zcl_po_open_quantities", open("abap/zcl_po_open_quantities.clas.abap").read())]:
        findings = lint(source)
        print(f"{title}: {len(findings)} findings")
        for f in findings:
            print(f"  line {f.line:>2} {f.rule} {f.text}")
```

```output
ECC report: 8 findings
  line  2 SQL02 SELECT *: name the columns you need
  line  2 SQL07 host variables without @: old syntax, no strict mode
  line  4 SQL01 SELECT inside a loop: one round trip per pass; read all rows before the loop or join
  line  4 SQL07 host variables without @: old syntax, no strict mode
  line  6 SQL04 FOR ALL ENTRIES without an emptiness check on lt_ekko: an empty table selects every row
  line 10 SQL06 SELECT ... ENDSELECT fetches row by row: use INTO TABLE
  line 13 SQL03 no WHERE clause: reads the whole table
  line 13 SQL05 UP TO n ROWS without ORDER BY: which rows you get is not defined
zcl_po_open_quantities: 1 findings
  line 37 SQL01 SELECT inside a loop: one round trip per pass; read all rows before the loop or join
```

✅ *Verified: run with Python 3.12 (details at the end).*

- **On this chapter's own class it flags exactly one statement:** the deliberate `SELECT` inside a loop. The guarded `FOR ALL ENTRIES` and the pushdown version pass.
- **Rules come from SAP's material:**
  - the five performance rules (SQL01 to SQL03)
  - the FAE caution in the keyword documentation and ATC's `FUNCTIONAL_DB_ADDITION` (SQL04)
  - `UP TO` without `ORDER BY` returning arbitrary rows (SQL05)
  - `ENDSELECT` loops (SQL06)
  - strict mode (SQL07)
- **Limits:**
  - one source at a time; dynamic SQL and logic spread over includes are not seen
  - any emptiness check counts as a guard, even if it doesn't protect that statement
  - ATC and the SQL Monitor remain the tools that decide; this gives a quick worklist, for a reviewer or an AI agent

> [!WARNING]
> **⚠️ Pitfalls when moving from Open SQL**
> - **`FOR ALL ENTRIES` with an empty table reads everything.** Check the table first, or join with it instead.
> - **`SELECT SINGLE` without the full key** gives any row; `UP TO 1 ROWS` without `ORDER BY` gives any rows.
> - **`INTO TABLE @DATA(...)` has an empty key.** Key reads on it are linear, and `SORT` without `BY` does nothing.
> - **Outer joins return null.** Without `coalesce( )`, arithmetic on those columns returns null too.
> - **`ACCEPTING DUPLICATE KEYS` doesn't update.** It skips rows silently; use `MODIFY` for insert-or-update.
> - **abaplint doesn't check SQLScript,** so only HANA finds errors in an AMDP body.

## 18.10 In production

| Concern | Practice |
|---|---|
| Reads | One statement per business question: joins, aggregates and `WHERE` in the database; columns named |
| Lists of keys | Join with the internal table; if FAE stays, always behind an emptiness check |
| Writes | Mass `INSERT`/`UPDATE`/`MODIFY` from tables; check `sy-subrc` and `sy-dbcnt`; one commit per business transaction |
| Reuse | Repeated joins and calculations become CDS views (chapter 19) |
| Testing | `CL_OSQL_TEST_ENVIRONMENT` for ABAP SQL, `CL_CDS_TEST_ENVIRONMENT` for CDS; never real tables in unit tests |
| Monitoring | SQL Monitor in production, ST05 for one process, ATC's database checks in the pipeline |

## 18.11 Added by Claude, not from the sources

- **Count round trips before optimizing.** The SQL trace's statement summary shows identical statements repeated in a loop. That's usually the cheapest big win, before indexes or AMDP.
- **Keep the old and new versions side by side in tests,** as 18.4 does, while rewriting a slow report. Identical results are the safety net for every refactoring step.
- **Push down filters, not presentation.** Formatting, texts for the user interface and sorting for display usually belong in the UI layer; SAP's own rules say to sort in ABAP when the same data is needed in several orders.
- **Watch `COUNT` and `SUM` targets after the move to S/4HANA.** Results that fit in 4-byte integers on small test data can overflow on production volumes, so `INT8` and packed types are the safe choice.

## 18.12 Interview corner

**What interviewers listen for:** code-to-data thinking, the FAE trap, null semantics, strict mode, and knowing when AMDP is justified.

### 🟢 Basic

<details class="qa"><summary>What is code pushdown?</summary>

- Moving data-intensive work (filtering, joins, aggregation, calculations) from the application server into SAP HANA.
- First choice: ABAP SQL joins and expressions, then CDS views, and AMDP only when those can't do it.
- *Stronger answer:* it cuts round trips and data volume, the second and third of SAP's five performance rules.

</details>

<details class="qa"><summary>What's different in ABAP SQL compared with Open SQL?</summary>

- Commas between columns, `@` in front of ABAP data, `INTO` at the end, inline declarations, SQL expressions.
- Using a new feature switches the statement to strict mode: warnings become errors and old forms are refused.
- *Stronger answer:* `INTO TABLE @DATA(...)` gives a standard table with an empty key, so declare the table yourself for key access.

</details>

### 🟡 Intermediate

<details class="qa"><summary>What's the risk with FOR ALL ENTRIES and what do you use instead?</summary>

- With an empty internal table, the `WHERE` is ignored and all rows are read; duplicates are removed over whole rows.
- No `GROUP BY`, no expressions, only `ORDER BY PRIMARY KEY`.
- Instead: `INNER JOIN @itab` (7.52), or a join with the source table in one statement.
- *Stronger answer:* FAE can stay in the table buffer where a join can't, so for buffered tables it may still win; measure.

</details>

<details class="qa"><summary>How do you unit-test a class that reads the database?</summary>

- Put the database access behind an interface, so the logic can be tested with a double.
- Test the SQL itself with `CL_OSQL_TEST_ENVIRONMENT`: create in `class_setup`, clear in `setup`, insert test rows, destroy in `class_teardown`.
- *Stronger answer:* CDS views get `CL_CDS_TEST_ENVIRONMENT`; tests never depend on data in the system.

</details>

### 🔴 Senior

<details class="qa"><summary>A report takes 40 minutes after the move to S/4HANA. How do you approach it?</summary>

- Measure first: ST05 for the run, SQL Monitor for production patterns, ATC's database checks for the code.
- Typical finds: `SELECT` in loops, FAE on large tables, reads through compatibility views (chapter 16), missing `ORDER BY` after the database change.
- Rewrite as joins and aggregates, keeping old and new versions in a test that compares results; move reusable parts to CDS.
- *Stronger answer:* AMDP only if a HANA function or a large calculation needs it, read-only and client-safe if it must run in ABAP Cloud.

</details>

> [!TIP]
> **🧩 Design question:** A nightly job reads 2 million purchase order items, joins prices from a contract table, flags items more than 5% above contract, and writes the flags to a log table. Design it for S/4HANA: which parts run in the database, how the writes are done, how you test it without real data, and when you'd consider AMDP.

## Cheat sheet

```abap
SELECT FROM zpo_item AS i                                 " FROM first (7.50)
  INNER JOIN zpo_header AS h ON h~po_number = i~po_number
  FIELDS h~supplier, COUNT(*) AS items, SUM( i~quantity ) AS quantity
  WHERE h~status = 'R' AND i~delivery <= @due              " @ for ABAP data
  GROUP BY h~supplier
  HAVING SUM( i~quantity ) > 0
  ORDER BY h~supplier
  INTO TABLE @DATA(per_supplier).                         " standard table, empty key

SELECT SINGLE price FROM zpo_price                         " full key, or UP TO 1 ROWS + ORDER BY
  WHERE material = @material AND supplier = @supplier
  INTO @DATA(price).
IF sy-subrc <> 0.                                          " 4: nothing found, target unchanged
  RETURN.
ENDIF.

IF orders IS NOT INITIAL.                                  " never FOR ALL ENTRIES on an empty table
  SELECT po_number, po_item FROM zpo_item
    FOR ALL ENTRIES IN @orders WHERE po_number = @orders-po_number
    INTO TABLE @DATA(items).
ENDIF.

UPDATE zpo_price SET price = price + @increase WHERE material = @material.   " sy-dbcnt = rows changed
MODIFY zpo_price FROM TABLE @prices.                       " insert or update by key
```

## Recap

- Push work to the database: joins, `WHERE`, aggregates and expressions in one statement instead of loops.
- ABAP SQL's strict mode is switched on by the statement; commas, `@` and `INTO` last are the new normal.
- FAE needs an emptiness check, or a join with the internal table instead.
- `sy-subrc`, `sy-dbcnt`, null values and duplicate keys behave in specific ways; tests pin them down.
- AMDP is the last resort: HANA only, SQLScript unchecked by ABAP tools, classic ABAP unless read-only and client-safe.

## Practice

1. Add the order value per supplier to `pushdown` with `SUM( i~net_price * i~quantity )`, and say why the local test runtime can't run it while abaplint accepts it.
2. Rewrite `for_all_entries` as one statement with `INNER JOIN @orders`, and check with `abap_sql_lint.py` that it's clean.
3. Add a rule to `abap_sql_lint.py` that flags `SELECT SINGLE` statements whose `WHERE` doesn't use `=` for every condition.
4. Write a test in `zcl_sql_rules` that shows `INTO` a structure inside a `SELECT ... ENDSELECT` loop, and count its round trips with the trace stand-in.

## How this chapter was checked

- **Read in full on 20 Dec 2026:**
  - ABAP keyword documentation (Standard ABAP):
    - ABAP SQL overview, syntax check modes and the 7.40 SP05 and SP08 strict modes, host expressions
    - `SELECT`, `SELECT SINGLE`, `INTO` targets, `UP TO`/`OFFSET`
    - arithmetic expressions, numeric functions, aggregate functions, window expressions
    - joins, `WITH`, `FOR ALL ENTRIES`, internal tables as data sources
    - `INSERT` (incl. `FROM TABLE`), `UPDATE` and `SET` expressions, table buffering
    - AMDP methods, procedure implementations and the AMDP guideline
    - *ABAP SQL - Performance Notes*, *ABAP and SAP HANA*
    - release news 7.50, 7.51, 7.52, 7.54
  - SAP Help (ABAP Platform 2025 FPS02):
    - *SQL Performance Monitoring*, *SQL Monitor*
    - *ABAP Test Cockpit and Code Inspector in Context of HANA Migration*
    - *Performance Trace Overview*, *SQL Trace Analysis*
    - the ABAP SQL Test Double Framework (ADT for VS Code guide)
  - GitHub, SAP's ABAP cheat sheets: ABAP SQL (Nov 2026), AMDP (Sep 2026)
  - SAP Learning, S4D400 *Implementing Basic SELECT Statements*
- **Read partly:**
  - the performance cheat sheet (database section)
  - the unit test cheat sheet (SQL test double part)
  - S4D400 *Investigating a Table Definition*
- **Not read:**
  - keyword documentation pages for `CASE`, `CAST`, `COALESCE`, string and date functions, `GROUP BY`, `MODIFY`, `DELETE`, LUW and the ABAP Cloud language version
  - release news 7.53 and 7.55 to 8.16
  - SAP Community posts and the ADT ABAP Profiler (reading budget)
- **Run:**
  - `abap_sql_lint.py` with Python 3.12, output as shown
  - all ABAP, including the cheat sheet, syntax-checked with abaplint 2.120.149 at ABAP 7.57, with no findings; the main objects also at ABAP Cloud
  - 15 ABAP Unit tests run with the abaplint transpiler 2.15.6 on an in-memory SQLite database (`@abaplint/database-sqlite` 2.14.35), all passed
  - the report in 18.2, run the same way on 23 Dec 2026; its last five lines were added then, to print what it read
- **Ran on SQLite:**
  - the old Open SQL form, `FROM` first with `FIELDS`, `FINAL` and a host expression (18.2)
  - joins with `GROUP BY`, `COUNT` and `SUM`
  - `LEFT OUTER JOIN` with `coalesce`, `EXISTS`
  - `FOR ALL ENTRIES` (incl. the empty-table case)
  - `SELECT SINGLE`, `UP TO` with `ORDER BY`
  - `INSERT` with duplicates, `UPDATE ... SET`, `MODIFY`
- **Syntax-checked, but not run as ABAP,** because the transpiler's supported subset excludes them:
  - `CASE`, `CAST`, `WITH`, window functions, arithmetic inside aggregates, joins with internal tables
  - AMDP, whose SQLScript no tool here checks
- **The rows in 18.3** come from SQLite, where the three statements ran as plain SQL on 23 Dec 2026:
  - a script changed only the notation: `~` became `.`, `DESCENDING` became `DESC`, the `+` of `+late` was dropped, `@today` became a parameter, and `INTO` was left out
  - the internal table became a small database table
  - the data: 18.4's orders and items, with net prices of 4.70, 38.00, 1,200.00, 6.45, 6.45 and 9.00
  - the rows match a calculation without SQL
- **Not run on SAP HANA or an SAP system.** SQLite stands in for the database, and the row counts and results are SAP-independent.
- **Stand-ins of my own:**
  - `CL_OSQL_TEST_ENVIRONMENT` (a version that writes the local test tables)
  - `CL_ABAP_UNIT_ASSERT`, `CX_SY_OPEN_SQL_DB`
  - a `SELECT` counter in place of the SQL trace

  The real method names were confirmed on SAP's test double page.
- **Differences in SAP's material, handled above:**
  - FAE is "considered deprecated" in the cheat sheets, while the keyword documentation and ATC treat it as normal and note its buffer advantage
  - the S4D400 lesson says ABAP supports only HANA from 7.53, while the keyword documentation calls HANA one possible database
  - feature pages quote strict-mode releases 7.6x to 7.9x that are not on-premise releases; this chapter uses the release news

## Sources and further reading

**ABAP keyword documentation (SAP Help)**
- *ABAP SQL - Performance Notes*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/abap-sql-performance-notes
- *ABAP and SAP HANA*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/abap-and-sap-hana
- *Syntax Check Modes*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/abap-sql-release-dependent-syntax-check-modes
- *SELECT, FOR ALL ENTRIES*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/select-for-all-entries
- *SELECT, FROM @itab*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/select-from-itab
- *Window Expressions*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/sql-exp-sql-win
- *UPDATE, SET*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/update-writable-obj-set-expression
- *AMDP*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/abap-managed-database-procedures-amdp

**SAP Help, tools and testing**
- *SQL Monitor*: https://help.sap.com/docs/ABAP_PLATFORM_NEW/a24970c68fcf4770a64bf9a78e3719e2/f1be2e59f44d448180703d6a497ec1e2.html
- *SQL Trace Analysis*: https://help.sap.com/docs/ABAP_PLATFORM_NEW/ba879a6e2ea04d9bb94c7ccd7cdac446/d1801f89454211d189710000e8322d00.html
- *ABAP Test Cockpit and Code Inspector in Context of HANA Migration*: https://help.sap.com/docs/ABAP_PLATFORM_NEW/a24970c68fcf4770a64bf9a78e3719e2/2b99ce231e7e45e6a365608d63424336.html
- *ABAP SQL Test Double Framework*: https://help.sap.com/docs/abap-cloud/abap-development-tools-for-visual-studio-code/abap-sql-test-double-framework

**GitHub**
- ABAP cheat sheet, ABAP SQL: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/03_ABAP_SQL.md
- ABAP cheat sheet, AMDP: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/12_AMDP.md

Previous: [Modern ABAP syntax and object-oriented ABAP](modern-abap-syntax-oo.md) · Next: [CDS views](cds-views.md)
