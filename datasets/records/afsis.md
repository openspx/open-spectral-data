---
id: afsis
name: Africa Soil Information Service (AfSIS) spectral collection
record_type: collection
domains:
- soil-science
status: active
host: World Agroforestry (ICRAF)
landing_page: https://data.worldagroforestry.org/dataset.xhtml?persistentId=doi:10.34725/DVN/QXCWP1
doi: 10.34725/DVN/QXCWP1
citation: ICRAF Soil-Plant Spectral Diagnostics Laboratory. AfSIS Phase I and II soil
  spectra.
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
- other
count: null
count_qualifier: unknown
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
download_url: https://data.worldagroforestry.org/dataset.xhtml?persistentId=doi:10.34725/DVN/QXCWP1
known_gaps:
- "Saved depositor-supplied DataCite metadata has no rights statement; original Dataverse terms could not be reopened. OSSL source-card CC-BY does not independently confirm the original deposit licence."
- "No numerical files, target joins or source-to-OSSL equivalence were inspected. Phase-I, country children and OSSL views must not be counted as independent populations."
- "OSSL MIR cards identify stored absorbance; original-file transformations and property-specific methods remain unverified."
- Approximately 18,500 describes original Phase I only; no combined Phase-I/II collection total is established.
- OSSL AFSIS1 and AFSIS2 are combined in this record.
- Property methods and measured-versus-derived status are not stated.
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2026-12-02: OSSL maintainer AFSIS1/AFSIS2 cards reopened; standardized MIR products are described as absorbance, with separate contributor-file routes. Saved 2026-11-23 depositor DataCite metadata supports approximately 18500 original Phase-I soils, not a total for this Phase-I/II umbrella, and contains no rights statement. Original Dataverse and live registration routes were inaccessible in this check. No numerical files or target joins inspected. Original reuse terms, source-file transformations and overlaps remain unresolved; the date covers maintainer documentation only, not fresh verification of every original collection."
part_of: ossl
children:
- afsis-tansis
- afsis-nisis
- afsis-ghasis
related: []
intensity_units: "OSSL standardized MIR products are documented as absorbance; original-collection signal transformation and intensity units remain unresolved."
---

# Africa Soil Information Service (AfSIS)

## AfSIS I
**Mid-Infrared Spectra (MIRS) from ICRAF Soil and Plant Spectroscopy Laboratory: Africa Soil Information Service (AfSIS) Phase I 2009-2013**

AfSIS Phase I was a collaborative projective funded by the Bill and Melinda Gates Foundation (BMGF), which aimed to provide a consistent baseline of soil information for monitoring soil ecosystem services in sub-Saharan Africa (SSA). Partners included, CIAT-TSBF, ISRIC, CIESIN, The Earth Institute at Columbia University and World Agroforestry (ICRAF). The Land Degradation Surveillance Framework (LDSF), developed at ICRAF, was employed to systematically sample key biopshyical indicators of land and soil health, across landscapes. LDSF sites were randomized using spatial stratification based on Koeppen-Geiger Climate zones across 19 countries in SSA. Soil samples were collected using the LDSF at two depths, 0-20 cm and 20-50 cm. Mid-infrared diffuse refectance spectroscopy (MIR) was a key soil characterization and screening tool in AfSIS. MIR measurements of the ~18,500 samples were centralized at ICRAF’s Soil-Plant Spectral Diagnostics Laboratory based in Nairobi Kenya using the Bruker Tensor 27/HTs -XT_FT-IR. The MIR dataset is provided here, organized by country.

[Spectra Download link](https://data.worldagroforestry.org/dataset.xhtml?persistentId=doi:10.34725/DVN/QXCWP1)

[Soil properties download link](https://registry.opendata.aws/afsis/)
- need aws cli
- [how to use](https://github.com/qedsoftware/afsis-soil-chem-tutorial)

[Wet chemistry data for a subset of AfSIS: Phase I archived soil samples](https://data.worldagroforestry.org/dataset.xhtml?persistentId=doi:10.34725/DVN/66BFOB)

Spectra: Mid-infrared diffuse reflectance spectroscopy.

## AfSiS II

Phase 2 country datasets:
- [TanSIS](afsis-tansis.md)
- [NiSIS](afsis-nisis.md)
- [GhaSIS](afsis-ghasis.md)

## Evidence and limitations

Approximately 18,500 is a **provider-reported Phase-I scan count**, not a combined total for this umbrella and its Phase-II children. The reopened OSSL cards describe different redistributed views (1,907 Phase-I and 819 Phase-II laboratory rows); those are maintainer-reported table sizes, not independently counted spectra or original campaign totals. Do not add parent, children and redistributed views as independent samples.

The stored signal is documented as absorbance for the OSSL MIR views. Diffuse-reflectance acquisition does not establish an identical transformation for every original file. No numerical arrays, sample joins, target units or original-to-OSSL equivalence were inspected here.

The saved depositor registration has no rights statement. The OSSL cards display CC-BY, but original Dataverse terms remain unverified; `licence: unknown` records that gap, not a determination that reuse is prohibited. The country entries document smaller chemistry subsets, and no complete target table for the umbrella is established.

Sources: [depositor DOI metadata](https://api.datacite.org/dois/10.34725/DVN/QXCWP1); [OSSL Phase-I card](https://docs.soilspectroscopy.org/datasets/AFSIS1.html); [OSSL Phase-II card](https://docs.soilspectroscopy.org/datasets/AFSIS2.html). The 2026-12-02 date covers reopened maintainer cards; registration evidence retains its saved 2026-11-23 scope.
