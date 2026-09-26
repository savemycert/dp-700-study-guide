# DP-700 Glossary

135 DP-700 terms and services, each in one plain-English sentence.

[#](#) · [A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [J](#j) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [Z](#z)

## #

- **.show ingestion failures**: A KQL management command that lists failed ingestions with error details and whether each is permanent or transient.

## A

- **Activator**: The Fabric engine that watches events or data for conditions and then sends alerts or starts items.
- **Activator rule**: A condition on events or data that triggers an email, a Teams message, or a Fabric item run.
- **Adaptive query execution**: A Spark feature that adjusts the query plan at runtime, such as splitting oversized shuffle partitions.
- **Apache Airflow job**: A Fabric item that runs Python-defined Airflow DAGs on managed infrastructure.
- **arg_max()**: A KQL aggregation that returns the row with the highest value of a column for each group.
- **Audit log**: The record of Fabric user and system operations kept in the unified Microsoft Purview audit log.

## B

- **Bin compaction**: Combining small files into larger ones to reduce per-file overhead during reads.
- **Branch out**: A single action that creates a new Git branch together with a new workspace connected to it.
- **Broadcast join**: A join that sends a small table to every executor to avoid shuffling the large table.

## C

- **Caching policy**: An Eventhouse setting that decides how much recent data stays in the hot SSD cache.
- **Capacity**: The pool of purchased Fabric compute that one or more workspaces draw on.
- **Capacity admin**: The administrator who manages a capacity, including whether workspaces may define their own Spark pools.
- **Capacity Metrics app**: The Microsoft Fabric app that reports capacity use, throttling, and consumption per item.
- **Change Data Capture (CDC)**: Change tracking by the source system that reports each insert, update, and delete.
- **Checkpoint location**: The storage path where a streaming query records its progress and state for recovery.
- **Column-level security (CLS)**: Column-scoped `GRANT` permissions that limit which columns a user can select.
- **Commit**: The source control action that pushes workspace changes into the connected branch.
- **Conformed dimension**: A dimension shared by several fact tables so their results can be compared.
- **Control table**: A table that stores load state, such as the last watermark value per source.
- **Copy activity**: The pipeline activity that moves data between a source and a destination at scale.
- **Copy job**: A Fabric item that packages common full and incremental copy patterns without building a pipeline.
- **Custom pool**: A Spark pool you define with a chosen node family, node size, and autoscale range.

## D

- **Dacpac**: The compiled model of a database schema produced by building a SQL database project.
- **Data gateway**: Software that lets Fabric reach data sources on a private or on-premises network.
- **Data insights (Eventstream)**: The per-node metrics in an Eventstream that show incoming and outgoing events.
- **Data pipeline**: A Fabric item that copies data and orchestrates activities with control flow, dependencies, and retries.
- **Data skew**: An uneven distribution of rows across keys that leaves a few tasks doing most of the work.
- **Dataflow Gen2**: A Fabric item that runs Power Query transformations and writes the results to an output destination.
- **Delta table**: A table stored as Parquet files plus a transaction log that supports updates and time travel.
- **Denormalization**: Joining normalized tables into wider tables so analytical queries need fewer joins.
- **Deployment pipeline**: A Fabric tool that promotes item definitions between workspaces assigned to ordered stages.
- **Deployment rule**: A setting on an item in a target stage that swaps its data source, parameter value, or default Lakehouse on each deployment.
- **Derived stream**: The named output of an Eventstream transformation chain that other consumers can use.
- **Dimension table**: A table of descriptive attributes, such as customer or product details, used to filter and group facts.
- **Direct Lake**: A semantic model storage mode that loads Delta data from OneLake on demand without a scheduled import.
- **Domain**: A tenant-level grouping of workspaces by business area, used for federated governance.
- **Domain contributor**: A user a domain admin allows to assign workspaces to that domain.
- **Driver**: The Spark process that plans the work and collects results for a notebook or job.
- **Dynamic data masking**: A column setting that obfuscates query results for users who lack the `UNMASK` permission.

## E

- **Endorsement**: A trust signal on an item, set as Promoted, Certified, or Master data.
- **Environment**: A Fabric item that bundles a Spark runtime version, libraries, Spark properties, and resources for notebooks and Spark jobs.
- **Event-based trigger**: A pipeline trigger that starts a run when a matching event, such as a file arriving, occurs.
- **Eventhouse**: A Fabric item that holds KQL databases for high-volume event and time-series data.
- **Eventstream**: A Fabric item that captures events, applies no-code transformations, and routes them to destinations.
- **Executor**: A Spark worker process that runs tasks on partitions of the data.
- **Exit value**: The string a notebook returns with `notebookutils.notebook.exit()` for the calling pipeline to read.

## F

- **Fact table**: A table of numeric measurements, such as amounts or quantities, at a declared grain.
- **ForEach activity**: A pipeline activity that runs a set of inner activities once per item in a collection.
- **Full load**: A load that rewrites the entire target table on every run.

## G

- **Git integration**: The feature that syncs a workspace's item definitions with one branch and folder in Azure DevOps or GitHub.
- **Grain**: The exact meaning of one row in a fact table.

## H

- **High concurrency mode**: A setting that lets one user's compatible notebooks, and pipeline notebook activities, share a single Spark session.
- **Hopping window**: A fixed-size window that advances by a hop smaller than its size, so windows overlap.

## I

- **Idempotent load**: A load that gives the same result no matter how many times the same data is applied.
- **Incremental load**: A load that processes only the rows created or changed since the previous run.
- **Inferred member**: A placeholder dimension row created from a business key so an early-arriving fact can load.
- **Ingestion mapping**: The definition of how fields in incoming data map to columns in a KQL table.

## J

- **Job events**: Fabric events that report when runs of items such as pipelines or notebooks succeed or fail.

## L

- **Lakehouse**: A Fabric item that stores files and Delta tables in OneLake and is processed mainly with Spark.
- **Liquid clustering**: A Delta layout method that maintains clustering on declared columns without fixed partition folders.
- **Lookback window**: A batch technique that reprocesses the last few days of data each run so late rows are reconciled.
- **Lookup activity**: A pipeline activity that returns rows or configuration values for later activities to use.

## M

- **Materialized view**: A KQL object that keeps an aggregation continuously up to date.
- **Medallion architecture**: A layered design that moves data from raw bronze to cleaned silver to business-ready gold.
- **MERGE**: A single atomic statement that inserts, updates, or deletes target rows based on matches with source rows.
- **Mirroring**: Continuous replication of a supported operational database into OneLake as read-only Delta tables.
- **Monitoring hub**: The Fabric page that lists job runs across the workspaces a user can access.

## N

- **Native execution engine**: A Fabric Spark feature that runs operators as vectorized native code over Parquet and Delta.
- **Native table**: A table whose data is ingested into and stored by the Eventhouse itself.
- **NOT ENFORCED**: The keyword that marks Warehouse primary and foreign keys as metadata the engine does not check.
- **notebookutils.notebook.runMultiple**: A function that runs several notebooks, optionally with dependencies, inside one Spark session.

## O

- **Object-level security (OLS)**: Permissions granted or denied on whole tables, views, schemas, procedures, or functions.
- **On-demand refresh**: A refresh started manually or by another process rather than by the item's schedule.
- **OneLake**: The single data lake per tenant that stores the data of every Fabric item in Delta Parquet format.
- **OneLake availability**: An Eventhouse table setting that exposes its data as Delta in OneLake for other engines.
- **OneLake security role**: A role that grants read access to specific folders in a Lakehouse for file-path and Spark access.
- **OneLake shortcut**: A pointer that makes data stored elsewhere appear inside a Fabric item without copying it.
- **OPTIMIZE**: The Delta command that compacts many small files into fewer, larger ones.
- **Output destination**: The Lakehouse, Warehouse, or other store where a Dataflow Gen2 query writes its results.
- **Output mode**: The rule (append, complete, or update) for which rows a streaming query writes each batch.

## P

- **Parameters cell**: The notebook cell whose default values are overridden by base parameters passed from a pipeline.
- **Partitioning**: Splitting a table into folders by a column value so queries can skip folders that do not match.
- **Permanent ingestion failure**: An ingestion error that will repeat until the data or configuration is changed.
- **Pipeline parameter**: A read-only value supplied to a pipeline run by its caller.
- **Pipeline variable**: A value a pipeline can change during a run with the Set Variable activity.

## Q

- **Query acceleration**: An Eventhouse option that indexes and caches OneLake shortcut data for faster queries.

## R

- **ReadAll**: An item permission that lets a user read an item's underlying files through OneLake and Spark.
- **ReadData**: An item permission that lets a user read all tables of a Lakehouse or Warehouse through SQL.
- **Real-Time hub**: The Fabric page that lists streaming sources and Fabric events that rules and streams can use.
- **Refresh history**: The record of each Dataflow Gen2 or semantic model refresh with its type, duration, and outcome.
- **Rerun from failed activity**: A pipeline option that restarts a run at the failed activity instead of from the beginning.
- **Result-set caching**: A Warehouse feature that returns a stored result when an identical query runs again on unchanged data.
- **Retention policy**: An Eventhouse setting that decides how long data is kept before deletion.
- **Retry policy**: Activity settings for retry count, retry interval, and timeout that absorb transient failures.
- **Row-level security (RLS)**: A T-SQL security policy that filters which rows each user's queries return.
- **Run details**: The per-run view of a pipeline or Spark job with status, logs, and error information.
- **Runtime logs (Eventstream)**: The logs in an Eventstream editor that record errors at sources, operators, and destinations.

## S

- **Salting**: Adding a random component to a skewed join key to spread its rows across more partitions.
- **SCD Type 1**: Handling a change by overwriting the attribute, which keeps no history.
- **SCD Type 2**: Handling a change by closing the current row and adding a replacement row with its own surrogate key.
- **Sensitivity label**: A Microsoft Purview classification applied to an item that follows its data downstream and into exports.
- **Session window**: A variable-length window that groups events until an inactivity gap ends it.
- **Shuffle**: The movement of data between executors that wide operations such as joins and aggregations require.
- **Sliding window**: A fixed-size window that produces output only when an event enters or leaves it.
- **Slowly changing dimension (SCD)**: A rule for how a dimension handles attribute changes over time.
- **Small-file problem**: Slow queries caused by a table being spread over many tiny Parquet files.
- **Snapshot isolation**: The Warehouse transaction model in which conflicting concurrent writes can cause one transaction to roll back.
- **Spark structured streaming**: The Spark engine that processes a live source as an unbounded table in micro-batches.
- **Spark UI**: The standard Spark web interface for inspecting jobs, stages, and tasks of an application.
- **SQL analytics endpoint**: The read-only T-SQL interface created automatically for a Lakehouse.
- **SQL database project**: A set of `.sql` files that describe a Warehouse schema and build into a deployable package.
- **SqlPackage**: The tool that compares a dacpac with a target database and applies the needed schema changes.
- **Staging (Dataflow Gen2)**: An optional intermediate step where a dataflow holds query results before loading them to the destination.
- **Star schema**: A dimensional model with a central fact table joined to surrounding dimension tables.
- **Starter pool**: A Fabric-managed Spark pool of pre-warmed medium nodes that starts sessions in seconds.
- **Statistics**: Data distribution information the Warehouse optimizer uses to estimate row counts and choose plans.
- **Surrogate key**: A generated integer key that identifies a dimension row independently of the source key.

## T

- **Tenant admin**: The administrator who enables or disables Fabric features for the whole organization and creates domains.
- **Throttling**: Delaying or rejecting work when a capacity has used more compute than it can supply.
- **Time travel**: Querying an earlier version of a Delta table using files kept from previous versions.
- **Transient ingestion failure**: A temporary ingestion error that the service retries automatically.
- **Tumbling window**: A fixed-size, non-overlapping time window in which each event belongs to exactly one window.

## U

- **Update**: The source control action that pulls changes from the connected branch into the workspace.
- **Update policy**: A KQL rule that transforms newly ingested rows and writes them to another table.
- **Upsert**: An operation that updates rows that already exist and inserts rows that do not.

## V

- **V-Order**: A Fabric write-time Parquet optimization that sorts and compresses data for faster reads by Power BI and SQL engines.
- **VACUUM**: The Delta command that deletes unreferenced files older than the retention threshold.

## W

- **Warehouse**: A Fabric item that supports full T-SQL reads, writes, and multi-table transactions over Delta tables.
- **Watermark (streaming)**: The limit on how long a streaming query waits for late events before finalizing a window.
- **Watermark column**: A steadily increasing column, such as a last-modified time, used to find rows added since the last load.
- **Workspace**: The Fabric container where a team creates and shares items such as Lakehouses, Warehouses, notebooks, and pipelines.
- **Workspace retention**: The period during which a deleted workspace and its OneLake data can still be restored by an admin.
- **Workspace role**: One of four access levels (Admin, Member, Contributor, Viewer) granted on a whole workspace.

## Z

- **Z-Order**: A clustering option in OPTIMIZE that co-locates related values to improve file skipping.

[← Back to the study guide](README.md)
