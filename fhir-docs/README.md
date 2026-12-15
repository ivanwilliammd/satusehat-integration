# FHIR Docs

Canonical documentation workspace for SATUSEHAT SDK generation.

Sources:
- FHIR R4 resource list: https://hl7.org/fhir/R4/resourcelist.html
- FHIR R4 StructureDefinitions / JSON schemas: https://hl7.org/fhir/R4/
- SATUSEHAT docs: https://satusehat.kemkes.go.id/platform/docs

Purpose:
- Track per-resource cardinality.
- Track SATUSEHAT terminology/value set options.
- Track supported `get/search/query by ...` methods.
- Feed future Node/Go/Python SDK generators.

## Raw HL7 sources are not committed

`fhir-docs/sources/hl7-r4/` (34 MB `profiles-resources.json`, 2.5 MB `profiles-types.json`,
2.2 MB `search-parameters.json`) made the package 39 MB heavier. They are unmodified downloads from
the R4 specification and are not read by tests or by the runtime — only by the doc generators that
produced the tables next to this file. Fetch them again when you need to regenerate:

```bash
mkdir -p fhir-docs/sources/hl7-r4 && cd fhir-docs/sources/hl7-r4
for f in profiles-resources.json profiles-types.json search-parameters.json; do
  curl -fsSLO "https://hl7.org/fhir/R4/$f"
done
```
