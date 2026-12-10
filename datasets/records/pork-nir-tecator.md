---
id: pork-nir-tecator
name: Tecator chopped-meat NIR dataset
record_type: dataset
domains:
- food-feed-quality
status: active
host: Tecator / caret maintainer distribution
landing_page: https://topepo.github.io/caret/data-sets.html
doi:
citation: "Tecator chopped-meat benchmark, distributed by caret; tecator.RData at topepo/caret commit ec5e1db836bca1086f4e2c32453b0b745fab67ae. Original source: Carnegie Mellon StatLib."
platform:
- laboratory
spectral_coverage:
- min: 850
  max: 1050
  unit: nm
  region: NIR
spectral_units:
- nm
measurement_mode:
- absorbance
count: null
count_qualifier: unknown
spectral_row_count: 215
observation_count: 215
band_count: 100
reference_variables:
- name: water (moisture)
  kind: continuous
  measured: true
  unit: "%"
  note: Analytical chemistry according to provider documentation; no independent reassay.
- name: fat
  kind: continuous
  measured: true
  unit: "%"
  note: Analytical chemistry according to provider documentation; no independent reassay.
- name: protein
  kind: continuous
  measured: true
  unit: "%"
  note: Analytical chemistry according to provider documentation; no independent reassay.
access_class: open
licence: Tecator dataset permission notice (retain notice on redistribution)
download_url: https://raw.githubusercontent.com/topepo/caret/ec5e1db836bca1086f4e2c32453b0b745fab67ae/data/tecator.RData
known_gaps:
- "No dataset DOI established; the supplied 2021 paper does not establish provenance of this selected distribution."
- "215 rows include 22 repeated spectrum-target pairs; 193 unique pairs do not establish 193 independent specimens."
- "Water/fat/protein order, percent units and 850-1050 nm coverage are documented; exact wavelength coordinates and specimen IDs are absent."
- "Retain the dataset permission notice; its instrument/company acknowledgment and preprint request are distinct from the package software licence."
confidence: high
last_verified: '2026-12-02'
verification_notes: "2 December 2026: caret maintainer page and current CRAN manual reopened; original StatLib and pinned GitHub documentation retrieval failed. Saved 18 November checks cover tecator.RData at commit ec5e1db: 215x100 spectra, 215x3 targets, no missing/nonfinite values, 22 repeated pairs. Stored target names/axis coordinates and independent specimen IDs are absent. Pinned DESCRIPTION says 7.1-1, not the preparation summary 7.0-1; commit defines scope. No new numerical inspection."
part_of:
children: []
related: []
version: caret commit ec5e1db836bca1086f4e2c32453b0b745fab67ae
formats:
- RData
intensity_units: Absorbance, documented as -log10(transmittance)
---

# Tecator chopped-meat NIR dataset

The [caret maintainer page](https://topepo.github.io/caret/data-sets.html) documents near-infrared absorbance from chopped meat. This record selects the [caret RData at commit ec5e1db](https://raw.githubusercontent.com/topepo/caret/ec5e1db836bca1086f4e2c32453b0b745fab67ae/data/tecator.RData), not every later package version. The supplied 2021 [Mishra et al. paper](https://doi.org/10.1016/j.infrared.2021.103643) is related literature; it does not establish provenance of this selected distribution or a pork-only sample population.

## Evidence and limitations

Saved checks dated 18 November 2026 found 215 x 100 absorbance values and 215 x 3 references, with no missing or nonfinite cells. There are 22 repeated combined spectrum-target rows: 193 unique pairs, not verified independent specimens. Pairing follows publisher-defined row order; original specimen identifiers are unavailable.

The [CRAN manual, Tecator entry](https://cran.r-project.org/web/packages/caret/caret.pdf) describes absorbance as -log10(transmittance). Water, fat and protein are analytical-chemistry references in percent. Their names/order and 850-1050 nm range come from documentation, not stored target names or exact wavelength coordinates. The first 129 rows were originally training data.

The manual reproduces a dataset-specific permission notice: retain it when redistributing and observe its instrument/company acknowledgment and preprint request. This is not the package GPL licence or an unconditional reuse assurance. [Original StatLib](https://lib.stat.cmu.edu/datasets/tecator) retrieval failed. No files were newly downloaded or numerically inspected. The pinned DESCRIPTION says 7.1-1; the preparation copy's 7.0-1 label is not used.
