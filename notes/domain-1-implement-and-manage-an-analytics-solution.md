# Domain 1: Implement and manage an analytics solution (34%)

This domain covers the platform around your data: who configures which workspace setting, how content moves from development to production, which security layer answers which requirement, and which Fabric tool should run and schedule the work.

## Configure Microsoft Fabric workspace settings

- Route every settings question to the admin who owns the control:

| Level                                | Owns                                                                                                         | Typical symptom when it is missing                      |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------- |
| Tenant admin (admin portal)          | Whether a feature exists at all, domain creation, deleted-workspace retention                                | "Nobody can create an Apache Airflow job"               |
| Capacity admin                       | Compute limits, capacity-level pools, permission for workspaces to define their own custom pools             | "The workspace admin cannot create a custom Spark pool" |
| Workspace admin (Workspace settings) | Default pool and environment, high concurrency, Git connection, Airflow pool, domain assignment when allowed | Team-level behavior inside one workspace                |

- **Starter pool vs custom pool** (Spark):
  - Starter pool: pre-warmed medium nodes managed by Fabric; sessions start in seconds; no choice of node size or family.
  - Custom pool: you set node family, size, autoscale min/max, and dynamic executor allocation; sessions cold-start (minutes).
  - Cues: "fastest session start" → starter. "Memory-heavy job", "cap nodes to control cost" → custom pool with autoscale limits.
  - Trap: workspace custom pools need the capacity admin to allow customized workspace pools.
- **Environment** (a Fabric item): bundles the Spark runtime version, public and custom libraries (`.whl`, `.jar`, `.tar.gz`), Spark properties, and resources.
  - Make it the workspace default; items inherit it unless they attach another. Changes apply after **publish**, to new sessions only.
  - Cue: "library missing on some sessions" → curated default environment, not `pip install` in cells. New runtime → change the environment, not the notebook.
- **High concurrency mode**: lets one user's compatible notebooks (same environment and Spark configuration) attach to one shared Spark session. Variables stay isolated per notebook.
  - Also covers pipeline notebook activities. Never shared across users.
  - Cue: "reduce session startup across many notebooks" → high concurrency; bigger nodes are the distractor.
- **Domains**: tenant-level groupings of workspaces by business area (data mesh, federated governance).
  - Only the **tenant admin** creates domains and appoints domain admins.
  - Domain admins manage settings, subdomains (one level), and contributors. Contributors assign workspaces; workspace admins only if the domain allows it.
  - One workspace → at most one domain. Default domain rules auto-assign workspaces by creator; some tenant settings can be delegated to domain admins.
- **OneLake workspace settings**:
  - One OneLake per tenant; a workspace is a top-level container with paths like `workspace/item/Tables`. Nothing to provision; the workspace name is part of every path.
  - Deleted workspace → retention period set by the tenant admin, restorable by an admin. Cue: "recover a deleted workspace" → retention and restore, not a backup product.
  - Workspace shortcut caching cuts latency and egress for cross-cloud shortcuts.
- **Apache Airflow job**: managed Airflow that runs Python DAGs as a workspace item.
  - Tenant-gated. Starter pool starts on demand and deallocates when idle; custom pool stays running for production DAGs that cannot wait.
  - DAGs can sync from Git, declare package requirements, and trigger Fabric pipelines and notebooks.
  - Cues: "migrate existing DAGs", "Python orchestration" → Airflow job. "Option is missing" → tenant setting.

📖 Full lesson: [Configure Microsoft Fabric Workspace Settings: Spark, Domains, OneLake, Airflow](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-workspace-settings-spark-onelake/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

## Implement lifecycle management in Fabric

- Split each question into **source control** (how changes are made) vs **promotion** (how approved content is released).
- Both tools handle **item definitions (metadata) only**. Any answer that says Git or a deployment pipeline copied table data is the trap.
- **Git integration**:
  - Providers: **GitHub** and **Azure DevOps** (Azure Repos).
  - A **workspace admin** connects the workspace to an organization, repository, **branch**, and **folder**. The folder lets several workspaces share one repo.
  - One workspace ↔ exactly one branch at a time. Several branches means several workspaces.
  - Items serialize to definition files that diff in pull requests. Not every item type is supported.
  - Cues: "track changes", "roll back", "code review for notebooks" → Git.
- **Source control panel**:
  - **Commit** = workspace → branch. **Update** = branch → workspace.
  - **Conflict** = the same item changed on both sides since the last sync. Resolve per item by keeping the workspace version or taking the Git version, or merge properly in Git and then Update.
  - Good habit: update before committing, keep commits small.
- **Branch out**: one step creates a feature branch plus a new workspace connected to it.
  - Flow: branch out → build → commit → pull request → shared workspace runs **Update**. Data does not branch.
  - Cue: "developers overwrite each other's work" → branch out + pull requests, not roles or deployment pipelines.
- **SQL database projects** (Warehouse schema as code):
  - Schema objects as `.sql` DDL files (Visual Studio Code or Visual Studio). Build → **dacpac**; **SqlPackage** diffs it against a target Warehouse and applies only needed changes.
  - **Schema compare** detects drift. Cues: "version Warehouse schema", "detect drift", "dacpac".
- **Deployment pipelines**:
  - Default stages development, test, production; configurable from 2 to 10. One workspace per stage (admin rights needed to assign).
  - First deployment creates items; later ones overwrite definitions. **Compare** shows identical, different, or one-stage-only items.
  - A deployed Lakehouse arrives empty; a Warehouse arrives without its rows.
- **Deployment rules** (set on an item in the **target** stage):
  - **Data source rules**: repoint a semantic model or Dataflow Gen2 to the stage's source.
  - **Parameter rules**: set a stage-specific parameter value.
  - **Notebook rules**: swap the attached default Lakehouse.
  - Effective from the **next** deployment; the item must already exist in the stage (deploy, add rules, deploy again).
  - Cue: "production report still shows test data" → deployment rule.
- **Standard pattern**: Git-connect only the development workspace; test and production receive content only through the deployment pipeline; Warehouse schema travels as a dacpac.

📖 Full lesson: [Fabric Lifecycle Management: Git Integration and Deployment Pipelines](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-lifecycle-deployment-pipelines-git/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

## Configure security and governance

- Access passes three layers. Pick the narrowest layer that meets the requirement:
  - **Workspace roles**: what you can do in the workspace (applies to every item, including future ones).
  - **Item permissions**: which single items you can open, granted by sharing, with no workspace role needed.
  - **Data-level controls**: which rows, columns, and files you see inside an item.
- **Workspace roles** (each includes everything below it):

| Capability                                    | Admin | Member | Contributor | Viewer |
| --------------------------------------------- | ----- | ------ | ----------- | ------ |
| Manage Admins, change or remove the workspace | Yes   | No     | No          | No     |
| Add Members and lower roles, share items      | Yes   | Yes    | No          | No     |
| Create, edit, delete, and run items           | Yes   | Yes    | Yes         | No     |
| Read files through Spark / OneLake            | Yes   | Yes    | Yes         | No     |
| Query through the SQL analytics endpoint      | Yes   | Yes    | Yes         | Yes    |

- Cues: "build but not grant access" → **Contributor**. "Read-only through SQL" → **Viewer**. Prefer Entra security groups.
- **Item permissions when sharing** a Lakehouse or Warehouse:
  - `Read`: connect only; tables then need T-SQL `GRANT`.
  - `ReadData`: all tables through SQL, with RLS, CLS, OLS, and masking applied.
  - `ReadAll`: raw files through OneLake and Spark; T-SQL security does **not** follow.
  - Also `Build`, `Reshare`, `Write`.
  - Cue: "query the tables but never see the files" → share with ReadData, withhold ReadAll.
- **SQL-engine controls** (Warehouse or SQL analytics endpoint only):
  - **RLS**: an inline table-valued predicate function (often comparing a column to `USER_NAME()`) bound with `CREATE SECURITY POLICY` as a filter predicate.
  - **CLS**: column-scoped `GRANT SELECT` on named columns; selecting an omitted column fails.
  - **OLS**: `GRANT` / `DENY` / `REVOKE` on tables, views, schemas, procedures, and functions. Common pattern: deny base tables, grant on curated views.
  - The read-only SQL analytics endpoint still accepts this security DDL. Trap: Spark and file reads bypass it.
  - Semantic model RLS (DAX roles) is separate and does not sync with engine RLS.
- **Dynamic data masking**: `ADD MASKED WITH (FUNCTION = ...)` using `default()`, `email()`, `partial()`, or `random()`.
  - Applies to users without `UNMASK`; Admins, Members, and Contributors see real values.
  - Obfuscation, not encryption: `WHERE Salary > 100000` still filters on real values.
  - Query the column but see obfuscated output → mask. Must not touch the column → CLS.
- **OneLake security**: roles granting Read on specific Lakehouse folders (for example `Tables/gold`), scoping what file-path readers such as ReadAll recipients can see. Admin, Member, and Contributor keep full access.
  - SQL security guards the SQL route; OneLake security guards the file route. Shortcuts do not bypass the target's security.
- **Sensitivity labels** (Microsoft Purview Information Protection): classify items, flow downstream, and persist on export; encryption comes from Purview policy.
- **Endorsement**:
  - **Promoted**: anyone with write permission on the item.
  - **Certified** and **Master data**: only reviewers the tenant admin authorizes.
- **Audit logs**: in the unified **Microsoft Purview** audit log (Purview portal Audit, or `Search-UnifiedAuditLog`). Cue: "who shared or changed permissions" → audit log.

📖 Full lesson: [Fabric Security and Governance: Workspace Roles, RLS, and OneLake Access](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-security-governance-access-controls/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

## Orchestrate processes

- **Choose the tool** by persona, transformation depth, and whether it must coordinate other work:

| Requirement                                                            | Tool          |
| ---------------------------------------------------------------------- | ------------- |
| "Minimal code", business analysts, Power Query skills, many connectors | Dataflow Gen2 |
| "Orchestrate", "schedule", "copy large volumes", branching, retries    | Data pipeline |
| "Complex logic", "custom code", Spark, testable transformations        | Notebook      |

- They combine: a pipeline copies raw data, runs a notebook for bronze → silver → gold, then refreshes the model.
- **Dataflow Gen2**: Power Query writing to destinations such as a Lakehouse, Warehouse, or KQL database. Runs on a schedule or via a pipeline **Dataflow activity**; cannot branch, loop, or call other items.
- **Data pipeline activities**:
  - Movement: **Copy**.
  - Invocation: Notebook, Dataflow, Invoke pipeline, Stored procedure, Script, Semantic model refresh.
  - Control flow: ForEach, If Condition, Switch, Until, Wait, Lookup, Get Metadata, Set Variable.
  - Dependency paths (success, failure, completion, skip) handle errors, e.g. "on failure" → Teams activity. Activities carry retries and timeouts.
- **Notebooks** run from a pipeline Notebook activity, their own schedule, or another notebook:
  - `notebookutils.notebook.run()` runs one child notebook and returns its exit value.
  - `notebookutils.notebook.runMultiple()` runs several notebooks, optionally as a dependency graph, in the **same** Spark session.
  - Many related Spark steps → `runMultiple`. Mixed steps or per-step retries → pipeline activities.
- **Triggers**:
  - Fixed cadence ("nightly") → **schedule** (per item: frequency, start/end, time zone).
  - A file lands → **event-based trigger** via the Real-Time hub and **Activator** on OneLake or Azure Blob Storage events, filtered by container, folder, or name. File name and path arrive as trigger parameters.
  - Events beat frequent polling on latency and wasted runs.
- **Parameters vs variables**:
  - Parameter: declared on the pipeline, supplied by the caller, read-only during the run. `@pipeline().parameters.SourceFolder`.
  - Variable: mutable run state, written by Set Variable. `@variables('rowCount')`.
- **Expressions**: begin with `@`. Common pieces: `concat()`, `formatDateTime(utcnow(), 'yyyy/MM/dd')`, `@activity('Name').output`, `@pipeline().RunId`, `@pipeline().TriggerTime`.
  - Lookup → ForEach: items = `@activity('LookupConfig').output.value`, then `@item().tableName` inside the loop.
- **Pipeline ↔ notebook contract**:
  - In: **base parameters** override defaults in the **parameters cell**. A mismatched name silently keeps the default.
  - Out: `notebookutils.notebook.exit('value')` → `@activity('Name').output.result.exitValue` (a string; use JSON for structure).
  - `%%configure` sets session options, including the default Lakehouse, and accepts pipeline parameters.
- **Patterns**: parent-child pipelines (Invoke pipeline); **metadata-driven** loads (Lookup on a control table → ForEach → parameterized Copy and Notebook, so a new source is a new row); notebook DAGs with `runMultiple`.
- Trap: near-identical pipelines with hardcoded names or dates lose to one parameterized pipeline.

📖 Full lesson: [Fabric Orchestration: Dataflow Gen2 vs Pipeline vs Notebook, and Triggers](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-orchestration-dataflow-pipeline-notebook/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

[← Back to the study guide](../README.md)
