# ENH-001_BRIEF.md — Read-Only Postgres Role for FastAPI Runtime

**Enhancement ID:** ENH-001
**Sprint:** SPRINT-001
**Status:** IN SPRINT
**Author:** Vaishalirao Yellur
**Date:** 2026-06-10
**BCE risk source:** R-007

---

## 1. Problem Statement

The FastAPI runtime connection (M-003) uses the same Postgres credentials as the
DB initialiser (M-005). The DB initialiser requires write privileges to execute
DDL and seed INSERTs. The FastAPI runtime must never write at runtime (IC-2 —
Read-Only Runtime). These two requirements are currently served by one credential,
meaning IC-2 is enforced by code discipline alone — no database-level enforcement
exists.

If a code error, a future enhancement, or an unintended query path introduces a
write statement in M-002 or M-003, Postgres will execute it without complaint.
There is no belt-and-suspenders layer.

---

## 2. Proposed Change

Create a dedicated read-only Postgres role (`riskuser_readonly`) in `schema.sql`
and grant it SELECT on `customers` and `risk_factors`. Update M-003 (DB Connection
Manager) to use a separate credential pair (`READONLY_POSTGRES_USER` /
`READONLY_POSTGRES_PASSWORD`) for the FastAPI runtime connection. M-005 (DB
Initialiser) retains the existing write-capable credential.

---

## 3. Scope

**Modules touched:**
- M-005 (DB Initialiser) — `db-init/schema.sql` updated to create role and grant SELECT
- M-003 (DB Connection Manager) — `fastapi/main.py` updated to use read-only credential
- M-006 / M-007 (Nginx) — no change
- M-001, M-002, M-004, M-008 — no change

**Infrastructure touched:**
- `docker-compose.yml` — new env vars `READONLY_POSTGRES_USER` and
  `READONLY_POSTGRES_PASSWORD` added to the `fastapi` service
- `.env` — two new entries required

**Schema change:** Yes — `CREATE ROLE` + `GRANT SELECT` added to `schema.sql`.
Existing schema tables unchanged.

**Invariants affected:**
- IC-2 (Read-Only Runtime) — enforcement strengthened from code-only to
  DB-layer + code. No statement change.
- INV-D (Tier Constraint) — no change.
- No new invariants introduced.

---

## 4. Success Criteria

1. FastAPI runtime connection uses `READONLY_POSTGRES_USER` credentials.
2. A direct attempt to execute `INSERT`, `UPDATE`, or `DELETE` via the
   FastAPI runtime credential is rejected by Postgres with a permission error.
3. All existing API responses continue to return correct data (IC-3 unaffected).
4. DB initialiser retains write capability — schema and seed execute successfully
   on a clean volume.
5. Stack cold-starts correctly on `docker compose up` with the new env vars present.

---

## 5. Out of Scope

- Revoking any existing Postgres privileges beyond what is necessary for this change.
- Connection pooling (R-005 — separate enhancement).
- Any change to Nginx, the browser UI, or authentication logic.
- Any new API endpoints or response changes.

---

## 6. Classification Hypothesis

**Type A** — operates within existing trunk constraints. No new GLOBAL invariants.
IC-2 enforcement is strengthened but the invariant statement is unchanged. Schema
change is additive only (new role + grant; no table structure change). No Claude.md
amendment anticipated.

**Sign-Off Tier hypothesis:** Tier 2 — enforcement point change on IC-2.
ENH-001_VERIFICATION_CHECKLIST.md scoped to IC-2 only.

---

## 7. Dependencies

None. This enhancement is self-contained.

---

## 8. Open Questions

None. R-007 action item is fully specified: `GRANT SELECT ON customers,
risk_factors TO riskuser_readonly`. Volume teardown required on first deploy
(R-003 — `CREATE TABLE IF NOT EXISTS` skips re-run; `CREATE ROLE IF NOT EXISTS`
is idempotent but the GRANT requires the tables to exist).

---

## Engineer Sign-Off (Brief)

```
Reviewed by: Y VAISHALI RAO
Date:        11-06-2026
Brief is complete and accurate. Ready for Prompt 1 brief review in CD.
```
