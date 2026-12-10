---
id: lucas
name: LUCAS topsoil spectral collection
record_type: collection
domains:
- soil-science
status: active
host: European Commission JRC / ESDAC; selected OSSL redistribution
landing_page: https://esdac.jrc.ec.europa.eu/projects/lucas
doi:
citation: European Commission Joint Research Centre. LUCAS Topsoil database.
platform:
- laboratory
spectral_coverage:
- min: 400
  max: 2500
  unit: nm
  region: historically inspected OSSL v1.3 visible/near-infrared subset
spectral_units:
- nm
measurement_mode:
- reflectance
count:
count_qualifier: unknown
reference_variables:
- name: clay
  kind: continuous
  measured: unknown
  unit: weight %
  note: Selected OSSL field-code unit, not an original-survey unit claim; property-level
    analytical provenance is not independently validated.
- name: silt
  kind: continuous
  measured: unknown
  unit: weight %
  note: Selected OSSL field-code unit, not an original-survey unit claim; property-level
    analytical provenance is not independently validated.
- name: sand
  kind: continuous
  measured: unknown
  unit: weight %
  note: Selected OSSL field-code unit, not an original-survey unit claim; property-level
    analytical provenance is not independently validated.
- name: coarse fragments
  kind: continuous
  measured: unknown
  unit: weight %
  note: Selected OSSL field-code unit, not an original-survey unit claim; property-level
    analytical provenance is not independently validated.
- name: pH CaCl2
  kind: continuous
  measured: unknown
  unit: index
  note: Selected OSSL field-code unit, not an original-survey unit claim; property-level
    analytical provenance is not independently validated.
- name: pH H2O
  kind: continuous
  measured: unknown
  unit: index
  note: Selected OSSL field-code unit, not an original-survey unit claim; property-level
    analytical provenance is not independently validated.
- name: organic carbon
  kind: continuous
  measured: unknown
  unit: weight %
  note: Selected OSSL field-code unit, not an original-survey unit claim; property-level
    analytical provenance is not independently validated.
- name: CaCO3
  kind: continuous
  measured: unknown
  unit: weight %
  note: Selected OSSL field-code unit, not an original-survey unit claim; property-level
    analytical provenance is not independently validated.
- name: nitrogen
  kind: continuous
  measured: unknown
  unit: weight %
  note: Selected OSSL field-code unit, not an original-survey unit claim; property-level
    analytical provenance is not independently validated.
- name: phosphorus
  kind: continuous
  measured: unknown
  unit: mg/kg
  note: Selected OSSL field-code unit, not an original-survey unit claim; property-level
    analytical provenance is not independently validated.
- name: potassium
  kind: continuous
  measured: unknown
  unit: cmolc/kg
  note: Selected OSSL field-code unit, not an original-survey unit claim; property-level
    analytical provenance is not independently validated.
- name: EC
  kind: continuous
  measured: unknown
  unit: dS/m
  note: Selected OSSL column exists but has no populated values for the 200 inspected
    spectral rows; not a usable target in that subset.
access_class: mixed
licence: unknown
download_url: https://storage.googleapis.com/soilspec4gg-public/datasets/LUCAS/ossl_soillab_v1.3.csv.gz
known_gaps:
- Historical inspection covers only 200 OSSL spectra and identifier joins, not all campaigns or MIR. Electrical conductivity is absent in the selected rows; raw independent sample totals remain unknown.
- Seven catalogue entries, but only four are spectral topsoil campaigns; one is derived,
  one has no stated spectra, one is a subset.
- The reopened ESDAC 2009 page requests registration; no request or agreement submitted. Selected OSSL files provide a different access route with unresolved reuse reconciliation.
- No DOI is stated; campaign counts differ and are not aggregated here.
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2026-12-02: ESDAC project and 2009 campaign page reopened; registration request and campaign-specific source descriptions documented. Saved 2026-11-19 OSSL v1.3 audit covers first 200 visible/NIR spectra (400-2500 nm, 1051 bands) joined by identifier to a 43925-row laboratory table. These are historical selected-distribution counts, not new inspection or original-campaign totals. All 200 spectral IDs match; spectra finite with no exact duplicate curves. Electrical-conductivity values are absent for these selected rows. Original-survey versus OSSL units, cohorts and reuse terms remain distinct; no form or agreement submitted. Confidence medium covers this bounded evidence, not every campaign."
part_of: ossl
children: []
related: []
version: OSSL v1.3 selected view; original campaigns remain separate
access_notes: Historical first-200-spectra check plus full laboratory table; ESDAC original requests and OSSL reuse terms are distinct.
---

# LUCAS datasets

The [LUCAS project](https://esdac.jrc.ec.europa.eu/projects/lucas)

## Original provider collections

These are campaign/source links, not seven independent inspected spectral datasets. The front-matter spectral scope and units describe only the historical OSSL visible/NIR selection below.

1. [LUCAS 2015 TOPSOIL data](https://esdac.jrc.ec.europa.eu/content/lucas2015-topsoil-data)
    - soil properties: clay, silt and sand content, coarse fragments, pH (CaCl2 and H2O), organic carbon content, CaCO3, nitrogen, phosphorous, potassium, EC (electrical conductivity)
    - earlier catalogue reports spectra for 21,859 samples; that campaign count was not recomputed in the OSSL subset audit
2. [Clay mineral inventory in soils of Europe based on LUCAS 2015 survey soil samples](https://esdac.jrc.ec.europa.eu/content/clay-mineral-inventory-soils-europe-based-lucas-2015-survey-soil-samples-2)
3. [LUCAS 2022 TOPSOIL data](https://esdac.jrc.ec.europa.eu/content/lucas-2022-topsoil-data)
    - No new numerical inspection or campaign-wide spectral count is claimed.
4. [LUCAS 2018 TOPSOIL data](https://esdac.jrc.ec.europa.eu/content/lucas-2018-topsoil-data)
5. [LUCAS 2009 TOPSOIL data](https://esdac.jrc.ec.europa.eu/content/lucas-2009-topsoil-data)
    - soil properties: clay, silt and sand content, coarse fragments, pH, organic carbon content, CaCO3, nitrogen, phosphorous, potassium, cation exchange capacity
    - spectra: multispectral absorbance data
    - 19,860 points
6. [LUCAS Heavy Metals](https://esdac.jrc.ec.europa.eu/content/lucas-heavy-metals)
Heavy Metals from samples taken during the LUCAS 2009/2012 and 2018 campaigns
    - heavy metals (sheet 2009): As: Arsenic, Cd: Cadmium, Co: Cobalt, Cr: Cromium, Cu: Copper, Fe: Iron, Mg: Magnesium, Mn: Manganese, Ni: Nickel, Pb: Lead, Sb: Antimony, V: Vanadium, Zn: Zinc , Hg: Mercury
    - heavy metals (sheet 2018): As, Cd, Co, Cr, Cu, Ni, Pb, Sb, V, Zn, Hg
7. [LUCAS 2015 Topsoil data of Switzerland](https://esdac.jrc.ec.europa.eu/content/lucas-2015-topsoil-data-switzerland)
    - soil properties: clay, silt and sand contents, organic carbon, nitrogen, potassium, phosphorus, calcium carbonate, pH and electrical conductivity

## Evidence and limitations

The saved 2026-11-19 audit checked 200 visible/NIR spectra × 1,051 bands and matching identifiers in a 43,925-row laboratory table. All 200 spectral IDs joined; spectra were finite with no exact duplicate curves. These are not original-campaign totals. Property-specific missingness remains important: the electrical-conductivity column is empty for this subset. Other listed property columns have 200 populated selected rows; file-code units are recorded without asserting an independent reassay.

The selected OSSL carbon column is weight %, while original-survey conventions differ; no silent cross-campaign unit/method equivalence is assumed. The 2009 provider page itself uses both absorbance and reflectance wording. Original campaign modalities therefore remain separate from the inspected OSSL reflectance subset; MIR was not inspected. Repeated sites/depths and OSSL redistribution prevent independent-count addition. Confidence medium applies to the bounded evidence, not every campaign or unrestricted reuse.

Sources: [ESDAC project](https://esdac.jrc.ec.europa.eu/projects/lucas); [2009 campaign/access page](https://esdac.jrc.ec.europa.eu/content/lucas-2009-topsoil-data); [selected OSSL laboratory file](https://storage.googleapis.com/soilspec4gg-public/datasets/LUCAS/ossl_soillab_v1.3.csv.gz). No form was submitted, and no new spectra were downloaded or inspected.
