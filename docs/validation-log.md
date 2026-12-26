# Validation log

Record observed results only. All tests below are pending, and the expected results are not claims of successful execution.

| Test | Expected result | Actual result | UTC timestamp | Evidence |
| --- | --- | --- | --- | --- |
| PIPELINE-001 | Marker ingested in Syslog | Pending | — | E03 |
| AUTH-NEG-001 | Three ingested failures; no detection for this test | Pending | — | E06 |
| AUTH-POS-001 | At least five matching records; scheduled rule fires | Pending | — | E06–E07 |
| PRIV-NEG-001 | Review event ingested, no grant alert | Pending | — | E09 |
| PRIV-POS-001 | Grant event ingested; NRT rule fires | Pending | — | E08–E09 |
| CASE-001 | Auth incident investigated, documented and closed | Pending | — | E10 |
| CASE-002 | Privileged access incident investigated, documented and closed | Pending | — | E11 |
| AUTO-001 | Fresh lab incident receives scoped automation action | Pending | — | E12–E13 |
| COST-001 | Usage reviewed; unnecessary collection stopped | Pending | — | E14 |

## Test execution notes (duplicate for each run)

- Test ID and rule version:
- UTC source time:
- UTC ingestion time (if observable):
- UTC alert / incident time:
- Expected:
- Observed (actual count / entity / disposition):
- Pass / fail / blocked:
- Evidence path:
- Limitations, false positives, duplicates, or adjustments:
