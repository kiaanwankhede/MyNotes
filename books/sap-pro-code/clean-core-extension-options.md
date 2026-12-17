# Clean core and extension options: on-stack ABAP vs side-by-side BTP

*What clean core means since SAP's level model, how released APIs and release contracts work, what to do when no released API exists, how companies govern it with ATC, how SAP's new AI agents move ECC code, and where an AI feature should live.*

## 3.1 What clean core means

- SAP's definition: a private-cloud S/4HANA system has a clean core when it is "up to date, documented, unmodified, consistent, efficient", with custom extensions decoupled from SAP's code (SAP Community blog, Aug 2025).
- SAP's whitepaper (2026 edition) frames it as five guiding principles:

| Principle | Goal | Measured by (RISE dashboard) |
|---|---|---|
| Business processes | Stay competitive while reducing complexity | Fit-to-standard adoption |
| **Extensibility** | Decouple extensions from the standard: no modifications | **Technical debt score**; custom objects by level A–D |
| Data | Control data to current standards | Volume, unused data, redundant indexes |
| Integration | Released APIs and event-based integration | Stability, error rates, standard API use |
| Operations | Effective and efficient operations | System health, jobs, exceptions |

- **Where it applies:** SAP Cloud ERP Private (which includes S/4HANA Cloud Private Edition) and on-premise S/4HANA. Public-cloud S/4HANA cannot be changed in its source at all, only extended.
- **How it is measured** (SAP blog, Sep 2026):
  - The **RISE with SAP Methodology dashboard** in SAP Cloud ALM shows a *clean core share* (objects per level) and a *technical debt score*.
  - They are collected daily from ATC, SAP Readiness Check and usage data, and feed RISE quality gates. ECC is not supported there.
- **For an ECC developer:** modifications, implicit enhancements and Z-programs reading and writing SAP tables were normal in ECC. Clean core is the rulebook for how much of that you may still do.

## 3.2 The four clean core levels (A to D)

In August 2025 SAP replaced its three-tier model with four levels: a maturity model, not a "clean or dirty" label, with rules for classic ABAP too.

| Level | SAP's name | What it allows | ECC-style example | ATC finding |
|---|---|---|---|---|
| **A** | Extend with SAP Build (and Joule Studio) | Only **released** APIs and extension points, with a stability contract | A released CDS view such as `I_BusinessPartner`; a released BAdI | None |
| **B** | Leverage classic APIs | APIs SAP has nominated as *classic*: no contract, long reliable use | `BAPI_PO_CREATE1`; ALV with `CL_SALV*`; a user exit | Priority 3 (info) |
| **C** | Access internal objects | Anything SAP hasn't classified: may change in any release | An internal function module; **reading** an SAP table; `SUBMIT` of an SAP program | Priority 2 (warning) |
| **D** | Not recommended | Objects marked *no API*, and techniques that break the core | Modifications; **writing** to SAP tables; implicit enhancements; `PERFORM` on SAP subroutines | Priority 1 (error) |

- **Rating rule:** an extension takes the **lowest** level used anywhere in it; one table read makes an otherwise level A class level C.
- **The mapping from findings to levels** (SAP, in the ATC governance blog): no finding = A, information = B, warning = C, error = D.
- **SAP's recommended use:** A by default; B as a fallback with a plan to move to A; C only for legacy, with monitoring; D not at all.
- **Two measures** from SAP's whitepaper:
  - *Clean core share:* each custom object counted by its worst reference.
  - *Technical debt score:* ATC errors × 10 + warnings × 5 + information × 1.

```python
# clean_core.py: rate custom objects by their lowest level, then compute SAP's two measures. Run: python clean_core.py
from collections import Counter

ORDER = "ABCD"                     # A is cleanest, D is worst
ATC = {"A": None, "B": "information", "C": "warning", "D": "error"}
WEIGHT = {"error": 10, "warning": 5, "information": 1}

def level(references: list[str]) -> str:
    """An extension is classified by the lowest clean core level used in it."""
    return max(references, key=ORDER.index)

objects = {                        # custom object -> levels of the SAP objects it uses
    "ZCL_PO_SUMMARY":  ["A", "A"],             # released CDS view and BAdI only
    "ZPO_CREATE_WRAP": ["A", "B"],             # wraps BAPI_PO_CREATE1
    "ZR_VENDOR_LIST":  ["A", "C"],             # reads an SAP table directly
    "ZUSEREXIT_FIX":   ["B", "D"],             # modification of SAP code
}

rated = {name: level(refs) for name, refs in objects.items()}
share = Counter(rated.values())
debt = sum(WEIGHT[ATC[lv]] for lv in rated.values() if ATC[lv])

for name, lv in rated.items():
    print(f"{name:16} level {lv}  ATC: {ATC[lv] or 'no finding'}")
print("clean core share:", {lv: f"{100 * share[lv] // len(rated)}%" for lv in ORDER})
print("technical debt score:", debt)
```

Output:

```text
ZCL_PO_SUMMARY   level A  ATC: no finding
ZPO_CREATE_WRAP  level B  ATC: information
ZR_VENDOR_LIST   level C  ATC: warning
ZUSEREXIT_FIX    level D  ATC: error
clean core share: {'A': '25%', 'B': '25%', 'C': '25%', 'D': '25%'}
technical debt score: 16
```

✅ *Verified: run with Python 3.12; output as shown (details at the end). The score counts one finding per object, a simplification of real ATC runs.*

## 3.3 Released APIs and release contracts

**A release contract** is SAP's promise about how an object may be used and what will not change. Without one, an object is not a released API.

| Contract | Name | What SAP promises | Typical objects |
|---|---|---|---|
| **C0** | Extend | Stable extension points: you may add fields and logic there | CDS entities, behaviour definitions, tables, structures |
| **C1** | Use System-Internally | Stable interface for your code in the same system: optional parts may be added, nothing changed or removed | Classes, interfaces, CDS views, BAdI definitions, data elements, function modules |
| **C2** | Use as Remote API | Like C1, and element lengths don't change, so external callers need no adjustment | APIs called from other systems |
| **C3** | Manage Configuration Content | Stable configuration tables for export, import and editing | Tables and views for configuration |
| **C4** | Use in ABAP-Managed Database Procedures | No changes at all after release | Classes, interfaces, AMDP BAdI definitions |

- **Release states:** *Released*; *Deprecated* (still works, a syntax warning names the successor); *Decommissioned* (only for remote C2 APIs, at least 12 months after deprecation).
- **Visibility** (C0 and C1): *Use in Cloud Development* (developer extensibility) and/or *Use in Key User Apps* (key user tools).
- **You can release your own objects** with C0 or C1, which is how a wrapper becomes usable in ABAP Cloud (3.5).
- Level A needs objects released for C1 (or C0 at extension points), visible for cloud development.

**ABAP language versions** (ABAP keyword documentation)

| Version | What it allows |
|---|---|
| **Standard ABAP** | The full language; any repository object can be used. What you wrote in ECC. |
| **ABAP for Cloud Development** | A restricted language: most code in methods, strict ABAP SQL, client isolation; only released APIs and objects of your own software component. Level A. |
| **ABAP for Key Users** | Restricted to methods in SAP's key user enhancement options; only APIs released for key user apps. |

- The version is set per object or package and shown in ADT's Properties view.

**Finding an object's status**

| Where | What it shows |
|---|---|
| ADT: Properties → **API State** | Release state, contracts and visibility of any object |
| ADT: Project Explorer → **Released Objects** | Every released object, by type |
| Class `CL_ABAP_DOCU_RELEASED_APIS` | The released objects in the current system |
| **Cloudification Repository** (GitHub `SAP/abap-atc-cr-cv-s4hc`) and its viewer | JSON lists of released APIs per release, and the classic API classification (`classicAPI`, `noAPI`, with successors); used by ATC |
| SAP Business Accelerator Hub | Released remote APIs, for side-by-side use |
| Transaction **SCFD_REGISTRY** | Registered extension points |

- **The current classification file** (`objectClassifications_SAP.json`, Dec 2026) lists about 8,500 classic APIs and 470 *no API* objects. Anything not listed counts as internal (level C).
  - An older SAP blog (2024) still mentions an `internalAPI` state; the current file doesn't use it.
- **SAP Notes** behind the checks (need an SAP login; not read here): 3578329 (frameworks and patterns per level) and 3565942 (the clean core ATC checks).

```abap
" Level C: reading an SAP table directly (not released)
SELECT partner, name_org1
  FROM but000
  INTO TABLE @DATA(lt_partners)
  UP TO 10 ROWS.

" Level A: the released successor, a CDS view
SELECT BusinessPartner, BusinessPartnerFullName
  FROM I_BusinessPartner
  INTO TABLE @DATA(lt_business_partners)
  UP TO 10 ROWS.
```

*Not run: there is no S/4HANA system here. The replacement pattern is the one SAP shows; SAP Note 3752345 adds an ATC quick fix that does it automatically when every field maps.*

## 3.4 Three ways to extend S/4HANA

| | **Key user** (type 1, formerly "in-app") | **Developer, on-stack** (type 2) | **Side-by-side** (type 3) |
|---|---|---|---|
| Where | Inside S/4HANA, Fiori tools | Inside S/4HANA, ADT and ABAP Cloud | On SAP's platform (BTP), outside S/4HANA |
| Who | Key users, consultants | ABAP developers | Developers in ABAP (ABAP environment), Java, JavaScript, Python |
| Tools | Custom fields, custom logic, custom business objects, custom CDS views, analytical queries | RAP business object extensions and released BAdIs: 125+ business object interfaces, 800+ BAdIs | Remote APIs from the Business Accelerator Hub, events, SAP Build, Joule Studio |
| Coupling | Tight | Tight: same transaction (LUW) | Loose: own lifecycle |
| Typical use | Simple last-mile changes and analytics | Complex SQL, transactional consistency, custom APIs for side-by-side apps | Standalone apps, external users, mobile, AI services |

- SAP's three principles: on-stack or side-by-side; only released APIs, BAdIs and extension points; only cloud-enabled technologies. The three options combine.

**SAP's decision tree** (SAP Learning, *Evaluating Extensibility Options*)

```mermaid
flowchart TD
    Q1{"Consumer-grade app, users<br/>without an S/4HANA login,<br/>or native mobile?"} -- yes --> SBS["Side-by-side on BTP"]
    Q1 -- no --> Q2{"Partner SaaS, or own<br/>infrastructure and lifecycle?"}
    Q2 -- yes --> SBS
    Q2 -- no --> Q3{"Tightly coupled: data mostly in S/4HANA,<br/>same transaction, or a custom API<br/>for side-by-side apps?"}
    Q3 -- yes --> Q4{"Simple last-mile<br/>or analytical change?"}
    Q3 -- no --> SBS
    Q4 -- yes --> KU["Key user extensibility"]
    Q4 -- no --> DEV["Developer extensibility<br/>(ABAP Cloud in ADT)"]
```

**The order SAP recommends** (whitepaper, 2026): key user → developer extensibility with ABAP Cloud → remote APIs for side-by-side → classic APIs (B) → wrap what's left behind an API contract (3.5) → unit tests after each upgrade.

## 3.5 No released API? Wrap a classic API

The usual ECC situation: the business logic exists as a BAPI, but there is no released API for it. SAP's answer is a **wrapper**: classic code that calls the BAPI, behind an interface you release for ABAP Cloud.

```mermaid
flowchart LR
    CLOUD["Your ABAP Cloud code<br/>(level A)"] --> IF["Interface<br/>released C1,<br/>Use in Cloud Development"]
    CLOUD --> FAC["Factory class<br/>released C1"]
    FAC --> WR["Wrapper class<br/>(Standard ABAP, not released,<br/>CREATE PRIVATE)"]
    IF -.-> WR
    WR --> BAPI["Classic API<br/>e.g. BAPI_PR_CREATE<br/>(level B)"]
```

**SAP's rules for wrappers** (SAP tutorial *Implement a Wrapper for BAPI_PR_CREATE*, and SAP's classic API blog)
- Wrap only objects classified `classicAPI`, preferably with the label *transactional-consistent* (safe inside RAP transactions). The viewer filters them: `states=classicAPI&labels=transactional-consistent`.
- Write the wrapper in **Standard ABAP**; release only its **interface and factory** with **C1** and *Use in Cloud Development*. The wrapper class itself stays unreleased, `CREATE PRIVATE`, with the factory as friend.
- Define the BAPI's structures as types in your interface ("shadow types"), because classic DDIC types may not be released.
- No ATC exemption is needed for a classic API (level B gives only information).
- When SAP releases a successor, replace the wrapper with it (SAP's follow-up tutorial *Replace the Wrapper With a Released API*). SAP-samples' **tier2-rfc-proxy** generates wrappers.

The shape of the pattern, in a condensed sketch (SAP's tutorial has the complete, tested version):

```abap
" Released: C1, Use in Cloud Development
INTERFACE zif_pr_create PUBLIC.
  TYPES: BEGIN OF ty_item,               " shadow type for the BAPI's item structure
           material TYPE c LENGTH 18,
           quantity TYPE p LENGTH 7 DECIMALS 3,
           plant    TYPE c LENGTH 4,
         END OF ty_item,
         tt_items TYPE STANDARD TABLE OF ty_item WITH EMPTY KEY.
  METHODS create IMPORTING items         TYPE tt_items
                           testrun       TYPE abap_bool DEFAULT abap_true
                 RETURNING VALUE(number) TYPE string.
ENDINTERFACE.

" Released: C1. The only way ABAP Cloud code gets an instance
CLASS zcl_pr_factory DEFINITION PUBLIC FINAL CREATE PRIVATE.
  PUBLIC SECTION.
    CLASS-METHODS get RETURNING VALUE(result) TYPE REF TO zif_pr_create.
ENDCLASS.
CLASS zcl_pr_factory IMPLEMENTATION.
  METHOD get.
    result = NEW zcl_pr_wrapper( ).
  ENDMETHOD.
ENDCLASS.

" Not released, Standard ABAP: the only place that touches the BAPI
CLASS zcl_pr_wrapper DEFINITION PUBLIC CREATE PRIVATE GLOBAL FRIENDS zcl_pr_factory.
  PUBLIC SECTION.
    INTERFACES zif_pr_create.
ENDCLASS.
CLASS zcl_pr_wrapper IMPLEMENTATION.
  METHOD zif_pr_create~create.
    " map items to the BAPI's structures, then:
    " CALL FUNCTION 'BAPI_PR_CREATE' EXPORTING ... testrun = testrun
    "   IMPORTING number = ... TABLES pritem = ... return = ...
  ENDMETHOD.
ENDCLASS.
```

*Not run, and condensed: the BAPI call and field mapping are left as comments. Follow SAP's tutorial for a working version on S/4HANA 2023 FPS03 or later.*

> [!TIP]
> **One classic API per wrapper** *(added by Claude)*. A wrapper that combines several BAPIs can only be retired when SAP has released successors for all of them. Small wrappers can be replaced one by one.

## 3.6 Governing clean core: ATC, components and roles

**SAP's ATC recommendations** (SAP blog, Aug 2025, kept up to date)

| Step | What to do |
|---|---|
| Central check system | **ATC on SAP BTP** (SAP's recommendation), or a central S/4HANA 2023 or 2025; connect all development and test systems |
| Check variant | **`ABAP_CLEAN_CORE_DEVELOPMENT`** (ATC on BTP; S/4HANA 2025 FPS01 or later). On 2023 or 2025: copy `ABAP_CLOUD_DEVELOPMENT_DEFAULT` and add the checks below |
| The four checks | *Usage of APIs*, *Allowed SAP enhancement technologies*, *Search for customer modifications*, *Critical statements* (plus code vulnerability analysis if licensed) |
| Blocking | In development systems, block transport tasks and requests with priority 1 and 2 findings |
| Legacy code | Record an **initial baseline** so old findings don't block new work; handle real exceptions as **ATC exemptions** |
| Releases | Built into ATC on BTP and S/4HANA 2025; S/4HANA 2023 needs SAP Note 3565942; updates come with Note 3627152 |

- **How *Usage of APIs* grades a call:** released API → nothing; classic API → info; unclassified object, an SQL read on an SAP table, or a `SUBMIT` → warning; *no API*, an SQL write on an SAP table, or an external `PERFORM` → error.
- **The difference is real:** the same old report gave 14 errors under the strict ABAP Cloud readiness checks, and 1 error, 1 warning and 3 infos under the clean core checks.

**Separating clean and classic code** (SAP Learning, *Setting Up For Clean Core Development*)
- Create **software components** with report `RSMAINTAIN_SWCOMPONENTS` (ABAP platform 2022 or later), typed *ABAP Cloud* (level A) or *ABAP Classic* (B to D), each with its own structure package.
- Restrict developers with authorisation object **`S_ABPLNGVS`**: activate it in transaction `SACF`, then copy `SAP_BC_ABAP_DEVELOPER_5` into two roles, one limited to ABAP for Cloud Development.

**Old systems and your own scoring**
- **ECC or S/4HANA before 2023** have no clean core checks locally: run a **remote ATC from SAP BTP** with the variant `ABAP_CLEAN_CORE_READINESS` (the *Analyze Custom Code* app).
- **Project Kernseife** (SAP, open source, Apache 2.0): an enhanced *Usage of APIs* check with your own classification and points, for example 10 for a table write, 9 for a *no API* object, 5 for an internal one, 1 for a classic API.
  - It needs ATC on S/4HANA 2023 or later. Custom classifications can make its score differ from SAP's official one.

> [!WARNING]
> **Two variant names that look alike:** `ABAP_CLOUD_READINESS` checks against the strict ABAP Cloud rules; `ABAP_CLEAN_CORE_READINESS` checks clean core levels for ECC and older S/4HANA. Using the wrong one gives you very different numbers.

## 3.7 From ECC custom code to S/4HANA, with SAP's AI agents

**Before the conversion** (Custom Code Migration app on SAP BTP, remote ATC)
- Scope with ECC usage data, so unused code is retired rather than migrated.
- AI help in the app (since Q1 2026): *explain legacy code* and *explain ATC finding*.
- **Transferable quick fixes:** some fixes, such as a missing `ORDER BY` or a removed DDIC object, can be downloaded and applied on ECC with transaction `ATC` before the conversion, delivered by SAP Note, without ADT.

**After the conversion: the S/4HANA Custom Code Migration Agent** (SAP blog, Jun 2026; SAP Devtoberfest, Sep 2026)
- An agentic loop that fixes S/4HANA readiness findings in a package. It combines:
  - the **ADT MCP server** in ADT for Eclipse (ATC runs and quick fixes)
  - Joule for developers' ABAP AI (the AI fixes)
  - a third-party orchestrator, GitHub Copilot or Amazon Q: Joule for developers can't run the loop on its own
- **Needs:**
  - target S/4HANA 2023 or later (private cloud or on-premise; older on-premise releases under RISE conditions)
  - ADT 3.60, SAP Notes 3743859 and 3721223, the Joule for developers ABAP AI entitlement, and a business (not trial) licence for the orchestrator
- **Prompt:** "Migrate package `<name>` to SAP S/4HANA compliant code with variant `<ATC_Variant>`", for example `S4HANA_READINESS_<year>_NO_FLE`.

```mermaid
sequenceDiagram
    participant DEV as Developer
    participant AG as Migration agent (Copilot + ADT MCP)
    participant ATC as ATC readiness check
    participant AI as Joule for developers ABAP AI
    DEV->>AG: Migrate package Z_SALES with variant S4HANA_READINESS_2025_NO_FLE
    AG->>DEV: Summary and system: confirm?
    DEV-->>AG: Confirm, and one transport request
    AG->>ATC: Run readiness check
    ATC-->>AG: Findings: quick-fixable vs AI-fixable
    AG->>DEV: Apply deterministic quick fixes?
    DEV-->>AG: Confirm
    AG->>AI: Propose fixes for the rest
    AI-->>AG: Fixes with confidence scores
    AG->>DEV: High-confidence, syntax-clean fixes applied,<br/>others as comment proposals, CSV report
    DEV->>DEV: Review inactive objects, activate, final ATC
```

- **Safety built in:** old code is kept as comments; everything sits in one transport; the developer activates the result.
- **Not for clean core yet:** the agent works on S/4HANA *readiness* results, not on the clean core variants. SAP's roadmap (TechEd 2026, may change):

| Agent | Purpose | Status (Oct 2026) |
|---|---|---|
| ABAP Custom Code Migration Agent | Fix ATC findings for the move to S/4HANA | Available (MVP) |
| ABAP Clean Core Adaptation Agent | Find and fix clean core findings | Planned Q4 2026 |
| ABAP Application Modernization Agent | Modernise legacy code to ABAP Cloud | Planned Q1 2027 |

- **Cost:** charged in AI units per request, not tokens; SAP estimated about two requests per AI fix (Devtoberfest, an estimate). The ADT MCP server itself is free.

> [!IMPORTANT]
> **🏭 In production**
> - Measure before and after: ATC level checks, clean core share and debt score per package, so each migration wave shows progress.
> - Treat AI fixes like a junior developer's: review the CSV, read every change in the transport diff, run unit tests, then activate.
> - Run agents on a development system with a dedicated transport; never on a system where other people have open locks.
>
> *Added by Claude*

## 3.8 Where should an AI feature live?

SAP's sources point both ways:
- **On-stack:** an AI SDK for ABAP lets ABAP Cloud code call SAP's generative AI hub (Part 5).
- **Side-by-side:** SAP's course lists custom applications that need BTP services such as AI as a side-by-side case; Joule Studio agents run on SAP's platform (Parts 3 and 6).

A working rule of thumb, *added by Claude*, built on SAP's decision tree:

| AI feature | Where | Why |
|---|---|---|
| Summarise or classify inside a Fiori app, same transaction | On-stack: ABAP Cloud with the ABAP AI SDK | Data is in S/4HANA; result saved in the same LUW |
| Agent that plans across S/4HANA, email and other systems | Side-by-side: Python agent or Joule Studio | Many systems, own lifecycle |
| RAG over policies and manuals | Side-by-side: generative AI hub with HANA Cloud | Documents live outside S/4HANA |
| Agent needs to change S/4HANA data | Both: a released RAP service on-stack (A), called by the agent as an MCP tool | Agent outside the core, write logic inside it |

**Clean core for SAP's own agents** (North Star FAQ): SAP-delivered agents are extended without changing their code, through four patterns:
1. extra **MCP tools**
2. **skills**
3. **pre- and post-execution hooks**
4. additional **instructions**

The new Joule Studio's *agent extension* path builds exactly these (chapter 2).

> [!WARNING]
> **AI doesn't excuse level C or D.** An agent that reads SAP tables directly or writes through an unreleased function module makes the whole extension C or D. Give agents released APIs (A) or wrapped classic APIs (B).

## 3.9 Added by Claude, not from the sources

- **Your ECC habits map one to one onto the levels.** Modifications and table writes are D, table reads and internal function modules C, BAPIs and user exits mostly B. Rate one of your old programs as practice.
- **Side-by-side is not automatically clean.** A BTP app that calls an unreleased RFC function module still depends on an internal object; check the remote API's release state too.
- **Clean core is an interview filter.** "How would you build this without touching the core?" follows almost every S/4HANA design question.

## 3.10 Interview corner

**What interviewers listen for:** the levels with examples, release contracts, the wrapper pattern, ATC governance, and a reasoned place for AI features.

### 🟢 Basic

<details class="qa"><summary>What are the four clean core levels?</summary>

- A: released APIs and extension points; B: classic APIs such as BAPIs; C: internal objects, including reading SAP tables; D: modifications, table writes, implicit enhancements.
- An extension takes its lowest level.
- ATC reports none, info, warning or error for A to D.
- *Stronger answer:* mention the clean core share and technical debt score that RISE dashboards track.

</details>

<details class="qa"><summary>What is a release contract?</summary>

- SAP's promise about how an object may be used and what won't change: C0 extend, C1 use in the system, C2 use remotely, C3 configuration content, C4 AMDP.
- Only objects with a contract are released APIs; ABAP Cloud code may use only those.
- *Stronger answer:* explain that you can release your own objects with C1, which is how wrappers work.

</details>

### 🟡 Intermediate

<details class="qa"><summary>There is no released API for creating a purchase requisition. What do you do?</summary>

- Check the Cloudification Repository for a classic API (`BAPI_PR_CREATE` is classic and transactional-consistent).
- Write a wrapper in Standard ABAP; release its interface and factory with C1 for cloud development.
- Call it from ABAP Cloud code; replace it when SAP releases a successor.
- *Stronger answer:* keep one classic API per wrapper and track wrappers in a list with owners.

</details>

<details class="qa"><summary>How do you stop new non-clean code from reaching production?</summary>

- Central ATC (on BTP) with the clean core variant and its four checks.
- Block transports with priority 1 and 2 findings in development systems.
- Baseline old findings; approve exemptions; separate ABAP Cloud and classic software components; restrict developers with `S_ABPLNGVS`.
- *Stronger answer:* report clean core share and debt score per package every release.

</details>

### 🔴 Senior

<details class="qa"><summary>How would you use SAP's Custom Code Migration Agent safely on a large ECC conversion?</summary>

- Retire unused code first, using usage data and the Custom Code Migration app.
- Run the agent per package in a development system, with one transport per run.
- Only high-confidence, syntax-clean fixes are applied; review the rest and the CSV, then activate and re-run ATC.
- *Stronger answer:* add unit tests for critical objects before the run, and measure findings per wave to show progress.

</details>

> [!TIP]
> **🧩 Design question:** A buyer wants an AI assistant that reads open purchase orders, explains delivery risks and, after approval, changes the delivery date. Which parts run on-stack and which side-by-side, which APIs or wrappers does it use, and which clean core level does each part reach?

## Cheat sheet

| Level | Means | Example | ATC |
|---|---|---|---|
| A | Released (C0/C1) | `I_BusinessPartner`, released BAdI | none |
| B | Classic API | `BAPI_PO_CREATE1`, user exit | Priority 3 |
| C | Internal | `SELECT` from an SAP table | Priority 2 |
| D | Not recommended | Modification, table write | Priority 1 |

| Task | Tool or object |
|---|---|
| Check an object's status | ADT *API State*; Cloudification Repository viewer |
| Govern | ATC on BTP, `ABAP_CLEAN_CORE_DEVELOPMENT`, block priority 1–2 |
| Check ECC code | Remote ATC with `ABAP_CLEAN_CORE_READINESS` |
| Separate clean code | `RSMAINTAIN_SWCOMPONENTS`, `S_ABPLNGVS` |
| No released API | Wrapper: interface + factory released C1 |
| Migrate ECC code with AI | Custom Code Migration app, then the Migration Agent |

## Recap

- Clean core keeps S/4HANA close to standard; RISE measures it with a clean core share and a debt score.
- Levels A to D replaced the three-tier model; an extension takes its lowest level.
- Release contracts C0 to C4 define what a released API promises; ABAP for Cloud Development uses only released objects.
- With no released API, wrap a classic API and release the wrapper's interface and factory.
- ATC on BTP with the clean core checks governs new code; SAP's AI agents now fix migration findings, with clean core agents planned.

## Practice

1. Take one ECC program you wrote and rate each SAP object it uses with `clean_core.py`.
2. Look up `BAPI_PO_CREATE1` and the table `EKKO` in the Cloudification Repository viewer; note their states and successors.
3. Sketch the wrapper for `BAPI_PO_CREATE1` using the pattern in 3.5: which types would you shadow?
4. Answer the design question, with the level of each part.

## How this chapter was checked

- **Rewritten on 17 Dec 2026, at your request** ("deep research, the best"). It replaces the version published the same day; section numbers changed and the master rows were updated.
- **Read in full on 17 Dec 2026:**
  - SAP Help: ADT user guide *Released APIs* with its C0–C4 and *Deprecation* pages; ABAP keyword documentation *Release Contracts* and the *ABAP Language Versions* pages; *Working with ABAP for Cloud Development and Released APIs*
  - GitHub `SAP/abap-atc-cr-cv-s4hc` README, its viewer and JSON files; GitHub `SAP/project-kernseife` README and two wiki pages
  - SAP Developer Center tutorial *Implement a Wrapper for the "Create Purchase Requisition" (BAPI_PR_CREATE) Function Module* (all 7 steps)
  - SAP blogs:
    - *Classic APIs for ABAP Cloud Developments in SAP Cloud ERP Private* (Björn Panter, Feb 2024)
    - *ABAP test cockpit (ATC) recommendations for governance of clean core ABAP development* (Olga Dolinskaja, Aug 2025, with comments)
    - *Measure what matters* (Benno Eberle, Sep 2026)
    - *S/4HANA Custom Code Migration Agent* (Olga Dolinskaja, Jun 2026, with comments)
    - *Agentic AI for ABAP Development: What's New at SAP TechEd 2026* (Sonja Liénard, Oct 2026)
  - SAP Learning S4D426: *Introducing the SAP S/4HANA Cloud Extensibility Model* and *Setting Up For Clean Core Development* (the hands-on simulations not opened)
  - Video transcript: SAP Devtoberfest, *News from Custom Code Migration: ECC to S/4HANA Powered by Agentic AI* (1:02:50, 28 Sep 2026)
- **Read partly:** the 8.16 page *Compatibility Checks for Released APIs* (overview and class and interface rules).
- **Earlier sources reused:** SAP's clean core whitepaper (2026 edition), the two SAP clean core blogs of Aug 2025, five S4D426 lessons, the Devtoberfest session of Oct 2024, and the North Star FAQ.
- **Not read:** SAP Notes 3578329 and 3565942 (login needed); SAP's *Cloud API Enablement Guidelines* PDF; the whitepaper's FAQ document.
- **Wrapper code:** a condensed sketch in my own words, not SAP's tutorial code (which may not be copied); not run.
- **Run with Python 3.12:** `clean_core.py` printed the output shown.

## Sources and further reading

**Clean core concept and measurement**
- SAP Community (SAP blog), *Why Clean Core matters…*: https://community.sap.com/t5/technology-blog-posts-by-sap/why-clean-core-matters-get-some-insights-into-our-brand-new-extensibility/ba-p/14163750
- SAP, *Clean Core Extensibility* whitepaper (2026 edition, PDF, linked from the blog above)
- SAP Community (SAP blog), *Business Excellence with SAP's New Clean Core Extensibility Levels*: https://community.sap.com/t5/technology-blog-posts-by-sap/business-excellence-with-sap-s-new-clean-core-extensibility-levels-why-what/ba-p/14191481
- SAP blog, *Measure what matters: the clean core measurement framework*: https://www.sap.com/italy/blogs/measure-what-matters-how-the-clean-core-measurement-framework-improves-your-rise-with-sap-journey

**Released APIs**
- SAP Help, ADT user guide, *Released APIs*: https://help.sap.com/docs/abap-cloud/abap-development-tools-user-guide/released-apis
- SAP Help, ABAP keyword documentation, *Release Contracts*: https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/release-contracts
- SAP Help, *Working with ABAP for Cloud Development and Released APIs*: https://help.sap.com/docs/ABAP_PLATFORM_NEW/b5670aaaa2364a29935f40b16499972d/ef0301f6b908409c8e0802270a96a316.html?version=202310.000
- GitHub, *SAP/abap-atc-cr-cv-s4hc* (Cloudification Repository): https://github.com/SAP/abap-atc-cr-cv-s4hc · viewer: https://sap.github.io/abap-atc-cr-cv-s4hc/

**Wrappers**
- SAP Developer Center, *Implement a Wrapper for the "Create Purchase Requisition" (BAPI_PR_CREATE) Function Module*: https://developers.sap.com/tutorials/abap-s4hanacloud-purchasereq-create-wrapper.html
- SAP Community (SAP blog), *Classic APIs for ABAP Cloud Developments in SAP Cloud ERP Private*: https://blogs.sap.com/t5/technology-blogs-by-sap/classic-apis-for-tier-2-abap-cloud-development-in-sap-s-4hana-cloud-private/ba-p/13620329
- GitHub, *SAP-samples/tier2-rfc-proxy* (wrapper generator): https://github.com/SAP-samples/tier2-rfc-proxy

**Governance**
- SAP Community (SAP blog), *ATC recommendations for governance of clean core ABAP development*: https://community.sap.com/t5/technology-blog-posts-by-sap/abap-test-cockpit-atc-recommendations-for-governance-of-clean-core-abap/ba-p/14186130
- SAP Learning, *Practicing Clean Core Extensibility for SAP S/4HANA Cloud* (S4D426): https://learning.sap.com/courses/practicing-clean-core-extensibility-for-sap-s-4hana-cloud
- GitHub, *SAP/project-kernseife*: https://github.com/SAP/project-kernseife

**AI for custom code**
- SAP Community (SAP blog), *S/4HANA Custom Code Migration Agent*: https://community.sap.com/t5/technology-blog-posts-by-sap/s-4hana-custom-code-migration-agent-accelerating-ecc-to-sap-s-4hana/ba-p/14418929
- SAP Community (SAP blog), *Agentic AI for ABAP Development: What's New at SAP TechEd 2026*: https://community.sap.com/t5/technology-blog-posts-by-sap/agentic-ai-for-abap-development-what-s-new-at-sap-teched-2026/ba-p/14512694
- SAP Developers (YouTube, Devtoberfest), *News from Custom Code Migration: ECC to S/4HANA Powered by Agentic AI*: https://www.youtube.com/watch?v=Fer_uIryMM8
- SAP Developers (YouTube, Devtoberfest), *Developing and Transforming your ABAP Custom Code for Clean Core*: https://www.youtube.com/watch?v=PVCxotz4t2A

**Watch**
- *News from Custom Code Migration…* (63 min): the Custom Code Migration app's AI features and the migration agent, live.
- *Developing and Transforming your ABAP Custom Code for Clean Core* (57 min): ATC, quick fixes and wrappers in ADT (older three-tier names).

Previous: [Low-code vs pro-code at SAP](low-code-vs-pro-code.md) · Next: [Prompt templates and SAP's prompt registry](prompt-templates-registry.md)
