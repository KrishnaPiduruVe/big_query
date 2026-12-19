# BigQuery interview questions

**100 questions across 20 topics** · First review 2026-12-18 · [Study log](README.md#study-log)

These interview prompts adapt problems raised in public discussions. Each link points to the thread that inspired the question. This selection is open-ended. Forum answers can age, so check current Google Cloud documentation and run a lab before relying on a proposed solution.

Start with [Day 1](days/001-bigquery-architecture.md). For Day 2, try **BQ-006**. Predict which bytes will be read before opening the query editor. For any question, give a short answer, explain a trade-off and name the evidence that would change your recommendation.

## Topics

1. [Execution plans and slots](#execution-plans-and-slots)
2. [Storage, partitioning and clustering](#storage-partitioning-and-clustering)
3. [Nested and repeated data](#nested-and-repeated-data)
4. [Window functions and deduplication](#window-functions-and-deduplication)
5. [Time zones and reporting dates](#time-zones-and-reporting-dates)
6. [Batch loading and schema changes](#batch-loading-and-schema-changes)
7. [Streaming and retries](#streaming-and-retries)
8. [MERGE and incremental updates](#merge-and-incremental-updates)
9. [External data and Parquet](#external-data-and-parquet)
10. [Performance troubleshooting](#performance-troubleshooting)
11. [Views and materialization](#views-and-materialization)
12. [Cost attribution and metadata](#cost-attribution-and-metadata)
13. [Reservations and workload isolation](#reservations-and-workload-isolation)
14. [Access control and governance](#access-control-and-governance)
15. [Scheduling and service identities](#scheduling-and-service-identities)
16. [Scripting and stored procedures](#scripting-and-stored-procedures)
17. [Dataform pipelines](#dataform-pipelines)
18. [Recovery and time travel](#recovery-and-time-travel)
19. [Locations and disaster recovery](#locations-and-disaster-recovery)
20. [BigQuery ML](#bigquery-ml)

## Execution plans and slots

- [x] **BQ-001** How do you trace a query from SQL submission through execution stages to the result table? [Stack Overflow](https://stackoverflow.com/questions/59071478) · [Day 1](days/001-bigquery-architecture.md)
- [ ] **BQ-002** Which job timestamps separate queueing from execution, and what else could explain a delayed start? [Stack Overflow](https://stackoverflow.com/questions/74044977)
- [ ] **BQ-003** Two queries return the same rows. How would you compare efficiency when one finishes faster but uses more slot time? [Stack Overflow](https://stackoverflow.com/questions/78325890)
- [ ] **BQ-004** When might LIMIT reduce compute work, and how would you measure its effect on slots? [Stack Overflow](https://stackoverflow.com/questions/74235297)
- [ ] **BQ-005** What does a shuffle capacity warning tell you, and what would you investigate before adding capacity? [Stack Overflow](https://stackoverflow.com/questions/74877994)

## Storage, partitioning and clustering

- [ ] **BQ-006** How does columnar storage affect bytes scanned when you select three columns from a wide table? [Stack Overflow](https://stackoverflow.com/questions/58571618)
- [ ] **BQ-007** Why might a query with LIMIT 10 still show a multi-terabyte estimate? [Stack Overflow](https://stackoverflow.com/questions/71745873)
- [ ] **BQ-008** How do partition pruning and clustered block pruning interact when both apply to one table? [Stack Overflow](https://stackoverflow.com/questions/55606101)
- [ ] **BQ-009** How would you reorganize a large existing table around a new clustering key and verify the benefit? [Stack Overflow](https://stackoverflow.com/questions/78628700)
- [ ] **BQ-010** A query intended for one date scans many partitions. How would you isolate the predicate responsible? [Stack Overflow](https://stackoverflow.com/questions/77196289)

## Nested and repeated data

- [ ] **BQ-011** How would you flatten orders, line items and discounts while preserving their parent identifiers? [Stack Overflow](https://stackoverflow.com/questions/52997738)
- [ ] **BQ-012** Why can joining two repeated fields inflate revenue, and how would you prove it? [Stack Overflow](https://stackoverflow.com/questions/66813828)
- [ ] **BQ-013** How would you expand two arrays by position and rebuild them in their original order? [Stack Overflow](https://stackoverflow.com/questions/61560172)
- [ ] **BQ-014** How can you remove one nested field without dropping its sibling fields? [Stack Overflow](https://stackoverflow.com/questions/41019739)
- [ ] **BQ-015** How would you keep parents that contain a matching nested child without multiplying parent rows? [Stack Overflow](https://stackoverflow.com/questions/74883431)

## Window functions and deduplication

- [ ] **BQ-016** How would you reproduce PostgreSQL DISTINCT ON in GoogleSQL with a deterministic tie-breaker? [Stack Overflow](https://stackoverflow.com/questions/73375677)
- [ ] **BQ-017** How would you return all events tied for the most recent timestamp per device? [Stack Overflow](https://stackoverflow.com/questions/71747258)
- [ ] **BQ-018** When would you use QUALIFY instead of a subquery, and how does it differ from WHERE? [Stack Overflow](https://stackoverflow.com/questions/70148035)
- [ ] **BQ-019** How would you return only surplus copies of each record and retain one canonical row? [Stack Overflow](https://stackoverflow.com/questions/78305590)
- [ ] **BQ-020** How would you prefer verified records over newer unverified records when deduplicating? [Stack Overflow](https://stackoverflow.com/questions/60489477)

## Time zones and reporting dates

- [ ] **BQ-021** What happens to local timestamps during daylight saving transitions, and how would you test both transitions? [Stack Overflow](https://stackoverflow.com/questions/69531353)
- [ ] **BQ-022** How would you ingest timestamps with no time zone when each source has a different local clock? [Stack Overflow](https://stackoverflow.com/questions/51794511)
- [ ] **BQ-023** Why might TIMESTAMP_TRUNC appear to ignore the requested reporting zone? [Stack Overflow](https://stackoverflow.com/questions/71146549)
- [ ] **BQ-024** How would you tell whether a regional UTC offset changed between two events? [Stack Overflow](https://stackoverflow.com/questions/78620592)
- [ ] **BQ-025** How would you parse mixed date strings and quarantine invalid values without failing the batch? [Stack Overflow](https://stackoverflow.com/questions/32526385)

## Batch loading and schema changes

- [ ] **BQ-026** What would you do when a CSV column contains text but the destination expects integers? [Stack Overflow](https://stackoverflow.com/questions/75807941)
- [ ] **BQ-027** How would you append files whose schemas evolve independently without silently losing fields? [Stack Overflow](https://stackoverflow.com/questions/55660906)
- [ ] **BQ-028** How would you organize thousands of small files into repeatable bulk loads? [Stack Overflow](https://stackoverflow.com/questions/35987304)
- [ ] **BQ-029** How would you validate a Cloud Storage CSV load before exposing its rows to analysts? [Stack Overflow](https://stackoverflow.com/questions/73446467)
- [ ] **BQ-030** A load job fails on a few records. How would you identify the failing rows and reconcile counts? [Stack Overflow](https://stackoverflow.com/questions/75877851)

## Streaming and retries

- [ ] **BQ-031** How would you prevent duplicate events when a streaming client retries after a timeout? [Stack Overflow](https://stackoverflow.com/questions/65713580)
- [ ] **BQ-032** What makes a good insertId for legacy streaming, and what guarantees would you test? [Stack Overflow](https://stackoverflow.com/questions/54110596)
- [ ] **BQ-033** What happens if a producer reuses an insertId with a corrected payload? [Stack Overflow](https://stackoverflow.com/questions/38496899)
- [ ] **BQ-034** How would you use Storage Write API streams and offsets to handle replayed batches? [Stack Overflow](https://stackoverflow.com/questions/71007285)
- [ ] **BQ-035** How would you retry failed rows without resending successful rows from the same batch? [Stack Overflow](https://stackoverflow.com/questions/50804717)

## MERGE and incremental updates

- [ ] **BQ-036** How would you determine which parts of the source and target a MERGE scans? [Stack Overflow](https://stackoverflow.com/questions/59621190)
- [ ] **BQ-037** Why might adding a delete branch increase bytes processed, and how would you constrain its scope? [Stack Overflow](https://stackoverflow.com/questions/54585655)
- [ ] **BQ-038** How would you configure a dbt merge to restrict the affected target partitions? [Stack Overflow](https://stackoverflow.com/questions/73628236)
- [ ] **BQ-039** How would you repair running totals after a late event changes a prior day? [Stack Overflow](https://stackoverflow.com/questions/75923451)
- [ ] **BQ-040** How would you test that an incremental model reads only the necessary historical partitions? [Stack Overflow](https://stackoverflow.com/questions/79156141)

## External data and Parquet

- [ ] **BQ-041** How do you expose partition values encoded in Cloud Storage paths alongside Parquet columns? [Stack Overflow](https://stackoverflow.com/questions/75552483)
- [ ] **BQ-042** What would you measure before moving a slow external table into native BigQuery storage? [Stack Overflow](https://stackoverflow.com/questions/74027482)
- [ ] **BQ-043** How would you diagnose missing columns after Parquet schema autodetection changes? [Stack Overflow](https://stackoverflow.com/questions/79793054)
- [ ] **BQ-044** Which path and schema assumptions would you check when creating a Hive-partitioned external table fails? [Stack Overflow](https://stackoverflow.com/questions/77441603)
- [ ] **BQ-045** How would you evaluate sharing Hive metadata between Dataproc and BigQuery? [Stack Overflow](https://stackoverflow.com/questions/75961064)

## Performance troubleshooting

- [ ] **BQ-046** How would you identify the stage responsible for a resources exceeded error? [Stack Overflow](https://stackoverflow.com/questions/24191583)
- [ ] **BQ-047** Why can a global ORDER BY exhaust resources, and when would a bounded top-N preserve the requirement? [Stack Overflow](https://stackoverflow.com/questions/40373859)
- [ ] **BQ-048** How would you redesign a large RANK calculation while preserving the intended ranking scope? [Stack Overflow](https://stackoverflow.com/questions/41171405)
- [ ] **BQ-049** How would you deliver a result too large for an interactive client response? [Stack Overflow](https://stackoverflow.com/questions/31284388)
- [ ] **BQ-050** How would you distinguish an oversized intermediate result from a large input scan during optimization? [Stack Overflow](https://stackoverflow.com/questions/24409746)

## Views and materialization

- [ ] **BQ-051** When would you choose a logical view, a materialized view or a scheduled summary table? [Stack Overflow](https://stackoverflow.com/questions/73690758)
- [ ] **BQ-052** How would you trigger a manual refresh and verify that new rows became visible? [Stack Overflow](https://stackoverflow.com/questions/66491673)
- [ ] **BQ-053** How would you investigate a refresh that costs more than the queries it accelerates? [Stack Overflow](https://stackoverflow.com/questions/77529070)
- [ ] **BQ-054** How would you distinguish a cached query result from stale materialized data? [Stack Overflow](https://stackoverflow.com/questions/77720357)
- [ ] **BQ-055** How would you implement a rolling date filter if the desired view definition is unsupported? [Stack Overflow](https://stackoverflow.com/questions/78196145)

## Cost attribution and metadata

- [ ] **BQ-056** How would you estimate the cost of one job under on-demand and capacity pricing? [Stack Overflow](https://stackoverflow.com/questions/75500051)
- [ ] **BQ-057** How would you trace an overnight spending spike to specific jobs and owners? [Stack Overflow](https://stackoverflow.com/questions/75768243)
- [ ] **BQ-058** Which project pays when one team queries another team's dataset? [Stack Overflow](https://stackoverflow.com/questions/53952773)
- [ ] **BQ-059** How would you monitor metadata without overlooking the cost of INFORMATION_SCHEMA queries? [Stack Overflow](https://stackoverflow.com/questions/70202050)
- [ ] **BQ-060** How would you rank tables by usage without double-counting queries that join multiple tables? [Stack Overflow](https://stackoverflow.com/questions/72749848)

## Reservations and workload isolation

- [ ] **BQ-061** How do concurrent queries compete for slots when demand exceeds available capacity? [Google Developer forums](https://discuss.google.dev/t/how-does-big-query-assign-slots-to-the-queries/126113)
- [ ] **BQ-062** How would you explain autoscaling charges to a team comparing slot time with its invoice? [Google Developer forums](https://discuss.google.dev/t/please-help-me-understand-billing-slots-and-auto-scaling/131258)
- [ ] **BQ-063** How would you route a workload to a reservation and verify the assignment on completed jobs? [Google Developer forums](https://discuss.google.dev/t/how-to-point-a-jobs-in-bigquery-to-a-especific-reservation/131758)
- [ ] **BQ-064** When should scheduled transformations and interactive dashboards use separate reservations? [Google Developer forums](https://discuss.google.dev/t/best-practices-for-separating-scheduled-query-and-ad-hoc-query-reservations-in-bigquery/288141)
- [ ] **BQ-065** How would you allocate BigQuery Editions costs by reservation, including unused capacity? [Google Developer forums](https://discuss.google.dev/t/track-bigquery-editions-costs-by-reservation/124703)

## Access control and governance

- [ ] **BQ-066** How would you restrict each regional manager to rows from their own territory? [Stack Overflow](https://stackoverflow.com/questions/29682618)
- [ ] **BQ-067** How would you verify which columns a given analyst can read? [Stack Overflow](https://stackoverflow.com/questions/75864682)
- [ ] **BQ-068** How would you automate authorization of multiple views across datasets? [Stack Overflow](https://stackoverflow.com/questions/60905702)
- [ ] **BQ-069** How would you expose dynamically named source tables through a controlled reporting interface? [Stack Overflow](https://stackoverflow.com/questions/56549257)
- [ ] **BQ-070** How would you investigate a policy tag error on an external table and protect sensitive fields? [Stack Overflow](https://stackoverflow.com/questions/72269531)

## Scheduling and service identities

- [ ] **BQ-071** How would you provision a scheduled query through Terraform and test its execution identity? [Google Developer forums](https://discuss.google.dev/t/terraform-scheduling/192362)
- [ ] **BQ-072** A query succeeds manually but fails on schedule. Which credentials and job details do you compare? [Google Developer forums](https://discuss.google.dev/t/scheduled-query-failure/168276)
- [ ] **BQ-073** Why might a transfer from a public dataset fail with permission denied? [Google Developer forums](https://discuss.google.dev/t/bigquery-data-transfer-permission-denied-when-transferring-public-dataset/159756)
- [ ] **BQ-074** How would you troubleshoot a scheduled EXTERNAL_QUERY that cannot use its connection? [Google Developer forums](https://discuss.google.dev/t/bigquery-scheduled-query-invalid-table-valued-function-external-query/94862)
- [ ] **BQ-075** How would you diagnose a sudden loss of access to Google Sheets external tables? [Google Developer forums](https://discuss.google.dev/t/unable-to-access-existing-gsheet-sourced-tables-or-create-new-gsheet-sourced-tables/175016)

## Scripting and stored procedures

- [ ] **BQ-076** How would you generate SQL for a variable table name while safely binding filter values? [Stack Overflow](https://stackoverflow.com/questions/61908051)
- [ ] **BQ-077** Where should dynamic SQL run when a SQL UDF cannot execute the required statement? [Stack Overflow](https://stackoverflow.com/questions/72175831)
- [ ] **BQ-078** How would you measure orchestration overhead separately from work done by a procedure's statements? [Stack Overflow](https://stackoverflow.com/questions/70757514)
- [ ] **BQ-079** How would you persist the output of a stored procedure for downstream queries? [Stack Overflow](https://stackoverflow.com/questions/74268646)
- [ ] **BQ-080** How would you dispatch to a procedure chosen at runtime while restricting allowed targets? [Stack Overflow](https://stackoverflow.com/questions/68618601)

## Dataform pipelines

- [ ] **BQ-081** How would you ensure a downstream action runs only after all required upstream actions succeed? [Google Developer forums](https://discuss.google.dev/t/executing-a-dataform-action-only-after-all-dependencies-of-this-action-are-executed/152984)
- [ ] **BQ-082** Why might an incremental model using its own target table still bill a full scan? [Google Developer forums](https://discuss.google.dev/t/incremental-models-using-self-have-the-same-bytes-billed/159301)
- [ ] **BQ-083** How would you conditionally execute a SQLX action based on upstream data availability? [Google Developer forums](https://discuss.google.dev/t/process-sqlx-file-when-condition-is-met/160978)
- [ ] **BQ-084** What would you check when incremental() always evaluates to false? [Google Developer forums](https://discuss.google.dev/t/dataform-incremental-always-returns-false/143181)
- [ ] **BQ-085** How would you debug a variable that disappears between pre-operations and an incremental statement? [Google Developer forums](https://discuss.google.dev/t/dataform-incremental-pipeline-issue-unrecognized-variable-error-in-dataform-using-pre-operations/126988)

## Recovery and time travel

- [ ] **BQ-086** How would you recover deleted rows without overwriting valid changes made since the deletion? [Stack Overflow](https://stackoverflow.com/questions/67592723)
- [ ] **BQ-087** How would you validate an earlier table version before restoring it? [Stack Overflow](https://stackoverflow.com/questions/68458802)
- [ ] **BQ-088** How would you recover a dropped column and align historical values with current rows? [Stack Overflow](https://stackoverflow.com/questions/64712159)
- [ ] **BQ-089** How does recovering an entire deleted dataset differ from recovering one table? [Stack Overflow](https://stackoverflow.com/questions/73949237)
- [ ] **BQ-090** How would you investigate recovery options after a deleted table name has been reused? [Stack Overflow](https://stackoverflow.com/questions/38640138)

## Locations and disaster recovery

- [ ] **BQ-091** How would you select compatible Cloud Storage and BigQuery locations for an EU workload? [Google Developer forums](https://discuss.google.dev/t/gcs-bucket-locations-bq-dataset-locations-optimal-set-up-for-eu-should-gcs-and-bq-follow-same-loc/165347)
- [ ] **BQ-092** How would you define recovery time and data loss objectives for a regional disaster? [Google Developer forums](https://discuss.google.dev/t/what-happens-to-bigquery-datasets-during-natural-disaster/144134)
- [ ] **BQ-093** How would you plan a report whose source datasets reside in different multi-regions? [Google Developer forums](https://discuss.google.dev/t/bigquery-location-consistency-over-multiple-multi-regions-datasets/137028)
- [ ] **BQ-094** How would you measure cross-region replication lag and rehearse failover? [Google Developer forums](https://discuss.google.dev/t/bigquery-cross-regional-replication/162760)
- [ ] **BQ-095** What would you check if a materialized view cannot be created over a dataset replica? [Google Developer forums](https://discuss.google.dev/t/cant-create-materialized-view-based-on-a-query-to-dataset-replica/140718)

## BigQuery ML

- [ ] **BQ-096** How would you backtest a forecast against historical observations without leaking future data? [Stack Overflow](https://stackoverflow.com/questions/63042958)
- [ ] **BQ-097** How would you interpret model evaluation when training uses NO_SPLIT? [Stack Overflow](https://stackoverflow.com/questions/65579531)
- [ ] **BQ-098** Why might metrics shown after training differ from a later ML.EVALUATE run? [Stack Overflow](https://stackoverflow.com/questions/60368737)
- [ ] **BQ-099** How would you diagnose null evaluation metrics before promoting a model? [Stack Overflow](https://stackoverflow.com/questions/72881134)
- [ ] **BQ-100** How would you orchestrate model training, evaluation and deployment gates in Airflow? [Stack Overflow](https://stackoverflow.com/questions/69801260)

## Updating the bank

- On a refresh, review [new Stack Overflow questions](https://stackoverflow.com/questions/tagged/google-bigquery?tab=Newest) and [Google Developer forum discussions](https://discuss.google.dev/search?q=bigquery%20order%3Alatest). Check older unanswered topics too.
- Compare thread IDs and the underlying interview problem. Add a useful second source to an existing prompt when the learning objective is the same.
- Give each new question the next unused BQ number, starting with BQ-101. Insert it under the relevant topic. Preserve existing IDs, checkboxes and lesson links.
- Check a box when a dedicated lesson is written and link it beside the question. Track actual validation separately in the study log.
- Update the totals and review date, check links and record additions or retired threads below.

## Review history

- 2026-12-18 — Added BQ-001 through BQ-100 from 100 distinct discussion URLs. Linked the existing architecture lesson.
