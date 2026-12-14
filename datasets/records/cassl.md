---
id: cassl
name: Central African Soil Spectral Library (CASSL)
record_type: dataset
domains:
- soil-science
status: active
host: ETH Zurich / University of Zurich
landing_page: https://github.com/laura-summerauer/ssl-central-africa
doi:
citation: 'Summerauer et al. The central African soil spectral library: a new soil
  infrared repository and a geographical prediction analysis.'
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
- other
count: 1800
count_qualifier: gte
reference_variables:
- name: total carbon
  kind: continuous
  measured: unknown
- name: total nitrogen
  kind: continuous
  measured: unknown
- name: pH
  kind: continuous
  measured: unknown
- name: texture
  kind: continuous
  measured: unknown
- name: Al
  kind: continuous
  measured: unknown
- name: Fe
  kind: continuous
  measured: unknown
- name: Ca
  kind: continuous
  measured: unknown
- name: Mg
  kind: continuous
  measured: unknown
- name: Mn
  kind: continuous
  measured: unknown
- name: Na
  kind: continuous
  measured: unknown
- name: P
  kind: continuous
  measured: unknown
- name: K
  kind: continuous
  measured: unknown
access_class: open
licence: unknown
download_url: https://github.com/laura-summerauer/ssl-central-africa
known_gaps:
- "Original paper reports over 1800 samples, not an observed exact total. No numerical files, target completeness or joins inspected."
- "CAF and CASSL may overlap; exact specimen membership and equivalence remain unresolved and counts must not be summed."
- "Diffuse-reflectance acquisition does not establish the stored transformation of every processed repository product."
- No DOI or explicit licence in the repository prose.
- Property methods are partly named but measured-versus-derived status is not stated.
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2026-12-02: Author repository and original SOIL paper reopened; chemical references, field metadata and MIR data documented, with paper describing over 1800 samples. Exact 1800 is corrected to a lower-bound qualifier, not a recomputed count. Reflectance acquisition and processed absorbance are different stages; stored representation of every repository file remains unverified. Repository data licence, joins, target completeness and CAF overlap remain unresolved. Paper DOI is a publication identifier, not an established dataset DOI; no numerical inspection performed."
part_of:
children: []
related:
- caf
---

# CASSL: A mid-infrared soil spectral library for central Africa

The original paper describes **over 1,800 soil samples**. The record therefore uses 1,800 as a lower bound, not an exact or locally recomputed total.

Soil properties: total carbon (TC) and total nitrogen (TN), soil pH (either in H2O, KCl or CaCl2, depending on the study), texture (laser diffraction particle size analyzer), and aqua-regia-extractable macro-/micronutrients (Al, Fe, Ca, Mg, Mn, Na, P, and K)

Paper: The central African soil spectral library: a new soil infrared repository and a geographical prediction analysis.

[Download](https://github.com/laura-summerauer/ssl-central-africa)

## Evidence and limitations

The author repository identifies chemical-reference data, field metadata and MIR spectra. Soil pH uses different extraction media across studies, and texture/element methods also need to be interpreted per source. Property-level origins and units remain unresolved in this record; related preprocessing and measurements must not be counted as independent specimens.

The original paper distinguishes acquisition and processed spectra; no numerical file set was opened to establish stored signal conventions, populated targets or ID joins. CAF overlap remains unresolved. No explicit repository data licence or dataset DOI is established; the publication DOI is not substituted for a dataset identifier.

Sources: [author data/code repository](https://github.com/laura-summerauer/ssl-central-africa); [original SOIL paper](https://soil.copernicus.org/articles/7/693/2021/).
