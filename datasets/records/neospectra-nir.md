---
id: neospectra-nir
name: NeoSpectra handheld NIR soil spectral dataset
record_type: dataset
domains:
- soil-science
status: active
host: Zenodo
landing_page: https://zenodo.org/records/13122321
doi: 10.5281/zenodo.13122321
citation: Building a near-infrared (NIR) soil spectral dataset and predictive machine
  learning models using a handheld NIR spectrophotometer. Data in Brief (2024).
platform:
- handheld
spectral_coverage:
- min: 1350
  max: 2550
  unit: nm
  region: NIR
spectral_units:
- nm
measurement_mode:
- reflectance
count: 2106
count_qualifier: exact
reference_variables:
- name: sand
  kind: continuous
  measured: unknown
- name: silt
  kind: continuous
  measured: unknown
- name: clay
  kind: continuous
  measured: unknown
- name: CEC
  kind: continuous
  measured: unknown
- name: Ca
  kind: continuous
  measured: unknown
- name: Mg
  kind: continuous
  measured: unknown
- name: K
  kind: continuous
  measured: unknown
- name: Na
  kind: continuous
  measured: unknown
- name: CaCO3
  kind: continuous
  measured: unknown
- name: organic carbon
  kind: continuous
  measured: unknown
- name: total nitrogen
  kind: continuous
  measured: unknown
access_class: open
licence: CC-BY-4.0
download_url: https://zenodo.org/records/13122321
known_gaps:
- "Multiple scanners and repeated/averaged products refer to related soils; row counts must not be interpreted as independent samples."
- "Provider prose describes both averaged scans and retained replicate rows; numerical file structure and scanner-to-sample joins remain unchecked."
- "The 1976-sample model product labels SOC estimated after inorganic-carbon removal; it is not an independently confirmed direct carbon assay."
- "KSSL ancestry implies possible overlap with KSSL/OSSL; exact specimen overlap and per-field methods remain unresolved."
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2 December 2026: original Zenodo v1.2 description, file list and CC BY 4.0 reopened. Count 2106 is provider-reported distinct soils, not scanned rows. Repeated/averaged products, KSSL ancestry and estimated SOC are documented; provider descriptions conflict about averaging versus retained repeats. No files, units dictionary or specimen/scanner joins inspected."
part_of: ossl
children: []
related: []
---

# NeoSpectra handheld NIR soil spectral dataset

The [original v1.2 deposit](https://zenodo.org/records/13122321) reports 2106 distinct soils, nine scanners, 1350-2550 nm reflectance and CC BY 4.0. Coverage includes United States archive soils and 90 soils from Ghana, Kenya and Nigeria. Its [paper](https://doi.org/10.1016/j.dib.2024.111229) describes the collection.

## Evidence and limitations

CSV products include soil/site/NIR data, corresponding KSSL mid-infrared spectra, a units dictionary and a 1976-sample model-calibration table. R .qs files contain fitted models. The provider describes six repeat scans and averaging, but also describes retained replicate rows; check actual specimen/scanner keys before deciding row independence. This pass reviewed documentation only.

The model product describes estimated organic carbon in weight percent after inorganic-carbon removal. Other documented units include bulk density in g/cm3, texture and calcium carbonate in percent, and exchangeable potassium in cmolc/kg. These definitions do not establish every original reference field's measurement origin. KSSL ancestry implies overlap with KSSL/OSSL; paired MIR and NIR are related measurements, not independent soils. No numerical joins or missingness checks were performed in this pass.
