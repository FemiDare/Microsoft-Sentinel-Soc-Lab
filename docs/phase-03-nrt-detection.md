# Phase 3 — Near-real-time privileged-access detection

**Completed 27 December 2026 (controlled lab).** Negative and positive tests passed in the observed scope; exact rule identity, successful health-window outcomes, entity mapping, incident correlation and CASE-002 closure verified. No real privilege change occurred.

## 1. Preconditions and rule configuration

In Azure Logs, select `sentinel-soc-lab` and run the seven-day baseline: 191 UbuntuVM events, 25 SOC_LAB entries, zero existing matches for either test ID; latest event 2026-12-27T11:35:01.739399Z. This establishes freshness only within that query scope. See E03-01–02.

| Setting | Observed configuration |
| --- | --- |
| Name | LAB - Simulated Privileged Access Grant |
| Rule type / status | Near-real-time (NRT), enabled |
| Severity | High |
| MITRE ATT&CK | Persistence / T1098 Account Manipulation (conceptual simulation) |
| Detection | [Saved detection KQL](../detections/02-privileged-access-grant.kql): Syslog, SOC_LAB, event=privileged_access, action=grant; extract account, role and test ID; require nonempty account/test ID |
| Entities | Account.Name ← AccountName; Host.HostName ← Computer |
| Custom details | TestID ← TestId; GrantedRole ← GrantedRole |
| Alert grouping | One alert per event; suppression off |
| Incident creation | Enabled; incident alert grouping disabled (Defender correlation may still occur) |
| Automated response | None configured in this phase |

The NRT wizard was validated, saved and reopened (E03-03–13, E03-31–34); the visible saved logic matches the existing repository detection. The inventory shows two active rules: this High NRT rule and the Medium scheduled authentication rule. Use the NRT rule's supported fixed cadence, not a custom scheduled lookback. The detector deliberately matches synthetic markers; it does not validate actual privileges or constitute production-ready detection. 

## 2. Execute controlled tests

Run only in your own lab. In a fresh execution, replace each test ID consistently in source commands and queries; do not reuse IDs. Check freshness first. The observed commands were:

```bash
date -u '+%Y-%m-%dT%H:%M:%SZ'
logger -p authpriv.warning -t soc-lab 'SOC_LAB event=privileged_access action=review role=admin user=lab-admin test=PRIV-NEG-001'
journalctl --utc -t soc-lab --since "10 minutes ago" --no-pager | grep -F "test=PRIV-NEG-001"

date -u '+%Y-%m-%dT%H:%M:%SZ'
logger -p authpriv.warning -t soc-lab 'SOC_LAB event=privileged_access action=grant role=admin user=lab-admin test=PRIV-POS-001'
journalctl --utc -t soc-lab --since "10 minutes ago" --no-pager | grep -F "test=PRIV-POS-001"
```

One local journal event and one matching cloud Syslog row were seen per test (UbuntuVM, authpriv, warning). The negative action was review; the positive action was grant. The logger commands generate synthetic messages only. No user, group or operating-system permission was altered.

| Test | Expected | Observed | Result |
| --- | --- | --- | --- |
| PRIV-NEG-001 | One ingested review event; no matching alert | One source/cloud row; initial matching-rule alert count 0; later distinct negative alerts 0; covering health row Success, 0 results, 0 alerts | PASS |
| PRIV-POS-001 | One ingested grant event; one High alert; incident and entities | One source/cloud row; one distinct High alert; TestID PRIV-POS-001 and GrantedRole admin; lab-admin account, UbuntuVM host; linked Sentinel #4 / Defender XDR #11; covering health row Success, 1 result, 1 alert | PASS |

E03-14–18 document the negative test; E03-15 is an editor-selection error, not a query outcome. E03-19–23 capture the positive source and cloud event and deduplicated alert inventory (total 1, negative 0, positive 1). E03-24–28 inspect the earliest alert record per SystemAlertId and custom details (arrays containing PRIV-POS-001 and admin), two entities and expanded account/host rows. E03-29–30 join exact alert IDs to the latest incident records and verify one linked New High incident, Sentinel #4.

## 3. Measured timeline (UTC, 27 December 2026)

| Event | UTC time |
| --- | --- |
| Negative Syslog TimeGenerated | 11:56:58.060369Z |
| Negative approximate ingestion | 11:57:26.9991765Z |
| Positive Syslog TimeGenerated | 12:08:51.207848Z |
| Positive approximate ingestion | 12:09:26.5756593Z |
| Positive earliest SecurityAlert TimeGenerated | 12:11:45.3832541Z |
| Sentinel incident created | 12:11:54.0633333Z |
| Sentinel incident closed | 13:46:30.5054788Z |

Observed event-to-ingestion differences: negative 28.94 s; positive 35.37 s. Positive event-to-alert 174.18 s; approximate ingestion-to-alert 138.81 s; alert-to-incident 8.68 s; event-to-incident 182.86 s. These are differences between observed fields, not an SLA or benchmark. `ingestion_time()` is approximate. Only two source events were tested.

## 4. Runtime verification with SentinelHealth

Initial identity query returned no rows (E03-35–36). Broader analytics-rule health inventory (E03-37–38) showed 81 successful scheduled-rule records, zero failures, but no NRT rows in that scope. Missing health records did not mean that NRT failed: alert and incident evidence already existed. Do not change a working rule just because health data is not yet visible.

The later exact-rule health query (E03-82–83) used the saved rule GUID locally, extracted workspace and rule identifiers from SentinelResourceId, and compared them to the expected values. WorkspaceMatch=true, RuleIdMatch=true, 36 total records, 36 Success, 0 Failure; latest health TimeGenerated 13:54:37.8227529Z. Counts are records, not necessarily unique executions. The private GUID is masked in screenshots and replaced by a placeholder in the reproducible query.

Next, E03-84–88 compare each approximate ingestion timestamp with the normalized bounds of its reported NRT query window:

| Test | ReportedStart (UTC) | ReportedEnd (UTC) | HealthTime (UTC) | Status | Results | Alerts |
| --- | --- | --- | --- | --- | ---: | ---: |
| PRIV-NEG-001 | 11:56:37.8915878Z | 11:57:37.8824661Z | 13:27:38.2248449Z | Success | 0 | 0 |
| PRIV-POS-001 | 12:08:38.5840401Z | 12:09:37.7727951Z | 13:39:37.9845129Z | Success | 1 | 1 |

Negative row CoversNegative=true / CoversPositive=false; positive row CoversNegative=false / CoversPositive=true. The TimeGenerated values of those health records are about 90 minutes after the reported window ends; this is not a measurement of actual publication latency. The scope and identity match, interval coverage, health counts and independent deduplicated alert/incident evidence substantiate the expected outcomes. A historical comparison with an approximate ingestion timestamp is not an exact per-event processing trace; the run-to-alert ID was not directly joined. No assertion is made about executions outside this observation.

## 5. Incident investigation and access recovery

During triage, the Defender queues initially showed no incidents or alerts, despite Azure Logs confirming four incidents. Direct XDR navigation returned an explicit access denial. The observed role assignment changes, sign-in error, recovered queues and actual incident-management capability are documented in [Defender unified RBAC troubleshooting](defender-unified-rbac-troubleshooting.md). The access recovery is not proof that the custom role alone grants every required permission.

[CASE-002](../cases/incident-011-privileged-access-grant.md) documents exact incident ID mapping, evidence, ownership, comment, expected-activity classification, closure, linked alert resolution and audit trail. The separate SentinelHealth task mentioned in the incident comment was subsequently completed, as above. The two other scheduled positive incidents were New at inventory capture; no investigation/closure is claimed for them.

## 6. Reproducible query index

Run in the intended Azure Logs workspace with the relevant time range and retained data. Historical queries preserve the observed lower bounds; relative `ago()` filters reflect the original runs and must be adjusted for retrospective reproduction. Update test IDs for fresh tests; insert the actual rule GUID privately only where instructed. These queries are transcribed from lab evidence, not newly executed against Azure during documentation.

| KQL | Observed purpose |
| --- | --- |
| [06a-nrt-baseline-observed](../queries/06a-nrt-baseline-observed.kql) | 191 host / 25 lab / 0 existing IDs |
| [06b-nrt-negative-ingestion-observed](../queries/06b-nrt-negative-ingestion-observed.kql) | Negative record and approximate ingestion |
| [06c-nrt-positive-ingestion-observed](../queries/06c-nrt-positive-ingestion-observed.kql) | Positive record and approximate ingestion |
| [06d-nrt-pre-positive-alert-inventory-observed](../queries/06d-nrt-pre-positive-alert-inventory-observed.kql) | Pre-positive raw alert count (0) |
| [06e-nrt-distinct-alert-inventory-observed](../queries/06e-nrt-distinct-alert-inventory-observed.kql) | Distinct rule alert inventory (1/0/1) |
| [06f-nrt-positive-alert-details-observed](../queries/06f-nrt-positive-alert-details-observed.kql) | Custom details, severity, entity count |
| [06g-nrt-positive-entities-observed](../queries/06g-nrt-positive-entities-observed.kql) | Two expanded entities |
| [06h-nrt-alert-incident-link-observed](../queries/06h-nrt-alert-incident-link-observed.kql) | Exact AlertIds join to Sentinel incident |
| [06i-analytics-health-inventory-observed](../queries/06i-analytics-health-inventory-observed.kql) | Broader health inventory at initial check |
| [06j-nrt-rule-identity-health-observed](../queries/06j-nrt-rule-identity-health-observed.kql) | Private GUID and workspace match, health counts |
| [06k-nrt-health-window-correlation-observed](../queries/06k-nrt-health-window-correlation-observed.kql) | Reported-window coverage & result/alert counts |
| [06l-sentinel-provider-incident-inventory-observed](../queries/06l-sentinel-provider-incident-inventory-observed.kql) | Four Sentinel / XDR incident pairs |
| [06m-sentinel-case-002-provider-link-sanitized](../queries/06m-sentinel-case-002-provider-link-sanitized.kql) | CASE-002 provider ID (IncidentUrl omitted) |
| [06n-sentinel-case-002-closure-observed](../queries/06n-sentinel-case-002-closure-observed.kql) | Persisted Sentinel closure and UTC timestamps |

## 7. Evidence register and next milestone

All E03-01 through E03-88 are indexed in the [evidence register](../evidence/README.md#phase-3--nrt-detection-and-case-002). The next milestone is a separately scoped automation rule with fresh test evidence. Cost controls, confirmation of saved Syslog facilities, collection shutdown and final publication review remain outstanding.
