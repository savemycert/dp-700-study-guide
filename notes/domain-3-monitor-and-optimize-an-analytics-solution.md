# Domain 3: Monitor and optimize an analytics solution (33%)

This domain asks where you would look when something fails or runs slowly, what the error class implies about the fix, and which lever speeds up each engine: Lakehouse tables, Spark, the Warehouse, pipelines, Eventhouses, and semantic models.

## Monitor Fabric items

- **Monitoring hub** (Monitor in the navigation pane): run history across every workspace you can access, covering pipeline runs, notebook and Spark job runs, and Dataflow Gen2 and semantic model refreshes.
  - Status, start, duration, submitter; filterable. Triage only: open a run for the item's own diagnostics.
  - Many failures at the same moment point to a shared dependency (source, gateway, capacity throttling). Confirm capacity pressure in the **Capacity Metrics app**.
  - Cue: "one place to check last night's jobs across several workspaces" → Monitoring hub.
- **Where to look, per item**:

| Item                            | Primary surface                                       | What it shows                                                                 |
| ------------------------------- | ----------------------------------------------------- | ----------------------------------------------------------------------------- |
| Data pipeline                   | Run details (from the hub or the pipeline)            | Status per activity, input/output JSON, error code, how the run was triggered |
| Dataflow Gen2                   | Refresh history                                       | Status per table and activity, failing phase, scheduled vs on demand          |
| Notebook / Spark job definition | Run details, logs, Spark UI                           | Run status, the notebook as it ran, stage and task timings                    |
| Semantic model                  | Refresh history in model settings                     | Outcome, duration, scheduled vs on demand                                     |
| Eventstream                     | Its editor: data preview, data insights, runtime logs | Throughput and errors per node                                                |
| Eventhouse / KQL database       | System overview, `.show ingestion failures`           | Ingestion health, cache and storage use                                       |
| Mirrored database               | Its replication monitoring view                       | Replication status, rows replicated per table                                 |
| Capacity                        | Capacity Metrics app                                  | Capacity unit use, throttling, usage per item                                 |

- Rule: jobs that start and finish appear in the hub; always-on items such as Eventstreams and mirroring have their own monitoring views; capacity questions go to the Capacity Metrics app.
- **Pipeline ingestion monitoring**:
  - Copy output (rows read/written, throughput, per-stage duration) separates a slow source from a slow sink.
  - A run fails when an activity on the executed path fails with no recovery path; retries may hide transient faults.
  - After a fix, **rerun from the failed activity** instead of rerunning everything.
- **Dataflow Gen2 monitoring**:
  - Phases: queries are **evaluated**, may be **staged**, then **loaded** to the destination.
  - Evaluation failure → query logic or source. Load failure → destination schema, types, or permissions.
  - Refresh settings include failure notifications to the owner.
- **Spark monitoring**:
  - Cell output → exceptions (syntax, missing table, schema mismatch).
  - Driver and executor logs → hangs, dead sessions, lost executors.
  - **Spark UI** → skewed tasks, heavy shuffle, retried stages.
  - Summary: the hub says a run failed; the Spark UI explains why it was slow.
- **Semantic model refresh**:
  - Failures: expired credentials, source schema changes, memory limits, or refreshing before the upstream load finished.
  - Fix for the last: a **semantic model refresh activity** after the load in the same pipeline, not two racing schedules.
  - For Direct Lake models, refresh is a lightweight reframe, so a long refresh is itself a warning sign.
- **Alerts**:
  - Built-in failure emails: semantic model and Dataflow Gen2 refresh settings.
  - Everything else → **Activator** (formerly Data Activator; also called a reflex): a rule tests a condition and acts by email, Teams message, or starting a Fabric item.
  - Proactive failure alerting: in the **Real-Time hub**, choose Fabric **job events**, filter to failed status, and set an action.
  - Rules can also watch data: Eventstream values, KQL results, Power BI visuals.
- **Silent downstream failure** (pipeline OK, dataflow failed, model refreshed over stale data): chain all three steps in one pipeline so a failure stops downstream steps, and add an Activator rule on failed job events.

📖 Full lesson: [Monitor Fabric Items: Monitoring Hub, Refresh History, and Activator Alerts](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-monitoring-ingestion-refresh-alerts/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

## Identify and resolve errors

- **Method**: locate the run → read the deepest error available → classify it → reproduce it at the smallest scope → fix the class → rerun from the failure point and add alerting.
- **Five classes** (fix the class, not the symptom):
  - Authentication: expired credential, missing permission.
  - Connectivity: unreachable source, gateway, firewall.
  - Schema/data: a column is missing, a type will not convert, or rows are malformed.
  - Resource: out of memory, throttling, timeout.
  - Logic: bad expression, wrong path, wrong query.
- **Retries** suit transient classes only (throttling, brief network faults, snapshot isolation conflicts). An expired credential fails on every retry.
- **Pipelines**:
  - Read the failed activity's error. Its **input JSON shows expressions after evaluation**, which exposes bad dynamic paths.
  - Auth → update the connection. On-premises source → check gateway health. Mapping or type error → fix the column mapping or destination schema.
  - A failure in a child notebook or dataflow surfaces on the parent activity; drill into the child run for the real error.
- **Dataflow Gen2**:
  - Find the failing table and phase in refresh history.
  - Evaluation errors: open the query in the editor, where the failing step is flagged.
  - Staging errors are usually resource-related; turning off staging for a query that does not need it is a valid fix.
  - "Works on demand, fails on schedule" → credential or gateway problem in the scheduled context.
  - Error names the destination table → stop debugging query steps; fix the mapping, types, or permission.
- **Notebooks**:
  - Read the traceback from the bottom up.
  - **Driver OOM**: `collect()`, `toPandas()`, or large local objects. Keep the work distributed; do not just enlarge the pool.
  - **Executor OOM / lost executors**: skewed or oversized partitions, or an exploding join. Repartition and fix the skew first; scale nodes only if the workload truly needs it.
  - Session will not start: capacity session limits, a broken environment, or library conflicts (check the driver log).
  - Fails only when run from a pipeline → compare the passed parameters with your interactive defaults.
- **Eventhouse**:
  - `.show ingestion failures` returns table, error code, details, and whether the failure is **permanent** or **transient**.
  - Transient failures are retried by the service. Permanent ones (ingestion mapping mismatch, unparseable types, wrong format, missing ingest permission) need a change.
  - A failing transactional **update policy** also fails the source ingestion, so test the policy's query.
- **Eventstream** (check data preview, data insights, runtime logs):
  - No events at the first node → source credential, connection string, or network. Do not debug transformations yet.
  - Operator failures → the event payload shape changed.
  - Events flow but do not land → **schema mismatch** with the Eventhouse table or mapping, or type conversion into the Lakehouse Delta table.
  - Rising latency → a throughput problem. Simplify in-stream processing or scale.
- **T-SQL**:
  - Writes to the Lakehouse **SQL analytics endpoint** fail by design (read-only). Write through Spark, a pipeline, or a dataflow, or use a Warehouse.
  - Unsupported syntax or data types → rewrite to a supported pattern. Keys exist only as `NOT ENFORCED` metadata.
  - Transaction rolled back under **snapshot isolation** conflict → retry and schedule the conflicting writers apart.
  - Permission errors → grant, workspace role, or item permission.
- **OneLake shortcuts**:
  - Denied for **some users** → internal shortcuts check the caller's permission on the target. Grant access on the target item.
  - Broken for **everyone** → the external connection's credential expired (for example, a rotated storage key), or the target path was moved or deleted. Update the connection or recreate the shortcut.
  - A shortcut holds no data, so errors always involve the target or the credentials.

📖 Full lesson: [Identify and Resolve Fabric Errors: Pipelines, Dataflows, Notebooks, and More](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-troubleshooting-pipeline-dataflow-errors/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

## Optimize performance

- **Lakehouse tables: the small-file problem.** Micro-batches, trickle inserts, and highly parallel writes create many small Parquet files, and every query pays per-file open and metadata costs.

| Technique                                                | Fixes                                                                          |
| -------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `OPTIMIZE` (bin compaction)                              | Too many small files                                                           |
| V-Order (`OPTIMIZE ... VORDER` or a Spark write setting) | Slow reads by Direct Lake and the SQL engines                                  |
| `VACUUM`                                                 | Storage held by unreferenced old files                                         |
| Partitioning                                             | Full scans when filters use a low-cardinality column (e.g. date)               |
| Z-Order (`OPTIMIZE ... ZORDER BY`)                       | Poor file skipping on high-cardinality filter columns                          |
| Liquid clustering                                        | Rigid partitioning; clustering columns can change later without a full rewrite |

- V-Order trades slightly slower writes for much faster reads and stays readable by any Parquet reader.
- Trap: a short `VACUUM` retention saves storage but removes time travel to older versions.
- Trap: partitioning on a high-cardinality column (such as customer ID) recreates the small-file problem.
- Streaming keeps creating small files, so schedule compaction.
- **Spark**:
  - Right-size partitions: too few leaves cores idle; too many adds overhead and small output files. `coalesce` before writing.
  - **Broadcast join** a small table to remove the shuffle. Spark does this automatically below a size threshold; a hint forces it.
  - **Skew** (one task runs far longer than the others): salt the hot key, handle nulls or dominant keys separately, and rely on adaptive query execution to split oversized shuffle partitions.
  - `cache()` / `persist()` only DataFrames that several actions reuse.
  - **Native execution engine**: vectorized native execution over Parquet and Delta that needs no code rewrite; switch it on for the environment or session.
  - Pool choice: starter pool for fast startup; custom pool to size node family, size, and autoscale to the workload.
- **Warehouse**:
  - **Statistics** are created and updated automatically. After a large load, run `UPDATE STATISTICS`; stale statistics produce bad plans.
  - Never `SELECT *`. The storage is columnar, so name only the columns you need.
  - **Result-set caching** answers repeated identical queries from a stored result while the data is unchanged.
  - Use the narrowest fitting data types (`date`, not strings; integer keys; realistic `varchar` lengths).
  - Filter early and aggregate before joins to cut data movement.
- **Pipelines**:
  - Set **ForEach** to parallel and tune its **batch count**. A sequential loop over 50 independent tables is the classic slow design.
  - Copy activity: raise the degree of copy parallelism and intelligent throughput optimization, and use partitioned source reads for large tables.
  - Enable **staging** when the destination's fast bulk-load path requires it.
  - Load incrementally and push filters down to the source query.
- **Eventhouse and Eventstream**:
  - **Caching policy** = how much recent data stays in the hot SSD cache (speed). **Retention policy** = how long data exists at all. Size the hot window to the time range queries actually use.
  - **Materialized views** pay aggregation cost once at ingestion instead of on every dashboard query.
  - **Update policies** parse and enrich data once at ingestion. Partitioning policies help heavy filters on a specific key.
  - Eventstream: filter and route in-stream; drop needless stages.
- **Semantic model storage mode**:

| Mode        | How it reads                               | Trade-off                                          |
| ----------- | ------------------------------------------ | -------------------------------------------------- |
| Import      | In-memory copy                             | Fastest queries; only as fresh as the last refresh |
| DirectQuery | Queries the source on every interaction    | Always current; every click pays source latency    |
| Direct Lake | Loads Delta/Parquet from OneLake on demand | Near-Import speed without a scheduled copy         |

- Data already in OneLake as Delta, with a need for fresh results at scale → **Direct Lake**. Its speed depends on compacted, V-Ordered tables.
- Import freshness complaint on OneLake data → switch to Direct Lake rather than shortening the refresh interval.
- **Symptom → layer**: many small files → compaction and V-Order; high-cardinality filter → Z-Order or liquid clustering; one straggler task → skew; bad Warehouse plan → statistics; sequential table loads → ForEach parallelism.

📖 Full lesson: [Optimizing Performance in Fabric: Lakehouse, Spark, Warehouse and Queries](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-optimize-lakehouse-spark-warehouse-performance/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

[← Back to the study guide](../README.md)
