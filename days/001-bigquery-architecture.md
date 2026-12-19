# Day 1 | What happens between submitting GoogleSQL and receiving rows?

## The 30-second answer

BigQuery checks the query and permissions. An eligible cache hit can return a previous result. Otherwise, the optimizer builds a distributed plan. For native tables, workers read the required columns from storage, skipping partitions and blocks where possible. BigQuery schedules parallel work in slots. Workers can reduce data locally, exchange intermediate results through shuffle and combine them into a final result. The client reads the result table. I use job statistics and the execution graph to check where time and resources went.

## Trace one order through the system

![Conceptual view of BigQuery storage, compute and shuffle](https://storage.googleapis.com/gweb-cloudblog-publish/images/bigqueryunderthehoode6uq.max-500x500.PNG)

Google Cloud's [architecture illustration](https://cloud.google.com/blog/products/bigquery/bigquery-under-the-hood) describes the underlying infrastructure. These names explain responsibilities. They are not sequential steps visible in a job.

| Component | What it contributes to a sales query |
| --- | --- |
| Colossus | Distributed storage for native table data. Columnar layout lets a query read region and amount without reading customer notes. |
| Jupiter | Network fabric connecting compute and storage. Separating them allows compute capacity to change without relocating the whole table. |
| Borg | Manages underlying cluster resources. BigQuery handles the scheduling of query work within available capacity. |
| Dremel | Distributed execution technology behind BigQuery. Many workers can scan data and combine partial results. |
| Slot | A virtual unit of compute. A stage can have many work units and use different numbers of slots over time. |
| Shuffle | Exchange of intermediate data between stages. For a grouped sum, it can bring partial totals for the same key together. |

### Lab A — predict the result

Each row represents one order. The two groups below illustrate a possible split of the input. Run this in [BigQuery Studio](https://console.cloud.google.com/bigquery?project=gcplearn9-518118).

```sql
WITH orders AS (
  SELECT 'East' AS region, 10 AS amount UNION ALL
  SELECT 'West', 20 UNION ALL
  SELECT 'East', 15 UNION ALL
  SELECT 'West', 5 UNION ALL
  SELECT 'East', 30 UNION ALL
  SELECT 'West', 12
)
SELECT region, SUM(amount) AS revenue
FROM orders
GROUP BY region
ORDER BY revenue DESC, region;
```

```mermaid
flowchart LR
  A["Reader A<br/>East 10, West 20, East 15"] --> C["East 25<br/>West 20"]
  B["Reader B<br/>West 5, East 30, West 12"] --> D["East 30<br/>West 17"]
  C -->|25| E["East 55"]
  D -->|30| E
  C -->|20| W["West 37"]
  D -->|17| W
  E --> R["Sorted result<br/>East 55<br/>West 37"]
  W --> R
```

**Expected output** — East 55, then West 37. The East order for 15 contributes to a partial sum of 25. Only that partial sum needs to meet the other East subtotal of 30. Four partials replace six individual values in this illustration. The optimizer may evaluate these constants without a distributed scan. The diagram is a teaching model, not a captured plan.

Watch [Google Cloud Tech's BigQuery in a minute](https://www.youtube.com/watch?v=CFw4peH2UwU) from 0:00. Listen for what serverless means. Then identify which parts of the diagram you control through SQL and which BigQuery schedules.

## Lab B — inspect a real table scan

**Hypothesis** — Computing an extra metric that requires another column can increase bytes processed even when the number of output rows stays the same. Both queries should return identical totals for each corpus. B also reports the number of distinct word values. This adds aggregation work, so elapsed time alone cannot isolate the cost of reading a column.

Use project `gcplearn9-518118`, location `US`, GoogleSQL and the public Shakespeare table. Check billing mode, trial balance and expiry before paid execution. In Query settings disable cached results, leave the destination unset and set maximum bytes billed to **50,000,000 per query** for on-demand pricing. Check the editor estimate before each run. Stop if the estimate exceeds the limit. A dry run validates SQL and estimates bytes without executing the query.

### A — total words per work

```sql
SELECT corpus, SUM(word_count) AS total_words
FROM `bigquery-public-data.samples.shakespeare`
GROUP BY corpus
ORDER BY corpus;
```

### B — add vocabulary size

```sql
SELECT corpus, SUM(word_count) AS total_words,
       COUNT(DISTINCT word) AS vocabulary
FROM `bigquery-public-data.samples.shakespeare`
GROUP BY corpus
ORDER BY corpus;
```

### Read the evidence

1. Run each statement separately. Compare the first two columns across every row. For a spot check, find the same corpus in both result grids and compare its total.
2. In **Job information**, record cache hit, bytes processed, bytes billed, start/end times and slot milliseconds. Capture both job summaries without account identifiers.
3. Open **Execution graph**. Select a read stage and check the columns. Follow the edges to aggregation and sort steps. Look for shuffle output bytes and records read versus written. Capture the graph with the relevant stage selected.
4. If a stage reads many rows and emits few, check its steps for aggregation or filtering. Large shuffle alone cannot prove skew. Look for a large gap between maximum and average worker time, then check key frequencies.
5. BigQuery may add repartition stages while running. A small table can yield a compact graph. Never infer a fixed worker count from the diagram above.

| Evidence | Prediction | Observed A | Observed B |
| --- | --- | --- | --- |
| Output | Same corpus totals, B adds vocabulary | 42 rows | All 42 totals matched |
| Estimated and processed bytes | B reads an additional column | 3,781,873 both | 5,114,816 both |
| Billed bytes | Billing minimums can obscure differences | 10,485,760 | 10,485,760 |
| Cache hit | False for both | False | False |
| Execution time and slot ms | No guaranteed winner | 179 ms, 12 slot ms | 212 ms, 251 slot ms |
| Shuffle | Distinct counting may change the plan | 0 bytes | 0 bytes |

### Verified in BigQuery on 2026-12-18

Lab A returned East 55 and West 37 with zero bytes processed or billed. All three runs used the US location, disabled result caching and a 50,000,000-byte maximum per job. Total reported billed bytes were 20 MiB. The billing plan, dollar charge and trial balance were not verified.

```mermaid
flowchart LR
  T["Shakespeare table"] --> A["A · S00 Output<br/>164,656 records read<br/>12 slot ms"]
  T --> B["B · S00 Output<br/>164,656 records read<br/>251 slot ms"]
  A --> X["42 rows<br/>1kinghenryiv · 26,401 words"]
  B --> Y["42 rows<br/>1kinghenryiv · 26,401 words<br/>4,317 distinct word values"]
```

This diagram reconstructs the two jobs from API statistics. Each reported just one output stage with zero shuffle bytes. The partial-sum exchange in Lab A remains illustrative. For B, processed bytes rose about 35% and slot time rose nearly 21-fold, while execution took only 33 ms longer. The [on-demand billing minimum](https://cloud.google.com/bigquery/pricing) explains how small scans can have identical billed bytes. One run per query cannot establish a typical latency penalty.

Open the original jobs in BigQuery Studio for the execution graphs and job details. [Six orders](https://console.cloud.google.com/bigquery?project=gcplearn9-518118&j=bq:US:job_Z2XQxjBNRle6LIfYYkZKxbXoCBDw&page=queryresults) · [Totals](https://console.cloud.google.com/bigquery?project=gcplearn9-518118&j=bq:US:job_fSwIwT7ihRYXfJ7SMgK84xyE8esg&page=queryresults) · [Totals and vocabulary](https://console.cloud.google.com/bigquery?project=gcplearn9-518118&j=bq:US:job_Ib6H7tc5m6GzRVrwdFtLaHp4zhbE&page=queryresults)

**Interpretation exercise** — Suppose a job uses 24,000 slot ms over 3,000 ms of execution. That averages eight slots. It does not establish peak usage or eight dedicated machines. Compare creation to start time separately to identify queueing. Under on-demand analysis pricing, use billed bytes for query cost. Under capacity pricing, examine reservation usage and billed capacity over time.

The queries create no permanent objects. BigQuery manages the temporary results. Restore the cache setting after the comparison.

## Seven interview answers

### Senior Data Engineer

I start with correctness and the job graph. In Lab B I would compare corpus totals, inspect the READ columns and follow the data into aggregation. If the report only needs totals, I ship A. If vocabulary is required, removing it breaks the report even if the scan gets cheaper.

**Would LIMIT 10 fix a high scan estimate?** On an unclustered table it generally won't. Here the engine still needs the input to compute grouped totals. I would reduce required columns or use a valid partition filter on a partitioned source.

### Lead Data Engineer

I would make the metric contract explicit before changing the SQL. My team would compare totals by corpus, dry-run both versions and release the change to a small group. I would track failures and p95 latency alongside bytes per run. A regression in totals triggers rollback even if latency improves.

**What if only the first run is slow?** Check cache hits, queue time and concurrent workloads. Repeat with cache disabled under comparable load before attributing the difference to code.

### Data Architect

I design around the grain of the facts. A corpus total supports A, but it loses the word identities B needs. I would retain word-level facts and add a summary if repeated reads justify the refresh cost. The equivalent sales model keeps order-level facts for drill-down.

**Can you sum daily distinct customers to get monthly distinct customers?** A returning customer would count twice. Deduplicate over the full month or merge compatible sketches if the business accepts approximation.

### Staff Data Engineer

I would give teams a common way to capture job labels, cache status, bytes, slot time and latency. The A/B comparison shows why we need a query version and an output contract. I would track adoption through the fraction of labeled jobs and verify that alerts catch expensive changes without overwhelming owners.

**What if bytes stay flat but latency doubles?** Separate queueing from execution. Check slot contention, shuffle spill and uneven worker times before recommending additional capacity.

### Solutions Architect

For an interactive dashboard I would start with BigQuery and a BI client. If users repeatedly request B and tolerate hourly freshness, I would schedule a summary refresh and serve the smaller table. That trades freshness and refresh maintenance for less repeated computation.

**When would you add a streaming pipeline?** When source events must appear faster than the batch window permits. I would measure ingestion lag and agree on duplicate and late-event handling first. Streaming alone won't speed up a slow aggregation.

### Enterprise Architect

I would separate the project paying for the query from the project owning the data. Lab B demonstrates that boundary. In production I would assign job permissions to workload identities, restrict source access, align dataset locations with residency rules and use billing exports for chargeback.

**Does permission to create jobs grant access to all tables?** No. The principal also needs appropriate access to the source, directly or through an approved mechanism such as an authorized view.

### Principal Data Engineer

I would start with the business latency target and compare recurring demand against the cost of maintaining summaries or reserving capacity. Lab B shows how a small feature changes the work performed. I would benchmark the full workload mix at peak concurrency before standardizing a platform choice.

**What would change your recommendation?** If selective queries still queue during predictable peaks, I would test workload isolation with reservations. If most cost comes from repeated scans of stable data, I would test precomputation first. Compare cost per successful report at the same freshness and latency targets.

## Practice and revision

**Challenge** — Reader A processes two East orders for 10 and 15. Reader B processes one East order for 30. Can you average the two reader averages?

**Solution** — The unweighted answer is (12.5 + 30) / 2 = 21.25. The correct average is (25 + 30) / (2 + 1) = 18.33 rounded. Carry both sum and count through shuffle. For nullable amounts use COUNT(amount) so the denominator matches AVG.

Remember three distinctions. Storage bytes and shuffle bytes measure different work. Slot time and wall time answer different questions. A plausible execution diagram becomes evidence only when checked against the actual job.

## Further reading

- [Storage and compute separation](https://cloud.google.com/blog/products/bigquery/separation-of-storage-and-compute-in-bigquery) explains the infrastructure.
- [Slot scheduling](https://docs.cloud.google.com/bigquery/docs/slots) covers dynamic allocation.
- [Execution graph and query plan](https://docs.cloud.google.com/bigquery/docs/query-plan-explanation) explains stage metrics.
- [Running queries and dry runs](https://docs.cloud.google.com/bigquery/docs/running-queries) covers validation.
- [Compute best practices](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-compute) covers projection and reducing data before joins.
- [Google's Shakespeare table example](https://docs.cloud.google.com/bigquery/docs/samples/bigquery-create-view) shows the source fields used in Lab B.
