# Clean core and extension options: on-stack ABAP vs side-by-side BTP

*What "clean core" means since SAP's 2025 level model, how to rate your own code, and where an AI feature should live: inside S/4HANA or next to it.*

## 3.1 What clean core means

- SAP's definition: a private-cloud S/4HANA system has a clean core when it is "up to date, documented, unmodified, consistent, efficient", with custom extensions decoupled from SAP's code (SAP Community blog, Aug 2025).
- SAP's whitepaper (2026 edition) frames it as five guiding principles:

| Principle | Goal |
|---|---|
| Business processes | Stay competitive while reducing complexity |
| **Extensibility** | Decouple extensions from the standard: no modifications |
| Data | Control data to current standards |
| Integration | Released APIs and event-based integration |
| Operations | Effective and efficient operations |

- **Where it applies:** the rules are written for **SAP Cloud ERP Private** (the package that includes S/4HANA Cloud Private Edition) and on-premise S/4HANA.
  - Public cloud S/4HANA cannot be changed in its source code at all, only extended, so it is clean by design.
- **For an ECC developer:** modifications, implicit enhancements and Z-programs that read and write SAP tables were normal in ECC. Clean core is the rulebook for how much of that you may still do.

## 3.2 The four clean core levels (A to D)

In August 2025 SAP replaced its three-tier model with four levels. SAP calls it a maturity model, not a "clean or dirty" label, and it now includes rules for classic ABAP.

| Level | SAP's name | What it allows | ECC-style example |
|---|---|---|---|
| **A** | Extend with SAP Build (and Joule Studio) | Only publicly **released** APIs and extension points, which carry a stability contract | A released CDS view such as `I_BusinessPartner`; a released BAdI; a RAP business object interface |
| **B** | Leverage classic APIs | APIs SAP has *nominated* as classic: no stability contract, but long reliable use | `BAPI_PO_CREATE1`; ALV with `CL_GUI_ALV_GRID`; a user exit; a classic BAdI |
| **C** | Access internal objects | Unreleased SAP objects; SAP may change them in any release | Calling an internal function module; **reading** an SAP table directly |
| **D** | Not recommended | Objects marked `noAPI`, and techniques that break the core | Modifications; **writing** to SAP tables; implicit enhancements |

- **Level A in practice:** on-stack with the ABAP Cloud development model (released CDS views, business object interfaces, extension points), or side-by-side on SAP's platform with SAP Build and Joule Studio.
  - SAP says Level A will never cover the whole Cloud ERP Private scope, so some B is expected.
- **Rating rule:** an extension takes the **lowest** level used anywhere in it. One table read (C) inside an otherwise Level A class makes the class C.
- **Recommended use** (SAP Community blog, Aug 2025): A by default; B as a fallback, with a plan to move to A; C only for legacy or special cases, with monitoring and wrappers; D not at all.

**What the ATC check reports per level**

| Level | ATC priority |
|---|---|
| A | No finding |
| B | Priority 3 (information) |
| C | Priority 2 (warning) |
| D | Priority 1 (error) |

- SAP's whitepaper adds two measures:
  - **Clean core share:** each custom object counted by its worst reference, for example A 10%, B 50%, C 35%, D 5%.
  - **Technical debt score:** ATC errors × 10 + warnings × 5 + information × 1.

```python
# clean_core.py: rate extensions by their lowest level, then compute SAP's two measures. Run: python clean_core.py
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

## 3.3 Finding the level of an SAP object

| Tool | What it tells you |
|---|---|
| **SAP Business Accelerator Hub** (api.sap.com) | Released APIs, for remote and side-by-side use |
| **Cloudification Repository** and its viewer (`sap.github.io/abap-atc-cr-cv-s4hc`) | Each object's state: `released` (A), `classicAPI` (B), `internalAPI` (C), `noAPI` (D), plus the released successor where one exists |
| **ABAP Development Tools (ADT)** | The API state in Properties, the *Released Objects* tree, and the successor of a deprecated object |
| Transaction **SCFD_REGISTRY** | The registered extension points |
| **SAP Fiori Apps Reference Library** → Implementation Information → Extensibility | Key user options for a given app |

- **SAP Notes** (need an SAP login; not read for this chapter):
  - 3578329: SAP's own reference for which frameworks and patterns belong to which level
  - 3565942: the ATC checks behind the levels
- By default every SAP object counts as internal (C) until SAP classifies it as released, classic or not recommended.
- Classic API content isn't shipped in the system: the ATC variant reads SAP's object classification file from GitHub (SAP Devtoberfest session).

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

*Not run: there is no S/4HANA system here. The pattern (replace a table read with its released successor view `I_BusinessPartner`) is the one SAP's Devtoberfest session shows.*

## 3.4 Three ways to extend S/4HANA

| | **Key user** (formerly "in-app") | **Developer, on-stack** | **Side-by-side** |
|---|---|---|---|
| Where | Inside S/4HANA, Fiori tools | Inside S/4HANA, ADT and ABAP Cloud | On SAP's platform (BTP), outside S/4HANA |
| Who | Key users, consultants | ABAP developers | Developers in ABAP (BTP ABAP environment), Java, JavaScript, Python and others |
| Tools | Custom fields, custom business logic (web ABAP editor), custom business objects, custom CDS views, analytical queries, KPIs, forms | RAP business object extensions (fields, behaviour, nodes, services) and released BAdIs: over 125 BO interfaces and 800 BAdIs | Remote APIs from the Business Accelerator Hub, events, SAP Build, Joule Studio |
| Coupling | Tight | Tight: same transaction (LUW) as SAP | Loose: own lifecycle and scaling |
| Typical use | Simple "last mile" changes and analytics | Complex or frequent SQL, transactional consistency, custom APIs for side-by-side apps | Standalone apps, users without an S/4HANA login, mobile, AI and other platform services |

- SAP's course: the three options "are not mutually exclusive"; real solutions combine them.
- SAP's advice is platform first: look at what SAP's platform offers before you build on-stack.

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

**The order SAP recommends when you implement** (whitepaper, 2026)
1. Key user extensibility (A)
2. Developer extensibility with ABAP Cloud (A)
3. For side-by-side: remote APIs from the Business Accelerator Hub
4. Classic APIs (B)
5. Wrap B, C or D objects behind an API contract, so ABAP Cloud code can call them
6. Run unit tests after each upgrade

## 3.5 Where should an AI feature live?

SAP's sources point both ways:
- **On-stack:** the whitepaper names an AI SDK for ABAP that lets ABAP Cloud code call SAP's generative AI hub, so custom extensions can use AI inside S/4HANA (Part 5 of this book).
- **Side-by-side:** SAP's course lists "custom applications needing access to SAP BTP services such as machine learning, AI" as a side-by-side use case; Joule Studio agents and apps run on SAP's platform (Parts 3 and 6).

A working rule of thumb, *added by Claude*, built on SAP's decision tree:

| AI feature | Where | Why |
|---|---|---|
| Summarise or classify a document inside a Fiori app, same transaction | On-stack: ABAP Cloud with the ABAP AI SDK | Data is in S/4HANA; result is saved in the same LUW |
| Agent that plans steps across S/4HANA, email and other systems | Side-by-side: Python agent or Joule Studio | Many systems, own lifecycle, model choice |
| RAG over policies and manuals | Side-by-side: generative AI hub with HANA Cloud vector engine | Documents live outside S/4HANA |
| Agent needs to act in S/4HANA | Both: a released RAP service on-stack (A), called by the agent side-by-side | Keeps the agent outside the core and the write logic inside it |
| Quick prototype for a demo | Side-by-side | No change to the ERP system |

> [!WARNING]
> **AI does not excuse Level C or D.** An agent that reads SAP tables directly or writes to them through an unreleased function module makes the whole extension C or D, however clever the AI part is. Give agents released APIs (A) or wrapped classic APIs (B).

## 3.6 From ECC custom code to clean core

- **The old three-tier model** is sunset. Its tier 2 (wrappers that make classic APIs usable from ABAP Cloud) maps to level B, and existing wrappers don't need to be migrated (SAP Learning).
- **Moving code to ABAP Cloud, as SAP's Devtoberfest session showed it** (Oct 2024, still on the three-tier model):
  1. Run **ATC** with the *Cloud Readiness* checks and apply the ADT quick fixes.
  2. Replace direct table reads with the released successor CDS view (3.3).
  3. Generate wrappers for classic objects (an interface plus a factory class, with a release state).
  4. Switch the object's ABAP language version to ABAP Cloud.
- **Coming from ECC or S/4HANA before 2022** (before developer extensibility): use the **Custom Code Migration** app with the Cloudification Repository first.
- **Set up the guard rails:**
  - Central ATC, with transports blocked on priority 1 and 2 findings, and a baseline so old findings don't block new work.
  - Restrict developers to ABAP Cloud with authorization object `S_ABPLNGVS` and an ABAP Cloud software component.
  - Find unused custom code with usage data (`SCMON`, `SUSG`) and list modifications with `SMODILOG`.
- **SAP's advice for existing systems** (whitepaper author, Björn Panter):
  - Greenfield: stay at A; break out to B only where needed.
  - Brownfield: new code follows the greenfield rule; retire unused old code; watch C closely.
  - "The clean core journey begins with removing D references and decoupling and reducing C references."

> [!IMPORTANT]
> **🏭 In production**
> - Measure before you migrate: run ATC with the level checks and record the clean core share and debt score, so progress is visible.
> - Wrappers are cheap to write and expensive to forget. Keep a list, with an owner and a planned released successor for each.
> - An AI coding assistant can propose the A-level rewrite, but ATC decides if it is clean. Re-run it after every generated change.
>
> *Added by Claude*

## 3.7 Added by Claude, not from the sources

- **Your ECC habits map one to one onto the levels.** Modifications and table writes are D, table reads and internal function modules are C, BAPIs and user exits are mostly B. Rate one of your old programs as practice.
- **Clean core is also an interview filter.** Expect "how would you build this without touching the core?" for almost any S/4HANA design question.
- **Side-by-side is not automatically clean.** A BTP app that calls an unreleased RFC function module still depends on an internal object; check the remote API's release state too.

## 3.8 Interview corner

**What interviewers listen for:** the four levels with examples, the rating rule, the three extension options, and a reasoned choice for where an AI feature lives.

### 🟢 Basic

<details class="qa"><summary>What does clean core mean?</summary>

- The ERP system stays close to standard: up to date, unmodified, with custom extensions decoupled from SAP's code.
- SAP frames it in five principles: processes, extensibility, data, integration, operations.
- It applies to private cloud and on-premise S/4HANA; the public cloud is extend-only by design.
- *Stronger answer:* add that SAP now measures it with levels A to D instead of a yes-or-no label.

</details>

<details class="qa"><summary>What are the four clean core levels?</summary>

- A: released APIs and extension points only.
- B: classic APIs SAP has nominated, such as BAPIs and user exits.
- C: internal SAP objects, including reading SAP tables.
- D: not recommended: modifications, table writes, implicit enhancements.
- *Stronger answer:* explain the lowest-level rule and the ATC priority each level triggers.

</details>

### 🟡 Intermediate

<details class="qa"><summary>How do you find out whether an SAP object is safe to use?</summary>

- Check its state in the Cloudification Repository: released, classicAPI, internalAPI or noAPI.
- In ADT, look at the API state and the released successor in Properties.
- For remote use, check the SAP Business Accelerator Hub.
- *Stronger answer:* mention that ATC with the level checks does this for every object in a transport.

</details>

<details class="qa"><summary>When do you choose on-stack over side-by-side?</summary>

- On-stack: data mostly in S/4HANA, the same transaction, heavy SQL, or a custom API for other apps.
- Side-by-side: users without S/4HANA logins, mobile, own lifecycle and scaling, platform services such as AI.
- Key user tools for simple last-mile and analytical changes.
- *Stronger answer:* say that most real solutions combine them, for example an on-stack RAP API called by a side-by-side agent.

</details>

### 🔴 Senior

<details class="qa"><summary>A brownfield S/4HANA system has thousands of Z-objects from ECC. How do you start the clean core journey?</summary>

- Measure: ATC with level checks, clean core share, technical debt score, usage data.
- Retire unused code first, then remove D references, then decouple and reduce C.
- New code: level A by default, B only with a wrapper and a plan.
- *Stronger answer:* set ATC transport blocking with a baseline, so new debt stops while old debt is paid down in planned waves.

</details>

> [!TIP]
> **🧩 Design question:** A buyer wants an AI assistant that reads open purchase orders, explains delivery risks and, after approval, changes the delivery date. Which parts run on-stack and which side-by-side, and which clean core level does each part reach?

## Cheat sheet

| Level | Means | Example | ATC |
|---|---|---|---|
| A | Released | `I_BusinessPartner`, released BAdI | none |
| B | Classic API | `BAPI_PO_CREATE1`, user exit | Priority 3 |
| C | Internal | `SELECT` from an SAP table | Priority 2 |
| D | Not recommended | Modification, table write | Priority 1 |

| Option | Pick when |
|---|---|
| Key user | Simple last-mile or analytical change |
| Developer on-stack | Same transaction, data in S/4HANA, custom API |
| Side-by-side | External users, mobile, own lifecycle, AI services |

## Recap

- Clean core keeps S/4HANA close to standard; it applies to private cloud and on-premise systems.
- Levels A to D replaced the three-tier model; an extension takes its lowest level.
- The Cloudification Repository, ADT and ATC tell you each object's level.
- Key user, developer on-stack and side-by-side are combined, not chosen once.
- AI features can live on-stack (ABAP AI SDK) or side-by-side (Python, Joule Studio); either way they must use released or wrapped APIs.

## Practice

1. Take one of your old ECC programs and rate each SAP object it uses with `clean_core.py`.
2. Look up `BAPI_PO_CREATE1` and the table `EKKO` in the Cloudification Repository viewer and note their states and successors.
3. Answer the design question above with a sketch: which parts run on-stack, which side-by-side, and their levels.

## How this chapter was checked

- **Read in full on 17 Dec 2026:**
  - SAP Community (SAP blogs): *Why Clean Core matters* (Björn Panter, 11 Aug 2025) with its 14 comments, and *Business Excellence with SAP's New Clean Core Extensibility Levels* (Venu Gaddam, 25 Aug 2025) with its comparison table and 10 comments
  - SAP's *Clean Core Extensibility* whitepaper, **2026 edition** (53 pages, document 243569, 08/26). The blog's link now opens this edition; the 2025 version it describes was not available. Its separate FAQ document was not read.
  - SAP Learning, *Practicing Clean Core Extensibility for SAP S/4HANA Cloud*: the lessons *Exploring Clean Core Extensibility Best Practices*, *Explaining Key User Extensibility*, *Explaining Developer Extensibility*, *Explaining Side-By-Side Extensibility* and *Evaluating Extensibility Options* (with its decision tree). Not read: *Introducing the SAP S/4HANA Cloud Extensibility Model* and *Setting Up For Clean Core Development*.
- **Video transcript read in full:** SAP Developers (Devtoberfest), *Developing and Transforming your ABAP Custom Code for Clean Core*, 57 min, 14 Oct 2024, Olga Dolinskaja and Thomas Fiedler. It predates the levels; only its migration steps and ATC set-up are used (3.3, 3.6).
- **SAP Notes 3578329 and 3565942:** named in the sources, not read (SAP login needed).
- **Run with Python 3.12:** `clean_core.py` printed the output shown.
- **Not run:** the ABAP snippet; there is no S/4HANA system here.

## Sources and further reading

- SAP Community (SAP blog), *Why Clean Core matters - Get some insights into our brand new Extensibility Whitepaper*: https://community.sap.com/t5/technology-blog-posts-by-sap/why-clean-core-matters-get-some-insights-into-our-brand-new-extensibility/ba-p/14163750
- SAP, *Clean Core Extensibility* whitepaper (2026 edition, PDF, linked from the blog above)
- SAP Community (SAP blog), *Business Excellence with SAP's New Clean Core Extensibility Levels: Why, What and How*: https://community.sap.com/t5/technology-blog-posts-by-sap/business-excellence-with-sap-s-new-clean-core-extensibility-levels-why-what/ba-p/14191481
- SAP Learning, *Practicing Clean Core Extensibility for SAP S/4HANA Cloud* (S4D426): https://learning.sap.com/courses/practicing-clean-core-extensibility-for-sap-s-4hana-cloud
- SAP Developers (YouTube, Devtoberfest), *Developing and Transforming your ABAP Custom Code for Clean Core*: https://www.youtube.com/watch?v=PVCxotz4t2A
- Cloudification Repository viewer: https://sap.github.io/abap-atc-cr-cv-s4hc

**Watch**
- *Developing and Transforming your ABAP Custom Code for Clean Core* (57 min): ATC, quick fixes and wrappers in ADT, live. Remember it uses the older three-tier names.

Previous: [Low-code vs pro-code at SAP](low-code-vs-pro-code.md)
