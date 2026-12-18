---
title: RnC General Interpretation and Best Practice Standard
document_id: RNC-STD-002
version: 0.1
status: Draft
owner: RnC Repository Owner
last_updated: 2026-12-18
---

# RnC General Interpretation and Best Practice Standard

## 1. Purpose

This standard defines how interpretations of official guidance and best-practice rules are
recorded as general guidelines for covered entities (CEs) and business
associates (BAs).

## 2. Document Types

- **Interpretation** (`guidance/interpretations/`, ID `RNC-INT-####`):
  the reading of what an official requirement means for
  general use, including scope, definitions, and how a provision applies.
- **Best practice** (`guidance/best-practices/`, ID `RNC-BP-####`): a
  general rule or recommended practice for meeting one or more
  requirements, including procedures, controls, and checklists.

Both are general guidance. Neither changes the official requirement.

## 3. Required Content

Every interpretation or best practice MUST contain:

- Document ID, title, status, version, owner, last updated
- `sources:` list of cited Source IDs
- The question or issue being addressed
- The official provisions relied on, cited per
  [SOURCE_AND_CITATION_STANDARD.md](SOURCE_AND_CITATION_STANDARD.md) section 9,
  with the SHA-256 of each source edition relied on, so a later change to
  that source can be detected by comparison
- For each provision relied on, whether it is in effect and whether
  compliance is required yet, giving the effective date and compliance date
  where they are in the future
- The general position or rule, stated plainly
- Rationale
- Applicability: which covered entities, business associates, roles, or activities it applies to
- Approval: approving authority and approval date, or "Pending"
- Review trigger or review date

Use [INTERPRETATION_TEMPLATE.md](../templates/INTERPRETATION_TEMPLATE.md) or
[BEST_PRACTICE_TEMPLATE.md](../templates/BEST_PRACTICE_TEMPLATE.md).

## 4. Lifecycle and Approval

- New general guidance starts as **Draft**.
- It becomes **Active** only when the approving authority has approved it
  and the approval is recorded in the document.
- It becomes **Under Review** when a cited source changes or is superseded
  (see [COG_ADOPTION_PROFILE.md](../governance/COG_ADOPTION_PROFILE.md),
  Project Lifecycle Extension).
- Replaced guidance becomes **Superseded** and links its replacement.
  Guidance that no longer applies becomes **Retired**. Superseded and
  retired guidance is retained in `archive/` so historical information is
  preserved. Archived material is not deleted as part of this rule.

The approving authority is the repository owner.

## 4.1 Privacy Rule Baseline

General guidance is written against the 2027 Privacy Rule requirements in
final rule 91 FR 74848, published Nov 19, 2026, effective Jan 19, 2027, with
compliance required by Jul 19, 2027. For each provision relied on, the
guidance states whether that provision is in effect and whether compliance
is required yet, and gives the effective date and compliance date where
they are in the future.

## 5. Separation from Official Text

- Quote official text only as much as needed to support the point, and cite
  it. Do not reproduce large portions of an official document.
- Label general positions as general. Do not present a
  general interpretation as the words of the issuing authority.
- If general guidance conflicts with an official source, the official
  source governs, and the guidance is marked Under Review.

## 6. AI-Assisted Drafting

Interpretations or best practices drafted with AI assistance are proposals.
They remain Draft until a person reviews the citations against the stored
official sources and the approving authority approves them.

## 7. Catalog

Every interpretation and best practice is listed in
[DOCUMENT_CATALOG.md](../DOCUMENT_CATALOG.md) with its status, version, and
cited sources.

## 8. Public Content

RnC is a public repository. Every interpretation, best practice, and recorded
decision MUST be written as a general guideline for covered entities (CEs)
and business associates (BAs).

- Do not name or describe a specific organization, including its systems,
  vendors, staff, incidents, locations, or internal practices.
- Use generic roles and examples (for example, "a CE's privacy officer" or
  "a BA that hosts records") rather than organization-specific details.
- Remove organization-specific information before a document is added, even
  while it is a Draft.
