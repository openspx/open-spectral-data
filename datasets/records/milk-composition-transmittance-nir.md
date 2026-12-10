---
id: milk-composition-transmittance-nir
name: Milk composition near-infrared transmittance data
record_type: dataset
domains:
- food-feed-quality
status: draft
host: KU Leuven / Zenodo
doi: 10.5281/zenodo.8263430
landing_page: https://zenodo.org/records/8263430
citation: 'Milk composition near-infrared transmittance data. 10.5281/zenodo.8263430. Accompanying article:
  https://doi.org/10.1016/j.dib.2023.109767.'
version: 0.0.1
platform:
- laboratory
spectral_coverage:
- min: 960
  max: 1690
  unit: nm
  region: near-infrared
spectral_units:
- nm
measurement_mode:
- transmittance
count: 1224
count_qualifier: exact
reference_variables:
- name: Fat
  kind: continuous
  measured: unknown
  note: Paper describes a laboratory reference; exact assay, units and file columns not checked. Do not
    assume independent wet chemistry.
- name: Protein
  kind: continuous
  measured: unknown
  note: Paper describes a laboratory reference; exact assay, units and file columns not checked. Do not
    assume independent wet chemistry.
- name: Lactose
  kind: continuous
  measured: unknown
  note: Paper describes a laboratory reference; exact assay, units and file columns not checked. Do not
    assume independent wet chemistry.
- name: Urea
  kind: continuous
  measured: unknown
  note: Paper describes a laboratory reference; exact assay, units and file columns not checked. Do not
    assume independent wet chemistry.
- name: Somatic cell count
  kind: continuous
  measured: unknown
  note: Paper describes a laboratory reference; exact assay, units and file columns not checked. Do not
    assume independent wet chemistry.
target_variables:
- Fat
- Protein
- Lactose
- Urea
- Somatic cell count
access_class: open
licence: CC-BY-4.0
formats:
- csv
access_notes: Public provider route; historical retrieval barriers and evidence scope are documented below. No access requests
  submitted.
known_gaps:
- Documentation reviewed only; saved 2026-11-23 CSV request returned HTTP 403. Samples repeat animals and collection periods;
  they are not 1,224 independent herds. Confirm animal identifiers, target units/methods and distinction
  between raw detector measurements and transmittance before selection.
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2026-12-02: Zenodo 0.0.1 landing page reopened; transmittance title, named data_table.csv (11.3 MB) and CC BY 4.0 checked. Counts (1224 samples, 256 bands), collection context and target descriptions retain the saved 2026-11-23 paper-review scope; the paper route was inaccessible in this check. No numerical CSV inspected or animal/target joins recomputed. Exact assay methods, units and signal processing remain unresolved; laboratory references are not relabelled as independently measured wet chemistry. Saved 2026-11-23 CSV retrieval returned 403; no new numerical download attempted."
related: []
size: 11.3 MB reported
band_count: 256
---

# Milk composition near-infrared transmittance data

## Summary

Milk composition near-infrared transmittance data. Experimental numerical measurements are documented; the checks below establish the reviewed scope.

## Provenance and citation

[Author/provider deposit](https://zenodo.org/records/8263430). [Accompanying research/data paper](https://doi.org/10.1016/j.dib.2023.109767).

## Acquisition

Near-infrared transmittance according to the provider title and saved paper review; the numerical CSV was not inspected.

## Content and reference variables

Reported 1,224 raw-milk samples collected over eight weeks in 2017 at Hooibeekhoeve, Geel, Belgium. The paper describes 256 spectral variables and associated laboratory composition references.

Fat; Protein; Lactose; Urea; Somatic cell count. Target origins and unresolved units are specified above.

## Access and licence

Files: data_table.csv. 11.3 MB reported. Reuse: CC-BY-4.0. Public access does not remove these conditions.

## Quality and caveats

Documentation reviewed only; saved 2026-11-23 CSV request returned HTTP 403. Samples repeat animals and collection periods; they are not 1,224 independent herds. Confirm animal identifiers, target units/methods and distinction between raw detector measurements and transmittance before selection.

Provider file listing, original data paper and DOI rights reviewed. Reported sample/band counts were not recomputed; laboratory references are not relabelled as independently measured wet chemistry.

## Cross-references

The provider and research links above define the evidence scope. No parent or child relationship is asserted; no new Sxx alias is assigned.
