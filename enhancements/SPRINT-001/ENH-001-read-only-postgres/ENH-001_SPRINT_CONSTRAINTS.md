# ENH-001_SPRINT_CONSTRAINTS.md
**Sprint:** SPRINT-001
**Enhancement:** ENH-001 — Read-Only Postgres Role for FastAPI Runtime
**Engineer:** Vaishalirao Yellur
**Produced by:** Sprint Lead — Prompt 3 (CD), 2026-06-11
**Source:** SPRINT-001_MANIFEST.md (adjudicated 2026-06-11)

---

## Classification

**INDEPENDENT**

You are the only engineer in SPRINT-001. Your enhancement has no
build-time collision surface with any other enhancement in this
sprint — because there are no other enhancements. You may begin
Phase 1 immediately from Sprint Manifest commit. There is nothing
to wait for, no surfaces you share with another engineer, and no
sync points that gate your progress. Run all phases (1–8) without
sequencing constraints. The only gates that apply are the standard
PBVI phase gates: Phase 1 complete before Phase 2, Phase 4 Design
Gate before Phase 5, Sprint Manifest committed before Phase 1.

---

## Surfaces You Own

No owned surfaces requiring shared coordination — no other
enhancement in this sprint touches your build surface.

For your own planning, the surfaces your enhancement directly
modifies are:

| Surface | ID | Type | Notes |
|---|---|---|---|
| DB Initialiser | M-005 | Module | `db-init/schema.sql` — CREATE ROLE + GRANT SELECT added |
| DB Connection Manager | M-003 | Module | `fastapi/main.py` — runtime credential swap |
| Postgres (integration point) | IP-001 | Integration Point | New role created; read credential used at runtime |
| docker-compose.yml | — | Infrastructure | New env vars `READONLY_POSTGRES_USER` / `READONLY_POSTGRES_PASSWORD` added to `fastapi` service |
| IC-2 (Read-Only Runtime) | INV-05 | Invariant | Enforcement strengthened — DB-layer added alongside code layer |

---

## Surfaces You Must Not Touch

No restricted surfaces for this sprint.

The following surfaces are in your ENH-001 subgraph but are **not
in your build scope** — do not modify them during this enhancement:

| Surface | Why out of scope |
|---|---|
| M-002 (Risk Lookup Endpoint) | Reachable at depth 2 via M-003 but no change required — read behaviour unchanged |
| M-001 (Auth Dependency) | In subgraph at depth 2 — no change required |
| M-004 (FastAPI App Bootstrap) | In subgraph at depth 2 — no change required |
| M-006, M-007 (Nginx) | Explicitly out of scope per brief Section 5 |
| M-008 (Browser UI) | Explicitly out of scope per brief Section 5 |

If Phase 1 surfaces a reason to touch any of the above, stop and
escalate to Sprint Lead before continuing.

---

## Phase 3 Gate

**Not applicable — INDEPENDENT classification.**

You may run all phases without waiting for any other engineer or
any Foundation Claude.md. The Sprint Manifest commit is your only
gate-in signal.

---

## Watchpoints

These watchpoints were identified during Prompt 2 manifest analysis
and assigned to you. Both are mandatory Phase 1 confirmation tasks.

**W-001 — docker-compose.yml scope unlock**

`docs/Claude.md` Section 3 lists `docker-compose.yml` as
out-of-scope without explicit task instruction: *"infrastructure
contract; changes require engineer sign-off and invariant review."*
ENH-001 requires adding two env vars to the `fastapi` service block.

**You must confirm during Phase 1 (SCOPE.md authoring):**
Record `docker-compose.yml` explicitly in `ENH-001_SCOPE.md`
Section 3 (permitted files) as in-scope for this enhancement.
The task prompt for the infrastructure change task must also list
it explicitly so CC is authorised to modify it during build.

If you judge that `docker-compose.yml` should NOT be in scope
(e.g. you plan to document the env var change and have an operator
apply it manually), escalate to Sprint Lead immediately before
continuing Phase 1.

**W-002 — GRANT ordering in schema.sql**

The brief (Section 8) notes: *"CREATE ROLE IF NOT EXISTS is
idempotent but the GRANT requires the tables to exist."* On a
clean volume, `schema.sql` runs as a single script. If the GRANT
statement appears before the CREATE TABLE statements, it will fail.

**You must confirm during Phase 1:**
Verify that the task prompt for the schema task explicitly places
GRANT SELECT after the CREATE TABLE statements in `schema.sql`.
If the ordering is ambiguous in your execution plan, resolve it
before Phase 3 closes.

This is a correctness concern, not a collision concern. If the
ordering is confirmed safe, record the confirmation in your
SCOPE.md or execution plan and proceed.

---

## Escalation Rules

These rules apply for the duration of SPRINT-001 and are not
optional.

**Rule 1 — New collision discovered during Phase 1:**
If Phase 1 surfaces a build-time collision with any surface not
listed in this document, stop planning immediately. Do not continue
Phase 1. Notify Sprint Lead with: the surface, the nature of the
collision, and which brief or artifact surfaced it. Sprint Lead
adjudicates before you proceed.

**Rule 2 — Scope expansion during build:**
If Phase 6 execution requires touching a module or file not listed
in your SCOPE.md permitted files, stop the session immediately.
Do not write code for the out-of-scope surface. Notify Sprint Lead.
Sprint Lead decides: add to scope (requires SCOPE.md update and
re-declaration) or redesign the task. No silent scope expansion.

**Rule 3 — Invariant conflict discovered during build:**
If a build task conflicts with any invariant in `docs/Claude.md`
Section 2, the invariant wins. Record the conflict in the Session
Log. Do not resolve it silently by choosing the path of least
resistance. Escalate to Sprint Lead if the conflict cannot be
resolved within the task scope.

**Rule 4 — Verification failure:**
Any verification failure in Phase 6 stops the session immediately.
Record BLOCKED in the Session Log. Do not retry. Do not attempt
to fix without recording. Notify Sprint Lead with the failing
command and output.

**Rule 5 — BCE freeze:**
Do not update any file in `discovery/` during build. BCE artifact
updates are deferred to sprint close-out. Produce
`ENH-001_BCE_IMPACT.md` at Phase 8 Part 2B — that is your BCE
contribution for this sprint. The Sprint Lead applies `discovery/`
updates at close-out.

---

## Sign-Off (Sprint Lead)

```
Reviewed by: Y VAISHALI RAO
Date:        11-06-2026
Constraints are accurate and consistent with SPRINT-001_MANIFEST.md.
```
