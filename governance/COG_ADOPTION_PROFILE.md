---
title: RnC COG Adoption Profile
document_id: RNC-GOV-001
version: 0.1
status: Draft
owner: RnC Repository Owner
last_updated: 2026-12-18
---

# RnC COG Adoption Profile

## Purpose

This profile is the authoritative RnC record of which Common Operations Guide
(COG) documents this repository adopts by reference. It follows the
adoption-profile convention used by WAI
(`governance/COG_ADOPTION_PROFILE.md`) and EIB
(`DOCUMENTATION/COG_ADOPTION_PROFILE.md`).

RnC references COG. It does not copy COG content into this repository.

## COG Repository and Baseline

COG repository:

```text
https://github.com/bjohnson70/COG
```

COG has no release tags and no GitHub Releases. Until a tag is published, RnC
pins to a reviewed COG `main` commit:

```text
2af3d9773e867c9b5d53811cc6b459cfe1b1d850
```

Pin to a COG release tag when one exists. A later COG change does not take
effect in RnC until this profile is deliberately updated.

## Adoption Model

- COG is authoritative for the reusable standards identified below.
- RnC is authoritative for its compliance domain: official source records,
  the source register, citation rules, and general interpretations and
  best practices.
- Adoption does not require an identical physical layout to COG. This
  repository follows COG folder and naming conventions because it is new.

## Adopted COG Authorities

Paths are real paths in the COG repository at the pinned commit.

| COG ID | COG path | RnC use |
| --- | --- | --- |
| COG-STD-001 | `standards/REPOSITORY_STANDARD.md` | Entry point, discoverability, canonical sources, hygiene, and change discipline. |
| COG-STD-002 | `standards/NAMING_STANDARD.md` | Lowercase directories, kebab-case multi-word names, ISO dates in dated filenames, versions in metadata rather than filenames. |
| COG-STD-003 | `standards/DECISION_RECORD_STANDARD.md` | Repository-local `ADR-####` numbering and minimum ADR content. |
| COG-STD-004 | `standards/DOCUMENTATION_STANDARD.md` | Controlled-document metadata, lifecycle (Draft, Active, Superseded, Retired), catalog, references, supersession. |
| COG-STD-006 | `standards/CORE_PORTABILITY_STANDARD.md` | Reference-based adoption, evidence states, and public/private boundaries. |
| COG-GOV-001 | `governance/SHARED_VS_PROJECT_SPECIFIC.md` | Compliance-domain rules stay in RnC; shared rules stay in COG. |
| COG-DEV-002 | `development/GITHUB_WORKFLOW.md` | GitHub change discipline; AI-generated changes are proposals until reviewed. |
| ADR-0001 | `governance/ADR-0001-cog-operating-model.md` | Shared standards live in COG; project authority stays with the project. |
| ADR-0005 | `governance/ADR-0005-reference-based-framework-adoption.md` | Adopt COG by reference, with no required install or bootstrap. |

## Non-Applicable COG Authorities

| COG ID | COG path | Reason |
| --- | --- | --- |
| COG-STD-005 | `standards/INFORMATION_PRESENTATION_STANDARD.md` | Governs reports and dashboards; adopt if RnC later produces compliance reports. |
| COG-GDE-001 | `guides/PRESENTATION_DESIGN_GUIDE.md` | Advisory visual design for reports and dashboards; not needed for a document repository. |

## RnC Authorities That Remain Project-Specific

- Source-of-record handling, the source register, and citation format
  ([SOURCE_AND_CITATION_STANDARD.md](../standards/SOURCE_AND_CITATION_STANDARD.md)).
- General interpretation and best-practice rules, approval, and review
  ([INTERPRETATION_STANDARD.md](../standards/INTERPRETATION_STANDARD.md)).
- Separation of official sources from general guidance
  ([ADR-0001](ADR-0001-separate-sources-of-record-from-general-guidance.md)).
- Repository versioning (`VERSION`, currently 0.1.0).

## Project Lifecycle Extension

RnC adds one lifecycle state for general guidance only:
**Under Review**, meaning a change to a cited official source has triggered a
required review and the document should not be relied on as current until the
review is recorded. Transitions: Active to Under Review when a cited source
changes or is superseded; Under Review to Active when the reviewer confirms
or revises the document; Under Review to Superseded or Retired when the
review finds it no longer applies. This extension is documented here as
COG-STD-004 section 6 permits. The repository owner confirmed the Under
Review lifecycle state and the `archive/` folder. `archive/` keeps
superseded and retired material so historical information is preserved.
Archived material is not deleted as part of this rule.

## Local Deviations

- Official source files (for example PDFs) are exempt from COG Markdown
  filename conventions. Their filenames follow
  [SOURCE_AND_CITATION_STANDARD.md](../standards/SOURCE_AND_CITATION_STANDARD.md)
  so the issuing authority, citation, and retrieved edition are visible.
- Official source files are not controlled documents of RnC. The RnC-authored
  source record that describes each one is.

## Change Control

1. Identify the applicable COG authority and the pinned tag or commit.
2. Keep general authority where COG does not govern the subject.
3. Document a justified exception or non-applicability when needed.
4. Reference COG for shared rules instead of copying them.
5. Update this profile and [DOCUMENT_CATALOG.md](../DOCUMENT_CATALOG.md) when
   the adoption record changes.

## Related Documents

- [DOCUMENT_CATALOG.md](../DOCUMENT_CATALOG.md)
- [SOURCE_AND_CITATION_STANDARD.md](../standards/SOURCE_AND_CITATION_STANDARD.md)
- [INTERPRETATION_STANDARD.md](../standards/INTERPRETATION_STANDARD.md)
