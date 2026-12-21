# Working in ADT and Git

*How the ABAP from chapters 17 to 21 is written, versioned and checked the way software teams outside SAP work: ADT in Eclipse and VS Code, transports and software components, abapGit and gCTS, a real abapGit repository with Git history, and a pipeline that checks every change. The pipeline's steps ran locally, and they caught a commit that broke a business rule.*

## 22.1 The toolchain in five bullets

- **ADT is the IDE.**
  - ABAP Development Tools for Eclipse is SAP's IDE for ABAP Cloud, CDS and RAP; ADT for VS Code is the newer extension
  - code stays on the server: there are no local copies and no check-in or check-out
- **Transports still move changes:**
  - on premise, changes are recorded in transport requests
  - in the BTP ABAP environment, software components are Git repositories, and "commits are transport requests"
- **abapGit puts ABAP into Git as files:** one source file and one XML metadata file per object. It's the format that open-source ABAP, abaplint and many CI setups use.
- **gCTS is SAP's Git-enabled transport system:** releasing a transport request commits the objects to a Git repository, and other systems pull from it.
- **Checks run on every change:** abaplint, ABAP Unit, ATC and the consistency checkers from chapters 20 and 21, in a pipeline instead of by hand.

```mermaid
flowchart LR
    A["ADT<br/>(Eclipse or VS Code)"] -->|"edit, activate"| S["ABAP system<br/>repository"]
    S -->|"release transport<br/>(gCTS) or stage + commit<br/>(abapGit)"| G[("Git repository<br/>abapGit format")]
    G -->|"push / pull request"| P["Pipeline<br/>abaplint, ABAP Unit,<br/>consistency, layout"]
    P -->|"green"| M["merge to main"]
    G -->|"pull"| T["Test and production<br/>systems"]
```

## 22.2 Working in ADT

**Projects:**
- An **ABAP Project** connects to an on-premise or private cloud system, usually from an SAP Logon entry: File > New > Project... > ABAP > ABAP Project.
- An **ABAP Cloud Project** connects to the BTP ABAP environment or S/4HANA Cloud Public Edition: File > New > ABAP Cloud Project, the service instance URL, then a logon in the browser.
- Each system connection is one project. One Eclipse can hold projects for several systems of different releases.

The keys an SE80 developer needs first (ADT user guide, Windows keys):

| Key | Does |
|---|---|
| Ctrl+Shift+A | Open any development object (wildcards, `type:` filters) |
| F3 / Ctrl+Click | Go to the definition |
| F2 | Element info: signature, CDS elements, documentation |
| Ctrl+Shift+G | Where-used list |
| Ctrl+1 | Quick fixes and quick assists, including refactorings |
| Ctrl+Space | Code completion; Shift+Enter inserts a full signature |
| Alt+Shift+R / Alt+Shift+M | Rename across objects / extract method |
| Ctrl+O | Quick outline |
| Shift+F1 | Format the source (pretty printer) |
| Ctrl+F2 / Ctrl+F3 | Syntax check / activate |
| Ctrl+Shift+F10 | Run ABAP Unit; Coverage As > ABAP Unit Test for coverage |
| Ctrl+Shift+F2 | Run ATC |
| F1 | ABAP keyword documentation |
| Ctrl+Shift+L | Show all shortcuts |

- **Refactoring:**
  - extract method creates a private method in the same class, with its signature, locals and exceptions generated
  - rename updates every reference
  - both show a compare preview and ask for a transport
- **Debugging:**
  - breakpoints set in ADT are external breakpoints: they stop any request for your user, including HTTP and RFC calls, but not a separate SAP GUI logon
  - the ADT debugger has no memory analysis or debugger scripting, so the SAP GUI debugger is still needed for those on premise
- **ATC exemptions** are requested on the central (active) result, not on a local run. An approver gets an email.
- **Transports:**
  - creating an object in a transportable package always asks for a transport request
  - `$TMP` and other `$` packages are never recorded
  - the Transport Organizer view lists your modifiable and released requests
- **ADT for VS Code:**
  - install it from the VS Code Extensions view by searching "ABAP Development Tools"
  - SAP's what's-new list shows it catching up release by release, for example the Transport Organizer view and ATC exemptions in version 1.2
  - the AI features (Joule) need purchased AI units (SAP Note 3740750), as in Eclipse

## 22.3 Transports, software components, abapGit and gCTS

| Tool | What it is | Where |
|---|---|---|
| Transport requests | Record changes in tasks and requests; the transport system imports them into test and production | On premise, private cloud |
| Software components | Git-based units of development in the BTP ABAP environment; the *Manage Software Components* app clones, pulls, branches and tags them | BTP ABAP environment |
| gCTS | Releasing a transport request (or task) commits the objects to Git; target systems pull, and a pull becomes a new generated transport request | ABAP Platform (on premise, private cloud) |
| abapGit | A Git client written in ABAP; objects become files, staged and committed from the system | Community version on premise (not supported by SAP); SAP's version in the BTP ABAP environment and from ADT |

- **gCTS in more detail:**
  - every commit is a full version of the software component, not a delta
  - systems have the role *development* (push) or *provided* (pull only), which replaces transport routes and a shared transport directory
  - it needs Java 17 or later on the server, an observer job and a non-empty remote repository, per SAP's prerequisites
- **abapGit in the BTP ABAP environment:**
  - SAP's preinstalled version moves code between systems, typically from on premise to cloud
  - it's usually used once; the lifecycle then stays in the system
  - imports arrive inactive, so activate CDS and dictionary objects first
  - UI artifacts travel separately
- **Pipelines for the BTP ABAP environment:** SAP's open-source project "Piper" has an ABAP environment pipeline with steps such as `abapEnvironmentPullGitRepo` (communication scenario `SAP_COM_0948`), `abapEnvironmentRunATCCheck` and `abapEnvironmentRunAUnitTest`.

## 22.4 The repository

The objects of chapters 17 to 21 as an abapGit repository: purchase order checks, data model, business object and services:

```text
repo/
  .abapgit.xml
  .gitignore
  README.md
  abaplint.json
  package.json
  .github/
    workflows/
      abap-checks.yml
  ci/
    abapgit_check.py
    check_consistency.py
    rap_consistency.py
    run_unit_tests.py
    service_consistency.py
    deps/
      cl_abap_behavior_handler.clas.abap
      cl_abap_unit_assert.clas.abap
      cx_dynamic_check.clas.abap
      cx_no_check.clas.abap
      cx_root.clas.abap
      cx_static_check.clas.abap
      cx_sy_itab_line_not_found.clas.abap
  src/
    package.devc.xml
    bo/
      package.devc.xml
      zbp_r_purchaseordertp.clas.abap
      zbp_r_purchaseordertp.clas.locals_imp.abap
      zbp_r_purchaseordertp.clas.xml
      zr_purchaseorderitemtp.ddls.asddls
      zr_purchaseorderitemtp.ddls.xml
      zr_purchaseordertp.bdef.asbdef
      zr_purchaseordertp.bdef.xml
      zr_purchaseordertp.ddls.asddls
      zr_purchaseordertp.ddls.xml
    check/
      package.devc.xml
      zcl_po_checker.clas.abap
      zcl_po_checker.clas.testclasses.abap
      zcl_po_checker.clas.xml
      zcl_po_release_policy.clas.abap
      zcl_po_release_policy.clas.testclasses.abap
      zcl_po_release_policy.clas.xml
      zcx_po_check.clas.abap
      zcx_po_check.clas.xml
      zif_po_source.intf.abap
      zif_po_source.intf.xml
    data/
      package.devc.xml
      zi_agreedprice.ddls.asddls
      zi_agreedprice.ddls.xml
      zpo_header.tabl.xml
      zpo_item.tabl.xml
      zpo_price.tabl.xml
    service/
      package.devc.xml
      za_purchaseorder.bdef.asbdef
      za_purchaseorder.bdef.xml
      za_purchaseorder.ddls.asddls
      za_purchaseorder.ddls.xml
      za_purchaseorderitem.ddls.asddls
      za_purchaseorderitem.ddls.xml
      zc_purchaseorder.bdef.asbdef
      zc_purchaseorder.bdef.xml
      zc_purchaseorder.ddls.asddls
      zc_purchaseorder.ddls.xml
      zc_purchaseorder.ddlx.asddlxs
      zc_purchaseorder.ddlx.xml
      zc_purchaseorderitem.ddls.asddls
      zc_purchaseorderitem.ddls.xml
      zc_purchaseorderitem.ddlx.asddlxs
      zc_purchaseorderitem.ddlx.xml
      zpurchaseorder_api.srvd.srvdsrv
      zpurchaseorder_api.srvd.xml
      zui_purchaseorder.srvd.srvdsrv
      zui_purchaseorder.srvd.xml
```

The repository settings and one package and one class file:

```xml
<?xml version="1.0" encoding="utf-8"?>
<asx:abap xmlns:asx="http://www.sap.com/abapxml" version="1.0">
 <asx:values>
  <DATA>
   <MASTER_LANGUAGE>E</MASTER_LANGUAGE>
   <STARTING_FOLDER>/src/</STARTING_FOLDER>
   <FOLDER_LOGIC>PREFIX</FOLDER_LOGIC>
  </DATA>
 </asx:values>
</asx:abap>
```

```xml
<?xml version="1.0" encoding="utf-8"?>
<abapGit version="v1.0.0" serializer="LCL_OBJECT_DEVC" serializer_version="v1.0.0">
 <asx:abap xmlns:asx="http://www.sap.com/abapxml" version="1.0">
  <asx:values>
   <DEVC>
    <CTEXT>Purchase order checks</CTEXT>
   </DEVC>
  </asx:values>
 </asx:abap>
</abapGit>
```

```xml
<?xml version="1.0" encoding="utf-8"?>
<abapGit version="v1.0.0" serializer="LCL_OBJECT_CLAS" serializer_version="v1.0.0">
 <asx:abap xmlns:asx="http://www.sap.com/abapxml" version="1.0">
  <asx:values>
   <VSEOCLASS>
    <CLSNAME>ZCL_PO_CHECKER</CLSNAME>
    <LANGU>E</LANGU>
    <DESCRIPT>Purchase order checker</DESCRIPT>
    <STATE>1</STATE>
    <CLSCCINCL>X</CLSCCINCL>
    <FIXPT>X</FIXPT>
    <UNICODE>X</UNICODE>
    <WITH_UNIT_TESTS>X</WITH_UNIT_TESTS>
    <ABAP_LANGU_VERSION>5</ABAP_LANGU_VERSION>
   </VSEOCLASS>
  </asx:values>
 </asx:abap>
</abapGit>
```

- **`.abapgit.xml` must sit in the repository root.**
  - `STARTING_FOLDER` (default `/src/`) is where the objects are; files outside it are ignored automatically, which is why `ci/` and the tool files need no ignore list
  - `MASTER_LANGUAGE` is still the element's name, although abapGit's UI now says "main language"
- **Folder logic has three values:**
  - **`PREFIX`:** each sub-package name starts with its parent's (`ZPO` > `ZPO_CHECK` becomes `/src/check/`), so the repository can be installed under another root package, even a local `$` package
  - **`FULL`:** any names, installed into packages of the same names
  - **`MIXED`:** the root's name is the prefix of every sub-package, without nesting the names
- **Every package folder holds a file named literally `package.devc.xml`.** Package names aren't stored; folders are mapped to packages when the repository is installed.
- **File names follow `<name>.<type>.<extension>` or `<name>.<type>.<part>.<extension>`:**
  - class includes are parts: `.clas.testclasses.abap`, `.clas.locals_imp.abap`
  - CDS, metadata extension, behavior definition and service definition sources use `.ddls.asddls`, `.ddlx.asddlxs`, `.bdef.asbdef` and `.srvd.srvdsrv`
  - every object also has its `.xml`, and namespaces become `#namespace#`
- **`ABAP_LANGU_VERSION` 5** in the class XML marks ABAP for Cloud Development (chapter 16). abapGit lists `DDLS`, `BDEF`, `DDLX`, `SRVD`, `SRVB` and `DCLS` as supported object types.
- **SAP's advice:** create objects in a system and push them, rather than writing files in Git by hand. This chapter's metadata files were written by a script for a repository that never saw a system; 22.8 says what that means.

## 22.5 abaplint as the first check

```json
{
  "global": {
    "files": "/src/**/*.*"
  },
  "dependencies": [
    {
      "folder": "/ci/deps",
      "files": "/**/*.*"
    }
  ],
  "syntax": {
    "version": {
      "release": "Newest",
      "language": "Cloud"
    },
    "errorNamespace": "^(Z|Y|LCL_|LHC_|LTC_|LTD_|LIF_)"
  },
  "rules": {
    "parser_error": true,
    "check_syntax": true,
    "cds_parser_error": true,
    "bdef_parser_error": true,
    "bdef_check_syntax": true,
    "xml_consistency": true,
    "main_file_contents": true,
    "allowed_object_naming": true,
    "local_testclass_consistency": true,
    "implement_methods": true
  }
}
```

- **`syntax.version` takes an object today:**
  - `{"release": "Newest", "language": "Cloud"}`
  - the older string form (`"Cloud"`, `"v757"`, used in chapters 17 to 21) still works but is marked deprecated
- **`dependencies`** points to the stand-ins for SAP classes, which are known to the checks but not checked themselves.
- **The rules chosen:**
  - syntax for ABAP, CDS and behavior definitions
  - `xml_consistency`, which compares the XML files with the source
  - `main_file_contents` and `allowed_object_naming`
  - test class consistency
- **`xml_consistency` found a real gap on the first run:** abapGit table files need their technical settings (`DD09L` with the size category), which chapters 18 to 21's demo tables didn't have.
- **Pin the version.** abaplint doesn't use semantic versioning, so a new release can bring new findings. `abaplint -d` prints a configuration with every rule (259 in 2.120.149), a good list to choose from.

## 22.6 The pipeline

```json
{
  "name": "zpo",
  "private": true,
  "devDependencies": {
    "@abaplint/cli": "2.120.149",
    "@abaplint/transpiler-cli": "2.15.6",
    "@abaplint/runtime": "2.15.6"
  }
}
```

```yaml
name: ABAP checks
on:
  push:
  pull_request:
jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install the pinned ABAP tools
        run: npm install
      - name: abaplint (syntax, CDS, behavior definitions, abapGit XML)
        run: npx abaplint
      - name: ABAP Unit through the transpiler
        run: python ci/run_unit_tests.py
      - name: RAP and service consistency
        run: python ci/check_consistency.py
      - name: abapGit repository layout
        run: python ci/abapgit_check.py
```

```python
# ci/run_unit_tests.py: run the ABAP Unit tests of the check package with the abaplint transpiler (no SAP system)
import json, os, shutil, subprocess, sys

build = "build/unit"
shutil.rmtree(build, ignore_errors=True)
os.makedirs(f"{build}/src")
for folder in ("src/check", "ci/deps"):                     # the code under test and the SAP stand-ins
    for name in os.listdir(folder):
        if name.endswith(".abap"):
            shutil.copy(f"{folder}/{name}", f"{build}/src/{name}")
json.dump({"input_folder": "src", "input_filter": [], "output_folder": "output", "libs": [],
           "write_unit_tests": True, "write_source_map": False,
           "options": {"ignoreSyntaxCheck": False, "addFilenames": True, "addCommonJS": True,
                       "unknownTypes": "runtimeError"}}, open(f"{build}/abap_transpile.json", "w"))
shell = sys.platform == "win32"
transpile = subprocess.run("npx abap_transpile", cwd=build, shell=True, capture_output=True, text=True)
if transpile.returncode != 0:
    print(transpile.stdout[-2000:], transpile.stderr[-2000:])
    sys.exit(1)
run = subprocess.run("node output/index.mjs --keep-going", cwd=build, shell=True, capture_output=True, text=True)
tests = [l for l in run.stdout.splitlines() if ": running " in l]
failed = [l for l in tests if l.endswith(", FAILED")]
print(f"ABAP Unit: {len(tests) - len(failed)} tests run, {len(failed)} failed")
for line in failed + [l for l in run.stdout.splitlines() if l.startswith("    FAILED")]:
    print("  ", line.strip())
sys.exit(1 if failed or run.returncode not in (0, 1) else 0)
```

```python
# ci/check_consistency.py: the RAP and service consistency checks of chapters 20 and 21, on this repository
import re, sys
from rap_consistency import check
from service_consistency import check_service

draft_tables = re.findall(r"draft table (\w+)", open("src/bo/zr_purchaseordertp.bdef.asbdef").read())
problems = [p for p in check("src/bo", "src/data")
            # draft tables are generated in the system by ADT's quick fix; this teaching repository has none
            if not any(f"table {t} does not exist" in p for t in draft_tables)]
problems += check_service("src/bo", "src/service")
print("consistency:", "no problems" if not problems else "")
for p in problems:
    print("  ", p)
sys.exit(1 if problems else 0)
```

- **Four checks, in order of cost:**
  1. abaplint: syntax of everything, at ABAP Cloud
  2. ABAP Unit of the check package, through the transpiler (chapter 17)
  3. the RAP and service consistency checks (chapters 20 and 21)
  4. the abapGit layout (22.7)
- **One fix to chapter 20's checker.** On this draft-enabled business object, the checker treated draft actions and the `Prepare` block as operations needing handler methods; the framework implements those. The repository's copy changes six lines:

```text
--- chapter 20
+++ repository
+def own_operations(body: str) -> str:
+    """The body without draft actions and the Prepare block: the framework implements those, not handler methods."""
+    body = re.sub(r"draft determine action \w+\s*\{.*?\}", "", body, flags=re.S)
+    return re.sub(r"draft action [^;]*;", "", body)
+
-                    re.findall(r"\b(validation|determination|action)\b(?:\s*\([^)]*\))?\s+(\w+)", body)},
+                    re.findall(r"\b(validation|determination|action)\b(?:\s*\([^)]*\))?\s+(\w+)", own_operations(body))},
```

- **Why these checks:** they need no SAP system, so they run on any CI service in seconds. On a real landscape, the ATC and ABAP Unit runs on the system (Piper's steps, or gCTS's quality checks) come after them.

GitHub Actions doesn't run here, so this runner executes the workflow's `run:` steps on a copy of the repository:

```python
# run_workflow_locally.py: run the `run:` steps of a GitHub Actions workflow on a copy of the repository,
# so a pipeline can be tried before pushing (test tooling; `uses:` steps are GitHub's own actions)
import json, os, shutil, subprocess, sys, _winapi
import yaml

TOOLS = os.path.abspath("../../abaplint")                  # where the pinned npm packages are installed here

def installed(package):
    return json.load(open(f"{TOOLS}/node_modules/{package}/package.json"))["version"]

def run_workflow(repo: str, workflow: str, label: str) -> bool:
    checkout = os.path.join(TOOLS, "ci-run", label)
    shutil.rmtree(checkout, ignore_errors=True)
    shutil.copytree(repo, checkout, ignore=shutil.ignore_patterns(".git", "node_modules", "build"))
    _winapi.CreateJunction(f"{TOOLS}/node_modules", f"{checkout}/node_modules")
    steps = yaml.safe_load(open(os.path.join(repo, workflow)))["jobs"]["checks"]["steps"]
    print(f"--- {label}")
    ok = True
    for step in steps:
        if "uses" in step:
            continue                                        # checkout, Node and Python setup: done by GitHub
        name = step.get("name", step["run"])
        if step["run"].strip() == "npm install":            # here: compare the installed versions with the pins
            pins = json.load(open(os.path.join(repo, "package.json")))["devDependencies"]
            same = all(installed(p) == v for p, v in pins.items())
            print(f"{'PASS' if same else 'FAIL'}  {name} (local: pinned versions already installed)")
            ok &= same
            continue
        result = subprocess.run(step["run"], cwd=checkout, shell=True, capture_output=True, text=True)
        passed = result.returncode == 0
        ok &= passed
        lines = [l for l in result.stdout.splitlines() if l.strip()]
        print(f"{'PASS' if passed else 'FAIL'}  {name}: {lines[-1].strip() if passed and lines else ''}")
        if not passed:
            for line in lines[-4:]:
                print("        " + line.strip())
            break                                           # like GitHub: later steps are skipped
    shutil.rmtree(checkout, ignore_errors=True)
    return ok
```

The repository's history, with the pipeline run at three commits:

```python
# ci_demo.py: build the repository's Git history and run its pipeline at three commits (test tooling)
import os, shutil, stat, subprocess
from run_workflow_locally import run_workflow

WORK = os.path.abspath("demo_repo")
ENV = {**os.environ, "GIT_AUTHOR_NAME": "ZPO Developer", "GIT_AUTHOR_EMAIL": "dev@example.com",
       "GIT_COMMITTER_NAME": "ZPO Developer", "GIT_COMMITTER_EMAIL": "dev@example.com"}

def remove(path):                                       # Git marks object files read-only on Windows
    shutil.rmtree(path, onexc=lambda f, p, e: (os.chmod(p, stat.S_IWRITE), f(p)))

def git(*args, date="2026-12-21T10:00:00"):
    out = subprocess.run(["git", *args], cwd=WORK, capture_output=True, text=True,
                         env={**ENV, "GIT_AUTHOR_DATE": date, "GIT_COMMITTER_DATE": date})
    return out.stdout.strip()

def set_tolerance(value):
    path = os.path.join(WORK, "src/check/zcl_po_checker.clas.abap")
    text = open(path, encoding="utf-8").read()
    old = next(l for l in text.splitlines() if "CONSTANTS tolerance_percent" in l)
    new = old.split("VALUE")[0] + f"VALUE '{value}'."
    open(path, "w", encoding="utf-8", newline="\n").write(text.replace(old, new))

if os.path.exists(WORK):
    remove(WORK)
shutil.copytree("repo", WORK, ignore=shutil.ignore_patterns("build", "node_modules", "__pycache__"))
git("init", "-q", "-b", "main")
git("add", ".")
git("commit", "-q", "-m", "Purchase order checks, data model, business object and services")
run_workflow(WORK, ".github/workflows/abap-checks.yml", "main")

git("switch", "-q", "-c", "feature/tighter-tolerance")
set_tolerance("1.00")
git("commit", "-q", "-am", "Tighter price tolerance: 1%", date="2026-12-21T10:05:00")
run_workflow(WORK, ".github/workflows/abap-checks.yml", "feature, 1%")

set_tolerance("3.00")
git("commit", "-q", "-am", "Price tolerance 3%, as agreed with purchasing", date="2026-12-21T10:10:00")
run_workflow(WORK, ".github/workflows/abap-checks.yml", "feature, 3%")

git("switch", "-q", "main")
git("merge", "-q", "--no-ff", "feature/tighter-tolerance", "-m", "Merge feature/tighter-tolerance", date="2026-12-21T10:15:00")
print("--- history")
print(git("log", "--graph", "--format=%s"))
print("--- what the merge changed")
print(git("diff", "--stat", "HEAD~1", "HEAD"))
print(git("diff", "-U0", "HEAD~1", "HEAD", "--", "src/check/zcl_po_checker.clas.abap").split("@@")[-1].strip())
remove(WORK)
```

Output:

```text
--- main
PASS  Install the pinned ABAP tools (local: pinned versions already installed)
PASS  abaplint (syntax, CDS, behavior definitions, abapGit XML): abaplint: 0 issue(s) found, 49 file(s) analyzed
PASS  ABAP Unit through the transpiler: ABAP Unit: 10 tests run, 0 failed
PASS  RAP and service consistency: consistency: no problems
PASS  abapGit repository layout: abapGit layout: no problems
--- feature, 1%
PASS  Install the pinned ABAP tools (local: pinned versions already installed)
PASS  abaplint (syntax, CDS, behavior definitions, abapGit XML): abaplint: 0 issue(s) found, 49 file(s) analyzed
FAIL  ABAP Unit through the transpiler: 
        ABAP Unit: 10 tests run, 1 failed
        ZCL_PO_CHECKER: running ltc_po_checker->small_deviation_is_warning, FAILED
        FAILED: expected [W] but got [E]
--- feature, 3%
PASS  Install the pinned ABAP tools (local: pinned versions already installed)
PASS  abaplint (syntax, CDS, behavior definitions, abapGit XML): abaplint: 0 issue(s) found, 49 file(s) analyzed
PASS  ABAP Unit through the transpiler: ABAP Unit: 10 tests run, 0 failed
PASS  RAP and service consistency: consistency: no problems
PASS  abapGit repository layout: abapGit layout: no problems
--- history
*   Merge feature/tighter-tolerance
|\  
| * Price tolerance 3%, as agreed with purchasing
| * Tighter price tolerance: 1%
|/  
* Purchase order checks, data model, business object and services
--- what the merge changed
src/check/zcl_po_checker.clas.abap | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
CLASS zcl_po_checker DEFINITION PUBLIC FINAL CREATE PRIVATE.
-    CONSTANTS tolerance_percent TYPE p LENGTH 5 DECIMALS 2 VALUE '5.00'.
+    CONSTANTS tolerance_percent TYPE p LENGTH 5 DECIMALS 2 VALUE '3.00'.
```

✅ *Verified: run with Python 3.12, Git 2.55 and the pinned abaplint packages (details at the end).*

- **The 1% commit failed exactly where it broke a rule.** Chapter 17's test expects a 6.8% deviation to be a warning. With a 1% tolerance the error threshold drops to 4%, so it became an error, and the pipeline stopped before the later checks.
- **The 3% commit passed, then the branch was merged.** The history keeps both attempts, which is the record a reviewer needs.
- **What the local run doesn't prove:**
  - GitHub's own actions (`checkout`, `setup-node`, `setup-python`) weren't run, and the `npm install` step was replaced by checking that the pinned versions are installed
  - the action versions shown (`@v4`, `@v5`) should be the ones you've checked

## 22.7 A Python checker for abapGit repositories

```python
# ci/abapgit_check.py: check that a repository has the layout abapGit expects
import os, re, sys
import xml.etree.ElementTree as ET

MAIN_SOURCE = {"clas": ".clas.abap", "intf": ".intf.abap", "prog": ".prog.abap", "ddls": ".ddls.asddls",
               "ddlx": ".ddlx.asddlxs", "dcls": ".dcls.asdcls", "bdef": ".bdef.asbdef", "srvd": ".srvd.srvdsrv"}
KNOWN = set(MAIN_SOURCE) | {"devc", "tabl", "dtel", "doma", "ttyp", "fugr", "srvb", "xslt", "msag", "nrob", "susc", "suso"}
NAME = re.compile(r"^(?P<obj>[^.]+)\.(?P<type>[a-z0-9]{4})(?:\.(?P<part>[a-z0-9_]+))?\.(?P<ext>[a-z]+)$")

def check(root: str) -> list[str]:
    problems = []
    settings = os.path.join(root, ".abapgit.xml")
    if not os.path.exists(settings):
        return [".abapgit.xml is missing in the repository root"]
    data = ET.parse(settings).getroot().find(".//DATA")
    language, start, logic = (data.findtext(k) for k in ("MASTER_LANGUAGE", "STARTING_FOLDER", "FOLDER_LOGIC"))
    if not language:
        problems.append(".abapgit.xml: MASTER_LANGUAGE is missing")
    if logic not in ("PREFIX", "FULL", "MIXED"):
        problems.append(f".abapgit.xml: FOLDER_LOGIC is {logic!r}, not PREFIX, FULL or MIXED")
    base = os.path.join(root, (start or "/src/").strip("/"))
    if not os.path.isdir(base):
        return problems + [f"starting folder {start} does not exist"]

    seen = {}
    for folder, _, files in os.walk(base):
        rel = os.path.relpath(folder, root).replace(os.sep, "/")
        objects = [f for f in files if f != "package.devc.xml"]
        if objects and "package.devc.xml" not in files:
            problems.append(f"{rel}: no package.devc.xml, so abapGit can't map the folder to a package")
        for f in files:
            if f == "package.devc.xml":
                continue
            if f in seen:                                   # abapGit: "Multiple files with same filename"
                problems.append(f"{f}: in {seen[f]} and {rel}; file names must be unique")
            seen[f] = rel
            m = NAME.match(f)
            if not m:
                problems.append(f"{rel}/{f}: not in the form <name>.<type>[.<part>].<extension>")
                continue
            if f != f.lower():
                problems.append(f"{rel}/{f}: abapGit writes file names in lower case")
            obj, kind = m.group("obj"), m.group("type")
            if kind not in KNOWN:
                problems.append(f"{rel}/{f}: unknown object type {kind}")
            if m.group("ext") != "xml" and f"{obj}.{kind}.xml" not in files:
                problems.append(f"{rel}/{f}: no {obj}.{kind}.xml next to it; all files of an object belong in one folder")
            if m.group("ext") == "xml" and not m.group("part"):
                serializer = ET.parse(os.path.join(folder, f)).getroot().get("serializer", "")
                if serializer != f"LCL_OBJECT_{kind.upper()}":
                    problems.append(f"{rel}/{f}: serializer {serializer!r} doesn't match type {kind.upper()}")
                if kind in MAIN_SOURCE and f"{obj}{MAIN_SOURCE[kind]}" not in files:
                    problems.append(f"{rel}/{f}: the main source {obj}{MAIN_SOURCE[kind]} is missing")
    return sorted(problems)

if __name__ == "__main__":
    found = check(sys.argv[1] if len(sys.argv) > 1 else ".")
    print("abapGit layout:", "no problems" if not found else "")
    for p in found:
        print("  ", p)
    sys.exit(1 if found else 0)
```

On the repository and on six broken copies:

```python
# try_abapgit_check.py: run ci/abapgit_check.py on the repository and on broken copies of it (test tooling)
import os, shutil, sys, tempfile
sys.path.insert(0, "repo/ci")
from abapgit_check import check

def edit(root, path, old, new):
    full = os.path.join(root, path)
    text = open(full, encoding="utf-8").read()
    assert old in text, old
    open(full, "w", encoding="utf-8").write(text.replace(old, new, 1))

MISTAKES = [
    ("a package folder without package.devc.xml", lambda r: os.remove(f"{r}/src/data/package.devc.xml")),
    ("an object split over two folders", lambda r: shutil.move(f"{r}/src/check/zcl_po_checker.clas.xml", f"{r}/src/data/")),
    ("the same file in two folders", lambda r: shutil.copy(f"{r}/src/data/zi_agreedprice.ddls.xml", f"{r}/src/bo/")),
    ("a folder logic abapGit doesn't know", lambda r: edit(r, ".abapgit.xml", "PREFIX", "PREFX")),
    ("a file name in upper case", lambda r: os.rename(f"{r}/src/check/zif_po_source.intf.abap", f"{r}/src/check/ZIF_PO_SOURCE.intf.abap")),
    ("metadata with the wrong serializer", lambda r: edit(r, "src/service/zui_purchaseorder.srvd.xml", "LCL_OBJECT_SRVD", "LCL_OBJECT_DDLS")),
]

print("repository as written:", check("repo") or "no problems")
for label, damage in MISTAKES:
    with tempfile.TemporaryDirectory() as tmp:
        shutil.copytree("repo", f"{tmp}/repo", ignore=shutil.ignore_patterns("build", "node_modules", "__pycache__"))
        damage(f"{tmp}/repo")
        print(f"{label}:", "; ".join(check(f"{tmp}/repo")) or "NOT FOUND")
```

Output:

```text
repository as written: no problems
a package folder without package.devc.xml: src/data: no package.devc.xml, so abapGit can't map the folder to a package
an object split over two folders: src/check/zcl_po_checker.clas.abap: no zcl_po_checker.clas.xml next to it; all files of an object belong in one folder; src/check/zcl_po_checker.clas.testclasses.abap: no zcl_po_checker.clas.xml next to it; all files of an object belong in one folder; src/data/zcl_po_checker.clas.xml: the main source zcl_po_checker.clas.abap is missing
the same file in two folders: src/bo/zi_agreedprice.ddls.xml: the main source zi_agreedprice.ddls.asddls is missing; zi_agreedprice.ddls.xml: in src/bo and src/data; file names must be unique
a folder logic abapGit doesn't know: .abapgit.xml: FOLDER_LOGIC is 'PREFX', not PREFIX, FULL or MIXED
a file name in upper case: src/check/ZIF_PO_SOURCE.intf.abap: abapGit writes file names in lower case; src/check/ZIF_PO_SOURCE.intf.abap: no ZIF_PO_SOURCE.intf.xml next to it; all files of an object belong in one folder; src/check/zif_po_source.intf.xml: the main source zif_po_source.intf.abap is missing
metadata with the wrong serializer: src/service/zui_purchaseorder.srvd.xml: serializer 'LCL_OBJECT_DDLS' doesn't match type SRVD
```

✅ *Verified: run with Python 3.12; abaplint reported none of the six mistakes (details at the end).*

- **What it checks:**
  - `.abapgit.xml` (main language, folder logic)
  - a `package.devc.xml` per package folder
  - unique file names
  - every source file next to its XML
  - the serializer matching the object type
  - the main source present
  - lowercase names
- **Where the rules come from:**
  - abapGit's documentation on repository settings and on folders and file names, including its own error texts ("Multiple files with same filename", files of one object in different folders)
  - abapGit's test repositories for the exact file names
- **Its limits:**
  - it doesn't know every object type's parts, can't check the folder-logic package names (they aren't stored), and reads no file contents beyond the XML root
  - abapGit itself, when it pulls into a system, is the final check

## 22.8 Code review for ABAP

| Look at | Because |
|---|---|
| The diff of source files | The change itself; abapGit makes it reviewable line by line |
| XML metadata changes | A changed `ABAP_LANGU_VERSION`, category or description changes behavior or contracts |
| Behavior definitions and projections | Operations, `use` statements and draft actions decide what consumers can do (chapters 20 and 21) |
| Tests in the same change | A rule change without a test change, like the tolerance here, needs a reason |
| Pipeline result | Red stops the merge; green means syntax, tests and names agree, not that the logic is right |

- **Hand-written metadata is a risk.** This chapter's XML files came from a script. A repository pushed from a system has abapGit's own files, for example the generated draft tables this one lacks, so `ci/check_consistency.py` notes that exception explicitly.
- **AI-written ABAP gets the same review.** The checks in this pipeline catch the naming and layout mistakes that generated code tends to have (chapters 20 and 21 showed abaplint missing them).

> [!WARNING]
> **⚠️ Pitfalls with ABAP and Git**
> - **Files in the wrong folder or without their XML break the pull, not the push.** Check the layout in the pipeline.
> - **abapGit's background mode stores Git credentials in plain text.** Use it only with a technical user and tokens limited to that repository.
> - **A new abaplint release can turn a green pipeline red.** Pin the version and update it on purpose.
> - **gCTS commits are full versions.** A pull into a target system creates a new transport request with a different number than the original.
> - **On premise, published service bindings don't travel with the code** (chapter 21). Plan the Gateway steps separately.

## 22.9 In production

| Concern | Practice |
|---|---|
| Source of truth | On premise: the system plus transports, with gCTS or abapGit mirroring to Git; BTP ABAP environment: software components |
| Branches | Short-lived feature branches, reviewed pull requests, a protected `main` that only takes green pipelines |
| Pipeline | Offline checks (abaplint, transpiler tests, consistency, layout) on every push; ATC and ABAP Unit on a system before transport or pull |
| Versions | Pin abaplint and transpiler versions; update them in their own commits |
| Security | Tokens per repository, technical users for automation, no credentials in the repository |
| Tools | ADT for Eclipse as the main IDE; ADT for VS Code where its features cover the work; SAP GUI only where still needed |

## 22.10 Added by Claude, not from the sources

- **Make the pipeline's slowest check the last one.** Cheap checks first give feedback in seconds; this pipeline's order (lint, tests, consistency, layout) does that.
- **Keep the stand-ins for SAP classes in the repository, not in the pipeline script.** They're versioned with the tests that need them, and reviewers see when one changes.
- **Write the business reason into the commit message.** "Price tolerance 3%, as agreed with purchasing" answers the auditor's question that a bare "change tolerance" leaves open.
- **Run the pipeline locally before pushing.** A runner like `run_workflow_locally.py` saves a round trip, and teams can use the same steps in any CI service.

## 22.11 Interview corner

**What interviewers listen for:** how ABAP code is versioned in practice, the difference between abapGit and gCTS, what a pipeline can check without a system, and review habits.

### 🟢 Basic

<details class="qa"><summary>How is ADT different from SE80?</summary>

- ADT is an Eclipse (or VS Code) client to the ABAP system; code stays on the server, with syntax check and where-used running there.
- It's required for CDS, behavior definitions and ABAP Cloud; it adds quick fixes, refactoring, ATC and ABAP Unit in the editor.
- *Stronger answer:* breakpoints are external and user-wide, and the debugger lacks memory analysis and scripting, so SAP GUI remains for those on premise.

</details>

<details class="qa"><summary>What is abapGit, and what does a repository look like?</summary>

- A Git client written in ABAP that writes objects as files: source plus XML metadata per object, under a starting folder.
- `.abapgit.xml` in the root holds the main language, starting folder and folder logic; each package folder has `package.devc.xml`.
- *Stronger answer:* abapGit's format is what abaplint and most ABAP CI tools read; SAP's own version runs in the BTP ABAP environment.

</details>

### 🟡 Intermediate

<details class="qa"><summary>abapGit or gCTS?</summary>

- gCTS ties Git to transports: releasing a request commits; target systems pull and get a generated transport request.
- abapGit is a client you stage and commit from; on premise the community version isn't supported by SAP.
- *Stronger answer:* in the BTP ABAP environment, software components are the Git-based lifecycle and abapGit is mainly for moving code in.

</details>

<details class="qa"><summary>What can a pipeline check without an SAP system?</summary>

- Syntax of ABAP, CDS and behavior definitions, XML consistency (abaplint).
- Unit tests of plain ABAP classes through the transpiler.
- Names across behavior definitions, views and services; repository layout.
- *Stronger answer:* ATC with SAP's checks, real ABAP Unit with database doubles and activation need a system, so they follow before transport or pull.

</details>

### 🔴 Senior

<details class="qa"><summary>Introduce Git and CI for an ABAP team on S/4HANA on premise.</summary>

- Decide the source of truth: transports stay; gCTS or abapGit mirrors packages to Git; one repository per software component or package hierarchy.
- Pipeline: offline checks on every push, ATC and ABAP Unit on the development system before release; pinned tool versions.
- Branching and review rules that fit transports: short-lived branches, review before release, no parallel changes to the same object.
- *Stronger answer:* start with the read-only mirror and offline checks, measure findings, then move reviews into pull requests once the team trusts the flow.

</details>

> [!TIP]
> **🧩 Design question:** Two developers change the same purchase order class in parallel, one for a bug fix that must go live this week, one for a new rule next month. Design the branches, transports and pipeline so both land safely.

## Cheat sheet

| Need | Form |
|---|---|
| Repository settings | `.abapgit.xml` in the root: `MASTER_LANGUAGE`, `STARTING_FOLDER` (`/src/`), `FOLDER_LOGIC` (`PREFIX`/`FULL`/`MIXED`) |
| Package folder | `package.devc.xml` in every folder |
| Object files | `zcl_x.clas.abap` + `zcl_x.clas.xml`; parts like `zcl_x.clas.testclasses.abap`; CDS `.ddls.asddls` |
| Lint | `abaplint.json`, `"version": {"release": "Newest", "language": "Cloud"}`, `npx abaplint` |
| Default config | `abaplint -d > abaplint.json`, then choose rules |
| Tests without a system | Transpiler: `npx abap_transpile`, then `node output/index.mjs` |
| ADT basics | Ctrl+Shift+A open, F2 info, Ctrl+1 fix, Ctrl+Shift+F10 tests, Ctrl+Shift+F2 ATC |
| BTP pipeline steps | Piper: `abapEnvironmentPullGitRepo`, `abapEnvironmentRunATCCheck`, `abapEnvironmentRunAUnitTest` |

## Recap

- ADT is the IDE; code stays on the server, and Git is a layer on top.
- Transports, software components, gCTS and abapGit are four ways changes move; know which your landscape uses.
- abapGit's format (settings, package files, source plus XML) is what tools and pipelines read.
- A pipeline without a system checks syntax, tests, names and layout in seconds; system checks follow.
- Commit messages, reviews and pinned tools make the history useful.

## Practice

1. Add a step to the workflow that runs `ci/abapgit_check.py` only when files under `src/` change.
2. Break `zcl_po_release_policy` so its test fails, and confirm that `ci_demo.py`'s runner stops at the unit test step.
3. Extend `abapgit_check.py` to check that every class with a `.clas.testclasses.abap` has `WITH_UNIT_TESTS` set in its XML.
4. Write the `.pipeline/config.yml` entries Piper's `abapEnvironmentPullGitRepo` would need for this repository's software component, using its documented parameters.

## How this chapter was checked

- **Read in full on 20 Dec 2026:**
  - SAP Help, ADT user guide (client 3.62):
    - about the guide, getting started, keyboard shortcuts
    - creating ABAP projects, from SAP Logon, ABAP Cloud projects
    - refactorings, quick assists, renaming, extracting methods
    - ABAP Unit, coverage, ATC exemptions
    - breakpoints, ADT versus SAP GUI debugging
    - transport organizer concepts, transport requests
  - SAP Help, ADT for VS Code: overview, installation, what's new
  - SAP Help, gCTS (ABAP Platform 2025 FPS02): concept, commits, prerequisites
  - SAP Help, ABAP environment: development overview, *Manage Software Components*, *Working with abapGit*
  - abapGit documentation: repository settings (`.abapgit.xml`), folders and file names, online and offline repositories, stage and commit, background mode, supported object types (partly)
  - abaplint: README, getting started, CI documentation, rules site, version definitions
  - SAP Learning, S4D400: preparing the environment, developing the first application
  - SAP Community, gCTS explained (Jun 2026)
  - project "Piper": ABAP environment pipeline, `abapEnvironmentPullGitRepo`
  - GitHub, abapGit's test repository for service definitions (`.abapgit.xml`, `.srvd.srvdsrv`, `.srvd.xml`), read by me
- **Confirmed in abaplint's own source:** the file extensions for class includes, interfaces, CDS (`.asddls`), metadata extensions (`.asddlxs`) and behavior definitions (`.asbdef`), `package.devc.xml`, and the class and interface XML elements.
- **Not read:**
  - ADT pages on formatting, where-used and quick fixes
  - ADT for VS Code's supported object types (so its gaps against Eclipse aren't stated)
  - gCTS use cases, BTP transport mechanisms
  - abapGit's pages on branches, packages and namespaces
- **Run:**
  - `ci_demo.py` (Git history and the pipeline at three commits), `try_abapgit_check.py`, `show_tree.py` and `show_fix.py` with Python 3.12 and Git 2.55, outputs as shown
  - abaplint 2.120.149 and the transpiler 2.15.6 ran inside the pipeline steps
  - the repository passes all four checks
  - abaplint reported none of the six layout mistakes in 22.7, confirmed one by one
- **Not run:**
  - GitHub Actions itself, ADT, gCTS, the *Manage Software Components* app and Piper, which need GitHub or an SAP system
  - the repository was never pulled into an SAP system, and its XML metadata was written by a script
- **Differences in SAP's material, handled above:**
  - abapGit's docs name three folder logics where older guides name two
  - abaplint's CI example uses outdated action versions
  - an SAP Community post says abapGit can't be used in SAP's public cloud, while abapGit's docs and SAP Help describe SAP's own version there
  - the BTP ABAP environment is also called "SAP Business AI Platform, ABAP environment" in current SAP Help

## Sources and further reading

**SAP Help**
- ADT user guide, *Getting Started*: https://help.sap.com/docs/abap-cloud/abap-development-tools-user-guide/getting-started
- ADT user guide, *Keyboard Shortcuts*: https://help.sap.com/docs/abap-cloud/abap-development-tools-user-guide/keyboard-shortcuts-for-abap-development
- ADT for VS Code: https://help.sap.com/docs/abap-cloud/abap-development-tools-for-visual-studio-code/abap-development-tools-for-visual-studio-code
- *gCTS - Concept*: https://help.sap.com/docs/ABAP_PLATFORM_NEW/4a368c163b08418890a406d413933ba7/3c24c83b2c0a4eee83cac387f96905ee.html
- *Manage Software Components*: https://help.sap.com/docs/sap-btp-abap-environment/abap-environment/manage-software-components
- *Working with abapGit*: https://help.sap.com/docs/sap-btp-abap-environment/abap-environment/working-with-abapgit

**abapGit, abaplint, Piper**
- abapGit, *Repository settings*: https://docs.abapgit.org/user-guide/repo-settings/dot-abapgit.html
- abapGit, *Folders and file names*: https://docs.abapgit.org/user-guide/reference/folders-filenames.html
- abaplint: https://github.com/abaplint/abaplint
- project "Piper", ABAP environment pipeline: https://www.project-piper.io/pipelines/abapEnvironment/introduction/

Previous: [OData V4 services and Fiori elements from RAP](odata-v4-fiori-elements-rap.md) · Next: [Custom code migration](custom-code-migration.md)
