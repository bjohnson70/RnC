---
title: Repository Owner Decisions on Approval, Scope, Privacy Rule Baseline, and Retention
document_id: ADR-0002
version: 0.1
status: Draft
owner: RnC Repository Owner
last_updated: 2026-12-18
---

# ADR-0002: Repository Owner Decisions on Approval, Scope, Privacy Rule Baseline, and Retention

## ADR Decision Status

The repository owner made these decisions. The pull request remains a
proposal until the repository owner approves the merge.

## Decision Date

2026-12-18

## Context

RnC records general guidelines for covered entities (CEs) and business
associates (BAs). Four questions were left open for the repository owner:
who approves moving general guidance from Draft to Active; whether
California law stays in scope; which Privacy Rule text general guidance
should follow; and whether the Under Review lifecycle state and the
`archive/` folder should be kept.

## Decision

- The approving authority for moving general guidance from Draft to Active
  is the repository owner.
- California law stays in scope. California candidates in the source
  register are in scope and remain candidates until they are stored.
- General guidance is written against the 2027 Privacy Rule text in final
  rule 91 FR 74848, published Nov 19, 2026, effective Jan 19, 2027, with
  compliance required by Jul 19, 2027. Guidance notes when a provision it
  relies on is not yet in effect, or not yet required for compliance.
- The Under Review lifecycle state and the `archive/` folder are confirmed.
  Superseded and retired material is kept in `archive/` so historical
  information is not lost. Archived material is not deleted as part of
  this rule.

These decisions are general guidelines for covered entities and business
associates. They do not describe any specific organization.

## Rationale

A single approving authority makes the Draft-to-Active transition clear.
Keeping California law in scope lets general guidance address state medical
privacy and breach-notice duties that may apply alongside HIPAA. Writing
against the 2027 Privacy Rule text, and noting provisions that are not yet
in effect or not yet required for compliance, keeps guidance aligned with
the published amendment and its stated dates. Under Review and `archive/`
keep a cited-source change visible and preserve historical information.

## Consequences

- General guidance becomes Active only after the repository owner approves
  it and the approval is recorded.
- California candidates stay listed in the source register until stored.
- Each interpretation and best practice records, for each provision relied
  on, whether it is in effect and whether compliance is required yet.
- Superseded and retired guidance is retained in `archive/`.

## Related Documents

- [ADR-0001](ADR-0001-separate-sources-of-record-from-general-guidance.md)
- [COG_ADOPTION_PROFILE.md](COG_ADOPTION_PROFILE.md)
- [INTERPRETATION_STANDARD.md](../standards/INTERPRETATION_STANDARD.md)
- [SOURCE_REGISTER.md](../sources/SOURCE_REGISTER.md)
- [archive/README.md](../archive/README.md)
