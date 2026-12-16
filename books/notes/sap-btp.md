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
- **PaaS on BTP:** you build or deploy something on it.
- **SaaS on BTP:** you only configure it.
  - Technical: Cloud Transport Management
- **Rule of thumb from the lecture:** a **Deploy** button means PaaS.
- **The one exception given:** AI Launchpad has a Deploy button but is SaaS. The model is actually deployed into **AI Core**, the PaaS behind it.
- You can't deploy anything *on* a SaaS app. The subaccount and the global account themselves are PaaS: you run applications on top of them.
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

- An **environment** is a server you run your own code on.
- Enable Cloud Foundry with **Enable Cloud Foundry** on the overview page. Or create it from Service Marketplace: it is listed with type Environment.
- Kyma and ABAP show an enable option only once their entitlement is assigned to the subaccount. Cloud Foundry is usually entitled already.
- Best practice: enable **one environment per subaccount**.

| | Cloud Foundry | Kyma | ABAP environment |
|---|---|---|---|
| Built on | Open-source Cloud Foundry | Open-source Kubernetes (project Kyma) | |
| You run | Apps in Java, Node.js, Python, Go, Ruby, PHP, .NET and more, through buildpacks | Anything that runs on Kubernetes: containers, microservices, even third-party databases | ABAP Cloud code only |

- Cloud Foundry and Kyma can run the same languages. The real choice is the operating model: push code and let Cloud Foundry handle the rest, or manage containers on Kubernetes.
- Creating an instance of a paid service, such as SAP AI Core, in a Cloud Foundry space adds no Cloud Foundry charge: you pay for the service. Cloud Foundry memory is charged for the apps you deploy yourself.
- The subaccount's left menu gains a **Cloud Foundry** section (Spaces, Space Quotas, Org Members) once Cloud Foundry is enabled.
- **Spaces** are isolated areas inside it where apps and instances live.

### 3.4 Choosing a region

- A service missing from a region cannot be subscribed there, whatever your licence says.
- **Where are the users?**
- **What does it talk to?** Services that exchange data should sit in the same region.
- **What do the rules say?** Data residency can fix the answer. EU personal data, for example, may have to stay in the EU, and "EU Access" regions add restrictions on who may support it.

### 3.5 What multitenancy means on BTP

- A multitenant app is deployed **once**, in a **provider subaccount**.
- Each customer subaccount (**consumer**) subscribes, and gets its own **tenant**: isolated data, own users, own URL.
- The SaaS Provisioning service (SaaS Registry) handles those subscriptions.
- That is why "tenant ID" equals "subaccount ID": a subscribing subaccount is the tenant. Cloud Transport Management is itself a multitenant app.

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
- A subaccount gives the apps inside it a place to run, plus features they share: users and roles, connections to other systems, environments.

![Subaccount LeaveApp-Dev, Overview, General: 19 entitlements, 0 instances and subscriptions, subdomain, tenant ID and subaccount ID (pixelated), provider AWS, region US East (VA), environment Multi-Environment, Used for Production No, Beta Features Disabled, and an Enable Cloud Foundry button](../sap-btp/images/sa-overview-general.png)

### 5.3 Creating subaccounts

- A custom app usually gets one subaccount per landscape tier, such as `LeaveApp-Dev`, `LeaveApp-Test` and `LeaveApp-Prod`.
- Some services are different: Cloud Transport Management is one central instance that moves releases between the dev, test and prod subaccounts. It is never tripled.
- Too many tiers cost money and admin time. Too few let untested changes reach production.

| What you do with the service | Tiers | Subaccounts |
|---|---|---|
| Build something: code, integration flows, automations, database schemas (PaaS) | 3 | Dev → Test → Prod |
| Only configure a finished SAP app (SaaS) | 2 | Test → Prod |
| Shared developer and transport tools: Business Application Studio, Cloud Transport Management, CI/CD | 1 | One central subaccount |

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

**Application, Service, Environment: the three marketplace types**

![Service Marketplace in the trial subaccount (47 services): the Type filter open with All, Service, Application and Environment, next to the Environment, Solution and Status filters](../sap-btp/images/sa-service-marketplace-filters.png)

| Marketplace type | After creating it, appears under | What you get | Asks for a runtime environment? |
|---|---|---|---|
| **Application** | Subscriptions | A finished app with a URL and a UI | No |
| **Service** | Instances | A service instance (credentials, a microservice, or a backend) | Yes |
| **Environment** | Environments | A runtime for custom code (Cloud Foundry, Kyma) | Not applicable |

- One service can offer both types. Cloud Transport Management's `lite` plan is an application (no environment asked); its `standard` plan is an instance.

### 5.6 Authorize: role collections

- **An app's role collections exist only after you subscribe.**
- *Subaccount → Security → Users → select the user → Role Collections → Assign Role Collection*.

![Assign Role Collection dialog: Subaccount Service Administrator, Subaccount Viewer, TMS_LandscapeOperator_RC and TMS_Viewer_RC offered](../sap-btp/images/acct-assign-role-collection.png)

### 5.7 A custom app: deploy to a space, then bind a service

1. *Cloud Foundry → Spaces → Create Space*, for example `App1Dev`.
2. Open the space → **Deploy Application** → browse the archive and manifest (or custom settings) → **Deploy**.
3. *Service Marketplace → Authorization and Trust Management Service → Create*. Choose plan `application`, runtime **Cloud Foundry**, and the **same space**.
4. Open the instance → **Bound Applications → Create** → pick the app.

![Space App1Dev, Deploy Application: file location cf-static-fileapp.zip (zip, war, jar or ear), deploy with Manifest or Custom Settings, manifest location, Start application after deploy](../sap-btp/images/cf-deploy-application.png)

![Space App1Dev, Applications: testApp Started, 1/1 instances, 512 MB disk and 1 GB memory per instance; available memory down from 4 GB to 3 GB](../sap-btp/images/cf-app-started.png)

![New Instance for Authorization and Trust Management Service: plan application, Runtime Environment Cloud Foundry, Space to select, instance name](../sap-btp/images/cf-xsuaa-instance-in-space.png)

![Instance authorizationserv (technical name xsuaa, plan application, runtime Cloud Foundry, scope App1Dev) with Bound Applications (0), a Create button, and Service Keys (0)](../sap-btp/images/cf-xsuaa-bound-applications.png)

- **Binding** injects the instance's credentials into the app's environment, so the app can use the feature without hard-coded secrets.
- Developers still write the code that uses it, such as role checks for XSUAA.
- An app can only bind to instances **in its own space**.
- One instance can be bound to several apps in the same space, but the trainer recommends one per app. Dev and QA spaces each need their own instances, because an app binds only within its space.

```bash
# Not run (needs a Cloud Foundry login). The same steps with the cf CLI
cf login -a https://api.cf.us10-001.hana.ondemand.com     # API endpoint from the subaccount overview
cf create-space App1Dev && cf target -s App1Dev
cf push testApp -p cf-static-fileapp.zip                    # or a manifest.yml with cf push
cf create-service xsuaa application authorizationserv       # service technical name, plan, instance name
cf bind-service testApp authorizationserv
cf restage testApp
```

### 5.8 Where your app's own data lives

- A custom app on BTP (a leave app, a supplier portal) creates data of its own:
  - SAP HANA Cloud on BTP, or
  - a hyperscaler database such as PostgreSQL or Redis through Resource Providers
- S/4HANA's own database is not the app's database. The app reads and writes S/4HANA data **through APIs**.
- That is the clean-core idea: no custom tables inside S/4HANA, so its upgrades stay simple. The extension and its data live on BTP.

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

## 7. Users and role collections

### 7.1 Access is granted level by level

- BTP has several places a person can work in. Each one has its **own users and own role collections**.
- Adding someone at one level gives them **nothing** at the next one down.

| Person needs to… | Add them at | Give them |
|---|---|---|
| Manage entitlements, formations, global users | Global account | A global-account role collection |
| Hand out a directory's licences to its subaccounts | A directory with user management | Directory Administrator (Directory Viewer to only look) |
| Work in a subaccount (destinations, subscriptions, users) | Subaccount | Subaccount role collections |
| Use an app such as Cloud Transport Management | The subaccount where the app runs | That app's role collections |
| Deploy apps in Cloud Foundry | Cloud Foundry org and space | Org or space roles |

- Role collections in the global account don't exist in subaccounts, and the reverse is also true.
- Whoever creates a directory, subaccount, org or space gets access to it automatically.

### 7.2 Adding a user

- *Global account (or subaccount) → Security → Users → Create*. Enter the email, pick the **Identity Provider**, then **Create**.

![Global account Users: Create User dialog with user name, Identity Provider "Default identity provider", and e-mail; other users' emails pixelated](../sap-btp/images/sec-ga-create-user.png)

- **Default identity provider** means SAP's own user store behind sap.com. Every new global account and subaccount trusts it out of the box.
- So the person must have an sap.com account **with the same email** before they can log in.
- Creating the user only lets them in. Until you assign a role collection, they see empty or greyed-out pages.

**Why companies replace the default identity provider**
- A company with 50,000 employees will not ask everyone to create an sap.com account, or keep its staff list at SAP.
- Instead it runs its own user store in **SAP Cloud Identity Services**, which is a BTP service, and connects it under *Security → Trust Configuration*.
- Then employees log in with company accounts and single sign-on.

### 7.3 Roles, role templates and role collections

| Term | What it is |
|---|---|
| **Role template** | The permission definition an application ships with |
| **Role** | A concrete role built from a template, for one application |
| **Application identifier** | Which application the role belongs to (for example `xsuaa!t1`, `cmp!b70961`) |
| **Role collection** | A bundle of roles you assign to users or groups |

- **You never assign a role directly.** Users only ever get role collections.

### 7.4 Token validity

- *Token Validity* sets how long the tokens of SAP Authorization and Trust Management service (XSUAA) last, for every app in the subaccount.

| Token | What it does | Default | Allowed range |
|---|---|---|---|
| Access token | Proves who you are on each call to an app or API | 43,200 s (12 hours) | 60 s to 24 hours |
| Refresh token | Gets new access tokens without a new login; when it expires, you log in again | 604,800 s (7 days) | 60 s to 1 year |

![Subaccount trial, Security → Settings: tabs Trusted Domains, Token Validity and Signing Keys; Token Validity sliders show the current access token validity of 43200 seconds and refresh token validity of 604800 seconds, with a Set Token Validity button](../sap-btp/images/sa-settings-token-validity.png)

### 7.5 Who creates gets access

- A creates subaccount S1 and becomes its administrator automatically. B has no access to S1 yet.
- B gets in either by using **Add Me as Admin** on S1, or by A adding B under S1's *Security → Users*.
- A makes a third person, C, Directory Administrator of D1. C can now hand out D1's quota, but has no access inside the subaccounts below until added.
- A enables Cloud Foundry in S1, and creates a space. Other S1 admins must be added as org and space members to see them.

**Skip the hierarchy**
- A developer who only deploys apps can be added **straight to one Cloud Foundry space** as a Space Developer.
- They need no role at the global account, directory, subaccount or org level.
- Grant access only where the work happens: that is least privilege, and it keeps reviews short.

**Who does the adding**
- Usually the BTP administrator creates directories, subaccounts, orgs and spaces and adds the first users. Security consultants look after the identity services and the complex cases.
- Some customers want every access granted by security. Then the admin only creates the entities and adds the security team, who add everyone else.
- Day-to-day user creation is automated through the identity provider rather than typed in by hand.

## 8. Directories

### 8.1 Why directories

- If all subaccounts sit flat under the global account:
  - one global account admin hands out every licence, and everyone queues for them
  - nobody can see cost per team
  - user management turns into a long, flat list
- SAP's answer is the **directory**: a folder in the cockpit that behaves like a small global account. It can hold subaccounts and further directories.

### 8.2 Creating a directory and handing it licences

- Real UI path: *Global account → Account Explorer → Create → Directory*.
- Fill in **Display Name** and **Parent**: the global account, or another directory. **Advanced** holds the optional features and labels.

![Create Directory dialog in Account Explorer: Display Name, Description, Parent set to the global account, and a collapsed Advanced section; the hint says the cockpit supports multi-level directories](../sap-btp/images/dir-create-directory.png)

1. The global account admin opens *Entitlements → Entity Assignments*, selects the **directory**, adds the plan and quota, and saves.
2. The directory admin opens the directory's *Entitlements → Entity Assignments*, selects a **subaccount** below it, adds the plan, and saves.

- **When the quota is used up there is no request button in BTP.** The subaccount owner asks the project owner, who asks the business to buy more.
- Under a consumption model every service is available in unlimited quantity, so the real gate is approval, not quota.
- **Auto-assign:** a directory entitlement can be set to give a fixed quota automatically to every subaccount *created in or moved into* the directory. Subaccounts already there are not changed.

### 8.3 Who watches the money

- Usually a project manager, a business analyst or a cost owner. Give them the usage reporting roles, not admin rights.
- SAP has dedicated roles for this: *Global Account Usage Reporting Viewer* and *Directory Usage Reporting Viewer*.
- The solution architect designs the landscape and explains the bill, but doesn't track it day to day.

## 9. Identity: Cloud Identity Services and trust

### 9.1 Why an identity provider

- Keep every employee **once**, in one central system: the **identity provider (IdP)**. It stores identities and checks logins.
- Each application, the **service provider (SP)**, **trusts** the IdP. When you open the app, it sends you to the IdP's login page, then lets you in.
- Logged in once in a browser session, you open the next trusting app without typing your password again: **single sign-on (SSO)**.

| Term | Meaning |
|---|---|
| Authentication | Proving **who** you are (user and password, 2FA) |
| Authorization | Deciding **what** you may do (role collections) |

### 9.2 The default identity provider, and replacing it

- Every new global account and subaccount trusts **SAP ID service** (`accounts.sap.com`), SAP's own tenant of Cloud Identity Services. This is the **default identity provider**.
- Use your own tenant of **SAP Cloud Identity Services**. It integrates with other SAP solutions most easily.
- If the company already has a corporate IdP, put Cloud Identity Services **in front of it as a proxy**: SAP apps trust Cloud Identity Services, which forwards logins to the corporate IdP.
- For **platform users** (cockpit, btp CLI, Cloud Foundry CLI), Cloud Identity Services is **mandatory**. For business users of apps it is strongly recommended.
- **Why SAP insists on its own tenant in between (trainer):** SAP ties its automation to Cloud Identity Services. Formations and the Integration Automation service set up trusts by themselves, and the AI tools assume it. A direct trust from SAP apps to Entra ID or Okta loses all of that.

### 9.3 What SAP Cloud Identity Services contains

| Service | Short name | What it does |
|---|---|---|
| Identity Authentication | IAS | Login pages, password and 2FA/MFA policies, branding, and the **trust** with applications. Most of this chapter happens here |
| Identity Provisioning | IPS | Copies users and groups between systems, for example from SuccessFactors or Entra ID into the tenant, and on to target apps |
| Identity Directory | IDS | The store of users, their attributes and their groups (with a SCIM 2.0 API). It generates the Global User ID, the user's unique ID across the landscape |
| Authorization Management | AMS | Policy-based authorizations for applications |

### 9.4 Two ways to build trust: SAML 2.0 and OpenID Connect

| | SAML 2.0 | OpenID Connect (OIDC) |
|---|---|---|
| Built on | XML messages (signed assertions) | OAuth 2.0 and JSON Web Tokens (JWT) |
| Setup in a BTP subaccount | Manual: download and upload metadata XML on both sides | **Establish Trust** wizard: a few clicks, BTP creates the app in the tenant |
| Expiry | Assertions carry a validity window | Tokens carry an expiry; BTP's token lifetimes are set per subaccount |
| SAP's position | Still supported through a Cloud Identity Services tenant | **Strongly recommended**; required by some services, such as new SAP Build Work Zone subscriptions |
| Typical use | Many SAP cloud apps outside BTP: SuccessFactors, Ariba, Fieldglass, SAP Analytics Cloud, Signavio, Datasphere (the trainer's list) | BTP subaccounts, and always the global account (platform trust) |

- **The course:** SAP has deprecated SAML for BTP; it won't be supported in productive accounts, and the metadata download will disappear. Never use SAML for BTP.
- **SAP's docs:** SAP strongly recommends OIDC and offers a migration from SAML to OIDC. SAML 2.0 remains possible if you connect a Cloud Identity Services tenant.
- **The trainer's second reason:** SAP's automated trust setups, by formations and the Integration Automation service, work only with OIDC.

### 9.5 Platform trust and application trust

| | Application trust | Platform trust |
|---|---|---|
| Created in | Each **subaccount**, under Trust Configuration | The **global account**, under Trust Configuration (Establish Trust, OIDC only) |
| Used by | **Business users** of apps subscribed or deployed in that subaccount | **Platform users**: cockpit, btp CLI, Cloud Foundry CLI |
| Applies to | That one subaccount and its apps | The global account, directories, subaccounts and Cloud Foundry |
| Shows in a subaccount as | "Custom Identity Provider for Applications" | "Custom Identity Provider for Platform Users" (inherited) |

- The wizard asks for an **origin key**, the identifier users type in tools such as the Cloud Foundry CLI. It can't be changed later. It also names an **initial global account administrator** from the tenant.
- **Logging on through your tenant:** the normal cockpit URL still uses the default identity provider. Each level's Trust Configuration shows an **Open** link with your tenant in it, for example `https://emea.cockpit.btp.cloud.sap/cockpit/?idp=mytenant.accounts.ondemand.com`. Share that link.
- Platform users then need their role collections at each level, the same as before. Group mapping works here too.

### 9.6 Shadow users

- When someone logs on to a subaccount through a trusted IdP, BTP stores a copy of them: a **shadow user**, built from what the IdP sends (user ID, first and last name, email).
- That is the user you see under *Security → Users*, with the trust's name in the Identity Provider column.
- A user from the default identity provider and the same person from your tenant are **two different users**. Role collections given to one don't apply to the other.

### 9.7 Federated authorization: role collections from groups

- Authentication tells the subaccount **who** you are. **Federated authorization** also decides **what** you may do, from attributes the IdP sends at each login.
- Each application in the tenant has an *Attributes* list: what is sent at login. Defaults include `first_name`, `last_name`, `mail` and `user_uuid`.
- Add an attribute and choose its source: **Identity Directory** (the tenant's own store), the corporate IdP, or an expression.

```mermaid
sequenceDiagram
    participant U as User
    participant I as Identity Authentication
    participant S as Subaccount (XSUAA)
    U->>I: log on
    I->>S: token with groups = [cTMS_Operator]
    S->>S: mapping cTMS_Operator → TMS_LandscapeOperator_RC
    S->>U: app opens with operator rights
```


```python
# What the subaccount does at logon, reduced to its logic
token = {"sub": "P000123", "email": "ravi@example.com",
         "groups": ["cTMS_Operator", "Sales_Viewer"]}

mappings = {  # (attribute, value) -> role collection
    ("groups", "cTMS_Operator"): "TMS_LandscapeOperator_RC",
    ("groups", "cTMS_Viewer"): "TMS_Viewer_RC",
}

granted = {rc for (attr, value), rc in mappings.items()
           if value in token.get(attr, [])}
print(sorted(granted))   # ['TMS_LandscapeOperator_RC']
```
