---
id: hsdos
name: Hungarian Soil Degradation Observation System spectral library (HSDOS)
record_type: dataset
domains:
- soil-science
status: active
host: HUN-REN ATK
landing_page: https://zenodo.org/records/14610222
doi: 10.5281/zenodo.14610222
citation: Mészáros, J., et al. Hungarian Soil Degradation Observation System soil
  spectral library. Zenodo.
platform:
- laboratory
spectral_coverage:
- min: 350
  max: 2500
  unit: nm
  region: maintainer-documented visible/near-infrared
spectral_units:
- nm
measurement_mode:
- reflectance
count: 5490
count_qualifier: exact
reference_variables:
- name: pH
  kind: continuous
  measured: unknown
- name: organic carbon
  kind: continuous
  measured: unknown
- name: CaCO3
  kind: continuous
  measured: unknown
- name: EC
  kind: continuous
  measured: unknown
- name: nitrogen
  kind: continuous
  measured: unknown
- name: phosphorus
  kind: continuous
  measured: unknown
- name: potassium
  kind: continuous
  measured: unknown
access_class: open
licence: unknown
download_url: https://zenodo.org/records/14610222
known_gaps:
- Original Zenodo terms were not accessible; a source-card CC-BY label does not establish the original deposit licence or version.
- OSSL lists VNIR only, while the catalogue badges include MIR; no MIR files are listed.
- Methods are named in OSSL but measured-versus-derived status is not re-checked.
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2026-12-02: OSSL maintainer card reopened; 5490 reported rows, visible/NIR file routes, reflectance intensity and 350-2500 nm range documented. Broad MIR badges do not establish a MIR download. Original Zenodo retrieval failed; original-deposit licence, target completeness and property-level measured/derived status remain unresolved. OSSL source-card CC-BY is not independently confirmed original-deposit CC BY 4.0. No numerical files inspected; the date covers maintainer documentation only."
part_of: ossl
children: []
related: []
---

# Hungarian Soil Degradation Observation System spectral library (HSDOS)

The OSSL maintainer reports 5,490 rows for this Hungarian visible/NIR representation, 350–2500 nm; these are not locally counted original specimens.

The OSSL v1.3 release standardizes pH, organic carbon (Walkley–Black), CaCO₃ (ISO 10693), electrical conductivity (ISO 11265), total nitrogen, and ammonium-lactate-extractable P and K.

Original source: [Zenodo record 14610222](https://zenodo.org/records/14610222). Contact: János Mészáros (HUN-REN ATK).

The OSSL card was reopened on 2026-12-02 and lists visible/NIR exports and reflectance intensity. Its MIR badge is not a verified MIR file route. Original Zenodo access failed, so original reuse terms remain unresolved.

## Evidence and limitations

OSSL lists method-coded laboratory properties, but their numerical values, units, joins and measured-versus-derived status were not rechecked in original files. Reported rows, instrument co-scans and scan repeats do not establish independent specimens. Licence unknown records a verification gap, not a new prohibition.

Sources: [maintainer card](https://docs.soilspectroscopy.org/datasets/HSDOS.html); [original deposit](https://zenodo.org/records/14610222).
