---
id: spectrofood-dry-matter
name: SpectroFood crop spectra and dry-matter dataset
record_type: dataset
domains:
- food-feed-quality
status: draft
version: Zenodo record 8362947; complete mean-spectrum CSV
host: Zenodo
doi: 10.5281/zenodo.8362947
landing_page: https://zenodo.org/records/8362947
citation: >-
  Malounas, I. et al. (2023). SpectroFood dataset. Zenodo.
  doi:10.5281/zenodo.8362947. Accompanying paper: SpectroFood dataset:
  A comprehensive fruit and vegetable hyperspectral meta-dataset for dry
  matter estimation (2024), doi:10.1016/j.dib.2024.110040.
release_date: '2023-09-20'
platform:
- benchtop-imaging
sensor:
- Cubert ULTRIS S20 (apple)
- Imec Snapscan (broccoli)
- Specim FX10 and FX17 (leek)
- Specim IQ (mushroom)
spectral_coverage:
- min: 430
  max: 990
  unit: nm
  region: apple CSV block; 141 bands
- min: 470
  max: 900
  unit: nm
  region: broccoli CSV block; 150 bands
- min: 397.66
  max: 1716.65
  unit: nm
  region: leek CSV block; 421 bands across two cameras
- min: 400
  max: 998.04
  unit: nm
  region: mushroom CSV block; 204 bands
spectral_units: [nm]
measurement_mode: [reflectance]
intensity_units: stored reflectance values; absolute scaling not independently confirmed
preparation: >-
  Provider-calibrated images were segmented and selected pixels averaged;
  samples were then weighed fresh and oven-dried to constant mass.
count: 1028
count_qualifier: exact
observation_count: 1028
spectral_row_count: 1028
reference_variables:
- name: Dry matter
  kind: continuous
  measured: false
  unit: dimensionless stored values; percent in paper
  method: Calculated from fresh and constant dry mass, according to the paper
  populated: 1028
  note: >-
    Headers vary between DRY MATTER, Dry matter and Dry matter percentage.
    Stored values span 0.056475189-0.868619618, consistent with fractions;
    the paper describes percentages. No rescaling or reassay performed.
- name: Crop
  kind: categorical
  measured: false
  method: Assigned from the CSV block header and sample-prefix convention
  populated: 1028
  values: [apple, broccoli, leek, mushroom]
  note: Block membership, not a separate global crop column.
target_variables: [Dry matter, Crop]
access_class: open
licence: unknown
formats: [csv]
size: 2,974,737 bytes for SpectroFood_dataset.csv
download_url: https://zenodo.org/records/8362947/files/SpectroFood_dataset.csv?download=1
access_notes: >-
  Numerical CSV is publicly downloadable. No explicit dataset licence was
  found in the retrieved release metadata/page; public access and article
  licensing do not establish permission for unrestricted reuse.
known_gaps:
- >-
  Dataset licence unresolved; record remains draft. No permission requests
  or agreements were submitted.
- >-
  Four stacked crop tables have different wavelength grids. Blank padding,
  repeated headers and separators are structure, not missing spectra.
- >-
  Paper reports dry matter in percent; stored fraction-like scale requires
  an explicit interpretation before modelling. Fresh/dry masses are absent.
- >-
  Mushroom block contains seven extra exact spectral rows in six repeated
  groups, with different targets. Cause and specimen relationships unresolved.
- >-
  Four linked image deposits represent related measurements; none was
  downloaded or compared with the CSV. No specimen independence established.
harmonisation_issues:
- >-
  Provider description says 430-900 nm, but observed crop grids span wider
  ranges; their interval intersection is 470-900 nm, not an aligned matrix.
- >-
  Paper's reflectance calibration includes multiplication by 100, while
  observed CSV signals span 0-0.872252654. Absolute scaling remains unconfirmed.
confidence: medium
last_verified: '2026-12-21'
verification_notes: >-
  Provider release page/API and original paper XML opened on 2026-12-21.
  Complete CSV downloaded; MD5 matched provider and SHA-256 recorded locally.
  Parsed 1060 physical rows: 1028 observations, four headers, 28 blank rows;
  423 physical columns include crop-specific blank padding. All 1028 IDs
  unique, targets paired by row, active data finite and nonblank, axes strictly
  increasing. No duplicate complete active records or spectrum-target pairs;
  seven extra identical mushroom spectra have differing targets. No numerical
  rescaling, interpolation, image inspection or modelling. Licence, absolute
  scales, biological independence and assay accuracy remain unresolved.
---

# SpectroFood crop spectra and dry-matter dataset

## Summary

The selected CSV contains 1,028 mean spectra from apple, broccoli, leek and
mushroom samples, paired with calculated dry matter. It supports food-quality
research across crops and cameras. The record is draft because dataset reuse
terms and some numerical interpretation remain unresolved.

## Provenance and citation

[Malounas et al.'s Zenodo deposit](https://doi.org/10.5281/zenodo.8362947),
published 20 September 2023, provides the single selected CSV. The
[original data paper](https://doi.org/10.1016/j.dib.2024.110040) describes the
experiment, cameras and target calculation. Related image deposits are not
additional independent observations or inspected releases in this record.

## Acquisition

The [paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC10823050/)
documents crop-specific imaging setups with white/dark calibration and halogen
lighting. Authors removed dead pixels/spikes, segmented backgrounds and extracted
mean spectra. The CSV therefore contains processed image summaries, not raw
detector measurements. Each crop uses a different setup, so crop and camera
effects are not separated.

## Content and reference variables

Inspection of the [complete CSV](https://zenodo.org/records/8362947/files/SpectroFood_dataset.csv?download=1)
found four vertically stacked tables, not one common-band matrix:

| Crop | Rows | Bands | Observed wavelength endpoints, nm |
|---|---:|---:|---|
| Apple | 240 | 141 | 430-990 |
| Broccoli | 250 | 150 | 470-900 |
| Leek | 288 | 421 | 397.66-1716.65 |
| Mushroom | 250 | 204 | 400-998.04 |

The physical file has 1,060 rows and 423 columns, including four headers,
28 wholly blank rows and padding after shorter spectra. All 1,028 sample IDs
are unique; targets and active spectral values share rows and are finite/nonblank.

Dry matter is **calculated**, not independently assayed: the paper derives
moisture from measured fresh/dry masses, then subtracts moisture percentage from
100. Stored targets are fraction-like numbers, despite percentage terminology;
for example, leek values are 0.081168831-0.191082803. No conversion was applied.
Crop labels come from block membership; original mass measurements are absent.

## Access and licence

The [provider metadata](https://zenodo.org/api/records/8362947)
lists a public 2,974,737-byte CSV. Its downloaded MD5 matched the provider's
checksum. No explicit dataset licence was found in the checked release metadata
or page. The article licence, community policy and licences of related deposits
must not be assumed to license this CSV. Reuse clearance remains unresolved.

## Quality and caveats

Checks on 21 December 2026 found six mushroom spectral-repeat groups containing
seven extra identical spectral rows, each with different dry-matter targets.
For example, M18/M19 share their spectrum but targets differ. This is an
unresolved observation, not proof that either target is wrong; no rows were removed.
Other crop blocks had no exact spectral repeats. No duplicate complete active
records or spectrum-target pairs were found.

The [paper](https://doi.org/10.1016/j.dib.2024.110040) reports percentages and
includes a times-100 reflectance calibration. Stored target/signal scales and
the varying wavelength grids require explicit interpretation; 430-900 nm in the
provider description is not a shared aligned grid. No interpolation, target
rescaling, image validation, scientific-accuracy check or modelling was performed.

## Cross-references

The provider links related [apple](https://zenodo.org/records/10301753),
[broccoli](https://zenodo.org/records/10302386),
[leek](https://zenodo.org/records/10302426) and
[mushroom](https://zenodo.org/records/10302438) image deposits. These were not
downloaded; do not count their images and CSV means as independent collections.
No catalogue parent/child links or Sxx aliases are added.
