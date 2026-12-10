# LEMONH Architecture Baseline & Open Decisions

| Field | Value |
|---|---|
| Document ID | ARC-000 (working baseline note) |
| Version | 0.1.0 |
| Status | Draft — Pending Founder Approval |
| Scope | Product-wide architecture; pilot-specific details remain separately scoped |

## 1. Product framing

- **Brand:** LEMONH
- **Product category:** AI-Native Business Operating Platform
- **Product vision:** Business Operating System
- **Market entry:** Business Operations Platform
- **Core intelligence:** Business Intelligence
- **Differentiation:** Evidence-driven, Human-governed, Workflow-based
- **Strategic sequence:** Internal-first → Productization → SaaS → potential distributed intelligence.

The architecture should support a founder-led, AI-first operating model while preserving human accountability and controlled autonomy.

## 2. Confirmed design principles

1. Founder-led: the accountable human retains final decision authority.
2. AI-first: use AI where it creates measurable benefit, subject to risk and control boundaries.
3. Workflow-driven: define inputs, outputs, owners, and acceptance criteria.
4. Evidence-driven: retain evidence for decisions, execution, quality, and value.
5. Human-governed: AI cannot self-authorize or self-approve material decisions.
6. Hybrid implementation: use existing tools first; custom-build only where it creates defensible advantage.
7. Modularity: separate capabilities and contracts without assuming that every module must be a microservice.
8. Lifecycle coverage: design for strategy, build, operate, measure, and improve.

## 3. Proposed capability modules — not yet approved

The following 8-module model was previously proposed for LCAS v0.1. It remains a proposal until an explicit architecture decision is recorded.

| Proposed module | Intended responsibility (high-level) |
|---|---|
| Brain | Reasoning, planning, and coordination support |
| Memory | Governed context and knowledge access |
| Connect | External systems, integrations, and tools |
| Skills | Reusable task capabilities and domain procedures |
| Gate | Policy enforcement, permissions, and approval boundaries |
| Auto | Workflow orchestration and controlled automation |
| Board | Human oversight, decisions, and operational visibility |
| Office | Work-product and business-function execution support |

Do not treat these names, boundaries, or responsibilities as frozen interfaces.

## 4. Proposed cross-cutting platform foundations — not yet approved

| Foundation | Intended concern |
|---|---|
| Agent Runtime | Agent execution lifecycle and isolation |
| Identity & Tenant | Identity, authorization context, tenant boundaries |
| Security & Secrets | Secrets, secure access, threat controls |
| Data Governance | Classification, lineage, retention, quality |
| Observability & Audit | Logs, traces, auditability, evidence |
| FinOps | Usage, cost attribution, budgets |
| DevOps & Release | Build, test, deployment, rollback |

These are proposed concerns; implementation choices and ownership remain open.

## 5. Architectural constraints and guardrails

- Gate-like policy enforcement must be independent from an agent's own decision to comply.
- Human approval is required for material actions according to risk and authority policy.
- Multi-tenancy is a design consideration; do not claim isolation controls exist until designed, implemented, and tested.
- Keep product, platform, and deployment/instance concerns distinguishable.
- Prefer modular boundaries and explicit contracts; do not default to microservices.
- Treat OpenClaw, MCP, n8n, messaging platforms, and cloud services as candidate technologies/integrations until selected through documented decisions and fit assessment.

## 6. Open decisions

| Decision ID | Question | Current status | Required evidence / next action |
|---|---|---|---|
| ADR-LH-001 | Approve, revise, or reject the proposed 8 Core Modules | Open | Founder architecture decision |
| ADR-LH-002 | Approve, revise, or reject the 7 Platform Foundations | Open | Founder architecture decision |
| ADR-LH-003 | Define precedence and operational relationship between AI-NSEL v2.1, AMD-001, and LEMONH document controls | Open | Governance mapping and conflict analysis |
| ADR-LH-004 | Confirm product / platform / deployment-instance architecture boundaries | Open | System context and container diagrams |
| ADR-LH-005 | Select implementation technologies for runtime, orchestration, integration, and storage | Open | Requirements, risk, cost, and proof-of-concept evidence |

## 7. Pilot boundary

The D00 pilot identifier `LEMONH-BIS-EDU-001` refers to a specific pilot instance. It is not synonymous with the product-wide LEMONH architecture. Pilot requirements and evidence must be tagged to the pilot and only generalized when validated.

## 8. Gate status preservation

D00 Gate G01-A remains **PENDING APPROVAL**. This document does not approve D00, LCAS, or any architecture decision. Any approval must be recorded by the authorized human with date, scope, and evidence.
