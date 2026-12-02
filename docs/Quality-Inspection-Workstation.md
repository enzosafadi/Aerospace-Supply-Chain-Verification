# Quality inspection workstation — proposed extension

Status: requirements and architecture proposal, 2 December 2026. Not implemented or validated. The existing synthetic procurement prototype remains the baseline.

## Business case
Receiving inspectors need to reconcile component identity, purchase order, approved drawing revision, supplier documentation and inspection evidence before disposition. Fragmented records create rework and traceability gaps. Measure time per inspection, completeness of evidence and missed discrepancies against an approved manual baseline; no measured benefit is claimed.

## Requirements
| ID | Proposed requirement | Acceptance criterion |
|---|---|---|
| Q01 | Intake part/serial/lot and PO, photo and document references | Missing or ambiguous identity prevents release recommendation |
| Q02 | Resolve approved specification and revision | Missing, conflicting or obsolete revision routes to review |
| Q03 | AI-assisted visible anomaly screening | Output includes evidence region, uncertainty and model version; no claim of hidden defect detection |
| Q04 | Calibrated dimensional measurements | Compare supplied measurement and uncertainty with approved tolerance; missing calibration or borderline result routes to review |
| Q05 | Certification evidence reconciliation | Match issuer, part, lot and revision; authenticity remains unverified unless authoritative evidence exists |
| Q06 | Draft non-conformance report | Evidence, rule, discrepancy, disposition recommendation and reviewer recorded |
| Q07 | Human disposition gate | Only authorized quality personnel can approve, reject or hold; AI cannot release components |
| Q08 | Audit and privacy | Record evidence references, hashes, decisions and policy versions; enforce access, retention and change history |

## Proposed workflow
```mermaid
flowchart LR
 A[Component intake] --> B[Identity and specification checks] --> C[Inspection evidence]
 C --> D[Rule checks and AI screening] --> E[Exception report] --> F{Authorized quality review}
 F -->|Approve| G[Record disposition]
 F -->|Reject or hold| H[Quarantine and reinspection]
 H --> C
```

## Agent architecture
Use a bounded inspection assistant with read-only access to approved evidence and specifications. Deterministic checks handle identifiers, tolerances and revision consistency. Vision model suggests visible anomalies only; document extraction produces structured candidate fields with source references. Validate outputs against schema; treat uploaded text as untrusted data, not instructions. Missing evidence, model failure or low confidence fails closed. Separate authorized disposition service from AI tools. Audit all approvals and evidence revisions; use independent integrity checkpoints in production. No automated airworthiness or regulatory certification.

## UI
Graphite and brushed titanium with industrial amber. Central component inspection viewport with evidence-linked markers; left intake panel; right findings and review actions; horizontal supplier-to-disposition timeline. Concept only, not a screenshot or actual inspection result.

## Validation plan (not executed)
- Identity mismatch, missing serial, obsolete specification and conflicting certificates.
- Measurement near tolerance boundary, invalid calibration, missing units.
- Labeled defect/no-defect image benchmark with independent holdout, lighting variations and out-of-distribution samples; establish acceptance thresholds with qualified quality staff.
- Malicious document instructions, unavailable model, missing evidence, unauthorized approval, replay and audit modification.
- Human usability review and release-gate bypass tests.
- All experiments use synthetic or authorized non-sensitive evidence. Production adoption requires qualified aerospace quality validation, security review and applicable customer/regulatory approval.

## Change control and gates
CC-Q01: scope extension from procurement traceability to inspection support. Requirements proposal → stakeholder approval → design/security review → synthetic implementation → independent testing → quality validation → controlled pilot. No gate is deemed passed by this document. Existing application and validation records remain unchanged.
