---
id: aut
name: Austrian NIR soil spectral library (AUT)
record_type: dataset
domains:
- soil-science
status: active
host: AGES
landing_page: https://zenodo.org/records/17941270
doi: 10.5281/zenodo.17941270
citation: Fohrafellner, J., Lippl, M., Bajraktarevic, A., Baumgarten, A., Spiegel, H.,
  Körner, R., & Sandén, T. (2026). Austrian NIR Soil Spectral Library for Soil Health
  Assessments. Earth System Science Data, 18(1), 219–229.
platform:
- laboratory
spectral_coverage:
- min: 680
  max: 2500
  unit: nm
  region: NIR
spectral_units:
- nm
measurement_mode:
- absorbance
count: 2129
count_qualifier: exact
reference_variables:
- name: organic carbon
  kind: continuous
  measured: unknown
- name: total carbon
  kind: continuous
  measured: unknown
- name: labile carbon
  kind: continuous
  measured: unknown
- name: CaCO3
  kind: continuous
  measured: unknown
- name: nitrogen
  kind: continuous
  measured: unknown
- name: phosphorus
  kind: continuous
  measured: unknown
- name: pH
  kind: continuous
  measured: unknown
- name: CEC
  kind: continuous
  measured: unknown
- name: sand
  kind: continuous
  measured: unknown
- name: silt
  kind: continuous
  measured: unknown
- name: clay
  kind: continuous
  measured: unknown
access_class: open
licence: CC-BY-4.0
download_url: https://zenodo.org/records/17941270
known_gaps:
- The ESSD article states 2,129 samples; the OSSL catalogue gives 2,131.
- Original paper describes stored absorbance; reflectance acquisition does not establish a second independent reflectance file product. OSSL equivalence remains uninspected.
- Fourteen reference-analysis columns include related quantities and alternative analyses; they are not established as fourteen independent assay targets.
- Property methods and measured-versus-derived status are not stated.
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2026-12-02: Original ESSD paper, Zenodo v4 deposit and OSSL card reopened. Original sources document 2129 soils, 680-2500 nm absorbance and fourteen reference-analysis columns; OSSL reports 2131 rows, not a recomputed equivalent count. Zenodo explicitly states CC BY 4.0, so that licence is retained rather than copying the earlier unresolved label. No numerical file inspected; source-to-OSSL identity, target completeness and property-specific origins remain unresolved. Reflectance acquisition is distinct from stored absorbance."
part_of: ossl
children: []
related: []
---

# Austrian NIR soil spectral library (AUT)

National NIR soil spectral library for soil-health assessments in Austria, 2,129 samples
(OSSL catalogue: 2,131), 680–2500 nm at 1 nm sampling intervals, as documented; sampling intervals are not instrumental resolution.

Article: Fohrafellner, J., Lippl, M., Bajraktarevic, A., Baumgarten, A., Spiegel, H.,
Körner, R., & Sandén, T. (2026). Austrian NIR Soil Spectral Library for Soil Health
Assessments. Earth System Science Data, 18(1), 219–229.
[paper link](https://essd.copernicus.org/articles/18/219/2026/)

The OSSL v1.3 release standardizes organic carbon, total carbon, CaCO₃, total nitrogen, calcium-acetate-lactate-extractable P, pH (CaCl₂), CEC (ISO 11260), and sand, silt and clay (ISO 11277).

Original source: [Zenodo record 17941270](https://zenodo.org/records/17941270). Contact: Julia Fohrafellner (AGES).

The original paper and Zenodo v4 documentation were reopened on 2026-12-02. Numerical files were not inspected; reported 2,129 soils and the OSSL 2,131-row representation remain distinct. Zenodo explicitly states CC BY 4.0.

## Evidence and limitations

The paper identifies fourteen reference-analysis columns, including related measures such as a carbon-to-clay ratio; the number of columns is not a count of independently measured targets. Original spectra are described as absorbance; reflectance was converted during acquisition/processing. Per-property origin flags remain unknown where not established in this record. No file-level missingness or specimen equivalence was checked.

Sources: [original paper](https://essd.copernicus.org/articles/18/219/2026/); [original v4 deposit](https://zenodo.org/records/17941270); [OSSL contributor card](https://docs.soilspectroscopy.org/datasets/AUT.html).
