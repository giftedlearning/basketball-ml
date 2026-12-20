# README — Project: basketball-machine-learning (`SPEC-BML-001 v1.0.0 LOCKED`)

## 1. Purpose & Multi-Agent Governance Preamble (For Human, Gemini, GPT, and Claude)

This document is the **LOCKED Phase 1 Single Source of Truth (SSOT)** for the problem definition, requirements, constraints, and systems architecture of the personal-use, open-source Computer Vision Machine Learning (CVML) basketball dribble-tracking application.

### Collaboration Model

- **Human Architect / Product Owner:** Final authority on all scope, hardware, licensing, and gate approvals.
- **AI Collaborators (Gemini, GPT, Claude):** Independent parallel reviewers and design/implementation partners. All three agents unanimously confirmed `READY_FOR_V1_AFTER_DECISIONS` (`remaining_blockers_count: 0`) on `v0.5.0-draft`, and the Human Architect approved `DEC-01` through `DEC-06` to lock `v1.0.0`.

### Mandatory Rules for Downstream Phases (`STAGE-01` & `SPEC-BML-002`)

1. **Immutable IDs:** Always reference requirements, objectives, decisions, and risks by exact ID (`OBJ-*`, `REQ-*`, `ADR-*`, `HW-*`, `RISK-*`, `DEC-*`).
2. **Change Control:** Do not relax any `MUST` requirement, privacy invariant, acceptance target, or `LOCKED` ADR without explicit Human Architect approval and an incremented spec version (`v1.1.0+`).
3. **Phase Boundary:** `SPEC-BML-001` remains frozen as the Phase 1 architectural baseline. Place detailed JSON/DB schemas, local-to-authenticated ownership binding, TypeScript/Python interfaces, and `STAGE-01` test scripts in `SPEC-BML-002` and implementation docs.
4. **Public Repo Privacy Guardrail:** Because GitHub repositories for this project are public, **never** commit identifiable household footage, raw frames, private filenames, or personal metadata—keep all evaluation recordings in a separate local directory outside the repository and outside cloud-synced folders.
5. **Epistemic Hygiene:** Tag claims as `VERIFIED`, `CALCULATED`, `ESTIMATE`, or `UNVERIFIED`.
