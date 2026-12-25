# Optix Odoo — Custom Add-ons for Odoo 19

Business extensions for Optix procurement, project budgeting, inventory, and finance. This repository combines organization-specific workflows with third-party Odoo add-ons for accounting, reporting, backups, and session management.

This is an **add-ons repository**, not a standalone Odoo distribution. An existing Odoo 19 server, PostgreSQL database, and the required upstream modules must be available before installation.

## Contents

- [Capabilities](#capabilities)
- [Module catalog](#module-catalog)
- [Requirements and compatibility](#requirements-and-compatibility)
- [Installation](#installation)
- [Initial configuration](#initial-configuration)
- [Business workflows](#business-workflows)
- [Upgrades and deployment](#upgrades-and-deployment)
- [Testing](#testing)
- [Documentation](#documentation)
- [Troubleshooting](#troubleshooting)
- [Development and licensing](#development-and-licensing)

## Capabilities

- **Procurement governance:** department-based purchase requisitions, recommendation and approval levels, amount thresholds, return actions, approval history, and vendor-wise purchase order creation.
- **Budget control:** department cost centres and cities, analytic distributions, configurable budget handling, project product planning, BOQ review, and project-linked requisitions.
- **Inventory operations:** serial-number imports from Excel, product asset and warranty information, delivery gate passes, and advanced list filters.
- **Finance:** supplier aging, balances, income and expense analysis, payment reports, purchase tax annexures, transaction listings, and payment/cheque advice.
- **Integrations and administration:** CRM customer synchronization, scheduled database backups, inactive-session expiry, and an optional OdooBot restriction module.

## Module catalog

Names below are technical module names used in Odoo installation and upgrade commands. Dependencies are direct dependencies declared in the manifests; Odoo also resolves their transitive dependencies.

| Module | Purpose | Direct Odoo dependencies |
| --- | --- | --- |
| [purchase_inherit](purchase_inherit/) | Purchase Control Hub: requisitions, department approvals, budget checks, analytic allocation, serial imports, master-data codes, CRM sync, and payment deductions/advice. | `purchase`, `mail`, `account_budget`, `account_reports`, `base`, `web`, `hr`, `approvals`, `approvals_purchase`, `ml_purchase_approval`, `account`, `fw_account_reports`, `analytic`, `product`, `repair`, `gatepass_slip`, `crm` |
| [ml_purchase_approval](ml_purchase_approval/) | Multi-step purchase approvals with amount-based levels, responsible users, comments, and return history. | `purchase` |
| [project_pr_budget](project_pr_budget/) | Project approvals, planned products, BOQ review/import, and project purchase-requisition budget control. | `project`, `approvals_purchase`, `purchase_inherit`, `ml_purchase_approval` |
| [fw_account_reports](fw_account_reports/) | Seven finance reports with HTML preview, PDF, and CSV export. | `account`, `analytic` |
| [cost_center_expense_report](cost_center_expense_report/) | Cost centre/city expense analysis with prior-year comparison, preview, PDF, and XLSX export. | `account`, `analytic` |
| [base_account_budget](base_account_budget/) | Analytic budget management for Community deployments. | `base`, `account` |
| [base_accounting_kit](base_accounting_kit/) | Community accounting features, including financial reports, assets, follow-ups, recurring entries, and bank-statement imports. | `account`, `sale`, `account_check_printing`, `analytic`, `base_account_budget`, `contacts` |
| [dynamic_accounts_report](dynamic_accounts_report/) | Interactive ledgers, trial balance, balance sheet, profit and loss, aging, bank/cash, and tax reports. | `base_accounting_kit` |
| [gatepass_slip](gatepass_slip/) | Delivery gate passes with driver and vehicle information. | `base`, `stock` |
| [jl_list_advance_search_inventory](jl_list_advance_search_inventory/) | Column-based advanced filters for Inventory list views. | `stock` |
| [auto_database_backup](auto_database_backup/) | Scheduled backups to local/remote storage and supported cloud services. | `base`, `mail`, `web` |
| [auth_session_timeout](auth_session_timeout/) | Expiry of inactive user sessions. | No explicit `depends` entry in its manifest. |
| [disable_odoobot](disable_odoobot/) | Archives OdooBot and blocks its login, record mutations, and server actions. | `base` |

There are **13 add-ons** in total. `fw_account_reports`, `ml_purchase_approval`, and `purchase_inherit` declare `auto_install=True`; Odoo may install them when their dependency conditions are met. Review the available add-ons before initializing a database.

## Requirements and compatibility

### Odoo environment

- An operational **Odoo 19** installation with its supported Python and PostgreSQL versions, core Python requirements, and normal runtime services.
- Access to the upstream add-ons needed by the modules you select.
- The PDF rendering dependencies required by your Odoo deployment for QWeb report printing.
- A service user that can read this repository, and database administration access for installation and upgrades.

**The full procurement/project stack requires Enterprise add-ons.** In particular, `purchase_inherit` declares `account_budget`, `account_reports`, `approvals`, and `approvals_purchase`, which are not bundled here. Provide the corresponding Odoo 19 Enterprise modules and an appropriate subscription. The included `base_account_budget` does **not** satisfy the separate `account_budget` dependency.

Some reporting and utility modules can be selected independently for Community installations. Do not treat the whole repository as a Community-only bundle or assume that installing every accounting extension together has been validated. Most manifests use `19.0` versions; `gatepass_slip` currently declares `1.2`, so its version string alone does not establish Odoo-version compatibility.

### Additional Python packages

Install these into the same virtual environment or container image that runs Odoo, according to the modules being enabled:

| Module | Declared external Python dependencies |
| --- | --- |
| `base_accounting_kit` | `openpyxl`, `ofxparse`, `qifparse` |
| `project_pr_budget` | `openpyxl` |
| `cost_center_expense_report` | `xlsxwriter` |
| `auto_database_backup` | `dropbox`, `pyncclient`, `boto3`, `nextcloud-api-wrapper`, `paramiko` |

The backup implementation imports `nextcloud_client` and `nextcloud`; package distribution names and Python import names can differ. Check package/import compatibility in the actual Odoo environment if its external-dependency check fails. The serial-import workflow also uses Excel support, so include `openpyxl` when enabling it.

This repository does not provide a central requirements lockfile, an Odoo server configuration, or a Docker Compose stack. Manage and pin deployment dependencies in your infrastructure environment.

## Installation

### 1. Place the repository on the Odoo server

Clone or copy this repository into your custom add-ons location, for example `/opt/odoo/custom-addons/optixodoo`. Keep each module directory directly beneath that path.

### 2. Configure the add-ons path

Include the repository root in the existing Odoo configuration. Preserve all existing core and Enterprise paths. Example only:

```ini
[options]
addons_path = /opt/odoo/odoo/addons,/opt/odoo/addons,/opt/odoo/enterprise,/opt/odoo/custom-addons/optixodoo
```

Replace the paths with your actual installation paths. For containers, use paths visible **inside the Odoo container**, and make sure the repository is mounted there.

### 3. Install dependencies and refresh Odoo

Install the additional Python packages required by your selected modules in the Odoo runtime environment. Restart Odoo after changing its configuration or runtime dependencies.

In Odoo, enable developer mode, open **Apps**, and choose **Update Apps List**. Remove the default Apps filter if a technical module is not visible.

### 4. Install the selected modules

For the procurement and project workflow, install **Purchase Control Hub** and **Project PR Budget Control**. Odoo installs their declared dependencies automatically when those dependencies are available. Select other reports and utilities separately as needed.

Alternatively, use the Odoo CLI against a prepared database. The executable, configuration path, and database name below are placeholders:

```sh
/opt/odoo/odoo-bin -c /etc/odoo/odoo.conf -d optix_staging \
  -i purchase_inherit,project_pr_budget,cost_center_expense_report \
  --stop-after-init --no-http
```

Run maintenance commands as the normal Odoo service user, with the same runtime environment and add-ons configuration. Stop the regular Odoo workers for the target database during installation or upgrades, then restart them after the command succeeds.

## Initial configuration

| Area | Configuration |
| --- | --- |
| Company and accounting | Set company, currency, chart of accounts, supplier payable accounts, journals, and outgoing payment-method accounts. |
| Departments | Assign managers and configure **Cost Center**, **City**, and optional **Department Location**. The department field domains look for analytic plan names containing `Cost Center` and `City`. |
| Analytic accounting | Create the relevant plans/accounts and populate analytic Reference fields where reports require legacy centre/city codes. |
| Approvals | Define approval groups, ordered levels, responsible users, and minimum/maximum amounts. Group types include standard, revenue share, project, and project CEO approval. |
| Budgets | Configure the applicable budgets and restriction/warning/allow behavior before testing requisitions and orders. |
| Projects | Set up project approval groups, planned product quantities/costs, and the responsible people for BOQ review and corrections. |
| Payment deductions | Set each deduction tax's category and liability account; align its account's reporting category with WHT or STSP. Verify the tax base and formula. |
| CRM sync | Enter the integration access key under **Inventory → Configuration → Settings → Optix CRM** and enable cron workers. See the [CRM guide](docs/crm_customer_sync.md). |
| Backups | Configure destination credentials, schedule, retention, and access permissions; verify that a produced archive can be restored. See the [backup guide](docs/auto_database_backup/README.md). |
| Access rights | Assign purchasing, project, inventory, and accounting roles appropriate to each user. Validate approval actions with the actual business roles. |

The session-timeout module initializes `inactive_session_time_out_delay` to `7200` seconds. Its ignored-URL parameter initially contains `/calendar/notify,/websocket`. Review these system parameters for your deployment.

The optional [OdooBot module](disable_odoobot/README.md) applies a broad ORM guard when OdooBot is the current environment user. Review scheduled jobs and integrations using that identity before enabling it, and restart every Odoo worker after installation or upgrade.

## Business workflows

### Purchase requisition to purchase order

1. Configure department analytics, approval groups, and budgets.
2. Create a purchase requisition with the required products and department or project context.
3. Submit it for the configured review and approval stages; handle corrections through the available return actions.
4. Create vendor-wise purchase orders from approved request lines.
5. Complete the configured purchase-order recommendation and approval levels.
6. Receive products, record serials where applicable, and process vendor bills and payments.

Approval buttons, budget checks, and available transitions depend on configuration, amounts, and the acting user's access rights.

### Project planning and budget control

Define the project's planned products and costs, complete the configured project/BOQ/CEO review stages, and create linked project requisitions. The module displays project total cost, utilized amount, and remaining amount. Utilization is calculated from linked requisitions in the module's committed states; it should not be interpreted as a paid-cash balance.

### Supplier payment deductions

For an eligible outgoing supplier payment, enable **Payment Tax Deductions**, review the gross settlement, and add WHT/STSP deduction lines. The standard payment amount represents the **net bank payment**; tax credits are included in the payment accounting entry. Print **Payment / Cheque Advice** from the resulting payment.

Use Register Payment for linked bill reconciliation. Manually entering a bill in an advice-reference row documents that reference but does not reconcile the bill. Follow the [payment tax guide](docs/payment_tax/README.md) for partial/grouped payments, custom bases, standalone payments, and configuration restrictions.

### Finance reporting

[Account Reports](fw_account_reports/README.md) adds these reports under **Accounting → Reporting**:

- Age Analysis ACP.
- Cost Centre-wise Income.
- List of Payments (All).
- List of Payments (Taxes).
- Sales Tax Annexure - AP.
- Supplier Balances.
- Transaction List.

These reports provide HTML, PDF, and CSV output. [Cost Centre-wise Expenses](cost_center_expense_report/README.md) separately provides preview, PDF, and native XLSX output with prior-year comparison. Configure analytic allocation and tax/account classification first; unallocated entries are not automatically included in analytic income/expense reports.

## Upgrades and deployment

Before upgrading a live database, back up both its database and filestore and verify the change on staging. Updating code and restarting Odoo does not apply all model, view, security, or data changes; upgrade affected modules explicitly.

Example maintenance command for an already-installed procurement/project stack:

```sh
/opt/odoo/odoo-bin -c /etc/odoo/odoo.conf -d optix_staging \
  -u ml_purchase_approval,fw_account_reports,purchase_inherit,project_pr_budget \
  --stop-after-init --no-http
```

Adjust the module list to the installed modules affected by your change. Restart workers after success and refresh browser assets when frontend code changes. A code rollback alone may not undo database changes made during a module upgrade.

### Existing GitHub Actions

| Workflow | Trigger | Current behavior |
| --- | --- | --- |
| [Staging deployment](.github/workflows/deploy.yml) | Push to `staging` | Uses a self-hosted runner, fetches the branch into `~/odoo19/custom-addons`, resets/cleans the checkout, and restarts `odoo19-web-1`. |
| [Production deployment](.github/workflows/live.yml) | Push to `main` | Uses a self-hosted runner, checks out and resets to `origin/main` in the same configured path, restarts `odoo19-web-1`, and checks the container listing. |

These workflows do **not** install Python dependencies, run tests, create backups, or execute module upgrades. The production check verifies the container listing, not database readiness or successful business requests. Both workflows name the same checkout path and container; ensure runner assignment and host configuration provide the intended environment separation. The reset operations discard tracked local changes, and staging also removes untracked files.

## Testing

Use a disposable test database with the same Odoo edition and dependency set as the target environment. The repository includes Odoo test suites in [Account Reports](fw_account_reports/tests/), [Cost Centre-wise Expenses](cost_center_expense_report/tests/), [Purchase Control Hub](purchase_inherit/tests/), and [Inactive Sessions Timeout](auth_session_timeout/tests/).

For example, initialize and test the two standalone reporting modules:

```sh
/opt/odoo/odoo-bin -c /etc/odoo/odoo.conf -d optix_reports_test \
  -i fw_account_reports,cost_center_expense_report --without-demo \
  --test-enable --test-tags /fw_account_reports,/cost_center_expense_report \
  --workers 0 --stop-after-init --no-http
```

For an existing disposable database, use `-u` instead of `-i` for installed modules. Select `/purchase_inherit` to run its CRM synchronization tests with the required procurement dependencies available.

The [payment tax validation script](docs/payment_tax/validate.py) is a separate Odoo-shell integration suite restricted to database names beginning `optix_payment_tax_uat_`. Read its [guide](docs/payment_tax/README.md) before running it. Configuration and deployment scripts in that directory target specific audited database records and are not generic setup scripts.

Before accepting a release, exercise approvals/returns with real roles, budget boundaries, project requisitions, stock serial imports, report exports, and payment reconciliation on staging. The deployment workflows currently do not automate these checks.

## Documentation

| Guide | Contents |
| --- | --- |
| [Complete customization guide](docs/customization/Optix_Complete_Customization_Guide.md) | Detailed functional and technical overview of the customizations. |
| [SCM and finance solution design](docs/solution_design/Odoo_SCM_Finance_Completed_Optix_v1.1.docx) | Business solution design document. |
| [Accounting reports UAT](docs/uat/Optix_Accounting_Reports_UAT_v1.0.pdf) | Finance-report acceptance scenarios. |
| [Payment taxes and cheque advice](docs/payment_tax/README.md) | Setup, payment processing, accounting behavior, and validation. |
| [CRM customer synchronization](docs/crm_customer_sync.md) | Credentials, schedules, imported fields, resume behavior, and operational guidance. |
| [Automatic database backups](docs/auto_database_backup/README.md) | Configuration guide and operational evidence. |
| [Account Reports](fw_account_reports/README.md) | Report calculations, field mapping, exports, and tests. |
| [Cost Centre-wise Expenses](cost_center_expense_report/README.md) | Filtering, allocation rules, comparisons, and exports. |
| [Disable OdooBot Actions](disable_odoobot/README.md) | Identity restrictions and maintenance implications. |

Historical operational documents may describe a particular database or deployment. Check those assumptions before reusing their commands or configuration scripts in another environment.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Module is missing from Apps | Repository root is in `addons_path`, the service user can read it, Apps List has been updated, and the Apps filter is removed. |
| Missing `account_budget`, `account_reports`, or Approvals dependency | The matching Enterprise add-ons are available on the configured path. `base_account_budget` is a different module. |
| External Python dependency error | The required package is installed in the Odoo runtime environment; verify import names as well as package names. Restart workers afterward. |
| New fields, views, or menus do not appear | Upgrade the affected module in the correct database, restart workers, refresh the browser, and check user groups. |
| Approval action is unavailable | Current stage, assigned approval users, group type, amount range, and user access rights. |
| Analytic report totals differ from the general ledger | Posting state, date/company filters, analytic allocations, plan selection, and report inclusion rules. |
| Payment deductions cannot be posted | Tax category/account, supplier payable account, outgoing payment-method account, deduction amount, and reference allocation totals. |
| CRM synchronization remains pending | API key, cron workers, scheduled actions, and synchronization job error/progress information. |
| Backup fails | Storage permissions, destination authentication, PostgreSQL backup tooling, free space, and scheduled-action logs. |
| AccessError mentions OdooBot | Whether `disable_odoobot` is installed and the operation runs as OdooBot; use an appropriately authorized administrator identity for maintenance. |

## Development and licensing

Each module's `__manifest__.py` declares its metadata, dependencies, security/view data, and frontend assets. Common directories are `models/`, `views/`, `wizard/`, `security/`, `report/`, `static/`, and `tests/`. Keep changes in the owning module, update its manifest when adding loadable files, and validate access rights and multi-company behavior alongside functionality.

Documentation and its generation scripts live under [docs/](docs/). Keep credentials, database dumps, and environment-specific configuration out of source control. When reporting an issue, include the Odoo version/edition, affected module, reproduction steps, expected/actual behavior, and a sanitized traceback.

Licensing is **per module**. Most manifests declare `LGPL-3`; [auth_session_timeout](auth_session_timeout/__manifest__.py) declares `AGPL-3`. The [Inventory advanced-filter manifest](jl_list_advance_search_inventory/__manifest__.py) declares `LGPL-3`, but its source header states OPL-1 restrictions; clarify the applicable terms with the rights holder before redistribution. Do not assume one repository-wide license covers all included code.

Preserve the original authorship and notices. Module manifests identify contributors and maintainers, including Optix contributors, Zalino Tech, Cybrosys Technologies, OCA contributors, and OdooProvider.
