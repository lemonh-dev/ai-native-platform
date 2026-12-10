# LEMONH Documentation Roadmap

| Field | Value |
|---|---|
| Document ID | DOC-009 (working ID; registry entry to be formalized) |
| Version | 0.1.0 |
| Status | Draft — Pending Founder Approval |
| Planning horizon | Initial 10-week baseline; re-plan from evidence |

## 1. Planning principles

- Full lifecycle coverage, executed foundation-first.
- Reuse existing standards and project decisions; do not create parallel governance frameworks without a demonstrated gap.
- Markdown source first; create DOCX/PDF only for a real review, approval, or distribution need.
- Deliver a coherent, reviewable baseline at each stage.
- Do not create empty module directories. Track optional modules and their status in the Module Registry when that artifact is established.

## 2. Work packages

| Package | Indicative window | Scope / outputs | Exit condition |
|---|---|---|---|
| WP-01 Governance Foundation | Weeks 1–2 | Registry, document control, RTM, decision/approval records, risk register, repository conventions | Governance baseline reviewed; owners and approval path defined |
| WP-02 Strategy & Architecture Foundation | Weeks 2–3 | System Blueprint, product scope, architecture principles, context, capability model, security and integration boundaries | Architecture baseline reviewed; open decisions explicitly resolved or accepted |
| WP-03 Core System Specification | Weeks 3–5 | Approved capability/module specifications, platform foundations, data model, interfaces, agent/tool registry, dependency map | Design is sufficiently complete to estimate and test |
| WP-04 Engineering & Operational Readiness | Weeks 5–7 | Stack decisions, repository standards, CI/test strategy, security controls, deployment, monitoring, runbooks | Implementation readiness and quality gates are met |
| WP-05 Validation & Productization | Weeks 8–10 and ongoing | Pilot test evidence, KPI baseline, value report, operational feedback, productization and scale decision | Pilot outcome and next investment decision supported by evidence |

These are planning windows, not commitments or evidence of completion.

## 3. Proposed governance checkpoints

The following labels are planning checkpoints for this documentation roadmap. They do not replace or rename AI-NSEL gates or any gate already defined in D00.

- **DG-01 — Documentation Governance Baseline:** registry, control standard, traceability, approval path.
- **DG-02 — Architecture Baseline:** system boundary, principles, capabilities, security and integration.
- **DG-03 — Design Readiness:** data, interfaces, modules, agents, controls, acceptance criteria.
- **DG-04 — Implementation Readiness:** engineering, test, deployment, operations.
- **DG-05 — Pilot Validation:** measured quality, adoption, value, risks, and productization decision.

## 4. Foundation-first execution order

1. DOC-001 Master Document Registry.
2. DOC-002 Document Control Standard.
3. DOC-003 Requirement Traceability Matrix.
4. MAS-001 LEMONH System Blueprint.
5. ARC-001 Architecture Principles and ARC-002 System Context.
6. ARC-003 Capability Architecture and formal decision on LCAS proposal.
7. GOV-001..006 governance controls, prioritized by risk.
8. DAT-001 canonical data model and AI-001 agent/tool registry.
9. Module and platform-foundation specifications after architecture approval.
10. Engineering, operations, validation, and productization documents.

## 5. Management metrics

| Metric | Definition |
|---|---|
| Registry coverage | Required controlled documents with a registry record / all identified required documents |
| Approval coverage | Documents requiring approval with a valid approval record / documents requiring approval |
| Traceability coverage | Active requirements linked to design and acceptance / all active requirements |
| Evidence coverage | Verified claims with inspectable evidence / all claims marked Verified |
| Freshness | Controlled documents reviewed within their defined review interval |
| Change impact coverage | Changes with completed impact assessment / all material changes |

## 6. Risks and controls

- **Documentation overload:** author only documents needed by the next decision or delivery; keep later items as registry entries.
- **Conflicting standards:** maintain a single precedence hierarchy and record deviations.
- **Premature architecture lock-in:** keep unapproved module/foundation proposals explicitly provisional.
- **False completion signals:** separate Planned, Draft, Approved, Implemented, and Verified.
- **Pilot/product conflation:** scope pilot evidence to its named instance and avoid generalizing without validation.

## 7. Immediate next deliverables

After this foundation set, author MAS-001 System Blueprint and ARC-001/002. Before detailed module design, obtain an explicit decision on the LCAS 8-module / 7-foundation proposal.
