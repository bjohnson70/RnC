---
document_id: RNC-DOCUMENT-CATALOG
title: RnC Document Catalog
status: Draft
version: 0.1
owner: RnC Repository Owner
last_updated: 2026-12-18
---

# RnC Document Catalog

This is the authoritative inventory of controlled documents in RnC.

[README.md](README.md) provides human-oriented navigation. This catalog lists
RnC-authored controlled documents. Official source documents of record are
inventoried in [sources/SOURCE_REGISTER.md](sources/SOURCE_REGISTER.md).

## Controlled Documents

| Document ID | Document | Purpose | Status | Version | Dependencies |
| --- | --- | --- | --- | --- | --- |
| RNC-DOCUMENT-CATALOG | [DOCUMENT_CATALOG.md](DOCUMENT_CATALOG.md) | Authoritative inventory of RnC controlled documents. | Draft | 0.1 | [COG-STD-004](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/DOCUMENTATION_STANDARD.md) |
| RNC-GOV-001 | [COG_ADOPTION_PROFILE.md](governance/COG_ADOPTION_PROFILE.md) | Record of the COG authorities RnC adopts by reference, pinned to a COG commit. | Draft | 0.1 | [COG-GOV-001](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/governance/SHARED_VS_PROJECT_SPECIFIC.md); [ADR-0005](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/governance/ADR-0005-reference-based-framework-adoption.md) |
| ADR-0001 | [ADR-0001-separate-sources-of-record-from-general-guidance.md](governance/ADR-0001-separate-sources-of-record-from-general-guidance.md) | Proposed decision to keep official sources and general guidance separate and linked by citation. | Draft | 0.1 | [RNC-GOV-001](governance/COG_ADOPTION_PROFILE.md) |
| ADR-0002 | [ADR-0002-repository-owner-decisions.md](governance/ADR-0002-repository-owner-decisions.md) | Repository owner decisions on approval authority, California scope, the 2027 Privacy Rule baseline, and retention of superseded and retired material. | Draft | 0.1 | [ADR-0001](governance/ADR-0001-separate-sources-of-record-from-general-guidance.md); [RNC-STD-002](standards/INTERPRETATION_STANDARD.md) |
| RNC-STD-001 | [SOURCE_AND_CITATION_STANDARD.md](standards/SOURCE_AND_CITATION_STANDARD.md) | How official sources of record are stored, identified, checked, and cited. | Draft | 0.1 | [RNC-GOV-001](governance/COG_ADOPTION_PROFILE.md); [ADR-0001](governance/ADR-0001-separate-sources-of-record-from-general-guidance.md) |
| RNC-STD-002 | [INTERPRETATION_STANDARD.md](standards/INTERPRETATION_STANDARD.md) | How general interpretations and best practices are written, cited, approved, and reviewed. | Draft | 0.1 | [RNC-STD-001](standards/SOURCE_AND_CITATION_STANDARD.md); [ADR-0001](governance/ADR-0001-separate-sources-of-record-from-general-guidance.md) |
| RNC-SRC-REGISTER | [SOURCE_REGISTER.md](sources/SOURCE_REGISTER.md) | Authoritative inventory of official source documents of record. | Draft | 0.1 | [RNC-STD-001](standards/SOURCE_AND_CITATION_STANDARD.md) |

## General Interpretations

| Document ID | Document | Question | Status | Version | Sources cited |
| --- | --- | --- | --- | --- | --- |
| _None yet_ | | | | | |

## General Best Practices

| Document ID | Document | Rule | Status | Version | Sources cited |
| --- | --- | --- | --- | --- | --- |
| _None yet_ | | | | | |

## Not Controlled Documents

[README.md](README.md), the folder READMEs, and the files in
[`templates/`](templates/) are navigation or forms, not controlled documents.
