# LEMONH — Master Document Registry

| Control field | Value |
|---|---|
| Document ID | DOC-001 |
| Version | 0.1.0 |
| Status | Draft — Pending Founder Approval |
| Owner | Founder / Product Owner |
| Effective date | Not effective until approved |
| Canonical format | Markdown |
| Scope | Full System Lifecycle |

## 1. Purpose

This registry is the authoritative index of LEMONH documents. It records document identity, ownership, lifecycle status, priority, and dependencies. It does not itself approve the documents listed in it.

## 2. Confirmed documentation governance

| ID | Decision | Confirmed value |
|---|---|---|
| D01 | Scope | Full System Lifecycle |
| D02 | Format | Hybrid — Markdown source plus DOCX/PDF when useful |
| D03 | Standards | Existing standards and approved decisions are inherited |
| D04 | Detail | Implementation-ready |
| D05 | Priority | Foundation-first |

## 3. Status vocabulary

- **Existing — Review:** source exists; must be assessed before adoption.
- **Planned:** document is required but not yet authored.
- **Draft:** authored but not approved.
- **Proposed:** design option awaiting a decision.
- **Approved:** explicitly approved by the authorized human approver.
- **Implemented:** implemented and supported by evidence.
- **Verified:** acceptance criteria and evidence have been reviewed.
- **Superseded / Archived:** retained for history; not current authority.

A document cannot become Approved, Implemented, or Verified solely because an AI agent drafted it.

## 4. Registry

Priority: **P0** = foundation / critical path; **P1** = required for pilot or release; **P2** = later scale or optimization.

| ID | Document | Domain | Priority | Initial status |
|---|---|---|---|---|
| MAS-001 | [LEMONH System Blueprint](../../02_ARCHITECTURE/LEMONH-System-Blueprint-v0.1.md) | Master | P0 | Draft |
| MAS-002 | Product Vision, Mission & Positioning | Master | P0 | Existing — Review |
| MAS-003 | System Context & Boundary | Master | P0 | Planned |
| MAS-004 | Lifecycle & Operating Model | Master | P1 | Planned |
| MAS-005 | Product Roadmap | Master | P1 | Planned |
| MAS-006 | Glossary & Canonical Terms | Master | P1 | Planned |
| STR-001 | Strategy & Business Outcomes | Strategy | P0 | Existing — Review |
| STR-002 | Target Customer & Use Cases | Strategy | P1 | Planned |
| STR-003 | Value Proposition & Differentiation | Strategy | P0 | Planned |
| STR-004 | Product Scope & Non-Goals | Strategy | P0 | Planned |
| STR-005 | Business Model & Packaging | Strategy | P1 | Planned |
| STR-006 | Go-to-Market Strategy | Strategy | P2 | Planned |
| STR-007 | Competitive & Alternatives Analysis | Strategy | P2 | Planned |
| STR-008 | Product Success Metrics | Strategy | P1 | Planned |
| GOV-001 | AI Governance Policy | Governance | P0 | Existing — Review |
| GOV-002 | Human Oversight & Approval Policy | Governance | P0 | Planned |
| GOV-003 | Risk Register & Treatment Plan | Governance | P0 | Planned |
| GOV-004 | Security & Privacy Governance | Governance | P0 | Planned |
| GOV-005 | Data Governance Policy | Governance | P0 | Planned |
| GOV-006 | Agent Permission & Autonomy Policy | Governance | P0 | Planned |
| GOV-007 | Incident & Escalation Policy | Governance | P1 | Planned |
| GOV-008 | Change & Release Governance | Governance | P1 | Planned |
| GOV-009 | Audit & Evidence Retention Policy | Governance | P1 | Planned |
| GOV-010 | Third-party / Model Governance | Governance | P1 | Planned |
| DOC-001 | Master Document Registry | Document Control | P0 | Draft |
| DOC-002 | Document Control Standard | Document Control | P0 | Draft |
| DOC-003 | Requirement Traceability Matrix | Document Control | P0 | Draft |
| DOC-004 | Decision Log | Document Control | P0 | Planned |
| DOC-005 | Records & Evidence Index | Document Control | P1 | Planned |
| DOC-006 | Change Request & Impact Assessment | Document Control | P1 | Planned |
| DOC-007 | Approval Register | Document Control | P0 | Planned |
| DOC-008 | Documentation Templates & Style Guide | Document Control | P1 | Planned |
| ARC-001 | Architecture Principles | Architecture | P0 | Planned |
| ARC-002 | System Context & Container Architecture | Architecture | P0 | Planned |
| ARC-003 | Logical / Capability Architecture | Architecture | P0 | Proposed |
| ARC-004 | Runtime & Deployment Architecture | Architecture | P1 | Planned |
| ARC-005 | Integration & Interface Architecture | Architecture | P1 | Planned |
| ARC-006 | Security Architecture | Architecture | P0 | Planned |
| ARC-007 | Scalability & Multi-tenancy Architecture | Architecture | P1 | Planned |
| ARC-008 | Resilience & Recovery Architecture | Architecture | P1 | Planned |
| ARC-009 | Architecture Decision Records | Architecture | P0 | Planned |
| ARC-010 | Architecture Compliance & Fitness Functions | Architecture | P1 | Planned |
| MOD-001 | Brain Capability Specification | Core Modules | P1 | Proposed |
| MOD-002 | Memory Capability Specification | Core Modules | P1 | Proposed |
| MOD-003 | Connect Capability Specification | Core Modules | P1 | Proposed |
| MOD-004 | Skills Capability Specification | Core Modules | P1 | Proposed |
| MOD-005 | Gate Capability Specification | Core Modules | P1 | Proposed |
| MOD-006 | Auto Capability Specification | Core Modules | P1 | Proposed |
| MOD-007 | Board Capability Specification | Core Modules | P1 | Proposed |
| MOD-008 | Office Capability Specification | Core Modules | P1 | Proposed |
| MOD-009 | Module Interaction & Contracts | Core Modules | P1 | Planned |
| MOD-010 | Module Lifecycle & Extension Rules | Core Modules | P2 | Planned |
| FND-001 | Agent Runtime Foundation | Platform Foundation | P1 | Proposed |
| FND-002 | Identity & Tenant Foundation | Platform Foundation | P0 | Proposed |
| FND-003 | Security & Secrets Foundation | Platform Foundation | P0 | Proposed |
| FND-004 | Data Governance Foundation | Platform Foundation | P0 | Proposed |
| FND-005 | Observability & Audit Foundation | Platform Foundation | P1 | Proposed |
| FND-006 | FinOps Foundation | Platform Foundation | P1 | Proposed |
| FND-007 | DevOps & Release Foundation | Platform Foundation | P1 | Proposed |
| DAT-001 | Canonical Domain Data Model | Data | P0 | Planned |
| DAT-002 | Data Classification & Lifecycle | Data | P0 | Planned |
| DAT-003 | Data Lineage & Provenance | Data | P1 | Planned |
| DAT-004 | Data Quality Rules | Data | P1 | Planned |
| DAT-005 | Backup, Retention & Deletion | Data | P1 | Planned |
| AI-001 | Agent & Tool Registry | AI | P0 | Planned |
| AI-002 | Agent Role & Responsibility Model | AI | P0 | Planned |
| AI-003 | Prompt / Instruction Governance | AI | P1 | Planned |
| AI-004 | Model Selection & Routing | AI | P1 | Planned |
| AI-005 | Evaluation & Test Strategy | AI | P0 | Planned |
| AI-006 | Safety & Guardrail Specification | AI | P0 | Planned |
| AI-007 | Human Handoff & Escalation | AI | P1 | Planned |
| AI-008 | AI Observability & Quality Metrics | AI | P1 | Planned |
| ENG-001 | Technical Architecture & Stack Decision | Engineering | P0 | Planned |
| ENG-002 | Repository & Branching Strategy | Engineering | P1 | Planned |
| ENG-003 | API / Event / Tool Contracts | Engineering | P1 | Planned |
| ENG-004 | Environment & Configuration Management | Engineering | P1 | Planned |
| ENG-005 | CI/CD & Release Pipeline | Engineering | P1 | Planned |
| ENG-006 | Coding Standards & Secure Development | Engineering | P1 | Planned |
| ENG-007 | Test Plan & Automation | Engineering | P0 | Planned |
| ENG-008 | Infrastructure as Code | Engineering | P2 | Planned |
| ENG-009 | Dependency & Supply-chain Management | Engineering | P1 | Planned |
| ENG-010 | Technical Debt Register | Engineering | P2 | Planned |
| OPS-001 | Operational Model & RACI | Operations | P1 | Planned |
| OPS-002 | Incident Response SOP | Operations | P1 | Planned |
| OPS-003 | Monitoring & Alerting SOP | Operations | P1 | Planned |
| OPS-004 | Backup & Recovery SOP | Operations | P1 | Planned |
| OPS-005 | Access Review SOP | Operations | P1 | Planned |
| OPS-006 | Change & Release SOP | Operations | P1 | Planned |
| OPS-007 | Support & Service Request SOP | Operations | P2 | Planned |
| OPS-008 | Knowledge & Runbook Operations | Operations | P1 | Planned |
| OPS-009 | Vendor & Integration Operations | Operations | P2 | Planned |
| OPS-010 | Business Continuity Plan | Operations | P2 | Planned |
| COM-001 | Product Requirements Document | Product | P1 | Planned |
| COM-002 | User Journey & Experience Specification | Product | P1 | Planned |
| COM-003 | Capability Packaging & Entitlements | Product | P2 | Planned |
| COM-004 | Onboarding & Tenant Provisioning | Product | P1 | Planned |
| COM-005 | Subscription & Billing Model | Product | P2 | Planned |
| COM-006 | Service Catalog | Commercial | P1 | Planned |
| COM-007 | SLA & Support Commitments | Commercial | P2 | Planned |
| COM-008 | Customer Data & Privacy Notice | Commercial | P1 | Planned |
| COM-009 | Terms & Acceptable Use | Commercial | P1 | Planned |
| COM-010 | Customer Implementation Playbook | Commercial | P1 | Planned |
| VAL-001 | KPI & Measurement Framework | Quality / Value | P0 | Planned |
| VAL-002 | Quality Gates & Acceptance Criteria | Quality / Value | P0 | Planned |
| VAL-003 | Test Evidence & Results | Quality / Value | P1 | Planned |
| VAL-004 | Pilot Evaluation Report | Quality / Value | P1 | Planned |
| VAL-005 | Business Value & ROI Report | Quality / Value | P1 | Planned |
| VAL-006 | Risk & Control Effectiveness Review | Quality / Value | P1 | Planned |
| VAL-007 | Reliability & Performance Report | Quality / Value | P1 | Planned |
| VAL-008 | User Feedback & Adoption Report | Quality / Value | P2 | Planned |
| VAL-009 | Model / Agent Evaluation Report | Quality / Value | P1 | Planned |
| VAL-010 | Release Readiness Assessment | Quality / Value | P1 | Planned |
| IMP-001 | Continuous Improvement Backlog | Improvement | P1 | Planned |
| IMP-002 | Lessons Learned Register | Improvement | P2 | Planned |
| IMP-003 | Architecture Evolution Roadmap | Improvement | P2 | Planned |
| IMP-004 | Productization Readiness Assessment | Improvement | P1 | Planned |
| IMP-005 | Scale & Multi-tenant Readiness Plan | Improvement | P2 | Planned |
| IMP-006 | Deprecation & Migration Plan | Improvement | P2 | Planned |
| IMP-007 | Knowledge Base Improvement Plan | Improvement | P2 | Planned |
| IMP-008 | Cost Optimization Plan | Improvement | P2 | Planned |
| IMP-009 | Governance Effectiveness Review | Improvement | P1 | Planned |
| IMP-010 | Annual Strategy & Architecture Review | Improvement | P2 | Planned |

## 5. Governance rules

1. Document IDs are permanent and must never be reused.
2. Every controlled document has an owner, version, status, and approval authority.
3. Every requirement must trace to a source, design element, acceptance criterion, and evidence where applicable.
4. AI-generated content remains Draft until human review and approval.
5. Changes to approved documents require impact assessment and a recorded decision.
6. Superseded versions are retained; do not silently overwrite historical decisions.
7. Planned documents are not evidence that a capability or control exists.
8. The registry is the authoritative index; individual documents remain authoritative for their own approved subject matter.

## 6. Initial approval blockers

- Confirm the proposed 8 Core Capability Modules and 7 Platform Foundations in LCAS.
- Resolve the relationship and precedence between AI-NSEL v2.1, AMD-001, and LEMONH document controls.
- Preserve D00 Gate G01-A as PENDING APPROVAL until formally approved.
- Keep pilot `LEMONH-BIS-EDU-001` distinct from the LEMONH product-wide scope.

## 7. Review cadence

Review this registry at each governance gate, release baseline, and material scope change. Update status only when supported by an approval record or implementation evidence.
