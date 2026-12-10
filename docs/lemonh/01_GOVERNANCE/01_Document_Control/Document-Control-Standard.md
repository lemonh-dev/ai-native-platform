# Document Control Standard

| Field | Value |
|---|---|
| Document ID | DOC-002 |
| Version | 0.1.0 |
| Status | Draft — Pending Founder Approval |
| Owner | Founder / Document Control Owner |
| Applies to | All controlled LEMONH documentation |

## 1. Purpose

Define a lightweight, auditable lifecycle for creating, reviewing, approving, publishing, changing, and archiving LEMONH documents.

## 2. Source-of-truth hierarchy

Apply the following precedence when sources conflict:

1. Explicit Founder decisions and approved project records.
2. Approved LEMONH policies, standards, and architecture baselines.
3. Current controlled project documents.
4. Adopted methodologies and external standards, within their stated scope.
5. External research, proposals, experiments, and AI-generated drafts.

An external framework informs LEMONH; it does not automatically override an explicit project decision.

## 3. Canonical format and repository

- Markdown is the canonical source for technical, governance, architecture, and operational documents.
- DOCX/PDF are publication derivatives where stakeholder review, signature, or distribution requires them.
- The Git repository provides version history, review, and change traceability.
- Do not maintain independent conflicting copies. Record the canonical source path in the registry.

## 4. Required document metadata

Each controlled document must include:

- Document ID and title
- Version
- Status
- Owner
- Approver (where approval is required)
- Created / updated date
- Scope and applicable system / pilot
- Related requirements, decisions, and documents
- Change history

## 5. Lifecycle

`Planned → Draft → In Review → Approved → Implemented → Verified`

Alternative terminal or holding states: `Proposed`, `Rejected`, `Superseded`, `Archived`.

Approval is a human governance action. A successful Git commit or pull request merge is not, by itself, evidence of business or policy approval unless the approval workflow explicitly defines it as such.

## 6. Review and approval

- Author checks completeness, references, and consistency before requesting review.
- Reviewer checks correctness, traceability, implementation feasibility, and risk.
- Authorized approver records an explicit decision, date, scope, and conditions.
- Approval evidence is recorded in the Approval Register / Decision Log.
- No AI agent may self-approve its own material output.

## 7. Versioning

Use semantic document versioning:

- MAJOR: approved scope, policy, architecture, or contract changes that are incompatible.
- MINOR: material additions or changes that preserve compatibility.
- PATCH: editorial corrections or clarifications without changing meaning.

Draft versions may use 0.x until the first approved baseline.

## 8. Change control

For a change to an approved document, record:
1. Change request and rationale.
2. Affected requirements, modules, interfaces, controls, tests, and downstream documents.
3. Risk and operational impact.
4. Required review and approval.
5. Updated version and change history.

## 9. AI-assisted authoring controls

AI may draft, compare, summarize, and identify inconsistencies. AI must not:
- represent a proposal as an approved decision;
- change approval status without explicit human evidence;
- infer implementation or test completion from documentation alone;
- remove historical decisions or evidence;
- authorize its own permissions or release.

## 10. Definition of Done

A document is ready for approval when it is:
- complete for its declared scope;
- consistent with higher-priority decisions;
- traceable to requirements and related artifacts;
- actionable and testable where implementation is involved;
- explicit about assumptions, risks, and unresolved decisions;
- versioned and assigned to an owner and approver.

## 11. Change history

| Version | Date | Change | Status |
|---|---|---|---|
| 0.1.0 | 2026-12-10 | Initial draft created | Pending Founder Approval |
