# Controlled positive scheduled detection validation — AUTH-POS-001

**Date:** 27 December 2026 (UTC)  
**Verdict:** PASS — positive detection observed, six source/cloud records, two distinct Medium alerts with two linked Sentinel incident records, and two successful covering analytics executions. No assertion of real compromise.

## Scope and preflight

Personally owned UbuntuVM lab, Azure Arc/AMA and workspace `sentinel-soc-lab`. This test is independent of the completed Defender Incident 8 case (AUTH-NEG-001). No real authentication was attempted: all six records were generated with `logger`, using the lab marker, alias and documentation-only IP.

Defender Advanced Hunting could not resolve `Syslog` for the preflight query ([E02-64](../evidence/phase-02/64-defender-syslog-semantic-error.webp)); this is a context/schema error, not a count of zero or evidence that ingestion failed. The selected workspace was not established in that capture. Azure Log Analytics Logs for the intended workspace successfully returned HostEvents=115, KnownLabEvents=19, ExistingEvents=0 and LastSeen=2026-12-27T08:17:01.126616Z over the previous seven days ([E02-65](../evidence/phase-02/65-auth-pos-001-preflight-baseline.webp)). This establishes a fresh test ID in the searched host/workspace/time scope and restored query access through Azure, not that Defender Advanced Hunting permissions or workspace configuration were repaired. See [troubleshooting](troubleshooting.md).

## Reopened rule configuration (read-only review evidence)

| Setting | Observed | Evidence |
| --- | --- | --- |
| Rule name, severity, type, state | LAB - Repeated Failed Authentication; Medium; Scheduled; Enabled | [E02-66](../evidence/phase-02/66-scheduled-rule-enabled-overview.webp), [E02-74](../evidence/phase-02/74-saved-rule-inventory-t1110.webp) |
| Detection filters | Syslog; ago(10m); contains SOC_LAB and event=failed_auth; visible start of extraction | [E02-67](../evidence/phase-02/67-saved-query-filters.webp) |
| Grouping and threshold | Computer, AccountName, SourceIP, TestId; FailedAttempts >= 5; TimeGenerated = LastSeen | [E02-68](../evidence/phase-02/68-saved-query-grouping-threshold.webp) |
| Frequency / lookback | 5 minutes / 10 minutes; automatic start | [E02-69](../evidence/phase-02/69-saved-query-schedule.webp) |
| Alert threshold / grouping | Number of returned aggregate rows > 0; alert for each result | [E02-70](../evidence/phase-02/70-saved-alert-threshold-grouping.webp) |
| Incident creation | Enabled; related-alert grouping toggle partially visible, full setting not established | [E02-71](../evidence/phase-02/71-saved-incident-creation.webp) |
| Entity mapping | Account.Name = AccountName; IP.Address = SourceIP; Host.HostName = Computer | [E02-72](../evidence/phase-02/72-saved-entity-mapping.webp) |
| Custom details | TestID = TestId; FailedAttempts = FailedAttempts | [E02-73](../evidence/phase-02/73-saved-custom-details.webp) |
| MITRE mapping | Credential Access / T1110 (simulated scenario) | [E02-74](../evidence/phase-02/74-saved-rule-inventory-t1110.webp) |

The reopened editor shows critical persisted settings, not the entire saved query. No save/change is evidenced. The actual named rule's successful alert/incident outputs and SentinelHealth rows are independently observed in the intended Log Analytics workspace. At this stage full saved query text and resource scope were unverified. The subsequent [E02-99–105 review](phase-02-scheduled-detection.md#e02-99-through-e02-105--complete-saved-query-exact-rule-identity-and-workspace-verification) verified the complete supplied query matches the repository detection logic, and the exact saved rule GUID and intended workspace matched SentinelHealth resource identity. This is not a full ARM export. E02-66 rule identifier is masked.

## Source and ingestion reconciliation

Source generation ([E02-75](../evidence/phase-02/75-auth-pos-001-source-generation.webp)) recorded UTC time `2026-12-27T08:31:08Z` and ran a single loop:

```bash
date -u '+%Y-%m-%dT%H:%M:%SZ'
for i in {1..6}; do
    logger -p authpriv.warning -t soc-lab \
        "SOC_LAB event=failed_auth user=lab-user src=192.0.2.23 test=AUTH-POS-001 attempt=$i"
    sleep 1
done
```

Local `journalctl -t soc-lab --since "10 minutes ago" --no-pager | grep -F "test=AUTH-POS-001"` shows exactly six visible messages and attempt numbers 1–6 ([E02-76](../evidence/phase-02/76-auth-pos-001-source-journal.webp)). The [observed cloud aggregation](../queries/05c-auth-pos-001-cloud-count-observed.kql) returned one UbuntuVM group, 6 records, attempt set [1,2,3,4,5,6] ([E02-77](../evidence/phase-02/77-auth-pos-001-cloud-query.webp)–[E02-79](../evidence/phase-02/79-auth-pos-001-cloud-utc-detail.webp)).

- FirstSeen UTC: 2026-12-27T08:31:08.403293Z.
- LastSeen UTC: 2026-12-27T08:31:13.458547Z.
- Event timestamp span: approximately 5.055 seconds; no claim of measured ingestion latency.
- Source/cloud count and distinct attempts reconcile 6/6 in this query scope. The observed cloud query matches by test marker and host, not an independent full-field comparison of each message. Six source events are not twelve events even though two alerts each describe six attempts.

## Alert and incident reconciliation

The [SecurityAlert inventory](../queries/05d-auth-pos-001-alert-inventory-observed.kql) searches from 08:25 UTC using exact rule name and test-reference presence in ExtendedProperties ([E02-80](../evidence/phase-02/80-auth-pos-001-alert-inventory-query.webp), [E02-81](../evidence/phase-02/81-auth-pos-001-first-alert.webp)). The first result has Medium severity, test reference AUTH-POS-001, TimeGenerated 08:39:59.981523Z, and StartTime and EndTime both 08:31:13.458547Z. An initial [inner join](../queries/05e-auth-pos-001-first-incident-observed.kql) matches SystemAlertId against expanded SecurityIncident.AlertIds; it returns Sentinel IncidentNumber 2, Medium, New, CreatedTime and LastModifiedTime 08:40:23.27Z ([E02-82](../evidence/phase-02/82-auth-pos-001-first-incident-query.webp), [E02-83](../evidence/phase-02/83-auth-pos-001-first-incident.webp)). No closure action was performed or evidenced.

The [entity/custom-details query](../queries/05f-auth-pos-001-entity-details-observed.kql) parses ExtendedProperties.Custom Details and Entities ([E02-84](../evidence/phase-02/84-auth-pos-001-entity-detail-query.webp), [E02-85](../evidence/phase-02/85-auth-pos-001-entity-detail-results.webp)); six rows show two repeated triplets with Account=lab-user, IP=192.0.2.23, Host=UbuntuVM, TestID=["AUTH-POS-001"] and FailedAttempts=["6"]. Six entity rows alone do not establish six events or six alerts. The [deduplication query](../queries/05g-auth-pos-001-distinct-alerts-observed.kql) groups by SystemAlertId, counts records per ID and calculates entity count ([E02-86](../evidence/phase-02/86-auth-pos-001-alert-dedup-query.webp)–[E02-88](../evidence/phase-02/88-auth-pos-001-first-alert-expanded.webp)). Two distinct groups each have one SecurityAlert record, three entities, the expected test ID and six attempts.

A later [left outer join](../queries/05h-auth-pos-001-alert-incident-links-observed.kql) keeps the earliest record per SystemAlertId and joins exact expanded incident alert IDs after selecting the latest incident snapshot per IncidentNumber ([E02-89](../evidence/phase-02/89-auth-pos-001-alert-incident-link-query.webp)–[E02-91](../evidence/phase-02/91-auth-pos-001-second-incident-expanded.webp)). Both alerts have an observed incident link.

| Alert TimeGenerated UTC | Records per ID | Entities | Custom failed attempts | Sentinel IncidentNumber | Observed severity / status |
| --- | ---: | ---: | ---: | ---: | --- |
| 08:39:59.981523 | 1 | 3 | 6 | 2 | Medium / New |
| 08:45:01.8499867 | 1 | 3 | 6 | 3 | Medium / New |

The two alert record timestamps are about 5 minutes 1.868 seconds apart. The numbers above are the `SecurityIncident.IncidentNumber` values in Azure Logs, not verified Defender incident display IDs. Do not conflate with Defender Incident 8 or claim these incidents were assigned, investigated or closed. The distinct IDs were grouped and joined but were not projected into the result captures; preserving this avoids unnecessary unique identifiers.

## Execution history and overlapping windows

The [coverage query](../queries/05i-auth-pos-001-health-window-correlation-observed.kql) searches SentinelHealth for successful or unsuccessful runs of the named scheduled rule whose reported query window overlaps the exact first and last test event timestamps. On the first check, it returned no matches ([E02-92](../evidence/phase-02/92-auth-pos-001-health-window-query.webp), [E02-93](../evidence/phase-02/93-auth-pos-001-health-no-match-initial.webp)). The [broader health history query](../queries/05j-auth-pos-001-broader-health-history-observed.kql) retrieved recent runs ([E02-94](../evidence/phase-02/94-auth-pos-001-broader-health-query.webp), [E02-95](../evidence/phase-02/95-auth-pos-001-broader-health-results.webp)); eight visible rows were Success with 0 results and 0 alerts, most recent TimeGenerated 08:54:56.566 UTC and window 07:14:56.388–07:24:56.388 UTC, before the test. This established telemetry availability but not coverage or detection failure. Reported health record times were approximately 90 minutes later than window ends. The operator waited and reran the original coverage query ([E02-96](../evidence/phase-02/96-auth-pos-001-health-window-rerun.webp)), yielding two successful covering records, both expanded separately ([E02-97](../evidence/phase-02/97-auth-pos-001-first-health-window-success.webp), [E02-98](../evidence/phase-02/98-auth-pos-001-second-health-window-success.webp)).

| UTC (2026-12-27) | Window 1 | Window 2 |
| --- | --- | --- |
| Health TimeGenerated | 10:04:56.5960422 | 10:09:56.8699202 |
| WindowStart | 08:24:56.3886503 | 08:29:56.3886503 |
| WindowEnd | 08:34:56.3886503 | 08:39:56.3886503 |
| Status | Success | Success |
| CoversAll | true | true |
| QueryResults | 1 | 1 |
| AlertsGenerated | 1 | 1 |

Both ten-minute windows contain all six source event timestamps. Each run returned one aggregated result and generated one alert; the configured five-minute cadence creates an overlapping five-minute segment. The two distinct alert groups with the same test ID, six attempts and three entities, plus exact incident links, are consistent with repeat detection of the same six events across overlapping windows. No run-to-SystemAlertId join is shown, so a one-to-one association of a particular health row with a particular alert ID is not independently established. Health TimeGenerated is a record timestamp, not the rule execution time or a measure of alert latency. Approximate 90-minute offset is observed, not a universal service guarantee. No additional source events, rule tuning or alert grouping change was performed to obtain the later results.

## Verdict and follow-up

**AUTH-POS-001: PASS.** Source generation, count reconciliation, expected custom details/entities, two distinct alerts and incident links, and successful observed covering executions are evidenced. The clean AUTH-NEG-002 remains a pass for observed negative behavior only, with original timely-ingestion limitation intact. AUTH-NEG-001 remains invalid as a scheduled negative test due to ID reuse, and its completed Incident 8 lab case is unchanged.

The subsequent saved-rule query/scope verification passed. Next: assess whether duplicate handling needs a controlled tuning test with a fresh ID, and document genuine incident dispositions if performed. Formal NRT tests, second written case, automation and cost/teardown checks remain outstanding. Do not reuse AUTH-POS-001 for future test generation.

## Evidence and reproducibility

All 35 supplied captures are indexed in the [evidence register](../evidence/README.md), E02-64–98; original screenshots are retained as pixel-preserving sanitized copies, metadata removed, with opaque identifier masks in E02-66, E02-85, E02-96 and E02-97. Query-only captures can show prior results and are not treated as fresh outcomes. Relative-time queries reproduce the observed method only when run within the applicable time range; use fixed UTC bounds for historical reanalysis. Some query lines were clipped in health captures; the supplied query is retained, without claiming that every lower line was independently visible. No live KQL re-execution is claimed by this documentation commit.
