# Branch Service Request Tracking - Meridian National Bank

A beginner-friendly Salesforce DX project. Branch employees register customer service requests, assign them to colleagues, track them through a status lifecycle, and resolve them. Almost everything is **declarative** (objects, fields, validation rules, flows, list views, reports, dashboard). **There is no Apex code in the application.**

> **Honest status note.** The XML was generated and checked offline (well-formed, every field / flow element / report reference cross-checked with `scripts/validate_metadata.py`). It has **not** been deployed to a live Salesforce org by the author, because no org was available. Steps 6-7 below tell you how to confirm each part, and `docs/MANUAL_SETUP_AND_LIMITATIONS.md` gives fallbacks if anything fails. Please do a full test run (docs/TESTING_GUIDE.md) before your faculty demo.

---

## 1. What is inside

| Folder / file | What it is |
|---|---|
| `force-app/main/default/` | **Core app**: object, fields, validation rules, list views, layout, tab, app, permission set, 4 flows |
| `force-app/analytics/default/` | **Reports + dashboard** (kept separate so the core app can be deployed first) |
| `data/Service_Request_Sample_Data.json` | 6 sample records (importable with one command) |
| `scripts/apex/create-sample-data.apex` | Optional demo helper: 6 more records assigned to you (this exercises the flows) |
| `scripts/validate_metadata.py` | Optional offline consistency checker |
| `docs/TESTING_GUIDE.md` | How to verify every feature |
| `docs/COMPONENT_DOCUMENTATION.md` | Purpose of every Salesforce component + talking points for viva |
| `docs/MANUAL_SETUP_AND_LIMITATIONS.md` | What cannot be automated, assumptions, troubleshooting, manual fallbacks |

## 2. Requirements

* A Salesforce org: the easiest choice is a **free Developer Edition** org - sign up at <https://developer.salesforce.com/signup>. (A scratch org also works if you have a Dev Hub; `config/project-scratch-def.json` is included.)
* **Salesforce CLI** (`sf`) and **VS Code** with the *Salesforce Extension Pack* (you said you have installed these).
* Check the CLI: open a terminal and run `sf --version` - you should see something like `@salesforce/cli/2.x`.

## 3. Deployment - exact steps

### Step 1 - Unzip and open the project
1. Unzip `Meridian-Branch-Service-Request-Tracking.zip`.
2. In VS Code: **File > Open Folder...** and choose the unzipped `Meridian-Branch-Service-Request-Tracking` folder (the one that contains `sfdx-project.json`).
3. Open the terminal inside VS Code: **Terminal > New Terminal**. All commands below are run from this folder.

### Step 2 - Log in to your org
```bash
sf org login web --alias meridian --set-default
```
A browser opens. Log in with your Developer Edition username/password and click **Allow**. Verify:
```bash
sf org display --target-org meridian
```

### Step 3 - (Optional but recommended) Dry-run the core app
```bash
sf project deploy start --source-dir force-app/main --target-org meridian --dry-run
```
`--dry-run` checks everything without saving. If it prints errors, see *Troubleshooting* in `docs/MANUAL_SETUP_AND_LIMITATIONS.md`.

### Step 4 - Deploy the core app
```bash
sf project deploy start --source-dir force-app/main --target-org meridian
```
Expected: a table of components with state **Created** and the line `Deploy Succeeded`.

### Step 5 - Give yourself access (permission set)
Deployed objects are not automatically visible, even to an admin. Assign the permission set to yourself:
```bash
sf org assign permset --name Branch_Service_Request_Access --target-org meridian
```

### Step 6 - Deploy reports and dashboard
```bash
sf project deploy start --source-dir force-app/analytics --target-org meridian
```
If this step fails, your core app is still fully working - use the manual fallback in `docs/MANUAL_SETUP_AND_LIMITATIONS.md` (section 4) to build the reports/dashboard in the browser in about 15 minutes.

### Step 7 - Load sample data
```bash
sf data import tree --files data/Service_Request_Sample_Data.json --target-org meridian
```
Optional - more records assigned to *you* (triggers the flows and sends a few e-mails to your address):
```bash
sf apex run --file scripts/apex/create-sample-data.apex --target-org meridian
```
(`sf apex run` runs a throw-away script; it does not add Apex to your org.)

### Step 8 - Open the app
```bash
sf org open --target-org meridian
```
In Salesforce click the **App Launcher** (9 dots, top-left), search **Meridian Branch Service**, and open it. You will see tabs: **Service Requests**, **Reports**, **Dashboards**.

> Windows PowerShell / Command Prompt: the commands are identical. If `sf` is not recognised, restart VS Code after installing the CLI.

### Deploy everything in one go (alternative)
```bash
sf project deploy start --source-dir force-app --target-org meridian
```

## 4. Manual steps (cannot be done by deployment)

1. **Assign the permission set** to every user who will use the app (Step 5 does it for you only).
2. **Create extra test users** (Setup > Users > New User) if you want to demo assignment between different people - Developer Edition includes 2 full Salesforce licences. Assign them the permission set too (Setup > Permission Sets > Branch Service Request Access > Manage Assignments).
3. **Set a Manager** on a user (User record > Manager) if you want to see the *manager* receive escalation e-mails.
4. **E-mail deliverability**: Setup > *Deliverability* > Access level = **All email** (default in Developer Edition).
5. **Default Workflow User** (only if you see "sender" errors on scheduled escalation e-mails): Setup > *Process Automation Settings* > Default Workflow User = yourself.
6. **Dashboard refresh**: open the dashboard and click **Refresh** after loading data.

## 5. Features at a glance and where they are implemented

| # | Requirement | Implemented by |
|---|---|---|
| 1 | Custom object | `Service_Request__c` |
| 2 | Fields | Request ID (auto-number `Name`), Customer Name, Customer Contact, Request Category, Description, Priority, Status, Assigned Employee, **Created Date (standard system field)**, Resolution Details |
| 3 | Registration | Service Requests tab > **New** (layout `Service Request Layout`) |
| 4 | Assignment | `Assigned Employee` lookup + flow *Assignment Automation* (sets Owner and Status) |
| 5 | Status tracking | `Status` picklist: New, Assigned, In Progress, Escalated, Closed (+ field history tracking) |
| 6 | Flows | 4 record-triggered flows (assignment, assignment e-mail, overdue escalation, escalation e-mail) |
| 7 | Validation rules | 5 rules |
| 8 | List views | All, My, Pending, Escalated |
| 9 | Reports | Status-wise, Category-wise, Employee-wise (+ Pending, Escalated, Closed) |
| 10 | Dashboard | Total / Pending / Escalated / Closed counts + category, status and employee charts |

## 6. Where to read next
* `docs/TESTING_GUIDE.md` - verify each feature.
* `docs/COMPONENT_DOCUMENTATION.md` - explain each component to your faculty.
* `docs/MANUAL_SETUP_AND_LIMITATIONS.md` - limits, assumptions, troubleshooting.
