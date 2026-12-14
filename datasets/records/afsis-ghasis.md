---
id: afsis-ghasis
name: AfSIS Phase 2 — GhaSIS (Ghana)
record_type: dataset
domains:
- soil-science
status: active
host: World Agroforestry (ICRAF)
landing_page: https://data.worldagroforestry.org/dataset.xhtml?persistentId=doi:10.34725/DVN/SPRSFN
doi: 10.34725/DVN/SPRSFN
citation: ICRAF Soil-Plant Spectral Diagnostics Laboratory and Rothamsted Research.
  AfSIS Phase 2 GhaSIS (Ghana).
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
count: 3433
count_qualifier: exact
reference_variables:
- name: pH
  kind: continuous
  measured: unknown
- name: organic carbon
  kind: continuous
  measured: unknown
- name: total nitrogen
  kind: continuous
  measured: unknown
- name: texture
  kind: continuous
  measured: unknown
- name: CEC
  kind: continuous
  measured: unknown
access_class: open
licence: unknown
download_url: https://data.worldagroforestry.org/dataset.xhtml?persistentId=doi:10.34725/DVN/SPRSFN
known_gaps:
- "Saved depositor metadata reports 210 soils selected for wet chemistry out of 3433 scanned soils. That subset is not a verified populated count for each property; numerical columns and joins remain uninspected."
- "Saved depositor-supplied DataCite metadata has no rights statement; original deposit terms remain unresolved. An OSSL redistribution label is not a confirmed licence for this original deposit."
- "Instrument and diffuse-reflectance acquisition descriptions do not establish whether the stored original numerical product is reflectance or transformed absorbance."
- Sample count is transcribed from repo prose; the wet-chemistry subset is smaller
  than the scanned collection.
- Property methods and measured-versus-derived status are not stated.
confidence: medium
last_verified: null
verification_notes: "2026-12-02: Saved 2026-11-23 depositor-supplied DataCite metadata reviewed; it documents 3433 scanned Ghana soils and a 210-soil chemistry subset, with no rights statement. Live Dataverse and registration routes could not be reopened in this check, so last_verified stays null rather than treating local snapshot review as fresh provider verification. Counts are reported, not locally observed. Exact property columns, methods, units, target completeness, stored signal transformations and sample joins remain uninspected. Confidence medium describes support for this historical documentation scope, not current access, scientific accuracy or unrestricted reuse."
part_of: afsis
children: []
related:
- ossl
intensity_units: "Original MIR signal transformation and intensity units are not established by the retained depositor metadata."
---

# AfSIS Phase 2 — GhaSIS (Ghana)

Soil Spectra and Wet Chemistry Measurements from ICRAF Soil-Plant Spectral Diagnostics Laboratory and Rothamsted Research: Africa Soil Information Service (AfSIS) Phase 2 Project Data 2014-2018 - GhaSIS
- In Ghana a total of 3,433 soil samples were collected at two sampling depths (0-20cm, 20-50cm) from Nov 2015 to Aug 2016. All the soil samples were scanned using a ZnSe Alpha I spectrometer at the Soil Research Institute of the Council of Science and Industrial Research (CSIR), Kumasi, Ghana. A subset of 210 soil samples was shipped to ICRAF Soil-Plant Spectral Diagnostics Laboratory and scanned on two spectrometers (HTS-xt and ZnSe Alpha I). The same 210 soil samples were also sent to RRes for wet chemistry analysis. The spectra data scanned at CSIR (using ZnSe Alpha I) and that scanned at ICRAF Nairobi (using HTS-xt Tensor 27) and wetchem data (analyzed at RRes) are available on Dataverse here.
- [Download link](https://data.worldagroforestry.org/dataset.xhtml?persistentId=doi:10.34725/DVN/SPRSFN)

## Evidence and limitations

Saved depositor metadata reports **3,433 scanned soils and a 210-soil wet-chemistry subset**. The same selected soils were scanned on multiple instruments; those measurements are not additional independent specimens. Samples also span two depths, so the scan count is not a count of independent sites.

The chemistry-subset size does not establish that every listed property is populated for every selected soil. Exact target columns, units, assay methods, measured-versus-derived status for individual properties and spectrum-to-target joins remain uninspected. Instrument descriptions alone do not establish the stored signal transformation.

The saved registration has no rights statement. Original deposit terms remain unresolved; the former blanket CC BY 4.0 claim is therefore replaced with `unknown`, without implying that reuse is prohibited. The resource remains part of AfSIS; collection and OSSL counts overlap and must not be added as independent populations.

Source: [depositor DOI metadata](https://api.datacite.org/dois/10.34725/DVN/SPRSFN), reviewed in the saved 2026-11-23 research. The 2026-12-02 source attempts failed; `last_verified: null` distinguishes that from a successful current provider check. No numerical data were downloaded or inspected during this correction.
