# RnC: Risk & Compliance

> Official sources of record. General interpretations for covered entities and business associates that cite them.

## Overview

RnC (Risk & Compliance) is the reference repository for federal and state
regulations that apply to a HIPAA Covered Entity (CE) and its Business
Associates (BA). It keeps two kinds of material clearly separate:

1. **Official documentation of record**: copies of government regulations,
   statutes, guidance, and related publications (for example, PDFs), stored
   unchanged with provenance and integrity information.
2. **General guidance**: the rules, best practices, and interpretations
   recommended for how covered entities (CEs) and business associates (BAs)
   apply that official guidance.

## Purpose

- Keep an authoritative, traceable record of the official documents that
  covered entities and business associates rely on.
- Record how covered entities and business associates interpret and apply those documents, in a
  consistent format.
- Make every interpretation traceable back to the specific official source
  and provision it relies on.
- Show when an official source has changed so dependent interpretations can
  be reviewed.

## Scope

RnC covers HIPAA and related federal and state privacy, security, and
compliance requirements for CEs and BAs, the official documents that state
them, and the general interpretations and best practices that apply
them.

### What This Project Is Not

- RnC is not legal advice, and general interpretations do not replace
  the official text. When an interpretation and an official source conflict,
  the official source governs.
- RnC does not modify official documents. A stored official copy is a record
  of what the issuing authority published.
- RnC is not a place for protected health information (PHI), confidential
  incident details, credentials, or other private operational data.
- RnC is public. Interpretations, best practices, and recorded decisions are
  written as general guidelines for covered entities (CEs) and business
  associates (BAs). They must not name or describe any specific
  organization, including its systems, staff, incidents, or internal
  practices.

## Repository Organization

- [`governance/`](governance/): how RnC adopts COG
  ([`COG_ADOPTION_PROFILE.md`](governance/COG_ADOPTION_PROFILE.md)) and
  decision records (ADRs).
- [`standards/`](standards/): RnC's own rules for source records, citations,
  and interpretations
  ([`SOURCE_AND_CITATION_STANDARD.md`](standards/SOURCE_AND_CITATION_STANDARD.md),
  [`INTERPRETATION_STANDARD.md`](standards/INTERPRETATION_STANDARD.md)).
- [`sources/`](sources/): official documentation of record, under
  [`federal/`](sources/federal/) and [`state/`](sources/state/), indexed by
  the [`SOURCE_REGISTER.md`](sources/SOURCE_REGISTER.md).
- [`guidance/`](guidance/): general
  [`interpretations/`](guidance/interpretations/) and
  [`best-practices/`](guidance/best-practices/).
- [`templates/`](templates/): starting forms for source records,
  interpretations, and best practices.
- [`archive/`](archive/): superseded and retired material kept for
  traceability, clearly marked as not current.

## Documentation and Navigation

- [Document Catalog](DOCUMENT_CATALOG.md): authoritative inventory of RnC
  controlled documents.
- [Source Register](sources/SOURCE_REGISTER.md): authoritative inventory of
  official source documents of record.
- [COG Adoption Profile](governance/COG_ADOPTION_PROFILE.md): which COG
  standards RnC adopts, pinned to a COG commit.
- [ADR-0001](governance/ADR-0001-separate-sources-of-record-from-general-guidance.md):
  the decision to separate official sources from general guidance.
- [ADR-0002](governance/ADR-0002-repository-owner-decisions.md):
  repository owner decisions on approval, California scope, the 2027
  Privacy Rule baseline, and retention.

## Relationship to COG

RnC adopts the Common Operations Guide (COG) by reference from
<https://github.com/bjohnson70/COG>, following the WAI pattern of a
`governance/COG_ADOPTION_PROFILE.md` pinned to a reviewed COG commit. COG
content is referenced, not copied.

## Authority

Official sources are authoritative for what the law or issuing agency says.
General interpretations and best practices are authoritative only for
how covered entities and business associates may apply that guidance, only after approval by the
repository owner, and only while the sources they cite remain current.

## Project Status

Initial setup (0.1.0). Structure, standards, and templates are Draft pending
review by the repository owner.

## License

See [LICENSE](LICENSE) (Apache-2.0) for repository-authored material. Official
government documents stored under `sources/` remain subject to the terms of
their issuing authority.
