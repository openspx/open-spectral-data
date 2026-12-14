---
id: nz-pinus-mir
name: New Zealand Pinus radiata forest soil MIR library
record_type: dataset
domains:
- soil-science
status: active
host: figshare
landing_page: https://figshare.com/articles/dataset/Soil_data_from_Pinus_radiata_forests_in_New_Zealand_FR380_trial_series/20506587/2
doi: 10.6084/m9.figshare.20506587
citation: Garrett, L. G., et al. (2022). Mid-infrared spectroscopy for planted forest
  soil and foliage nutrition predictions, New Zealand case study. Trees, Forests and
  People, 8, 100280.
platform:
- laboratory
spectral_coverage:
- min:
  max:
  unit: cm-1
  region: MIR
spectral_units:
- cm-1
measurement_mode:
- absorbance
count:
count_qualifier: unknown
reference_variables:
- name: pH
  kind: continuous
  measured: unknown
- name: total carbon
  kind: continuous
  measured: unknown
- name: total nitrogen
  kind: continuous
  measured: unknown
- name: total phosphorus
  kind: continuous
  measured: unknown
- name: available Al
  kind: continuous
  measured: unknown
- name: available Ca
  kind: continuous
  measured: unknown
- name: CEC
  kind: continuous
  measured: unknown
- name: base saturation
  kind: continuous
  measured: unknown
- name: Al
  kind: continuous
  measured: unknown
- name: Ca
  kind: continuous
  measured: unknown
- name: Fe
  kind: continuous
  measured: unknown
- name: K
  kind: continuous
  measured: unknown
- name: Mg
  kind: continuous
  measured: unknown
- name: Ni
  kind: continuous
  measured: unknown
- name: Zn
  kind: continuous
  measured: unknown
access_class: open
licence: CC-BY-4.0
download_url: https://figshare.com/articles/dataset/Soil_data_from_Pinus_radiata_forests_in_New_Zealand_FR380_trial_series/20506587/2
known_gaps:
- "Original specimen total remains unknown; OSSL reports 776 rows, not a locally counted original total."
- "Original laboratory-ID mapping and spectra-to-chemistry joins remain uninspected."
- "CC BY 4.0 is supported by saved 23 November provider metadata; original retrieval failed in this pass."
- "Property-level target origins and raw-to-standardized signal equivalence remain unverified."
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2 December 2026: OSSL PF_NZL card reopened; original Figshare and API retrieval failed. Saved 23 November original v2 metadata documents file formats, 35-site context, laboratory-ID mapping and CC BY 4.0. OSSL reports 776 rows and stored absorbance; these are not locally observed original specimen counts. No numerical spectra or chemistry joins inspected."
part_of: ossl
children: []
related: []
---

# New Zealand Pinus radiata forest soil MIR library

The [original Figshare v2 deposit](https://figshare.com/articles/dataset/Soil_data_from_Pinus_radiata_forests_in_New_Zealand_FR380_trial_series/20506587/2) accompanies the [Garrett et al. paper](https://doi.org/10.1016/j.tfp.2022.100280). Saved 23 November 2026 provider metadata describes 35 sites, CSV/XLSX tables, OPUS/ZIP spectra, a mapping between Scion and other laboratory IDs, and CC BY 4.0.

## Evidence and limitations

The reopened [OSSL PF_NZL card](https://docs.soilspectroscopy.org/datasets/PF_NZL.html) reports 776 rows and stored MIR absorbance: original 400-8000 cm-1, standardized 600-4000 cm-1. The row count is not an inspected original-source specimen count. The card reports 640 missing clay values among 776 rows, illustrating that listed properties are not complete targets for every spectrum.

Reported properties include pH, carbon, nitrogen, phosphorus, exchangeable cations and elemental totals. Their exact methods, units and independently measured/derived status must be checked in the original dictionary. Laboratory-ID mapping is needed to establish pairings; no joins or numerical file checks have been performed. Figshare retrieval failed during this pass. The paper includes foliage analyses; do not infer that every deposit file belongs to the soil-only OSSL view. Original and OSSL representations overlap.
