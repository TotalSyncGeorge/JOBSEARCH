# Distributed systems

Concrete postings evaluated with the `job-targeting` skill for distributed
systems, high availability, multi-DC failover, and control-plane work.

**Recency note:** deepest distributed-systems substantiation (Actifio and
Desktone) is from 2009–2013. Treat this as a Gate-2 risk.

## Log

Tested 2026-07-11. Comp/status from search snippets — not yet verified on primary ATS.

| Date | Company / Role | Comp | ATS hit | Gate-2 fit | Risks / gaps | Decision | Link |
|------|----------------|------|---------|------------|--------------|----------|------|
| 07-11 | Yugabyte — Staff Platform Eng (Control Plane) | verify | 85 | Desktone control plane + cross-DC PG replication | recency | **Apply** | https://job-boards.greenhouse.io/yugabyte/jobs/4656184006 |
| 07-11 | Temporal — Staff SWE, Infra Foundations | ≤$286K | 75 | Distributed systems | elite bar; Go; 12-yr recency gap | Stretch | https://job-boards.greenhouse.io/temporaltechnologies/jobs/5107194007 |
| 07-17 | Couchbase — Principal SWE, Capella Control Plane | verify | 85 | Keyword trap — control-plane/HA headline only | must-haves are Golang + multi-cloud K8s networking (not held); hybrid San Jose | **Reject — geo + stack** | https://job-boards.greenhouse.io/couchbaseinc/jobs/4670999006 |
| 07-17 | PlanetScale — SWE, Neki Orchestration (control plane) | verify | 65 | Control plane + HA/DR/failover = Desktone verbatim; Postgres depth held | Title is plain "Software Engineer" (Gate-1 level miss); strong Go required, not held | Flag (title/Go) | https://job-boards.greenhouse.io/planetscale/jobs/4280570009 |
| 07-17 | Synthesis Health — Principal Platform Engineer (100% remote) | $170–205K + equity | 75 | HA/active-active failover + eventual consistency + PostgreSQL scaling = Desktone; Kubernetes; healthtech imaging (DICOM/HL7/FHIR) not a medical-device disqualifier | **TypeScript/Node.js "required"** — not held; Go pivot "highly desirable" — Gate-2 dies on required language (keyword-trap on distributed-systems headline) | **Flag (stack — TS/Node required)** | https://job-boards.greenhouse.io/synthesishealth/jobs/4649713005 |
| 07-17 | Trase Systems — Staff SWE, Platform Architecture & Execution Model | verify | 75 | Durable-execution/failure-first design (state machines, idempotency, sharding, backpressure) = Desktone/Actifio adjacent; Staff IC, Remote-US available | "agentic OS" durable-execution flavor (Temporal-like); serves Healthcare/Oil&Gas/**National Security** → possible clearance; deep-link redirected to board (verify JD live) | **Flag (verify JD + domain/clearance)** | https://job-boards.greenhouse.io/trase/jobs/5086135007 |
