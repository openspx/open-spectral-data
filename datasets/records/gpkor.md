---
id: gpkor
name: Gyeonggi Province NIR soil spectral library, South Korea (GPKOR)
record_type: dataset
domains:
- soil-science
status: active
host: figshare
landing_page: https://doi.org/10.6084/m9.figshare.29380574
doi: 10.6084/m9.figshare.29380574
citation: Yoo, G., et al. Near-infrared soil spectral library from Gyeonggi Province,
  South Korea. figshare.
platform:
- laboratory
spectral_coverage:
- min: 1400
  max: 2500
  unit: nm
  region: NIR
spectral_units:
- nm
measurement_mode:
- reflectance
count: 1500
count_qualifier: exact
reference_variables:
- name: organic carbon
  kind: continuous
  measured: true
  unit: "%"
access_class: open
licence: CC-BY-4.0
download_url: https://doi.org/10.6084/m9.figshare.29380574
known_gaps:
- "788 of 1500 specimen rows lack organic carbon; no imputation performed."
- "Raw and smoothed spectra are two representations of the same soils, not 3000 independent samples."
- "Original paper and deposit were checked historically, not successfully reopened in this pass; structural checks do not validate assays or OSSL equivalence."
confidence: high
last_verified: '2026-12-02'
verification_notes: "2 December 2026: OSSL maintainer card reopened; original Figshare and paper retrieval failed. Saved 27 November checks cover the complete selected Figshare v3 workbook, not the OSSL export: both spectral sheets have 1500 matching unique IDs and 1101 bands; SOC has 712 numeric values and 788 blanks. No new numerical inspection; assay accuracy and OSSL equivalence remain unchecked."
part_of: ossl
children: []
related: []
---

# Gyeonggi Province NIR soil spectral library, South Korea (GPKOR)

Regional soil collection from Gyeonggi Province. The [OSSL maintainer card](https://docs.soilspectroscopy.org/datasets/GPKOR.html) reports 1500 soils, reflectance at 1400-2500 nm and one standardized organic-carbon property.

## Evidence and limitations

Saved checks from 27 November 2026 covered the complete selected [Figshare v3 workbook](https://doi.org/10.6084/m9.figshare.29380574.v3). NIR_raw and NIR_smooth each contain 1500 unique specimen IDs and 1101 bands at 1 nm spacing. IDs match the SOC sheet and have the same order. Neither spectral sheet had missing/nonfinite cells or exact duplicate spectra or records.

The mSOC(%) column has 712 numeric values (0.1-10.5%) and 788 blanks. The [original paper](https://doi.org/10.1038/s41597-026-06546-3), reviewed in that earlier work, describes laboratory carbon measurements. Raw and smoothed sheets represent the same specimens. Counts and pairing do not independently establish assay accuracy. Original-source retrieval failed during this pass; no files were newly downloaded or inspected, and OSSL-to-workbook equivalence remains unchecked.
