---
id: bacteria-id
name: Bacteria-ID
aliases:
- S18
record_type: dataset
domains:
- medical-biological
status: draft
host: Author repository csho33/bacteria-ID
doi: null
landing_page: https://github.com/csho33/bacteria-ID
citation: "Ho, C.-S., Jean, N., et al. (2019). Rapid identification of pathogenic bacteria using Raman spectroscopy and deep learning. Nature Communications 10, 4927. 10.1038/s41467-019-12898-9. Author data/code repository csho33/bacteria-ID."
platform:
- laboratory
spectral_coverage:
- min: null
  max: null
  unit: cm-1
  region: Raman shift
spectral_units:
- cm-1
measurement_mode:
- other
intensity_units: Raman intensity; reference preprocessing and units require the original data documentation.
count: null
count_qualifier: unknown
reference_variables:
- name: isolate class
  kind: categorical
  measured: false
  note: Provider-assigned identity or class; not a numerical composition assay.
target_variables:
- isolate class
access_class: open
licence: unknown
formats:
- npy
- zip
known_gaps:
- Reference and clinical workflows include related isolate/patient measurements; independent-group identifiers and numerical train/test separation have not been inspected.
- Historical attempted .npy responses were HTML; Box link returned 404 and full ZIP ignored Range. Need a direct numerical pair or
  provider-defined small export to avoid full-archive download.
- No dataset DOI was established for this selected resource in the retained evidence; primary landing/download
  routes are supplied.
- No verified blanket dataset reuse licence; software/package licences do not automatically license the
  underlying measurements.
harmonisation_issues:
- No NumPy arrays retrieved; historical provider metadata reports a 628,639,018-byte ZIP
- Repository MIT coverage does not independently settle contributed-data rights.
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2026-12-02: Author repository reopened; Raman study title, 30-isolate classification demonstration, named spectrum/label NumPy pairs and clinical/reference workflows documented. Original Nature Communications paper identified as DOI 10.1038/s41467-019-12898-9, not a dataset DOI. Saved 2026-11-19 recovery audit found attempted NumPy responses were HTML, Box alternative failed and full archive metadata reported 628639018 bytes with Range ignored. These are historical access outcomes; no fresh array download, pairing check or numerical inspection performed. Repository MIT licence is not automatically an established licence for contributed measurements. Exact counts, axes, independent specimen/patient grouping, original data rights and current numerical availability remain unresolved."
related: []
part_of: null
children: []
access_notes: 'Selected scope: Author-linked Dropbox fine-tuning pair attempted; full public ZIP identified.
  Saved audit access outcome: Not inspected. Repository MIT coverage does not independently settle contributed-data
  rights.'
---

# Bacteria-ID

## Summary

Bacteria-ID is a documented Raman classification resource. Historical candidate NumPy routes returned HTML rather than arrays; neither spectra nor label pairings were verified in local files.

## Provenance and citation

Author repository csho33/bacteria-ID. Bacteria-ID. Author-linked Dropbox fine-tuning pair attempted; full public ZIP identified. https://github.com/csho33/bacteria-ID

Primary source: [Bacteria-ID](https://github.com/csho33/bacteria-ID). [Original paper, DOI 10.1038/s41467-019-12898-9](https://www.nature.com/articles/s41467-019-12898-9). The paper identifier is not a separately established dataset DOI. Selected distribution: Author-linked Dropbox fine-tuning pair attempted; full public ZIP identified. Week-one discovery alias: **S18**. Verification sources, dates and scope are stated in verification_notes; historical file checks are not described as fresh provider checks.

## Acquisition

Raman. Platform: laboratory. Coverage: Raman shift: ?–? cm-1. Raman intensity; reference preprocessing and units require the original data documentation. Experimental measurements are described by the saved source documentation; file inspection is limited to the scope below.

## Content and reference variables

No NumPy arrays inspected. The author repository describes a 30-isolate reference-classification task and separate clinical workflows; this is not a locally verified class or spectrum count. Historical metadata reports a 628,639,018-byte whole ZIP.

isolate class: categorical; provider-assigned identity/class; not a numerical composition assay.

## Access and licence

Selected scope: Author-linked Dropbox fine-tuning pair attempted; full public ZIP identified. Saved audit access outcome: Not inspected. Repository MIT coverage does not independently settle contributed-data rights. Licence: **unknown**. Formats: npy, zip. Use the primary source for the documented export or request route; no verified direct numerical download is asserted here.

## Quality and caveats

Saved evidence: **Blocked or unsuitable**, scope **none**. Historical attempted .npy responses were HTML; Box link returned 404 and full ZIP ignored Range. Need a direct numerical pair or provider-defined small export to avoid full-archive download. Historical metadata reported a 628,639,018-byte ZIP; its failed range retrieval is not a new check of current availability. The author Box alternative failed; no HTML response is counted as numerical data.

**Record confidence: medium.** The author repository identifies the Raman classification study, code and data routes. The saved attempted NumPy responses were HTML and the Box alternative failed; no spectrum/label pair was inspected. The repository software licence is not automatically a dataset licence, and current documentation does not prove file availability. The 2026-12-02 verification date covers reopened author documentation; numerical access outcomes retain their historical audit scope. Related isolate/patient measurements and train/test separation remain uninspected; no scientific validation is claimed. Repository MIT coverage does not independently settle contributed-data rights.

## Cross-references

No parent or child record is asserted. The S18 alias links this resource to the earlier discovery audit.

Review sources: [primary source 1](https://github.com/csho33/bacteria-ID).
