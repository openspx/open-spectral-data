---
id: mtq
name: Martinique NIR soil spectral library (MTQ)
record_type: dataset
domains:
- soil-science
status: active
host: IRD Dataverse
landing_page: https://dataverse.ird.fr/dataset.xhtml?persistentId=doi:10.23708/C2TV6W
doi: 10.23708/C2TV6W
citation: "Barthes, B. G., Venkatapen, C., Cambou, A., and Blanchart, E. (2023). Data on soil organic carbon content and stock in Martinique - relations to near infrared spectra. DataSuds, 10.23708/C2TV6W; page displays version 3.1."
platform:
- laboratory
spectral_coverage:
- min:
  max:
  unit: nm
  region: NIR
spectral_units:
- nm
measurement_mode:
- reflectance
count: 98
count_qualifier: exact
reference_variables:
- name: organic carbon
  kind: continuous
  measured: unknown
- name: nitrogen
  kind: continuous
  measured: unknown
- name: clay
  kind: continuous
  measured: unknown
- name: bulk density
  kind: continuous
  measured: unknown
- name: coarse fragments
  kind: continuous
  measured: unknown
- name: sand
  kind: continuous
  measured: unknown
- name: silt
  kind: continuous
  measured: unknown
access_class: open
licence: CC-BY-NC-4.0
download_url: https://dataverse.ird.fr/dataset.xhtml?persistentId=doi:10.23708/C2TV6W
known_gaps:
- Provider reports 98 profiles and 516 tabular observations, not 516 independent profiles or confirmed complete spectral rows. Numeric values and target joins remain uninspected.
- Property methods and measured-versus-derived status are not stated.
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2026-12-02: Institutional DataSuds page (displayed version 3.1) reopened; 98 profiles, 516 tabular observations, NIR description, carbon units and explicit CC BY-NC 4.0 terms checked. Profiles are not interchangeable with observations or confirmed complete spectral rows. The provider identifies SOC gravimetric content in g/kg and volumetric content in g/dm3; stock/volume-derived outcomes need their own method interpretation. No numerical table, target completeness or spectrum-to-target join inspected. The prior 516-sample and unrestricted CC BY labels are corrected, not a scientific validation."
part_of: ossl
children: []
related: []
---

# Martinique NIR soil spectral library (MTQ)

The provider documents 98 profiles and 516 tabular observations in rural Martinique. The earlier OSSL description reports NIR coverage of 1100–2498 nm; this review did not inspect the stored spectral grid or completeness.

The OSSL v1.3 release standardizes organic carbon (ISO 10694), total nitrogen (ISO 13878), clay, sand and silt (ISO 11277), bulk density, and coarse fragments (ISO 11464).

Original source: [IRD Dataverse, doi:10.23708/C2TV6W](https://dataverse.ird.fr/dataset.xhtml?persistentId=doi:10.23708/C2TV6W). Contact: Aurélie Cambou (IRD).

The institutional page was reopened on 2026-12-02. It explicitly specifies CC BY-NC 4.0; the former unrestricted CC BY label was incorrect.

## Evidence and limitations

The current page displays version 3.1 and a table with 516 observations and 721 variables; its description identifies 98 profiles, not 516 independent sites. Not every row is established as having complete spectra and targets. It reports gravimetric carbon in g/kg and volumetric carbon in g/dm³; these quantities are not interchangeable, and derived stocks/volume-based values require their own methods. Existing property origin flags remain unknown rather than declaring every quantity independently measured.

Sources: [institutional dataset and custom terms](https://dataverse.ird.fr/dataset.xhtml?persistentId=doi:10.23708/C2TV6W); [provider-linked paper](https://doi.org/10.1111/ejss.13453). Numerical tables, populated targets and ID alignment were not inspected; no terms were accepted or access requests submitted.
