---
id: icraf-isric
name: ICRAF-ISRIC global VNIR soil spectral library
record_type: dataset
domains:
- soil-science
status: active
host: ISRIC — World Soil Information / ICRAF
landing_page: https://data.isric.org/geonetwork/srv/eng/catalog.search#/metadata/1081ac75-78f7-4db3-b8cc-23b78a3aa769
doi: 10.34725/DVN/MFHA9C
citation: 'ICRAF and ISRIC. A globally distributed soil spectral library: visible
  near infrared diffuse reflectance spectra.'
platform:
- laboratory
spectral_coverage:
- min: 350
  max: 2500
  unit: nm
  region: historically inspected OSSL visible/near-infrared selection
spectral_units:
- nm
measurement_mode:
- reflectance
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
- name: CEC
  kind: continuous
  measured: unknown
- name: texture
  kind: continuous
  measured: unknown
access_class: open
licence: unknown
download_url: https://data.worldagroforestry.org/dataset.xhtml?persistentId=doi:10.34725/DVN/MFHA9C
known_gaps:
- "Joined clay has 3740 populated values, organic carbon 3700 and water-pH 3776; exact ID matching does not establish completeness for every property."
- "Site file has 56 populated country codes versus 58 reported; MIR and original-source numerical equivalence remain uninspected."
- "Original deposit terms were not verified; OSSL source-card CC-BY is retained as documentation, not a confirmed original CC BY 4.0 licence."
- Historical selection has 4438 spectral rows and 4073 laboratory rows; 365 spectral IDs have no lab match. Neither count establishes an independent specimen total.
- Property methods and measured-versus-derived status are not stated.
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2026-12-02: OSSL contributor card reopened; original Dataverse inaccessible and ISRIC link redirected to a generic catalogue shell, not verified dataset metadata. Saved 2026-11-19 selected visible/NIR and lab-file audit supports 4438 spectra, 4073 lab rows, 365 unmatched spectral IDs and 3740 populated clay values. These are historical numerical checks, not a new download or independently verified specimen total. Site file has 56 populated country codes versus 58 reported. Original reuse terms, method differences and uninspected modalities remain unresolved; source-card CC-BY is not confirmed original-deposit CC BY 4.0."
part_of: ossl
children: []
related: []
---

# ICRAF-ISRIC dataset

A Globally Distributed Soil Spectral Library Visible Near Infrared Diffuse Reflectance Spectra

The original provider description reports visible/near-infrared spectra for 4,438 soil records selected from the Soil Information System (ISIS) of the International Soil Reference and Information Centre (ISRIC). The samples consist of all physically archived samples at ISRIC in 2004 for which soil attribute data was available. The spectra were measured at the World Agroforestry Center's (ICRAF) Soil and Plant Spectral Diagnostic Laboratory. The samples are from 58 countries spanning Africa, Asia, Europe, North America, and South America. Associated attribute data, such as geographical coordinates, horizon (depth), and physical and chemical properties, are provided in a single relational database. The purpose of the library is to provide a resource for research and applications for sensing soil quality both in the laboratory and from space.

[download link](https://data.isric.org/geonetwork/srv/eng/catalog.search#/metadata/1081ac75-78f7-4db3-b8cc-23b78a3aa769)

[download link](https://data.worldagroforestry.org/dataset.xhtml?persistentId=doi:10.34725/DVN/MFHA9C)

paper: Exploring the impact of different input data types on soil variable estimation using the ICRAF-ISRIC global soil spectral database.

## Evidence and limitations

The saved 2026-11-19 selected-file audit found 4,438 visible/NIR spectra × 1,076 channels, but only 4,073 laboratory IDs. Exactly 365 spectra lack a laboratory match. No missing/duplicate spectral rows were found; target missingness remains property-specific, including 3,740 clay values, 3,700 carbon values and 3,776 water-pH values. These are inspected-file observations, not a new original-library specimen count.

Selected OSSL carbon/clay fields use weight % and pH fields use an index; methods and completeness differ between columns. The site file contains 56 populated country codes versus 58 reported countries. MIR and original data files were not inspected. OSSL/source counts overlap, and repeated sites/depths may be related. Original licence remains unknown; a CC-BY maintainer label is not confirmed original-deposit CC BY 4.0.

Sources: [OSSL contributor card](https://docs.soilspectroscopy.org/datasets/ICRAF_ISRIC.html); [selected spectra](https://storage.googleapis.com/soilspec4gg-public/datasets/ICRAF_ISRIC/ossl_visnir_v1.3.csv.gz); [selected laboratory file](https://storage.googleapis.com/soilspec4gg-public/datasets/ICRAF_ISRIC/ossl_soillab_v1.3.csv.gz). The current original Dataverse route failed and ISRIC returned a generic catalogue shell; neither is presented as successful original-source revalidation.
