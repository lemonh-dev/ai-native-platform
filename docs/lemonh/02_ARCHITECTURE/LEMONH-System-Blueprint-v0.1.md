# LEMONH System Blueprint v0.1

| Control field | Value |
|---|---|
| Document ID | MAS-001 |
| Version | 0.1.0 |
| Status | Draft — Pending Founder Approval |
| Document type | Master System Architecture Blueprint |
| Owner | Founder / Product Owner |
| Approver | Founder |
| Date | 2026-12-10 |
| Classification | Internal — Confidential |
| Canonical format | Markdown |
| Scope | Product-wide LEMONH platform; pilot details remain separately scoped |

> **Status notice:** This document is a proposed system blueprint. It does not approve D00, LCAS, the proposed module model, technology selections, or implementation. Draft content must not be treated as an approved policy or frozen architecture.

## 1. Executive Summary

### 1.1 Vision

LEMONH is an **AI-Native Business Operating Platform (BOS)** designed to help businesses structure, operate, govern, measure, and continuously improve their operations through AI, governed workflows, organizational knowledge, and evidence-based decisions.

LEMONH is not merely a chatbot, AI assistant, workflow automation tool, or replacement ERP. Its product vision is a configurable Business Operating System that connects business intent to controlled execution and measurable outcomes.

### 1.2 Governing philosophy

**AI executes. Humans decide. Governance controls. Data proves. Value validates.**

The platform follows five governing principles:

1. **Founder-led:** accountable humans retain final decision authority.
2. **AI-first:** use AI where it creates measurable benefit, subject to risk and control boundaries.
3. **Workflow-driven:** define inputs, outputs, ownership, preconditions, and acceptance criteria.
4. **Evidence-driven:** preserve evidence for decisions, execution, quality, and value.
5. **Human-governed:** AI cannot self-authorize or self-approve material decisions.

### 1.3 Strategic sequence

The intended strategy is:

**Internal-first → Operational Validation → Productization → SaaS.**

Validate the operating model and business value through real operations before investing in broad platform complexity.

## 2. Business Objectives and System Scope

### 2.1 Business objectives

| ID | Objective | Intended outcome |
|---|---|---|
| BO-01 | Operational Excellence | Standardized, observable, controllable operations |
| BO-02 | AI Leverage | Reduced repetitive work and improved execution capacity |
| BO-03 | Knowledge Intelligence | Governed access to organizational knowledge |
| BO-04 | Decision Intelligence | Better decisions supported by traceable evidence |
| BO-05 | Governance & Trust | Controlled AI permissions, actions, and accountability |
| BO-06 | Value Measurement | Measurable productivity, quality, cost, and business outcomes |
| BO-07 | Scalability | Reusable capabilities and configurable business instances |

### 2.2 In scope

- Business capability and operating model representation.
- Organization, identity, role, and permission concepts.
- Process, workflow, task, and work-product management.
- AI agents, skills, models, and tool orchestration.
- Knowledge and data access with provenance.
- Governance, policy enforcement, human approval, and audit.
- Operational performance and value measurement.
- Continuous improvement and capability evolution.
- Integration with external business systems.

### 2.3 Out of scope for the initial foundation

- A complete ERP, CRM, accounting, or industry-specific transactional replacement.
- Building a proprietary foundation LLM.
- Unrestricted autonomous enterprise operation.
- A public multi-vendor marketplace.
- Production-grade SaaS multi-tenancy before operational validation.
- Building every proposed module as an independent microservice.

Out-of-scope items may be reconsidered through documented business requirements and architecture decisions.

## 3. Architecture Foundation

### 3.1 Governing baselines and references

| Standard / framework | Intended role |
|---|---|
| AI-NSEL v2.1 | Inherited AI system engineering governance baseline |
| AMD-001 | Inherited architecture and design compliance baseline |
| LEMONH Core Architecture Standard (LCAS) | LEMONH-specific core architecture standard; v0.1 remains subject to approval |
| PMI-CPMAI | AI lifecycle and implementation reference |
| TOGAF | Enterprise architecture reference |
| CMMI | Process maturity and improvement reference |
| COBIT | Governance and control reference |
| NIST AI RMF | AI risk management reference |
| ISO/IEC 42001 | AI management system reference |

Existing approved standards take precedence according to their established authority. This blueprint does not redefine or replace them. Any conflict or precedence ambiguity must be resolved through a recorded governance decision.

### 3.2 Architecture principles

1. Modularity with explicit responsibilities and contracts.
2. API-first and interoperability by design.
3. Configuration over unnecessary customization.
4. Workflow-based execution rather than ad-hoc action.
5. Evidence over unsupported confidence.
6. Human accountability by default.
7. Security, privacy, and governance by design.
8. One authoritative source for each information domain.
9. Reusable Core with configurable business instances.
10. Progressive complexity; avoid premature microservices and platform features.
11. Lifecycle coverage: design, build, operate, measure, and improve.
12. Hybrid implementation: use existing tools first; custom-build only where justified by strategic advantage.

### 3.3 Architectural model

The proposed product model is:

**Shared Core + Business Capabilities + Configurable Instances**

- **Shared Core:** common platform capabilities, governance, identity, data, and execution foundations.
- **Business Capabilities:** reusable units of business ability, each with defined outcomes, processes, data, roles, controls, KPIs, and acceptance criteria.
- **Instance:** a configured deployment for a specific organization, business model, or industry.

A pilot instance is not synonymous with the product-wide platform.

## 4. Logical System Architecture

### 4.1 Architecture overview

The proposed logical architecture contains four layers, supported by cross-cutting platform foundations:

1. **Experience Layer:** human-facing interfaces, workspaces, dashboards, and decision surfaces.
2. **Intelligence Layer:** reasoning, memory/context retrieval, and reusable AI capabilities.
3. **Control & Execution Layer:** policy enforcement, authorization, workflow orchestration, and controlled execution.
4. **Business Operations Layer:** business capabilities, processes, tasks, operational records, and deliverables.

Cross-cutting foundations provide runtime, identity, security, data governance, observability, cost management, and delivery controls.

This is a logical model, not a physical deployment topology or a decision to deploy one service per box.

### 4.2 Proposed eight Core Capability Modules

The eight-module model below is inherited from the LCAS v0.1 proposal. **All module names, boundaries, responsibilities, and interfaces remain Proposed — Pending Founder Architecture Approval.**

| ID | Proposed module | Intended responsibility |
|---|---|---|
| M01 | BRAIN | Interpret requests, reason, plan, and generate proposals |
| M02 | MEMORY | Governed organizational context and knowledge retrieval |
| M03 | CONNECT | External systems, APIs, MCP, and tool connectivity |
| M04 | SKILLS | Reusable task capabilities, instructions, and domain procedures |
| M05 | GATE | Policy enforcement, authorization, risk checks, and approval boundaries |
| M06 | AUTO | Workflow orchestration and controlled automation |
| M07 | BOARD | Human interface, oversight, decisions, and operational visibility |
| M08 | OFFICE | Business work management, operational execution support, and deliverables |

#### Proposed module contracts

| Module | Inputs | Outputs |
|---|---|---|
| BRAIN | Request, context, policy constraints | Analysis, plan, proposed actions |
| MEMORY | Authorized query and identity context | Relevant knowledge, sources, provenance |
| CONNECT | Authorized integration request | External data or tool response |
| SKILLS | Task and skill specification | Structured capability execution |
| GATE | Actor, action, resource, policy, risk context | Permit, deny, or approval requirement |
| AUTO | Authorized workflow and execution context | Execution state, results, exceptions |
| BOARD | Events, decisions, KPIs, approval requests | Human review, decisions, monitoring |
| OFFICE | Business tasks and workflow outputs | Operational records and work products |

#### Boundary guardrails

- BRAIN may propose actions but does not grant itself permission.
- MEMORY must enforce access boundaries and source provenance.
- CONNECT exposes only explicitly authorized operations and data scopes.
- SKILLS define reusable capability behavior; they do not independently grant privileges.
- GATE must be an enforceable control boundary, not merely an instruction in an agent prompt.
- AUTO executes only within authorized workflow and permission constraints.
- BOARD presents control and decision surfaces but does not replace policy enforcement.
- OFFICE manages business work products and operational outcomes; authoritative transactional systems remain authoritative for their own records.

### 4.3 Proposed seven Platform Foundations

These are cross-cutting platform concerns, not seven additional business modules. Their status is **Proposed — Pending Architecture Approval**.

| ID | Foundation | Intended concern |
|---|---|---|
| F01 | Agent Runtime | Agent lifecycle, execution environment, isolation |
| F02 | Identity & Tenant | Users, roles, organizations, tenant boundaries |
| F03 | Security & Secrets | Authentication, authorization support, credentials, secrets |
| F04 | Data Governance | Classification, lineage, provenance, retention, quality |
| F05 | Observability & Audit | Logs, events, traces, audit records, evidence |
| F06 | FinOps | Model/API usage, cost attribution, budget controls |
| F07 | DevOps & Release | Versioning, testing, deployment, rollback |

### 4.4 Data–Compute–Output model

| Component | Examples |
|---|---|
| Data | Business records, organizational knowledge, policies, operational evidence |
| Compute | LLMs, agents, skills, deterministic rules, workflow engine |
| Output | Decisions, authorized actions, records, deliverables, insights |

A material operational result should make it possible to identify the source data, processing logic, actor, permissions, approval, execution result, and verification evidence.

## 5. System Operating Model

### 5.1 Standard operating lifecycle

The target lifecycle is:

**Business Request → Understand & Plan → Retrieve Context → Select Capability → Authorize → Execute → Produce Output → Review → Verify Value → Improve.**

A representative workflow is:

1. Receive a business request and identify its objective.
2. Interpret the request, constraints, and expected output.
3. Retrieve only authorized and relevant context.
4. Select an appropriate skill, agent, and workflow.
5. Evaluate policy, permissions, and risk.
6. Obtain human approval when required.
7. Execute authorized actions through controlled tools and integrations.
8. Produce the business output and operational record.
9. Verify quality, evidence, and acceptance criteria.
10. Measure outcomes and record improvement opportunities.

CONNECT is an integration capability that may be invoked at multiple points; it is not necessarily a sequential final step.

### 5.2 Workflow execution contract

Every material workflow should define at least:

- Workflow ID and version.
- Business objective and owner.
- Trigger and preconditions.
- Inputs and data classification.
- Process steps and decision rules.
- Required roles, permissions, and tool scopes.
- Human approval points and escalation rules.
- Expected outputs and acceptance criteria.
- Evidence and audit requirements.
- Exception, retry, timeout, and recovery behavior.
- KPIs and value measurement method.

### 5.3 Autonomy model

The proposed autonomy levels are:

| Level | Model | Description |
|---|---|---|
| L0 | Manual | Human performs the task |
| L1 | AI-Assisted | AI supports; human performs the action |
| L2 | Controlled Automation | AI executes explicitly delegated tasks within approved boundaries |
| L3 | Conditional Autonomy | Execution occurs under defined conditions, limits, and monitoring |
| L4 | Adaptive Autonomy | System adapts within explicitly approved governance boundaries |

**Initial design target: L2 — Controlled Automation.** This is a target, not a claim that the current system or pilot has achieved L2.

Autonomy must be granted by policy and authority, never inferred by an agent from task context.

### 5.4 Human approval policy

Human approval is required for material actions according to risk and authority policy. Examples include:

- Financial transfers and material financial transactions.
- Changes to authoritative financial or accounting records.
- External commitments or communications with material legal or commercial impact.
- Changes to identity, access privileges, or security policy.
- Changes to approved architecture, governance, or production configuration.
- High-impact legal, safety, privacy, or operational decisions.

AI may prepare evidence, analyze options, and recommend an action. It must not self-authorize, self-approve, or bypass required approval.

## 6. Data and Knowledge Architecture

### 6.1 Proposed data domains

| ID | Domain | Scope |
|---|---|---|
| D01 | Identity | Users, roles, organizations, tenant context |
| D02 | Business | Objectives, business model, capabilities |
| D03 | Process | Processes, workflows, tasks, work products |
| D04 | Knowledge | Documents, policies, SOPs, reference knowledge |
| D05 | AI | Agents, skills, models, evaluations, configurations |
| D06 | Operations | Execution records, exceptions, operational events |
| D07 | Governance | Policies, approvals, decisions, change records |
| D08 | Evidence | Sources, logs, test results, audit evidence |
| D09 | Performance | KPIs, cost, productivity, quality, business value |

### 6.2 Proposed core logical entities

Organization, Tenant, User, Role, BusinessCapability, BusinessProcess, Workflow, Task, Agent, Skill, Tool, Policy, Approval, Execution, KnowledgeAsset, Evidence, Decision, KPI, and ValueRecord.

This is a conceptual entity inventory, not a finalized physical schema.

### 6.3 Data governance requirements

1. Assign an accountable owner to each data domain.
2. Record source, provenance, and lineage where material.
3. Classify data before access, processing, or sharing.
4. Enforce access based on identity, role, purpose, and tenant context.
5. Version material data definitions and configuration.
6. Define retention, archival, deletion, and legal hold requirements.
7. Prevent use outside authorized purpose and scope.
8. Distinguish AI-generated content from verified business records.
9. Preserve the authoritative source for each transactional domain.
10. Define data quality rules and exception handling.

### 6.4 Evidence and traceability

For material decisions and actions, preserve the chain:

**Decision → Source → Analysis → Approval → Execution → Result → Verification.**

Evidence must be attributable, retrievable, appropriately protected, and retained according to policy. A log entry alone does not prove that an outcome is correct or valuable.

## 7. Security, Governance, and Risk Architecture

### 7.1 Governance hierarchy

Approved Founder decisions and approved policies are authoritative within their defined scope. Existing standards and delegated authorities apply according to their established precedence.

Drafts, proposals, AI-generated outputs, and external references do not become policy or approved decisions by being stored in the platform.

The relationship and precedence among AI-NSEL v2.1, AMD-001, and LEMONH document controls must be explicitly mapped and approved; this blueprint does not resolve that open governance issue.

### 7.2 Control domains

- Identity and Access Management.
- Role- and policy-based authorization.
- Least-privilege tool and data scopes.
- Human approval and separation of duties.
- Tenant isolation.
- Data classification and privacy controls.
- Audit trail and evidence retention.
- AI risk assessment and model evaluation.
- Incident response and escalation.
- Cost and usage control.
- Change and release governance.

### 7.3 Security principles

- Least Privilege.
- Deny by Default.
- Separation of Duties.
- Defense in Depth.
- Explicit Authorization.
- Secure Secrets Management.
- Auditable Actions.
- Fail Safely.

### 7.4 Initial risk register

| ID | Risk | Initial impact | Proposed treatment |
|---|---|---|---|
| R01 | Unauthorized AI action | Critical | Independent policy enforcement, scoped tools, approval gates |
| R02 | Incorrect AI output | High | Evaluation, verification, human review by risk |
| R03 | Data leakage | Critical | Classification, least privilege, tenant isolation, monitoring |
| R04 | Uncontrolled automation | High | Explicit autonomy limits, kill switch, exception handling |
| R05 | Excessive operating cost | Medium | Cost attribution, budgets, model routing |
| R06 | Inconsistent or stale knowledge | High | Source ownership, versioning, provenance |
| R07 | Premature complexity | High | Foundation-first delivery and architecture fitness review |
| R08 | Vendor dependency | Medium | Abstraction where justified, portability assessment |

Impact ratings are preliminary and require formal likelihood, impact, owner, treatment, and residual-risk assessment.

## 8. Integration and Technology Architecture

### 8.1 Integration principles

LEMONH should avoid unnecessary dependence on a single model provider or business-system vendor. Integration choices must follow business requirements, security review, cost, reliability, and operational fit.

Candidate technology categories include:

| Category | Candidate / example | Intended role |
|---|---|---|
| LLM Providers | Multiple commercial or hosted models | Reasoning and generation |
| Agent Runtime | To be evaluated | Agent execution lifecycle |
| Tool Connectivity | MCP | Standardized tool connectivity |
| System Integration | APIs, webhooks, events | System-to-system integration |
| Workflow Automation | n8n or native orchestration | Workflow execution |
| Knowledge Storage | Relational/document/vector storage | Governed knowledge and retrieval |
| Document Storage | Approved document repository | Canonical documents |
| Source Control | GitHub | Version-controlled code and documentation |

OpenClaw, MCP, n8n, and any cloud provider remain candidate technologies unless selected through a documented decision. They are not assumed mandatory or already implemented.

### 8.2 Integration contract

Each integration must define:

- Integration ID, purpose, owner, and system boundary.
- Authentication and authorization method.
- Minimum required permission scope.
- Data contract and schema version.
- Rate limits, timeout, retry, and idempotency behavior.
- Error mapping and exception handling.
- Logging, monitoring, and audit requirements.
- Data classification, retention, and privacy constraints.
- Version compatibility and deprecation policy.

An agent must receive only the smallest tool and data scope required for its authorized task.

## 9. Deployment and Environment Architecture

This section is a target design outline, not an approved infrastructure baseline.

### 9.1 Environment model

| Environment | Purpose |
|---|---|
| DEV | Development and component testing |
| TEST | Functional, security, and integration testing |
| STAGING | Pre-production validation |
| PROD | Controlled operational execution |

### 9.2 Logical deployment concerns

- User interface.
- API and application services.
- Agent runtime.
- Workflow orchestration.
- Policy and authorization enforcement.
- Model gateway.
- Operational database.
- Knowledge retrieval and storage.
- Integration services.
- Audit, logging, and monitoring.
- Secrets management.

### 9.3 Deployment requirements

1. Separate development and production credentials.
2. Never store secrets in source code or ordinary logs.
3. Version configuration and deployment artifacts.
4. Define backup, recovery, and retention.
5. Provide rollback and incident response mechanisms.
6. Monitor availability, latency, errors, usage, and cost.
7. Require quality and security gates before production release.
8. Preserve human release authority.
9. Define service-level targets only after workload and operational requirements are understood.

Cloud provider, hosting model, database engine, service topology, RTO, RPO, and availability targets remain open decisions.

## 10. Pilot Instance and Product Boundary

### 10.1 Product-wide scope

LEMONH is the product-wide AI-Native Business Operating Platform. It must remain distinct from any single industry configuration or pilot.

### 10.2 D00 pilot

The D00 identifier **LEMONH-BIS-EDU-001** identifies a specific Business & Education pilot instance. It is used to validate selected capabilities in a real operating context.

The pilot does not define the full LEMONH market, product boundary, or future industry scope. Pilot evidence may be generalized only after review and validation.

### 10.3 Explicit exclusions inherited from D00

- Do not build a proprietary foundation LLM.
- Do not replace ERP/MISA/KiotViet or other authoritative business systems by default; integrate where justified.
- Do not autonomously execute bank transfers.
- Do not autonomously modify authoritative ledgers.

The authoritative system for each transactional domain remains the system designated by the relevant business and governance owner.

### 10.4 Packaging direction

Proposed packaging model:

- **Core:** shared architecture and platform capabilities.
- **Standard:** reusable, validated capability packages.
- **Instance:** organization- and industry-specific configuration.

Packaging and entitlements require separate product and commercial decisions.

## 11. Implementation Roadmap

### 11.1 Priority order

| Priority | Focus | Intended outcome |
|---|---|---|
| P0 | Governance and architecture foundation | Controlled, coherent baseline |
| P1 | Core business capabilities and workflows | Real business process can run end-to-end |
| P2 | Data, knowledge, and AI | Context-aware, evidence-backed assistance |
| P3 | Automation and orchestration | Controlled reduction of manual work |
| P4 | Productization and SaaS scalability | Reusable commercial platform |

### 11.2 Proposed phases

**Phase 0 — Architecture Foundation (P0)**
- Confirm system purpose, scope, and boundaries.
- Establish document registry, decision log, and traceability.
- Map governing standards and approval authority.
- Define architecture principles, risk controls, and open decisions.
- Approve the architecture baseline before implementation.

**Exit evidence:** approved scope and architecture decisions, controlled document baseline, and traceability.

**Phase 1 — Core Operational Foundation (P1)**
- Establish identity and permission concepts.
- Define knowledge ownership and access.
- Specify a complete business workflow.
- Define task, execution, approval, and evidence records.
- Provide a human review and operational visibility surface.

**Exit evidence:** one workflow can be managed end-to-end with accountable ownership and acceptance criteria.

**Phase 2 — AI Intelligence (P2)**
- Integrate selected model capability.
- Implement governed context retrieval.
- Establish skill and agent specifications.
- Define model and agent evaluation.
- Capture source provenance and output evidence.

**Exit evidence:** AI completes bounded tasks with measured quality and traceable sources.

**Phase 3 — Controlled Automation (P3)**
- Implement enforceable policy checks.
- Orchestrate authorized workflows.
- Integrate minimum necessary tools and APIs.
- Implement retries, exceptions, audit, and monitoring.

**Exit evidence:** authorized workflow execution is repeatable, observable, and recoverable.

**Phase 4 — Operational Validation**
- Run the pilot in real operations.
- Establish baseline and compare actual results.
- Measure productivity, quality, reliability, adoption, and cost.
- Verify business value and record lessons learned.

**Exit evidence:** evidence-backed operational value and acceptable risk.

**Phase 5 — Productization and SaaS**
- Standardize validated capability packages.
- Define instance configuration and entitlements.
- Implement and test tenant isolation.
- Establish onboarding, usage, billing, support, and service operations.
- Validate commercial and operational readiness.

**Exit evidence:** Founder-approved productization readiness assessment.

### 11.3 First validation workflow

Do not implement all proposed modules as separate projects. Validate the architecture through one vertical workflow:

**Business Request → AI Analysis → Human Approval → Controlled Execution → QA → Deliverable → Evidence.**

This workflow is intended to test module boundaries and governance end-to-end without requiring every proposed capability to be fully built.

## 12. KPI and Value Measurement

### 12.1 System-level metrics

| Dimension | KPI | Measurement concept |
|---|---|---|
| Productivity | Time Saved | Baseline effort compared with actual effort |
| Quality | Output Acceptance Rate | Accepted outputs / reviewed outputs |
| Reliability | Workflow Success Rate | Successful executions / total executions |
| Governance | Approval Compliance | Compliant actions / actions requiring approval |
| Traceability | Evidence Coverage | Evidence-backed material records / total material records |
| AI Efficiency | Cost per Task | Model and infrastructure cost per completed task |
| Automation | Automation Rate | Automated eligible tasks / eligible tasks |
| Business Value | Value Realized | Verified financial or operational impact |

Metric definitions, exclusions, data sources, owners, and reporting cadence must be specified before using them for performance claims.

### 12.2 Value realization

**Net Value = Verified Benefits − Total Operating Costs**

Verified benefits may include evidenced cost savings, capacity released, quality improvements, reduced error/rework, or attributable revenue impact.

Total operating costs should include model/API usage, infrastructure, integrations, human review, maintenance, and relevant operating overhead.

Agent count, prompt count, and workflow count are not success measures by themselves.

## 13. Architecture Quality Gates

| Gate | Focus | Minimum exit condition |
|---|---|---|
| G0 | Business Alignment | Objective, owner, scope, and expected value are clear |
| G1 | Architecture Compliance | Design conforms to approved baselines or has an approved exception |
| G2 | Security & Governance | Permissions, risk, policy, and approval boundaries are defined |
| G3 | Data & Evidence | Sources, ownership, classification, and traceability are defined |
| G4 | Functional Validation | Acceptance criteria and test evidence pass |
| G5 | Operational Readiness | Monitoring, exceptions, recovery, and ownership are ready |
| G6 | Value Validation | Baseline and outcome evidence support the value claim |

Each gate requires an owner, authorized reviewer, entry criteria, exit criteria, evidence, and decision record. AI may prepare evidence and assessments but cannot approve a gate for which human approval is required.

## 14. Non-functional Requirements

The following are proposed quality requirements. Quantitative targets must be established from workload, risk, and operating needs.

| ID | Attribute | Requirement direction |
|---|---|---|
| NFR-01 | Security | Least privilege, secure credentials, controlled access |
| NFR-02 | Reliability | Defined error handling, retry, recovery, and idempotency |
| NFR-03 | Scalability | Modular growth without unnecessary coupling |
| NFR-04 | Maintainability | Versioned modules, contracts, and configuration |
| NFR-05 | Interoperability | Documented API and integration contracts |
| NFR-06 | Traceability | End-to-end decision and execution evidence |
| NFR-07 | Performance | Workload-specific latency and throughput targets |
| NFR-08 | Availability | Service-specific availability objectives |
| NFR-09 | Cost Efficiency | Cost attribution and budget controls |
| NFR-10 | Privacy | Data minimization, purpose limitation, and access control |

## 15. Architecture Decisions and Open Issues

### 15.1 Confirmed documentation governance

The following documentation decisions are confirmed:

| ID | Decision | Confirmed value |
|---|---|---|
| D01 | Scope | Full lifecycle |
| D02 | Format | Hybrid: Markdown plus DOCX/PDF where useful |
| D03 | Standards | Inherit existing standards and approved decisions |
| D04 | Detail | Implementation-ready |
| D05 | Priority | Foundation-first |

These documentation decisions do not constitute approval of the architecture proposals below.

### 15.2 Proposed architecture decisions — pending approval

| ID | Proposal | Status |
|---|---|---|
| A01 | Eight Core Capability Modules | Proposed — Pending Founder Approval |
| A02 | Seven Platform Foundations | Proposed — Pending Founder Approval |
| A03 | Data–Compute–Output model | Proposed — Pending Founder Approval |
| A04 | L2 Controlled Automation as initial design target | Proposed — Pending Founder Approval |
| A05 | Core–Standard–Instance packaging | Proposed — Pending Founder Approval |
| A06 | Four-layer logical architecture | Proposed — Pending Founder Approval |
| A07 | Six implementation phases | Proposed — Pending Founder Approval |

### 15.3 Open architecture decisions

| ID | Question | Required next action |
|---|---|---|
| O01 | Agent runtime | Evaluate runtime options against lifecycle, isolation, and security requirements |
| O02 | Model gateway | Define provider abstraction, routing, fallback, and cost strategy |
| O03 | Data platform | Define structured, document, and retrieval storage requirements |
| O04 | Workflow engine | Compare native orchestration, n8n, and hybrid approach |
| O05 | Identity | Define identity, RBAC/authorization, and tenant model |
| O06 | Integration | Define MCP/API trust boundary and permission enforcement |
| O07 | Deployment | Decide cloud, hybrid, or self-hosted based on workload and risk |
| O08 | Multi-tenancy | Define isolation and configuration model before SaaS implementation |
| O09 | Audit | Define event, evidence, retention, and access model |
| O10 | Commercialization | Define validated packaging, usage, and service model |

Open decisions should be resolved when required by the MVP critical path; do not prematurely decide every future SaaS concern.

## 16. Acceptance Criteria

This blueprint is ready to enter detailed Architecture Specification when:

| ID | Acceptance criterion | Verification |
|---|---|---|
| AC-01 | Product vision, objectives, and boundaries are explicit | Founder review |
| AC-02 | Product-wide and pilot scopes are distinguished | Scope review |
| AC-03 | Logical architecture and component responsibilities are documented | Architecture review |
| AC-04 | Proposed module boundaries and contracts are reviewable | Module contract review |
| AC-05 | Human approval and authorization principles are explicit | Governance review |
| AC-06 | Data domains and evidence traceability are defined | Data architecture review |
| AC-07 | Integration and technology selection boundaries are explicit | Integration review |
| AC-08 | Roadmap, quality gates, and acceptance criteria are defined | Delivery review |
| AC-09 | Open decisions and risks are recorded | Decision/risk review |
| AC-10 | Approval status and authority are unambiguous | Approval register review |

Approval of this document does not automatically approve every proposal or close every open decision. Explicit approval scope must be recorded.

## 17. Documentation Governance and Traceability

### 17.1 Documentation hierarchy

The intended document relationship is:

1. D00 — Purpose & Outcome Statement.
2. LEMONH System Blueprint — product-wide system architecture overview.
3. LCAS — approved LEMONH Core Architecture Standard.
4. Architecture Decision Records — specific architecture decisions and rationale.
5. Business Capability Specifications — business outcomes, processes, data, roles, controls, KPIs.
6. Module Specifications — module responsibilities, interfaces, contracts, and dependencies.
7. Technical Specifications — implementable design.
8. Implementation and configuration.
9. Test evidence, verification, and release records.
10. Operations and continuous improvement records.

The hierarchy is subject to the approved documentation governance and existing standards.

### 17.2 Document control

Each controlled document should record:
- Document ID, title, and version.
- Status and classification.
- Owner and approver.
- Effective and review dates.
- Source references.
- Change history.
- Related requirements, decisions, architecture elements, and evidence.

The Master Document Registry is the authoritative index; each approved document remains authoritative for its own subject matter.

### 17.3 Repository structure

Use the established six top-level governance areas. Do not create new top-level folders without approval:

- `01_GOVERNANCE`
- `02_BUSINESS`
- `03_WORKFLOWS`
- `04_AI-SYSTEM`
- `05_DATA-KNOWLEDGE`
- `06_MEASUREMENT-IMPROVEMENT`

The canonical repository path for this blueprint is:

`docs/lemonh/02_ARCHITECTURE/LEMONH-System-Blueprint-v0.1.md`

## 18. Founder Review and Approval

**Proposed status:** Draft — Pending Founder Approval.

Approval authority: Founder / System Owner.

Approval must specify:
- The exact document version and scope approved.
- Whether the logical architecture is approved as a baseline.
- Which module and foundation proposals are accepted, revised, or rejected.
- Which decisions remain open.
- Effective date and review conditions.

No approval is inferred from drafting, repository commit, pull request creation, or AI recommendation.

## 19. Conclusion

LEMONH should be built as a governed operating platform that connects business intent to repeatable workflows, controlled AI execution, traceable evidence, and measurable business value.

The immediate architectural priority is to establish a coherent Core and governance baseline, then validate it through one real end-to-end business workflow. The platform should expand only when operational evidence justifies additional complexity.

**AI executes. Humans decide. Governance controls. Data proves. Value validates.**

---

## Change History

| Version | Date | Change | Status |
|---|---|---|---|
| 0.1.0 | 2026-12-10 | Initial system blueprint drafted for architecture review | Draft — Pending Founder Approval |
