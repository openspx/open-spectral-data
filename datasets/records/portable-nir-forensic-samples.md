---
id: portable-nir-forensic-samples
name: Portable-NIR forensic samples
aliases:
- S37
record_type: dataset
domains:
- forensics
status: draft
host: Dataset authors / University of Amsterdam Figshare
doi: 10.21942/uva.21252300
landing_page: https://doi.org/10.21942/uva.21252300
citation: "Kranenburg, R. F., et al. (2022). Dataset of near-infrared spectral data of illicit-drugs and forensic casework samples analyzed by five portable spectrometers operating in different wavelength ranges. University of Amsterdam, Figshare v2. Dataset 10.21942/uva.21252300.v2; data paper 10.1016/j.dib.2022.108660."
platform:
- handheld
spectral_coverage:
- min: null
  max: null
  unit: nm
  region: device-dependent near-infrared
spectral_units:
- nm
measurement_mode:
- other
intensity_units: Instrument-dependent stored near-infrared signal; compare each workbook header and provider
  methods.
count: null
count_qualifier: unknown
reference_variables:
- name: component identity
  kind: categorical
  measured: false
  note: Metadata code assignment; unresolved exact joins are not promoted.
- name: salt form
  kind: categorical
  measured: false
  note: Assigned metadata identity, not an independent numerical assay; blank for 343 of 526 metadata rows in the historical audit.
target_variables:
- component identity
- salt form
access_class: open
licence: CC-BY-4.0
formats:
- xlsx
- zip
known_gaps:
- Separate metadata has 526 unique codes and 343 blank salt-form values; a successful row-code match does not guarantee every target is populated.
- Spectra finite; two within-workbook duplicate curves. Exact metadata join succeeds for 8,396/10,038
  rows; remaining code mappings unresolved. Device/raw/average rows are not independent specimens.
harmonisation_issues:
- 8,035 raw plus 2,003 averaged rows across devices; 8,396/10,038 rows match exact metadata codes. These
  are not independent specimens.
- CC BY 4.0; component identities are provider labels, not independent quantitative composition assays.
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2026-12-02: UvA institutional catalogue reopened; dataset v2 identifier and links to the Data in Brief and Forensic Chemistry papers confirmed. Direct dataset DOI and Figshare API routes were inaccessible; no fresh archive retrieval or spectrum inspection performed. Saved 2026-11-19 corrected workbook/code audit supports 48 spectral workbooks, 8035 raw plus 2003 averaged rows, finite cells, two within-workbook duplicate curves and 8396 exact code matches out of 10038 scan rows. Its separate 526-row metadata sheet is not a spectral workbook; salt form is blank in 343 metadata rows. The remaining 1642 row joins, missing labels, related devices/raw/averaged observations and device-specific signal conventions prevent blanket paired-target claims. CC BY 4.0 is retained from historical deposit metadata, not a new verification of numerical files or original assay accuracy."
related: []
part_of: null
children: []
version: Institutional Figshare v2
download_url: https://ndownloader.figshare.com/files/37664664
access_notes: 'Selected scope: Institutional Figshare v2 (https://doi.org/10.21942/uva.21252300); 48 spectral
  workbooks + metadata.xlsx. Saved audit access outcome: Inspected. CC BY 4.0; component identities are
  provider labels, not independent quantitative composition assays.'
---

# Portable-NIR forensic samples

## Summary

Portable near-infrared forensic samples are measured across instruments and supplied in raw and specimen-averaged forms. Component and salt-form metadata can be joined only where exact codes agree; devices and derived averages remain related.

## Provenance and citation

Dataset authors / University of Amsterdam Figshare. Portable-NIR forensic samples. Institutional Figshare v2. https://doi.org/10.21942/uva.21252300

Primary source: [Portable-NIR forensic samples](https://doi.org/10.21942/uva.21252300). [Institutional v2 catalogue](https://www.dare.uva.nl/id/1d2021d4-8c2a-4c83-be13-04976a2d1a15). [Data paper](https://doi.org/10.1016/j.dib.2022.108660); [related research article](https://doi.org/10.1016/j.forc.2022.100437). These paper identifiers are distinct from the dataset DOI. Selected distribution: Institutional Figshare v2 (https://doi.org/10.21942/uva.21252300); 48 spectral workbooks + metadata.xlsx. Week-one discovery alias: **S37**. Verification sources, dates and scope are stated in verification_notes; historical file checks are not described as fresh provider checks.

## Acquisition

Near-infrared. Platform: handheld. Coverage: device-dependent near-infrared: ?–? nm. Instrument-dependent stored near-infrared signal; compare each workbook header and provider methods. Experimental measurements are described by the saved source documentation; file inspection is limited to the scope below.

## Content and reference variables

Historical corrected audit found 8,035 raw plus 2,003 averaged rows across 48 spectral workbooks; 8,396/10,038 rows match exact metadata codes. The separate metadata workbook has 526 unique codes and is excluded from spectral counts. Salt form is blank in 343 metadata rows, so a code match alone does not guarantee a populated target. Scan rows are not independent specimens.

component identity: categorical, assigned. Metadata code assignment; unresolved exact joins are not promoted. salt form: categorical, assigned. Metadata identity rather than an independent numerical assay.

## Access and licence

Selected scope: Institutional Figshare v2 (https://doi.org/10.21942/uva.21252300); 48 spectral workbooks + metadata.xlsx. Saved audit access outcome: Inspected. CC BY 4.0; component identities are provider labels, not independent quantitative composition assays. Licence: **CC-BY-4.0**. Formats: xlsx, zip. Selected file route: https://ndownloader.figshare.com/files/37664664.

## Quality and caveats

Saved evidence: **Basic quality checks completed**, scope **complete**. Spectra finite; two within-workbook duplicate curves. Exact metadata join succeeds for 8,396/10,038 rows; remaining code mappings unresolved. Device/raw/average rows are not independent specimens.

**Record confidence: medium.** The dated audit supports 8,035 raw and 2,003 averaged measurement rows and 8,396 exact metadata-code matches. The remaining 1,642 joins, device-specific signal conventions and repeat/raw/average dependence prevent blanket paired-target claims; quantitative composition assays are not established. The 2026-12-02 date covers institutional catalogue verification; numerical/code checks remain historical. The corrected audit excludes metadata.xlsx from spectral totals; earlier counts that included its 526 rows are superseded. No new numerical inspection or scientific validation is claimed. CC BY 4.0; component identities are provider labels, not independent quantitative composition assays.

## Cross-references

No parent or child record is asserted. The discovery alias `S37` links this entry to the week-one shortlist.
