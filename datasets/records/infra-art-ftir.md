---
id: infra-art-ftir
name: INFRA-ART FTIR reference materials
aliases:
- S36
record_type: dataset
domains:
- art-conservation
status: draft
host: INFRA-ART / Zenodo
doi: 10.5281/zenodo.21993883
landing_page: https://zenodo.org/records/21993883
citation: Cortea, I. M. (2026). INFRA-ART FTIR Spectral Data Collection - Reference Materials. Version 1.0. Zenodo. 10.5281/zenodo.21993883.
platform:
- laboratory
spectral_coverage:
- min: 380
  max: 4000
  unit: cm-1
  region: selected FTIR raw reference materials
spectral_units:
- cm-1
measurement_mode:
- transmittance
intensity_units: percent transmittance, as declared by the preserved raw JCAMP headers
count: 1085
count_qualifier: exact
observation_count: 1085
reference_variables:
- name: material identity
  kind: categorical
  measured: false
  note: Supplier-described material identity, not independently assayed composition.
target_variables:
- material identity
access_class: open
licence: CC-BY-NC-4.0 (spectra); CC0-1.0 (metadata)
formats:
- dx
- asc
- csv
- zip
known_gaps:
- Finite signals, no duplicate spectra; % transmittance. Raw/corrected files are related; corrected numerical
  values/XRF uninspected. Identities are supplier-declared.
harmonisation_issues:
- Historical raw-FTIR audit found 1,085 spectra × 3,621 points with verified metadata/file links. The count refers to spectral records, not independently assayed material classes.
- Spectra CC BY-NC 4.0; metadata CC0, confirmed in embedded licence.
confidence: high
last_verified: '2026-12-02'
verification_notes: "2026-12-02: Zenodo release 1.0 and INFRA-ART user guidelines reopened; DOI 10.5281/zenodo.21993883, 1085 reported FTIR records, SampleID-linked raw/corrected files, archive listing and non-commercial licence checked. Saved 2026-11-19 audit supports 1085 raw spectra with 3621 points each, finite values, no exact duplicate arrays and verified metadata/file links. Saved 2026-11-23 header/licence review identifies percent transmittance and separates spectra CC BY-NC 4.0 from metadata CC0. These are historical numerical/header observations; no new files downloaded or inspected. Corrected numerical spectra and other modalities remain uninspected; supplier identities are assigned, not independently assayed."
related: []
part_of: null
children: []
version: '1.0'
band_count: 3621
download_url: https://zenodo.org/records/21993883/files/INFRA-ART_FTIR_Reference_Materials.zip?download=1
access_notes: 'Selected scope: INFRA-ART FTIR record 21993883 (https://zenodo.org/records/21993883); raw
  JCAMP + metadata subset. Saved audit access outcome: Inspected. Spectra CC BY-NC 4.0; metadata CC0,
  confirmed in embedded licence. Spectrum files are non-commercial; the CC0 metadata licence does not
  remove that restriction.'
---

# INFRA-ART FTIR reference materials

## Summary

The selected INFRA-ART FTIR release contains raw spectra linked to material metadata by explicit file fields and SampleID. Baseline-corrected versions are derived from the same measurements and must not be double-counted.

## Provenance and citation

INFRA-ART / Zenodo. INFRA-ART. Zenodo record 21993883. https://infra-art.eu/resources/user-guidelines

Primary release: [INFRA-ART FTIR v1.0](https://zenodo.org/records/21993883), DOI [10.5281/zenodo.21993883](https://doi.org/10.5281/zenodo.21993883). [Provider guidelines](https://infra-art.eu/resources/user-guidelines). Selected distribution: INFRA-ART FTIR record 21993883 (https://zenodo.org/records/21993883); raw JCAMP + metadata subset. Week-one discovery alias: **S36**. Verification sources, dates and scope are stated in verification_notes; historical file checks are not described as fresh provider checks.

## Acquisition

The wider library covers infrared, Raman and X-ray fluorescence; this selected release is ATR-FTIR only. Platform: laboratory. Coverage: selected FTIR raw reference materials: 380–4000 cm-1. The selected raw JCAMP headers declare percent transmittance; XUNITS is 1/CM. Experimental measurements are described by the saved source documentation; file inspection is limited to the scope below.

## Content and reference variables

Historical raw-FTIR audit found 1,085 spectra × 3,621 points with verified metadata/file links. The count refers to spectral records, not independently assayed material classes.

material identity: categorical; supplier-assigned identity; not independently assayed composition.

## Access and licence

Selected scope: INFRA-ART FTIR record 21993883 (https://zenodo.org/records/21993883); raw JCAMP + metadata subset. Saved audit access outcome: Inspected. Spectra CC BY-NC 4.0; metadata CC0, confirmed in embedded licence. Spectrum files are non-commercial; the CC0 metadata licence does not remove that restriction. Licence: **CC-BY-NC-4.0 (spectra); CC0-1.0 (metadata)**. Formats: raw JCAMP-DX (.dx), corrected ASCII (.asc), CSV and ZIP. Selected file route: https://zenodo.org/records/21993883/files/INFRA-ART_FTIR_Reference_Materials.zip?download=1.

## Quality and caveats

Saved evidence: **Basic quality checks completed**, scope **subset**. Finite signals, no duplicate spectra; % transmittance. Raw/corrected files are related; corrected numerical values/XRF uninspected. Identities are supplier-declared.

**Record confidence: high.** One preserved raw JCAMP header and the bundle LICENSE.txt were rechecked on 2026-11-23: the selected raw FTIR signal is percent transmittance; spectra are CC BY-NC 4.0 and metadata CC0. The 2026-11-19 audit checked all 1,085 raw spectra and SampleID/file links. Supplier identities are assigned; corrected numerical spectra and other modalities remain uninspected. The 2026-12-02 date covers reopened provider documentation; numerical and header/licence checks retain their 2026-11-19 and 2026-11-23 scopes, not new inspection or scientific validation. Spectra CC BY-NC 4.0; metadata CC0, confirmed in embedded licence.

## Cross-references

No parent or child record is asserted. The discovery alias `S36` links this entry to the week-one shortlist.
