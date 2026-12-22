# What changed since ECC

*An ECC ABAP developer's map of S/4HANA: the database, the data models, field lengths, the Business Partner, ABAP releases and language versions, and the tools for the move. Each change comes with before-and-after ABAP, syntax-checked, and Python tools that find affected code and its released successors. Chapter 3 covers clean core and SAP's migration agents; this chapter covers what your code runs into.*

## 16.1 The changes in five bullets

- **One database: SAP HANA.**
  - Native SQL written for another database breaks.
  - Pool and cluster tables are gone.
  - A `SELECT` without `ORDER BY` returns rows in no guaranteed order, which silently breaks `BINARY SEARCH` code (16.5).
- **Simpler data models:**
  - material documents live in `MATDOC`, and finance line items in `ACDOCA`
  - `VBUK` and `VBUP` are eliminated
  - pricing results moved to `PRCD_ELEMENTS`
  - many old names still answer reads through **compatibility views** (CDS views), but they're slower, and writes to them can silently do nothing
- **Longer fields.** The material number can be 40 characters instead of 18, and currency amounts 23 digits. Both are off by default but switchable, and amounts can't be switched back.
- **Business Partner first.** Customers and suppliers are maintained as Business Partners, and customer/vendor integration (CVI) keeps the customer and vendor tables in step.
- **Two ways to build.** In S/4HANA and the private edition, classic ABAP stays, and from release 2022 (ABAP 7.57) ABAP Cloud sits beside it. The public edition and the BTP ABAP environment are ABAP Cloud only. Chapters 17 to 20 teach the modern parts.

```mermaid
flowchart LR
    E["ECC custom code"] --> S["Pre-scan (16.4)<br/>+ ATC S/4HANA<br/>readiness check"]
    S --> M["Must fix:<br/>removed tables, writes,<br/>field lengths, HANA order"]
    S --> R["Review:<br/>compatibility views,<br/>performance"]
    M --> C["Runs on S/4HANA<br/>(classic ABAP)"]
    R --> C
    C --> N["New code: ABAP Cloud,<br/>released successors (16.6)"]
```

## 16.2 Releases, language versions and tools

**ABAP release to product** (SAP's ABAP release news; SAP's own mapping page is internal):

| ABAP release | Kernel | Product |
|---|---|---|
| 7.40 SP02 | 740 | Inline declarations, constructor expressions (`NEW`, `VALUE`, `CONV`, `COND`...), table expressions |
| 7.40 SP05 | 741 | First ABAP CDS |
| 7.50 | 745 | S/4HANA 1511; Unicode only |
| 7.53 | 773 | S/4HANA 1809 ("ABAP Platform" from here) |
| 7.54 | 777 | S/4HANA 1909 |
| 7.57 | 789 | S/4HANA 2022: ABAP Cloud also on premise and in the private edition |
| 7.58 | 793 | S/4HANA 2023 |
| 8.16 | 916 | S/4HANA and the private edition 2025 |
| 9.16 | 916 | S/4HANA Cloud Public Edition and BTP ABAP environment 2508 |

- **Which release you're on matters.** Chapters 17 to 20 show syntax that some of these releases don't have yet. Check the release news for each feature.

**Every program has an ABAP language version** (keyword documentation):

| Version | ID | Means |
|---|---|---|
| Standard ABAP | `X` | Classic ABAP, the full language, any repository object |
| ABAP for Cloud Development | `5` | ABAP Cloud: restricted language, released APIs only, strictest ABAP SQL checks, client isolation, code in methods |
| ABAP for Key Users | `2` | Key user extensions inside SAP's extension options |

**Tools:**
- **ADT (Eclipse)** is SAP's IDE for ABAP Cloud, CDS, AMDP and RAP. CDS sources can't be edited in SAP GUI.
- **ABAP development tools for VS Code** are also listed by SAP for ABAP Cloud: ATC, ABAP Unit, CDS, RAP, plus optional Joule ABAP AI and MCP-based agent tools, some of which need an extra licence.
- **SAP GUI** stays for classic ABAP.

## 16.3 The data model changes, before and after

*Every ABAP block in this chapter is syntax-checked with abaplint 2.120.149: ABAP 7.57 for classic code, ABAP Cloud where marked. abaplint has no SAP dictionary, so it doesn't prove that a table or field exists. Those names come from SAP's pages listed at the end. The blocks with output also ran in the abaplint transpiler, on small stand-in tables. Nothing ran on an SAP system.*

**Inventory management:**
- `MATDOC` holds material document header and item data, insert-only, and replaces `MKPF` and `MSEG`.
- Stock tables such as `MARC` and `MARD` keep master data only. Their stock quantities are calculated on the fly by proxy CDS views (for `MARD`: `NSDM_V_MARD`).

```abap
" ECC code, still running on S/4HANA: the read is redirected to MATDOC by a compatibility view
SELECT mblnr, mjahr, zeile, matnr, menge FROM mseg
  WHERE werks = @p_werks
  INTO TABLE @DATA(lt_moves).

" Compiles and runs, but changes nothing: SAP Note 2206980 (as quoted by SAP on SAP Community)
" calls such writes "without any effect" and says to remove them
UPDATE mseg SET sgtxt = 'checked' WHERE mblnr = @p_mblnr AND mjahr = @p_mjahr.

" Read the text back: the change is not there
SELECT SINGLE sgtxt FROM mseg WHERE mblnr = @p_mblnr AND mjahr = @p_mjahr INTO @DATA(lv_text).
WRITE: / |items read: { lines( lt_moves ) }|,
       / |item text after the UPDATE: { lv_text }|.
```

```output
items read: 4
item text after the UPDATE: goods receipt
```

✅ *Verified: run in the abaplint transpiler 2.15.6 on stand-in tables with made-up rows. The stand-in sends reads of `MSEG` to a view on `MATDOC` and writes to the old table, as SAP documents it (details at the end).*

- **Writes:** the SAP note quoted on SAP's blog (Note 2206980, July 2017) says writes on `MKPF`, `MSEG` and the stock-quantity fields "shall be removed". Writes to master-data fields of the stock tables still work. Customer fields appended to `MATDOC` are written through class `CL_NSDM_STOCK`.
- **Only ABAP SQL reads are redirected.** The ABAP keyword documentation lists what still uses the old table, whose content is usually no longer updated:
  - writes, native SQL (`EXEC SQL`, ADBC) and AMDP
  - DDIC and CDS views built on the table: your own DDIC view needs a replacement view of its own, and your own CDS view should read SAP's view directly
- **Warnings:** the syntax check warns about each access to such a table, and SAP plans to forbid the writes in a later release.
- **Custom fields:** a custom field on `MSEG` needs three things:
  - the `MSEG` append
  - the same field in a `MATDOC` include
  - an extension of the proxy view
- **Record types:** `MATDOC` also holds technical record types (`RECORD_TYPE`: `MDOC`, `MDOC_CP`, `MIG_DELTA`, `ARC_DELTA`, `AG_MDOC_CF`). Reading it directly means filtering them yourself.

**Sales:**
- `VBUK` and `VBUP` are eliminated. Their status fields moved to `VBAK`/`VBAP` (sales), `LIKP`/`LIPS` (deliveries) and `VBRK` (billing).
- The document category data element is now `VBTYPL` (CHAR4) instead of `VBTYP` (CHAR1).
- Pricing results moved from the old cluster table to `PRCD_ELEMENTS`, with longer fields.

```abap
" ECC: header goods movement status from the status table
SELECT SINGLE wbstk FROM vbuk WHERE vbeln = @lv_vbeln INTO @DATA(lv_status_ecc).
WRITE / |VBUK: sy-subrc { sy-subrc }, status "{ lv_status_ecc }"|.

" S/4HANA: the field now sits in the document header (VBAK-WBSTK)
SELECT SINGLE wbstk FROM vbak WHERE vbeln = @lv_vbeln INTO @DATA(lv_status).
WRITE / |VBAK: sy-subrc { sy-subrc }, status "{ lv_status }"|.

" Pricing results: PRCD_ELEMENTS instead of KONV, read only
SELECT kposn, kschl, kbetr, kwert FROM prcd_elements
  WHERE knumv = @lv_knumv
  ORDER BY kposn, kschl
  INTO TABLE @DATA(lt_conditions).
LOOP AT lt_conditions INTO DATA(ls_condition).
  WRITE / |item { ls_condition-kposn } { ls_condition-kschl }: { ls_condition-kwert }|.
ENDLOOP.

" Document categories: SAP's constants instead of one-character literals
LOOP AT lt_flow INTO DATA(ls_flow) WHERE vbtyp_n = if_sd_doc_category=>invoice.
  WRITE / |invoice { ls_flow-vbeln }|.
ENDLOOP.
```

```output
VBUK: sy-subrc 4, status ""
VBAK: sy-subrc 0, status "C"
item 000010 KF00: 25.00
item 000010 PR00: 1200.00
item 000020 PR00: 400.00
invoice 0090000456
```

✅ *Verified: run in the abaplint transpiler on stand-in tables. The order dates from after the conversion, so `VBUK` has no row for it (details at the end).*

- **Stale data trap:** after conversion, `VBUK`/`VBUP` can still contain the old data while new orders no longer update them (SAP KBA 3563944). A report that still reads them won't fail: old documents show frozen statuses, and new ones show none.
- **`KONV` is kept only as a structure.** `V_KONV_CDS` is the read-only fallback, and SAP's cookbook to Note 2220005 covers the code changes.
- **`IF_SD_DOC_CATEGORY`** is named in SAP's SD cookbook (Note 2198647), as quoted on SAP Community. ATC also offers quick fixes for `VBTYP` code.
- **The sales index tables** (`VAKPA`, `VAPMA`, `VLKPA`, `VLPMA`, `VRKPA`, `VRPMA`) are no longer used.

**Finance:**
- `ACDOCA` (the universal journal) is the single line-item table for FI, asset accounting, CO, margin analysis and the material ledger.
- `BSEG` still exists, for source documents and open items, and `BKPF` is unchanged.
- Now contained in `ACDOCA`:
  - `FAGLFLEXA`/`FAGLFLEXT` (and the JV and FM equivalents)
  - the actuals of `COEP`/`COSS`/`COSP`; statistical and target data stay in those tables
  - `MLIT`
  - `ANEP`
- **Old names answer through compatibility views.** In SE16N, `COEP` shows the proxy object `V_COEP`, which reads `ACDOCA` and a few other tables.
- **These views have no end date, but SAP recommends reading the new tables.** One customer's extractor ran for more than 24 hours on them and had to be redesigned.
- `ACDOCA` has no primary key on the database.

**Business Partner:**
- Every customer and vendor must be a Business Partner before the conversion, and CVI updates the customer and vendor tables afterwards.
- IDocs and BAPIs that create customers or vendors without calling `CVI_EI_INBOUND_MAIN` can't be used any more; external callers use `RFC_CVI_EI_INBOUND_MAIN`.
- SAP Learning says calls to the old maintenance transactions are redirected, so such code doesn't necessarily break. Batch input recorded on old screens still needs testing.

**Material numbers with 40 characters:**

```abap
" ECC habit that breaks once 40-character material numbers are switched on
DATA lv_matnr_old TYPE c LENGTH 18.

" S/4HANA: type with the data element. BAPI structures keep the 18-character field and add
" a *_LONG field (SAP Note 2215852, as quoted on SAP Community): fill MATERIAL_LONG
DATA lv_matnr TYPE matnr.
DATA ls_item TYPE bapiekpo.
lv_matnr = 'PUMP-HOUSING-STAINLESS-DN80-PN16'.       " 32 characters
ls_item-material_long = lv_matnr.

lv_matnr_old = lv_matnr.                             " no error: the rest is cut off
WRITE: / |18 characters: { lv_matnr_old }|,
       / |MATERIAL_LONG: { ls_item-material_long }|.
```

```output
18 characters: PUMP-HOUSING-STAIN
MATERIAL_LONG: PUMP-HOUSING-STAINLESS-DN80-PN16
```

✅ *Verified: run in the abaplint transpiler, with `MATNR` and `BAPIEKPO` as stand-ins (details at the end).*

- **Switching it on:**
  - off by default after conversion and on new installs
  - activated per client in Customizing (*Activate extended fields*, or transaction `FLETS`), with the display format in `OMSL`
  - not easily reversible once longer numbers exist
- **What changes in the data:** the stored numbers don't. But anything that concatenates a material number into a longer key uses the 40-character length and needs converting.
- **Checks:** ATC's *Field Extension* check finds length conflicts. The pseudo comment `CI_FLDEXT_OK[note]` suppresses justified ones.
- **Amounts (AFLE):**
  - currency amounts of 9 to 22 digits grow to 23, and some CHAR, NUMC and DEC fields holding amounts grow too
  - off by default, and **can't be switched off** once on
  - SAP's quick fixes for both extensions only work while the extension is *not* active

## 16.4 Pre-scan your ECC code

ATC's S/4HANA readiness check is the authority. A pre-scan helps earlier: sizing the work, briefing a team, or giving an AI agent a worklist (chapter 3). Each rule below encodes one change from 16.3.

```python
# s4_prescan.py: a quick pre-scan of ECC ABAP source for the S/4HANA changes that most often affect custom code.
# A planning and triage tool; ATC's S/4HANA readiness check stays the authority. Run: python s4_prescan.py
import re
from dataclasses import dataclass

@dataclass
class Rule:
    id: str; pattern: str; severity: str; change: str; fix: str
WRITE = r"\b(INSERT|UPDATE|MODIFY|DELETE\s+FROM)\s+"
RULES = [
    Rule("MM-MATDOC-W", WRITE + r"(MKPF|MSEG)\b", "must fix", "writes on MKPF/MSEG are without any effect (SAP Note 2206980)",
         "remove them; post goods movements through an API"),
    Rule("MM-MATDOC-R", r"\bFROM\s+(MKPF|MSEG)\b", "review", "reads are redirected to MATDOC by compatibility views",
         "works, but check performance; new code reads MATDOC or a released CDS view"),
    Rule("SD-VBUK", r"\b(VBUK|VBUP)\b", "must fix", "VBUK/VBUP are no longer updated (old data may remain)",
         "read the status fields in VBAK/VBAP, LIKP/LIPS or VBRK"),
    Rule("SD-VBTYP", r"\bVBTYP\w*\s*(=|EQ|<>|NE)\s*'.'", "review", "document categories are CHAR4 now (VBTYPL)",
         "compare with the IF_SD_DOC_CATEGORY constants, not one-character literals"),
    Rule("SD-KONV", r"\bKONV\b", "must fix", "pricing results are in PRCD_ELEMENTS; KONV is a structure",
         "read PRCD_ELEMENTS (or V_KONV_CDS); no direct updates"),
    Rule("FI-TOTALS", r"\b(FAGLFLEXA|FAGLFLEXT|COEP|COSS|COSP)\b", "review",
         "actuals live in ACDOCA; the old names answer through compatibility views", "reads work; read ACDOCA or released views in new code"),
    Rule("BP-WRITE", WRITE + r"(KNA1|LFA1|KNB1|LFB1)\b", "must fix",
         "customers and suppliers are Business Partners, kept in sync by CVI", "maintain them through Business Partner APIs"),
    Rule("BP-TCODE", r"CALL\s+TRANSACTION\s+'(XD0[12]|XK0[12]|FD0[12]|FK0[12]|VD0[12]|MK0[12])'", "review",
         "customer/vendor maintenance moved to the Business Partner", "replace batch input with Business Partner APIs; retest"),
    Rule("FLE-MATNR", r"\b\w*MATNR\w*\s+TYPE\s+c\s+LENGTH\s+18\b|\bMATNR\w*\+\d+\(18\)", "must fix",
         "the material number can have 40 characters", "type with the data element MATNR; in BAPIs use the *_LONG fields"),
    Rule("HANA-SQL", r"\bEXEC\s+SQL\b", "review", "SAP HANA is the only database: database-specific native SQL can break",
         "use ABAP SQL, or AMDP for HANA-specific logic"),
]

def scan(name: str, source: str) -> list[tuple]:
    findings, lines = [], source.splitlines()
    for no, line in enumerate(lines, 1):
        code = line.split('"')[0]                                    # drop end-of-line comments
        if code.lstrip().startswith("*"): continue                   # full-line comments
        findings += [(name, no, r.severity, r.id, r.change, r.fix) for r in RULES if re.search(r.pattern, code, re.I)]
    # HANA: a SELECT ... INTO TABLE t without ORDER BY, then BINARY SEARCH or DELETE ADJACENT DUPLICATES on t,
    # with no SORT t in between
    text = "\n".join(l.split('"')[0] for l in lines)
    for m in re.finditer(r"SELECT\b(?:(?!\.\s).)*?INTO\s+TABLE\s+(@?\w+)((?:(?!\.\s).)*?)\.", text, re.I | re.S):
        table, stmt = m.group(1).lstrip("@"), m.group(0)
        if "@DATA(" in stmt.upper(): table = re.search(r"@DATA\((\w+)\)", stmt, re.I).group(1)
        if re.search(r"ORDER\s+BY", stmt, re.I): continue
        rest = text[m.end():]
        use = re.search(rf"(READ\s+TABLE\s+{table}\b[^.]*BINARY\s+SEARCH|DELETE\s+ADJACENT\s+DUPLICATES\s+FROM\s+{table}\b)", rest, re.I)
        if use and not re.search(rf"SORT\s+{table}\b", rest[:use.start()], re.I):
            findings.append((name, text[:m.start()].count("\n") + 1, "must fix", "HANA-ORDER",
                             f"{table} relies on the database's row order", "add ORDER BY, or SORT before searching"))
    return sorted(findings, key=lambda f: (f[0], f[1]))

ZMM_STOCK_MOVES = """REPORT zmm_stock_moves.
DATA: lt_mseg TYPE TABLE OF mseg,
      lv_matnr TYPE c LENGTH 18.
SELECT * FROM mseg INTO TABLE lt_mseg WHERE werks = p_werks.
READ TABLE lt_mseg INTO DATA(ls_mseg) WITH KEY mblnr = p_mblnr BINARY SEARCH.
UPDATE mseg SET sgtxt = 'checked' WHERE mblnr = p_mblnr.   " mark as reviewed
SELECT SINGLE gbstk FROM vbuk INTO @DATA(lv_status) WHERE vbeln = @p_vbeln.
"""
ZSD_MARGIN = """REPORT zsd_margin.
* G/L actuals, pricing, document flow, customer change
SELECT racct, hsl FROM faglflexa WHERE rbukrs = @p_bukrs ORDER BY PRIMARY KEY INTO TABLE @DATA(lt_gl).
SELECT knumv, kschl, kbetr FROM konv INTO TABLE @DATA(lt_cond) WHERE knumv = @lv_knumv.
LOOP AT lt_flow INTO DATA(ls_flow) WHERE vbtyp_n = 'M'.  ENDLOOP.
CALL TRANSACTION 'XD02' USING lt_bdc MODE 'N'.
EXEC SQL. SELECT COUNT(*) INTO :lv_n FROM ZLEGACY_LOG ENDEXEC.
"""
findings = scan("ZMM_STOCK_MOVES", ZMM_STOCK_MOVES) + scan("ZSD_MARGIN", ZSD_MARGIN)
for name, no, sev, rid, change, fix in findings:
    print(f"{name + ':' + str(no):19} {sev:8} {rid:11} {change}\n{'':40}-> {fix}")
print(f"{len(findings)} findings, {sum(f[2] == 'must fix' for f in findings)} must fix, in 2 programs")
```

```output
ZMM_STOCK_MOVES:3   must fix FLE-MATNR   the material number can have 40 characters
                                        -> type with the data element MATNR; in BAPIs use the *_LONG fields
ZMM_STOCK_MOVES:4   review   MM-MATDOC-R reads are redirected to MATDOC by compatibility views
                                        -> works, but check performance; new code reads MATDOC or a released CDS view
ZMM_STOCK_MOVES:4   must fix HANA-ORDER  lt_mseg relies on the database's row order
                                        -> add ORDER BY, or SORT before searching
ZMM_STOCK_MOVES:6   must fix MM-MATDOC-W writes on MKPF/MSEG are without any effect (SAP Note 2206980)
                                        -> remove them; post goods movements through an API
ZMM_STOCK_MOVES:7   must fix SD-VBUK     VBUK/VBUP are no longer updated (old data may remain)
                                        -> read the status fields in VBAK/VBAP, LIKP/LIPS or VBRK
ZSD_MARGIN:3        review   FI-TOTALS   actuals live in ACDOCA; the old names answer through compatibility views
                                        -> reads work; read ACDOCA or released views in new code
ZSD_MARGIN:4        must fix SD-KONV     pricing results are in PRCD_ELEMENTS; KONV is a structure
                                        -> read PRCD_ELEMENTS (or V_KONV_CDS); no direct updates
ZSD_MARGIN:5        review   SD-VBTYP    document categories are CHAR4 now (VBTYPL)
                                        -> compare with the IF_SD_DOC_CATEGORY constants, not one-character literals
ZSD_MARGIN:6        review   BP-TCODE    customer/vendor maintenance moved to the Business Partner
                                        -> replace batch input with Business Partner APIs; retest
ZSD_MARGIN:7        review   HANA-SQL    SAP HANA is the only database: database-specific native SQL can break
                                        -> use ABAP SQL, or AMDP for HANA-specific logic
10 findings, 5 must fix, in 2 programs
```

✅ *Verified: run with Python 3.12; output as shown (details at the end).*

- **Severity follows SAP's wording:**
  - removed tables, ineffective writes and field-length conflicts are *must fix*
  - reads through compatibility views and native SQL are *review*
- **The HANA order rule looks across statements:** a `SELECT ... INTO TABLE` without `ORDER BY`, then a `BINARY SEARCH` or `DELETE ADJACENT DUPLICATES` on the same table, with no `SORT` in between.
- **What it misses:**
  - SAP counts more than 430 simplification items affecting custom code (Feb 2026), and the full catalogue needs an SAP login
  - regular expressions miss dynamic SQL and logic spread over includes

  ATC with the Simplification Database stays mandatory.

## 16.5 Why ORDER BY matters now

```python
# implicit_order.py: why READ TABLE ... BINARY SEARCH after a SELECT without ORDER BY gives wrong results on SAP HANA.
# A binary search assumes sorted rows. Older databases often returned rows in primary-key order, which old code relied
# on; HANA returns them in whatever order is fastest. Run: python implicit_order.py
import bisect, random

keys = [f"49000{n:05d}" for n in range(1, 2001)]            # material document numbers in key order
old_db = list(keys)                                         # what many ECC programs happened to get
hana = list(keys); random.Random(42).shuffle(hana)          # no guaranteed order without ORDER BY

def binary_search(table, key):                              # what READ TABLE ... BINARY SEARCH does
    i = bisect.bisect_left(table, key)
    return i < len(table) and table[i] == key

probe = [keys[0], keys[777], keys[1500], keys[-1]]
print("key order, no ORDER BY:", [binary_search(old_db, k) for k in probe])
print("HANA, no ORDER BY      :", [binary_search(hana, k) for k in probe])
print("HANA, ORDER BY / SORT  :", [binary_search(sorted(hana), k) for k in probe])
misses = sum(not binary_search(hana, k) for k in keys)
print(f"unsorted: {misses} of {len(keys)} existing keys reported 'not found' - no error, just wrong")

def dedupe_adjacent(rows):                                  # DELETE ADJACENT DUPLICATES compares neighbours only
    return [r for i, r in enumerate(rows) if i == 0 or r != rows[i - 1]]
vendors = ["V101", "V103", "V101", "V105", "V103", "V101"]   # vendors from PO headers, database order
print("distinct vendors without SORT:", len(dedupe_adjacent(vendors)), "| with SORT:", len(dedupe_adjacent(sorted(vendors))))
```

```output
key order, no ORDER BY: [True, True, True, True]
HANA, no ORDER BY      : [False, False, False, False]
HANA, ORDER BY / SORT  : [True, True, True, True]
unsorted: 1997 of 2000 existing keys reported 'not found' - no error, just wrong
distinct vendors without SORT: 6 | with SORT: 3
```

✅ *Verified: run with Python 3.12; output as shown (details at the end).*

- **No error, just wrong answers.** A binary search on unsorted rows misses rows that exist, and `DELETE ADJACENT DUPLICATES` compares only neighbours. Both are on SAP's list of HANA-related findings.
- **Fix it in ECC already:** SAP's transferable quick fixes (Aug 2026) can add the missing `ORDER BY` on the ECC system before the conversion.

```abap
SELECT mblnr, mjahr, zeile, matnr FROM mseg
  WHERE werks = @p_werks
  ORDER BY mblnr, mjahr, zeile                       " the fix: now the order is guaranteed
  INTO TABLE @DATA(lt_moves).
READ TABLE lt_moves INTO DATA(ls_move) WITH KEY mblnr = p_mblnr BINARY SEARCH.
WRITE / |sy-subrc { sy-subrc }: document { ls_move-mblnr }, item { ls_move-zeile }, { ls_move-matnr }|.
```

```output
sy-subrc 0: document 4900000103, item 0001, P-300
```

✅ *Verified: run in the abaplint transpiler on a stand-in `MSEG` whose rows are stored out of order. Without the `ORDER BY` line, the same read returned `sy-subrc` 8 for this document (details at the end).*

## 16.6 Finding released successors

New code, and code moving towards clean core (chapter 3), uses the **released successor** of each classic object. SAP publishes them in its Cloudification Repository on GitHub (`SAP/abap-atc-cr-cv-s4hc`, last updated 17 Dec 2026), which ATC also reads.

```python
# released_successors.py: look up the released successor of each classic object an ECC program uses, in SAP's
# Cloudification Repository (github.com/SAP/abap-atc-cr-cv-s4hc). Run: python released_successors.py
import json, re

# Entries copied from objectReleaseInfoLatest.json (SAP Cloud ERP list, 37,030 entries, read 20 Dec 2026).
# For a real run, load the whole file from the repository instead of this extract.
EXTRACT = json.loads("""{"formatVersion": "1", "objectReleaseInfo": [
{"tadirObject":"TABL","tadirObjName":"KNA1","objectType":"TABL","objectKey":"KNA1","softwareComponent":"SAPSCORE","applicationComponent":"LO-MD-BP-CM-2CL","state":"notToBeReleased","successorClassification":"oneObject","successors":[{"tadirObject":"DDLS","tadirObjName":"I_CUSTOMER","objectType":"CDS_STOB","objectKey":"I_CUSTOMER"}]},
{"tadirObject":"TABL","tadirObjName":"MARA","objectType":"TABL","objectKey":"MARA","softwareComponent":"SAPSCORE","applicationComponent":"LO-MD-MM-2CL","state":"notToBeReleased","successorClassification":"multipleObjects","successors":[{"tadirObject":"DDLS","tadirObjName":"I_PRODUCT","objectType":"CDS_STOB","objectKey":"I_PRODUCT"},{"tadirObject":"DDLS","tadirObjName":"I_PRODUCTPROCUREMENT","objectType":"CDS_STOB","objectKey":"I_PRODUCTPROCUREMENT"},{"tadirObject":"DDLS","tadirObjName":"I_PRODUCTQM","objectType":"CDS_STOB","objectKey":"I_PRODUCTQM"},{"tadirObject":"DDLS","tadirObjName":"I_PRODUCTSALES","objectType":"CDS_STOB","objectKey":"I_PRODUCTSALES"},{"tadirObject":"DDLS","tadirObjName":"I_PRODUCTSTORAGE_2","objectType":"CDS_STOB","objectKey":"I_PRODUCTSTORAGE_2"}]},
{"tadirObject":"TABL","tadirObjName":"MSEG","objectType":"TABL","objectKey":"MSEG","softwareComponent":"SAPSCORE","applicationComponent":"MM-IM-GF-2CL","state":"notToBeReleased","successorClassification":"oneObject","successors":[{"tadirObject":"DDLS","tadirObjName":"I_MATERIALDOCUMENTITEM_2","objectType":"CDS_STOB","objectKey":"I_MATERIALDOCUMENTITEM_2"}]},
{"tadirObject":"TABL","tadirObjName":"KONV","objectType":"TABL","objectKey":"KONV","softwareComponent":"SAPSCORE","applicationComponent":"SD-BF-PR-2CL","state":"notToBeReleased"},
{"tadirObject":"FUGR","tadirObjName":"2012","objectType":"FUNC","objectKey":"BAPI_PO_CREATE1","softwareComponent":"SAPSCORE","applicationComponent":"MM-PUR-PO-2CL","state":"notToBeReleased","successorClassification":"oneObject","successors":[{"tadirObject":"BDEF","tadirObjName":"I_PURCHASEORDERTP_2","objectType":"BDEF","objectKey":"I_PURCHASEORDERTP_2"}]},
{"tadirObject":"FUGR","tadirObjName":"SNR3","objectType":"FUNC","objectKey":"NUMBER_GET_NEXT","softwareComponent":"SAP_BASIS","applicationComponent":"BC-SRV-NUM","state":"notToBeReleased","successorClassification":"oneObject","successors":[{"tadirObject":"CLAS","tadirObjName":"CL_NUMBERRANGE_RUNTIME","objectType":"CLAS","objectKey":"CL_NUMBERRANGE_RUNTIME"}]},
{"tadirObject":"FUGR","tadirObjName":"BAPT","objectType":"FUNC","objectKey":"BAPI_TRANSACTION_COMMIT","softwareComponent":"SAP_BASIS","applicationComponent":"BC-MID-API","state":"released","successorClassification":""}
]}""")
index = {(e["objectType"], e["objectKey"]): e for e in EXTRACT["objectReleaseInfo"]}

ECC_CODE = """
SELECT kunnr, name1, land1 FROM kna1 WHERE land1 = 'DE' INTO TABLE @DATA(lt_customers).
SELECT SINGLE * FROM mara WHERE matnr = @lv_matnr INTO @DATA(ls_material).
SELECT mblnr, zeile, menge FROM mseg WHERE werks = @p_werks INTO TABLE @DATA(lt_moves).
SELECT kschl, kbetr FROM konv WHERE knumv = @lv_knumv INTO TABLE @DATA(lt_conditions).
CALL FUNCTION 'NUMBER_GET_NEXT' EXPORTING nr_range_nr = '01' object = 'ZPOREQ' IMPORTING number = lv_number.
CALL FUNCTION 'BAPI_PO_CREATE1' EXPORTING poheader = ls_header TABLES return = lt_return poitem = lt_items.
CALL FUNCTION 'BAPI_TRANSACTION_COMMIT' EXPORTING wait = abap_true.
SELECT * FROM zpo_log INTO TABLE @DATA(lt_log).
"""
used = [("TABL", t.upper()) for t in re.findall(r"\bFROM\s+(\w+)", ECC_CODE, re.I)] + \
       [("FUNC", f.upper()) for f in re.findall(r"CALL\s+FUNCTION\s+'(\w+)'", ECC_CODE, re.I)]
for kind, name in used:
    entry = index.get((kind, name))
    if name.startswith(("Z", "Y")):
        verdict = "your own object: release it (C1) or keep it classic"
    elif entry is None:
        verdict = "not in the list: not released, no successor named"
    elif entry["state"] == "released":
        verdict = "released: use it as it is"
    elif entry.get("successors"):
        verdict = f"{entry['state']} -> " + ", ".join(f"{s['objectKey']} ({s['tadirObject']})" for s in entry["successors"])
    else:
        verdict = f"{entry['state']}, no successor named: redesign or wrap (chapter 3)"
    print(f"{kind} {name:24} {verdict}")
```

```output
TABL KNA1                     notToBeReleased -> I_CUSTOMER (DDLS)
TABL MARA                     notToBeReleased -> I_PRODUCT (DDLS), I_PRODUCTPROCUREMENT (DDLS), I_PRODUCTQM (DDLS), I_PRODUCTSALES (DDLS), I_PRODUCTSTORAGE_2 (DDLS)
TABL MSEG                     notToBeReleased -> I_MATERIALDOCUMENTITEM_2 (DDLS)
TABL KONV                     notToBeReleased, no successor named: redesign or wrap (chapter 3)
TABL ZPO_LOG                  your own object: release it (C1) or keep it classic
FUNC NUMBER_GET_NEXT          notToBeReleased -> CL_NUMBERRANGE_RUNTIME (CLAS)
FUNC BAPI_PO_CREATE1          notToBeReleased -> I_PURCHASEORDERTP_2 (BDEF)
FUNC BAPI_TRANSACTION_COMMIT  released: use it as it is
```

✅ *Verified: run with Python 3.12 on entries copied from SAP's file on 20 Dec 2026; output as shown (details at the end).*

- **Which file:**
  - `objectReleaseInfoLatest.json` is SAP Cloud ERP's list (the public edition): 37,030 entries, of which 35,841 are released, 663 not to be released and 526 deprecated
  - for the private edition use `objectReleaseInfo_PCELatest.json` or a release file such as `objectReleaseInfo_PCE2025.json`
  - classic APIs (clean core level B) are in yet another file, `objectClassifications_SAP.json`
- **Successors are often a different kind of object:**
  - a table becomes a CDS view (`KNA1` → `I_CUSTOMER`, `MSEG` → `I_MATERIALDOCUMENTITEM_2`)
  - a BAPI becomes a RAP business object (`BAPI_PO_CREATE1` → `I_PURCHASEORDERTP_2`, chapter 20)
  - a function module becomes a class (`NUMBER_GET_NEXT` → `CL_NUMBERRANGE_RUNTIME`)
- **No successor at all:** `KONV` is "not to be released" with no successor, so pricing access needs a redesign or a wrapper (chapter 3.5). `REUSE_ALV_GRID_DISPLAY` isn't in the file at all.
- **Inside ADT:** in the *Released Objects* tree, filter with `api:` and one of these values:
  - `USE_IN_CLOUD_DEVELOPMENT` (contract C1)
  - `EXTEND_IN_CLOUD_DEVELOPMENT` (C0)
  - `HAS_CLOUD_DVLPMNT_SUCCESSOR`, for classic objects that have a released successor

The same read in ABAP Cloud (checked with abaplint at the ABAP Cloud level):

```abap
" ABAP Cloud: read the released successors from SAP's Cloudification Repository, not the tables.
" Look up each view's elements in ADT (F2) before you name fields.
SELECT * FROM i_customer
  INTO TABLE @DATA(lt_customers)
  UP TO 100 ROWS.
SELECT * FROM i_materialdocumentitem_2
  INTO TABLE @DATA(lt_document_items)
  UP TO 100 ROWS.
```

*Not run: both views exist only in an SAP system, and made-up rows would prove nothing.*

## 16.7 The move itself, in order

| Step | Tool (SAP's naming) |
|---|---|
| Plan | SAP Readiness Check (SAP for Me, SAP Cloud ALM): simplification items, custom code analysis, CVI analysis and more |
| Scope | Usage data for at least a year (`SCMON` aggregated with `SUSG`), so unused code is deleted during conversion rather than migrated |
| Analyse | Remote ATC from a central system with the Simplification Database (`SYCM`, Note 2241080); variant `S4HANA_READINESS_REMOTE`, or `S4HANA_READINESS_<release>` on S/4HANA |
| Fix | ADT quick fixes (Ctrl+1) for `VBFA`, `VBUK`, `VBUP`, `KONV`, `BSEG` and `VBTYP` code, about 40 to 60% of typical cases (SAP, Feb 2026); transferable quick fixes on ECC (Aug 2026); then manual work |
| AI help | *Custom Code Migration AI Assistant* in ADT's documentation chat: explains ATC findings and gives code proposals (S/4HANA Cloud Private Edition 2025 and later); *Code Explain* and *ATC Explain* in the BTP version of the Custom Code Migration app |
| After conversion | `SPDD`, `SPAU`, `SPAU_ENH`; SQL Monitor (`SQLM`, under 3% overhead) for performance |

- **ATC's main S/4HANA checks:**
  - *Field Extension*, suppressed with `CI_FLDEXT_OK`
  - *Search DB Operations*, suppressed with `CI_DB_OPERATION_OK`
  - *Search for usages of simplified objects*, suppressed with `CI_USAGE_OK`
  - checks for dictionary enhancements and S/4HANA-related syntax errors

  Each pseudo comment carries the SAP Note that justifies the exception.
- **SAP's migration agent and the clean core levels** are in chapter 3.

> [!WARNING]
> **⚠️ Pitfalls an ECC developer meets on day one**
> - **Writes to `MKPF`/`MSEG` don't fail, they just do nothing.** Test that data changed, not that `sy-subrc` is 0.
> - **Old `VBUK`/`VBUP` data can still be there.** A report that reads them shows frozen statuses for old documents and none for new ones, instead of an error.
> - **Compatibility views keep reads working but not fast.** Measure reports with `SQLM` after go-live.
> - **The field length extensions are switches.** Code that works today can break the day someone activates them.
> - **SAP's public pages don't confirm everything you'll read online.** The old FI index tables (`BSID`, `BSIK`...) and `GLT0` were removed as tables, but whether each still exists as a same-name view is stated only in PDFs and notes that need downloads or a login. Check in your system (SE11, SE16N's proxy object) before relying on it.

## 16.8 In production

| Concern | Practice |
|---|---|
| Before conversion | Retire unused code (usage data); fix `ORDER BY` and material-number typing in ECC; pre-scan to size the work |
| During | ATC readiness with the target release's variant; quick fixes first; one transport per package |
| After | `SQLM` on reports that read compatibility views; regression tests on sort-sensitive code |
| New development | ABAP Cloud and released successors where possible (chapter 3); classic ABAP only with a reason |
| Switches | Decide on the material-number and amount extensions early; test interfaces and printouts first |

## 16.9 Added by Claude, not from the sources

- **Keep the pre-scan report in version control.** Each fixed finding is a line that disappears, so progress shows per sprint.
- **Treat compatibility-view reads as a backlog.** They're not urgent, but each one is a candidate for a released CDS view and a step towards clean core.
- **Test sort-sensitive code with shuffled data.** Test data may come back sorted on HANA by chance; shuffle it in ABAP Unit tests (chapter 17) to catch a missing `ORDER BY`.
- **Tell interface partners early.** Partners sending 18-character material numbers or fixed-width amounts break the day the extensions are switched on.

## 16.10 Interview corner

**What interviewers listen for:** concrete data model changes with their replacements, what compatibility views do and don't do, HANA pitfalls, field length extensions, and the tool chain from Readiness Check to ATC.

### 🟢 Basic

<details class="qa"><summary>What happened to MKPF and MSEG in S/4HANA?</summary>

- `MATDOC` holds material documents; reads on `MKPF`/`MSEG` are redirected through proxy CDS views.
- Writes on them are without any effect (SAP Note 2206980, as quoted by SAP) and must be removed.
- *Stronger answer:* stock quantities in `MARC`/`MARD` are computed by proxy views too, which is why old stock reports can get slower.

</details>

<details class="qa"><summary>Why can old code give wrong results on HANA without an error?</summary>

- Without `ORDER BY`, HANA returns rows in no guaranteed order.
- `BINARY SEARCH` and `DELETE ADJACENT DUPLICATES` on unsorted tables silently miss rows.
- *Stronger answer:* fix it before conversion (transferable quick fixes) and test with shuffled data.

</details>

### 🟡 Intermediate

<details class="qa"><summary>How do you handle code that reads VBUK and KONV?</summary>

- `VBUK`/`VBUP` are eliminated: read the status fields from `VBAK`/`VBAP`, `LIKP`/`LIPS`, `VBRK`; beware stale old data in the tables.
- `KONV` is a structure now: read `PRCD_ELEMENTS` (or `V_KONV_CDS`), following SAP's cookbook in Note 2220005.
- *Stronger answer:* for clean core, `VBAK`'s released successor is `I_SALESDOCUMENT`, while `KONV` has none, so pricing reads need a design decision.

</details>

<details class="qa"><summary>What does the material number extension mean for custom code?</summary>

- Up to 40 characters once activated; fixed 18-character types and offsets break.
- Type with `MATNR`; in BAPIs fill the `*_LONG` fields; check interfaces and concatenated keys.
- *Stronger answer:* activation is a business decision, hard to reverse; quick fixes only work while it's inactive.

</details>

### 🔴 Senior

<details class="qa"><summary>Plan the custom code part of an ECC to S/4HANA conversion with 6,000 custom objects.</summary>

- A year of usage data to retire unused code; Readiness Check for the overview; remote ATC with the readiness variant and the Simplification Database for the work list.
- Fixes in ECC first (ORDER BY, typing); quick fixes after conversion; AI proposals reviewed like a junior's code.
- Performance and regression tests on compatibility-view reads; decisions on the field extensions with the business.
- *Stronger answer:* set a clean core target for new code from day one, so the migration doesn't create new level D debt.

</details>

> [!TIP]
> **🧩 Design question:** A custom stock report reads `MSEG` and `MARD` in nested loops, uses `BINARY SEARCH` on unsorted results and writes a "checked" flag back into `MSEG`. Explain what happens after conversion, how you'd fix it in classic ABAP, and how you'd rebuild it on released successors.

## Cheat sheet

| ECC | S/4HANA |
|---|---|
| `MKPF`/`MSEG` | `MATDOC` (old names: read via compatibility views; writes without effect) |
| `VBUK`/`VBUP` | Status fields in `VBAK`/`VBAP`, `LIKP`/`LIPS`, `VBRK` |
| `KONV` | `PRCD_ELEMENTS` (`V_KONV_CDS` read-only) |
| `FAGLFLEXA`, actual `COEP` | `ACDOCA` (old names: compatibility views) |
| Customer/vendor BAPIs, XD01/XK01 | Business Partner + CVI (`RFC_CVI_EI_INBOUND_MAIN`) |
| `CHAR18` material numbers | `MATNR` (40), BAPI `*_LONG` fields |
| Implicit row order | `ORDER BY` or `SORT` before `BINARY SEARCH` |
| Successors | ADT `api:` filters; GitHub `SAP/abap-atc-cr-cv-s4hc` |

## Recap

- HANA only, simpler data models, longer fields, the Business Partner, and ABAP Cloud beside classic ABAP.
- Compatibility views keep reads working; writes to replaced tables do nothing; performance needs checking.
- A missing `ORDER BY` gives wrong results without errors; fix it before the move.
- Pre-scan to size, ATC to decide; quick fixes cover roughly half the cases.
- Released successors (CDS views, RAP objects, classes) are where new code goes.

## Practice

1. Add a rule to `s4_prescan.py` for reads of `VBFA` that compare `VBTYP_V` with a literal.
2. Extend `implicit_order.py` so the vendor list is read in chunks of 2, and show that sorting each chunk isn't enough.
3. Feed `released_successors.py` the objects that `s4_prescan.py` reports, so one run gives findings and successors.
4. Rewrite `snip_sales.abap` as ABAP Cloud reading `I_SALESDOCUMENT`; look up its elements first.

## How this chapter was checked

- **Read in full on 20 Dec 2026:**
  - SAP Help:
    - *Universal Journal: FAQ* (S/4HANA 2025 FPS1) and *Amount Field Length Extension* (2025 FPS02)
    - *Custom Code Migration* app (ABAP Platform 2025 FPS02), five SAP Readiness Check pages
    - *Custom Code Migration AI Assistant* and how to use it
    - ABAP keyword documentation: release news (overview, 7.40 and SP02 expressions, 7.50, 9.16, and the 9.1x, 8.1x and 7.5x product tables), *ABAP Language Versions*
    - ABAP Cloud: *ABAP Cloud Development Model*, *Why ABAP Cloud?*, *Evolution Towards ABAP Cloud*, *Tools Overview*
    - ADT *Finding Released APIs and Deprecated Objects*
  - SAP Learning: *Identifying Data Model Simplifications*, *Working with Business Partners*, *Listing Simplifications for the Material Master*, *Adapting Custom Code*
  - SAP Community, posts by SAP authors (2015 to Aug 2026):
    - the new inventory data model, compatibility views, and extending MSEG with screen fields
    - custom code adaptation, with comments (including the 2017 comment quoting Note 2206980)
    - semi-automatic and automated custom code adaptation; custom code migration with Joule
    - the long material number and DIMP, the 2015 universal journal post
    - plus a 2016 member post whose comments quote SAP Note 2215852
  - SAP knowledge base previews 2901354 and 3563944 (public parts)
  - GitHub: `SAP/abap-atc-cr-cv-s4hc` README and `objectReleaseInfoLatest.json` (filtered), and `SAP-samples/abap-cheat-sheets` README
- **Read partly:** SAP Cloud ALM *Extensibility* (collapsed sections not expanded).
- **Not read:**
  - SAP Notes and the full KBAs (login)
  - the Simplification Item Catalog (login)
  - the Simplification Lists, conversion and custom code migration guides (PDF downloads)
  - SAP's ABAP release mapping page (internal only)
- **Not confirmed by any page read, so not claimed:**
  - same-name views for `BSID`/`BSIK`-style index tables and `GLT0`
  - `MCHB` as a hybrid table
  - field-level `VBFA` changes
- **Run with Python 3.12:** `s4_prescan.py`, `implicit_order.py` and `released_successors.py`, outputs as shown.
- **ABAP:** every block syntax-checked with abaplint 2.120.149 (ABAP 7.57; ABAP Cloud for 16.6), with no findings, after confirming the checker rejects a misplaced `ORDER BY` and statements not allowed in ABAP Cloud. Not run on an SAP system.
- **Run on 22 and 23 Dec 2026:** the three ABAP blocks in 16.3 and the one in 16.5, in the abaplint transpiler 2.15.6 on SQLite.
  - The tables, their rows, `MATNR`, `BAPIEKPO` and `IF_SD_DOC_CATEGORY` are small stand-ins, so the lists show what the code does, not SAP data.
  - Reads of `MSEG` went to a view on `MATDOC`, and writes to `MSEG` itself. The old table still held a copy of the document, so the `UPDATE` returned `sy-subrc` 0 although the next read didn't show it.
  - The `WRITE` lines, the example material number and the read after the `UPDATE` were added for this run.
- **Read in full on 22 Dec 2026:** ABAP keyword documentation, *DDIC - Replacement Objects* and its example (what is redirected and what isn't).
- **Differences in SAP's material, handled above:**
  - "eliminated" or "replaced" versus compatibility views
  - `KONV` "replaced" (AI answer in a blog) versus kept as a structure
  - Business Partner "no impact" versus unusable BAPIs
  - quick-fix coverage
  - Readiness Check called an app versus a cloud service
  - product naming across SAP's pages

## Sources and further reading

**SAP Help**
- *Universal Journal: FAQ*: https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/e55549ee96814207af9232a7688dd64a/8b8e5695c4dc4749a706f9fa2f6bda92.html
- *Amount Field Length Extension (AFLE)*: https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/888cbe952a0e4a729f8b823d69860929/79ab49f06ec54874b00e5f6cf10d4fe0.html
- *Custom Code Migration*: https://help.sap.com/docs/ABAP_PLATFORM_NEW/b5670aaaa2364a29935f40b16499972d/f3b749efe0674d669fb1ecf9704fcfd3.html
- *Custom Code Migration AI Assistant*: https://help.sap.com/docs/abap-ai/generative-ai-in-abap-cloud/custom-code-migration-ai-assistant
- ABAP keyword documentation, *ABAP Release News*: https://help.sap.com/doc/abapdocu_latest_index_htm/latest/en-US/ABENNEWS.html
- ABAP keyword documentation, *DDIC - Replacement Objects*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/ddic-replacement-objects
- *Why ABAP Cloud?*: https://help.sap.com/docs/abap-cloud/abap-cloud/why-abap-cloud
- ADT, *Finding Released APIs and Deprecated Objects*: https://help.sap.com/docs/abap-cloud/abap-development-tools-user-guide/finding-released-apis-and-deprecated-objects

**SAP Learning and Community**
- SAP Learning, *Identifying Data Model Simplifications in SAP S/4HANA*: https://learning.sap.com/courses/functions-innovations-in-sap-s-4hana-sales/identifying-data-model-simplifications-in-sap-s-4hana_fd1c3867-7016-40f1-9e98-3d44a5e81f25
- SAP Community, *SAP S/4HANA Inventory Management tables: New Simplified Data Model (NSDM)*: https://community.sap.com/t5/enterprise-resource-planning-blog-posts-by-sap/sap-s-4hana-inventory-management-tables-new-simplified-data-model-nsdm/ba-p/13497469
- SAP Community, *SAP S/4HANA System Conversion – Custom code adaptation process*: https://community.sap.com/t5/enterprise-resource-planning-blog-posts-by-sap/sap-s-4hana-system-conversion-custom-code-adaptation-process/ba-p/13337309
- SAP Community, *Some interesting facts of compatibility views*: https://community.sap.com/t5/technology-blog-posts-by-sap/some-interesting-facts-of-compatibility-views-in-sap-bw-4hana-and-sap-s/ba-p/13542675
- SAP Community, *Custom Code Migration to SAP S/4HANA powered by SAP Joule for developers*: https://community.sap.com/t5/technology-blog-posts-by-sap/custom-code-migration-to-sap-s-4hana-powered-by-sap-joule-for-developers/ba-p/14329094

**GitHub**
- Cloudification Repository: https://github.com/SAP/abap-atc-cr-cv-s4hc
- ABAP cheat sheets: https://github.com/SAP-samples/abap-cheat-sheets

Previous: [Custom models on AI Core](custom-models-ai-core.md) · Next: [Modern ABAP syntax and object-oriented ABAP](modern-abap-syntax-oo.md)
