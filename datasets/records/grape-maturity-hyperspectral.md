---
id: grape-maturity-hyperspectral
name: Grape berry maturity hyperspectral reflectance dataset
record_type: dataset
domains:
- food-feed-quality
- precision-agriculture
status: active
version: Mendeley Data version 2
host: Mendeley Data
doi: 10.17632/gjwx64sgkp.2
landing_page: https://data.mendeley.com/datasets/gjwx64sgkp/2
citation: >-
  Ryckewaert, M.; Feilhes, C. (2022). Spectral dataset of grape berries from
  hyperspectral imaging for maturity monitoring. Mendeley Data, V2.
  doi:10.17632/gjwx64sgkp.2. Data paper: Ryckewaert et al. (2023),
  Data in Brief 46, 108822, doi:10.1016/j.dib.2022.108822.
contributors:
- Maxime Ryckewaert
- Carole Feilhes
release_date: '2022-03-17'
platform:
- benchtop-imaging
sensor:
- Specim IQ hyperspectral camera
spectral_coverage:
- min: 397.32
  max: 1003.5
  unit: nm
  region: visible and near-infrared; selected CSV wavelength headers
spectral_units:
- nm
band_count: 204
spectral_resolution:
  value: 7
  unit: nm
measurement_mode:
- reflectance
intensity_units: dimensionless reflectance; interpretation from the data paper
preparation: >-
  Grapes sorted by sodium-chloride density baths; 100 berries per tray.
  Selected berry pixels averaged before release as one spectrum per tray.
calibration: >-
  Paper documents a Labsphere SRS-40-010 reflectance reference and halogen
  illumination; calibration was not independently reproduced.
count: 274
count_qualifier: exact
entity_count: 274
observation_count: 274
spectral_row_count: 274
spatial_extent: Gaillac, France; IFV experimental vineyard
temporal_extent: Summer 2020, according to the data paper
reference_variables:
- name: Sugar content (g/l)
  kind: continuous
  unit: g/L
  measured: true
  method: Refractometry of berry must using Hanna HI-96816, per data paper
  populated: 274
  note: >-
    Direct instrument reference reported for each 100-berry tray; not an
    independently reassayed chemical sugar concentration. Observed range
    100.98-282.744 g/L; no conversion to degrees Brix performed.
- name: Variety
  kind: categorical
  measured: false
  populated: 274
  values: [SYRAH, MAUZAC, FER]
  method: Assigned cultivar labels
target_variables:
- Sugar content (g/l)
- Variety
access_class: open
licence: CC-BY-4.0
formats: [csv]
size: 621,757 bytes for DATASET.csv in the selected release
download_url: https://data.mendeley.com/public-files/datasets/gjwx64sgkp/files/3fccaa71-f173-43f2-98b9-6d6694710b4d/file_downloaded
access_notes: >-
  Version 2 contains one public numerical CSV. Select DATASET.csv from the
  versioned landing page if the direct file route changes; attribution required.
known_gaps:
- >-
  Nominal camera range in the paper is 400-1000 nm; selected CSV headers
  instead span 397.32-1003.5 nm. Header spacing is not exactly uniform.
- >-
  Rows are tray-average spectra, not 27,400 independently target-labelled
  berries. Source hyperspectral images were not present in the selected file set.
- >-
  Unique tray keys do not establish independent vineyard plots, harvest dates
  or source bunches. These grouping variables are absent from the CSV.
- >-
  Data paper cites version 1; this record selects version 2. Version equivalence
  was not checked and versions must not be counted as independent collections.
confidence: high
last_verified: '2026-12-21'
verification_notes: >-
  Provider version-2 page, public file listing and original paper XML opened
  on 2026-12-21. Complete DATASET.csv downloaded; SHA-256 matches provider.
  Observed 274 rows, 204 spectral columns and 274 unique tray keys; sugar and
  variety share each spectral row. No blank cells, nonfinite numeric values,
  duplicate full rows, duplicate spectral rows or duplicate spectrum-target
  pairs found. Wavelength headers are strictly increasing; nm interpretation,
  reflectance definition, target method and acquisition details come from the
  paper. Source images, assay accuracy and specimen independence not validated.
---

# Grape berry maturity hyperspectral reflectance dataset

## Summary

Experimental tray-average reflectance spectra paired with sugar measurements
and grape variety. The selected version-2 CSV contains 274 observations of
100-berry trays for maturity monitoring and food-quality prediction.

## Provenance and citation

Ryckewaert and Feilhes published the [Mendeley Data V2 release](https://doi.org/10.17632/gjwx64sgkp.2)
on 17 March 2022. The [data paper](https://doi.org/10.1016/j.dib.2022.108822)
describes collection and table structure but cites V1. The linked
[RoBoost-PLSR research paper](https://doi.org/10.1016/j.chemolab.2021.104485)
is accompanying research, not a separate dataset.

## Acquisition

The [data paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC9792338/)
documents grapes collected in Gaillac during summer 2020, laboratory density
sorting, Specim IQ imaging and reflectance-reference calibration. Berry pixels
were selected and averaged by the authors. Released spectra are therefore
processed image summaries, not unprocessed images. The paper's 7 nm resolution
describes the instrument, not the CSV channel spacing.

## Content and reference variables

Inspection of the complete semicolon-delimited CSV found 274 rows and 207
columns: an unnamed tray-key column, `Variety`, `Sugar content (g/l)` and 204
spectral columns. Strip the `x.` prefix to interpret wavelength headers;
coordinates run from 397.32 to 1003.5 nm. Reflectance values span
0.02994604-0.59934869. Sugar values span 100.98-282.744 g/L.

There are 126 SYRAH, 85 MAUZAC and 63 FER rows, matching the paper's counts.
Targets and spectra occupy the same row; no external join is needed. Sugar is
a refractometer reference; variety is assigned. The [provider file listing](https://data.mendeley.com/public-api/datasets/gjwx64sgkp/files?folder_id=root&version=2)
identifies the checked artifact and its checksum.

## Access and licence

The [provider release](https://data.mendeley.com/datasets/gjwx64sgkp/2)
states CC BY 4.0 and supplies `DATASET.csv` publicly. The complete selected
CSV is 621,757 bytes; the downloaded SHA-256 matched the provider's value.
Retain attribution and identify changes when reusing the data.

## Quality and caveats

Checks on 21 December 2026 found no blank cells, nonfinite spectral/sugar
values, exact duplicate records or exact duplicate spectra; all 274 tray keys
are unique and wavelength coordinates increase strictly. These structural
results do not prove assay accuracy, correct cultivar labels or independent
biological samples. No modelling or new scientific preprocessing was run.

The [paper](https://doi.org/10.1016/j.dib.2022.108822) describes repeated vineyard
sampling and density sorting. The CSV lacks harvest/bunch grouping variables;
tray uniqueness alone is insufficient to establish an independent evaluation
split. Preserve the nominal-versus-stored wavelength distinction and do not
count individual berries or dataset versions as additional paired observations.

## Cross-references

The dataset and two papers above describe the same study context. No catalogue
parent/child relationship or new Sxx alias is asserted. Version 1 was not
downloaded or compared with the selected version 2.
