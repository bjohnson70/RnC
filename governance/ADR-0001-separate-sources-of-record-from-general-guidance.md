---
title: Separate Official Sources of Record from General Guidance
document_id: ADR-0001
version: 0.1
status: Draft
owner: RnC Repository Owner
last_updated: 2026-12-18
---

# ADR-0001: Separate Official Sources of Record from General Guidance

## ADR Decision Status

Proposed

## Decision Date

Pending repository owner approval.

## Context

The repository owner wants RnC both to store official documentation for the
record (for example, PDFs of federal and state government documents) and to
hold the general rules recommended for best practices and
interpretation of that guidance. These two kinds of material have different
authority, different authors, and different change triggers. Mixing them
would make it hard to tell what a government authority published from what
was decided, and would make it hard to notice when a change in an
official source affects a general interpretation.

## Decision

- Store official documents unchanged under `sources/`, separated by
  jurisdiction (`sources/federal/`, `sources/state/`).
- Give every official document an RnC-authored source record
  (`RNC-SRC-####`) that captures provenance, retrieval, and integrity, and
  list every source in `sources/SOURCE_REGISTER.md`.
- Store general interpretations under `guidance/interpretations/`
  (`RNC-INT-####`) and general best practices under
  `guidance/best-practices/` (`RNC-BP-####`).
- Require every interpretation and best practice to cite the source records
  and specific provisions it relies on.
- When an official source changes, mark dependent general guidance
  Under Review rather than editing the official record in place.

## Rationale

Separation keeps authority unambiguous: the official source governs what the
law says, and general guidance governs only how covered entities and business associates may apply
it. Stable source IDs let interpretations point to official documents even
if files move. A register makes it possible to find which general
documents depend on a changed source.

## Consequences

- Adding an official document takes two steps: store the file and write its
  source record.
- General guidance cannot be marked Active without citations.
- Source changes create review work, which is intended.

## Alternatives Considered

- One combined `docs/` folder with official and general material side
  by side. Rejected because it blurs authority.
- Storing only links to official sources, not copies. Rejected because links
  can change or disappear, and the owner asked for documents of record.
  Official URLs are still recorded in each source record.

## Related Documents

- [COG_ADOPTION_PROFILE.md](COG_ADOPTION_PROFILE.md)
- [SOURCE_AND_CITATION_STANDARD.md](../standards/SOURCE_AND_CITATION_STANDARD.md)
- [INTERPRETATION_STANDARD.md](../standards/INTERPRETATION_STANDARD.md)
