# Requirement Traceability Matrix (RTM)

| Field | Value |
|---|---|
| Document ID | DOC-003 |
| Version | 0.1.0 |
| Status | Draft — Pending Founder Approval |
| Owner | Product Owner / Systems Architect |

## 1. Purpose

Trace each material business or system requirement from its source through design, implementation, acceptance, and evidence. This initial matrix captures confirmed governance decisions and known project constraints; it is not a claim that implementation is complete.

## 2. Traceability model

`Source / Decision → Requirement → Capability / Design → Work Item → Acceptance Criterion → Evidence → Approval`

Use stable IDs. Do not mark a requirement Verified without inspectable evidence.

## 3. Initial traceability records

| ID | Source / decision | Requirement | Design / artifact | Acceptance / evidence | Status |
|---|---|---|---|---|---|
| REQ-GOV-001 | D01 | Documentation scope covers full system lifecycle | DOC-001; roadmap | Registry covers strategy through continuous improvement | Confirmed |
| REQ-GOV-002 | D02 | Markdown is canonical source; DOCX/PDF used where justified | DOC-002 | Source path and derivative relationship are recorded | Confirmed |
| REQ-GOV-003 | D03 | Existing standards and approved decisions are inherited | DOC-002; architecture baseline | Conflicts are resolved using source hierarchy | Confirmed |
| REQ-GOV-004 | D04 | Documents must be implementation-ready | Templates; architecture and engineering specifications | Each implementation artifact includes interfaces, controls, tests, and acceptance criteria as applicable | Confirmed |
| REQ-GOV-005 | D05 | Foundation work precedes dependent documentation and implementation | Documentation Roadmap | P0 dependencies are completed before dependent work proceeds | Confirmed |
| REQ-GOV-006 | D00 | D00 G01-A approval status must remain explicit | D00; Approval Register | Status remains PENDING APPROVAL until approval evidence is recorded | Open control |
| REQ-ARCH-001 | LCAS proposal | Core capability architecture must be decided before module specifications are baselined | LCAS; ARC-003; MOD-001..010 | Explicit Founder approval or recorded revision | Proposed |
| REQ-ARCH-002 | LCAS proposal | Cross-cutting platform foundations must be specified and assigned ownership | FND-001..007 | Approved architecture and measurable acceptance criteria | Proposed |
| REQ-GOV-007 | Existing project decisions | AI must not self-authorize or self-approve material actions | GOV-002; GOV-006; AI-006 | Permission tests and approval audit evidence | To be specified |
| REQ-OPS-001 | Product principles | System must preserve evidence for decisions, actions, quality, and value | DAT-003; AI-008; VAL-001 | Evidence can be traced to source, actor, timestamp, and outcome | To be specified |
| REQ-PILOT-001 | D00 | Pilot instance is identified as LEMONH-BIS-EDU-001 | Pilot charter / D00 | Pilot scope and product-wide scope are separately documented | Confirmed constraint |

## 4. Traceability rules

- One requirement may map to multiple design elements and tests.
- Every P0 requirement must have an owner and an acceptance criterion before implementation starts.
- Every release-critical requirement must have test evidence or an explicitly approved exception.
- Record source version / decision ID to prevent traceability drift.
- Status values: Draft, Proposed, Confirmed, Designed, Implemented, Verified, Deferred, Rejected.
- Confirmed means the requirement is accepted as a project constraint; it does not mean implemented.

## 5. Coverage metrics

- Source coverage = requirements with a recorded source / all active requirements.
- Design coverage = requirements linked to design / all active requirements.
- Test coverage = requirements with acceptance tests / all testable requirements.
- Evidence coverage = verified requirements with linked evidence / all requirements claimed Verified.
- Change impact coverage = changed requirements with downstream impact assessment / all changed requirements.

## 6. Next update

Expand this matrix when MAS-001, ARC-001..006, the approved LCAS baseline, data model, agent/tool registry, and engineering contracts are authored.
