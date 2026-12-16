# SAP BTP

## 1. Cloud computing

### 1.1 What cloud computing means

- **Computing** is calculation done by electronic devices: CPU, memory, storage, network gear.
- **Cloud computing** is using those resources over the internet while the hardware sits somewhere else.
- You reach them in two ways: a **web browser** or a **command-line interface (CLI)**.

### 1.2 Why companies move to the cloud

| Benefit | What it means |
|---|---|
| High availability | |
| Scalability | |
| Reliability | Automatic failover between regions after a failure |

### 1.3 Two "deployment model" ideas that people mix up

- **Cloud deployment model:** public cloud or private cloud.
- **Cloud resource deployment model:** IaaS, PaaS or SaaS.
- **Public cloud:** your workload lands on shared racks in the provider's data centre.
- **Private cloud:** a customer pays for a dedicated, fixed part of the data centre under its own contract.
- **On-premise:** the hardware is in *your* building and you run it.

### 1.4 From on-premise to IaaS, PaaS and SaaS

- **On-premise: you own every layer**
- **IaaS: rent the hardware layer**
  - You choose the OS when you launch a virtual machine, so the OS is still your decision.
- **PaaS: also rent the platform**
  - The provider turns the tools you used to install into services you subscribe to.
  - Runtimes, databases, a web IDE, test and DevOps tools: click subscribe, get a URL, start working.
  - You still choose the runtime (for example Cloud Foundry or Kyma on BTP), write the code and own the data.
- **SaaS: rent the finished application**
  - The vendor builds, hosts and upgrades the whole app. You buy user licences and sign in with a URL.
  - You never see the database behind it. You read your data out through the APIs the vendor offers.

### 1.5 Virtualization

- A **hypervisor** is software installed on physical hardware. It carves that hardware into virtual machines (VMs).

## 2. SAP's road to the cloud

### 2.1 Build and buy

- SAP moved to the cloud later than its rivals, so building everything from scratch was too slow.
- It built some products (S/4HANA Cloud) and **acquired** cloud companies for the rest.

### 2.2 From NetWeaver Cloud to BTP

- **2012, SAP NetWeaver Cloud.** SAP's first platform ran in SAP's own data centres. Its code name was **Neo**, a server-as-a-service.
- **2013, SAP HANA Cloud Platform:** HANA database running in its cloud, so apps and database could both run there.
- **2017, SAP Cloud Platform:** could use non-HANA databases too.
- **2021, SAP Business Technology Platform (BTP).** The current name, by then running mainly on hyperscalers.

### 2.3 Why SAP moved to hyperscalers

- Running data centres was never SAP's strength.
- AWS, Azure and Google Cloud already had data centres around the globe, reachable from their own consoles.
- SAP's deal with them, in plain terms:
  - SAP places its software packages in their data centres
  - customers pick the location from the BTP cockpit
  - the hyperscaler runs the software, and SAP pays for the usage
- The hyperscaler only runs a service for a customer who holds an SAP licence for it.
- SAP is phasing out its own data centres for BTP. It keeps them for products such as S/4HANA Cloud Public Edition and IBP, but BTP services run on AWS, Azure and Google Cloud.

## 3. SAP BTP

### 3.1 What BTP is, and what it is for

- **SAP BTP is a platform as a service.**
- Some single BTP services feel like SaaS: Cloud Transport Management gives you a finished app with a URL.
- **SAP BTP** is a platform with hundreds of technical services. A customer uses them to:
  - **build** new apps or extensions
  - **integrate** SAP and non-SAP systems
  - **automate** processes and **secure** the whole landscape
  - **run DevOps** and **add AI**
- An **extension** adds what a standard product lacks, for example a custom step in SuccessFactors or S/4HANA.
- You can also build a **standalone app** on BTP, such as a customer portal or a leave-management app.

### 3.2 Discovery Center: the catalogue of every BTP service

- SAP's **Discovery Center** lists every BTP service.
- On 19 Nov 2026 it showed **84 platform services** in five solution areas.
- Tile labels: **Free Tier** (a free plan exists inside a paid account), **Always Free** (never charged), **Beta** (not yet generally available).

![SAP Discovery Center service catalogue: 84 platform services, filters for solution area, commercial model, provider and region, and Free Tier and Always Free badges on the service tiles](../sap-btp/images/discovery-center-catalog.png)

**Anatomy of a service page**
- Open any service tile and you get the same tabs.
- **Overview:** features, demo videos, and a Resources panel. Then **Pricing**, **Related Missions**, **Roadmap** and **Customer Stories**.

![Discovery Center page for SAP Integration Suite, advanced event mesh: tabs Overview, Pricing, Related Missions, Roadmap and Customer Stories, with a Resources panel listing Help Portal, Feature Scope Description, Initial Setup and API Documentation](../sap-btp/images/dc-service-page-tabs.png)

- For what changed recently, use **What's New for SAP BTP** on the Help Portal. You can filter it by component, environment and date.

### 3.3 The environments

| Environment | What it is | Runs where |
|---|---|---|
| Neo | SAP's original runtime (Java, HTML5, JavaScript) | SAP's own data centres |
| Cloud Foundry | Open-source PaaS run by SAP; you `cf push` apps in many languages | Hyperscalers |
| Kyma | Managed Kubernetes for containers and serverless functions | Hyperscalers |
| ABAP environment | ABAP Cloud development and runtime (also called Steampunk) | Hyperscalers |

- The subaccount's left menu gains a **Cloud Foundry** section (Spaces, Space Quotas, Org Members) once Cloud Foundry is enabled.

### 3.4 Choosing a region

- A service missing from a region cannot be subscribed there, whatever your licence says.
- **Where are the users?**
- **What does it talk to?** Services that exchange data should sit in the same region.
- **What do the rules say?** Data residency can fix the answer. EU personal data, for example, may have to stay in the EU, and "EU Access" regions add restrictions on who may support it.

## 4. Around BTP: data, AI and S/4HANA

### 4.1 SAP Business Data Cloud: the data tools moved out

- Datasphere and SAC used to run as BTP services. SAP then grouped its data and analytics tools into a separate product, **SAP Business Data Cloud (BDC)**.
- BDC is **provisioned from SAP for Me** (`me.sap.com`), not from the BTP cockpit.
- HANA Cloud still runs on BTP, while its data is consumed in BDC.
- Typical flow: get data from many systems into Datasphere, clean and model it, then report and plan on it in SAC.

### 4.2 SAP Business AI Platform (2026)

- SAP announced the **SAP Business AI Platform (BAIP)**.
- It unifies **BTP, Business Data Cloud and SAP Business AI** in one governed environment.
- **BTP is a part of BAIP, not replaced by it.**

### 4.3 S/4HANA Cloud: Public and Private Edition

- **S/4HANA Cloud Public Edition** is SaaS. You order it, SAP sends a URL and users, and everything runs in the browser.
- **S/4HANA Cloud Private Edition** is your own S/4HANA system on a hyperscaler, set up by SAP. It behaves much like on-premise, with newer features.
- Private Edition keeps on-premise flexibility: GUI and Fiori access, and your own code in the system.
- Public Edition allows only what SAP opens up: key-user (in-app) extensibility and side-by-side extensions on BTP.
- In Public Edition only SAP upgrades the system or changes standard functionality.

### 4.4 The buying programs

| Program | For whom | What it bundles |
|---|---|---|
| **RISE with SAP** | Existing ECC or S/4HANA on-premise customers moving to the cloud | S/4HANA Cloud (usually Private Edition) |
| **GROW with SAP** | Net-new, often mid-size, customers starting in the cloud | S/4HANA Cloud Public Edition |
| **CPEA (now BTPEA) or Pay-As-You-Go** | | |

## 5. From global account to your first subscription

### 5.1 Global account: the contract

- The global account is the digital form of the contract. It holds every licence (service and plan) and how much of each (quota).
- Real UI path: *Global account → Entitlements → Service Assignments*.

![Global account, Service Assignments: searching "trans" shows Cloud Transport Management with technical name alm-ts and plan lite (Application), and transport with plan standard](../sap-btp/images/acct-service-assignments.png)

### 5.2 Subaccount

- A **subaccount** belongs to a global account and points at **one region of one provider**.

### 5.3 Creating subaccounts

- A custom app usually gets one subaccount per landscape tier, such as `LeaveApp-Dev`, `LeaveApp-Test` and `LeaveApp-Prod`.
- Some services are different: Cloud Transport Management is one central instance that moves releases between the dev, test and prod subaccounts. It is never tripled.
- **Copy an existing subaccount**
  - Pick the **Source Subaccount** and keep **Copy service plan assignments** on.
  - The new subaccount gets the same entitlements. **Subscriptions and instances are not copied**: you still subscribe in each one.

![Create as New Subaccount: source subaccount LeaveApp-Dev, display name, region US East (VA) - AWS, subdomain, Copy service plan assignments switched on, Used for production and Enable beta features check boxes, Labels](../sap-btp/images/acct-create-as-new-subaccount.png)

![Create Subaccount with Advanced open: Enable beta features ticked and a label named leaveapp](../sap-btp/images/acct-create-subaccount-labels.png)

### 5.4 Entitlements

- The hyperscaler will not run a paid service until it sees a licence in that region. You show it by assigning an **entitlement** to the subaccount.
- An entitlement is a **service plan** plus a **quota**.
- Free and always-free services are entitled automatically when a subaccount is created. Paid ones you add by hand.
- *Global account → Entitlements → Entity Assignments → select the subaccount → Edit → Add Service Plans*.

![Add Service Plans for subaccount cTMS: Cloud Transport Management selected, with two plans offered, standard (programmatic access) and lite (Application), whose quota is limited to 500 MB and one-week retention](../sap-btp/images/acct-add-service-plans.png)

| View | Where | Shows |
|---|---|---|
| Service Assignments | Global account → Entitlements | Everything the company bought, and total quota |
| Entity Assignments | Global account → Entitlements | What each subaccount or directory has been given |
| Entitlements | Subaccount | What this subaccount may use now |

- You also can't remove an entitlement that is in use. Unsubscribe or delete the instance first.

### 5.5 Subscribe: install the app in the subaccount

- *Subaccount → Services → Service Marketplace → Cloud Transport Management → Create*.
- Choose the plan (here the application plan) and click **Create**.

![New Instance or Subscription dialog: service Cloud Transport Management, plan to select; a banner says some services are hidden because Cloud Foundry is not enabled](../sap-btp/images/acct-new-subscription.png)

| | Subscription | Service instance |
|---|---|---|
| What you get | Your own tenant of a ready-made SAP application | A service resource your own app binds to (a database, a destination, a credential) |
| How you use it | Open its URL in a browser | Bind it to an app, read its keys from code |
| Needs Cloud Foundry or Kyma | No | Yes, it is created in a CF space or Kyma namespace |
| Example | Cloud Transport Management UI | A HANA Cloud database for your Node.js app |

### 5.6 Authorize: role collections

- **Role collections:** bundles of roles that you assign to users.
- **An app's role collections exist only after you subscribe.**
- *Subaccount → Security → Users → select the user → Role Collections → Assign Role Collection*.

![Assign Role Collection dialog: Subaccount Service Administrator, Subaccount Viewer, TMS_LandscapeOperator_RC and TMS_Viewer_RC offered](../sap-btp/images/acct-assign-role-collection.png)

## 6. Global account tools

### 6.1 Resource Providers: a hyperscaler database for a BTP app

- HANA Cloud is an in-memory database and costs a lot for a small app.
- AWS and Azure sell cheaper managed databases, such as PostgreSQL.
- *Global account → Resource Providers → New Provider*. Pick the provider and enter its credentials.

![New Resource Provider dialog: provider AZURE, display name, technical name, description, and Azure Client (Application) ID, Client Secret, Tenant ID and Subscription ID](../sap-btp/images/rp-new-resource-provider.png)

- Then the service shows up in your licences: *Global account → Entitlements → Service Assignments*, search "post".

![Service Assignments: PostgreSQL, Hyperscaler Option with technical name postgresql-db and plan trial](../sap-btp/images/rp-postgresql-hyperscaler-option.png)

- Resource Providers is only for databases. It cannot bring hyperscaler servers or other services into BTP.

### 6.2 Boosters: setup wizards

- A **booster** is a guided, automated setup for a common task.

| Manual path | Booster |
|---|---|
| Create or pick a subaccount | Select the subaccount (and Cloud Foundry org and space) |
| Entity Assignments → add the ABAP environment plan and quota | Assigns the required quota itself (ABAP memory comes in 16 GB units) |
| Subaccount → Service Marketplace → Create | Creates the instance or subscription |
| Assign yourself a role collection | Gives the creating user access automatically (for ABAP) |

![Booster "Prepare an Account for ABAP Trial", step 1 Select Subaccount ("Select a Cloud Foundry subaccount and space"): Subaccount trial, Org (the trial org, pixelated) and Space IS_Prod_Runtime, with Finish and Cancel](../sap-btp/images/booster-abap-select-subaccount.png)

- A paid global account shows many more, including scenarios that pair BTP with S/4HANA, Ariba or SuccessFactors.
- The boosters you see depend on what your company bought.

### 6.3 System Landscape

**Systems: one list of every SAP system you own**
- *Global account → System Landscape → Systems* lists the company's SAP systems.
- It also includes systems that don't run on BTP, such as S/4HANA Cloud, Analytics Cloud, Signavio, LeanIX, IBP, Databricks and Cloud ALM.

![System Landscape, Systems: 34 systems with their Type (SAP Build Process Automation, SAP Build Work Zone, SAP Cloud Identity Services, connectivity add-on for SAP Signavio, SAP Business Data Orchestration) and URL; names and URLs pixelated](../sap-btp/images/sl-systems.png)

**Three ways a system gets on the list**

| Way | When | How |
|---|---|---|
| Auto-discovered | It was bought under the same **customer ID** as this global account | |
| Added by token | Different customer ID (for example, a subsidiary), but the system supports registration | *Systems → Add* → choose type and scenarios → copy the token → paste it in the target system's admin screen |
| Consent request | The system supports neither of the above | *Consent Requests → Request Consent* → by **system URL** or by **system ID and namespace** (from SAP for Me) → the target system's owner approves |

### 6.4 Formations

- A **formation** is a logical group of SAP systems for one business scenario.
- Creating it:
  - shows the scenario in one place
  - starts a background **synchronisation** that sets up baseline trust and connectivity between the systems
- SAP defines three types: **business scenarios**, **integration with a specific BTP service**, and **extensibility**.
  - *Integration with Joule*: Joule plus SuccessFactors, Signavio, SAC, Build Process Automation and more
  - *Side-by-Side Extensibility with Kyma*: a Kyma subaccount plus Commerce Cloud
  - an S/4HANA extension built in Business Application Studio

![Create Formation: name, Formation Type Side-by-Side Extensibility with Kyma, subaccount LeaveApp-Dev, and a note that the subaccount is missing a required Kyma environment instance that must be created later](../sap-btp/images/sl-create-formation-kyma.png)

**When do you need one?**
- Only when the SAP Help guide for your scenario says so. Many integrations, including most Integration Suite work, need none.
  - The trainer's estimate: 70 to 80% of scenarios need no formation. The list is growing fast, from about 5 scenario types three years ago to about 100 now, as SAP automates more of the back-end wiring.

### 6.5 Customer ID, S-user ID and SAP Universal ID

| ID | Belongs to |
|---|---|
| Customer ID | The company's contract with SAP |
| S-user ID | One person *within one customer*; always tied to exactly one customer number |
| SAP Universal ID | One person, for life |
