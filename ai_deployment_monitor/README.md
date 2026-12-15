# AI Deployment Monitor: unapproved endpoints and Model Provider Services

A Declarative Automation Bundle that alerts when a **Model Serving endpoint** or a
**Unity Catalog Model Provider Service** exists in the workspace but is not approved.

The rule is simple: *if it exists and it is not in `config/approvals.yml`, alert.*

The monitor is read-only. It never changes or deletes endpoints or services, and it
never stores provider credentials or configuration (only provider type and hostname).

## How it works

```
config/approvals.yml ─┐
Serving endpoints API ├─► monitor job (hourly) ─► <catalog>.<schema>.unapproved_objects ─► SQL alert (count > 0)
Provider services API ┘        compares in memory      (overwritten each run;
                                                        empty = all approved)
```

1. The job `AI Deployment Monitor - Unapproved Endpoints` runs every hour.
2. It reads `config/approvals.yml`, lists all serving endpoints and all Model Provider
   Services the job identity can see, and compares them in memory.
3. It overwrites `unapproved_objects` with only the unapproved items. When everything is
   approved the table is empty.
4. The SQL alert `Unapproved AI deployments detected` checks the table at :15 past every
   hour and emails `notification_email` while it has rows (and once when it clears).
5. If the job itself fails, `notification_email` also gets a failure email.

`unapproved_objects` columns: `object_type` (`serving_endpoint` | `model_provider_service`),
`object_name`, `created_by`, `created_at`, `details` (JSON: ids, state, served entities,
provider type, hostnames), `detected_at`.

**Scope.** Serving endpoints belong to a single workspace, so the job reports this
workspace's endpoints. Model Provider Services live in Unity Catalog and are shared by every
workspace on the same metastore, so the job reports every service *usable from this
workspace*, whichever workspace created it.

## Adding and maintaining approvals

Approvals live in [`config/approvals.yml`](config/approvals.yml), version-controlled in Git:

```yaml
approved_endpoints:
  - endpoint_name: churn-model-prod        # exact endpoint name
    owner: data-science@example.com
    approved_by: jane.doe@example.com
    notes: Ticket GOV-123

approved_provider_services:
  - full_name: main.ai_services.openai_gpt  # <catalog>.<schema>.<service>
    owner: platform-team@example.com
    approved_by: jane.doe@example.com
    notes: Ticket GOV-124

exclude_endpoint_patterns:                  # never flagged (shell wildcards)
  - "databricks-*"
```

Workflow:

1. Add (or remove, to revoke) an entry in `config/approvals.yml`.
2. Open a pull request. A reviewer approves and merges it, so Git history is the audit trail.
3. Run `databricks bundle deploy -t prod` (manually or from CI on merge to `main`).
4. The next hourly run picks up the change, and the alert clears once the table is empty.

**Approvals take effect only after a deploy.** Use branch protection on the repo so only
approvers can merge changes to this file. Only `endpoint_name` / `full_name` is used for
matching; the other fields are for documentation. A malformed file fails the job, and the
failure email tells you.

## Setup

### 1. Variables

| Variable | Required | Description |
| --- | --- | --- |
| `catalog` | yes | Catalog for the monitor schema. |
| `schema` | no (default `ai_monitor`) | Schema for `unapproved_objects`; created if missing. |
| `warehouse_id` | yes | SQL warehouse the alert runs on. |
| `notification_email` | yes (prod) | Receives alert and job-failure emails. In dev it defaults to the deploying user. |
| `service_principal_application_id` | yes (prod) | Service principal the prod job runs as. |

The bundle has no environment-specific values built in. Supply them in one of these ways:

* `.databricks/bundle/<target>/variable-overrides.json` (git-ignored; handy for dev):
  ```json
  { "catalog": "my_catalog", "warehouse_id": "<warehouse-id>" }
  ```
* Environment variables, e.g. `BUNDLE_VAR_catalog` and `BUNDLE_VAR_warehouse_id` (handy for CI).
* A `variables:` block under the target in `databricks.yml`.
* `--var` on the command line:

```
databricks bundle deploy -t prod \
  --var="catalog=governance" \
  --var="warehouse_id=<warehouse-id>" \
  --var="notification_email=ai-governance@example.com" \
  --var="service_principal_application_id=<sp-application-id>"
```

Also set `workspace.host` in each target (or use a CLI profile).

### 2. Service principal permissions (prod)

The job identity must be able to *see* everything it monitors:

* **Workspace admin**, so it can list every serving endpoint. Otherwise endpoints it has
  no permission on are invisible and won't be flagged.
* **`BROWSE`** on every catalog (or metastore admin), so it can list all Model Provider
  Services. Workspace admin alone is not enough; services in catalogs it can't browse are
  invisible and won't be flagged.
* **`USE CATALOG`, `CREATE SCHEMA`** on the target catalog (or `USE SCHEMA`, `CREATE TABLE`,
  `MODIFY` on an existing schema).
* The alert runs as the deployer and needs **`CAN USE`** on the warehouse and `SELECT` on
  `unapproved_objects`.

### 3. Deploy

```
databricks bundle validate -t prod
databricks bundle deploy -t prod
databricks bundle run -t prod ai_deployment_monitor   # optional first run
```

In the `dev` target (development mode) job schedules are paused, so run the job manually.

**Deploy prod as the service principal** (e.g. from CI on merge to `main`). The bundle is
deployed into the deployer's own folder, never `/Workspace/Shared`, so ordinary users can't
edit the deployed `approvals.yml` and approve their own endpoints. If a human deploys prod,
`bundle validate` warns that the folder permissions don't match the bundle; that warning
goes away when the service principal deploys.

## Multiple workspaces

The serving endpoints API is per workspace, so deploy this bundle once per workspace
(one target per workspace in `databricks.yml`). Each deployment writes to its own
`unapproved_objects` table, or point several at the same catalog with different schemas.
Workspaces that share a metastore will each report the same unapproved provider services.

## Tuning

* Schedules: `resources/ai_deployment_monitor.job.yml` (job) and
  `resources/unapproved_objects.alert.yml` (alert).

## Project layout

* `databricks.yml`: bundle, variables and targets
* `config/approvals.yml`: the approval list
* `src/monitor_unapproved.ipynb`: monitor notebook
* `resources/ai_deployment_monitor.job.yml`: hourly job
* `resources/unapproved_objects.alert.yml`: SQL alert
