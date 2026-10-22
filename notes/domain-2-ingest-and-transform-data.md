# Domain 2: Ingest and transform data (33%)

Ingestion questions are chains of choices: which load pattern, which store, whether data should move at all, which tool transforms it, and how to deal with duplicates, gaps, and late rows. The streaming half adds engine choice, Eventhouse storage options, and windowing.

## Design and implement loading patterns

- **Full vs incremental**:

| Factor                  | Full load                                                   | Incremental load                   |
| ----------------------- | ----------------------------------------------------------- | ---------------------------------- |
| Data volume             | Small or medium                                             | Large, still growing               |
| Change detection needed | No                                                          | Yes (watermark column or CDC)      |
| Cost per run            | Grows with table size                                       | Grows with changed rows            |
| Source deletes          | Covered, since the target is rebuilt                        | Need CDC or a soft-delete flag     |
| Complexity              | Low, idempotent                                             | State, merge logic, recovery path  |
| Typical use             | Lookup tables, small dimensions, rebuilding after a failure | Facts and big transactional tables |

- Most solutions mix both and keep a full-reload path for recovery.
- **Watermark (high-water-mark) load**: read the stored watermark → extract rows above it → load them → save the new maximum.
  - In a pipeline: a **Lookup** reads the control table, the **Copy** source query filters on the watermark, then a Stored procedure or Notebook activity updates the control table.
  - Trap: take the new watermark from the `MAX(modified_at)` of the rows you extracted, not the current time, or rows committed in between are lost.
  - Trap: a plain watermark never sees hard deletes. "Deleted rows must be reflected" → CDC, soft-delete flags, or a full reconciliation.
- **Change Data Capture**: the source's log yields insert, update, and delete events, so deletes and intermediate changes are captured. Seen in mirroring, CDC-enabled pipeline sources, and the Delta change data feed.
- **Delta `MERGE`**: an atomic upsert keyed on the business key.
  - Clauses: a matched row flagged as deleted → `DELETE`; any other match → `UPDATE`; no match → `INSERT`.
  - Trap: `MERGE` errors when several source rows match one target row. Deduplicate the change set to the latest row per key first. Cue: "the merge fails when an order is updated twice".
- **Preparing for a dimensional model** (star schema, built silver → gold):
  - Fact = numeric measures ("how much"). Dimension = descriptive attributes ("who, what, where, when").
  - **Declare the grain** first, split denormalized extracts into fact + dimensions, **conform** shared dimensions, and generate a **date dimension**.
  - Gold lives in Lakehouse or Warehouse tables, typically with a Direct Lake semantic model on top.
- **Surrogate keys**: generated integer keys that facts join on. They are needed when source keys collide across systems, when business keys change or are reused, and for SCD Type 2. Generate them with T-SQL in a Warehouse or `row_number()` in Spark.
- **Slowly changing dimensions**:
  - **Type 1**: overwrite in place; history lost. Cue: "only the latest value matters", error corrections.
  - **Type 2**: close the current row (end date, current flag off) and add a replacement row carrying a fresh surrogate key. Cue: "region **at the time of the sale**".
  - Type 2 in Delta: a `MERGE` that expires changed current rows, plus an insert of their replacements.
- **Load order**: dimensions first, then facts, which look up the current surrogate key.
- **Late-arriving dimension member** (a fact arrives before its dimension row):
  - **Inferred member**: placeholder row with only the business key, filled in later by a Type 1 update. The usual answer.
  - Quarantine and retry (measures understated meanwhile), or map to a permanent Unknown row (never reattributed without repair).
  - Warehouse foreign keys are `NOT ENFORCED` metadata and Lakehouse tables have none, so the loading logic enforces referential integrity.
- **Streaming load pattern**: **append-only**. An Eventstream lands raw events in bronze (Eventhouse or Lakehouse). Silver (Spark structured streaming or KQL update policies) validates, deduplicates, and appends. Updates return only at gold aggregation.
  - Offsets in the stream replace watermark bookkeeping.
  - Trap: any option that updates or reloads the landing table for continuously arriving data is wrong.

📖 Full lesson: [Fabric Loading Patterns: Full, Incremental, and Dimensional Model Loads](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-loading-patterns-incremental-dimensional/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

## Ingest and transform batch data

- **Choose the store**:

| Store                     | Pick it for                                                            | Language            | Writes                                         |
| ------------------------- | ---------------------------------------------------------------------- | ------------------- | ---------------------------------------------- |
| Lakehouse                 | Files plus Delta tables, Spark, medallion layers, semi-structured data | PySpark / Spark SQL | Spark; the SQL analytics endpoint is read-only |
| Warehouse                 | Dimensional serving for SQL teams, transactions across tables          | T-SQL               | Full T-SQL DML                                 |
| Eventhouse (KQL database) | High-volume logs, telemetry, time-series                               | KQL                 | Streaming and batch ingestion                  |
| Semantic model            | BI serving (Direct Lake over OneLake)                                  | DAX                 | Not an ingestion target                        |

- Trap: "T-SQL `INSERT` / `UPDATE` / `MERGE`" or "stored procedures that write" → **Warehouse**. The Lakehouse SQL analytics endpoint only reads.
- **Choose the transform tool**:
  - "Citizen developers", "least code", Power Query skills → **Dataflow Gen2**.
  - Large volumes, complex logic, reusable code, data scientists → **notebook** (usually the most capacity-efficient at scale).
  - "Team knows T-SQL", stored procedures inside the Warehouse → **T-SQL**.
  - Parse or shape events in an Eventhouse, including at ingestion with update policies → **KQL**.
  - A pipeline moves and orchestrates; it is not a transformation engine.
- **OneLake shortcuts** are pointers with **no copy** that always read the source's current state:
  - **Internal**: other Fabric items (Lakehouse, Warehouse, mirrored database, KQL database), including across workspaces.
  - **External**: ADLS Gen2, other cloud object stores, Dataverse. Caching can reduce repeated cross-cloud reads.
  - A shortcut under `Tables` must point at Delta data to appear as a table. Under `Files`, any format works.
  - Security is checked at the target (caller's permission for internal, connection credentials for external). Deleting a shortcut removes only the pointer.
- **Mirroring**: an initial snapshot, then continuous replication of a supported operational database (Azure SQL Database, Azure Cosmos DB, Snowflake, among others) into OneLake as Delta tables.
  - The replica is **read-only**: query its SQL analytics endpoint, shortcut it into a Lakehouse, or build Direct Lake models on it.
  - Replaces watermark-and-merge pipelines for supported sources. Wrong tool for file stores or heavy reshaping on the way in.
- **Shortcut vs mirror vs copy**:
  - Analytics-ready files or tables already in reachable storage → **shortcut**.
  - Operational database, "near real time", "no pipelines", "minimal effort" → **mirroring**.
  - Unsupported source, or you need shaping, isolation, or history at ingestion → **pipeline copy**.
- **Pipeline ingestion**:
  - Land in `Files` for raw fidelity (any format) or in `Tables` for immediately queryable Delta.
  - A watermark-filtered source query makes Copy incremental. The **Copy job** item packages full and incremental copy patterns without building a pipeline.
  - "Copy 200 tables nightly, then transform" → metadata-driven ForEach + parameterized Copy, followed by notebook or stored procedure activities.
- **Same operation in three languages**:

| Task               | PySpark           | T-SQL                 | KQL                |
| ------------------ | ----------------- | --------------------- | ------------------ |
| Aggregate          | `groupBy().agg()` | `GROUP BY`            | `summarize ... by` |
| Join / denormalize | `join()`          | `JOIN`                | `lookup` / `join`  |
| Distinct count     | `countDistinct()` | `COUNT(DISTINCT ...)` | `dcount()`         |

- Writing a Lakehouse table happens in Spark. T-SQL writes belong in a Warehouse.
- **Data quality (a silver-layer job)**:
  - Exact duplicates: `dropDuplicates()` in PySpark, `distinct` in KQL.
  - Latest row per key: number rows per key newest first with `ROW_NUMBER()` and keep row 1; in KQL use `summarize arg_max(<time column>, *) by <key>`.
  - Prevent duplicates at the source of the problem with an idempotent `MERGE` on the business key.
  - Missing values: first decide what a null means, then fill (`fillna`, `COALESCE`, `coalesce()`), drop on key columns (`dropna`), or quarantine to an errors table. Use explicit Unknown members so inner joins do not silently drop rows.
  - Late-arriving rows: a **lookback window** re-extracts the last N days and merges them. Late facts that reference unseen dimension members get inferred members. All of these patterns assume an idempotent load.

📖 Full lesson: [Batch Ingestion in Fabric: Data Stores, Shortcuts, Mirroring, and Pipelines](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-batch-ingestion-shortcuts-mirroring/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

## Ingest and transform streaming data

- **Choose the engine**:

| Engine                       | Pick it for                                                                      | Interface                                              | Lands in                                                                      |
| ---------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------ | ----------------------------------------------------------------------------- |
| Eventstream                  | No-code capture, light transforms, routing                                       | Drag-and-drop operators                                | An Eventhouse, a Lakehouse, Activator, a custom endpoint, or a derived stream |
| Spark structured streaming   | Custom logic, joins with historical Delta data, ML scoring, medallion refinement | PySpark / Scala in notebooks or Spark job definitions  | Lakehouse Delta tables                                                        |
| KQL (Real-Time Intelligence) | Interactive time-series and log analytics, dashboards, alerting                  | Querysets, plus update policies and materialized views | Eventhouse tables feeding dashboards and Activator                            |

- **Eventstream**:
  - Sources: Azure Event Hubs, Azure IoT Hub, Kafka-compatible endpoints, database CDC feeds, Fabric workspace and job events, sample data, custom endpoint.
  - Operators: Filter, Manage fields, Aggregate, Group by (where windows are configured), Union, Expand (flattens arrays), Join (two streams within a time window).
  - **Derived stream**: the named output of a transformation chain that others can subscribe to. One raw feed can fan out without re-ingesting.
- **Eventhouse storage choices**:

| Option                           | Data copied?  | Query speed                       | Use when                                        |
| -------------------------------- | ------------- | --------------------------------- | ----------------------------------------------- |
| Native table                     | Yes, ingested | Fastest (indexed, hot cache)      | Stream-born data queried constantly             |
| Standard OneLake shortcut        | No            | Slower; reads files at query time | Rarely queried data owned by another engine     |
| Shortcut with Query acceleration | No            | Close to native                   | Frequently queried data owned by another engine |

- Query acceleration indexes and caches shortcut data in the background. The cost is extra capacity use and a short indexing delay before new source data is queryable.
- **OneLake availability** on a native table goes the other way: it exposes Eventhouse data as Delta so Spark, SQL, and Power BI can read it.
- **Spark structured streaming**: `readStream` → transform → `writeStream`, run as micro-batches.
  - `checkpointLocation` stores progress and state for fault-tolerant restarts. A streaming write without one is the classic wrong answer.
  - `withWatermark()` limits how long Spark waits for late events so windows can close and old state can be dropped.
  - Output modes: **append** (new finalized rows; the default), **complete** (rewrites the whole aggregate; aggregations only), **update** (changed rows only).
- **KQL processing**:
  - `summarize ... by bin(Timestamp, 5m)` gives fixed-interval buckets over stored data.
  - `make-series` with `series_*` functions, such as `series_decompose_anomalies()`, handles time series and anomaly detection.
  - **Update policy**: runs a function when data is ingested into a source table and writes the result to a target table (for example, parsing raw JSON into typed columns).
  - **Materialized view**: keeps an aggregate or latest-per-key result up to date for dashboards.
  - Cue: "sub-second queries over millions of events" → Real-Time Intelligence, not Spark.
- **Windowing functions**:

| Window   | Size     | Overlap                              | Each event is in | Example requirement                  |
| -------- | -------- | ------------------------------------ | ---------------- | ------------------------------------ |
| Tumbling | Fixed    | None                                 | One window       | Count per 5 minutes                  |
| Hopping  | Fixed    | Yes, advances by a hop               | Possibly several | Last 10 minutes, every 2 minutes     |
| Sliding  | Fixed    | Yes, emits only when contents change | Possibly several | More than 3 errors in any 60 seconds |
| Session  | Variable | None                                 | One window       | Clicks until 5 minutes of inactivity |

- A tumbling window is a hopping window whose hop equals its size.
- Where to configure windows: the Eventstream **Group by** operator (all four, plus snapshot windows for events with the same timestamp); Spark `window()` and `session_window()` with `withWatermark`; KQL `bin()` for tumbling-style buckets and `row_window_session()` for sessions.

📖 Full lesson: [Streaming Data in Fabric: Eventstreams, Spark, and Real-Time Intelligence](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-streaming-eventstreams-real-time-intelligence/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)

[← Back to the study guide](../README.md)
