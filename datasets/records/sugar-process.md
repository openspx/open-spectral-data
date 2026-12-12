---
id: sugar-process
name: Sugar Process
aliases:
- S03
record_type: dataset
domains:
- food-feed-quality
status: draft
host: University of Copenhagen / JOPS R package
doi: null
landing_page: https://ucphchemometrics.com/sugar-process-data/
citation: University of Copenhagen / JOPS R package. Sugar Process. JOPS 0.2.0. https://ucphchemometrics.com/sugar-process-data/
platform:
- laboratory
spectral_coverage:
- min: 230
  max: 340
  unit: nm
  region: fluorescence excitation
- min: 275
  max: 560
  unit: nm
  region: fluorescence emission
spectral_units:
- nm
measurement_mode:
- emission
intensity_units: Raw fluorescence intensity; absolute intensity unit not established.
count: 268
count_qualifier: exact
reference_variables:
- name: Color
  kind: continuous
  measured: true
  note: Provider defines a colour unit derived from absorbance at 420 nm; formal standardized unit label unconfirmed.
- name: Ash
  kind: continuous
  measured: true
  unit: '%'
  method: Conductivity according to the original provider
  note: Stored Ash*1000 column requires the documented scaling; date is context, not a property target.
target_variables:
- Color
- Ash
access_class: open
licence: unknown
formats:
- rda
known_gaps:
- Provider prose alternates between 268, 265 and 267 samples. The observed 268-row count applies only to the selected JOPS distribution.
- 2,164 values equal 999.999; meaning unresolved. Auxiliary tables incomplete. Original MATLAB distribution
  not inspected.
- No dataset DOI was established for this selected resource in the retained evidence; primary landing/download
  routes are supplied.
- No verified blanket dataset reuse licence; software/package licences do not automatically license the
  underlying measurements.
harmonisation_issues:
- 268 process rows; 571 emission positions × 7 excitations; not independent production campaigns.
- GPL-2/3 package; original contributed-data rights not independently settled.
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2026-12-02: University provider page reopened; fluorescence axes (excitation 230-340 nm, emission 275-560 nm), campaign context, colour/ash methods and original MATLAB route reviewed. Saved 2026-11-18 JOPS 0.2.0 inspection supports 268 rows, 3997 spectral columns, named row-paired quality values and ash scaling. These are historical checks, not a new download. Provider prose also mentions 265 and 267 samples, conflicting with its 268-row descriptions and the inspected RData; original MATLAB not inspected or asserted equivalent. Values 999.999, auxiliary missingness, formal colour-unit label and underlying data reuse terms remain unresolved."
related: []
part_of: null
children: []
version: JOPS 0.2.0
band_count: 3997
download_url: https://raw.githubusercontent.com/cran/JOPS/3fb308d0cd7f04e4e1195abe60fa5b9aa41bfbf7/data/Sugar.rda
access_notes: 'Selected scope: JOPS 0.2.0, commit 3fb308d; Sugar.rda. Saved audit access outcome: Inspected.
  GPL-2/3 package; original contributed-data rights not independently settled.'
---

# Sugar Process

## Summary

Sugar-process fluorescence data links one production campaign to colour and ash references. The R distribution retains a flattened excitation–emission array and a separate date column.

## Provenance and citation

University of Copenhagen / JOPS R package. Sugar Process. JOPS 0.2.0. https://ucphchemometrics.com/sugar-process-data/

Primary source: [Sugar Process](https://ucphchemometrics.com/sugar-process-data/). Selected distribution: JOPS 0.2.0, commit 3fb308d; Sugar.rda. Week-one discovery alias: **S03**. Verification sources, dates and scope are stated in verification_notes; historical file checks are not described as fresh provider checks.

## Acquisition

Fluorescence. Platform: laboratory. Documented excitation range 230-340 nm (seven discrete wavelengths); emission 275-560 nm at 0.5 nm intervals. Raw fluorescence intensity; absolute intensity unit not established. Experimental measurements are described by the saved source documentation; file inspection is limited to the scope below.

## Content and reference variables

268 process rows; 571 emission positions × 7 excitations; not independent production campaigns.

Color: continuous; origin measured according to documentation. Provider defines a colour unit derived from absorbance at 420 nm after filtration and pH adjustment; formal standardized unit label remains unconfirmed. Ash: continuous; origin measured according to documentation; unit %. Ash is determined by conductivity according to the provider. Stored Ash*1000 requires division by 1000 to recover the documented percent basis; date is context, not a property target.

## Access and licence

Selected scope: JOPS 0.2.0, commit 3fb308d; Sugar.rda. Saved audit access outcome: Inspected. GPL-2/3 package; original contributed-data rights not independently settled. Licence: **unknown**. Formats: rda. Selected file route: https://raw.githubusercontent.com/cran/JOPS/3fb308d0cd7f04e4e1195abe60fa5b9aa41bfbf7/data/Sugar.rda.

## Quality and caveats

Saved evidence: **Basic quality checks completed**, scope **complete**. 2,164 values equal 999.999; meaning unresolved. Auxiliary tables incomplete. Original MATLAB distribution not inspected.

**Record confidence: medium.** The JOPS object supports 268 rows, 3,997 fluorescence columns, named colour/ash references and documented ash scaling. The 999.999 values remain unexplained, auxiliary tables are incomplete and the original MATLAB distribution was not inspected. Numerical checks date to 2026-11-18; the 2026-12-02 verification date covers provider documentation, not a new numerical inspection. Provider prose alternates between 268, 265 and 267 samples; the original MATLAB distribution remains uninspected. GPL-2/3 package; original contributed-data rights not independently settled.

## Cross-references

No parent or child record is asserted. The discovery alias `S03` links this entry to the week-one shortlist.
