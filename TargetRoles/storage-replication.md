# Storage/replication

Concrete postings evaluated with the `job-targeting` skill for storage
replication and cross-DC data-movement work.

**Recency note:** deepest storage substantiation (Actifio) is from 2009–2013.
Treat this as a Gate-2 risk.

## Log

Tested 2026-07-17. Prefer primary ATS; Built In / LinkedIn used where Nasuni's
careers portal does not expose a stable deep link.

| Date | Company / Role | Comp | ATS hit | Gate-2 fit | Risks / gaps | Decision | Link |
|------|----------------|------|---------|------------|--------------|----------|------|
| 07-17 | Nasuni — Senior SWE, File System (Strider/CUFS) | verify | 75 | Distributed FS data path + snapshots/caching/recovery + HA failover/replication = Actifio + Desktone; C/C++; Marlborough/Boston hybrid fits Needham metro | Title is Senior not Staff/Principal (Gate-1 level miss); storage recency 2009–2013; confirm live on nasuni.com careers | **Maybe (level)** — best metro fill after DDN closed | https://www.builtinboston.com/job/senior-software-engineer-file-system/9690777 |
| 07-17 | Yugabyte — Staff Eng, Distributed Storage & Transactions | $150–250K | 90 | Core storage + replication features in C/C++; consensus/FT/recovery; near-verbatim Actifio/Desktone proof | — | **Reject — geo (Sunnyvale hybrid 2–3 days/wk)** | https://job-boards.greenhouse.io/yugabyte/jobs/4651496006 |
| 07-17 | Alluxio — Staff SWE, Core Product | $240–315K | 88 | Metadata/caching/replication across nodes; multi-region/multi-cloud fault-tolerant data path | Java/C++/Go held | **Reject — geo (Foster City hybrid)** | https://jobs.lever.co/alluxio/65f09933-df44-4f0d-b70d-7d4e6fd57330 |
| 07-17 | StorPool — Senior SWE, Storage Core (C/Linux) — fully remote | verify ("competitive", shared in process) | 80 | Synchronous replication + fault tolerance + zero-copy data path + lock-free + distributed block storage in C/Linux = Actifio/Desktone near-verbatim; fully-remote small storage vendor | Title is "Senior" (their top IC; Gate-1 level miss vs Staff/Principal scan); comp unverified; Bulgaria-HQ global-remote → US timezone/eligibility unclear ("core hours"); storage recency 2009–2013 | **Maybe (level + verify comp/timezone)** | https://storpool.com/force/senior-software-engineer-storage-core-c-linux |
| 07-17 | Doma Technology — Principal Data Platform Engineer (Remote USA) | $170–235K + bonus + equity | 75 | "Resilient multi-region DB replication topologies with automated failover and DR" + "cross-regional replication, failover, consistency trade-offs" + PostgreSQL at scale = Desktone verbatim; Principal IC | Core must-haves are data-eng (Kafka/Flink streaming + Snowflake/dbt warehouse + Airflow orchestration + CDC) — **not held**; Azure primary (AWS transferable); replication is one bullet among a data-platform role (keyword-adjacent) | **Flag (data-eng stack gap)** | https://job-boards.greenhouse.io/doma/jobs/7991679 |
