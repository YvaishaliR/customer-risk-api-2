SPRINT-001_MANIFEST.md — ready to commit

System:          Customer Risk API
Sprint:          SPRINT-001
Sprint Lead:     Vaishalirao Yellur
Date:            2026-06-11
Enhancements:    ENH-001 only (ENH-005 deferred to future sprint)

CLASSIFICATION MAP
------------------
ENH-001  Read-Only Postgres Role  INDEPENDENT

COLLISION SURFACE MAP
---------------------
Graph-derived findings:   0
Prose-derived findings:   0
Unresolved touch points:  0

WATCHPOINTS
-----------
W-001 (from Brief Advisory A-03): docker-compose.yml scope
  unlock must be recorded in ENH-001_SCOPE.md Section 3
  before build begins. Claude.md Section 3 lists
  docker-compose.yml as out-of-scope without explicit task
  instruction — task prompt for the infrastructure change
  task must explicitly list it as in scope.

W-002 (from Brief Advisory A-02): GRANT ordering in
  schema.sql must be confirmed in Phase 1 — tables must
  be created before GRANT runs. Brief Section 8 notes
  this; Phase 1 scoping should resolve it explicitly.

SPRINT-MANDATORY DRIFT ITEMS: None
  (HARNESS.sh absent — harness check skipped at CC
  initiation; no DRIFT items produced)

SYNC POINT 1: Not applicable — no Foundation enhancements.

CHAIN DEPTH: PASS