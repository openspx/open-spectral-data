---
id: soil-surface-orientation-vnir
name: Soil surface-orientation VNIR hyperspectral dataset
record_type: dataset
domains: [soil-science]
status: draft
version: Dryad v4, version ID 281895, published 2024-03-19
host: Dryad / University of California, Riverside
doi: 10.6086/D15091
landing_page: https://datadryad.org/dataset/doi:10.6086/D15091
citation: >-
  Duro, A.; Hirmas, D.; Ajami, H. et al. (2024). Laboratory-based hyperspectral
  visible near-infrared reflectance spectral dataset of soil samples across a
  range of surface orientations. Dryad. doi:10.6086/D15091.
  Related paper: Duro et al., Topographic correction of visible near-infrared
  reflectance spectra for horizon-scale soil organic carbon mapping,
  doi:10.1002/saj2.20612.
release_date: '2024-03-19'
platform: [benchtop-imaging]
sensor:
- MSV 500 sCMOS VNIR hyperspectral camera, Middleton Spectral Vision
spectral_coverage:
- min: 400
  max: 1000
  unit: nm
  region: nominal VNIR range documented in provider README
spectral_units: [nm]
band_count: 471
measurement_mode: [reflectance]
intensity_units: relative reflectance intensity; numerical scale not inspected
preparation: >-
  Homogenised soils packed into wells; selected image pixels averaged per
  well and orientation. Released tables are image summaries, not raw cubes.
geometry: Controlled slope/aspect configurations; related measurements per soil
spatial_extent: United States source soils; laboratory imaging at UC Riverside
count: null
count_qualifier: unknown
reference_variables:
- name: OC
  kind: continuous
  unit: '% by mass, as documented'
  measured: false
  method: Inherited source references combined in authors' table-building code
  note: >-
    The code combines NEON SOC with Rutgers_TotalC and Fire_TotalC fields.
    OC is not established as an equivalent organic-carbon assay across sources;
    original analytical methods and inorganic-carbon contributions unresolved.
- name: volC
  kind: continuous
  unit: g C/cm3 implied by archived code; README instead labels percent
  measured: false
  method: Calculated as (OC/100) * HSIPackedDensity / adod in archived code
  note: Definition checked in source code only; values and units not file-verified.
- name: log10volC
  kind: continuous
  measured: false
  method: Base-10 logarithm of numerical volC in authors' code
  note: Derived target, not a separate assay; parent-variable unit conflict retained.
- name: HSIPackedDensity
  kind: continuous
  unit: g/cm3
  measured: false
  method: Soil mass divided by sample-well volume, per provider dictionary
- name: slope
  kind: continuous
  unit: degrees
  measured: false
  method: Assigned experimental surface-orientation setting
- name: aspect
  kind: continuous
  unit: degrees
  measured: false
  method: Assigned orientation; some angles transformed during authors' processing
target_variables: [OC, volC, log10volC]
access_class: open
licence: CC0-1.0
formats: [RData]
size: >-
  Provider lists 2,161,279,175 bytes across 26 files; selected uncorrected
  table 190,520,717 bytes and wavelength vector 3,040 bytes, not downloaded.
download_url: https://datadryad.org/downloads/file_stream/2973873
access_notes: >-
  Provider lists public individual-file downloads. In this review, API downloads
  for README/wavelength vector returned 401; advertised public links tested for
  README, wavelength vector and a smaller reference-spectrum table returned 403.
  No numerical files obtained; no authentication, access applications or agreements submitted.
known_gaps:
- >-
  Paper study: 681 soils/91 orientations. Broader README: 1178 packed samples,
  98 configurations, 115444 spectral rows, including 97 laboratory-standard
  samples. Counts are reported, not observed or independent-specimen counts.
- >-
  README also gives HSInumber range 1-1141; reconciliation with its broader
  sample count requires files. Primary independent count remains null.
- >-
  Documented p table contains spectra and targets together, but actual columns,
  joins, missingness, exact duplicates and wavelength coordinates are uninspected.
- >-
  Target meaning/units vary by source and conflict between README and code.
  Some targets are documented missing; no per-target population counted.
- >-
  Full paper route returned 403. Publisher-deposited abstract/metadata, provider
  README and archived author code were reviewed; full article not read here.
harmonisation_issues:
- Repeated orientations and corrected/reference variants are related measurements.
- NEON source specimens may overlap other libraries; specimen overlap unresolved.
- Laboratory-standard samples are not 97 verified independent natural soils.
confidence: medium
last_verified: '2026-12-21'
verification_notes: >-
  Dryad API/page, both v4 file-list pages and embedded README checked on
  2026-12-21; CC0 licence explicit. Selected original-form p table and wavelength
  vector identified by filename/size; attempted small downloads failed as noted.
  No RData downloaded or inspected and no observed numerical counts asserted.
  Fixed Zenodo author-code archive and GitHub tree checked; these supply scripts,
  not an alternate numerical deposit. Target merging/formulas read in archived
  code without execution. Paper identity/link and abstract checked via Crossref.
  Documentation supports a defined paired-table candidate, not modelling readiness.
---

# Soil surface-orientation VNIR hyperspectral dataset

## Summary

Experimental soil reflectance measured at controlled surface orientations for
soil-carbon/topographic-correction research. This documentation-reviewed draft
selects the uncorrected mean-spectrum table from Dryad v4; numerical files
could not be retrieved in this environment.

## Provenance and citation

The [Dryad release](https://doi.org/10.6086/D15091) links the original
[research paper](https://doi.org/10.1002/saj2.20612). Its
[current metadata](https://datadryad.org/api/v2/datasets/doi%3A10.6086%2FD15091)
identifies version 4, published 19 March 2024. Paper metadata/abstract describe
681 soils presented at 91 orientations; the broader release has a larger scope.
The [Zenodo archive](https://doi.org/10.5281/zenodo.10324288) holds author scripts,
not another inspected numerical dataset.

## Acquisition

The provider README documents MSV 500 imaging at UC Riverside, nominal
400-1000 nm coverage and 471 bands. Soil pixels were averaged per well and
orientation. Approximately 2 TB of source images are explicitly outside the
deposit and available only on request; no request was made.

## Content and reference variables

The selected `HSICalLib_b1_b30_p.RData` is documented as object `p`, with
115,444 rows and 486 columns: 471 spectral values plus properties, identifiers
and geometry. `HSICalLib_wavevec.RData` supplies documented wavelength coordinates.
These are provider descriptions, not locally counted dimensions.

The README describes 1,178 packed samples at 98 configurations, including
574 NEON, 450 Duke Farms, 57 California fire-site and 97 laboratory-standard
samples. This is distinct from the paper's 681-soil selection. The README's
HSInumber range also needs reconciliation. Repeated orientations and standard
material do not establish independent observations.

The [archived table-building script](https://zenodo.org/records/10324288/files/HSICalLib_4_intmean_to_masterintmean_to_p.R?download=1)
merges source properties by `HSInumber`, then spectra by batch/well. It combines
NEON SOC, Rutgers total carbon and fire-site total carbon into `OC`; equivalence
as organic-carbon references is not established. It calculates
`volC = (OC/100) * HSIPackedDensity / adod` and `log10volC = log10(volC)`.
The script labels volC in g/cm3, conflicting with the README's percentage label.
No formula was executed and no target pairing or unit was checked in RData.

## Access and licence

Dryad metadata explicitly states **CC0-1.0**. The
[v4 file listing](https://datadryad.org/api/v2/versions/281895/files?page=2)
lists the selected 190,520,717-byte table and 3,040-byte wavelength vector.
Provider-listed public download links were tested on small files but returned
403; API download requests returned 401. The 2.16 GB collection was not downloaded.
The author code archive's MIT licence is separate from Dryad's CC0 data terms.

## Quality and caveats

Evidence status: **Documentation reviewed; numerical retrieval blocked in this
environment**. No counts, missing values, duplicates, numerical target matches
or scientific accuracy were independently checked. The smaller 3,239,591-byte
`refI_p` candidate also failed retrieval; it is documented as a repeated
zero-slope reference representation, not a new independent sample collection.

Corrected spectra and predicted carbon/error tables are author transformations
or model outputs; they are not new independent measurements or ground truth.
The full publisher paper returned 403. No preprocessing or author model was run.

## Cross-references

Source NEON specimens may overlap other catalogue libraries, but exact specimen
matches were not established. No reciprocal parent/child relationship, extra
dataset version record or Sxx alias is introduced. GitHub/Zenodo code and all
Dryad derived tables remain supporting resources for this one collection.
