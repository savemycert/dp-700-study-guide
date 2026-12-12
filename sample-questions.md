# DP-700 Sample Questions with Answers

20 worked practice questions for the **Microsoft Certified: Fabric Data Engineer Associate (DP-700)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [DP-700 practice questions](https://www.savemycert.com/practice/fabric-data-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide) on SaveMyCert.

## Question 1

*Implement and manage an analytics solution*

**A data engineer opens a new notebook in a Fabric workspace for ad hoc exploration and wants the Spark session to be ready within seconds. The workspace admin has not configured any compute for the workspace yet. Which compute choice meets this need with the least administrative effort?** Choose one.

- **a.** Create a single-node custom pool for the notebook to cut the nodes to start.
- **b.** Create a custom Spark pool with autoscale as the workspace's default pool.
- **c.** Attach an environment with the team's extra libraries to the new notebook.
- **d.** Run the notebook on the starter pool created along with the workspace.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Single-node custom pools are real, but they are still custom pools: the node is provisioned when the session starts, so fewer nodes does not mean a prewarmed start.
- **b** ❌ A custom pool must be configured first and its nodes are provisioned on demand, so sessions take minutes (about three) to start rather than seconds.
- **c** ❌ Environments add libraries, not speed. Installing custom libraries personalizes the session at startup, which makes the session slower to become ready, and it is extra setup work.
- **d** ✅ Correct. Every workspace gets a starter pool automatically: prehydrated, medium-size live nodes that start a session in roughly 5-10 seconds with nothing to configure.

**The concept.** Fabric creates a starter pool for every workspace: a prehydrated live pool of medium nodes that starts Spark sessions in seconds. Custom pools trade that speed for control over node size, family and scaling.

**Why this is correct.** The deciding facts are 'within seconds' and 'nothing configured'. Only the starter pool is already warm and needs no setup. Any custom pool, even a single-node one, is provisioned when a session starts and takes minutes. Attaching an environment with extra libraries adds work and lengthens startup because the libraries are installed into the session.

**How to reason it out**

1. Identify the requirement: interactive work, session ready in seconds, no prior setup.
2. Recall which compute is prehydrated: only the starter pool.
3. Rule out custom pools of any size, since they cold-start.
4. Rule out library customization, since it adds setup and startup time.

> **Exam tip:** Seconds to start with no setup = the starter pool; any custom pool or custom-library install costs startup time.

</details>

📖 Learn this topic: [Configure Microsoft Fabric Workspace Settings: Spark, Domains, OneLake, Airflow](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-workspace-settings-spark-onelake/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 2

*Implement and manage an analytics solution*

**A nightly Spark job in a Fabric workspace performs wide joins and spills to disk because each executor runs short of memory. Adding more executors has not helped. The workspace uses its default compute, and the capacity allows workspace-level pool customization. What should the workspace admin change?** Choose one.

- **a.** Turn on high concurrency so the job shares a session with other notebooks.
- **b.** Create a custom pool with a larger node size and run the job on that pool.
- **c.** Raise the starter pool's maximum node count and maximum executor count.
- **d.** Pin a newer Spark runtime in the workspace default environment for the job.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ High concurrency shares one session across notebooks to save startup time; it gives no executor more memory, and sharing would add memory pressure.
- **b** ✅ Correct. Executor memory follows node size. A custom pool lets the admin pick a larger (memory-optimized) node so each executor has more memory, which is what a spilling wide join needs.
- **c** ❌ Admins can raise a starter pool's maximum nodes and executors, but its nodes stay medium. More executors of the same size has already failed to stop the per-executor spill.
- **d** ❌ The runtime version changes Spark, Delta and library versions, not the memory available to each executor.

**The concept.** Starter pools use fixed medium nodes (admins can only adjust their maximum nodes and executors). Custom pools let the admin choose the node family and size, which sets the memory available to each executor.

**Why this is correct.** The symptom is per-executor memory, and the stem rules out scaling out. Only a bigger node gives each executor more memory, and node size can only be chosen on a custom pool, which the capacity permits here. Raising starter-pool limits adds more medium executors; high concurrency and runtime versions don't change executor memory.

**How to reason it out**

1. Classify the problem: each executor lacks memory (scale up), not too few executors (scale out).
2. Note that the stem says scaling out has not helped.
3. Recall that node size is fixed on the starter pool and selectable on a custom pool.
4. Confirm the capacity allows workspace custom pools, then create one with larger nodes.

> **Exam tip:** More memory per executor = bigger nodes = a custom pool; starter pools only scale out on medium nodes.

</details>

📖 Learn this topic: [Configure Microsoft Fabric Workspace Settings: Spark, Domains, OneLake, Airflow](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-workspace-settings-spark-onelake/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 3

*Implement and manage an analytics solution*

**A workspace admin creates a custom Spark pool and turns on both autoscale and dynamic executor allocation. A developer asks what each of the two settings actually adjusts while jobs run. Which statement is accurate?** Choose one.

- **a.** Autoscale adds capacity units to the Fabric SKU; dynamic allocation adds driver memory.
- **b.** Autoscale changes the pool's node count; dynamic allocation changes a job's executor count.
- **c.** Autoscale picks the node size; dynamic allocation picks the node family per job.
- **d.** Autoscale changes a job's executor count; dynamic allocation changes the pool's node count.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Capacity units come from the purchased SKU and driver memory from the node size; neither is scaled by these pool settings.
- **b** ✅ Correct. Autoscale acquires and releases nodes within the pool's minimum and maximum; dynamic allocation lets each Spark application request or release executors within its bounds.
- **c** ❌ Node size and family are fixed when the pool is defined; neither setting changes them at run time.
- **d** ❌ This swaps the two settings: executors are managed per application by dynamic allocation, and nodes by the pool's autoscale.

**The concept.** Custom Spark pools have two independent scaling controls: autoscale (how many nodes the pool holds, between a min and max) and dynamic executor allocation (how many executors a single Spark application uses, within bounds).

**Why this is correct.** Autoscale works at the pool level, adding nodes up to the configured maximum and retiring them after jobs finish. Dynamic allocation works at the application level, sizing a job's executor count to the data volume. The swapped statement is the common confusion. Node size, family, capacity units and driver memory are not run-time settings of either feature.

**How to reason it out**

1. Separate the two scopes: the pool (nodes) and the application (executors).
2. Map autoscale to the pool's node count between min and max.
3. Map dynamic allocation to a job's executor count.
4. Reject options that change node size, family or capacity, which are fixed by configuration or the SKU.

> **Exam tip:** Autoscale = nodes in the pool; dynamic allocation = executors in a job.

</details>

📖 Learn this topic: [Configure Microsoft Fabric Workspace Settings: Spark, Domains, OneLake, Airflow](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-workspace-settings-spark-onelake/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 4

*Implement and manage an analytics solution*

**A data engineering team edits notebooks and pipelines directly in a shared Fabric workspace. After a bad edit broke the nightly load, the lead wants each change reviewed by a colleague before it lands, a record of who changed what, and the ability to restore an earlier version of an item. What should the team set up first?** Choose one.

- **a.** Give the team the Contributor role and keep the Admin role for the lead who reviews.
- **b.** Connect the workspace to a branch in an Azure DevOps or GitHub repository.
- **c.** Rely on the workspace recycle bin to restore items that were deleted or overwritten.
- **d.** Create a deployment pipeline that promotes the workspace through test and production.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Workspace roles control who may edit. They neither record a change history nor hold edits back for review, so the bad edit would still land directly.
- **b** ✅ Correct. Git integration turns every change into a commit on a branch: commits record who changed what, pull requests give review before a change merges, and an earlier commit can be restored into the workspace.
- **c** ❌ The recycle bin brings back deleted items. It keeps no version history of edits and offers no review step, so an overwritten notebook cannot be rolled back with it.
- **d** ❌ A deployment pipeline promotes content between stage workspaces. It has no commit history, no pull-request review and no way to restore an earlier version of a single item.

**The concept.** Fabric Git integration connects a workspace to a branch in Azure DevOps or GitHub and serializes supported item definitions as files, so normal source-control practice (history, pull-request review, revert) applies to Fabric items.

**Why this is correct.** History, review before a change lands and restoring an earlier version are all source-control capabilities, which Fabric provides through Git integration. A deployment pipeline is the tempting distractor because it is also a lifecycle feature, but it solves promotion between environments, not versioning within one. The recycle bin restores deleted items only, and workspace roles decide who can edit without tracking or gating edits.

**How to reason it out**

1. List the needs: review before merge, change history, restore an earlier version.
2. Recognise all three as source-control capabilities.
3. Rule out the deployment pipeline: it promotes between stages and keeps no item history.
4. Rule out the recycle bin and roles: neither versions edits or gates them for review.
5. Connect the workspace to a Git branch and work through pull requests.

> **Exam tip:** History, review and rollback of Fabric items come from Git integration; deployment pipelines only promote content between stages.

</details>

📖 Learn this topic: [Fabric Lifecycle Management: Git Integration and Deployment Pipelines](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-lifecycle-deployment-pipelines-git/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 5

*Implement and manage an analytics solution*

**A data engineering team lead needs to add new colleagues to a Microsoft Fabric workspace and assign them roles, but the organization does not want this person to be able to delete the workspace or grant anyone the Admin role. Which workspace role should the team lead be assigned?** Choose one.

- **a.** Contributor
- **b.** Viewer
- **c.** Member
- **d.** Admin

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Contributor can create, edit, and delete items in the workspace but cannot manage workspace access at all, so the lead could not add colleagues.
- **b** ❌ Viewer is read-only: it cannot manage access, create items, or modify anything in the workspace.
- **c** ✅ Member can add users to the workspace and assign them roles at Member level or lower, but cannot delete the workspace or grant the Admin role — exactly matching the requirement.
- **d** ❌ Admin can add and remove users at any role, but it also allows deleting the workspace and assigning the Admin role, which violates the stated constraints.

**The concept.** Fabric workspace roles form a strict hierarchy: Admin > Member > Contributor > Viewer. Access management is split between Admin and Member: only Admin can delete the workspace, update workspace settings that affect its lifecycle, and add or promote users to Admin; Member can manage membership only up to its own level.

**Why this is correct.** The requirement is 'can add users and assign roles' but 'cannot delete the workspace or grant Admin.' Member is the only role that satisfies both halves: it has add-user rights for Member, Contributor, and Viewer assignments, while workspace deletion and Admin-role grants remain exclusive to Admin. Contributor fails because it has no access-management capability whatsoever — it is scoped to item creation and editing. Viewer fails for the same reason plus it cannot create or edit anything. Admin fails because it over-grants: it would allow exactly the two destructive capabilities the organization wants to withhold.

**How to reason it out**

1. List the required capabilities: add users, assign roles up to Member; and the prohibited capabilities: delete workspace, grant Admin.
2. Recall the role split: Admin holds workspace lifecycle and Admin-grant rights; Member holds membership management up to Member level; Contributor and Viewer hold no membership management.
3. Select the lowest role that includes all required capabilities while excluding the prohibited ones — Member.

> **Exam tip:** Member can manage workspace access up to Member level; only Admin can delete the workspace or assign the Admin role.

</details>

📖 Learn this topic: [Fabric Security and Governance: Workspace Roles, RLS, and OneLake Access](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-security-governance-access-controls/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 6

*Implement and manage an analytics solution*

**A team of business analysts with strong Power Query skills but no coding experience must ingest data from several SaaS sources, apply joins and column transformations visually, and land the results in a lakehouse. Which Fabric item best fits?** Choose one.

- **a.** A Spark notebook
- **b.** Dataflow Gen2
- **c.** A pipeline Copy activity
- **d.** An eventstream

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Notebooks are code-first (PySpark/Scala/SQL/R) — a poor fit for analysts with no coding experience.
- **b** ✅ Dataflow Gen2 is the low-code option: the Power Query Online editor the analysts already know, 150+ connectors, visual transformations, and an output destination such as a lakehouse.
- **c** ❌ Copy activity moves data efficiently but offers minimal in-flight transformation — it cannot deliver the visual joins and shaping the analysts need.
- **d** ❌ Eventstreams handle real-time streaming ingestion, not batch transformation of SaaS sources with Power Query-style shaping.

**The concept.** Fabric's core ingestion/transformation choice: Dataflow Gen2 = low-code Power Query with visual transformations and broad connectors; pipeline = orchestration and high-volume copy with little transformation; notebook = code-first Spark for complex logic. Match the tool to the team's skills and the work's shape.

**Why this is correct.** Every signal in the scenario points at Dataflow Gen2: the users are Power Query practitioners (the Dataflow authoring surface is Power Query Online), the transformations are join/column-level and visual, the sources are SaaS (where Dataflow's connector catalog shines), and the destination is a lakehouse (a supported Dataflow output destination). A notebook demands code the team cannot write. A Copy activity would land raw data but leave the transformation problem unsolved. An eventstream targets a different workload class entirely — continuous event data, not batch SaaS pulls.

**How to reason it out**

1. Profile the team: low-code, Power Query-experienced.
2. Profile the work: batch ingestion from SaaS connectors with visual joins and shaping.
3. Map to the decision framework: low-code + transformation-heavy → Dataflow Gen2.
4. Configure the lakehouse as the dataflow's output destination.

> **Exam tip:** Low-code transformation with Power Query skills → Dataflow Gen2; code-first → notebook; pure movement/orchestration → pipeline.

</details>

📖 Learn this topic: [Fabric Orchestration: Dataflow Gen2 vs Pipeline vs Notebook, and Triggers](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-orchestration-dataflow-pipeline-notebook/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 7

*Implement and manage an analytics solution*

**A data engineering team wants its notebooks and Spark job definitions to share one reviewed set of PyPI packages, an in-house wheel file and several Spark properties. The set must be managed as a single Fabric item that each notebook or job can attach. What should the team create?** Choose one.

- **a.** A custom Spark pool configured with the libraries and properties.
- **b.** A Spark job definition that installs the libraries before each run.
- **c.** A lakehouse whose Files folder stores the wheel and a config file.
- **d.** An environment item holding the libraries and Spark properties.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Fabric custom pools define nodes and scaling only. Libraries and Spark properties live in environments, not on pools.
- **b** ❌ A Spark job definition runs one main file as a batch job; it is not something other notebooks attach to, and installing on every run is slow.
- **c** ❌ Storing the files somewhere does not install them; each notebook would still have to install and configure them itself.
- **d** ✅ Correct. An environment packages a runtime version, public and custom libraries and Spark properties, and notebooks and Spark job definitions attach to it.

**The concept.** An environment is the Fabric item that bundles a Spark runtime version, public and custom libraries and Spark properties for notebooks and Spark job definitions to attach.

**Why this is correct.** The requirement is a single attachable item holding libraries and Spark properties: that is an environment. Pools in Fabric carry compute settings only (unlike Synapse, where pools held libraries). A Spark job definition is a runnable job, and a lakehouse folder only stores files.

**How to reason it out**

1. List what must be shared: packages, a custom wheel, Spark properties.
2. Note it must be one attachable item.
3. Recall where Fabric keeps libraries and Spark properties: environments.
4. Reject compute-only (pool), runnable (job definition) and storage-only (lakehouse) items.

> **Exam tip:** Libraries + Spark properties + runtime in one attachable item = a Fabric environment.

</details>

📖 Learn this topic: [Configure Microsoft Fabric Workspace Settings: Spark, Domains, OneLake, Airflow](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-workspace-settings-spark-onelake/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 8

*Ingest and transform data*

**A data engineer copies a 2 TB sales table from Azure SQL Database into a Fabric Lakehouse every night. About 0.5% of rows are inserted or updated each day, and the source's LastModifiedDate column is set on every insert and update. The Lakehouse table must reflect each night's inserts and updates. Which loading pattern is MOST efficient?** Choose one.

- **a.** Append the rows whose LastModifiedDate falls on the current calendar date to the Lakehouse table each night
- **b.** Hash every source row each night and compare the hashes with the Lakehouse rows to find which ones changed
- **c.** Copy only the rows whose LastModifiedDate is later than the value stored after the previous run, then merge them
- **d.** Truncate the Lakehouse table each night and reload every row from the source table, including LastModifiedDate

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Filtering on the calendar date instead of a stored watermark misses rows changed after the previous run but before midnight, and appending updated rows creates a second copy of each one instead of updating it.
- **b** ❌ Hash comparison still reads all 2 TB from the source every run, so it does not reduce the expensive part of the load. It is a fallback for sources with no change indicator, and this source has one.
- **c** ✅ A watermark load filters on the maintained LastModifiedDate column, so each run moves only the changed rows, and merging applies updates in place instead of duplicating them.
- **d** ❌ A full reload is correct but moves 2 TB each night to capture roughly 10 GB of change. It suits small tables or sources with no change indicator; this source has a reliable one.

**The concept.** Incremental loading with a watermark (high-water-mark) column copies only rows created or changed since the previous run, using a reliably maintained, increasing column such as a last-modified timestamp.

**Why this is correct.** The source has a LastModifiedDate column that is set on every insert and update, which is the prerequisite for the watermark pattern. The pipeline stores the highest value it has loaded, extracts rows above it, and merges them so updated rows replace their earlier versions. A full reload and a hash comparison both read the whole 2 TB table, and a calendar-date append both misses late changes and duplicates updated rows.

**How to reason it out**

1. Check whether the source has a reliably maintained, increasing change column; here LastModifiedDate qualifies.
2. Store the highest LastModifiedDate loaded so far in a control table.
3. Each run, extract rows above the stored value and merge them into the target on the business key.
4. Save the new maximum LastModifiedDate from the extracted rows for the next run.

> **Exam tip:** Large table + reliable change column = watermark incremental load; reserve full reloads for small or change-opaque sources.

</details>

📖 Learn this topic: [Fabric Loading Patterns: Full, Incremental, and Dimensional Model Loads](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-loading-patterns-incremental-dimensional/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 9

*Ingest and transform data*

**A data engineer ingests a 3,000-row currency reference table into a Fabric Lakehouse once per day from a vendor API that returns the complete current list. The list has no last-modified column, and currencies can be renamed or removed at any time. After each run, the Lakehouse table must match the vendor list exactly. Which loading pattern should the engineer use?** Choose one.

- **a.** Copy the rows whose CurrencyCode sorts after the highest CurrencyCode already stored in the table
- **b.** Append each day's complete extract to the Lakehouse table and filter on the latest load date at query time
- **c.** Overwrite the Lakehouse table with each day's complete extract from the vendor API
- **d.** MERGE each day's complete extract on CurrencyCode, updating matched rows and inserting new ones

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A currency code is not a change indicator: renamed or removed currencies never sort after the stored value, so this filter misses every update and delete.
- **b** ❌ Appending works only if every query filters on the latest load date, so the table itself never matches the list, and it grows by 3,000 rows a day for no benefit.
- **c** ✅ For a small table with no change indicator, a full load that replaces the table is simple, cheap and self-healing: removed currencies disappear and renamed ones are corrected every run.
- **d** ❌ This upsert updates and inserts correctly but has no action for currencies that are no longer in the list, so removed currencies stay in the table and it no longer matches the source.

**The concept.** A full load replaces the destination with the complete source on every run. It is the right pattern when the source is small and offers no reliable way to detect change, because it captures inserts, updates and deletes without any change-tracking machinery.

**Why this is correct.** With 3,000 rows and no change column, reloading costs almost nothing and guarantees an exact copy. The tempting MERGE upsert handles inserts and updates but misses removals unless it also deletes target rows that are not in the source. A business-key "watermark" is not a change indicator, and appending daily snapshots never makes the table itself match the list.

**How to reason it out**

1. Check the table size: 3,000 rows is trivial to reload.
2. Check for a change indicator: there is none, so a watermark load cannot work.
3. Check the delete requirement: removed currencies must disappear, which an insert-and-update MERGE does not do.
4. Choose a full overwrite, which handles inserts, updates and deletes in one step.

> **Exam tip:** Small table, no change indicator, deletes must be reflected = full load (overwrite).

</details>

📖 Learn this topic: [Fabric Loading Patterns: Full, Incremental, and Dimensional Model Loads](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-loading-patterns-incremental-dimensional/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 10

*Ingest and transform data*

**A Fabric pipeline loads a source table incrementally by filtering on its ModifiedAt column with no upper bound. The Copy activity takes about 40 minutes, and the source keeps receiving updates while it runs. After the rows are loaded into the Lakehouse, which value should the pipeline store as the watermark for the next run?** Choose one.

- **a.** The ModifiedAt value of the final row that the Copy activity wrote to the destination
- **b.** The current UTC time on the pipeline, captured when the Copy activity finishes
- **c.** The lowest ModifiedAt value among the rows that the Copy activity extracted
- **d.** The highest ModifiedAt value among the rows that the Copy activity extracted

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ A copy does not write rows in ModifiedAt order, so the last row written can be older than other extracted rows; storing it re-reads some rows and is not a reliable boundary.
- **b** ❌ Rows changed during the 40-minute copy may not be in the extract, yet their ModifiedAt is earlier than the finish time, so the next run filters them out and they are never loaded. The pipeline clock is also not the source clock.
- **c** ❌ Nothing is lost, but the next run re-extracts almost the whole batch again, so every run reprocesses data it already loaded.
- **d** ✅ The highest extracted ModifiedAt is exactly how far the load has got: everything up to it is in the destination, and any later change, including those made during the copy, has a higher value and is picked up next run.

**The concept.** In the high-water-mark pattern the stored watermark is the highest change-indicator value actually loaded, taken from the extracted data in the same column the filter uses.

**Why this is correct.** Taking MAX(ModifiedAt) from the extracted rows ties the watermark to the source's own clock and to what was really captured. A clock time taken after a long copy jumps past changes that happened during the copy and were not in the extract, so they are lost. The minimum value and the last-written row are both safe from loss but re-read data, because neither marks how far the load reached.

**How to reason it out**

1. Read the stored watermark at the start of the run.
2. Extract rows with ModifiedAt greater than the stored value.
3. Load the rows, then compute MAX(ModifiedAt) over the extracted rows.
4. Persist that maximum in the control table only after the load succeeds.

> **Exam tip:** Advance the watermark to the maximum change value you actually extracted, never to the pipeline's clock.

</details>

📖 Learn this topic: [Fabric Loading Patterns: Full, Incremental, and Dimensional Model Loads](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-loading-patterns-incremental-dimensional/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 11

*Ingest and transform data*

**A finance team of SQL developers is building the analytics store that feeds its reporting model. Month-end stored procedures insert, update and delete rows in several tables inside one explicit transaction that has to roll back as a unit if a statement fails. The team does not use Spark. Which Fabric item should hold these tables?** Choose one.

- **a.** A Lakehouse, with the procedures run through its SQL analytics endpoint
- **b.** A mirrored database, with the procedures run through its SQL endpoint
- **c.** An Eventhouse, with the procedures rewritten as KQL ingestion commands
- **d.** A Warehouse, with the procedures created and run inside that Warehouse

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Incorrect. The Lakehouse SQL analytics endpoint is read-only for Delta tables: SELECT works, but INSERT, UPDATE and DELETE do not. Writing to Lakehouse tables means Spark, which the team does not use.
- **b** ❌ Incorrect. A mirrored database is a read-only replica of an external source. Its SQL analytics endpoint can query and create views, but it cannot modify the replicated tables.
- **c** ❌ Incorrect. A KQL database ingests and appends data and is built for telemetry analytics. It does not run T-SQL stored procedures or multi-table transactions with rollback.
- **d** ✅ Correct. The Fabric Warehouse supports full T-SQL DML and DDL, stored procedures and explicit multi-table transactions, so the month-end logic runs as written and rolls back as a unit.

**The concept.** Fabric stores differ in how they are written to. A Warehouse accepts full T-SQL DML with multi-table transactions. A Lakehouse is written by Spark, and its SQL analytics endpoint is read-only. Mirrored databases are read-only replicas, and Eventhouses are written by ingestion.

**Why this is correct.** The deciding facts are T-SQL writes plus a multi-table transaction with rollback, without Spark. Only the Warehouse offers transactional T-SQL DML over its tables. The Lakehouse and mirrored-database SQL endpoints look similar because both speak T-SQL, but both are read-only for table data. An Eventhouse is ingestion-based and KQL-first.

**How to reason it out**

1. Note the write language: T-SQL INSERT/UPDATE/DELETE.
2. Note the transactional requirement: several tables, roll back together.
3. Eliminate read-only T-SQL surfaces (Lakehouse and mirrored database SQL endpoints).
4. Eliminate the KQL store, which has no T-SQL transactions.
5. Choose the Warehouse.

> **Exam tip:** T-SQL that writes, especially in multi-table transactions, needs a Warehouse; a SQL analytics endpoint only reads.

</details>

📖 Learn this topic: [Batch Ingestion in Fabric: Data Stores, Shortcuts, Mirroring, and Pipelines](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-batch-ingestion-shortcuts-mirroring/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 12

*Ingest and transform data*

**A retail company streams point-of-sale events to Azure Event Hubs. A Fabric team must land the events in an Eventhouse KQL database continuously, after renaming two fields and dropping test transactions. The team's members are business analysts who do not write code, so every step must be configured in a visual designer. What should the team build?** Choose one.

- **a.** An Eventhouse Event Hubs data connection plus a KQL update policy that renames and filters
- **b.** An Eventstream with Event Hubs as source, Filter and Manage fields operators, and an Eventhouse destination
- **c.** A Dataflow Gen2 that renames and filters the Event Hubs events on a frequent scheduled refresh
- **d.** A notebook running a structured streaming query that renames and filters before writing the Eventhouse

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Eventhouse can ingest from Event Hubs directly, and an update policy could rename and filter, but the policy is a KQL function the team would have to write, which breaks the no-code requirement.
- **b** ✅ Eventstream connects to Event Hubs, renames fields with Manage fields and drops rows with Filter in its visual editor, and writes to an Eventhouse, all without code.
- **c** ❌ Dataflow Gen2 is a batch Power Query tool that runs on refresh; it does not subscribe to an Event Hubs stream, so it cannot deliver continuous ingestion.
- **d** ❌ Spark structured streaming can read Event Hubs and transform continuously, but it is code-first PySpark or Scala, which the analysts cannot write.

**The concept.** Fabric Eventstream is the no-code streaming ingestion item in Real-Time Intelligence. It connects to sources such as Azure Event Hubs, transforms events with drag-and-drop operators (Filter, Manage fields, Group by, Join and others) and routes them to destinations such as an Eventhouse.

**Why this is correct.** Three requirements decide it: continuous consumption from Event Hubs, light transformations (rename, filter) and no code. Eventstream meets all three. The Eventhouse data connection with an update policy is the tempting near-twin because it is also continuous and lands in the same KQL database, but the transformation lives in a KQL function someone must write. A notebook is code-first, and Dataflow Gen2 is a scheduled batch tool.

**How to reason it out**

1. Identify the source (Azure Event Hubs) and that ingestion must be continuous, which rules out refresh-based tools.
2. Note the deciding constraint: analysts who do not write code, so every transformation must be visual.
3. Eventstream's Manage fields renames columns and Filter drops test rows without code.
4. Add an Eventhouse destination with processing before ingestion so the transformed events land in the KQL database.

> **Exam tip:** Continuous ingestion plus visual, no-code transformation in Fabric points to Eventstream; KQL update policies and notebooks need code.

</details>

📖 Learn this topic: [Streaming Data in Fabric: Eventstreams, Spark, and Real-Time Intelligence](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-streaming-eventstreams-real-time-intelligence/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 13

*Ingest and transform data*

**An Azure SQL Database order table receives inserts, updates and hard deletes. A data engineer loads it into a Fabric Lakehouse every hour. The analytics team requires deleted orders to disappear from the Lakehouse table within the same hour, and the table is too large to reload in full each hour. Which approach meets the requirement?** Choose one.

- **a.** Read inserts, updates and deletes from source change data capture and apply them with a MERGE
- **b.** Filter on the source LastModifiedDate watermark and MERGE the inserts and updates by OrderID
- **c.** Append rows with an OrderDate in the last hour and MERGE inserts and updates by OrderID
- **d.** Enable Delta change data feed on the Lakehouse table to record inserts, updates and deletes

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Change data capture records every operation, including deletes, from the source's log, so the MERGE can delete orders that no longer exist at the source without a full reload.
- **b** ❌ A deleted row no longer exists in the source, so no query on LastModifiedDate can return it; the watermark load never sees the delete and the order stays in the Lakehouse.
- **c** ❌ An OrderDate filter misses updates to older orders, and like any query-based extract it cannot return rows that were deleted at the source.
- **d** ❌ Change data feed records changes made to the Delta table itself. It cannot see deletes that happen in Azure SQL Database, so the deleted orders are never removed.

**The concept.** Change data capture (CDC) reads changes from the source database and yields insert, update and delete operations that a downstream load can apply. It is the standard way to propagate hard deletes incrementally, because query-based extraction only sees rows that still exist.

**Why this is correct.** The requirement has two parts: incremental (no full reload) and delete-aware. Watermark and date-filter extracts are incremental but blind to deletes. Delta change data feed is a real CDC feature, but it records changes made to the target Delta table, not changes in the source. Only source-side CDC observes the delete itself, so the load can apply it with a MERGE that has a delete clause.

**How to reason it out**

1. Check whether the source has hard deletes that must reach the target; here it does.
2. Rule out query-based extracts: a deleted row cannot be selected.
3. Check where the change feed lives: it must be on the source, not the target.
4. Apply the captured changes with a MERGE that includes a WHEN MATCHED delete clause.

> **Exam tip:** Hard deletes need source CDC (or soft-delete flags, or a full reload); a watermark and target-side change feed cannot see them.

</details>

📖 Learn this topic: [Fabric Loading Patterns: Full, Incremental, and Dimensional Model Loads](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-loading-patterns-incremental-dimensional/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 14

*Ingest and transform data*

**A logistics company receives millions of GPS events per hour through an eventstream. Operations analysts must query events within seconds of arrival and run time-window aggregations and anomaly detection over the last 30 days. The platform team does not want to build or operate Spark jobs for this workload. Where should the events land?** Choose one.

- **a.** A Lakehouse Delta table, queried through its SQL analytics endpoint
- **b.** A Lakehouse Delta table, written by a Spark structured streaming job
- **c.** An Eventhouse KQL database, queried with KQL time-series functions
- **d.** A Warehouse table, loaded by a pipeline Copy activity on a 5-minute schedule

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Incorrect. An eventstream can write to a Lakehouse, but those writes are batched into Delta files, so freshness is not seconds-level and many small files build up. The T-SQL endpoint also has no built-in time-series anomaly detection.
- **b** ❌ Incorrect. Spark structured streaming can land the events, but it is the Spark job the platform team does not want to build or operate, and Lakehouse tables have no native time-series anomaly functions.
- **c** ✅ Correct. An Eventhouse ingests streaming events with seconds-level latency, and KQL has native time-series and anomaly-detection functions, with no Spark to run.
- **d** ❌ Incorrect. Scheduled pipeline loads are batch, so events are minutes old rather than seconds, and T-SQL lacks KQL's time-series and anomaly-detection functions.

**The concept.** An Eventhouse (KQL database) is Fabric's store for high-volume telemetry, logs and time series that must be queried within seconds of arrival.

**Why this is correct.** Three requirements combine: seconds-level freshness, time-series and anomaly analysis, and no Spark. An Eventhouse meets all three: low-latency streaming ingestion, KQL functions such as series_decompose_anomalies and bin()-based windows, and no jobs to manage. The Lakehouse options either need Spark or deliver batched, minutes-old data. The Warehouse option is a batch load.

**How to reason it out**

1. Spot the workload: high-volume telemetry queried within seconds.
2. Spot the analysis: time windows and anomaly detection, which are KQL strengths.
3. Apply the constraint: no Spark jobs.
4. Choose the Eventhouse KQL database.

> **Exam tip:** Telemetry plus seconds-level freshness plus time-series analysis means an Eventhouse.

</details>

📖 Learn this topic: [Batch Ingestion in Fabric: Data Stores, Shortcuts, Mirroring, and Pipelines](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-batch-ingestion-shortcuts-mirroring/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 15

*Monitor and optimize an analytics solution*

**A data engineering team runs pipelines, Dataflow Gen2 refreshes, notebook jobs, and Spark job definitions across several workspaces in Microsoft Fabric. The team lead wants a single place to review the run history and current status of all of these activities without opening each item individually. Which Fabric surface should the team lead use?** Choose one.

- **a.** The Monitoring hub
- **b.** The workspace lineage view
- **c.** The Microsoft Fabric Capacity Metrics app
- **d.** The OneLake catalog

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. The Monitoring hub is the centralized surface in Fabric that lists historical and in-progress runs for pipelines, Dataflow Gen2 refreshes, notebooks, Spark job definitions, and other items across workspaces, with filtering by status, item type, and time.
- **b** ❌ Lineage view shows the dependency relationships between items in a workspace (for example, which dataflow feeds which semantic model). It does not show run status or run history.
- **c** ❌ The Capacity Metrics app reports compute consumption, utilization, and throttling at the capacity level. It shows which items consume capacity units, but it is not a per-run status and history list for operational monitoring.
- **d** ❌ The OneLake catalog helps you discover and govern data items (lakehouses, warehouses, semantic models) across the tenant; it is a discovery surface, not a run-history or job-status view.

**The concept.** The Monitoring hub is Fabric's centralized operational monitoring surface. It aggregates run activity for pipelines, Dataflow Gen2, notebooks, Spark job definitions, and other supported items across the workspaces a user can access.

**Why this is correct.** The requirement is a single cross-item, cross-workspace view of run history and current status. That is exactly what the Monitoring hub provides: each row is a run (or refresh) with its status, start time, duration, submitter, and a drill-through link into the item-specific run details. The other options solve different problems: the OneLake catalog is for data discovery and governance, the Capacity Metrics app is for capacity-level consumption and throttling analysis, and lineage view is for dependency mapping — none of them lists job runs and their statuses.

**How to reason it out**

1. Open the Monitoring hub from the Fabric navigation pane.
2. Use the column filters to narrow by item type (pipeline, dataflow, notebook, Spark job definition), status, start time, or submitter.
3. Select a run to drill into its item-specific detail page — for example, activity-level detail for a pipeline or the Spark application view for a notebook run.

> **Exam tip:** For cross-item run history and status in Fabric, go to the Monitoring hub; use the Capacity Metrics app only for capacity-level consumption questions.

</details>

📖 Learn this topic: [Monitor Fabric Items: Monitoring Hub, Refresh History, and Activator Alerts](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-monitoring-ingestion-refresh-alerts/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 16

*Monitor and optimize an analytics solution*

**A Fabric pipeline runs eight activities in sequence. Last night's run failed at the sixth activity, a Copy activity, after the first five had succeeded over about 40 minutes. The source outage that caused the failure is now fixed. The engineer must finish the load without editing the pipeline and without repeating the five completed activities. What should the engineer do?** Choose one.

- **a.** Open the failed run in its run details and rerun it from the failed activity
- **b.** Mark the first five activities as Deactivated on the canvas, then run the pipeline
- **c.** Start a new run of the pipeline from the Run button on the pipeline canvas
- **d.** Set a retry count on the Copy activity, then run the pipeline again from the canvas

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Rerun from failed activity starts a new run at the activity that failed and skips the activities that already succeeded in that run. Nothing in the pipeline definition changes.
- **b** ❌ Deactivating activities would skip them, but it is an edit to the pipeline definition, which the requirement forbids, and the change has to be reverted afterwards.
- **c** ❌ A new run starts at the first activity, so the five activities that already succeeded run again, which the requirement rules out.
- **d** ❌ A retry policy helps future runs survive short outages, but it is also an edit, and running again from the canvas still repeats the first five activities.

**The concept.** Pipeline run monitoring in Fabric lets you rerun a failed run from the failed activity. The new run resumes at that activity and skips the activities that already succeeded.

**Why this is correct.** Two constraints decide this: no edit to the pipeline, and no repeat of the completed activities. Rerun from failed activity meets both, because it acts on the run, not on the definition. A full new run repeats 40 minutes of finished work. Deactivating activities and adding a retry policy are both real features, but each one changes the pipeline. A retry policy also does nothing for a run that has already failed.

**How to reason it out**

1. List the constraints: no edits to the pipeline, and no repeat of completed activities.
2. Rule out any option that changes the pipeline definition (deactivating activities, adding retries).
3. Rule out a fresh run, because it starts again at the first activity.
4. Open the failed run from the Monitoring hub or the pipeline run history and choose to rerun from the failed activity.

> **Exam tip:** When a long pipeline fails late, rerun it from the failed activity. Retries and deactivation change the definition, and a new run repeats finished work.

</details>

📖 Learn this topic: [Monitor Fabric Items: Monitoring Hub, Refresh History, and Activator Alerts](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-monitoring-ingestion-refresh-alerts/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 17

*Monitor and optimize an analytics solution*

**A data analyst connects SQL Server Management Studio to a Lakehouse's SQL analytics endpoint to correct a price in the sales table. SELECT queries on the table succeed, but an UPDATE statement returns an error saying the operation isn't supported for this table type. What explains the error?** Choose one.

- **a.** The analyst's account lacks UPDATE permission on the sales table's schema
- **b.** Tables written with V-Order block row-level UPDATE statements from any engine
- **c.** Lakehouse tables are read-only through the SQL analytics endpoint
- **d.** The latest Delta files have not yet synced to the SQL analytics endpoint

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A missing permission produces a permission-denied error, and no GRANT makes the table writable here: the limit is the surface itself, not the caller.
- **b** ❌ V-Order is a Parquet write optimization that any engine can read and that Spark can still update; it has nothing to do with T-SQL DML support.
- **c** ✅ Correct. The endpoint gives read-only T-SQL access to the Lakehouse Delta tables; INSERT, UPDATE and DELETE are not supported there.
- **d** ❌ A sync delay (mainly on endpoints still on legacy metadata sync; the new metadata sync makes data queryable within seconds) makes new tables or rows appear late in query results; it does not reject a statement as unsupported.

**The concept.** Every Lakehouse gets a SQL analytics endpoint that exposes its Delta tables to T-SQL in read-only mode. You can query the tables and create views, functions and SQL security objects, but table data is changed only by engines that write Delta (Spark, pipelines, Dataflow Gen2). A Warehouse is the item for T-SQL DML.

**Why this is correct.** SELECT works and UPDATE is reported as unsupported for the table type: the statement is fine, the surface does not accept writes. A permission gap would read as access denied, a sync delay only affects what is visible, and V-Order is a file-layout optimization unrelated to DML. The fix is to make the change with a Spark notebook (for example a Delta MERGE or UPDATE), a pipeline or a dataflow, or to host the data in a Warehouse if the team needs T-SQL writes.

**How to reason it out**

1. Note which item the client is connected to: a Lakehouse SQL analytics endpoint, not a Warehouse.
2. Read the error text: 'not supported' points at the surface's capability, not at permissions or data.
3. Make the change through Spark, a pipeline or Dataflow Gen2, which write the Delta table.
4. If T-SQL DML is a lasting requirement, move the workload to a Warehouse.

> **Exam tip:** Lakehouse SQL analytics endpoint = read-only T-SQL over Delta tables; write with Spark, pipelines or dataflows, or use a Warehouse.

</details>

📖 Learn this topic: [Identify and Resolve Fabric Errors: Pipelines, Dataflows, Notebooks, and More](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-troubleshooting-pipeline-dataflow-errors/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 18

*Monitor and optimize an analytics solution*

**A Fabric Lakehouse table is fed by a Spark streaming job that appends a micro-batch every minute. Spark SQL queries on the table get slower every week. DESCRIBE DETAIL reports about 48,000 data files averaging 2 MB, and the Delta log shows no recent deletes or updates. Which command addresses the cause of the slowdown?** Choose one.

- **a.** ANALYZE TABLE telemetry_events COMPUTE STATISTICS
- **b.** ALTER TABLE telemetry_events SET TBLPROPERTIES ('delta.parquet.vorder.enabled' = 'true')
- **c.** VACUUM telemetry_events RETAIN 168 HOURS
- **d.** OPTIMIZE telemetry_events

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Computing table statistics can help the optimizer plan joins, but it does not change how many files each scan must open, which is the cost here.
- **b** ❌ Setting the V-Order table property only affects future writes. It does not rewrite the 48,000 existing files, and V-Order does not merge small files.
- **c** ❌ VACUUM deletes files that the Delta log no longer references. These 48,000 files are all active, so VACUUM leaves them in place and the file count does not change.
- **d** ✅ OPTIMIZE bin-compacts the many small active files into fewer large files, which removes the per-file open and metadata overhead that grows with every micro-batch.

**The concept.** Frequent small appends create the small-file problem: every query lists and opens thousands of tiny Parquet files, and that per-file overhead dominates the scan.

**Why this is correct.** The evidence is many active files of about 2 MB each, so the fix is compaction. OPTIMIZE groups small files into bins and rewrites them as large files (about 1 GB each on Runtime 1.3; adaptive target file size can choose a smaller target for smaller tables). VACUUM is tempting because it also 'cleans up files', but it only removes unreferenced files, and there are none here. A V-Order table property only changes how future files are encoded, and table statistics do not change file counts.

**How to reason it out**

1. Read the symptom: query time grows steadily on a table that receives frequent small appends.
2. Check the file count and average file size; thousands of files of a few MB confirm fragmentation.
3. Separate active files (fixed by OPTIMIZE) from unreferenced files (removed by VACUUM).
4. Run OPTIMIZE, and schedule it or enable auto compaction so the streaming job does not re-fragment the table.

> **Exam tip:** Too many small active files: OPTIMIZE compacts them. VACUUM only removes files the log no longer references.

</details>

📖 Learn this topic: [Optimizing Performance in Fabric: Lakehouse, Spark, Warehouse and Queries](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-optimize-lakehouse-spark-warehouse-performance/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 19

*Monitor and optimize an analytics solution*

**A Dataflow Gen2 loads six tables into a Lakehouse each night. This morning the dataflow's last refresh shows Failed. Before changing anything, the engineer needs to know which of the six tables failed and whether the failure happened while evaluating the queries or while writing to the Lakehouse. Where should the engineer look?** Choose one.

- **a.** The failed run in the dataflow's refresh history, with its Tables and Activities lists
- **b.** The Capacity Metrics app's timepoint detail for the dataflow's refresh operations
- **c.** Row counts of the six tables, queried through the Lakehouse's SQL analytics endpoint
- **d.** The workspace lineage view, using impact analysis on the failed dataflow

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Selecting the failed run in the refresh history opens the run details. The Tables list gives each query's status and the Activities list covers actions such as the load to the output destination, each with its own error.
- **b** ❌ The Capacity Metrics app reports compute consumption and throttling per item and operation. It does not report per-table refresh status or error messages.
- **c** ❌ Row counts can show that a table is stale, but not why or in which phase the refresh failed. A table can also keep yesterday's rows after a failed load.
- **d** ❌ Lineage and impact analysis show which items depend on the dataflow. They contain no run status or error details.

**The concept.** Dataflow Gen2 refresh history lists each run. Opening a run shows a Tables section (each loaded query's status) and an Activities section (actions such as writing to the output destination), each of which can be drilled into for errors and statistics.

**Why this is correct.** The engineer needs two facts: which table failed, and in which phase. Only the run details in the dataflow's refresh history break a refresh down by table and by activity. Row counts in the Lakehouse show symptoms, not causes. The Capacity Metrics app measures compute usage. Lineage maps dependencies. None of them records why a refresh failed.

**How to reason it out**

1. Open the dataflow's recent runs (refresh history) from the workspace or the Monitoring hub.
2. Select the start time of the failed run to open its details.
3. Check the Tables list for the query that failed, then the Activities list for a failed load to the destination.
4. Drill into the failed table or activity to read the error message.

> **Exam tip:** For a failed Dataflow Gen2 refresh, open the run in its refresh history. Tables and Activities show where the failure happened.

</details>

📖 Learn this topic: [Monitor Fabric Items: Monitoring Hub, Refresh History, and Activator Alerts](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-monitoring-ingestion-refresh-alerts/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 20

*Monitor and optimize an analytics solution*

**A table in an Eventhouse KQL database is loaded continuously from JSON files that land in an Azure Storage container. Since this morning, new files keep arriving in the container, but the row count of the table has stopped growing. Which KQL management command shows the engineer why the files were rejected?** Choose one.

- **a.** .show ingestion failures
- **b.** .show table Telemetry extents
- **c.** .show journal
- **d.** .show commands

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. It returns failed ingestion operations with the table, source path, error details, failure kind (permanent or transient) and whether it originated from an update policy.
- **b** ❌ Extents are the data shards that were ingested successfully. Listing them confirms nothing new arrived but not why.
- **c** ❌ .show journal lists metadata operations on the database (table and function changes, policy alters); it does not record rejected data.
- **d** ❌ .show commands lists management commands that ran on the cluster. Queued ingestion of files arriving from storage is not a command a user ran, so its failures do not appear there.

**The concept.** An Eventhouse KQL database reports rejected ingestion through the .show ingestion failures management command. Each record carries the database, table, source, error code and details, and a FailureKind of Permanent or Transient.

**Why this is correct.** The files are reaching the container but no rows are added, so the failure sits inside the Eventhouse ingestion path. .show ingestion failures is the command that records those rejections with their cause, typically a mapping mismatch, a format problem or a permission gap. .show journal tracks metadata changes, .show commands tracks commands users ran, and the extents listing shows only data that did land.

**How to reason it out**

1. Open a KQL queryset on the database and run .show ingestion failures, filtering on the table and the time window.
2. Read the Details and FailureKind of the recent records.
3. Fix what the failure names: mapping, format, schema or permission.
4. Confirm new rows arrive and the failures stop.

> **Exam tip:** Rows not landing in an Eventhouse table: run .show ingestion failures first; it says what failed and whether retrying can ever help.

</details>

📖 Learn this topic: [Identify and Resolve Fabric Errors: Pipelines, Dataflows, Notebooks, and More](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-troubleshooting-pipeline-dataflow-errors/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

[← Back to the DP-700 study guide](README.md)
