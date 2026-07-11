# Storage/DB internals

Concrete postings evaluated with the `job-targeting` skill for storage engines,
database internals, B-trees, SAN/iSCSI/FC, and data-path work.

**Recency note:** deepest storage substantiation (Actifio and APPIQ) is from
2009–2013. Treat this as a Gate-2 risk.

## Log

Tested 2026-07-11. Comp/status from search snippets — not yet verified on primary ATS.

| Date | Company / Role | Comp | ATS hit | Gate-2 fit | Risks / gaps | Decision | Link |
|------|----------------|------|---------|------------|--------------|----------|------|
| 07-11 | ClickHouse — Principal SWE | — | 82 | DB internals fit | — | **Reject — geo (Netherlands only)** | https://app.welcometothejungle.com/jobs/Q3pR3htN |
| 07-17 | DDN (DataDirect Networks) — Principal SWE, NFS data path (Remote: SF or Raleigh) | $250–315K | 80 | Distributed FS data-path + performance/profiling + C++ + fault tolerance = Actifio; Principal IC; remote | Must-have is **expert NFS depth / 15+ yrs NFS** — not held (Actifio was block/FC/iSCSI); kernel/user-space I/O; storage recency 2009–2013; larger co (not the "smaller" ask); ATS page timed out — **re-verify live** | **Maybe (NFS depth + recency)** | https://careers-ddn.icims.com/jobs/5727/principal-software-engineer/job |
| 07-17 | LatchBio — Systems SWE [Senior/Staff/Principal] (B-trees/LSM/WAL/replication/consensus) | (was $160–260K + equity) | 80 | Would have been strong: copy-on-write B-trees + durable atomic updates (Actifio) + physical/logical replication + Postgres (Desktone) | **Target systems role removed (Jul 2025)**; company pivoted to bio-agents — current openings are Bioinformatics Eng, domain-gated (5+ yrs genomics/epigenetics, Python/R) + SF in-person | **Reject — role closed; remaining roles domain-gated + SF on-site** | https://jobs.ashbyhq.com/latchbio |
