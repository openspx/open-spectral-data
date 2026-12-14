---
id: ws-swind
name: Southwestern India watershed soil spectral library (WS_SWIND)
record_type: dataset
domains:
- soil-science
status: active
host: Zenodo
landing_page: https://zenodo.org/records/5675793
doi: 10.5281/zenodo.5675793
citation: Abiven, S., et al. Soil spectral library from tropical and sub-humid watersheds
  of southwestern India. Zenodo.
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
count: 189
count_qualifier: exact
reference_variables:
- name: bulk density
  kind: continuous
  measured: unknown
- name: total carbon
  kind: continuous
  measured: unknown
- name: organic carbon
  kind: continuous
  measured: unknown
- name: nitrogen
  kind: continuous
  measured: unknown
- name: pH
  kind: continuous
  measured: unknown
- name: EC
  kind: continuous
  measured: unknown
- name: CEC
  kind: continuous
  measured: unknown
- name: clay
  kind: continuous
  measured: unknown
- name: silt
  kind: continuous
  measured: unknown
- name: sand
  kind: continuous
  measured: unknown
- name: Fe
  kind: continuous
  measured: unknown
- name: Al
  kind: continuous
  measured: unknown
- name: K
  kind: continuous
  measured: unknown
- name: Na
  kind: continuous
  measured: unknown
- name: Ca
  kind: continuous
  measured: unknown
- name: P
  kind: continuous
  measured: unknown
- name: Mg
  kind: continuous
  measured: unknown
access_class: open
licence: unknown
download_url: https://zenodo.org/records/5675793
known_gaps:
- "Coordinates are absent from the OSSL site table."
- "Original licence is unconfirmed; a maintainer CC-BY badge does not establish original licence version."
- "Reported row and target coverage are documentation-based; numerical pairings and target origins remain unchecked."
- "Standardized electrical-conductivity summaries round to zero; do not infer constant or scientifically valid measurements without inspecting precision and units."
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2 December 2026: OSSL maintainer card reopened; original Zenodo retrieval failed. The card supports 189 reported rows, background-corrected MIR absorbance, method-coded targets and absent coordinate columns. Original licence, values, joins and raw-to-standardized equivalence remain uninspected; no new numerical checks."
part_of: ossl
children: []
related: []
---

# Southwestern India watershed soil spectral library (WS_SWIND)

The reopened [OSSL card](https://docs.soilspectroscopy.org/datasets/WS_SWIND.html) reports 189 rows from tropical/sub-humid watersheds. MIR values are described as background-corrected absorbance, acquired by diffuse-reflectance infrared spectroscopy. Reported original coverage is 400-4000 cm-1; OSSL standardizes 600-4000 cm-1.

## Evidence and limitations

The card lists 17 standardized properties, including density, carbon/nitrogen, pH, conductivity, cation-exchange capacity, texture and Mehlich-3-extractable elements. Documented units include mass percent, g/cm3, cmolc/kg and mg/kg. Reference-variable origin flags remain unknown because method codes do not independently verify every original assay.

The summary reports 54 missing phosphorus values, nine missing pH values and 20 missing conductivity values. Conductivity statistics round to zero; inspect numerical precision before interpreting this as a constant signal. Coordinates are absent from the listed site columns.

The [original Zenodo deposit](https://zenodo.org/records/5675793) could not be reopened in this pass. Original reuse terms remain unconfirmed; do not infer CC BY 4.0 from the maintainer badge. No original spectra, numerical joins or quality checks were inspected. OSSL and contributor records are overlapping representations, not independent collections.
