---
id: lf-bra
name: Farm-scale soil spectral library, Brazil (LF_BRA)
record_type: dataset
domains:
- soil-science
status: active
host: Mendeley Data
landing_page: https://data.mendeley.com/datasets/88c5kvmgbf/1
doi: 10.17632/88c5kvmgbf.1
citation: Tavares, T. R., et al. Farm-scale soil spectral library from two local farms
  in Brazil. Mendeley Data.
platform:
- laboratory
spectral_coverage:
- min:
  max:
  unit: nm
  region: VNIR
spectral_units:
- nm
measurement_mode:
- reflectance
count: 102
count_qualifier: exact
reference_variables:
- name: clay
  kind: continuous
  measured: unknown
- name: organic carbon
  kind: continuous
  measured: unknown
- name: CEC
  kind: continuous
  measured: unknown
- name: pH
  kind: continuous
  measured: unknown
- name: phosphorus
  kind: continuous
  measured: unknown
- name: potassium
  kind: continuous
  measured: unknown
- name: Ca
  kind: continuous
  measured: unknown
- name: Mg
  kind: continuous
  measured: unknown
access_class: open
licence: CC-BY-4.0
download_url: https://data.mendeley.com/datasets/88c5kvmgbf/1
known_gaps:
- "Coordinates are absent from the OSSL site table."
- "Original organic matter and OSSL organic carbon are different labels; their conversion, units and equivalence have not been verified."
- "Version 2 is the same deposit family, not an independent 102-soil collection."
- "ID alignment is provider-documented, not checked in files; current licence confirmation relies on the dated provider review."
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2 December 2026: original Mendeley v1 description reopened. Provider documents 102 soils, laboratory fertility tests and four ID-linked tab-delimited tables. Saved 23 November review records CC BY 4.0; licence not independently reconfirmed in this pass. No numerical rows inspected. Original organic matter must not be silently equated with OSSL organic carbon; v1/v2 are one deposit family."
part_of: ossl
children: []
related: []
---

# Farm-scale soil spectral library, Brazil (LF_BRA)

The [original v1 deposit](https://data.mendeley.com/datasets/88c5kvmgbf/1) describes 102 soils from two Brazilian agricultural areas. Four tab-delimited text tables contain fertility results, visible/near-infrared reflectance, X-ray fluorescence and laser-induced breakdown spectra. The VNIR component is the scope of this record; other techniques do not create additional independent soils.

## Evidence and limitations

The provider describes laboratory fertility tests and a shared ID column across all four tables. LIBS uses samples in columns; the other tables use samples in rows. This pairing is documented, not locally inspected.

Original targets include clay, organic matter, cation-exchange capacity, pH, base saturation and extractable P, K, Ca and Mg. The [OSSL representation](https://docs.soilspectroscopy.org/datasets/LF_BRA.html) instead names organic carbon; their conversion and numerical equivalence are unresolved. The front-matter carbon entry describes OSSL, not a verified original carbon assay. Units and measured/derived flags remain unresolved at field level.

[Version 2](https://data.mendeley.com/datasets/88c5kvmgbf/2) belongs to the same deposit family; do not count both releases independently. CC BY 4.0 is supported by the saved 23 November provider review, not reconfirmed licence metadata in this pass. No numerical files were inspected.
