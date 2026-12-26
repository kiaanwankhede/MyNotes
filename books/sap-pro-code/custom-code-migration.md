# Custom code migration

*Moving ECC custom code to S/4HANA as an engineering project: usage data to retire what nobody runs, ATC findings as data, a Python worklist that sorts objects into waves, quick fixes and exemptions, a classic report migrated and proven old against new, the step toward ABAP Cloud, and the adjustment work after the conversion.*

## 23.1 The project in five bullets

- **Scope first:** collect usage data in production and retire the code nobody runs. Code you delete never needs fixing.
- **Analyse in bulk:** run ATC's S/4HANA readiness checks against ECC from a central system, and treat the findings as data you sort, count and assign.
- **Fix in waves:** quick fixes first, then manual work. AI proposals are reviewed like a junior developer's code (chapter 3).
- **Prove behaviour:** ATC proves the code fits S/4HANA, not that it still gives the same answers. Compare old and new on the same data.
- **Adjust and govern:** after the conversion come `SPDD`, `SPAU` and `SPAU_ENH`, then ATC rules that stop new debt.

Chapter 16 has what changed in S/4HANA and the tool chain in order. Chapter 3 has the clean core levels and SAP's migration agent. This chapter is the hands-on part.

```mermaid
flowchart TD
    U["Usage data in production<br/>SCMON, aggregated by SUSG"] --> S{"Scoping<br/>(Custom Code Migration app)"}
    S -->|"not used"| D["Deletion transport<br/>during the conversion"]
    S -->|"used"| A["Remote ATC<br/>readiness variant for the target release"]
    A --> W["Worklist in waves<br/>quick fix, manual, exemption"]
    W --> F["Fixes: quick fixes, manual work,<br/>AI proposals"]
    F --> V["Proof: unit tests and<br/>old-versus-new comparison"]
    V --> C["Conversion with SUM<br/>SPDD, SPAU, SPAU_ENH"]
    C --> L["Local ATC on S/4HANA<br/>S4HANA_READINESS"]
    L --> G["Toward ABAP Cloud<br/>ABAP_CLOUD_READINESS, clean core checks"]
```

## 23.2 Scoping with usage data

**What is collected** (SAP Help, ABAP Platform 2025)
- **`SCMON`, the ABAP Call Monitor**, records which programs and procedures are used, and by which applications (transactions, programs) or services.
- **`SUSG` aggregates** that data over a long period.
- **The Custom Code Migration app reads it** to find when an object was last used in production, so obsolete code can be left out of the conversion.
- **On releases below 7.4 SP13** the monitor is the add-on version `/SDF/SCMON` (SAP Community, Apr 2026).

**How aggregation runs**
- Start `SUSG` and choose *Activate*.
  - Prerequisites: authorization `S_ADMI_FCD` with `SCMD` (display) or `SCMA` (administration), and the SAP Notes listed in SAP Note 2701371.
- Job `SUSG_COLLECT_FROM_SCMON` runs every night at 02:30 and aggregates the previous day. After an interruption it catches up the last 7 days.
- `SCMON` keeps its raw data for 7 days by default (*ABAP Call Monitor > Configure Time Slices*), and SAP recommends keeping 7. The long-term data lives in `SUSG`.
- *Deactivate* in `SUSG` stops only the aggregation. `SCMON` keeps running until you switch it off there.

**Moving it to the analysis system**
- *Create Snapshot* in production freezes the aggregate, from the activation date until yesterday. Records in a snapshot don't change during the analysis.
- Transfer it by file (*Download to File*, then *Manage Snapshots > Upload from File* in the target) or by RFC (export from production or import in the target).
- `SPAU` and the modification browser can read usage data too: their selection offers *None*, *SUSG Snapshot* or *UPL Snapshot*.

**How long to collect**
- SAP Help gives no period.
- SAP Cloud ALM's *Unused Customer Objects* figure uses the last 12 months, limited by how long `SCMON` and `SUSG` have actually run. Chapter 16 recommends at least a year.

> [!WARNING]
> **⚠️ What usage data can't see**
> - **Only executable objects are recorded.** SAP Cloud ALM counts programs, classes and function modules, the types `SCMON` can track. Tables, data elements and other dictionary objects are not monitored.
> - **So "no usage" never retires a table, structure or include by itself.** Check the where-used list, and retire such objects with the code that uses them.
> - **Usage is per function module, not per function group.** If your object list holds function groups, map the modules to their group before deciding.
> - **One production system is one view.** Code called only by RFC from another system, or only at year-end, needs that system's data and a full year.

## 23.3 The Custom Code Migration app

**Project types** (ABAP Platform 2025)

| Project type | Checks |
|---|---|
| SAP S/4HANA Migration Project | the SAP S/4HANA custom code checks |
| SAP BTP Analysis Project | readiness for the SAP BTP ABAP environment |
| Custom Code Analysis Project | any ATC check variant |

- **Two tiles since 2508 and S/4HANA 2025:** *Analyze Custom Code* for general analysis (business role Quality Manager – Software Development), and *Custom Code Migration* for the S/4HANA move (Project Manager – IT).
- **What it adds over plain ATC:**
  - results filtered by quick fix availability, scope and usage
  - scoping from usage data
  - a deletion transport that removes unused code during the conversion
- **Where it runs:** a central check system on S/4HANA 1809 or later, or the SAP BTP ABAP environment. ECC is the checked system. For a local check on NetWeaver 7.52, use ATC directly.

**Setup on premise** (from the app implementation page)

| Where | What |
|---|---|
| Front-end server | business catalog `SAP_BASIS_BC_CCM` in the users' role; `SICF` nodes `nw_aps_ccm_prj`, `nw_aps_ccm_anaf`, `nw_aps_ccm_scpp` under `/sap/bc/ui5_ui5/sap/` |
| Central check system | OData services `SYCM_APS_C_PROJECT_CDS`, `SYCM_APS_C_ATC_FIND_ALP_CDS`, `SYCM_APS_SCOPING`; role `SAP_BC_YCM_APS` (`S_YCM_APS` with display only for viewers) |
| Connection to ECC | `SM59` destination of type 3 (RFC user's authorizations in SAP Note 2672703); in transaction `ATC`, *Object Providers*: a system group, then an RFC object provider; pick it as *Destination* in the project |
| ECC | SAP Note 2599695 (remote stubs) |

- The apps: F3191 *Custom Code Migration*, F4198 *Custom Code Migration - Analysis - Findings*, F4199 *Custom Code Migration - Scoping*.
- **On SAP BTP**, the app reaches ECC by RFC through the Cloud Connector. *Code Explain* needs communication scenario `SAP_COM_0B22`. *ATC Explain* came with the 2602 release and needs a licence (SAP Note 3571857).

**Baselines, and their two traps** (BTP ABAP environment)
- A baseline treats existing findings in one of three ways:
  - *Exempt:* shown as exempted
  - *Suppress:* gone after the next ATC run
  - *Reduce priority:* lowered to priority 3
- **Trap 1:** a project whose findings are in a baseline can't be deleted. Remove them from the baseline first.
- **Trap 2:** once findings are in a baseline, the analysis can't be started again.

**Handing results to SAP Readiness Check**
- From the app: *Analyze Findings*, the arrow next to the spreadsheet icon, *Export for SAP Readiness Check* (SAP Note 2913617).
- From the ATC result browser: *Export to File for SAP Readiness Check* writes a ZIP. Below SAP_BASIS 7.53 SP3 or 7.52 SP5 it needs SAP Note 2781766.
- **Scope shows only if the app was used.** In Readiness Check, *In Scope* means the chosen packages plus usage, and *Not In Scope* is unused code for deletion. A plain ATC export counts everything as in scope.
- **Each item has a *Type of Remediation*:**
  - *Functional Redesign:* needs an application expert
  - *Technical Code Adaption:* a quick fix or a developer can do it

  Each item also shows *Quick Fix Support (Actual)*.
- **SAP's advice:** fix all errors and warnings, review the information findings, and adjust at least those with quick fixes.

The click-by-click steps for a migration project, the scoping screens and the deletion transport are in SAP's *Custom Code Migration Guide* (a PDF, not read for this chapter).

## 23.4 Readiness checks, and findings as data

**The checks run in an evaluation system** (SAP Help)
1. Prepare ECC with the ATC remote infrastructure (not needed if it is already converted).
2. Download the Simplification Database as a ZIP (SAP Note 2241080).
3. Import it with transaction `SYCM` in the evaluation system.
4. Run the checks with a readiness variant.
5. Analyse the findings.

| Variant | Use it for |
|---|---|
| `S4HANA_READINESS_<release>`, for example `S4HANA_READINESS_2025` | remote checks against the simplifications of one target release (SAP Note 2485726) |
| `S4HANA_READINESS_REMOTE` | remote checks against all simplifications of all releases |
| `S4HANA_READINESS` | local checks on S/4HANA; adds *S/4HANA: Search for S/4 related syntax errors*, for right after the technical conversion |
| `S4HANA_READINESS_<year>_NO_FLE` | fewer false positives when the field length extensions are not used (SAP Community, Jun 2026) |

- Variants that can run remotely carry the *RFC-based* flag in `SCI`.
- More than 430 simplification items affect custom code (SAP, Feb 2026).

**Findings as data**
- ATC answers over REST. Project "Piper" uses this in its `abapEnvironmentRunATCCheck` step for the SAP BTP ABAP environment (communication scenario `SAP_COM_0901`). The step's Go source shows the calls:
  - `POST /sap/bc/adt/api/atc/runs?clientWait=false` with the check variant and an object set (packages or software components)
  - follow the `Location` header every 5 seconds until the run is *Completed* (or *Aborted*)
  - fetch the result with `Accept: application/vnd.sap.atc.checkstyle.v1+xml`
- **The result is checkstyle XML,** written to `ATCResults.xml` exactly as the server returns it:
  - fields Piper reads: `file` elements with `name`, and `error` elements with `line`, `severity`, `message` and `source`
  - severities: `error`, `warning`, `info`
- Piper's ATC configuration uses lowercase keys:

```yaml
checkvariant: "ABAP_CLOUD_DEVELOPMENT_DEFAULT"
objectset:
  packagetrees:
    - name: ZMM
```

- `packagetrees` includes subpackages; `packages` doesn't. Packages and software components given together are combined with AND, so use one or the other.
- Piper's step parameters include `failOnSeverity` (`error`, `warning` or `info`; when it is not set, no finding fails the step) and `generateHTML`.
- Piper's documentation covers the SAP BTP ABAP environment. Whether an on-premise ATC answers on the same endpoint isn't stated in what I read.

**A pre-scan without an SAP system**
- If the ECC code is in an abapGit repository (chapter 22), abaplint can flag the SQL and syntax habits that ATC's performance and HANA checks also care about. Chapter 16's `s4_prescan.py` covers the data model changes; this config covers the SQL habits:

```json
{"global": {"files": "/src/**/*.*"}, "dependencies": [{"folder": "/deps", "files": "/**/*.*"}],
 "syntax": {"version": "v757", "errorNamespace": "^(Z|Y|LCL_|LTC_)"},
 "rules": {"parser_error": true, "check_syntax": true,
           "select_add_order_by": true, "db_operation_in_loop": true, "obsolete_statement": true,
           "select_performance": true, "sql_escape_host_variables": true}}
```

Run on the classic report of 23.7 and on its migrated class:

```bash
npx abaplint --format standard
```

```output
src/zecc_po_open_items.prog.abap[26, 3]  - Add ORDER BY (select_add_order_by) [E]
src/zecc_po_open_items.prog.abap[26, 39] - Escape SQL host variables (sql_escape_host_variables) [E]
src/zecc_po_open_items.prog.abap[27, 3]  - Add ORDER BY (select_add_order_by) [E]
src/zecc_po_open_items.prog.abap[27, 38] - Escape SQL host variables (sql_escape_host_variables) [E]
src/zecc_po_open_items.prog.abap[34, 3]  - Add ORDER BY (select_add_order_by) [E]
src/zecc_po_open_items.prog.abap[34, 3]  - Avoid use of ENDSELECT (select_performance) [E]
src/zecc_po_open_items.prog.abap[34, 31] - Escape SQL host variables (sql_escape_host_variables) [E]
src/zecc_po_open_items.prog.abap[34, 57] - Escape SQL host variables (sql_escape_host_variables) [E]
src/zecc_po_open_items.prog.abap[36, 5]  - Statement "MOVE" is obsolete (obsolete_statement) [E]
src/zecc_po_open_items.prog.abap[37, 5]  - Statement "MOVE" is obsolete (obsolete_statement) [E]
src/zecc_po_open_items.prog.abap[38, 5]  - Statement "MOVE" is obsolete (obsolete_statement) [E]
src/zecc_po_open_items.prog.abap[39, 5]  - Statement "MOVE" is obsolete (obsolete_statement) [E]
src/zecc_po_open_items.prog.abap[40, 5]  - Statement "MOVE" is obsolete (obsolete_statement) [E]
src/zecc_po_open_items.prog.abap[41, 5]  - Statement "MOVE" is obsolete (obsolete_statement) [E]
abaplint: 14 issue(s) found, 4 file(s) analyzed
```

- All 14 findings are in the old report. The migrated class has none.
- **What it missed:** the `SELECT ... ENDSELECT` in `FORM read_items` runs once per order, because the `FORM` is called from a `LOOP`. abaplint's `db_operation_in_loop` looks only inside the loop body, so it didn't flag it.
- `--format checkstyle` writes the same findings as checkstyle XML, the format ATC returns, so one parser reads both.

## 23.5 A worklist in waves

The worklist turns three inputs into waves of work, most-used objects first:
- **Object list:** package, type and name, for example exported from `TADIR` (fields `DEVCLASS`, `OBJECT`, `OBJ_NAME`).
- **Usage:** executions per object from your `SUSG` or `SCMON` download. SAP documents no file format for this, so the CSV columns here are my own.
- **Findings:** checkstyle XML from ATC or abaplint.

```python
# worklist.py: turn check findings, usage data and the object list into a migration worklist, wave by wave.
# Run: python worklist.py <objects.csv> <usage.csv> <findings.xml> [<findings.xml> ...]
import csv, re, sys
import xml.etree.ElementTree as ET
from collections import Counter, defaultdict

# Which findings a deterministic quick fix handles. My starting rules from SAP's published examples;
# replace them with what your own ATC run shows (findings with a quick fix carry a light bulb in ADT).
QUICK_FIX = [r"ORDER BY", r"obsolete", r"data element .* (removed|deleted)", r"field length extension"]
WAVES = ("retire", "quick fix", "manual", "no action")

def object_of(file_name):
    """abapGit file name -> (type, name), e.g. src/zecc_po_open_items.prog.abap -> ('PROG', 'ZECC_PO_OPEN_ITEMS')."""
    base = re.split(r"[\\/]", file_name)[-1]
    name, obj_type = base.split(".")[:2]
    return obj_type.upper(), name.upper().replace("#", "/")

def read_findings(path):
    """Checkstyle XML: <checkstyle><file name=...><error line message severity source/></file></checkstyle>."""
    found = defaultdict(list)
    for file in ET.parse(path).getroot().iter("file"):
        for error in file.iter("error"):
            found[object_of(file.get("name"))].append(
                {"line": int(error.get("line", 0)), "severity": error.get("severity", "").lower(),
                 "message": error.get("message", ""), "source": error.get("source", "")})
    return found

def read_csv(path):
    with open(path, newline="", encoding="utf-8") as f:
        return list(csv.DictReader(f))

def classify(used, findings):
    if not used: return "retire"
    if not findings: return "no action"
    quick = all(any(re.search(p, f["message"], re.I) for p in QUICK_FIX) for f in findings)
    return "quick fix" if quick else "manual"

def build(objects, usage, findings):
    calls = {(u["object_type"], u["object_name"]): int(u["executions"]) for u in usage}
    rows = []
    for o in objects:
        key = (o["object_type"], o["object_name"])
        if not o["object_name"].startswith(("Z", "Y", "/")): continue            # custom code only
        hits = findings.get(key, [])
        rows.append({"package": o["package"], "object_type": key[0], "object_name": key[1],
                     "executions": calls.get(key, 0), "wave": classify(calls.get(key, 0) > 0, hits),
                     "errors": sum(f["severity"] == "error" for f in hits),
                     "warnings": sum(f["severity"] == "warning" for f in hits),
                     "findings": len(hits)})
    # most-used first inside a wave: they matter most for testing and go-live
    return sorted(rows, key=lambda r: (WAVES.index(r["wave"]), -r["executions"], r["object_name"]))

def unknown(objects, findings):
    """Findings on objects that are not in the object list: a sign that the inventory is out of date."""
    listed = {(o["object_type"], o["object_name"]) for o in objects}
    return sorted(k for k in findings if k not in listed)

if __name__ == "__main__":
    objects, usage = read_csv(sys.argv[1]), read_csv(sys.argv[2])
    findings = defaultdict(list)
    for path in sys.argv[3:]:
        for k, v in read_findings(path).items(): findings[k] += v
    rows = build(objects, usage, findings)
    with open("worklist.csv", "w", newline="", encoding="utf-8") as f:
        w = csv.DictWriter(f, fieldnames=list(rows[0])); w.writeheader(); w.writerows(rows)
    print(f"{'wave':10} {'objects':>7} {'findings':>8}")
    for wave in WAVES:
        part = [r for r in rows if r["wave"] == wave]
        print(f"{wave:10} {len(part):>7} {sum(r['findings'] for r in part):>8}")
    by_package = Counter((r["package"], r["wave"]) for r in rows)
    print("per package:", ", ".join(f"{p} {w} {n}" for (p, w), n in sorted(by_package.items())))
    for k in unknown(objects, findings): print("not in the object list:", *k)
    print("first in each wave:")
    for wave in WAVES[:3]:
        top = next((r for r in rows if r["wave"] == wave), None)
        if top: print(f"  {wave:10} {top['object_type']} {top['object_name']} ({top['executions']} executions, {top['findings']} findings)")
```

- **`QUICK_FIX` is a starting point, not SAP's list.** Replace it with what your ATC run shows: a light bulb on the finding in ADT, or *Quick Fix Support (Actual)* in Readiness Check.
- **Unused wins over findings:** a finding in code nobody runs is not worth fixing.
- **Findings on objects missing from the object list are reported,** because that usually means the inventory is out of date.

The sample: seven objects in three packages, usage for five of them, and two findings files:
- `abaplint_scan.xml`: the real pre-scan output from 23.4
- `atc_readiness.xml`: my sample in the checkstyle shape above. The KONV message text is SAP's, from its Feb 2026 post; the other texts are mine.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<checkstyle>
  <file name="src/zsd_pricing_list.prog.abap">
    <error message="DB Operation found (KONV, see Note(s) 0002220005)" source="S/4HANA readiness" line="41" severity="error"></error>
    <error message="SELECT without ORDER BY, result used with BINARY SEARCH" source="S/4HANA readiness" line="58" severity="warning"></error>
  </file>
  <file name="src/zcl_sd_delivery_status.clas.abap">
    <error message="SELECT without ORDER BY, result read with READ TABLE ... INDEX 1" source="S/4HANA readiness" line="112" severity="warning"></error>
  </file>
  <file name="src/zsd_order_export.prog.abap">
    <error message="Possible problem with field length extension (MATNR 18 to 40)" source="S/4HANA readiness" line="23" severity="warning"></error>
  </file>
  <file name="src/zmm_stock_tools.prog.abap">
    <error message="DB Operation found (MSEG, see Note(s) 0002206980)" source="S/4HANA readiness" line="15" severity="error"></error>
  </file>
  <file name="src/ztemp_test.prog.abap">
    <error message="DB Operation found (VBUK, see Note(s) 0002198647)" source="S/4HANA readiness" line="9" severity="error"></error>
  </file>
</checkstyle>
```

```bash
python worklist.py sample/objects.csv sample/usage.csv sample/atc_readiness.xml sample/abaplint_scan.xml
head -4 worklist.csv
```

```output
wave       objects findings
retire           2        1
quick fix        2        2
manual           2       16
no action        1        0
per package: ZMM_LEGACY retire 1, ZMM_PURCHASING manual 1, ZMM_PURCHASING no action 1, ZMM_PURCHASING retire 1, ZSD_REPORTS manual 1, ZSD_REPORTS quick fix 2
not in the object list: PROG ZTEMP_TEST
first in each wave:
  retire     PROG ZMM_OLD_UPLOAD (0 executions, 0 findings)
  quick fix  CLAS ZCL_SD_DELIVERY_STATUS (15300 executions, 1 findings)
  manual     PROG ZECC_PO_OPEN_ITEMS (1840 executions, 14 findings)
package,object_type,object_name,executions,wave,errors,warnings,findings
ZMM_PURCHASING,PROG,ZMM_OLD_UPLOAD,0,retire,0,0,0
ZMM_LEGACY,PROG,ZMM_STOCK_TOOLS,0,retire,1,0,1
ZSD_REPORTS,CLAS,ZCL_SD_DELIVERY_STATUS,15300,quick fix,0,1,1
```

- `ZMM_STOCK_TOOLS` has an error finding (a read on `MSEG`), but nobody ran it, so it goes to *retire*.
- `ZCL_SD_DELIVERY_STATUS` is the most-used object and needs only a quick fix: the cheapest big win, so it goes first.
- `ZTEMP_TEST` has findings but isn't in the object list: an object created after the export.

The tests (they also run under pytest):

```python
# test_worklist.py: run with  python test_worklist.py  (pytest finds the same tests)
import pathlib, tempfile
import worklist

PIPER_SAMPLE = """<?xml version="1.0" encoding="UTF-8"?>
<checkstyle>
  <file name="src/zcl_demo.clas.abap">
    <error message="testMessage1" source="sourceTester" line="1" severity="error"></error>
    <error message="testMessage2" source="sourceTester" line="2" severity="info"></error>
  </file>
</checkstyle>"""

def test_object_names_follow_abapgit():
    assert worklist.object_of("src/zecc_po_open_items.prog.abap") == ("PROG", "ZECC_PO_OPEN_ITEMS")
    assert worklist.object_of(r"C:\repo\src\zcl_x.clas.testclasses.abap") == ("CLAS", "ZCL_X")
    assert worklist.object_of("src/#acme#cl_tool.clas.abap") == ("CLAS", "/ACME/CL_TOOL")

def test_reads_checkstyle(tmp_path):
    path = tmp_path / "ATCResults.xml"; path.write_text(PIPER_SAMPLE)
    found = worklist.read_findings(str(path))
    assert [f["severity"] for f in found[("CLAS", "ZCL_DEMO")]] == ["error", "info"]
    assert found[("CLAS", "ZCL_DEMO")][1]["line"] == 2

def test_waves():
    order_by = {"message": "SELECT without ORDER BY", "severity": "warning"}
    konv = {"message": "DB Operation found (KONV, see Note(s) 0002220005)", "severity": "error"}
    assert worklist.classify(False, [konv]) == "retire"              # unused code is retired, findings or not
    assert worklist.classify(True, []) == "no action"
    assert worklist.classify(True, [order_by]) == "quick fix"
    assert worklist.classify(True, [order_by, konv]) == "manual"     # one manual finding makes the object manual

def test_custom_code_only_and_most_used_first():
    objects = [{"package": "P", "object_type": "PROG", "object_name": n} for n in ("ZA", "ZB", "RSTANDARD")]
    usage = [{"object_type": "PROG", "object_name": "ZA", "executions": "5"},
             {"object_type": "PROG", "object_name": "ZB", "executions": "50"}]
    rows = worklist.build(objects, usage, {})
    assert [r["object_name"] for r in rows] == ["ZB", "ZA"]

def test_findings_outside_the_inventory_are_reported():
    objects = [{"package": "P", "object_type": "PROG", "object_name": "ZA"}]
    assert worklist.unknown(objects, {("PROG", "ZGONE"): [{}]}) == [("PROG", "ZGONE")]

if __name__ == "__main__":
    tests = [(n, f) for n, f in sorted(globals().items()) if n.startswith("test_")]
    for name, test in tests:
        if "tmp_path" in test.__code__.co_varnames[:test.__code__.co_argcount]:
            with tempfile.TemporaryDirectory() as d: test(pathlib.Path(d))
        else: test()
        print("passed:", name)
    print(f"{len(tests)} tests passed")
```

```bash
python test_worklist.py
```

```output
passed: test_custom_code_only_and_most_used_first
passed: test_findings_outside_the_inventory_are_reported
passed: test_object_names_follow_abapgit
passed: test_reads_checkstyle
passed: test_waves
5 tests passed
```

## 23.6 Fixing at scale

**Quick fixes**
- In ADT, a finding with a quick fix shows a light bulb (Ctrl+1, chapter 16). SAP puts deterministic quick fixes at about 40 to 60% of typical S/4HANA cases, for example field length conflicts and missing `ORDER BY` (Feb 2026).
- **Transferable quick fixes, on ECC before the move** (SAP Community, Aug 2026). In the BTP Custom Code Migration app:
  1. Filter on *Transferable Quick Fix*.
  2. Choose *Export Table > Export Transferable Quick Fixes* (a ZIP file).

  Then on ECC, with SAP Note 3756014 (*Mass Quick Fix Application in ATC*):
  1. In transaction `ATC`, choose *Upload and Run ATC Quick Fixes*.
  2. Upload the file and enter the target packages.
  3. Choose *Run Quick Fixes*, then activate.
  4. Start the analysis again in the project: the findings drop.
- So far they cover only removed data elements and missing `ORDER BY`. For example, a custom data element `ZFILE5` replaces the removed standard element `FILE`. Joule isn't needed.

**Pseudo comment, exemption or baseline**

| | Pseudo comment | ATC exemption | Baseline |
|---|---|---|---|
| Where | in the code, after the statement: `"#EC CI_...` | requested in ATC, approved by a processor | in ATC or the Custom Code Migration app |
| Scope | one statement | a finding, object, sub-object or package; for a finding, message or whole check | all findings present now |
| Lifetime | as long as the comment | until its expiry date | until removed |
| Use it when | the finding is wrong for this statement, and the reason fits in a comment | the decision needs someone else's approval, or should end on a date | legacy findings you accept, so that only new ones count |

- Code Inspector pseudo comments are the only ones not yet replaced by pragmas. To hide two on one statement, split it over two lines, one comment each (ABAP keyword documentation).
- The S/4HANA ones (`CI_FLDEXT_OK`, `CI_DB_OPERATION_OK`, `CI_USAGE_OK`) are in chapter 16. Each should name the SAP Note that justifies it.
- Exemptions from an on-premise ATC can move to SAP BTP: `SATC_EXPORT_XMPT` downloads them (SAP_BASIS 7.52 to 7.58 need SAP Note 3480722 first).

**AI help**
- In ADT, the *Custom Code Migration AI Assistant*. Since ADT 3.58 its code proposals also work side by side through SAP BTP, charged in AI units (SAP Note 3740750).
- SAP's migration agent, with its loop and safety rules, is in chapter 3.
- SAP Help gained pages on an *ABAP Custom Code Migration Agent* and an *ABAP Clean Core Adaptation Agent* in Nov 2026. I saw them only in search results, so their details aren't here.

## 23.7 A worked migration: from report to tested class

**The old report**, written the ECC way: it lists open items of released purchase orders with the agreed price, and flags items above it. It uses the demo tables from chapter 18.

```abap
REPORT zecc_po_open_items.
* Open purchase order items of released orders, with the agreed price - written the ECC way

TABLES zpo_header.

TYPES: BEGIN OF ty_out,
         lifnr TYPE c LENGTH 10,
         ebeln TYPE c LENGTH 10,
         ebelp TYPE n LENGTH 5,
         matnr TYPE c LENGTH 40,
         menge TYPE p LENGTH 13 DECIMALS 3,
         netpr TYPE p LENGTH 11 DECIMALS 2,
         price TYPE p LENGTH 11 DECIMALS 2,
         flag  TYPE c LENGTH 1,
       END OF ty_out.

DATA: gt_head  TYPE STANDARD TABLE OF zpo_header,
      gs_head  TYPE zpo_header,
      gs_item  TYPE zpo_item,
      gt_price TYPE STANDARD TABLE OF zpo_price,
      gs_price TYPE zpo_price,
      gt_out   TYPE STANDARD TABLE OF ty_out,
      gs_out   TYPE ty_out.

START-OF-SELECTION.
  SELECT * FROM zpo_header INTO TABLE gt_head WHERE status = 'R'.
  SELECT * FROM zpo_price INTO TABLE gt_price.
  LOOP AT gt_head INTO gs_head.
    PERFORM read_items USING gs_head.
  ENDLOOP.
  PERFORM print_list.

FORM read_items USING ps_head TYPE zpo_header.
  SELECT * FROM zpo_item INTO gs_item WHERE po_number = ps_head-po_number.
    CLEAR gs_out.
    MOVE ps_head-supplier TO gs_out-lifnr.
    MOVE gs_item-po_number TO gs_out-ebeln.
    MOVE gs_item-po_item TO gs_out-ebelp.
    MOVE gs_item-material TO gs_out-matnr.
    MOVE gs_item-quantity TO gs_out-menge.
    MOVE gs_item-net_price TO gs_out-netpr.
    READ TABLE gt_price INTO gs_price
         WITH KEY material = gs_item-material supplier = ps_head-supplier BINARY SEARCH.
    IF sy-subrc = 0.
      gs_out-price = gs_price-price.
      IF gs_item-net_price > gs_price-price.
        gs_out-flag = 'X'.
      ENDIF.
    ENDIF.
    APPEND gs_out TO gt_out.
  ENDSELECT.
ENDFORM.

FORM print_list.
  SORT gt_out BY lifnr ebeln ebelp.
  LOOP AT gt_out INTO gs_out.
    WRITE: / gs_out-lifnr, gs_out-ebeln, gs_out-ebelp, gs_out-matnr(12),
             gs_out-menge, gs_out-netpr, gs_out-price, gs_out-flag.
  ENDLOOP.
ENDFORM.
```

What a reviewer sees:
- **The database is called once per order:** `PERFORM read_items` inside the `LOOP`, with a `SELECT ... ENDSELECT` inside the `FORM`.
- **`BINARY SEARCH` on a table read without `ORDER BY`.** It works only while the database happens to return rows in key order (chapter 16.5).
- **Global data everywhere, `MOVE`, and a `WRITE` list as the only output,** so nothing can be tested without running the whole report.

**Step 1: freeze the behaviour before changing anything.** Run the old code on fixed data and keep its result as the reference. In a real system, a small classic program captures the old report's list:

```abap
REPORT zcapture_old_list.
* Run the old report and keep its list as the reference for the before-and-after comparison.
* Classic ABAP, test system only. The old report must not stop at a selection screen:
* SUBMIT ignores EXPORTING LIST TO MEMORY when the program is called again after one.
DATA list TYPE STANDARD TABLE OF abaplist.

SUBMIT zecc_po_open_items EXPORTING LIST TO MEMORY AND RETURN.

CALL FUNCTION 'LIST_FROM_MEMORY'
  TABLES
    listobject = list
  EXCEPTIONS
    not_found  = 1
    OTHERS     = 2.
IF sy-subrc <> 0.
  MESSAGE 'The old report wrote no list' TYPE 'E'.
ENDIF.
" next: LIST_TO_ASCI turns LIST into text lines, which you store as the reference output
```

- `SUBMIT ... EXPORTING LIST TO MEMORY` needs `AND RETURN`. `LIST_FROM_MEMORY` reads the list back as lines of type `ABAPLIST` (ABAP keyword documentation, `SUBMIT`).
- Here both versions run in the abaplint transpiler on SQLite, and the runner below reads the old report's result table directly.

**Step 2: the minimal fix:** sort the read, so the `BINARY SEARCH` is valid again (the same bug as chapter 16.5, now in ABAP):

```bash
diff legacy/zecc_po_open_items.prog.abap legacy_quickfix/zecc_po_open_items.prog.abap
```

```output
27c27
<   SELECT * FROM zpo_price INTO TABLE gt_price.
---
>   SELECT * FROM zpo_price INTO TABLE gt_price ORDER BY PRIMARY KEY.
```

**Step 3: the rewrite.** One statement where the database joins, filters and sorts; ABAP only sets the flag:

```abap
"! Open purchase order items of released orders, with the agreed price - the migrated version
CLASS zcl_po_open_items DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    TYPES: BEGIN OF row,
             supplier       TYPE zpo_header-supplier,
             purchase_order TYPE zpo_item-po_number,
             item           TYPE zpo_item-po_item,
             material       TYPE zpo_item-material,
             quantity       TYPE zpo_item-quantity,
             net_price      TYPE zpo_item-net_price,
             agreed_price   TYPE zpo_price-price,
             above_agreed   TYPE abap_bool,
           END OF row,
           rows TYPE STANDARD TABLE OF row WITH EMPTY KEY.
    "! One statement: the database joins, filters and sorts; ABAP only sets the flag
    METHODS open_items RETURNING VALUE(result) TYPE rows.
ENDCLASS.

CLASS zcl_po_open_items IMPLEMENTATION.
  METHOD open_items.
    SELECT h~supplier, i~po_number AS purchase_order, i~po_item AS item, i~material,
           i~quantity, i~net_price, coalesce( p~price, 0 ) AS agreed_price
      FROM zpo_header AS h
      INNER JOIN zpo_item AS i ON i~po_number = h~po_number
      LEFT OUTER JOIN zpo_price AS p ON p~material = i~material AND p~supplier = h~supplier
      WHERE h~status = 'R'
      ORDER BY h~supplier, i~po_number, i~po_item
      INTO CORRESPONDING FIELDS OF TABLE @result.
    LOOP AT result ASSIGNING FIELD-SYMBOL(<row>) WHERE agreed_price > 0.
      <row>-above_agreed = xsdbool( <row>-net_price > <row>-agreed_price ).
    ENDLOOP.
  ENDMETHOD.
ENDCLASS.
```

- The inner join replaces the loop over headers and the `SELECT ... ENDSELECT`. The left outer join with `coalesce` replaces the `READ TABLE ... BINARY SEARCH`: a missing price becomes 0, as in the old report.
- `ORDER BY` replaces the `SORT`, and the result is a returning table instead of globals.
- Names follow the data, not the old field names (`agreed_price` instead of `price`).

**Step 4: unit tests,** with the SQL test double from chapter 18:

```abap
CLASS ltc_open_items DEFINITION FINAL FOR TESTING RISK LEVEL HARMLESS DURATION SHORT.
  PRIVATE SECTION.
    CLASS-DATA environment TYPE REF TO if_osql_test_environment.
    DATA cut TYPE REF TO zcl_po_open_items.
    CLASS-METHODS class_setup.
    CLASS-METHODS class_teardown.
    METHODS setup.
    METHODS released_orders_only FOR TESTING.
    METHODS agreed_price_and_flag FOR TESTING.
    METHODS missing_price_is_zero FOR TESTING.
ENDCLASS.

CLASS ltc_open_items IMPLEMENTATION.
  METHOD class_setup.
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
    headers = VALUE #( ( po_number = '4500000001' supplier = '0000100042' status = 'R' )
                       ( po_number = '4500000002' supplier = '0000100077' status = 'R' )
                       ( po_number = '4500000003' supplier = '0000100042' status = 'N' ) ).
    items = VALUE #( ( po_number = '4500000001' po_item = '00010' material = 'PAPER-A4' net_price = '4.70'  quantity = 50 )
                     ( po_number = '4500000001' po_item = '00020' material = 'TONER'    net_price = '38.00' quantity = 4 )
                     ( po_number = '4500000002' po_item = '00010' material = 'TONER'    net_price = '36.00' quantity = 10 )
                     ( po_number = '4500000003' po_item = '00010' material = 'PAPER-A4' net_price = '4.40'  quantity = 5 ) ).
    prices = VALUE #( ( material = 'TONER'    supplier = '0000100077' price = '36.50' )
                      ( material = 'PAPER-A4' supplier = '0000100042' price = '4.40' )
                      ( material = 'TONER'    supplier = '0000100042' price = '37.00' ) ).
    environment->insert_test_data( headers ).
    environment->insert_test_data( items ).
    environment->insert_test_data( prices ).
    cut = NEW #( ).
  ENDMETHOD.

  METHOD released_orders_only.                      " 4500000003 is not released
    cl_abap_unit_assert=>assert_equals( act = lines( cut->open_items( ) ) exp = 3 ).
  ENDMETHOD.

  METHOD agreed_price_and_flag.
    DATA(rows) = cut->open_items( ).
    cl_abap_unit_assert=>assert_equals( act = rows[ 1 ]-agreed_price exp = '4.40' ).
    cl_abap_unit_assert=>assert_equals( act = rows[ 1 ]-above_agreed exp = abap_true ).
    cl_abap_unit_assert=>assert_equals( act = rows[ 3 ]-agreed_price exp = '36.50' ).        " supplier 0000100077
    cl_abap_unit_assert=>assert_equals( act = rows[ 3 ]-above_agreed exp = abap_false ).
  ENDMETHOD.

  METHOD missing_price_is_zero.
    DELETE FROM zpo_price WHERE material = 'TONER'.
    DATA(rows) = cut->open_items( ).
    cl_abap_unit_assert=>assert_equals( act = rows[ 2 ]-agreed_price exp = 0 ).
    cl_abap_unit_assert=>assert_equals( act = rows[ 2 ]-above_agreed exp = abap_false ).
  ENDMETHOD.
ENDCLASS.
```

```output
ZCL_PO_OPEN_ITEMS: ltc_open_items->released_orders_only
ZCL_PO_OPEN_ITEMS: ltc_open_items->agreed_price_and_flag
ZCL_PO_OPEN_ITEMS: ltc_open_items->missing_price_is_zero
ABAP Unit (abaplint transpiler 2.15.6, SQLite): 3 tests, 0 failed
```

**Step 5: compare old and new on the same data.** The data holds the same price rows in two orders: the key order the old database happened to return, and another order, which SAP HANA may return when the `SELECT` has no `ORDER BY`.

```json
{
  "headers": [
    {"po_number": "4500000001", "supplier": "0000100042", "status": "R"},
    {"po_number": "4500000002", "supplier": "0000100077", "status": "R"},
    {"po_number": "4500000003", "supplier": "0000100042", "status": "N"},
    {"po_number": "4500000004", "supplier": "0000100077", "status": "R"}
  ],
  "items": [
    {"po_number": "4500000001", "po_item": "00010", "material": "PAPER-A4",  "net_price": 4.70,  "quantity": 50},
    {"po_number": "4500000001", "po_item": "00020", "material": "TONER",     "net_price": 38.00, "quantity": 4},
    {"po_number": "4500000001", "po_item": "00030", "material": "STAPLER",   "net_price": 9.90,  "quantity": 2},
    {"po_number": "4500000002", "po_item": "00010", "material": "TONER",     "net_price": 36.90, "quantity": 10},
    {"po_number": "4500000002", "po_item": "00020", "material": "PAPER-A4",  "net_price": 4.60,  "quantity": 100},
    {"po_number": "4500000003", "po_item": "00010", "material": "PAPER-A4",  "net_price": 4.40,  "quantity": 5},
    {"po_number": "4500000004", "po_item": "00010", "material": "CABLE-USB", "net_price": 3.20,  "quantity": 20}
  ],
  "prices_in_key_order": [
    {"material": "PAPER-A4", "supplier": "0000100042", "price": 4.40},
    {"material": "PAPER-A4", "supplier": "0000100077", "price": 4.55},
    {"material": "STAPLER",  "supplier": "0000100042", "price": 9.90},
    {"material": "TONER",    "supplier": "0000100042", "price": 37.00},
    {"material": "TONER",    "supplier": "0000100077", "price": 36.50}
  ],
  "prices_in_another_order": [
    {"material": "TONER",    "supplier": "0000100077", "price": 36.50},
    {"material": "PAPER-A4", "supplier": "0000100042", "price": 4.40},
    {"material": "STAPLER",  "supplier": "0000100042", "price": 9.90},
    {"material": "TONER",    "supplier": "0000100042", "price": 37.00},
    {"material": "PAPER-A4", "supplier": "0000100077", "price": 4.55}
  ]
}
```

```python
# compare_old_new.py: run the legacy report and the migrated class on the same data and compare their results row by row.
# Test tooling for this chapter: both run in the abaplint transpiler on SQLite. Run: python compare_old_new.py
import json, os, shutil, subprocess, sys
from decimal import Decimal

OLD = {"program": "zecc_po_open_items", "table": "gt_out"}             # the report and its result table
NEW = {"class": "zcl_po_open_items", "method": "open_items"}
FIELDS = {"lifnr": "supplier", "ebeln": "purchase_order", "ebelp": "item", "matnr": "material",   # old -> new
          "menge": "quantity", "netpr": "net_price", "price": "agreed_price", "flag": "above_agreed"}
KEY = ("supplier", "purchase_order", "item")
TOOLS = os.path.abspath(os.environ.get("ABAP_TOOLS", "../../abaplint"))   # npm folder with @abaplint/transpiler-cli,
SHELL = sys.platform == "win32"                                         # @abaplint/runtime and @abaplint/database-sqlite

def build(old_folder):
    work = f"{TOOLS}/ch23compare"; shutil.rmtree(work, ignore_errors=True); os.makedirs(f"{work}/src")
    for folder in (old_folder, "abap", "ddic"):
        for f in os.listdir(folder):
            if "testclasses" not in f: shutil.copy(f"{folder}/{f}", f"{work}/src/{f}")
    shutil.copy("setup.mjs", work)
    json.dump({"input_folder": "src", "input_filter": [], "output_folder": "output", "libs": [], "write_unit_tests": False,
               "write_source_map": False, "options": {"ignoreSyntaxCheck": False, "addFilenames": True, "addCommonJS": True,
               "unknownTypes": "runtimeError", "setup": {"filename": "../setup.mjs", "preFunction": "setup"}}},
              open(f"{work}/abap_transpile.json", "w"))
    subprocess.run([f"{TOOLS}/node_modules/.bin/abap_transpile"], cwd=work, capture_output=True, shell=SHELL, check=True)
    prog = f"{work}/output/project/{OLD['program']}.prog.mjs"          # expose the report's result table to the driver
    code = open(prog).read().replace("export {", f"export {{{OLD['table']}, ", 1)
    open(prog, "w").write(code)
    return work

DRIVER = """
import "./output/init.mjs";
const data = JSON.parse(process.argv[2]);
const db = abap.context.databaseConnections["DEFAULT"];
for (const [table, rows] of Object.entries(data))
  for (const r of rows) {
    const cols = ["client", ...Object.keys(r)], vals = ["'000'", ...Object.values(r).map(v => typeof v === "number" ? v : `'${v}'`)];
    await db.execute(`INSERT INTO ${table} (${cols.join(", ")}) VALUES (${vals.join(", ")})`);
  }
const plain = t => t.array().map(r => Object.fromEntries(Object.entries(r.get()).map(([k, v]) => [k, v.get()])));
const old = await import("./output/project/%(program)s.prog.mjs");
await old.$main();
const cls = (await import("./output/project/%(class)s.clas.mjs")).%(class)s;
const obj = await new cls().constructor_();
console.log("\\nRESULT " + JSON.stringify({old: plain(old.%(table)s), new: plain(await obj.%(method)s())}));
"""

def norm(value):
    if isinstance(value, (int, float)): return Decimal(str(value)).normalize()
    return str(value).rstrip()

def run(work, data):
    open(f"{work}/driver.mjs", "w").write(DRIVER % {**OLD, **NEW})
    out = subprocess.run(["node", "driver.mjs", json.dumps(data)], cwd=work, capture_output=True, text=True, shell=False)
    if out.returncode: sys.exit(out.stderr[-1500:])
    result = json.loads(out.stdout.split("\nRESULT ")[-1])            # the report's WRITE list comes first
    old = {tuple(norm(r[o]) for o, n in FIELDS.items() if n in KEY): {n: norm(r[o]) for o, n in FIELDS.items()} for r in result["old"]}
    new = {tuple(norm(r[k]) for k in KEY): {k: norm(r[k]) for k in FIELDS.values()} for r in result["new"]}
    return old, new

def compare(old, new):
    problems = [f"only in old: {k}" for k in old.keys() - new.keys()] + [f"only in new: {k}" for k in new.keys() - old.keys()]
    for k in sorted(old.keys() & new.keys()):
        problems += [f"{'/'.join(k)} {f}: old '{old[k][f]}', new '{new[k][f]}'" for f in FIELDS.values() if old[k][f] != new[k][f]]
    return problems

if __name__ == "__main__":
    data = json.load(open("compare_data.json"))
    for old_folder in sys.argv[1:] or ["legacy"]:                       # the report as it was, or after a quick fix
        work = build(old_folder)
        for prices in ("prices_in_key_order", "prices_in_another_order"):
            old, new = run(work, {"zpo_header": data["headers"], "zpo_item": data["items"], "zpo_price": data[prices]})
            problems = compare(old, new)
            print(f"{old_folder}, {prices}: old {len(old)} rows, new {len(new)} rows, "
                  f"{'same' if not problems else f'{len(problems)} differences'}")
            for p in problems: print("  ", p)
```

```bash
python compare_old_new.py legacy legacy_quickfix
```

```output
legacy, prices_in_key_order: old 6 rows, new 6 rows, same
legacy, prices_in_another_order: old 6 rows, new 6 rows, 2 differences
   0000100077/4500000002/00010 agreed_price: old '0', new '36.5'
   0000100077/4500000002/00010 above_agreed: old '', new 'X'
legacy_quickfix, prices_in_key_order: old 6 rows, new 6 rows, same
legacy_quickfix, prices_in_another_order: old 6 rows, new 6 rows, same
```

- **In key order, all three versions agree.** The rewrite kept the behaviour.
- **In the other order, the old report loses the agreed price for one item, and with it the overpayment flag.** It shows 0 and no flag where the item is 0.40 above the agreed price. Nothing fails; the list is simply wrong.
- **The one-line fix and the rewrite both give the right answer.** The difference is the old report's bug, found and understood, not a change in behaviour that slipped in.
- The runner's mapping (`FIELDS`, `KEY`) is the only part you change for another report.

✅ *Verified: the old report, the quick-fixed report and the new class ran in the abaplint transpiler 2.15.6 on SQLite; 3 ABAP Unit tests passed; outputs as shown (details at the end).*

## 23.8 Toward ABAP Cloud and clean core

| ATC variant | What it is for |
|---|---|
| `ABAP_CLOUD_READINESS` | adapting existing objects in Standard ABAP to ABAP for Cloud Development; quick fixes (for example for `MOVE`) and guidance (for example for a non-released API) |
| `ABAP_CLOUD_DEVELOPMENT_DEFAULT` | code already in ABAP for Cloud Development; Piper's default |
| `ABAP_CLEAN_CORE_READINESS` | clean core analysis of ECC and S/4HANA systems, run on SAP BTP; generally available with the 2605 release (ADT 3.58 release notes) |

- **The clean core variant** behind SAP Cloud ALM's dashboard has three checks: *Allowed SAP enhancement technologies*, *Usage of APIs* and *Critical statements*.
  - Findings map to the levels from chapter 3: no finding is A, information is B, warning is C, error is D.
  - The dashboard shows *Outdated* after 4 weeks, so import results at least monthly, ideally weekly.
- **The same report under ABAP Cloud rules** (abaplint's language version check, not SAP's ATC):

```bash
npx abaplint --format standard    # with "syntax": {"version": "Cloud"}
```

```output
src/zecc_po_open_items.prog.abap[1, 1]  - Expected ENDFORM (structure) [E]
src/zecc_po_open_items.prog.abap[1, 1]  - Statement does not exist in the configured ABAP version(or a parser error), "REPORT" (parser_error) [E]
src/zecc_po_open_items.prog.abap[4, 1]  - Statement does not exist in the configured ABAP version(or a parser error), "TABLES" (parser_error) [E]
src/zecc_po_open_items.prog.abap[25, 1] - Statement does not exist in the configured ABAP version(or a parser error), "START" (parser_error) [E]
src/zecc_po_open_items.prog.abap[36, 5] - Statement does not exist in the configured ABAP version(or a parser error), "MOVE" (parser_error) [E]
src/zecc_po_open_items.prog.abap[52, 1] - Statement does not exist in the configured ABAP version(or a parser error), "ENDFORM" (parser_error) [E]
src/zecc_po_open_items.prog.abap[57, 5] - Statement does not exist in the configured ABAP version(or a parser error), "WRITE" (parser_error) [E]
... 13 more lines for the same statements cut
abaplint: 20 issue(s) found, 4 file(s) analyzed
```

- Every error is in the old report: `REPORT`, `TABLES`, `START-OF-SELECTION`, `MOVE`, `FORM` and `WRITE` don't exist in ABAP for Cloud Development. The new class has none.
- **The list itself has no place in ABAP Cloud.** Its replacement is a CDS view with a RAP service and a Fiori elements list report (chapters 19 to 21), with the class's logic in the view or behind it.
- **Released successors and wrappers** for SAP objects that aren't released are in sections 3.5 and 16.6.

## 23.9 After the conversion: SPDD, SPAU, SPAU_ENH

| Tool | Adjusts | When (with SUM) |
|---|---|---|
| `SPDD` | ABAP Dictionary objects | during the update, in the shadow system while production runs (in downtime with the Single System strategy) |
| `SPAU` | other repository objects: programs, function modules, screens, interfaces; SAP Notes first | at the end of the update |
| `SPAU_ENH` | Enhancement Framework enhancements, only where the SAP object was deleted or changed incompatibly | after `SPDD` and `SPAU`, never before |

**Steps in `SPAU`** (SAP Help, ABAP Platform 2025)
1. Create a transport request with one task per user. Each user registers it with *Set Default Transport*.
2. Adjust SAP Notes first, then the repository objects.
3. Adjust enhancements in `SPAU_ENH`.
4. Release the tasks.
5. Mark the request with *Modification Adjustment > Assign Transport*. It stays unreleased and is reused for the later systems.

**What SUM adds** (SUM 2.0 SP27 guide)
- Phase `ADJUSTCHK` lists the dictionary objects to adjust, in log `UMODPROT.<SAPSID>`.
- In `SPDD`, release the tasks but not the request, and don't activate objects in `SE11`.
- SUM exports the marked requests and registers them in `umodauto.lst`. On the later systems, phase `ADJUSTPRP` prepares the requests you enter in phase `SUMASK_SPDD_SPAU`.
- **Create at least one `Z` package before the update.** Packages can't be created during it, and an append structure may need one.

> [!WARNING]
> **⚠️ Where SPDD loses data**
> - SAP objects created by manual correction instructions from SAP Notes can be deleted by the update. They then show as deleted in `SPDD` and `SPAU`.
> - Dictionary objects among them that aren't re-created in `SPDD` can cost data (SAP Note 2513585).
> - Translations changed in `SE63` are overwritten (SAP Note 485741).

After the adjustments, run ATC locally with `S4HANA_READINESS`, then watch performance with the SQL Monitor (`SQLM`, chapter 16).

## 23.10 Reviewing fixes, including AI ones

- **Same data, same answers:** run the old-versus-new comparison for every object whose logic changed, not only the ones that look risky.
- **Put rows out of key order on purpose:** test data inserted in key order hides the HANA ordering bugs, as 23.7 showed.
- **Unit tests for the new code,** with test doubles for the database (chapter 18).
- **Read the transport diff,** the way you would read a pull request (chapter 22). With SAP's agent, start from its CSV of AI fixes and confidence scores (chapter 3).
- **ATC again,** with the readiness variant and the target clean core variant, before release.
- **Measure:** compare runtime and database calls before and after (`SQLM`, `ST05`) for the most-used objects in your worklist.

> [!IMPORTANT]
> **🏭 In production**
> - **Freeze or track ECC changes after the analysis.** Code changed in ECC after the snapshot isn't in your findings. Rerun ATC on the changed objects before the conversion.
> - **One wave, one transport, one owner.** Waves per package with a named owner keep transports reviewable and progress measurable.
> - **Archive before you delete.** Export retired packages with abapGit (chapter 22) before the deletion transport. It costs minutes and answers "where did that program go?" later.
> - **Report progress as numbers:** objects per wave, open findings, debt score (chapter 3) per package, week by week.
>
> *Added by Claude*

## 23.11 Added by Claude, not from the sources

- **Usage data finds dynamic calls that the where-used list can't.** `SUBMIT (name)` or `CALL FUNCTION name` with a variable leaves no static reference, but the call is recorded when it runs. Use both: no usage and no where-used before you retire.
- **Count findings per check, not just per object.** The largest group (often missing `ORDER BY`) is the best target for one mass quick fix run.
- **Keep the old list as a file next to the code.** A stored reference output, a "golden master", lets anyone rerun the comparison months later, long after ECC is gone.
- **Retire first, then fix.** Deleting unused code in an early wave shrinks every later count, and nobody fixes code that is about to go.

## 23.12 Interview corner

*What interviewers listen for:* scope before fixing, findings as data, proof of unchanged behaviour, and knowing which SAP tool does what.

### 🟢 Basic

<details class="qa"><summary>What are SCMON and SUSG, and why start with them?</summary>

- `SCMON` records which programs and procedures run in production; `SUSG` aggregates that over months.
- The Custom Code Migration app uses it for scoping: unused code goes into a deletion transport and is never fixed.
- Collect for about a year, so month-end and year-end jobs show up.
- **Stronger answer:** add what usage data can't see (tables, dictionary objects, other systems' RFC calls), and that you check where-used before retiring.

</details>

<details class="qa"><summary>S4HANA_READINESS_REMOTE or S4HANA_READINESS?</summary>

- `S4HANA_READINESS_REMOTE` (or `S4HANA_READINESS_<release>`) checks ECC remotely, from a central system with the Simplification Database.
- `S4HANA_READINESS` runs locally on S/4HANA and adds the check for S/4HANA-related syntax errors, for right after the conversion.
- The release-specific variants check only one target release's simplifications.
- **Stronger answer:** mention the `_NO_FLE` variants, which cut false positives when the field length extensions are not used.

</details>

### 🟡 Intermediate

<details class="qa"><summary>Pseudo comment, exemption or baseline: which, when?</summary>

- **Pseudo comment:** one statement, a reason that fits in a comment, ideally with the SAP Note that justifies it.
- **Exemption:** approved by someone else, with a scope (finding, object, package) and an expiry date. Use it when a pseudo comment can't hide the finding.
- **Baseline:** accept today's legacy findings so only new ones count.
- **Stronger answer:** name the baseline traps in the Custom Code Migration app: the project can't be deleted or re-analysed while findings are in the baseline.

</details>

<details class="qa"><summary>How do you prove a migrated report still gives the same results?</summary>

- Capture the old output on fixed data first (`SUBMIT ... EXPORTING LIST TO MEMORY`, or a stored file).
- Run the new code on the same data and compare row by row on a key, field by field.
- Include data in an order the old database never returned, to expose code that relied on it.
- **Stronger answer:** explain that a difference isn't automatically the new code's fault. In the worked example it was the old report's `BINARY SEARCH` bug, confirmed by a one-line fix that matched the new class.

</details>

### 🔴 Senior

<details class="qa"><summary>Plan the custom code migration for 20,000 objects.</summary>

- **Scope:** usage data for a year, the Custom Code Migration app, a deletion transport for the unused share.
- **Analyse:** remote ATC with the target release's readiness variant; export the findings as data and build waves per package. Run transferable quick fixes on ECC early.
- **Fix:** mass quick fixes, then manual waves with owners; AI proposals reviewed against the agent's report; exemptions with expiry dates.
- **Prove and govern:** comparison runs for changed logic, `SPDD`/`SPAU`/`SPAU_ENH` after SUM, local ATC, then clean core checks in development so no new debt arrives.
- **Stronger answer:** give the numbers you'd report weekly (objects per wave, open findings, debt score) and how you'd handle changes made in ECC after the snapshot.

</details>

> [!TIP]
> **🧩 Design question**
> A team asks you to let SAP's migration agent fix one package overnight. What do you set up so that the morning review is fast and safe?
> *Hints:* a dedicated transport, the readiness variant, a comparison runner with stored reference outputs, unit tests, the agent's CSV of confidence scores, and which findings you keep for humans.

## Cheat sheet

| Task | Where |
|---|---|
| Usage data | `SCMON` (raw, 7 days), `SUSG` (aggregate, snapshots; job `SUSG_COLLECT_FROM_SCMON`) |
| Scoping and deletion transport | Custom Code Migration app (F3191, F4198, F4199; BTP or S/4HANA 1809+) |
| Simplification Database | SAP Note 2241080, import with `SYCM` |
| Remote readiness check | `S4HANA_READINESS_<release>`, `S4HANA_READINESS_REMOTE` |
| Local check after conversion | `S4HANA_READINESS` |
| Findings as data | `POST /sap/bc/adt/api/atc/runs`, result as checkstyle (`application/vnd.sap.atc.checkstyle.v1+xml`) |
| Quick fixes on ECC | transaction `ATC`, *Upload and Run ATC Quick Fixes* (SAP Note 3756014) |
| Exemptions to BTP | `SATC_EXPORT_XMPT` |
| Modification adjustment | `SPDD`, then `SPAU` (SAP Notes first), then `SPAU_ENH` |
| ABAP Cloud and clean core | `ABAP_CLOUD_READINESS`, `ABAP_CLEAN_CORE_READINESS`, `ABAP_CLOUD_DEVELOPMENT_DEFAULT` |
| Capture an old list | `SUBMIT ... EXPORTING LIST TO MEMORY AND RETURN`, `LIST_FROM_MEMORY`, `LIST_TO_ASCI` |

## Recap

- Scope with usage data first, and know its blind spots: dictionary objects, other systems, year-end code.
- The Custom Code Migration app adds scoping, deletion transports and findings filtered by quick fix and usage on top of ATC.
- Readiness findings are data: checkstyle XML from ATC's REST API, or from abaplint for a pre-scan. A short Python script turns them into waves.
- Quick fixes first, pseudo comments for single statements, exemptions with approval and expiry, baselines for accepted legacy findings.
- Prove behaviour old against new on the same data, with rows out of key order. The worked example found a real bug in the old report.
- After SUM: `SPDD`, `SPAU`, `SPAU_ENH` in that order, then local ATC and the step toward ABAP Cloud.

## Practice

1. Add a rule to `worklist.py` that sends objects with only `info` findings to *no action*, with a test.
2. Add a third price order to `compare_data.json` and predict, before running, which rows the old report gets wrong.
3. Make `compare_old_new.py` write the old result as a reference file, and compare later runs against the file instead of rerunning the old report.
4. Rewrite the report's selection as a CDS view entity (chapter 19), point the class at it, and rerun the comparison.
5. Group the findings in `sample/` by message and list the three largest groups: the candidates for a mass quick fix.

## How this chapter was checked

- **Read in full on 21 Dec 2026:**
  - SAP Help, ABAP Platform 2025:
    - *Custom Code Migration* and its app implementation page
    - *Usage Data Collection*, *Aggregating Usage Data*, *Transferring Usage Data Between Systems*
    - *Setting Up and Performing SAP S/4HANA Custom Code Checks* and two short pages around it
    - *Adjusting Repository and ABAP Dictionary Objects* (overview and contents), *Adjusting Remaining Objects with Transaction SPAU*
    - *Custom Code Adaptation* (`ABAP_CLOUD_READINESS`)
  - SAP Help, SAP BTP ABAP environment: *Custom Code Analysis*, *Process Findings After Analysis*, *Approve ATC Exemptions*
  - SAP Help: SUM 2.0 SP27, *Modification and Enhancement Adjustment Planning*; SAP Readiness Check, *Custom Code Analysis*; ADT release notes 3.58; BTP developer's guide, clean core governance with ATC
  - ABAP keyword documentation: pseudo comments for Code Inspector, `SUBMIT` list options (read by me)
  - project "Piper": the `abapEnvironmentRunATCCheck` page and its Go source; its test file in part
  - SAP Community, three posts by SAP on custom code migration (Feb, Jun and Aug 2026), and an `SCMON` setup guide (Apr 2026)
- **Read partly:** SAP Cloud ALM, *Extensibility (System View)*: everything except the per-level object cards.
- **Not read:**
  - SAP's *Custom Code Migration Guide* (a PDF download), so the project, scoping and deletion-transport steps aren't given click by click
  - SAP Notes (they need a sign-in)
  - two SAP Learning lessons behind a sign-in
  - SAP Help's new agent pages (Nov 2026), seen only in search results
- **Run:**
  - `run_abap.py`: abaplint 2.120.149 at ABAP 7.57 and in ABAP Cloud mode, and the transpiler 2.15.6 with SQLite; 3 ABAP Unit tests passed, no syntax errors in any of the chapter's ABAP
  - `compare_old_new.py`, `worklist.py`, `test_worklist.py` with Python 3.12, outputs as shown; the chapter's own copies of them were run again from the page
  - the pre-scan and the ABAP Cloud check, with the abaplint banner cut and the ABAP Cloud output shortened to one line per statement
- **Not run:** ATC, the Custom Code Migration app, `SCMON`, `SUSG`, SUM, `SPDD`/`SPAU`/`SPAU_ENH`, Piper and the list capture program, which need an SAP system. The list capture program passed abaplint's syntax check only.
- **The sample data is mine:** object list, usage CSV and the ATC findings file. SAP documents no file format for usage data.
- **Differences in the sources, handled above:**
  - SAP Help recommends keeping `SCMON`'s raw data for 7 days; a community post recommends up to 365. The 7 days are raw data; `SUSG` keeps the long-term aggregate.
  - quick fix coverage of 40 to 60% (Feb 2026) versus transferable quick fixes covering two cases so far (Aug 2026): different tools
  - SAP Help's example target release is still 2021 on one page and 2025 on another
  - Piper's page says the object set is limited to multi-property sets, but recommends packages and software components, and its code supports both

## Sources and further reading

**SAP Help**
- *Custom Code Migration* (ABAP Platform 2025): https://help.sap.com/docs/ABAP_PLATFORM_NEW/b5670aaaa2364a29935f40b16499972d/f3b749efe0674d669fb1ecf9704fcfd3.html
- *App Implementation: Custom Code Migration*: https://help.sap.com/docs/ABAP_PLATFORM_NEW/b5670aaaa2364a29935f40b16499972d/34f67edd5f3e4c1eb00ad1943f551fb8.html
- *Usage Data Collection*: https://help.sap.com/docs/ABAP_PLATFORM_NEW/ba879a6e2ea04d9bb94c7ccd7cdac446/ca200f7002394c809d90873e19e5ac84.html
- *Aggregating Usage Data*: https://help.sap.com/docs/ABAP_PLATFORM_NEW/ba879a6e2ea04d9bb94c7ccd7cdac446/df3858e63f5743eb80b0359c5f3e19c6.html
- *Transferring Usage Data Between Systems*: https://help.sap.com/docs/ABAP_PLATFORM_NEW/ba879a6e2ea04d9bb94c7ccd7cdac446/434d52daa30f4813b8ba07db34740f2f.html
- *Setting Up and Performing SAP S/4HANA Custom Code Checks*: https://help.sap.com/docs/ABAP_PLATFORM_NEW/7bfe8cdcfbb040dcb6702dada8c3e2f0/4ca09584efaa4719b601d04eaedef1c6.html
- *Custom Code Analysis* (BTP ABAP environment): https://help.sap.com/docs/sap-btp-abap-environment/abap-environment/custom-code-migration
- *Process Findings After Analysis*: https://help.sap.com/docs/sap-btp-abap-environment/abap-environment/process-findings-after-analysis
- *Approve ATC Exemptions*: https://help.sap.com/docs/sap-btp-abap-environment/abap-environment/approve-atc-exemptions
- SAP Readiness Check, *Custom Code Analysis*: https://help.sap.com/docs/SAP_READINESS_CHECK/9ec578288b044d8cad0882155919e459/8a663d96f45944ab910c146abc669c8a.html
- *Custom Code Adaptation* (`ABAP_CLOUD_READINESS`): https://help.sap.com/docs/ABAP_PLATFORM_NEW/b5670aaaa2364a29935f40b16499972d/4da2202c5cf3405c963d9e0ddb2f5e6f.html
- ADT release notes, version 3.58: https://help.sap.com/docs/ABAP_Cloud/bbcee501b99848bdadecd4e290db3ae4/020184ced3174cdba1d414433b1679f2.html
- SAP Cloud ALM, *Extensibility (System View)*: https://help.sap.com/docs/CloudALM/877c96cf971648b09ee0d0a64f7f4fef/eaa61d6ae6744ccdb0d18820fb8998c9.html
- *Keep Clean Core Governance with ABAP Test Cockpit*: https://help.sap.com/docs/BTP/0c8c1db388f645159e134a005aaabbcf/698ddfa7ddda491894427e289a9896ca.html
- *Adjusting Remaining Objects with Transaction SPAU*: https://help.sap.com/docs/ABAP_PLATFORM_NEW/2b28ffa716c24348903f8ffbfeb81df8/a4126b64e72d4402aac34acd01efea3c.html
- SUM 2.0 SP27, *Modification and Enhancement Adjustment Planning*: https://help.sap.com/docs/SLTOOLSET/1e36b039e77d45a0b6a5dc77c15633dc/46ebfbd34e3c46918ab73cc6919971f2.html?version=sum20.27
- ABAP keyword documentation, *Pseudo Comments for Code Inspector*: https://help.sap.com/docs/ABAP_Cloud/abap-cloud-docs_abap-keyword-documentation_abap_keyword_documentation_classic/abenpseudo_comment_ci.html?version=classic_2025
- ABAP keyword documentation, *SUBMIT, list_options*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/submit-list-options

**SAP Community**
- *Custom Code Migration to SAP S/4HANA powered by SAP Joule for Developers* (Feb 2026): https://community.sap.com/t5/technology-blog-posts-by-sap/custom-code-migration-to-sap-s-4hana-powered-by-sap-joule-for-developers/ba-p/14329094
- *S/4HANA Custom Code Migration Agent* (Jun 2026): https://community.sap.com/t5/technology-blog-posts-by-sap/s-4hana-custom-code-migration-agent-accelerating-ecc-to-sap-s-4hana/ba-p/14418929
- *Automated custom code adaptation for SAP S/4HANA and SAP HANA on your SAP ERP* (Aug 2026): https://community.sap.com/t5/technology-blog-posts-by-sap/automated-custom-code-adaptation-for-sap-s-4hana-and-sap-hana-on-your-sap/ba-p/14461544
- *SCMON setup and execution guide* (Apr 2026): https://community.sap.com/t5/abap-blog-posts/scmon-setup-and-execution-guide/ba-p/14363378

**Project "Piper"**
- `abapEnvironmentRunATCCheck`: https://www.project-piper.io/steps/abapEnvironmentRunATCCheck/
- Its source: https://github.com/SAP/jenkins-library/blob/master/cmd/abapEnvironmentRunATCCheck.go

Previous: [Working in ADT and Git](working-in-adt-and-git.md) · Next: [ISLM and the ABAP AI SDK](islm-abap-ai-sdk.md)
