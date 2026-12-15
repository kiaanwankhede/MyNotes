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

### 3.2 The Discovery Center

- SAP's **Discovery Center** lists every BTP service.
- On 19 Nov 2026 it showed **84 platform services** in five solution areas.

![SAP Discovery Center service catalogue: 84 platform services, filters for solution area, commercial model, provider and region, and Free Tier and Always Free badges on the service tiles](../sap-btp/images/discovery-center-catalog.png)

### 3.3 The environments

| Environment | What it is | Runs where |
|---|---|---|
| Neo | SAP's original runtime (Java, HTML5, JavaScript) | SAP's own data centres |
| Cloud Foundry | Open-source PaaS run by SAP; you `cf push` apps in many languages | Hyperscalers |
| Kyma | Managed Kubernetes for containers and serverless functions | Hyperscalers |
| ABAP environment | ABAP Cloud development and runtime (also called Steampunk) | Hyperscalers |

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
