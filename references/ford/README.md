# OECD FORD 2015 classification

`ford-2015.csv` is a machine-readable extract of the Fields of Research and
Development (FORD) classification published in Table 2.2, "Fields of R&D
classification", of the *Frascati Manual 2015*, printed pages 58–59.

## Source and attribution

OECD (2015), *Frascati Manual 2015: Guidelines for Collecting and Reporting Data
on Research and Experimental Development*, The Measurement of Scientific,
Technological and Innovation Activities, OECD Publishing, Paris.
DOI: [10.1787/9789264239012-en](https://doi.org/10.1787/9789264239012-en).

© OECD 2015. The table is reproduced here as an excerpt with acknowledgment of
the source and copyright owner. OECD content may be copied, downloaded or
printed for personal use, and excerpts may be included in other documents,
provided suitable acknowledgment is given. Public or commercial use and
translation rights must be requested from rights@oecd.org.

The OECD PDF itself is not committed to this repository. The CSV contains the
only material needed from it, the PDF is a large third-party publication, and
its redistribution is governed by the terms above. The DOI and the manual's
landing page are the durable references.

All sources were retrieved on 2026-12-10.

## File format

- Columns: `code,label,level,parent`.
- 48 rows after the header: six level-1 broad fields and 42 level-2
  sub-fields.
- `level` is `1` for a broad field and `2` for a sub-field.
- `parent` is empty at level 1 and the broad-field code at level 2.
- Row order follows the official table: each broad field immediately followed
  by its sub-fields, in code order.
- Encoding is UTF-8 with LF line endings. Labels are verbatim from the PDF,
  including "Nano-technology" and "Other medical science". Fields containing
  commas are quoted using minimal RFC 4180 quoting; no other field is quoted.

## Verification

Primary extraction was from `frascati_manual_2015_oecd.pdf`, Table 2.2
(printed pp. 58–59; PDF pages 60–61). Every row was then checked against the
other sources as follows.

| File | Rows checked | Result |
| --- | --- | --- |
| `uis_ford_table1_archived.html` | All 48 | Table 1 of the archived UIS page matches every code and label exactly after normalising whitespace. |
| `ssif2025_uka_scb.xlsx` | All 48 | Levels 1–2 (columns A and B, English labels in column E) match positionally: groups `101`–`605` correspond to `1.1`–`6.5`. Seven labels differ; see below. |
| `ford_codelist_oecd_sdmx.xml` | 6 level-1 rows | OECD SDMX codelist `CL_FORD` (v1.0) confirms all six broad-field codes and labels. It contains no level-2 codes. |

The SDMX codelist also contains aggregate codes (`_T`, `FORD_1T4`,
`FORD_5_6`, `NEC`, `CAP_EX_NEC`, `_Z`) that are not part of the 48-row
classification and are therefore excluded.

## Disagreements between sources

The CSV keeps the PDF label in every case. The SSIF workbook uses its own
national group labels for the same positional categories, so the following
differences are recorded rather than resolved:

| Code | FORD 2015 (PDF) | SSIF 2025 English label |
| --- | --- | --- |
| 1.1 | Mathematics | Mathematical sciences |
| 1.6 | Biological sciences | Biological Sciences (Medical aspects at 3 and agricultural at 4) |
| 3.5 | Other medical science | Other Medical and Health Sciences |
| 4.1 | Agriculture, forestry, and fisheries | Agriculture, Forestry and Fisheries |
| 5.1 | Psychology and cognitive sciences | Psychology |
| 5.3 | Education | Educational Sciences |
| 6.4 | Arts (arts, history of arts, performing arts, music) | Arts |

Notes:

- 1.6 and 6.4 differ only by an added scope note and an abbreviated label
  respectively; the underlying category is the same.
- 4.1 differs only in punctuation and capitalisation.
- All other SSIF labels agree with the PDF ignoring case.
- SSIF group `207` is labelled *Naturresursteknik* in Swedish while its English
  label, "Environmental Engineering", matches FORD 2.7. The CSV follows the
  English label; the Swedish term has a narrower natural-resource reading.
- The UIS HTML and the SDMX codelist show no disagreements with the PDF.
