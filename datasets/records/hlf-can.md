---
id: hlf-can
name: High-latitude forest soil spectral library, northern Canada (HLF_CAN)
record_type: dataset
domains:
- soil-science
status: active
host: University of Zurich
landing_page: https://zenodo.org/records/10609291
doi: 10.5281/zenodo.10609291
citation: Schiedung, M., et al. Soil spectral library from high-latitude forests of
  northern Canada. Zenodo.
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
count: 289
count_qualifier: exact
reference_variables:
- name: bulk density
  kind: continuous
  measured: unknown
- name: nitrogen
  kind: continuous
  measured: unknown
- name: total carbon
  kind: continuous
  measured: unknown
- name: organic carbon
  kind: continuous
  measured: unknown
- name: pH
  kind: continuous
  measured: unknown
- name: EC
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
access_class: open
licence: unknown
download_url: https://zenodo.org/records/10609291
known_gaps:
- "Count 289 is maintainer-reported OSSL coverage, not a locally observed original-deposit specimen total."
- "Original licence remains unconfirmed; the maintainer CC-BY badge does not establish the original licence version."
- "Original v2 corrects earlier coordinates; coordinate values, target joins and raw-to-standardized signal equivalence remain uninspected."
- "Method-coded OSSL fields do not independently establish the origin or correctness of every original target."
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2 December 2026: OSSL maintainer card reopened; original Zenodo retrieval failed. The 289 count and MIR absorbance describe the documented OSSL representation. Saved 23 November deposit review identified corrected-v2 DRIFT and dictionary files and coordinate correction. No numerical files or original licence independently checked in this pass."
part_of: ossl
children: []
related: []
---

# High-latitude forest soil spectral library, northern Canada (HLF_CAN)

The [OSSL card](https://docs.soilspectroscopy.org/datasets/HLF_CAN.html) reports 289 soil rows and mid-infrared spectra stored as absorbance. Diffuse-reflectance acquisition does not mean stored values are untransformed reflectance. Original coverage is reported as 400-4000 cm-1; OSSL standardizes 600-4000 cm-1.

## Evidence and limitations

The card documents nine standardized properties: density, nitrogen, total/organic carbon, calcium-chloride pH, electrical conductivity and texture. Units include g/cm3 for density, mass percent for carbon/nitrogen/texture and dS/m for conductivity. Its summary reports 23 missing nitrogen values and 13 missing pH values; these are documentation, not local counts.

The [original Zenodo deposit](https://zenodo.org/records/10609291), reviewed on 23 November 2026, describes corrected-v2 DRIFT files, a variable dictionary and corrected coordinates. Original retrieval failed during this pass. Numerical coordinates, spectra-to-target pairing and file quality have not been inspected. Original reuse terms remain unresolved; do not infer CC BY 4.0 solely from the maintainer badge. OSSL and original records are overlapping representations, not independent collections.
