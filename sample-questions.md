# DP-700 Sample Questions with Answers

20 worked practice questions for the **Microsoft Certified: Fabric Data Engineer Associate (DP-700)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [DP-700 practice questions](https://www.savemycert.com/practice/fabric-data-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide) on SaveMyCert.

## Question 1

*Implement and manage an analytics solution*

**A data engineer opens a new notebook in a Microsoft Fabric workspace and needs a Spark session to start in seconds, without configuring any compute in advance. Which Spark compute option meets this requirement with the LEAST administrative effort?** Choose one.

- **a.** Create a custom Spark pool with autoscale enabled.
- **b.** Attach a custom environment with additional libraries to the notebook.
- **c.** Create an Apache Airflow job to launch the notebook.
- **d.** Use the workspace's starter pool.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Custom pools give you control over node size and scale, but their clusters are provisioned on demand, so session startup takes minutes and they require configuration first.
- **b** ❌ Environments package libraries and Spark settings; attaching one with custom libraries can actually slow session startup because the pool must be personalized on demand.
- **c** ❌ Apache Airflow jobs orchestrate DAG-based workflows; they do not change how quickly an interactive notebook Spark session starts.
- **d** ✅ Starter pools are prehydrated, always-ready Spark clusters that Fabric manages for you, so sessions typically start in seconds with zero configuration.

**The concept.** Fabric offers two kinds of Spark pools: starter pools (prehydrated, Microsoft-managed live clusters) and custom pools (user-defined node size, autoscale, and executor settings).

**Why this is correct.** The starter pool is the default compute for a workspace and is kept warm by Fabric, so an interactive session begins in seconds with no setup — exactly the least-effort, fastest-start option. A custom pool must be defined first and its nodes are provisioned when the session starts, which typically takes a few minutes. An Airflow job is an orchestration tool and irrelevant to session startup speed, and attaching an environment with extra libraries adds personalization time rather than removing it.

**How to reason it out**

1. Identify the requirement: instant session start plus no upfront compute configuration.
2. Recall that starter pools are always-on, prehydrated clusters managed by Fabric with default medium node sizing.
3. Recall that custom pools trade startup speed for control: they are created in workspace Spark settings and spin up on demand.
4. Eliminate orchestration (Airflow) and library packaging (environments) because neither is a compute-startup feature.

> **Exam tip:** Choose the starter pool for instant, zero-config Spark sessions; choose a custom pool when you need specific node sizes or scaling behavior.

</details>

📖 Learn this topic: [Configure Microsoft Fabric Workspace Settings: Spark, Domains, OneLake, Airflow](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-workspace-settings-spark-onelake/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 2

*Implement and manage an analytics solution*

**A Spark workload in a Fabric workspace performs wide joins over large datasets and is spilling to disk because executors run out of memory. The team wants Spark compute with a memory-optimized node family and a larger node size. What should you configure?** Choose one.

- **a.** A OneLake shortcut to reduce the volume of data read by the join.
- **b.** A custom Spark pool in the workspace Spark settings with the required node family and size.
- **c.** A default environment that pins a newer Spark runtime version.
- **d.** High concurrency mode on the starter pool.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Shortcuts virtualize data locations to avoid copying data; they do not reduce the memory a join needs at execution time.
- **b** ✅ Custom pools let you choose the node family (memory optimized) and node size (Small through XX-Large), which is exactly what this memory-bound workload needs.
- **c** ❌ An environment controls runtime version, libraries, and Spark properties, but the underlying node hardware profile comes from the pool, not the environment's runtime choice.
- **d** ❌ High concurrency mode shares one Spark session across multiple notebooks; it does not change node family or node size.

**The concept.** Custom Spark pools in Fabric workspace settings define the hardware profile of Spark compute: node family, node size, autoscale range, and dynamic executor allocation.

**Why this is correct.** Only a custom pool lets you pick a memory-optimized node family and a larger node size, directly addressing executor memory pressure. High concurrency mode is about session sharing, not sizing. An environment configures software (runtime, libraries, Spark properties), not hardware. A shortcut changes where data is read from, not how much memory the computation consumes.

**How to reason it out**

1. Diagnose the problem as insufficient executor memory (disk spill during wide joins).
2. Map the fix to compute hardware: node family and node size are pool-level properties.
3. In workspace settings, open Data Engineering/Science > Spark settings and create a new pool with the memory-optimized family and a larger node size.
4. Set the notebook or Spark job definition to use the new pool and re-run the workload.

> **Exam tip:** Node family and node size are configured on a custom Spark pool — environments configure software, pools configure hardware.

</details>

📖 Learn this topic: [Configure Microsoft Fabric Workspace Settings: Spark, Domains, OneLake, Airflow](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-workspace-settings-spark-onelake/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 3

*Implement and manage an analytics solution*

**In Fabric Spark pool configuration, what is the difference between autoscale and dynamic executor allocation?** Choose one.

- **a.** Autoscale applies only to starter pools, while dynamic allocation applies only to custom pools.
- **b.** Autoscale adjusts the number of nodes in the pool based on demand, while dynamic allocation adjusts the number of executors given to an individual Spark application.
- **c.** Autoscale scales the Fabric capacity's capacity units, while dynamic allocation scales OneLake storage.
- **d.** Autoscale changes the node size automatically, while dynamic allocation changes the node family.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Both settings are configurable on custom pools; starter pools come with defaults managed by Fabric rather than being the exclusive home of autoscale.
- **b** ✅ This is the correct distinction: autoscale is a pool-level node count range, and dynamic allocation is an application-level executor count range.
- **c** ❌ Capacity SKU sizing and OneLake storage are unrelated to Spark pool scaling; OneLake storage is elastic and not something you scale per pool.
- **d** ❌ Neither feature changes node size or family; those are fixed when the pool is defined and require editing the pool to change.

**The concept.** Fabric Spark pools expose two scaling controls: autoscale (minimum and maximum number of nodes the pool can grow to) and dynamic executor allocation (how many executors a single Spark application can claim as its workload changes).

**Why this is correct.** Autoscale governs the pool's node count within a configured range as overall demand changes, whereas dynamic allocation governs executors per Spark application so a job can grab more parallelism when stages demand it and release it afterwards. The distractors confuse these with node sizing (fixed per pool definition), pool types (both settings live on custom pools), and capacity or storage scaling (managed at completely different layers).

**How to reason it out**

1. Remember the two layers: the pool provides nodes; each Spark application receives executors that run on those nodes.
2. Configure autoscale by setting minimum and maximum node counts on the custom pool.
3. Configure dynamic allocation by setting the executor range an application may use.
4. When jobs queue or under-parallelize, tune the node range; when a single job's stages are uneven, tune executor allocation.

> **Exam tip:** Autoscale = nodes for the pool; dynamic allocation = executors for one Spark application.

</details>

📖 Learn this topic: [Configure Microsoft Fabric Workspace Settings: Spark, Domains, OneLake, Airflow](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-workspace-settings-spark-onelake/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 4

*Implement and manage an analytics solution*

**A data engineering team wants version history, code review through pull requests, and the ability to roll back changes for the notebooks and pipelines in their Fabric workspace. Which Fabric feature should they configure first?** Choose one.

- **a.** Sensitivity labels on every notebook and pipeline.
- **b.** Git integration, connecting the workspace to a branch in Azure DevOps or GitHub.
- **c.** OneLake availability on the workspace's lakehouses.
- **d.** A deployment pipeline with development, test, and production stages.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Sensitivity labels classify and protect content; they do not track versions or enable review workflows.
- **b** ✅ Git integration syncs workspace item definitions with a Git branch, which is what enables commit history, pull requests, and rollback.
- **c** ❌ OneLake availability exposes data in Delta format for other engines; it has nothing to do with versioning item definitions.
- **d** ❌ Deployment pipelines promote content between stages; they provide no commit history, pull requests, or source-control rollback.

**The concept.** Fabric Git integration connects a workspace to a branch in Azure DevOps or GitHub, serializing supported item definitions into the repository so standard source-control practices apply.

**Why this is correct.** Version history, pull-request review, and rollback are Git capabilities, so the team needs the workspace connected to a Git branch. Deployment pipelines solve a different lifecycle problem — promoting content across dev/test/prod — and provide no source control. OneLake availability and sensitivity labels are data-exposure and governance features respectively, unrelated to versioning.

**How to reason it out**

1. In workspace settings, open Git integration and sign in to the Git provider.
2. Select the organization/project (or account), repository, branch, and optionally a folder for the workspace to sync with.
3. Commit workspace changes to the branch and use pull requests for review before merging.
4. Use Git history to inspect or revert changes, then update the workspace from the branch.

> **Exam tip:** Git integration is Fabric's source-control layer — connect the workspace to a branch to get history, reviews, and rollback.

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

**What is the primary purpose of an environment item in Microsoft Fabric?** Choose one.

- **a.** To define row-level security rules that apply to every lakehouse in the workspace.
- **b.** To store the DAG files used by an Apache Airflow job.
- **c.** To isolate development, test, and production workspaces from each other.
- **d.** To package a reusable set of Spark libraries, Spark properties, runtime version, and compute settings that notebooks and Spark job definitions can attach to.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Row-level security is a data security feature configured on the data items themselves, not something an environment item defines.
- **b** ❌ Airflow DAG files live inside the Apache Airflow job item; environments configure Spark, not Airflow DAG storage.
- **c** ❌ Environment-per-stage isolation is the job of separate workspaces and deployment pipelines, not the Fabric environment item.
- **d** ✅ An environment is exactly this: a shareable, versioned bundle of runtime, libraries, Spark properties, and pool selection.

**The concept.** A Fabric environment is a workspace item that bundles the Spark runtime version, public and custom libraries, Spark properties, and the compute (pool) selection into a reusable configuration.

**Why this is correct.** Environments exist so teams stop installing libraries inline in every notebook: attach the environment and every attached notebook or Spark job definition gets the same runtime, libraries, and Spark settings. The distractors describe other features — dev/test/prod separation belongs to workspaces plus deployment pipelines, row-level security belongs to the data layer, and Airflow DAGs are stored within the Airflow job item.

**How to reason it out**

1. Create an environment item in the workspace and choose the Spark runtime version.
2. Add public libraries (for example from PyPI) and upload any custom packages.
3. Set Spark properties and select the pool the environment should use, then publish the environment.
4. Attach the environment to notebooks or Spark job definitions, or set it as the workspace default.

> **Exam tip:** Environments make Spark configuration reusable: runtime + libraries + properties + pool in one attachable item.

</details>

📖 Learn this topic: [Configure Microsoft Fabric Workspace Settings: Spark, Domains, OneLake, Airflow](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-workspace-settings-spark-onelake/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 8

*Ingest and transform data*

**A data engineer loads a 2 TB sales table from Azure SQL Database into a Fabric Lakehouse every night. Only about 0.5% of rows change each day, and the source table has a LastModifiedDate column that is reliably updated on every insert and update. Which loading pattern is MOST efficient?** Choose one.

- **a.** A streaming load that pushes every source transaction into an Eventhouse in real time
- **b.** A full load that truncates the Lakehouse table and reloads all 2 TB every night
- **c.** An incremental load that uses LastModifiedDate as a watermark column to select only rows changed since the previous run
- **d.** A row-by-row comparison that hashes every source row and compares it with every destination row each night

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Incorrect. This is a nightly batch requirement, and an Eventhouse targets real-time event and telemetry analytics with KQL. Introducing streaming infrastructure for a once-a-day batch copy adds complexity without benefit.
- **b** ❌ Incorrect. A full load works but is wasteful here: it moves 2 TB nightly to refresh a fraction of a percent of the data. Full loads suit small tables or sources with no reliable change indicator, not this scenario.
- **c** ✅ Correct. With a reliable last-modified column, an incremental (high-water-mark) load copies only the ~0.5% of rows that changed, dramatically reducing data movement and load time compared with reloading 2 TB nightly.
- **d** ❌ Incorrect. Full-table hash comparison still reads all 2 TB from the source every run to compute the hashes, so it does not reduce the expensive part of the load. It is a fallback for sources with no change-tracking column, which this source has.

**The concept.** Incremental loading with a watermark (high-water-mark) column copies only rows created or changed since the previous run, using a monotonically increasing column such as a last-modified timestamp or an incrementing ID.

**Why this is correct.** The source exposes a reliably maintained LastModifiedDate column, which is exactly the prerequisite for the watermark pattern. The pipeline stores the highest watermark value it has loaded, and each run filters the source with WHERE LastModifiedDate > <stored watermark>, moving only the changed 0.5% of rows. A full reload moves 2 TB to capture roughly 10 GB of change, hash comparison still scans the whole source, and streaming solves a latency problem this nightly batch job does not have.

**How to reason it out**

1. Check whether the source has a reliably updated, monotonically increasing column (timestamp or ID); if yes, the watermark pattern applies.
2. Persist the maximum watermark value loaded in each run, then filter the next extraction with WHERE watermark_column > stored_value.
3. Merge or append the extracted delta into the Lakehouse Delta table, then update the stored watermark to the new maximum.
4. Reserve full loads for small tables or sources with no trustworthy change indicator.

> **Exam tip:** When a source has a reliable last-modified or incrementing column, use it as a watermark and load only the delta.

</details>

📖 Learn this topic: [Fabric Loading Patterns: Full, Incremental, and Dimensional Model Loads](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-loading-patterns-incremental-dimensional/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 9

*Ingest and transform data*

**A data engineer ingests a 3,000-row currency reference table into a Fabric Lakehouse once per day. The source system has no last-modified column, no change tracking, and rows can be updated or deleted at any time. Which loading pattern should the engineer use?** Choose one.

- **a.** Change data capture reading the source transaction log
- **b.** An incremental load driven by a watermark column
- **c.** A full load that replaces the destination table with the complete source table on every run
- **d.** An append-only load that adds the daily extract to the existing table

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Incorrect. CDC would capture all changes including deletes, but it requires the source to support and enable log-based change capture. For a 3,000-row table, configuring CDC is unnecessary engineering overhead when a full reload takes seconds.
- **b** ❌ Incorrect. The watermark pattern requires a reliably increasing change-indicator column, which this source does not have. It also cannot detect deletes, which occur in this source.
- **c** ✅ Correct. The table is tiny and the source offers no reliable way to identify changes or deletes. Reloading all 3,000 rows is trivially cheap, guarantees the destination exactly matches the source (including deletions), and keeps the pipeline simple.
- **d** ❌ Incorrect. Appending each daily extract would duplicate every unchanged row day after day and would never remove deleted rows, leaving the destination permanently incorrect.

**The concept.** Full loads replace the entire destination table each run. They are the right choice when the table is small, when the source offers no reliable change indicator, or when hard deletes must be reflected and cannot otherwise be detected.

**Why this is correct.** Incremental patterns depend on being able to identify what changed; this source has no watermark column and no change tracking, and it hard-deletes rows. A full daily reload of 3,000 rows is effectively free, is idempotent, and always leaves the destination as an exact snapshot of the source. The sophistication of CDC or watermarking buys nothing at this scale and the append option actively corrupts the data.

**How to reason it out**

1. Assess table size and change-detection options: no watermark column, no CDC, deletes present, tiny table.
2. Choose a full load: truncate-and-reload or overwrite the Delta table with each daily extract.
3. Schedule the pipeline daily; the run cost is negligible at this row count.
4. Revisit the pattern only if the table grows large enough that a full reload becomes expensive.

> **Exam tip:** Small reference tables with no change tracking are best handled with a simple full reload, which also naturally handles deletes.

</details>

📖 Learn this topic: [Fabric Loading Patterns: Full, Incremental, and Dimensional Model Loads](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-loading-patterns-incremental-dimensional/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 10

*Ingest and transform data*

**A Fabric pipeline performs an incremental load using the high-water-mark pattern against a source table's ModifiedAt column. After successfully loading a batch of rows into the Lakehouse, what value should the pipeline persist as the new watermark for the next run?** Choose one.

- **a.** The wall-clock time at which the pipeline run started
- **b.** The minimum ModifiedAt value among the rows that were just loaded
- **c.** The number of rows loaded in the batch
- **d.** The maximum ModifiedAt value among the rows that were just loaded

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Incorrect. Pipeline start time and source ModifiedAt values come from different clocks. Clock skew or source transactions committed during the run with earlier ModifiedAt values can cause rows to be permanently skipped.
- **b** ❌ Incorrect. Using the minimum would cause the next run to re-select almost the entire previous batch, reprocessing already-loaded rows on every run and defeating the purpose of incremental loading.
- **c** ❌ Incorrect. A row count says nothing about which changes have been captured. The watermark must be a value comparable against the change-indicator column, not a volume metric.
- **d** ✅ Correct. Persisting the highest change-indicator value actually loaded means the next run selects rows strictly newer than everything already captured, so no committed change is skipped and none is unnecessarily re-read.

**The concept.** In the high-water-mark pattern, the watermark is the largest change-indicator value successfully loaded. Each run filters the source with WHERE indicator > stored_watermark and then advances the stored value.

**Why this is correct.** The watermark must be drawn from the same column used to filter, and it must represent the frontier of what has been captured. The maximum ModifiedAt of the loaded batch is exactly that frontier: everything at or below it is in the destination, and the next run picks up strictly newer rows. Pipeline wall-clock time is unsafe because it is not the source's clock, a row count is not comparable to the filter column at all, and the minimum value would re-read nearly the whole batch every run.

**How to reason it out**

1. Read the stored watermark value from a control table or variable at the start of the run.
2. Extract source rows with WHERE ModifiedAt > stored_watermark and load them into the destination.
3. Compute MAX(ModifiedAt) over the loaded rows and write it back as the new watermark only after the load succeeds.
4. Order the update after the load so a failed run naturally retries the same window on the next execution.

> **Exam tip:** Advance the watermark to the maximum change-indicator value loaded, and only after the load commits successfully.

</details>

📖 Learn this topic: [Fabric Loading Patterns: Full, Incremental, and Dimensional Model Loads](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-loading-patterns-incremental-dimensional/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 11

*Ingest and transform data*

**A team of SQL-focused analysts needs a Fabric data store where they can create tables, run full T-SQL including INSERT, UPDATE, DELETE, and multi-table transactions, and never touch Spark or notebooks. Which data store should they choose?** Choose one.

- **a.** A Lakehouse, writing through its SQL analytics endpoint
- **b.** A semantic model
- **c.** An Eventhouse with a KQL database
- **d.** A Warehouse

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Incorrect. The Lakehouse's SQL analytics endpoint is read-only for the Delta tables - the team could SELECT but not INSERT, UPDATE, or DELETE through it. Writes to a Lakehouse go through Spark, which the team wants to avoid.
- **b** ❌ Incorrect. A semantic model is a reporting layer of measures and relationships for Power BI consumption - it is not a data store you load and mutate with T-SQL DML.
- **c** ❌ Incorrect. An Eventhouse is optimized for real-time event and telemetry analytics queried with KQL, not for T-SQL transactional DML by SQL analysts.
- **d** ✅ Correct. The Fabric Warehouse is the T-SQL-native store: it supports full DML and DDL, multi-table transactions, and a pure SQL development experience, exactly matching a SQL-first team.

**The concept.** Choosing a Fabric data store starts with the workload and the team's skills: the Warehouse serves SQL-first teams needing full T-SQL DML and multi-table transactions; the Lakehouse serves Spark-centric and file-based work; the Eventhouse serves real-time KQL analytics; the semantic model serves BI consumption.

**Why this is correct.** Every stated requirement - T-SQL DML, transactions, no Spark - points at the Warehouse. The Lakehouse fails the write requirement because its SQL analytics endpoint only reads Delta tables; writing requires Spark notebooks or pipelines. The Eventhouse speaks KQL and targets streaming telemetry. The semantic model is not an ingestion target at all. This store-selection decision pattern (skills plus required operations) is a recurring exam theme.

**How to reason it out**

1. List required operations: full T-SQL DML, DDL, and multi-table transactions.
2. Note the team constraint: no Spark or notebook development.
3. Eliminate the Lakehouse (read-only SQL endpoint), Eventhouse (KQL), and semantic model (consumption layer).
4. Select the Warehouse, whose native interface is exactly full T-SQL.

> **Exam tip:** SQL-first teams needing full T-SQL writes and transactions belong in a Fabric Warehouse.

</details>

📖 Learn this topic: [Batch Ingestion in Fabric: Data Stores, Shortcuts, Mirroring, and Pipelines](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-batch-ingestion-shortcuts-mirroring/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 12

*Ingest and transform data*

**A retail company streams point-of-sale events to Azure Event Hubs. A Fabric team must land these events in an Eventhouse KQL database after renaming two fields and filtering out test transactions. The team wants a fully managed, no-code experience inside Fabric. Which Fabric item should they use?** Choose one.

- **a.** A Spark notebook running readStream against Event Hubs with custom PySpark filtering logic
- **b.** An Eventstream with the Event Hubs source, filter and manage-fields transformations, and an Eventhouse destination
- **c.** A Dataflow Gen2 with a Power Query filter step refreshed continuously
- **d.** A Data pipeline with a Copy activity reading from Event Hubs on a five-minute schedule

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Spark structured streaming can do this, but it is a code-first approach, which contradicts the explicit no-code requirement.
- **b** ✅ Eventstream is the Real-Time Intelligence item built for no-code streaming ingestion: it connects natively to Azure Event Hubs, applies drag-and-drop transformations such as filter and manage fields, and writes directly to an Eventhouse.
- **c** ❌ Dataflow Gen2 is a batch transformation tool that runs on refresh schedules; it cannot subscribe to a live Event Hubs stream.
- **d** ❌ Data pipelines are batch-oriented; a scheduled Copy activity would poll rather than continuously stream, adding latency and failing the streaming requirement.

**The concept.** Fabric Eventstream is the no-code streaming ingestion service in Real-Time Intelligence. It connects to streaming sources such as Azure Event Hubs and Azure IoT Hub, applies event-processor transformations (filter, manage fields, aggregate, join), and routes events to destinations including Eventhouse, Lakehouse, derived streams, and Activator.

**Why this is correct.** The scenario has three constraints: a continuous stream from Azure Event Hubs, light transformations (rename fields, filter rows), and a no-code requirement. Eventstream satisfies all three — its built-in Event Hubs connector consumes events continuously, the manage-fields operator renames columns, the filter operator removes test transactions, and the Eventhouse destination completes the flow without any code. Pipelines and Dataflow Gen2 are batch tools, and Spark notebooks require code.

**How to reason it out**

1. Create an Eventstream and add Azure Event Hubs as the source, supplying the namespace, hub name, and a consumer group.
2. In the event processor, add a manage-fields operation to rename the two columns and a filter operation to exclude test transactions.
3. Add an Eventhouse destination, map the output to the target KQL database table, and activate the Eventstream.

> **Exam tip:** When the requirement is continuous ingestion with no-code transformations into Fabric Real-Time Intelligence, the answer is Eventstream.

</details>

📖 Learn this topic: [Streaming Data in Fabric: Eventstreams, Spark, and Real-Time Intelligence](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-streaming-eventstreams-real-time-intelligence/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 13

*Ingest and transform data*

**A source order table receives inserts, updates, and hard deletes. The analytics team requires that deletions in the source are reflected in the Lakehouse within each load cycle, without reloading the full table. Which change-identification approach supports this requirement?** Choose one.

- **a.** Change data capture (CDC), which reads inserts, updates, and deletes from the source database's transaction log
- **b.** An append-only extract of rows with an OrderDate in the last 24 hours
- **c.** A daily COUNT(*) comparison between source and destination to detect drift
- **d.** A watermark filter on the table's LastModifiedDate column

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. Log-based CDC emits every DML operation, including deletes, as change events. The pipeline can apply those events to the Lakehouse table, keeping it in sync without a full reload.
- **b** ❌ Incorrect. Filtering by business date misses updates to older orders entirely, and like any query-based extract it cannot see rows that have been deleted.
- **c** ❌ Incorrect. A row-count comparison can signal that something changed, but it cannot identify which rows were deleted, and offsetting inserts and deletes can leave the count unchanged while the data drifts.
- **d** ❌ Incorrect. A watermark query can only select rows that still exist in the source. A hard-deleted row simply disappears and is never returned by the filter, so deletions go undetected.

**The concept.** Change data capture reads the source database's transaction log and emits a stream of change events - inserts, updates, and deletes - that a downstream load can replay. It is the standard way to propagate hard deletes incrementally, because query-based extraction can only observe rows that still exist.

**Why this is correct.** The requirement has two parts: incremental (no full reload) and delete-aware. Watermark and date-filter extracts are incremental but blind to deletes, because a deleted row never appears in any SELECT result. Row-count checks detect symptoms, not rows. CDC is the only listed approach that observes the delete operation itself, allowing the pipeline to apply a corresponding delete (or soft-delete flag) in the Lakehouse Delta table.

**How to reason it out**

1. Determine whether the source workload includes hard deletes that must be propagated; if so, query-based watermarking alone is insufficient.
2. Enable log-based change capture on the source database so inserts, updates, and deletes are emitted as ordered change events.
3. Apply the change events to the Lakehouse table, typically with a MERGE that updates, inserts, or deletes by key according to each event's operation type.
4. If CDC cannot be enabled, fall back to periodic full snapshots or soft-delete flags in the source.

> **Exam tip:** Only log-based CDC (or full snapshots) can propagate hard deletes; watermark queries never see rows that no longer exist.

</details>

📖 Learn this topic: [Fabric Loading Patterns: Full, Incremental, and Dimensional Model Loads](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-loading-patterns-incremental-dimensional/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 14

*Ingest and transform data*

**A logistics company streams millions of GPS telemetry events per hour and needs analysts to run low-latency time-series queries over the events - patterns like anomaly detection and time-window aggregations - within seconds of arrival. Which Fabric data store fits this workload best?** Choose one.

- **a.** A Warehouse loaded by a nightly pipeline
- **b.** A semantic model refreshed every hour
- **c.** An Eventhouse with a KQL database
- **d.** A Lakehouse Files section holding one CSV file per event

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Incorrect. A nightly batch into a Warehouse means data is up to 24 hours stale, failing the seconds-level freshness requirement, and T-SQL is not optimized for the time-series query patterns described.
- **b** ❌ Incorrect. A semantic model serves curated BI reporting, not raw high-volume event ingestion, and hourly refresh cannot deliver seconds-level latency.
- **c** ✅ Correct. The Eventhouse is purpose-built for high-volume streaming telemetry: it ingests events with low latency and its KQL engine excels at time-series operations, windowed aggregations, and exploratory queries over recent data.
- **d** ❌ Incorrect. Millions of tiny CSV files create a severe small-file problem with terrible query performance, and file-based storage offers no low-latency query engine for fresh events.

**The concept.** The Eventhouse (housing KQL databases) is Fabric's real-time analytics store, designed for continuous high-throughput ingestion of events and logs with query availability in seconds, using KQL's rich time-series and exploration operators.

**Why this is correct.** The workload signature - massive event volume, time-series semantics, seconds-level query freshness - is exactly the Eventhouse profile. KQL provides native operators for windowing, series analysis, and anomaly detection that the scenario calls for. Batch-loaded Warehouses and hourly semantic models miss the latency requirement by hours, and a pile of per-event CSVs in a Lakehouse is an anti-pattern with no engine to make fresh queries fast.

**How to reason it out**

1. Identify workload traits: streaming ingestion, high event volume, time-series queries, seconds-level latency.
2. Match those traits to the Eventhouse, Fabric's store built for real-time event analytics.
3. Ingest the GPS stream into a KQL database via an eventstream or direct ingestion.
4. Serve analysts with KQL time-series queries; optionally expose the data onward to OneLake for batch consumers.

> **Exam tip:** High-volume telemetry needing seconds-fresh time-series queries is the signature Eventhouse/KQL workload.

</details>

📖 Learn this topic: [Batch Ingestion in Fabric: Data Stores, Shortcuts, Mirroring, and Pipelines](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-batch-ingestion-shortcuts-mirroring/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 15

*Monitor and optimize an analytics solution*

**A data engineering team runs pipelines, Dataflow Gen2 refreshes, notebook jobs, and Spark job definitions across several workspaces in Microsoft Fabric. The team lead wants a single place to review the run history and current status of all of these activities without opening each item individually. Which Fabric surface should the team lead use?** Choose one.

- **a.** The Monitoring hub
- **b.** The Microsoft Fabric Capacity Metrics app
- **c.** The OneLake catalog
- **d.** The workspace lineage view

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. The Monitoring hub is the centralized surface in Fabric that lists historical and in-progress runs for pipelines, Dataflow Gen2 refreshes, notebooks, Spark job definitions, and other items across workspaces, with filtering by status, item type, and time.
- **b** ❌ The Capacity Metrics app reports compute consumption, utilization, and throttling at the capacity level. It shows which items consume capacity units, but it is not a per-run status and history list for operational monitoring.
- **c** ❌ The OneLake catalog helps you discover and govern data items (lakehouses, warehouses, semantic models) across the tenant; it is a discovery surface, not a run-history or job-status view.
- **d** ❌ Lineage view shows the dependency relationships between items in a workspace (for example, which dataflow feeds which semantic model). It does not show run status or run history.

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

**A Fabric pipeline contains eight activities that run sequentially. Last night's run failed at the sixth activity, a Copy activity, after the first five activities completed successfully in about 40 minutes. The failure was caused by a temporary source outage that has since been resolved. What is the most efficient way to complete the pipeline run?** Choose one.

- **a.** Open the failed run and use Rerun from failed activity so execution resumes at the Copy activity
- **b.** Wait for the next scheduled run, because failed runs cannot be resumed
- **c.** Edit the pipeline to delete the first five activities, run it, then restore them
- **d.** Trigger a brand-new run of the entire pipeline from the beginning

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. Rerun from failed activity resumes the run at the activity that failed, skipping the five activities that already succeeded, so you do not repeat 40 minutes of completed work.
- **b** ❌ Failed pipeline runs can be rerun in Fabric, including from the point of failure. Waiting for the next schedule delays the data and does nothing for the missed load.
- **c** ❌ Temporarily mutilating the pipeline definition is error-prone, breaks the audit trail of what actually ran, and risks leaving the pipeline broken. The rerun-from-failed capability exists so you never need to do this.
- **d** ❌ A full rerun works but repeats the five successful activities, wasting roughly 40 minutes of processing and compute. Fabric offers a targeted rerun precisely to avoid this.

**The concept.** Fabric pipeline run history supports two rerun modes: rerunning the whole pipeline, and rerunning from the failed activity, which resumes execution at the point of failure and preserves the results of activities that already succeeded.

**Why this is correct.** Because the first five activities succeeded and the failure cause (a transient source outage) is resolved, resuming at the failed Copy activity completes the run with no repeated work. This is faster, cheaper in capacity consumption, and avoids reprocessing side effects such as re-copying data that earlier activities already landed. A full rerun is wasteful, editing the pipeline is unsafe, and failed runs absolutely can be resumed.

**How to reason it out**

1. Open the pipeline's run history from the Monitoring hub or from the pipeline's Run history view.
2. Select the failed run to view activity-level detail and confirm which activity failed and why.
3. Choose Rerun from failed activity; execution resumes at the Copy activity and continues through the remaining downstream activities.

> **Exam tip:** When a pipeline fails partway through on a transient error, use Rerun from failed activity instead of rerunning the whole pipeline.

</details>

📖 Learn this topic: [Monitor Fabric Items: Monitoring Hub, Refresh History, and Activator Alerts](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-monitoring-ingestion-refresh-alerts/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 17

*Monitor and optimize an analytics solution*

**A data analyst connects to a Lakehouse's SQL analytics endpoint and runs an UPDATE statement against one of the Delta tables. The statement fails with an error indicating the operation is not supported. What is the root cause?** Choose one.

- **a.** UPDATE requires enabling a preview feature in the workspace settings
- **b.** The Delta table is corrupted and must be re-created before updates will work
- **c.** The SQL analytics endpoint of a Lakehouse is read-only for the Lakehouse's Delta tables; data modifications must be made through Spark, pipelines, or dataflows
- **d.** The analyst's account lacks the UPDATE permission and needs a GRANT

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ There is no setting that turns the Lakehouse SQL analytics endpoint into a writable surface for Delta tables; write support via T-SQL on Lakehouse tables is not a toggle.
- **b** ❌ Corruption would produce read failures as well. A clean, queryable table that rejects UPDATE via the endpoint is behaving exactly as designed.
- **c** ✅ Correct. The Lakehouse SQL analytics endpoint exposes Delta tables for T-SQL querying only. INSERT/UPDATE/DELETE against those tables is not supported there — writes go through Spark notebooks, pipelines, or Dataflow Gen2 (or use a Warehouse for T-SQL writes).
- **d** ❌ No GRANT can enable UPDATE on Lakehouse tables through the SQL analytics endpoint, because the limitation is architectural (read-only), not a permission gap. A permission error would also read as a security failure, not an unsupported operation.

**The concept.** In Fabric, a Lakehouse automatically gets a SQL analytics endpoint that provides read-only T-SQL access to its Delta tables (you can create views, functions, and manage SQL security, but not modify table data). Writable T-SQL lives in the Warehouse item.

**Why this is correct.** The unsupported-operation error on UPDATE is the endpoint enforcing its read-only contract. The correct resolutions are to perform the modification with an engine that writes to the Lakehouse — a Spark notebook, a pipeline Copy activity, or a Dataflow Gen2 — or, if the workload fundamentally needs T-SQL DML, to host the data in a Warehouse. Diagnosing this as permissions, corruption, or a missing feature flag leads to dead ends because the behaviour is by design.

**How to reason it out**

1. Recognize the item type: the connection is a Lakehouse SQL analytics endpoint, which is read-only for table data.
2. Choose a write path: Spark notebook (e.g., Delta MERGE/UPDATE), a pipeline, or Dataflow Gen2 to change the data.
3. If the team requires T-SQL DML long-term, evaluate moving the workload to a Warehouse, where INSERT/UPDATE/DELETE are supported.
4. Re-run the read queries on the endpoint to confirm the modified data is visible.

> **Exam tip:** Lakehouse SQL analytics endpoints are read-only — use Spark, pipelines, or dataflows to write, or a Warehouse for T-SQL DML.

</details>

📖 Learn this topic: [Identify and Resolve Fabric Errors: Pipelines, Dataflows, Notebooks, and More](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-troubleshooting-pipeline-dataflow-errors/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 18

*Monitor and optimize an analytics solution*

**A Fabric Lakehouse table receives streaming micro-batches every minute, producing thousands of small Parquet files. Analysts report that Spark SQL queries against the table are getting slower every week. Which command should you run to address the root cause?** Choose one.

- **a.** Run VACUUM on the Delta table to delete the small files
- **b.** Drop and recreate the table's statistics
- **c.** Convert the table from Delta format to CSV to simplify reads
- **d.** Run OPTIMIZE on the Delta table to compact the small files into larger ones

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ VACUUM only removes files that are no longer referenced by the Delta transaction log. The small files here are active data files, so VACUUM would not touch them and would not improve query speed.
- **b** ❌ Statistics help the engine build better query plans, but they do not change the physical file layout. The bottleneck here is the sheer number of small files, which statistics cannot fix.
- **c** ❌ CSV is a row-based text format with no columnar compression, statistics, or transaction log. Converting to CSV would make performance dramatically worse and break Delta features like time travel.
- **d** ✅ Correct. OPTIMIZE performs bin-compaction, rewriting many small files into fewer, larger files (targeting around 1 GB), which reduces file-listing and open overhead and restores scan performance.

**The concept.** Frequent small writes to a Delta table create the 'small-file problem': query engines must list, open, and read thousands of tiny Parquet files, and the per-file overhead dominates the actual data scan.

**Why this is correct.** OPTIMIZE is the Delta Lake maintenance command that compacts small files into larger, right-sized files. In Fabric it can also apply V-Order during the rewrite. VACUUM addresses a different problem (stale, unreferenced files left behind by updates and compactions), statistics only influence query planning, and CSV would remove the columnar and transactional benefits entirely.

**How to reason it out**

1. Identify the symptom: query latency growing over time on a table with frequent small appends.
2. Confirm the cause by checking the file count and average file size of the table.
3. Run OPTIMIZE (manually, on a schedule, or via the Lakehouse table maintenance feature) to compact the files.
4. Follow up with VACUUM later to remove the now-unreferenced old files and reduce storage.

> **Exam tip:** OPTIMIZE fixes the small-file problem by compacting active files; VACUUM only cleans up files the log no longer references.

</details>

📖 Learn this topic: [Optimizing Performance in Fabric: Lakehouse, Spark, Warehouse and Queries](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-optimize-lakehouse-spark-warehouse-performance/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 19

*Monitor and optimize an analytics solution*

**A Dataflow Gen2 loads six tables into a Lakehouse each night. This morning the overall refresh shows Failed, and you need to determine which specific table failed and during which part of the refresh the failure occurred. Where should you look?** Choose one.

- **a.** Open the dataflow's refresh history and drill into the failed refresh to see the per-table and per-activity breakdown
- **b.** Open the Lakehouse SQL analytics endpoint and query each table's row counts
- **c.** Open the workspace lineage view to trace the dataflow's downstream dependencies
- **d.** Check the Capacity Metrics app for the dataflow's compute consumption last night

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. A Dataflow Gen2 refresh history entry expands into per-table (entity) and per-activity detail, showing each table's status, duration, and error message, so you can pinpoint exactly which table and phase failed.
- **b** ❌ Row counts might hint that a table was not loaded, but they give no error message, no failure phase, and no distinction between an empty source and a failed load. The refresh history holds the actual diagnostic detail.
- **c** ❌ Lineage shows which items depend on the dataflow. It contains no run-level or table-level failure information about a specific refresh.
- **d** ❌ The Capacity Metrics app shows how many capacity units the refresh consumed, which helps with performance and throttling analysis — not with identifying which table failed or why.

**The concept.** Dataflow Gen2 refresh history provides drill-down diagnostics: the top-level refresh entry breaks down into tables (entities) and activities, each with its own status, start and end time, duration, and error details.

**Why this is correct.** The question asks for two things: which table failed, and in which part of the refresh. Only the refresh-history drill-down answers both — it lists each table with its individual outcome and separates the work into phases (for example, evaluating the query versus loading to the destination), attaching the error message to the failing step. Querying the Lakehouse gives indirect evidence at best, and the Capacity Metrics app and lineage view answer consumption and dependency questions, not failure diagnostics.

**How to reason it out**

1. Open the dataflow's Refresh history from the workspace or the Monitoring hub.
2. Select the failed refresh entry to expand its detail view.
3. Review the per-table breakdown to find the table marked Failed, then open its activity detail to read the error message and identify the failing phase.
4. Optionally download the refresh log (CSV) for the full record of each activity.

> **Exam tip:** Diagnose Dataflow Gen2 failures by drilling into the failed entry in refresh history, which shows per-table status, phases, and error messages.

</details>

📖 Learn this topic: [Monitor Fabric Items: Monitoring Hub, Refresh History, and Activator Alerts](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-monitoring-ingestion-refresh-alerts/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

## Question 20

*Monitor and optimize an analytics solution*

**Rows streamed into an Eventhouse KQL database table have stopped appearing, and the eventstream shows events being delivered. The engineer suspects ingestion is failing inside the Eventhouse. Which KQL management command directly lists recent ingestion failures with their error details?** Choose one.

- **a.** .show ingestion failures
- **b.** .export ingestion logs
- **c.** SELECT * FROM sys.dm_exec_requests
- **d.** .show tables

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. The .show ingestion failures management command returns recent ingestion failures with details such as the failing database/table, error code, failure kind, and whether the failure was transient or permanent.
- **b** ❌ This is not the diagnostic command for ingestion failures; the direct, purpose-built command is .show ingestion failures.
- **c** ❌ That is a T-SQL dynamic management view for SQL engines. KQL databases are queried and managed with KQL, and ingestion diagnostics come from KQL management commands.
- **d** ❌ .show tables lists the tables in the database and their metadata. It says nothing about why rows failed to ingest.

**The concept.** Eventhouse/KQL databases expose ingestion diagnostics through management (dot) commands. The primary tool for failed ingestion is .show ingestion failures, which reports what failed, when, with which error, and whether the failure kind is transient (retriable) or permanent.

**Why this is correct.** When events are delivered by the eventstream but rows do not land in the table, the failure is inside the ingestion path of the Eventhouse. .show ingestion failures surfaces exactly those errors — for example, a mapping mismatch or a malformed payload — including the failure status that tells you whether retrying can ever succeed. The other options are either metadata listings, the wrong query language for the engine, or a non-solution.

**How to reason it out**

1. Open a KQL queryset against the affected database and run .show ingestion failures.
2. Read the error code, details, and failure kind for the affected table's recent entries.
3. If the failure is permanent (for example, a schema or mapping mismatch), fix the mapping or source shape; if transient, verify the retry succeeded.
4. Confirm recovery by checking new rows arrive in the target table.

> **Exam tip:** Use the KQL management command .show ingestion failures to diagnose why an Eventhouse table is not receiving ingested rows.

</details>

📖 Learn this topic: [Identify and Resolve Fabric Errors: Pipelines, Dataflows, Notebooks, and More](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-troubleshooting-pipeline-dataflow-errors/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

---

[← Back to the DP-700 study guide](README.md)
