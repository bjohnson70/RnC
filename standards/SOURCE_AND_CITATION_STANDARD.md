---
title: RnC Source of Record and Citation Standard
document_id: RNC-STD-001
version: 0.1
status: Draft
owner: RnC Repository Owner
last_updated: 2026-12-18
---

# RnC Source of Record and Citation Standard

## 1. Purpose

This standard defines how RnC stores official documentation of record and how
other RnC documents cite it.

## 2. Source of Record

A **source of record** is an unchanged copy of a document published by an
official authority, such as a federal or state regulation, statute, rule,
agency guidance, or official FAQ, stored in RnC so covered entities and business associates can rely on
what the authority published at a known time.

- Store official files unchanged. Do not edit, annotate, reformat, or
  redact an official file. Notes and interpretation belong in general
  guidance.
- Prefer the issuing authority's own publication (for example ecfr.gov,
  govinfo.gov, federalregister.gov, hhs.gov, or a state agency or
  legislature site) over third-party copies.
- Record the official URL, the retrieval date, and the edition or
  "current as of" date shown by the publisher.

## 3. Location

- `sources/federal/`: federal sources.
- `sources/state/`: state sources. When more than one state is represented,
  use a lowercase subfolder per state, for example `sources/state/california/`.
- Each source is stored in its own folder named with its Source ID and a
  short kebab-case description, for example
  `sources/federal/rnc-src-0001-hipaa-privacy-rule-45-cfr-164/`.

## 4. Source IDs

- Format: `RNC-SRC-####`, sequential, for example `RNC-SRC-0001`.
- Source IDs are stable, unique within RnC, and never reused.
- A new edition of the same official document gets a new Source ID and
  records which Source ID it supersedes. The older record becomes
  Superseded and its files stay available.

## 5. Source Folder Contents

Each source folder contains:

| File | Purpose |
| --- | --- |
| The official file(s), for example `45-cfr-164-2026-12-18.pdf` | The unchanged official document of record. |
| `SOURCE_RECORD.md` | The RnC-authored controlled record describing the source. |

Official filenames use lowercase kebab-case and end with the retrieval date
in `YYYY-MM-DD` form, because the date identifies the captured edition.

## 6. Source Record Metadata

Each `SOURCE_RECORD.md` MUST contain:

- Source ID, title, status, version, owner, last updated
- Issuing authority and jurisdiction (federal, or state name)
- Document type (regulation, statute, guidance, FAQ, enforcement action, other)
- Official citation (for example `45 CFR Part 164, Subpart C`)
- Official URL
- Publication, effective, or "current as of" date, when shown
- Retrieval date
- Stored filename(s) and SHA-256 checksum(s)
- Supersedes / Superseded By, when applicable
- Pending changes: published amendments not yet in the stored text, with
  citation, effective date, and compliance date as stated by the authority
- Redistribution or copyright note from the publisher, when stated

Use [SOURCE_RECORD_TEMPLATE.md](../templates/SOURCE_RECORD_TEMPLATE.md).

## 7. Source Register

[sources/SOURCE_REGISTER.md](../sources/SOURCE_REGISTER.md) is the
authoritative inventory of sources of record. Add or update a register row
in the same change that adds or changes a source.

## 8. Integrity

- Compute the SHA-256 checksum when the file is stored and record it.
- To check a stored file later: `sha256sum <file>` and compare.
- A checksum mismatch means the file changed and MUST be investigated before
  the source is relied on.

## 9. Citation Format

General guidance cites sources by Source ID plus the specific provision:

```text
RNC-SRC-0001, 45 CFR 164.308(a)(1)(ii)(A)
RNC-SRC-0007, Cal. Civ. Code 1798.82(a)
```

Citations SHOULD be as specific as the interpretation requires (part,
subpart, section, paragraph). Each citing document also lists the cited
Source IDs in its front matter under `sources:` so dependencies can be
found without reading every document.

## 10. Source Changes

When an official source is amended, replaced, or withdrawn:

1. Store the new edition as a new source with a new Source ID, if a copy is
   available.
2. Mark the old source record Superseded and link the replacement.
3. Find general guidance that lists the old Source ID in `sources:`
   and mark it Under Review.
4. Do the same when a pending change is recorded for a source, so
   dependent guidance is reviewed before the change takes effect.
5. Update the Source Register and Document Catalog.

## 11. Public Repository Boundary

Official government documents are generally public. Do not store documents
marked confidential, draft internal legal advice, PHI, or private
operational data under `sources/`.
