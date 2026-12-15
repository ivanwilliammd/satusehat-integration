# Master-data CSVs — not shipped in the package

The CSV exports read by the `database/seeders/*.php.stub` seeders are **not** bundled any more: they
were 107 MB inside `vendor/` (SNOMED CT 44 MB, LOINC 20 MB, LOINC answer 12 MB, FHIR R4 term/valueset
17 MB, KFA, KPTL, ICD-10, ICD-9-CM, CVX, UCUM, kode wilayah).

Download them from **https://terminology.ivanmd.id/unduh** and save the file here as `<dataset>.csv`
(e.g. `icd10.csv`). Each file is characterised in the README section *Master data (seed datasets)*:
which seeder reads it, and with which delimiter.

Two groups cannot come from the portal, because the portal only serves data it may redistribute:

| File | Why it is not on /unduh | Where to get it |
|---|---|---|
| `snomedct.csv` | SNOMED CT licence | your SNOMED International / NLM licence copy (RF2 export as `snomedct.csv`) |
| `loinc.csv`, `loinc_answer.csv` | LOINC licence | your LOINC account (terms-of-use download) |
| `fhirr4term.csv`, `fhirr4vs.csv` | derived from the FHIR R4 specification, not a terminology dataset | build from the R4 specification packages you already use |

Empty directory on purpose: `git` does not store empty directories, this README keeps it present so
`vendor:publish` and the seeders find the path.
