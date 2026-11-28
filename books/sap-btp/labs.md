# Labs: hands-on in one BTP trial

*Ten labs, one for each of chapters 1 to 10, that build on each other in one free SAP BTP trial: from signing up to an app with its own identity provider.*

> [!NOTE]
> **📍 At a glance**
> - **What's here:** the hands-on labs for chapters 1 to 10, in order, each with a lab card, steps, a check and a clean-up
> - **You need:** an SAP BTP trial (Lab 1 sets it up) and the `btp` and `cf` command-line tools
> - **How to use them:** read the chapter first, then do its lab; keep one trial for all ten
> - **Time:** about 4.5 hours in all · **Cost:** free
> - **Last checked:** 21 Nov 2026 (commands checked against the CLI references; not run here, because they need a trial login)

| Lab | You will | Practises | Needs |
|---|---|---|---|
| Lab 1 | Get a BTP trial and the command-line tools | [1. Cloud computing and the service models](cloud-computing-service-models.md) | nothing |
| Lab 2 | Map your trial's services to BTP's areas | [2. SAP's cloud journey and the BTP landscape](sap-cloud-journey-btp-landscape.md) | Lab 1 |
| Lab 3 | Create a subaccount in a region you choose | [3. Inside BTP: Neo, hyperscalers and regions](btp-neo-hyperscalers-regions.md) | Lab 1 |
| Lab 4 | Entitlement, subscription and role, as commands | [4. Global account, subaccount and your first service subscription](btp-account-model-first-subscription.md) | Labs 1 and 3 |
| Lab 5 | Check a service list against your trial | [5. Choosing BTP services for a requirement](btp-services-for-a-requirement.md) | Labs 1 and 3 |
| Lab 6 | See exactly what a booster did | [6. Global account tools: Resource Providers, Boosters and System Landscape](btp-global-account-tools.md) | Lab 1 |
| Lab 7 | Build a role collection from one role | [7. Users, role collections and access at every level](btp-users-role-collections.md) | Lab 4 and a second user |
| Lab 8 | Push a small app and bind XSUAA with the cf CLI | [8. Inside a subaccount: service types, environments and connectivity](btp-subaccount-walkthrough.md) | Lab 1; Node.js 20 or later |
| Lab 9 | Directories, a move and the one-per-path rule | [9. Directories, landscape tiers and commercial models](btp-directories-tiers-commercial-models.md) | Lab 3 |
| Lab 10 | Trust a tenant from the CLI, and find the shadow user | [10. Identity: Cloud Identity Services, trust and federated authorization](btp-identity-trust-federation.md) | Labs 4 and 7, and a tenant |

**Which lab needs which:**

```mermaid
flowchart LR
    L1["Lab 1<br/>Trial and CLI"] --> L2["Lab 2<br/>Map services"]
    L1["Lab 1<br/>Trial and CLI"] --> L3["Lab 3<br/>Subaccount in a region"]
    L3["Lab 3<br/>Subaccount in a region"] --> L4["Lab 4<br/>Entitle, subscribe, assign"]
    L3["Lab 3<br/>Subaccount in a region"] --> L5["Lab 5<br/>Check a service list"]
    L1["Lab 1<br/>Trial and CLI"] --> L6["Lab 6<br/>What a booster did"]
    L4["Lab 4<br/>Entitle, subscribe, assign"] --> L7["Lab 7<br/>Role collection"]
    L1["Lab 1<br/>Trial and CLI"] --> L8["Lab 8<br/>Push an app, bind XSUAA"]
    L3["Lab 3<br/>Subaccount in a region"] --> L9["Lab 9<br/>Directories and a move"]
    L4["Lab 4<br/>Entitle, subscribe, assign"] --> L10["Lab 10<br/>Trust and shadow user"]
    L7["Lab 7<br/>Role collection"] --> L10["Lab 10<br/>Trust and shadow user"]
```

## 🧪 Lab 1: Get a BTP trial and the command-line tools

> [!NOTE]
> **Lab card**
> - **Goal:** a working SAP BTP trial, and the `btp` and `cf` command-line tools logged in to it
> - **Time:** about 30 minutes · **Cost:** free
> - **Track:** labs 1 to 10 build on each other in the same trial; do them in order

> *Commands: syntax checked against SAP's btp CLI command reference on 21 Nov 2026. Not run here: they need your own trial login.*

**Steps**

1. **Register for a trial** from SAP's trial page. Pick US East (VA) on AWS or Singapore on Azure, the two trial regions ([4.7](btp-account-model-first-subscription.md)).
   - A trial lasts **90 days**. Sign in at least every 30 days. Otherwise SAP Help (*Trial Accounts and Free Tier*) says the trial is suspended; SAP's trial FAQ ([4.7](btp-account-model-first-subscription.md)) says it may be deleted.
2. **Install the `btp` CLI:** SAP Help, *Download and Start Using the btp CLI Client* (Windows, macOS and Linux).
3. **Install the `cf` CLI:** the Cloud Foundry command-line tool, version 8, from the Cloud Foundry project.
4. **Log in and look around:**

    ```bash
    btp                                            # prints the client version
    btp login --sso                                # signs you in through the browser
    btp list accounts/subaccount                   # your trial subaccount, called "trial"
    btp get accounts/global-account --show-hierarchy
    cf --version
    ```

5. **Name the service models** you just touched ([1.4](cloud-computing-service-models.md)):
   - the CLI talks to a **platform** you did not install (PaaS)
   - SAP runs the servers underneath on a hyperscaler (IaaS, [chapter 3](btp-neo-hyperscalers-regions.md))

**Check it worked:** `btp list accounts/subaccount` shows the `trial` subaccount, with its ID and region.

**Clean up:** nothing; keep the trial for the next labs. `btp logout` ends the session.

## 🧪 Lab 2: Map your trial's services to BTP's areas

> [!NOTE]
> **Lab card**
> - **Goal:** see what your trial offers, and sort it into the areas of the table in [2.3](sap-cloud-journey-btp-landscape.md)
> - **Time:** about 20 minutes · **Cost:** free · **Needs:** lab 1

> *Commands: syntax checked against SAP's btp CLI command reference on 21 Nov 2026. Not run here: they need your own trial login.*

**Steps**

1. Find your trial subaccount's ID, and make it the default target for the next commands:

    ```bash
    btp list accounts/subaccount                  # copy the ID of "trial"
    btp target --subaccount <trial-subaccount-id>
    ```

2. List what the subaccount can use:

    ```bash
    btp list services/offering                    # services you can create instances of
    btp list accounts/subscription                # applications you can subscribe to
    btp --format json list services/offering > offerings.json   # the same, as JSON for your notes
    ```

3. Pick ten entries and sort them into the areas of the [2.3](sap-cloud-journey-btp-landscape.md) table: build, integration, security, DevOps, AI and data.
4. Mark each one: **service** (you create an instance) or **application** (you subscribe).

**Check it worked:** you can name at least one trial entry per area, or say which area the trial lacks.

**Clean up:** nothing to remove.

## 🧪 Lab 3: Create a subaccount in a region you choose

> [!NOTE]
> **Lab card**
> - **Goal:** a second subaccount, `lab-dev`, in a region you picked on purpose
> - **Time:** about 15 minutes · **Cost:** free · **Needs:** lab 1

> *Commands: syntax checked against SAP's btp CLI command reference on 21 Nov 2026. Not run here: they need your own trial login.*

**Steps**

1. See which regions your global account may use:

    ```bash
    btp list accounts/available-region
    ```

2. Choose one with the rules in 3.5. Lab 4 subscribes to Cloud Transport Management here, so confirm in Discovery Center that the region offers it.
3. Create the subaccount. The subdomain becomes part of every URL and cannot be changed, so make it unique:

    ```bash
    btp create accounts/subaccount --display-name "lab-dev" \
      --subdomain "<yourname>-lab-dev" --region <region-from-step-1>
    ```

4. The command runs in the background (SAP's tip). Check the result:

    ```bash
    btp list accounts/subaccount                  # copy the new ID
    btp get accounts/subaccount <lab-dev-id>      # region and state
    ```

**Check it worked:** `lab-dev` appears with the region you chose.

**Clean up:** keep `lab-dev`; labs 4 to 10 use it.

> [!TIP]
> **Trial regions**
> - A trial offers only its two regions ([4.7](btp-account-model-first-subscription.md)), so the list in step 1 is short.
> - Shared SAP HANA Cloud HDI containers exist only in `cf-us10` in the trial (SAP Help, *Trial Accounts and Free Tier*). Pick US East if you will try HANA later.

## 🧪 Lab 4: Entitlement, subscription and role, as commands

> [!NOTE]
> **Lab card**
> - **Goal:** course assignment 1 with the `btp` CLI: move the Cloud Transport Management entitlement to `lab-dev`, subscribe, get a role, open the app
> - **Time:** about 30 minutes · **Cost:** free · **Needs:** labs 1 and 3

> *Commands: syntax checked against SAP's btp CLI command reference on 21 Nov 2026. Not run here: they need your own trial login.*

**Steps**

1. See where the entitlement sits now:

    ```bash
    btp list accounts/entitlement --subaccount <trial-subaccount-id>   # look for alm-ts, plan lite
    ```

2. **Free it in the cockpit** ([4.7](btp-account-model-first-subscription.md)): *Global account → Entitlements → Entity Assignments → trial → Edit*. Remove `alm-ts`/`lite` and **Save**.
   - Leave `trial` its Cloud Foundry Runtime: [4.7](btp-account-model-first-subscription.md) warns a trial cannot get it back.
3. Give the entitlement to `lab-dev`, then subscribe:

    ```bash
    btp assign accounts/entitlement --to-subaccount <lab-dev-id> --for-service alm-ts --plan lite --enable true
    btp subscribe accounts/subaccount --subaccount <lab-dev-id> --to-app alm-ts --plan lite
    btp list accounts/subscription --subaccount <lab-dev-id>           # state should read subscribed
    ```

   - `lite` is an application plan with no amount, hence `--enable true`. For a plan with a quota you would use `--amount 1` ([4.8](btp-account-model-first-subscription.md)).
4. Find the role collections the subscription brought, and assign one to yourself:

    ```bash
    btp list security/role-collection --subaccount <lab-dev-id>
    btp assign security/role-collection "<a TMS role collection>" --to-user <your-email> --subaccount <lab-dev-id>
    ```

5. **Log out and in again** ([4.6](btp-account-model-first-subscription.md)), then open the app from *Instances and Subscriptions*.

**Check it worked:** the app opens instead of showing the "at least the Viewer role" error.

**Clean up:** keep the subscription; labs 7 and 10 use it. Lab 10 ends with the full clean-up.

## 🧪 Lab 5: Check a service list against your trial

> [!NOTE]
> **Lab card**
> - **Goal:** take the leave-app service list from [5.3](btp-services-for-a-requirement.md) and check which services your trial really offers
> - **Time:** about 20 minutes · **Cost:** free · **Needs:** labs 1 and 3

> *Commands: syntax checked against SAP's btp CLI command reference on 21 Nov 2026. Not run here: they need your own trial login.*

**Steps**

1. Copy the services from the leave-app mapping in [5.3](btp-services-for-a-requirement.md) into a table: *service | needed for | in trial? | plan*.
2. Ask the trial:

    ```bash
    btp list services/offering --subaccount <lab-dev-id>       # services you can instantiate
    btp list accounts/entitlement --subaccount <lab-dev-id>    # plans and quota assigned here
    btp list accounts/entitlement                              # everything the global account holds
    ```

3. Fill the *in trial?* column. For each missing service, open its Discovery Center page and note whether it has a **free tier** plan instead.

**Check it worked:** every row has *yes*, *no* or *free tier only*, with the plan name where it is *yes*.

**Clean up:** nothing to remove.

> [!TIP]
> **Trial limits that change the design** (SAP Help, *Trial Accounts and Free Tier*)
> - 4 GB of memory for applications and 8 GB for service instances.
> - 10 routes and 40 services in total; applications are stopped every night.

## 🧪 Lab 6: See exactly what a booster did

> [!NOTE]
> **Lab card**
> - **Goal:** run one booster, then prove what it changed by comparing CLI snapshots from before and after
> - **Time:** about 30 minutes · **Cost:** free · **Needs:** lab 1

> *Commands: syntax checked against SAP's btp CLI command reference on 21 Nov 2026. Not run here: they need your own trial login.*

**Steps**

1. Pick the subaccount the booster will use (usually `trial`), and save three snapshots:

    ```bash
    btp list accounts/entitlement --subaccount <id>          > before-entitlements.txt
    btp list accounts/subscription --subaccount <id>         > before-subscriptions.txt
    btp list accounts/environment-instance --subaccount <id> > before-environments.txt
    ```

2. Run a booster ([6.3](btp-global-account-tools.md)): *Global account → Boosters*. Pick one your trial lists, and read its last step before **Finish**: it names what it will create.
3. Save the same three lists as `after-*.txt`, then compare each pair:

    ```bash
    diff before-entitlements.txt after-entitlements.txt      # macOS, Linux, Git Bash
    ```

    ```powershell
    Compare-Object (Get-Content before-entitlements.txt) (Get-Content after-entitlements.txt)   # Windows PowerShell
    ```

4. Rebuild the manual-path table of [6.3](btp-global-account-tools.md) for your booster: one row per change the diffs show.
5. Open *Global account → System Landscape → Systems* ([6.4](btp-global-account-tools.md)), press **Refresh**, and look for what the booster subscribed to.

✅ *Verified: both compare commands ran on two sample text files (details at the end).*

**Check it worked:** every change the booster made appears in one of the three diffs.

**Clean up:** remove what the diffs show (unsubscribe, delete the instance), unless you want to keep it.

## 🧪 Lab 7: Build a role collection from one role

> [!NOTE]
> **Lab card**
> - **Goal:** the [7.3](btp-users-role-collections.md) rule in practice: wrap one role in your own role collection, `Lab_Viewers`, and give it to a second user
> - **Time:** about 20 minutes · **Cost:** free · **Needs:** lab 4, and a second person with an sap.com account ([7.2](btp-users-role-collections.md))

> *Commands: syntax checked against SAP's btp CLI command reference on 21 Nov 2026. Not run here: they need your own trial login.*

**Steps**

1. Find the role to wrap. The output gives each role's name, role template and application identifier:

    ```bash
    btp list security/role --subaccount <lab-dev-id>     # the Cloud Transport Management viewer role; its app ID starts with alm-ts
    ```

2. Create the collection, and add that one role with the three values from step 1:

    ```bash
    btp create security/role-collection "Lab_Viewers" --description "Read-only Cloud Transport Management" --subaccount <lab-dev-id>
    btp add security/role "<role name>" --to-role-collection "Lab_Viewers" \
      --of-app "<application identifier>" --of-role-template "<role template>" --subaccount <lab-dev-id>
    ```

3. Give it to the second user, who logs in through the default identity provider:

    ```bash
    btp assign security/role-collection "Lab_Viewers" --to-user <second-email> --subaccount <lab-dev-id>
    btp get security/user <second-email> --subaccount <lab-dev-id>       # lists the user's role collections
    ```

   - SAP's reference: `assign` creates the user in the subaccount if it is missing (`--create-user-if-missing` is on by default).
4. The second user opens the Cloud Transport Management URL from *Instances and Subscriptions*, and signs in.

**Check it worked:** `btp get security/user` lists `Lab_Viewers`, and the second user sees the app instead of the [4.6](btp-account-model-first-subscription.md) error.

**Clean up:** keep `Lab_Viewers`; lab 10 reuses it.

## 🧪 Lab 8: Push a small app and bind XSUAA with the cf CLI

> [!NOTE]
> **Lab card**
> - **Goal:** the [8.8](btp-subaccount-walkthrough.md) flow from the command line: a space, a running Node.js app, and a service instance bound to it
> - **Time:** about 30 minutes · **Cost:** free · **Needs:** lab 1; Node.js 20 or later to try the app locally

> *Commands: cf syntax checked against the Cloud Foundry CLI v8 reference on 21 Nov 2026. Not run here: they need your own trial login.*

**The app:** two files in a folder called `hello-btp`.

```json
{
  "name": "hello-btp",
  "version": "1.0.0",
  "scripts": { "start": "node server.js" },
  "engines": { "node": ">=20" }
}
```

```js
// server.js
const http = require("http");
const port = process.env.PORT || 8080;          // Cloud Foundry sets PORT

http.createServer((req, res) => {
  // VCAP_SERVICES holds the bound services' credentials; print only their names
  const services = JSON.parse(process.env.VCAP_SERVICES || "{}");
  res.writeHead(200, { "Content-Type": "text/plain" });
  res.end(`Hello from BTP. Bound services: ${Object.keys(services).join(", ") || "none"}\n`);
}).listen(port, () => console.log(`listening on ${port}`));
```

✅ *Verified: the app ran locally and listed bound services from `VCAP_SERVICES` (details at the end).*

**Steps**

1. Try it locally: `npm start`, then open `http://localhost:8080`. It says "Bound services: none".
2. Log in to Cloud Foundry in the `trial` subaccount, where SAP already enabled it ([4.7](btp-account-model-first-subscription.md)). The API endpoint is on that subaccount's overview page.

    ```bash
    cf login -a <api-endpoint> --sso     # gives a one-time passcode URL; without --sso, cf asks for email and password
    cf create-space lab-dev
    cf target -s lab-dev
    ```

3. Push, from inside the `hello-btp` folder:

    ```bash
    cf push hello-btp -m 128M --random-route   # a random hostname avoids clashing with other trial users
    cf app hello-btp                           # state, memory and the route
    ```

4. Create an XSUAA instance and bind it ([8.8](btp-subaccount-walkthrough.md)):

    ```bash
    cf create-service xsuaa application lab-xsuaa
    cf bind-service hello-btp lab-xsuaa
    cf restage hello-btp                       # the app sees a new binding only after a restage
    ```

5. Open the route from step 3.

**Check it worked:** the page reads "Bound services: xsuaa", and `cf services` shows `lab-xsuaa` bound to `hello-btp`.

**Clean up:**

```bash
cf delete hello-btp -r -f        # -r also deletes the route; the trial allows 10
cf delete-service lab-xsuaa -f
cf delete-space lab-dev -f
```

> [!CAUTION]
> **🔒 Security**
> - `cf env hello-btp` prints `VCAP_SERVICES` with the XSUAA client secret. Never paste that output into notes, chats or tickets.
> - That is why the app prints only the service names.

> [!TIP]
> - Trial apps are stopped every night (SAP Help, *Trial Accounts and Free Tier*). `cf start hello-btp` brings yours back.
> - To use `lab-dev` instead of `trial`, enable Cloud Foundry there first, as in step 2 of [chapter 8's Practice](btp-subaccount-walkthrough.md).

## 🧪 Lab 9: Directories, a move and the one-per-path rule

> [!NOTE]
> **Lab card**
> - **Goal:** build part of a [9.2](btp-directories-tiers-commercial-models.md) structure: two directories, `lab-dev` moved into one, and the one-per-path rule of [9.3](btp-directories-tiers-commercial-models.md) tested
> - **Time:** about 25 minutes · **Cost:** free · **Needs:** lab 3

> *Commands: syntax checked against SAP's btp CLI command reference on 21 Nov 2026. Not run here: they need your own trial login.*

**Steps**

1. Create two directories. Only the first manages entitlements:

    ```bash
    btp create accounts/directory --display-name "App Dev" --features DEFAULT,ENTITLEMENTS
    btp create accounts/directory --display-name "Security"
    btp get accounts/global-account --show-hierarchy        # copy both directory IDs
    ```

2. Save `lab-dev`'s entitlements, move it into App Dev, and compare:

    ```bash
    btp list accounts/entitlement --subaccount <lab-dev-id> > before-move.txt
    btp move accounts/subaccount <lab-dev-id> --to-directory <app-dev-id>
    btp list accounts/entitlement --subaccount <lab-dev-id> > after-move.txt
    btp list accounts/entitlement --directory <app-dev-id>
    ```

   - SAP's reference: a subaccount moves with its plans and quota, and the directories' entitlements adjust to match.
   - The move runs in the background. SAP advises checking the entitlements afterwards, as above.
3. Test the one-per-path rule. A second managed directory inside App Dev should be refused:

    ```bash
    btp create accounts/directory --display-name "Team A" --parent-directory <app-dev-id> --features DEFAULT,ENTITLEMENTS
    ```

   - Write down the message. Then create "Team A" again without `--features`: grouping alone is allowed.
4. Run `btp get accounts/global-account --show-hierarchy` again.

**Check it worked:** the hierarchy shows `lab-dev` and Team A under App Dev, and the two entitlement files match.

**Clean up** (keep `lab-dev`; lab 10 uses it):

```bash
btp move accounts/subaccount <lab-dev-id> --to-global-account
btp delete accounts/directory <team-a-id>
btp delete accounts/directory <app-dev-id>
btp delete accounts/directory <security-id>
```

> [!WARNING]
> **⚠️ Pitfall: `--force-delete`**
> - Without it, `btp delete accounts/directory` runs only on an empty directory. That is the safe default.
> - With it, SAP's reference says every subdirectory and subaccount inside is deleted, data included. Never use it in this lab.

## 🧪 Lab 10: Trust a tenant from the CLI, and find the shadow user

> [!NOTE]
> **Lab card**
> - **Goal:** [chapter 10's Practice](btp-identity-trust-federation.md) assignment, done with the CLI: trust between `lab-dev` and your trial Cloud Identity Services tenant, a tenant user in `Lab_Viewers`, and the shadow user BTP keeps for them
> - **Time:** about 40 minutes · **Cost:** free · **Needs:** labs 4 and 7, and a tenant (steps 1 and 2 of [chapter 10's Practice](btp-identity-trust-federation.md))

> *Commands: syntax checked against SAP's btp CLI command reference on 21 Nov 2026. Not run here: they need your own trial login.*

**Steps**

1. Get the tenant ([10.4](btp-identity-trust-federation.md)) and activate its admin account from the email.
2. Find the tenant and create the trust. A trust in a subaccount is for application users ([10.8](btp-identity-trust-federation.md)):

    ```bash
    btp list security/available-idp                     # tenants you can connect
    btp create security/trust --idp <tenant>.accounts.ondemand.com --subaccount <lab-dev-id> --name lab-trust
    btp list security/trust --subaccount <lab-dev-id>   # copy the origin of lab-trust
    ```

3. In the tenant's admin console, create a user under *Users & Authorizations → User Management*. Use an email you can read, and activate the user.
4. Give that tenant user the collection from lab 7. With `--of-idp` it is a different user from the same email in the default identity provider ([10.9](btp-identity-trust-federation.md)):

    ```bash
    btp assign security/role-collection "Lab_Viewers" --to-user <tenant-user-email> --of-idp <origin> --subaccount <lab-dev-id>
    btp get security/user <tenant-user-email> --of-idp <origin> --subaccount <lab-dev-id>
    ```

   - The assignment creates the shadow user before the first logon (SAP's reference for `assign`).
5. In a private browser window, open the Cloud Transport Management URL, choose the tenant's link on the logon page, and sign in as the tenant user.
   - No link for the tenant? Open the trust in the cockpit and tick *Available for User Logon* ([10.7](btp-identity-trust-federation.md)).

**Check it worked:** the app opens. *Security → Users* lists the user with `lab-trust` as its identity provider ([10.9](btp-identity-trust-federation.md)).

**Clean up:** this ends the track.

```bash
btp delete security/trust <origin> --subaccount <lab-dev-id>
btp unsubscribe accounts/subaccount --subaccount <lab-dev-id> --from-app alm-ts --confirm
btp delete accounts/subaccount <lab-dev-id> --confirm
```

- Then give the Cloud Transport Management entitlement back to `trial` in the cockpit if you want it there, and delete the test user in the tenant.

## How this chapter was checked

- **Moved here on 28 Nov 2026** from the end of chapters 1 to 10, at your request. The lab text is unchanged, except that section numbers became links and "below" now names the chapter's Practice.
- **Lab 1 (added 21 Nov 2026):** `btp` syntax checked against SAP's btp CLI command reference, and the trial facts against SAP Help; the commands were not run, because they need a trial login.
- **Lab 2 (added 21 Nov 2026):** `btp` syntax checked against SAP's btp CLI command reference; the commands were not run, because they need a trial login.
- **Lab 3 (added 21 Nov 2026):** `btp` syntax checked against SAP's btp CLI command reference, and the trial HANA note against SAP Help; the commands were not run, because they need a trial login.
- **Lab 4 (added 21 Nov 2026):** `btp` syntax checked against SAP's btp CLI command reference; the commands were not run, because they need a trial login.
- **Lab 5 (added 21 Nov 2026):** `btp` syntax checked against SAP's btp CLI command reference, and the trial limits against SAP Help; the commands were not run, because they need a trial login.
- **Lab 6 (added 21 Nov 2026):** `btp` syntax checked against SAP's btp CLI command reference; the commands were not run, because they need a trial login.
  - Run on 21 Nov 2026: `diff` (Git Bash) and `Compare-Object` (Windows PowerShell 5.1) on two sample text files. Both showed the one changed line.
- **Lab 7 (added 21 Nov 2026):** `btp` syntax checked against SAP's btp CLI command reference, including `--create-user-if-missing`; the commands were not run, because they need a trial login.
- **Lab 8 (added 21 Nov 2026):** `cf` syntax checked against the Cloud Foundry CLI v8 reference (`push`, `login`, `delete`, `delete-service`, `delete-space`). The `cf` commands were not run, because they need a trial login.
  - Run on 21 Nov 2026 with Node.js 24.19: the app answered "Hello from BTP. Bound services: none" on port 8080.
  - With `PORT=9090` and a sample `VCAP_SERVICES` holding an `xsuaa` entry, it answered "Bound services: xsuaa".
- **Lab 9 (added 21 Nov 2026):** `btp` syntax checked against SAP's btp CLI command reference, including how `move` treats quota and what `--force-delete` does; the commands were not run, because they need a trial login.
- **Lab 10 (added 21 Nov 2026):** `btp` syntax checked against SAP's btp CLI command reference (`create security/trust`, `assign security/role-collection`, `delete security/trust`); the commands were not run, because they need a trial login.

## Sources and further reading

- SAP Help, *btp CLI command reference*: https://help.sap.com/docs/btp/btp-cli-command-reference/btp-cli-command-reference
- SAP Help, *Download and Start Using the btp CLI Client*: https://help.sap.com/docs/btp/sap-business-technology-platform/download-and-start-using-btp-cli-client
- SAP Help, *Trial Accounts and Free Tier*: https://help.sap.com/docs/btp/sap-business-technology-platform/trial-accounts-and-free-tier
- Cloud Foundry CLI v8 reference: https://cli.cloudfoundry.org/en-US/v8/
- Each lab also follows the sources of the chapter it practises.

Previous: [Reference: Current facts to re-check](reference-current-facts.md) · Next: [SAP BTP book introduction](README.md)
