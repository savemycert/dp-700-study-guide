# DP-700 Study Guide: Microsoft Certified: Fabric Data Engineer Associate

A free, open study guide for the **Microsoft Certified: Fabric Data Engineer Associate (DP-700)** exam: revision notes for every domain, side-by-side comparisons of commonly confused services, a glossary, 20 worked sample questions, and the official syllabus as a checklist with a full lesson for every topic.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/fabric-data-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/fabric-data-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide) are a one-time paid upgrade.

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [What is in this repo](#what-is-in-this-repo)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Implement and manage an analytics solution](#domain-1-implement-and-manage-an-analytics-solution)
  - [Domain 2: Ingest and transform data](#domain-2-ingest-and-transform-data)
  - [Domain 3: Monitor and optimize an analytics solution](#domain-3-monitor-and-optimize-an-analytics-solution)
- [How to study for DP-700](#how-to-study-for-dp-700)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | DP-700 |
| Level | Associate |
| Questions | 40–60 |
| Time limit | 100 min |
| Passing score | 700 / 1000 |
| Format | Multiple choice & more |
| Exam fee | $165 (US; varies by country) |
| Valid for | 1 year (free renewal) |

Exam details change. Always confirm them in the official [Microsoft DP-700 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-700) from Microsoft Learn.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Implement and manage an analytics solution](#domain-1-implement-and-manage-an-analytics-solution) | 34% | 4 |
| 2 | [Ingest and transform data](#domain-2-ingest-and-transform-data) | 33% | 3 |
| 3 | [Monitor and optimize an analytics solution](#domain-3-monitor-and-optimize-an-analytics-solution) | 33% | 3 |

That is 3 domains and 10 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

Microsoft publishes each weight as a range (for example 30–35%). The figures here fall within those ranges, adjusted to add up to 100%.

## What is in this repo

| File | What it gives you |
|---|---|
| [Domain 1 notes](notes/domain-1-implement-and-manage-an-analytics-solution.md) | Implement and manage an analytics solution: condensed revision notes per topic |
| [Domain 2 notes](notes/domain-2-ingest-and-transform-data.md) | Ingest and transform data: condensed revision notes per topic |
| [Domain 3 notes](notes/domain-3-monitor-and-optimize-an-analytics-solution.md) | Monitor and optimize an analytics solution: condensed revision notes per topic |
| [Commonly confused services](comparisons.md) | Side-by-side tables of the services questions set against each other |
| [Glossary](glossary.md) | Every in-scope term and service in one sentence |
| [Sample questions](sample-questions.md) | 20 worked questions with answers and reasoning |
| [Exam-day guide](exam-day-guide.md) | Booking, testing options, scoring, results and retakes |

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Implement and manage an analytics solution

**Weight: 34%.** Fabric workspace configuration, lifecycle management, security and governance, and process orchestration.

📝 Revision notes: [Domain 1: Implement and manage an analytics solution](notes/domain-1-implement-and-manage-an-analytics-solution.md)

- [ ] **Configure Microsoft Fabric workspace settings**
  <br>Configuring Spark workspace settings; configuring domain workspace settings; configuring OneLake workspace settings; configuring Apache Airflow workspace settings.
  - 📖 Lesson: [Configure Microsoft Fabric Workspace Settings: Spark, Domains, OneLake, Airflow](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-workspace-settings-spark-onelake/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)
  - Must know: Fabric admins control tenant features and create domains; capacity admins decide whether workspaces may create custom pools; workspace admins configure Spark, OneLake and Airflow settings within those guardrails.
  - Must know: Starter pools use fixed medium, pre-warmed nodes and start in seconds; custom pools let you pick node size, autoscale and single-node, but take about three minutes to start.
- [ ] **Implement lifecycle management in Fabric**
  <br>Configuring version control; implementing database projects; creating and configuring deployment pipelines.
  - 📖 Lesson: [Fabric Lifecycle Management: Git Integration and Deployment Pipelines](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-lifecycle-deployment-pipelines-git/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)
  - Must know: Git integration = source control for item definitions; deployment pipelines = staged promotion between workspaces — neither one ever moves data.
  - Must know: Only the development workspace is Git-connected; test and production receive content exclusively through the deployment pipeline.
- [ ] **Configure security and governance**
  <br>Implementing workspace-level and item-level access controls; implementing row-level, column-level, object-level, and folder/file-level access controls; implementing dynamic data masking; applying sensitivity labels to items; endorsing items; implementing and using Microsoft Fabric audit logs; configuring and implementing OneLake security.
  - 📖 Lesson: [Fabric Security and Governance: Workspace Roles, RLS, and OneLake Access](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-security-governance-access-controls/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)
  - Must know: Fabric security stacks three layers: workspace roles (what you can do), item permissions (which items), and data-level security (which rows, columns, and files).
  - Must know: Only Admins manage workspace settings, Git connection and other Admins; Members add people, share and edit OneLake security roles; Contributors build but cannot manage access; Viewers read through SQL, and through OneLake only via a OneLake security role.
- [ ] **Orchestrate processes**
  <br>Choosing between Dataflow Gen2, a pipeline, and a notebook; designing and implementing schedules and event-based triggers; implementing orchestration patterns with notebooks and pipelines, including parameters and dynamic expressions.
  - 📖 Lesson: [Fabric Orchestration: Dataflow Gen2 vs Pipeline vs Notebook, and Triggers](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-orchestration-dataflow-pipeline-notebook/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)
  - Must know: Dataflow Gen2 = low-code Power Query transforms with rich connectors; pipeline = control flow, Copy activity, and orchestration; notebook = code-first Spark. They compose: pipelines invoke both.
  - Must know: A pipeline's control flow comes from activities (ForEach, If Condition, Switch, Until, Lookup, Get Metadata, Invoke pipeline, Fail) joined by Upon success, failure, completion and skip conditions.

### Domain 2: Ingest and transform data

**Weight: 33%.** Loading patterns, batch ingestion and transformation, and streaming data processing.

📝 Revision notes: [Domain 2: Ingest and transform data](notes/domain-2-ingest-and-transform-data.md)

- [ ] **Design and implement loading patterns**
  <br>Designing and implementing full and incremental data loads; preparing data for loading into a dimensional model; designing and implementing a loading pattern for streaming data.
  - 📖 Lesson: [Fabric Loading Patterns: Full, Incremental, and Dimensional Model Loads](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-loading-patterns-incremental-dimensional/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)
  - Must know: Full loads replace the target every run — simple and idempotent, right for small or change-opaque sources; incremental loads process only changed rows and are mandatory at scale.
  - Must know: A watermark load filters between the old watermark and a new upper bound read from the source before the copy, and saves that bound only on the copy's success path — never the clock, never the last row written.
- [ ] **Ingest and transform batch data**
  <br>Choosing an appropriate data store; choosing between Dataflows Gen2, notebooks, KQL, and T-SQL for data transformation; creating and managing OneLake shortcuts; implementing mirroring; ingesting data by using pipelines; transforming data by using PySpark, SQL, and KQL; denormalizing data; grouping and aggregating data; handling duplicate, missing, and late-arriving data.
  - 📖 Lesson: [Batch Ingestion in Fabric: Data Stores, Shortcuts, Mirroring, and Pipelines](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-batch-ingestion-shortcuts-mirroring/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)
  - Must know: Store choice is workload plus language: Lakehouse for Spark and files, Warehouse for full T-SQL DML and multi-table transactions, Eventhouse for telemetry queried with KQL, semantic model as the BI layer — and the Lakehouse SQL analytics endpoint is read-only. A Warehouse can read Lakehouse and mirrored tables by three-part name and INSERT ... SELECT the result into its own tables, but cannot modify them.
  - Must know: Tool choice follows persona and scale: Dataflows Gen2 for low-code Power Query users, notebooks for large or complex code-first transforms, T-SQL for Warehouse-centric SQL teams, KQL for shaping event data in an Eventhouse.
- [ ] **Ingest and transform streaming data**
  <br>Choosing an appropriate streaming engine; choosing between native tables and OneLake shortcuts in Real-Time Intelligence, and between Query acceleration for OneLake shortcuts and standard OneLake shortcuts; processing data by using Eventstreams, Spark structured streaming, and KQL; creating windowing functions.
  - 📖 Lesson: [Streaming Data in Fabric: Eventstreams, Spark, and Real-Time Intelligence](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-streaming-eventstreams-real-time-intelligence/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)
  - Must know: Match the engine to the workload: Eventstream for no-code capture, enrichment, and routing; Spark structured streaming for code-first logic, environment Python packages, and stateful work into Delta tables; KQL in an Eventhouse for interactive time-series analytics, dashboards, and alerting. Dataflow Gen2 is batch and a Warehouse is neither an Eventstream destination nor a Real-Time Dashboard source.
  - Must know: Eventstream operators: Filter, Manage fields, Aggregate, Group by (windows), Expand (one row per array element), Union, Join (stream-to-stream or against Lakehouse reference data with periodic refresh, inner or left outer), and SQL. Filtering before an Eventhouse needs the event-processing-before-ingestion mode.

### Domain 3: Monitor and optimize an analytics solution

**Weight: 33%.** Monitoring Fabric items, resolving errors across the stack, and performance optimization.

📝 Revision notes: [Domain 3: Monitor and optimize an analytics solution](notes/domain-3-monitor-and-optimize-an-analytics-solution.md)

- [ ] **Monitor Fabric items**
  <br>Monitoring data ingestion; monitoring data transformation; monitoring semantic model refresh; configuring alerts.
  - 📖 Lesson: [Monitor Fabric Items: Monitoring Hub, Refresh History, and Activator Alerts](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-monitoring-ingestion-refresh-alerts/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)
  - Must know: The Monitoring hub (Monitor hub in the new preview) is the cross-workspace triage list for job runs; it drills into item run details but does not analyse capacity or monitor streams.
  - Must know: Activity input shows the configuration with expressions already evaluated; output shows results. Copy activity details give rows read/written, throughput and per-stage duration, which Delta table history cannot.
- [ ] **Identify and resolve errors**
  <br>Identifying and resolving pipeline errors, Dataflow Gen2 errors, notebook errors, Eventhouse errors, Eventstream errors, T-SQL errors, and OneLake shortcut errors.
  - 📖 Lesson: [Identify and Resolve Fabric Errors: Pipelines, Dataflows, Notebooks, and More](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-troubleshooting-pipeline-dataflow-errors/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)
  - Must know: Classify every failure into one of five classes — authentication, connectivity, schema/data, resource, or logic — and fix the class, not the symptom.
  - Must know: Pipelines fail at the activity level: read the error and the input/output JSON, pair a realistic timeout (default 12 hours) with retries for transient faults, rerun from the failed activity, and drill into a child notebook through its Spark application detail page.
- [ ] **Optimize performance**
  <br>Optimizing a Lakehouse table; optimizing a pipeline; optimizing a data warehouse; optimizing Eventstreams and Eventhouses; optimizing Spark performance; optimizing query performance.
  - 📖 Lesson: [Optimizing Performance in Fabric: Lakehouse, Spark, Warehouse and Queries](https://www.savemycert.com/revision/fabric-data-engineer-associate/fabric-optimize-lakehouse-spark-warehouse-performance/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)
  - Must know: Small active files are the top Lakehouse killer: OPTIMIZE compacts them; optimize write and auto compaction prevent them; auto compaction runs inside the writing job, so strict-latency streams use a separately scheduled OPTIMIZE.
  - Must know: V-Order speeds Direct Lake and SQL reads but is off by default in new workspaces (writeHeavy profile); table property and session settings affect future writes only, and OPTIMIZE ... VORDER rewrites existing files.

## How to study for DP-700

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [DP-700 revision notes](https://www.savemycert.com/revision/fabric-data-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide), free with an account.
2. **Practice straight after reading.** Answer [DP-700 practice questions](https://www.savemycert.com/practice/fabric-data-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [DP-700 mock exam](https://www.savemycert.com/mocks/fabric-data-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [DP-700 cheat sheet](https://www.savemycert.com/cheat-sheet/fabric-data-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked DP-700 questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [Microsoft DP-700 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-700): the official source (Microsoft Learn)
- [DP-700 certification overview](https://www.savemycert.com/certifications/fabric-data-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide)
- [DP-700 revision notes](https://www.savemycert.com/revision/fabric-data-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide): every lesson, free with an account
- [DP-700 practice questions](https://www.savemycert.com/practice/fabric-data-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide): with an explanation on every option
- [DP-700 mock exams](https://www.savemycert.com/mocks/fabric-data-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [DP-700 cheat sheet](https://www.savemycert.com/cheat-sheet/fabric-data-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=dp-700-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Microsoft Learn. Microsoft Certified: Fabric Data Engineer Associate and DP-700 are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
