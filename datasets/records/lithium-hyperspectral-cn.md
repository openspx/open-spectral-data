---
id: lithium-hyperspectral-cn
name: Clay-type lithium deposit proximal hyperspectral dataset (China)
record_type: dataset
domains:
- geoscience
status: active
host: Zenodo
landing_page: https://zenodo.org/records/19142250
doi: 10.5281/zenodo.19142250
citation: "Zhang, Q., Liu, L., and Mei, J. (2026). Proximal multi-scenario SWIR hyperspectral dataset of clay-type lithium deposits from China with mineral abundances and geochemistry. Zenodo v1. doi:10.5281/zenodo.19142250."
platform:
- laboratory
- field
spectral_coverage:
- min: null
  max: null
  unit: nm
  region: SWIR
spectral_units:
- nm
measurement_mode:
- reflectance
- other
count:
count_qualifier: unknown
reference_variables:
- name: lithium
  kind: continuous
  measured: unknown
- name: geochemistry
  kind: continuous
  measured: unknown
- name: mineral abundances (XRD)
  kind: continuous
  measured: unknown
access_class: open
licence: CC-BY-4.0
download_url: https://zenodo.org/records/19142250
known_gaps:
- "Earlier approximate 960-2500 nm endpoints remain unverified; count unknown."
- "Target methods, units and numerical pairings remain unchecked."
- "Sample forms and image pixels are related observations, not independent specimen totals."
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2 December 2026: original Zenodo v1 description, file list, DOI and CC BY 4.0 checked. Numerical files, wavelength headers, target units and joins remain uninspected; outcrop radiometric correction is not final reflectance."
part_of:
children: []
related: []
version: v1
formats:
- ENVI
- CSV
- XLSX
- ZIP
intensity_units: Scenario-dependent; reflectance, relative reflectance or radiometrically corrected outcrop data
---

# Clay-type lithium deposit proximal hyperspectral dataset (China)

The [author deposit](https://zenodo.org/records/19142250) covers powder, drill cores, hand specimens and outcrops, mainly from Yunnan and Guizhou. It confirms v1, the dataset DOI and CC BY 4.0.

## Evidence and limitations

ENVI image/header pairs accompany analytical tables and sampling annotations. Powder includes mineralogical/geochemical results and extracted average spectra. Outcrop images are radiometrically corrected; supplied white-reference measurements support further reflectance calibration. Other scenarios provide reflectance or relative reflectance.

The file list reports 49.4 GB overall, including a 520.7 MB powder archive. These are provider figures, not inspected files. No sample counts, wavelength headers, target units or numerical joins were checked. Pixel counts and different sample forms must not be added as independent specimens.
