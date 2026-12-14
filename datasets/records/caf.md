---
id: caf
name: Central Africa soil spectral library (CAF)
record_type: dataset
domains:
- soil-science
status: active
host: ETH Zurich
landing_page: https://doi.org/10.5281/zenodo.6786666
doi: 10.5281/zenodo.6786666
citation: Summerauer, L., et al. Soil spectral library for Central Africa. Zenodo.
platform:
- laboratory
spectral_coverage:
- min: 600
  max: 4000
  unit: cm-1
  region: documented standardized OSSL MIR
spectral_units:
- cm-1
measurement_mode:
- absorbance
count: 1852
count_qualifier: exact
reference_variables:
- name: total carbon
  kind: continuous
  measured: unknown
- name: total nitrogen
  kind: continuous
  measured: unknown
- name: pH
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
- name: Al
  kind: continuous
  measured: unknown
- name: Fe
  kind: continuous
  measured: unknown
- name: Ca
  kind: continuous
  measured: unknown
- name: Mg
  kind: continuous
  measured: unknown
- name: K
  kind: continuous
  measured: unknown
- name: Mn
  kind: continuous
  measured: unknown
- name: Na
  kind: continuous
  measured: unknown
- name: P
  kind: continuous
  measured: unknown
access_class: open
licence: unknown
download_url: https://doi.org/10.5281/zenodo.6786666
known_gaps:
- "CAF and CASSL may describe overlapping versions of the same source library; specimen membership and release equivalence have not been compared."
- "Original Zenodo terms were inaccessible; maintainer CC-BY is not a confirmed original-deposit licence. Reported counts and reference columns are not locally validated."
- Property methods and measured-versus-derived status are not stated.
confidence: medium
last_verified: '2026-12-02'
verification_notes: "2026-12-02: OSSL maintainer card reopened; reported 1852 rows, standardized MIR absorbance, 600-4000 cm-1 and source routes documented. Original Zenodo retrieval failed; original deposit licence and numerical values remain unverified. CAF and CASSL may overlap; membership equivalence has not been compared, so counts must not be added. No new file inspection; date covers maintainer documentation, not original-file transformations or scientific accuracy."
part_of: ossl
children: []
related:
- cassl
---

# Central Africa soil spectral library (CAF)

The OSSL maintainer reports 1,852 rows for a Central African MIR representation, standardized to 600–4000 cm⁻¹ from an original range of 600–7500 cm⁻¹. These are documented, not locally observed original-file counts or axes.

The OSSL v1.3 release standardizes total carbon, total nitrogen, pH, clay, silt, sand, and aqua-regia-extractable Al, Fe, Ca, Mg, K, Mn, Na and P.

Original source: [Zenodo record 6786666](https://doi.org/10.5281/zenodo.6786666). Contact: Laura Summerauer (ETH Zurich).

The OSSL card reopened on 2026-12-02 identifies stored absorbance, distinct from diffuse-reflectance acquisition. Original Zenodo access failed; original-file signal conventions and reuse terms remain unresolved.

## Evidence and limitations

No numerical spectra, target completeness or ID joins were inspected. The related CASSL repository may share specimens or release ancestry; the 1,852 and lower-bound 1,800 descriptions are not additive independent populations. The original licence remains unknown rather than inferred from OSSL attribution. Existing reciprocal related links are retained; no records are merged or deleted.

Sources: [OSSL card](https://docs.soilspectroscopy.org/datasets/CAF.html); [original deposit](https://doi.org/10.5281/zenodo.6786666); [related author repository](https://github.com/laura-summerauer/ssl-central-africa).
