# Phase 2 — Initial KQL baseline and detection preparation

**Captured:** 26 December 2026  
**Status:** BASELINE-001 passed; scheduled detection and incident validation pending.

## Objective

Establish an initial view of available Linux Syslog telemetry before creating an authentication-related detection. Use only the personally owned lab.

## E02-01 — Facility and severity baseline

The [observed KQL query](../queries/01b-kql-baseline-observed.kql) ran in Advanced Hunting with `sentinel-soc-lab` selected. It filters the last hour to `UbuntuVM`, then counts events grouped by facility and severity and sorts by count.

```kusto
Syslog
| where TimeGenerated >= ago(1h)
| where Computer == "UbuntuVM"
| summarize EventCount = count() by Facility, SeverityLevel
| order by EventCount desc
```

| Facility | SeverityLevel | EventCount | Share of observed events |
| --- | --- | ---: | ---: |
| authpriv | info | 10 | 90.9% |
| authpriv | warning | 1 | 9.1% |
| **Total** | | **11** | **100%** |

![KQL baseline query and results](../evidence/phase-02/01-kql-baseline-facility-severity.webp)

The query returned two grouped rows, representing 11 events, with a runtime of 8.873 seconds. This is query runtime, not ingestion latency. No exact UTC query execution time is visible. This aggregation confirms the presence of authpriv telemetry at both observed severity levels. It does not establish individual event outcomes, link the warning conclusively to PIPELINE-001, establish that other facilities are disabled, or prove a sustained normal-activity baseline. No sensitive values were observed in the selected screenshot; its pixel content is preserved and metadata stripped.

## Next validation steps

Inspect a small sample of raw Syslog records, using only sanitized lab-owned logs, to assess message format. Then develop and test the existing [scheduled synthetic authentication detection](../detections/01-repeated-failed-authentication.kql), using separate negative and positive test IDs. These are planned tests, not observed results. Confirm the saved DCR facilities, connector status and cost controls separately.
