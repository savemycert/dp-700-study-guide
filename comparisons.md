# DP-700 Commonly Confused Services and Concepts

Side-by-side comparisons of the DP-700 services and ideas that exam questions most often set against each other. Each table ends with the one thing to remember.

- [Domain 1: Implement and manage an analytics solution](#domain-1-implement-and-manage-an-analytics-solution)
- [Domain 2: Ingest and transform data](#domain-2-ingest-and-transform-data)
- [Domain 3: Monitor and optimize an analytics solution](#domain-3-monitor-and-optimize-an-analytics-solution)

## Domain 1: Implement and manage an analytics solution

### Starter pool vs custom Spark pool

|                      | Starter pool                                       | Custom pool                                                             |
| -------------------- | -------------------------------------------------- | ----------------------------------------------------------------------- |
| Session start        | Seconds, because nodes are pre-warmed              | Minutes, because nodes cold-start                                       |
| Node size and family | Fixed by Fabric (medium nodes)                     | You choose both                                                         |
| Scaling              | Managed for you                                    | Autoscale minimum and maximum you set, plus dynamic executor allocation |
| Prerequisite         | Available by default                               | Capacity admin must allow customized workspace pools                    |
| Exam cue             | "fastest session start", "interactive exploration" | "memory-heavy job", "specific node size", "cap nodes to control cost"   |

**Remember:** if a workspace admin cannot create a custom pool, the fix is on the capacity, not in the workspace.

### Git integration vs deployment pipelines

|                             | Git integration                                                         | Deployment pipeline                                                                                 |
| --------------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Question it answers         | Who changed what, and can it be reviewed?                               | How does tested content reach production?                                                           |
| Connects                    | One workspace to one branch and folder in Azure DevOps or GitHub        | One workspace to each stage (2 to 10 stages)                                                        |
| Key actions                 | Commit, Update, branch out, pull request                                | Compare, deploy, deployment rules                                                                   |
| Stage-specific data sources | No                                                                      | Yes, through deployment rules                                                                       |
| Moves data                  | No, item definitions only                                               | No, metadata only                                                                                   |
| Exam cue                    | "history", "roll back", "code review", "engineers overwrite each other" | "promote dev to test to prod", "see differences before release", "production still reads test data" |

**Remember:** the standard setup connects only the development workspace to Git and promotes everything else through the deployment pipeline. Neither tool ever copies table data.

### Admin vs Member vs Contributor vs Viewer

|                                                | Admin                         | Member                          | Contributor                               | Viewer                   |
| ---------------------------------------------- | ----------------------------- | ------------------------------- | ----------------------------------------- | ------------------------ |
| Manage Admins, change or remove the workspace  | Yes                           | No                              | No                                        | No                       |
| Add users in Member role or below, share items | Yes                           | Yes                             | No                                        | No                       |
| Create, edit, run, and delete items            | Yes                           | Yes                             | Yes                                       | No                       |
| Read files through Spark or OneLake            | Yes                           | Yes                             | Yes                                       | No                       |
| Query through the SQL analytics endpoint       | Yes                           | Yes                             | Yes                                       | Yes                      |
| Exam cue                                       | "manage the workspace itself" | "manage membership and sharing" | "build content but must not grant access" | "read-only, through SQL" |

**Remember:** Contributor is the engineer's role because it cannot share. Viewer reads through SQL, where T-SQL security applies, and cannot open the underlying files.

### T-SQL security vs dynamic data masking vs OneLake security

|                               | RLS / CLS / OLS                                       | Dynamic data masking                       | OneLake security roles                        |
| ----------------------------- | ----------------------------------------------------- | ------------------------------------------ | --------------------------------------------- |
| What it limits                | Rows, columns, or whole objects returned by SQL       | How column values display in SQL results   | Which Lakehouse folders and files can be read |
| Enforced by                   | Warehouse and SQL analytics endpoint                  | Warehouse and SQL analytics endpoint       | OneLake, for file-path and Spark access       |
| Protects Spark and file reads | No                                                    | No                                         | Yes                                           |
| Real data still reachable     | No, for the restricted scope                          | Yes, through `UNMASK` or predicate probing | No, for folders outside the role              |
| Exam cue                      | "only their region's rows", "block the salary column" | "hide email values from casual users"      | "Spark users may read only the gold folder"   |

**Remember:** SQL-side controls guard the SQL route only. A user with ReadAll reaches the Delta files directly unless OneLake security scopes the folders.

### Dataflow Gen2 vs data pipeline vs notebook

|                             | Dataflow Gen2                                   | Data pipeline                                                       | Notebook                                 |
| --------------------------- | ----------------------------------------------- | ------------------------------------------------------------------- | ---------------------------------------- |
| Builder                     | Low-code users, Power Query skills              | Data engineer orchestrating work                                    | Pro-code data engineer                   |
| Strength                    | Connector-rich ingestion with visual transforms | Copying at scale and coordinating other items                       | Complex, testable Spark transformations  |
| Transformation depth        | Moderate, in M                                  | Very little beyond column mapping                                   | Unlimited, with PySpark or Spark SQL     |
| Can orchestrate other items | No                                              | Yes                                                                 | Can chain notebooks with `notebookutils` |
| Exam cue                    | "minimal code", "business analysts"             | "orchestrate", "schedule", "copy large volumes", "retry on failure" | "complex logic", "custom code", "Spark"  |

**Remember:** a dataflow cannot branch, loop, or call other items. Anything that needs coordination belongs in a pipeline, which can run both dataflows and notebooks.

### Pipeline parameters vs variables

|                        | Parameter                                                                | Variable                                 |
| ---------------------- | ------------------------------------------------------------------------ | ---------------------------------------- |
| Set by                 | Whoever starts the run (a person, schedule, trigger, or parent pipeline) | Set Variable activity during the run     |
| Changes during the run | No, read-only                                                            | Yes                                      |
| Syntax                 | `@pipeline().parameters.name`                                            | `@variables('name')`                     |
| Exam cue               | "run configuration", "file name from the trigger"                        | "running count", "state updated mid-run" |

**Remember:** inputs supplied when the run starts are parameters. Values the run itself calculates and changes are variables.

## Domain 2: Ingest and transform data

### Lakehouse vs Warehouse vs Eventhouse

|               | Lakehouse                                                    | Warehouse                                                      | Eventhouse                                                     |
| ------------- | ------------------------------------------------------------ | -------------------------------------------------------------- | -------------------------------------------------------------- |
| Best for      | Files plus Delta tables, Spark engineering, medallion layers | Dimensional serving for SQL teams, transactions across tables  | High-volume logs, telemetry, and time-series with fast queries |
| Main language | PySpark / Spark SQL                                          | T-SQL                                                          | KQL                                                            |
| T-SQL writes  | No, the SQL analytics endpoint is read-only                  | Yes, full DML                                                  | Not applicable                                                 |
| Storage       | Delta in OneLake                                             | Delta in OneLake                                               | Own columnar store, can be exposed as Delta in OneLake         |
| Exam cue      | "Spark", "raw files", "semi-structured"                      | "stored procedures that write", "INSERT/UPDATE/MERGE in T-SQL" | "streaming telemetry", "sub-second queries over events"        |

**Remember:** the deciding detail is usually the read-only Lakehouse SQL analytics endpoint. T-SQL writes mean a Warehouse.

### OneLake shortcut vs mirroring vs pipeline copy

|                       | Shortcut                                                               | Mirroring                                                               | Pipeline copy                                    |
| --------------------- | ---------------------------------------------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------ |
| Data movement         | None, a pointer                                                        | Continuous replication into OneLake                                     | Physical copy each run                           |
| Freshness             | Always current                                                         | Near real time                                                          | As of the last run                               |
| Typical sources       | Other Fabric items, ADLS Gen2, Dataverse, other clouds' object storage | Azure SQL Database, Cosmos DB, Snowflake, and other supported databases | The widest connector range                       |
| Shaping on the way in | None                                                                   | None, the replica matches the source                                    | Yes                                              |
| Ongoing effort        | None                                                                   | None after setup                                                        | Schedules, watermarks, failures                  |
| Exam cue              | "already Parquet or Delta", "no copy"                                  | "operational database", "near real time without pipelines"              | "unsupported source", "reshape during ingestion" |

**Remember:** files that are already analytics-ready get a shortcut, supported databases get mirroring, and everything else gets a pipeline copy.

### SCD Type 1 vs SCD Type 2

|                     | Type 1                                          | Type 2                                        |
| ------------------- | ----------------------------------------------- | --------------------------------------------- |
| On attribute change | Overwrite in place                              | Expire the current row, insert a new row      |
| History             | Lost                                            | Kept, with effective dates and a current flag |
| Surrogate key       | Unchanged                                       | New key for each new version                  |
| Old facts report    | The new value                                   | The value true at the time of the fact        |
| Exam cue            | "only the latest value matters", "fix an error" | "region at the time of the sale"              |

**Remember:** Type 2 depends on surrogate keys, because one business key maps to several dimension rows over time.

### Eventstream vs Spark structured streaming vs KQL

|                | Eventstream                                                 | Spark structured streaming                                 | KQL in an Eventhouse                                    |
| -------------- | ----------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------- |
| Interface      | No-code operators                                           | PySpark or Scala code                                      | KQL queries, update policies, materialized views        |
| Strength       | Capture, light transforms, routing                          | Custom logic, joins with historical Delta data, ML scoring | Interactive time-series analytics, dashboards, alerting |
| Typical output | An Eventhouse, a Lakehouse, Activator, or a derived stream  | Lakehouse Delta tables                                     | Eventhouse tables and dashboards                        |
| Exam cue       | "no-code", "drag-and-drop", "route to several destinations" | "custom Python logic", "join with history"                 | "analyze millions of events", "log exploration"         |

**Remember:** they are often combined. An Eventstream ingests and routes, the Eventhouse serves queries, and Spark appears only when custom code is required.

### Native table vs standard shortcut vs Query acceleration

|                                 | Native table                            | Standard OneLake shortcut                      | Shortcut with Query acceleration                                   |
| ------------------------------- | --------------------------------------- | ---------------------------------------------- | ------------------------------------------------------------------ |
| Data copied into the Eventhouse | Yes, ingested                           | No                                             | No                                                                 |
| Query speed                     | Fastest                                 | Slower, files read at query time               | Close to native                                                    |
| Extra cost                      | Ingestion and storage                   | None                                           | Capacity for background indexing and caching                       |
| Data owner                      | The Eventhouse                          | Another engine                                 | Another engine                                                     |
| Exam cue                        | "hot streaming data queried constantly" | "rarely queried reference data, minimize cost" | "query lakehouse data from KQL without copying, near-native speed" |

**Remember:** OneLake availability on a native table is the opposite direction. It exposes Eventhouse data as Delta for other engines.

### Tumbling vs hopping vs sliding vs session windows

|          | Tumbling                  | Hopping                            | Sliding                                | Session                                      |
| -------- | ------------------------- | ---------------------------------- | -------------------------------------- | -------------------------------------------- |
| Size     | Fixed                     | Fixed                              | Fixed                                  | Variable                                     |
| Overlap  | None                      | Yes                                | Yes                                    | None                                         |
| Emits    | At the end of each window | On a fixed hop schedule            | Only when window contents change       | When an inactivity gap closes the window     |
| Exam cue | "total per 5 minutes"     | "last 10 minutes, every 2 minutes" | "more than 3 errors in any 60 seconds" | "group clicks until 5 minutes of inactivity" |

**Remember:** a tumbling window is a hopping window whose hop equals its size, and only session windows have no fixed length.

## Domain 3: Monitor and optimize an analytics solution

### Monitoring hub vs item history vs Spark UI vs Capacity Metrics app

|          | Monitoring hub                                | Item run or refresh history                                     | Spark UI                           | Capacity Metrics app                      |
| -------- | --------------------------------------------- | --------------------------------------------------------------- | ---------------------------------- | ----------------------------------------- |
| Scope    | Job runs across the workspaces you can access | One item                                                        | One Spark application              | The whole capacity                        |
| Answers  | What ran, when, and did it succeed?           | Which activity or table failed, and with what error?            | Why was the Spark job slow?        | Is the capacity saturated or throttling?  |
| Detail   | Status, duration, submitter                   | Activity input/output, per-table phases, scheduled vs on demand | Jobs, stages, tasks, skew, shuffle | Capacity unit use per item                |
| Exam cue | "one place for last night's jobs"             | "refresh history", "rerun from failed activity"                 | "one task runs far longer"         | "many items failed at once", "throttling" |

**Remember:** start in the hub to find the failure, then drill into the item to diagnose it. Continuous items such as Eventstreams are monitored in their own editors.

### Driver out-of-memory vs executor out-of-memory

|                       | Driver OOM                                               | Executor OOM                                         |
| --------------------- | -------------------------------------------------------- | ---------------------------------------------------- |
| Where memory runs out | The single driver node                                   | Worker executors processing partitions               |
| Typical cause         | `collect()`, `toPandas()`, large local objects           | Skewed keys, oversized partitions, an exploding join |
| First fix             | Keep the work distributed: aggregate or write to a table | Repartition and fix the skew                         |
| When to scale nodes   | Rarely the right answer                                  | Only if the workload truly needs more memory         |
| Exam cue              | "notebook fails after collect()"                         | "executors lost during a join"                       |

**Remember:** both are resource errors, but neither is fixed first by a bigger pool.

### OPTIMIZE vs VACUUM

|             | OPTIMIZE                                               | VACUUM                                                          |
| ----------- | ------------------------------------------------------ | --------------------------------------------------------------- |
| Purpose     | Rewrite many small files into fewer large ones         | Delete unreferenced files older than the retention threshold    |
| Improves    | Query speed                                            | Storage use                                                     |
| Options     | V-Order, Z-Order during the rewrite                    | Retention period                                                |
| Side effect | Leaves the old files behind                            | Removes time travel to versions older than the retention period |
| Exam cue    | "thousands of small files", "slow Direct Lake visuals" | "storage keeps growing after compaction"                        |

**Remember:** run OPTIMIZE first and VACUUM after it, and schedule both for tables fed by streaming.

### Partitioning vs Z-Order vs liquid clustering

|                  | Partitioning                  | Z-Order                                        | Liquid clustering                                            |
| ---------------- | ----------------------------- | ---------------------------------------------- | ------------------------------------------------------------ |
| How it works     | Folders per column value      | Co-locates values across files during OPTIMIZE | Engine maintains the layout from declared clustering columns |
| Best column type | Low cardinality, such as date | High cardinality, such as customer ID          | High cardinality or changing query patterns                  |
| Flexibility      | Rigid folder boundaries       | Applied as part of an OPTIMIZE run             | Clustering columns can change without a full rewrite         |
| Exam cue         | "queries filter by date"      | "filter on device ID is slow"                  | "query patterns keep changing"                               |

**Remember:** never partition on a high-cardinality column. That recreates the small-file problem.

### Eventhouse caching policy vs retention policy

|                        | Caching policy                                     | Retention policy                     |
| ---------------------- | -------------------------------------------------- | ------------------------------------ |
| Controls               | How much recent data stays in the hot SSD cache    | How long data exists before deletion |
| Affects                | Query speed                                        | Storage and data availability        |
| Data beyond the window | Still queryable, read from slower storage          | Gone                                 |
| Set it from            | The time range queries and dashboards actually use | Compliance and history needs         |
| Exam cue               | "dashboards over the last week are slow"           | "keep data for two years"            |

**Remember:** caching governs speed, retention governs existence.

### Import vs DirectQuery vs Direct Lake

|                    | Import                              | DirectQuery                            | Direct Lake                                |
| ------------------ | ----------------------------------- | -------------------------------------- | ------------------------------------------ |
| Where data is read | In-memory copy in the model         | The source, on every interaction       | Delta/Parquet in OneLake, loaded on demand |
| Freshness          | As of the last refresh              | Always current                         | Current without a scheduled copy           |
| Query speed        | Fastest                             | Pays source latency on every click     | Close to Import                            |
| Best when          | Small or heavily transformed models | Data cannot be materialized in OneLake | Data already in a Lakehouse or Warehouse   |
| Exam cue           | "small model, refresh is cheap"     | "must always hit the source"           | "fresh results over large OneLake tables"  |

**Remember:** Direct Lake speed depends on the table layout, so compacted, V-Ordered Delta tables are part of the answer.

[← Back to the study guide](README.md)
