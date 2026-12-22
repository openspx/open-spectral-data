---
id: upper-badong-soil-mir
name: Upper Badong catchment soil properties and MIR spectra
record_type: dataset
domains: [soil-science]
status: draft
version: Zenodo record 14557348; complete two-file distribution
host: Zenodo
doi: 10.5281/zenodo.14557348
landing_page: https://zenodo.org/records/14557348
citation: >-
  Wadoux, A. M. J-C.; Stumpf, F.; Scholten, T. (2024). A catchment-scale
  dataset of soil properties and their mid-infrared spectra. Zenodo.
  doi:10.5281/zenodo.14557348. Accompanying data paper (2025):
  doi:10.1016/j.dib.2025.111510.
release_date: '2024-12-26'
platform: [laboratory]
sensor:
- Bruker Vertex 70 Fourier-transform infrared spectrometer
spectral_coverage:
- min: 599.76558
  max: 5397.89023
  unit: cm-1
  region: selected TXT wavenumber coordinates; stored in descending order
spectral_units: [cm-1]
band_count: 2489
measurement_mode: [absorbance]
intensity_units: absorbance per paper; logarithm base not specified
preparation: >-
  Five 0-25 cm topsoil subsamples composited per site. Paper describes
  homogenised/dried aliquots for laboratory chemistry.
spatial_extent: Upper Badong catchment, Hubei, China; approximately 4.2 km2
temporal_extent: Paper methods include 2012-2014; abstract/metadata instead say 2013-2014
count: 139
count_qualifier: exact
observation_count: 139
spectral_row_count: 139
reference_variables:
- name: Ph
  kind: continuous
  unit: unitless
  measured: true
  populated: 139
  method: Water pH at soil-to-solution ratio 1:2.5, per paper
  note: Stored zero at ID_Lab 11797 / ID_Field s036 is unresolved, not verified valid.
- name: CaCO3
  kind: continuous
  unit: '%'
  measured: true
  populated: 139
  method: Scheibler calcimeter carbonate determination, per paper
- name: Total_carbon
  kind: continuous
  unit: '%'
  measured: true
  populated: 139
  method: Elemental analyser with oxidative combustion, per paper
- name: Organic_carbon
  kind: continuous
  unit: '%'
  measured: false
  populated: 139
  method: Calculated from total and inorganic carbon, per paper
  note: Not an independently measured organic-carbon assay; not recomputed here.
- {name: Coarse_sand, kind: continuous, unit: '%', measured: true, method: Particle-size laboratory analysis per paper}
- {name: Medium_sand, kind: continuous, unit: '%', measured: true, method: Particle-size laboratory analysis per paper}
- {name: Fine_sand, kind: continuous, unit: '%', measured: true, method: Particle-size laboratory analysis per paper}
- {name: Very_fine_sand, kind: continuous, unit: '%', measured: true, method: Particle-size laboratory analysis per paper}
- {name: Total_sand, kind: continuous, unit: '%', measured: true, method: Reported laboratory particle-size fraction per paper}
- {name: Coarse_silt, kind: continuous, unit: '%', measured: true, method: Particle-size laboratory analysis per paper}
- {name: Medium_silt, kind: continuous, unit: '%', measured: true, method: Particle-size laboratory analysis per paper}
- name: Fine_silt
  kind: continuous
  unit: '%'
  measured: true
  method: Particle-size laboratory analysis per paper
  note: Stored -3.06 at ID_Lab 15936 / ID_Field R 4 M is unresolved.
- {name: Total_silt, kind: continuous, unit: '%', measured: true, method: Reported laboratory particle-size fraction per paper}
- {name: Total_clay, kind: continuous, unit: '%', measured: true, method: Reported laboratory particle-size fraction per paper}
target_variables:
- Ph
- CaCO3
- Total_carbon
- Organic_carbon
- Coarse_sand
- Medium_sand
- Fine_sand
- Very_fine_sand
- Total_sand
- Coarse_silt
- Medium_silt
- Fine_silt
- Total_silt
- Total_clay
access_class: open
licence: CC-BY-4.0
formats: [txt]
size: 3,331,253 bytes across soil_data.txt and MID_IR_spectra.txt
download_url: https://zenodo.org/records/14557348/files/MID_IR_spectra.txt?download=1
access_notes: >-
  Both numerical files publicly downloadable without authentication; soil_data.txt
  is required for targets. Both provider MD5 checksums matched downloaded files.
known_gaps:
- >-
  Stored pH zero and negative fine-silt percentage need clarification. Populated
  numeric targets are not automatically scientifically valid; no values corrected.
- >-
  Paper methods describe three scans per sample with 64 co-added scans each,
  but the release contains one curve per soil. Replicate aggregation unspecified.
- >-
  Paper scan range 570-5500 cm-1 differs from observed 599.76558-5397.89023 cm-1;
  numerical coordinates define the selected files, not full instrument coverage.
- >-
  Abstract/metadata say three campaigns in 2013-2014; methods describe four
  campaigns including October 2012. Per-sample collection dates absent.
- >-
  Signal includes negative absorbance values; interpretation not established.
  Original scans, instrument calibration and laboratory assays not revalidated.
confidence: high
last_verified: '2026-12-22'
verification_notes: >-
  Provider metadata/page, two TXT files and original paper XML checked on
  2026-12-22. Complete files downloaded; provider MD5s matched, SHA-256s recorded.
  Observed 139x18 property table and 139 spectra x2489 bands, excluding R row
  labels. ID_Lab/ID_Field pairs and each identifier separately unique; all 139
  pairs join with matching order. No missing markers/nonfinite numeric values,
  duplicate spectra or duplicate property rows excluding IDs. Decreasing axis,
  target populations/ranges and texture totals checked. pH zero, negative
  fine silt and documentary inconsistencies retained. High confidence supports
  this scoped catalogue description, not assay accuracy or modelling readiness;
  record remains draft pending clarification. Raw files unchanged; no modelling.
---

# Upper Badong catchment soil properties and MIR spectra

## Summary

Experimental mid-infrared absorbance paired with soil properties for 139
composite topsoils from Upper Badong, China. Complete-file checks confirm
identifier alignment and numerical structure, while questionable targets and
source inconsistencies remain explicit.

## Provenance and citation

[Wadoux, Stumpf and Scholten's deposit](https://doi.org/10.5281/zenodo.14557348)
was published on 26 December 2024. The [2025 data paper](https://doi.org/10.1016/j.dib.2025.111510)
describes the survey and analytical methods. The deposit also links earlier
catchment research; these papers are not additional independent datasets.

## Acquisition

The [paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC11999479/) describes composite
samples from five topsoil subsamples per site. It documents Vertex 70 FTIR
absorbance, three scans per sample and 64 co-added scans per measurement.
The release supplies 139 curves, not 417 independent spectra; the aggregation
of repeat scans is not explained. Instrument coverage, stated scan range and
exported wavenumbers must not be treated as interchangeable.

## Content and reference variables

The complete [soil table](https://zenodo.org/records/14557348/files/soil_data.txt?download=1)
has 139 rows and 18 fields. The complete
[spectral table](https://zenodo.org/records/14557348/files/MID_IR_spectra.txt?download=1)
has the same 139 identifier pairs plus 2,489 bands. Both files include separate
R row labels that are not extra data columns. Join on `ID_Lab` and `ID_Field`,
not a generated row number. All pairs match one-to-one in the same order.

Wavenumber coordinates decrease from 5397.89023 to 599.76558 cm-1 at approximately
1.9285 cm-1 spacing; spacing is not instrumental resolution. Observed signals
range from -0.14724 to 1.690596. Property columns are all numerically populated.

The paper documents pH measurement, carbonate determination, combustion total
carbon and laboratory particle-size analysis. Organic carbon is calculated
from total/inorganic carbon, not independently assayed. Units and methods in
the front matter come from documentation; no independent reassays were made.
Coordinates are documented as EPSG:32649; no geographic transformation was run.

## Access and licence

[Provider metadata](https://zenodo.org/api/records/14557348) explicitly states
CC BY 4.0. The two files total 3,331,253 bytes; both downloaded MD5s match the
provider. Retain attribution and identify changes on reuse. Raw files and
detailed local acquisition/inspection records are preserved outside the PR.

## Quality and caveats

Checks on 22 December 2026 found no missing/nonfinite numeric values or exact
duplicate spectra/property rows. Total sand+silt+clay ranges from 97.59 to
100.01%. These structural results do not establish scientifically correct targets.

`Ph` is zero for 11797/s036. `Fine_silt` is -3.06% for 15936/`R 4 M`.
These unresolved values were retained, not imputed, removed or certified valid.
Negative absorbance values likewise remain uninterpreted. Composite samples
from one catchment can be spatially related despite distinct identifiers.

The paper's abstract/metadata report three campaigns in 2013-2014, whereas
methods describe October 2012, June 2013 and two campaigns in 2014. Stored
spectral coverage is narrower than the paper's stated scan range. The catalogue
description has high evidence confidence, but the record remains draft pending
these clarifications. No cleaning, smoothing, target correction or modelling ran.

## Cross-references

Provider-linked catchment research includes papers on
[soil/catchment processes](https://doi.org/10.1016/j.catena.2017.01.033),
[soil properties](https://doi.org/10.1002/jpln.201500313) and
[sediment reallocation](https://doi.org/10.1002/ldr.2503). These related papers
are not separate numerical releases. No catalogue parent/child relationship
or new Sxx alias is introduced.
