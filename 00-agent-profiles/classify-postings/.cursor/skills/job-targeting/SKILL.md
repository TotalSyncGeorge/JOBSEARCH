---
name: job-targeting
description: >-
  Evaluate software engineering job postings against George Tatar's profile to
  find roles that pass both the recruiter/ATS skim and the hiring-manager read.
  Use whenever the user asks to find, source, triage, score, or evaluate job
  postings or roles to apply to, or to update the target roles log.
---

# Job Targeting

## When To Use

Use whenever the user asks to find roles to apply to, evaluate or score a job
posting, or update the target roles log — no need to name the skill explicitly.
Do not apply during pure resume-editing tasks where no posting is being
sourced or evaluated.

## Objective

Find postings worth applying to, optimized for **speed to offer**:

- Target 180K+ total comp
- IC track only: Staff / Principal / Senior Principal / Architect / Lead (IC)
- **Not** Director, Engineering Manager, or Project Manager

## Core Principle

Do not chase "top applicant" badges — they only measure Gate 1. Target postings
where **the posting's non-negotiable must-haves are things the candidate can
substantiate with a specific resume bullet**, not merely keyword-match.

## The Two Gates

- **Gate 1 — recruiter/ATS skim (~6 s):** title match, current company, years,
  and 1–2 must-have keywords. Real Gate 1 is usually a human skimming for tokens.
- **Gate 2 — hiring-manager read (~60 s):** do the bullets prove the domain and
  the level? Keyword-only matches die here (e.g. "C#/C++/Principal" passes,
  "no IEC 62304" fails).

Sweet spot: **candidate's must-haves == posting's must-haves.**

## Green-Light Clusters (pass BOTH gates)

Each is anchored to a resume job that substantiates it. Clusters anchored to
**current work (Amdocs, 2023–present) in held languages** convert best. The
storage/distributed clusters rest on 2009–2013 work and steer toward cloud-native
infra startups that gate on Go/Rust/TS — see **Held-Language Gate**; keep them,
but expect lower yield and more `Flag`/`Reject`.

Current-work anchored (highest conversion — prefer these):

- **Mainframe/COBOL modernization** — COBOL/JCL/CICS → cloud, automated code
  conversion, runtime/compatibility layers, mainframe-DB ETL — *Amdocs (current)*
- **Enterprise .NET/C#** — Principal/Staff/Architect at .NET/C# shops: platform
  architecture, .NET Core services, monolith → microservices on a .NET stack —
  *Amdocs, Cimpress, Akruto* (held language — sidesteps the Go/Rust/TS gate)
- **Dev tooling/codegen** — developer tooling, codegen, transpilation, compilers,
  polyglot backend C#/Java/C++ — *Amdocs + Harvard thesis*
- **Modernization** — legacy modernization, monolith → microservices, cloud
  migration — *Amdocs, Cimpress*
- **Modernization/distributed** — roles whose must-haves materially span both
  modernization and distributed-systems proof

Older-work anchored (keep, but lower yield — recency + Go/Rust/TS stack risk):

- **Distributed systems** — HA, multi-DC failover, control planes — *Desktone,
  Actifio*
- **Storage/data protection** — deduplication, backup, recovery, and copy-data
  management — *Actifio*
- **Storage/DB internals** — B-trees, storage engines, SAN/iSCSI/FC, and
  data-path internals — *Actifio, APPIQ*
- **Storage/replication** — replication and cross-DC data movement — *Actifio,
  Desktone*

## Cluster Files

Log each evaluated posting in exactly one cluster file under
`TargetRoles/` (a root folder of this workspace):

- **Mainframe/COBOL modernization** → `TargetRoles/mainframe-cobol-modernization.md`
- **Enterprise .NET/C#** → `TargetRoles/dotnet-platform.md`
- **Dev tooling/codegen** → `TargetRoles/dev-tooling-codegen.md`
- **Distributed systems** → `TargetRoles/distributed-systems.md`
- **Modernization** → `TargetRoles/modernization.md`
- **Modernization/distributed** → `TargetRoles/modernization-distributed.md`
- **Storage/data protection** → `TargetRoles/storage-data-protection.md`
- **Storage/DB internals** → `TargetRoles/storage-db-internals.md`
- **Storage/replication** → `TargetRoles/storage-replication.md`

Use these cluster names exactly. Choose the cluster tied to the strongest resume
proof; use `Modernization/distributed` only when both dimensions are material.
When a role is both mainframe-flavored and codegen, prefer **Mainframe/COBOL
modernization**; reserve **Dev tooling/codegen** for non-mainframe codegen
(compilers, transpilers, general developer tooling). Do not duplicate a posting
across files.

## Red-Flag Disqualifiers (pass Gate 1, die at Gate 2)

Skip immediately regardless of other matches:

- Regulated medical devices — IEC 62304 / ISO 13485 / FDA 21 CFR 820
- Automotive/industrial functional safety — ISO 26262, IEC 61508
- Avionics/defense — DO-178C, **security clearance required**
- Deep RTOS/bare-metal firmware as the *core* job (embedded is one gig, app-level)
- "8+ yrs of [specific vendor stack]" not held (Salesforce, SAP, ServiceNow)
- Domain-tenure gates: "X yrs in fintech/healthcare/telecom billing"
- Location not remote or outside the candidate's metro; non-US-eligible geo

## Recency Caveat

Deepest storage/distributed substantiation (Actifio, Desktone, APPIQ) is
2009–2013; recent work (Amdocs, Zyrlo, Akruto) is modernization/codegen/embedded.
Storage-cluster hits carry a Gate-2 recency risk — flag it, don't hide it.

## Held-Language Gate

The candidate holds C#, .NET, Java, C++, C, Python, and SQL — **not Go, Rust,
TypeScript, or Node.js**. Cloud-native infra startups (the distributed-systems and
storage clusters especially) routinely make Go/Rust/TS/Node a hard, headlined
must-have; those postings pass Gate 1 on the domain keyword and die at Gate 2 on
the language. Two implications:

- Prefer **enterprise .NET/Java shops and mainframe-modernization vendors**, where
  the candidate's language *is* the requirement, over Go/Rust/TS infra startups
  where it is a gap.
- When a promising posting names Go/Rust/TS/Node as a core required language, mark
  it `Flag (stack)` — do not upgrade to `Apply` on a domain-keyword match alone.

## 90-Second Triage

Copy the posting's **Required** list and run:

1. **Any hard disqualifier?** → skip. No edit beats Gate 2.
2. **Do ≥2 must-haves land in a green cluster?** → strong candidate.
3. **Title IC and ≥ Staff/Principal/Architect?** → drop Director/EM/PM and sub-180K Senior-only.
4. **Comp/geo sane?** → remote or candidate's metro, band plausibly ≥180K total.

Clears all four → worth tailoring. Fails #1 → do not bother.

## Sourcing Rules (be honest about provenance)

- Web search returns **snippets**, not verified live postings. Treat triage from
  snippets as provisional.
- Prefer **primary ATS** (greenhouse.io, lever.co, icims, workday, company
  careers site). Distrust reposters/scrapers (remotive, builtin, remoterocketship,
  jobs-radar, tryjeremy, liveblog365, welcometothejungle) until confirmed.
- Before recommending an application, **fetch the primary ATS page** to confirm
  it is live and to read the full required list, comp, and location — snippets
  truncate disqualifiers.
- Mark comp as `verify` when not present in the source.

## Search Strings

Use **precise phrases** for negative terms. Bare tokens like `-medical` or
`-clearance` collide with benefits boilerplate ("medical, dental, vision") and
nuke good results — nearly every US posting mentions medical insurance. Exclude
the actual disqualifier ("medical device", "security clearance"), not the token.
Domain filtering is mainly Gate-2 triage's job, not the search string's.

```
("legacy modernization" OR "application modernization" OR "monolith to microservices" OR "re-architect") (Staff OR Principal OR Architect) -"medical device" -"security clearance"
```

```
("distributed systems" OR "high availability" OR "control plane" OR "platform engineering") (Principal OR "Staff Engineer" OR Architect) -director -manager
```

```
(".NET modernization" OR "COBOL" OR "mainframe modernization" OR "code migration" OR "developer tooling" OR compiler) (Principal OR Staff OR Architect)
```

Mainframe/COBOL modernization:

```
("mainframe modernization" OR COBOL OR JCL OR CICS OR "legacy code conversion" OR "re-platform" OR "COBOL to") (Staff OR Principal OR Architect) -"security clearance"
```

Enterprise .NET/C#:

```
(".NET" OR "C#" OR ".NET Core") ("Principal Engineer" OR "Staff Engineer" OR "Software Architect") (microservices OR modernization OR platform) -director -manager -"security clearance"
```

Company types that structurally need these stories: **mainframe/COBOL
modernization vendors** (Rocket, OpenText/Micro Focus, AWS Mainframe
Modernization/Blu Age, mLogica, Astadia, Mechanized AI, Ensono, Kyndryl, DXC),
**enterprise .NET/Java shops** (insurance, healthcare-admin/RCM, gov-tech,
logistics, ERP back-office), enterprise-modernization consultancies (Liatrio,
Effectual peers), and storage/data-infrastructure companies (Actifio/APPIQ
lineage). Be wary of cloud-native infra/DevTools startups that gate on Go/Rust/TS
(see Held-Language Gate).

## Output Format

Present triage results as a table:

```markdown
| Company / Role | Comp | ATS hit | Gate-2 fit | Risks / gaps | Decision | Link |
|---|---|---|---|---|---|---|
```

- **ATS hit:** estimated Gate-1 surface match (title + keyword + years) as a
  single score. A high ATS hit next to a weak Gate-2 fit signals a keyword trap.
- **Gate-2 fit:** how well resume bullets substantiate the must-haves.
- **Risks / gaps:** survivable caveats only (recency, stack mismatch, comp
  ceiling, missing nice-to-have). Never put hard disqualifiers here.
- **Decision:** `Apply` / `Maybe` / `Flag (reason)` / `Stretch` / `Reject —
  <disqualifier>`. A hard disqualifier always resolves to `Reject`, so it lives
  in Decision, not a separate column.

Call out any keyword-trap (strong Gate 1, thin Gate 2) explicitly.

## Computing ATS Hit

Estimate what a 6-second keyword/title scan sees — surface density, not deep
requirement coverage (that is Gate-2 fit). Sum three components:

- **Title/level (0–30):** exact IC level match (Staff/Principal/Architect) = 30;
  adjacent title or one level off = 15–25; off-track (Director/EM/PM) = 0.
- **Years (0–10):** meets the stated minimum = 10; below = 0.
- **Keyword density (0–60):** fraction of the prominent hard-skill/tech tokens in
  the title + Required list that appear on the resume, weighted so headlined or
  repeated tokens count more than buried ones.

Sum = ATS hit score (nominally 0–100; do not treat 100 as a hard ceiling). Do
**not** subtract for missing depth requirements (a specific
language, framework, or SRE background) — those belong in Gate-2 fit and Risks. A
high ATS hit next to a low Gate-2 fit is the keyword-trap signal: the title and
headline tokens match while the real must-haves do not.

## Logging

Append each evaluated posting to its file listed in **Cluster Files**, using the
Output Format schema above with a `Date` column prepended. Do not add a `Cluster`
column; the file supplies that context. Keep the skill free of specific
companies — roles live only in the cluster files.
