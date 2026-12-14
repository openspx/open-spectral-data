---
id: besb
name: Brazilian Soil Spectral Library (BESB)
record_type: dataset
domains:
- soil-science
status: active
host: Embrapa / University of São Paulo
landing_page: https://zenodo.org/records/8361419
doi: 10.5281/zenodo.8361419
citation: Demattê, J. A. M., et al. Brazilian Soil Spectral Library (BESB). Zenodo.
platform:
- laboratory
spectral_coverage:
- min: 350
  max: 2500
  unit: nm
  region: historically inspected OSSL visible/near-infrared selection
- min:
  max:
  unit: cm-1
  region: documented MIR; numerical files not inspected
spectral_units:
- nm
- cm-1
measurement_mode:
- reflectance
- absorbance
count: 16084
count_qualifier: exact
reference_variables:
- name: sand
  kind: continuous
  measured: unknown
- name: clay
  kind: continuous
  measured: unknown
- name: organic carbon
  kind: continuous
  measured: unknown
- name: pH
  kind: continuous
  measured: unknown
- name: Ca
  kind: continuous
  measured: unknown
- name: Mg
  kind: continuous
  measured: unknown
- name: Na
  kind: continuous
  measured: unknown
- name: CEC
  kind: continuous
  measured: unknown
access_class: open
licence: CC-BY-4.0
download_url: https://zenodo.org/records/8361419
known_gaps:
- "Historical selected-file check found four duplicate curves and target-specific missingness; original Excel and MIR remain uninspected."
- "The observed 16084 matched IDs describe selected OSSL files, not an independently verified original-library specimen total; OSSL is not additional independent data."
- pH is populated for only 21.7% of rows.
- Property methods vary by contributing laboratory; measured-versus-derived status
  not re-checked.
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2026-12-02: Original Zenodo V.002 page and OSSL card reopened; original deposit explicitly states CC BY 4.0, retained here rather than copying the earlier unresolved label. Saved 2026-11-19 selected visible/NIR and laboratory-file audit supports 16084 matched IDs, 1076 channels (350-2500 nm), four duplicate curves and property-specific populated counts. These are historical numerical observations; original Excel and MIR not inspected or asserted equivalent. OSSL/source records overlap, assay methods vary and original independent specimen counts are not recomputed."
part_of: ossl
children: []
related: []
---

# Brazilian Soil Spectral Library (BESB)

Brazilian national soil spectral library, scanned at laboratory scale. The saved selected OSSL v1.3 visible/NIR distribution has 16,084 matched spectral/laboratory IDs at 350–2500 nm. MIR is documented separately but was not inspected; a matched ID is not proof of an independent specimen.

Eight reference-property columns are documented, with different populated counts: sand, clay, organic carbon (ISO 10694 dry combustion), pH (1:1 soil–water), exchangeable Ca, Mg and Na, and CEC (pH 7, NH₄OAc). The selected organic-carbon column is coded to ISO 10694; method-coded documentation is not independent assay validation.

Original source: [Zenodo record 8361419](https://zenodo.org/records/8361419). Contact: José A. M. Demattê (USP/Embrapa).

Original Zenodo V.002 and OSSL documentation were reopened on 2026-12-02. The original deposit explicitly states CC BY 4.0. Numerical observations retain their historical 2026-11-19 selected-file scope.

## Evidence and limitations

Historical checks found 1,076 channels, finite spectra, all 16,084 identifiers matched and four duplicate curves. Target completeness varies: clay has 15,107 values, organic carbon 13,347, pH 3,483 and sodium 661. The pH percentage in the earlier record is approximate; these counts describe the selected distribution, not every release.

Documented OSSL units include carbon/sand/clay in weight %, pH as an index and exchangeable-cation/CEC columns in cmolc/kg. Original unit/method equivalence and specimen independence were not revalidated; property-origin flags remain unknown rather than asserting all references were independently assayed. Original Excel and MIR arrays remain uninspected, and OSSL redistribution must not be counted again.

Sources: [original V.002 deposit and terms](https://zenodo.org/records/8361419); [OSSL contributor card](https://docs.soilspectroscopy.org/datasets/BESB.html).
