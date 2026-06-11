# PROJECT_MANIFEST.md — Customer Risk API

## Frontmatter

| Field | Value |
|---|---|
| System | Customer Risk API |
| Profile | API_SERVICE |
| APPLICATION_SURFACE | API + Browser UI |
| INVARIANT_AUTHORSHIP_MODE | GOVERNED |
| METHODOLOGY_VERSION | PBVI v5.0 / BCE v1.3 |
| ONBOARDING_SOURCE | PBVI-009 brownfield onboarding |
| ONBOARDING_DATE | 2026-06-10 |
| ONBOARDING_LOG | discovery/ONBOARDING_LOG.md |
| Stack | FastAPI · Nginx · Postgres 15 · Docker Compose · Python 3.10 |

---

## Core Documents

| Artifact | Path | Version | Status | Notes |
|---|---|---|---|---|
| Architecture | `docs/ARCHITECTURE.md` | v1.0 | PRESENT | Interpretive layer over BCE artifacts |
| Invariants | `docs/INVARIANTS.md` | v1.0 | PRESENT | Dual-source: INVARIANT_CATALOGUE.md + ARCHITECTURE.md |
| Execution Plan | `docs/EXECUTION_PLAN.md` | — | PENDING | Not yet produced — first enhancement brief required |
| Execution Contract | `docs/Claude.md` | v1.0 | PRESENT | Frozen — PBVI-009 |
| Claude.md root stub | `Claude.md` | — | PRESENT | Tool-compatibility shim — not authoritative content |

---

## BCE Artifact Set

| Artifact | Path | Session | Status |
|---|---|---|---|
| Intake Summary | `discovery/INTAKE_SUMMARY.md` | Pre-extraction | PRESENT |
| Topology | `discovery/TOPOLOGY.md` | Session A | PRESENT |
| Module Contracts | `discovery/MODULE_CONTRACTS.md` | Sessions B + C | PRESENT |
| Invariant Catalogue | `discovery/INVARIANT_CATALOGUE.md` | Session D | PRESENT |
| Integration Contracts | `discovery/INTEGRATION_CONTRACTS.md` | Session E | PRESENT |
| Risk Register | `discovery/RISK_REGISTER.md` | Session E | PRESENT |
| Domain Model | `discovery/DOMAIN_MODEL.json` | Session F01 | PRESENT — sparse stub; F02/F03 not applicable (confirmed 2026-06-10) |
| System Graph | `discovery/SYSTEM_GRAPH.json` | Stage 3 | PRESENT |
| Annotation Checklist | `discovery/ANNOTATION_CHECKLIST.md` | Stage 3 | PRESENT — STAGE3-001 and STAGE3-002 RESOLVED 2026-06-09 |
| ID Registry | `discovery/ID_REGISTRY.md` | Session A | PRESENT |
| Onboarding Log | `discovery/ONBOARDING_LOG.md` | PBVI-009 | PRESENT — frozen on Section 5 sign-off |

---

## Project Governance Artifacts

| Artifact | Path | Status | Notes |
|---|---|---|---|
| Enhancement Registry | `enhancements/REGISTRY.md` | PRESENT | SPRINT-001 row added — status OPEN |
| Sprint Log | `enhancements/SPRINT-001/SPRINT-001_LOG.md` | PRESENT | Created at sprint initiation 2026-06-11 |
| Sprint Manifest | `enhancements/SPRINT-001/SPRINT-001_MANIFEST.md` | PENDING | Placeholder — produced by Prompt 2 (Collision Surface Analysis) |
| Verification Harness | `verification/HARNESS.sh` | PENDING | Produced by first sprint |
| Regression Suite | `verification/REGRESSION_SUITE.sh` | PENDING | Produced by first sprint |
| Phase 4 Gate Record | `PHASE4_GATE_RECORD.md` | PENDING | Not produced during onboarding |

---

## Sprint Index

| Sprint ID | Timebox | Sprint Lead | Enhancements | Status | Close-Out Date |
|---|---|---|---|---|---|
| SPRINT-001 | 2026-06-11 — ongoing | Vaishalirao Yellur | — | OPEN | — |

---

## Pre-Existing Planning Artifacts

The following artifacts existed prior to PBVI-009 onboarding, produced under PBVI governance before BCE. They are retained as reference and registered here. They are NOT authoritative inputs for build sessions — `docs/Claude.md` and `docs/ARCHITECTURE.md` are the authoritative sources.

| Artifact | Path | Notes |
|---|---|---|
| Requirements Brief | `Requirements_Brief.docx` | Original client brief — not modified |
| Architecture (planning) | `ARCHITECTURE.md` | Pre-onboarding planning artifact — superseded by `docs/ARCHITECTURE.md` for build purposes |
| Invariants (planning) | `INVARIANTS.md` | Pre-onboarding planning artifact — superseded by `docs/INVARIANTS.md` for build purposes |
| Execution Plan (planning) | `EXECUTION_PLAN.md` | Pre-onboarding planning artifact — pending migration or replacement via first enhancement |

---

## Key IDs

| Range | Next available |
|---|---|
| M-NNN (modules) | M-009 |
| IP-NNN (integration points) | IP-002 |
| B-NNN (boundaries) | B-005 |
| R-NNN (risk items) | R-014 |
| ENH-NNN (enhancements) | ENH-001 |

