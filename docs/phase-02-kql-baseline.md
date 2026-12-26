# Phase 2 — Initial KQL baseline and detection preparation

**Captured:** 26 December 2026  
**Status:** BASELINE-001, INSPECT-001 and AUTH-PRE-001 count validation and EXTRACT-001 entity/attempt extraction passed; first scheduled alert and incident observed; formal test attribution and rule evaluation evidence pending.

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

## E02-02 — Individual authentication-facility event inspection

The [observed inspection query](../queries/01c-authpriv-inspection-observed.kql) ran with `sentinel-soc-lab` selected, filtering `UbuntuVM` and `authpriv` over the previous hour. It returned 15 individual records in 8.418 seconds (query runtime, not ingestion latency). The earlier baseline counted 11 events in a separate rolling window; these counts are not directly comparable.

```kusto
Syslog
| where TimeGenerated >= ago(1h)
| where Computer == "UbuntuVM"
| where Facility == "authpriv"
| project TimeGenerated, Computer, ProcessName,
          SeverityLevel, SyslogMessage
| order by TimeGenerated desc
```

| Field | Observed expanded value |
| --- | --- |
| TimeGenerated | 26 December 2026, 4:55:01 PM (display time zone not shown) |
| Computer | UbuntuVM |
| Facility | authpriv (from query predicate) |
| ProcessName | CRON |
| SeverityLevel | info |
| SyslogMessage | `pam_unix(cron:session): session closed for user root` |

![Individual authpriv record inspection](../evidence/phase-02/02-kql-authpriv-event-inspection.webp)

This event is consistent with ordinary scheduled Linux CRON activity under the root account. A session-closure message alone does not establish unauthorized access, a login failure, privilege escalation or compromise. The full contents of the other 14 records were not individually inspected in the supplied evidence. The expanded screenshot was selected instead of the redundant collapsed results; no sensitive identifiers were observed. **INSPECT-001: PASS** for retrieval and sample interpretation.

## E02-03 to E02-05 — Preliminary synthetic authentication telemetry

### Local generation (E02-03)

The lab operator used a loop and the Linux logger utility to emit three harmless, labeled synthetic failed-authentication messages. This performs no real authentication attempts.

```bash
for i in {1..3}; do
  logger -p authpriv.warning -t soc-lab \
    "SOC_LAB event=failed_auth user=lab-user src=192.0.2.23 test=AUTH-PRE-001 attempt=$i"
done
journalctl -t soc-lab --since "10 minutes ago" --no-pager
```

The journal confirms three entries with attempt values 1, 2 and 3, at the displayed source time 26 December 13:13:24 (time zone not established). The lab user and documentation IP 192.0.2.23 are synthetic test values.

![AUTH-PRE-001 source command and journal](../evidence/phase-02/03-auth-pre-001-source-journal.webp)

### Cloud retrieval (E02-04 and E02-05)

The [observed preliminary query](../queries/01d-auth-pre-001-observed.kql) searched the prior 30 minutes with the intended workspace `sentinel-soc-lab` selected. Three matching records returned in 9.124 seconds (query runtime, not ingestion latency). All three grid rows show UbuntuVM, soc-lab, authpriv, and warning. The cloud grid timestamps are truncated to the displayed minute (5:13 PM on 26 December 2026). The expanded view additionally shows the beginning of the synthetic message, including the marker, failed_auth, lab-user and documentation IP. Its right edge truncates the test ID and attempt number; the query predicate confirms the test ID, but not the distinct attempt values.

![AUTH-PRE-001 cloud count](../evidence/phase-02/04-auth-pre-001-cloud-count.webp)

![AUTH-PRE-001 expanded cloud record](../evidence/phase-02/05-auth-pre-001-cloud-expanded.webp)

| Metric | Observed |
| --- | --- |
| Local records | 3 |
| Cloud matching records | 3 |
| Count reconciliation | 3/3 (100%) |
| Individual cloud attempts | Not fully visible in E02-04/E02-05; subsequently verified by E02-07 |
| Analytics alert or incident | Not tested |

**AUTH-PRE-001: PASS for preliminary source-to-cloud count validation.** This is not a measured long-term delivery rate, one-to-one record reconciliation, negative rule test, real authentication failure or production attack. No exact ingestion latency is established. All three evidence views were retained because they show distinct information (source attempts, cloud count, and partial expanded payload). No sensitive identifiers were observed; the original pixels were preserved with metadata stripped.

## E02-06 and E02-07 — Entity extraction and attempt reconciliation

The [observed extraction query](../queries/01e-auth-pre-001-entity-extraction-observed.kql) ran in Advanced Hunting with `sentinel-soc-lab` selected and a 24-hour lookback. It extracts structured values from the synthetic SyslogMessage, aggregates by host, account, source IP and test ID, and collects distinct attempt numbers. The query returned one group in 7.557 seconds (query runtime, not ingestion latency).

```kusto
Syslog
| where TimeGenerated >= ago(24h)
| where Computer == "UbuntuVM"
| where SyslogMessage contains "AUTH-PRE-001"
| extend AccountName = extract(@"user=([^\s]+)", 1, SyslogMessage),
         SourceIP = extract(@"src=([0-9.]+)", 1, SyslogMessage),
         TestId = extract(@"test=([^\s]+)", 1, SyslogMessage),
         Attempt = extract(@"attempt=(\d+)", 1, SyslogMessage, typeof(int))
| summarize FailedAttempts = count(),
            AttemptNumbers = make_set(Attempt),
            FirstSeen = min(TimeGenerated),
            LastSeen = max(TimeGenerated)
    by Computer, AccountName, SourceIP, TestId
```

| Field | Observed value |
| --- | --- |
| Computer | UbuntuVM |
| AccountName | lab-user |
| SourceIP | 192.0.2.23 (documentation IP) |
| TestId | AUTH-PRE-001 |
| FailedAttempts | 3 |
| AttemptNumbers | [1,2,3] |
| FirstSeen | 26 December 2026, 5:13:24 PM (display time zone not shown) |
| LastSeen | 26 December 2026, 5:13:24 PM (display time zone not shown) |

![Entity extraction query and grouped result](../evidence/phase-02/06-auth-pre-001-entity-extraction-query.webp)

![Distinct attempt numbers and first/last event timestamps](../evidence/phase-02/07-auth-pre-001-distinct-attempts.webp)

**EXTRACT-001: PASS.** Count and distinct attempt identifiers reconcile with three local records (E02-03). This resolves the outstanding attempt-number verification from E02-04/E02-05; it does not independently prove full message equality or measure ingestion latency. No real authentication attempt, alert, incident, or automatic entity mapping is claimed. The full-query and expanded-attempt views were retained; the redundant intermediate view was omitted. No sensitive personal identifiers were observed.

## Next validation steps

The [scheduled synthetic authentication rule](phase-02-scheduled-detection.md) has now been created and the wizard and enabled inventory documented. The saved threshold and schedule have been confirmed, but the full saved query and rule workspace are not yet fully shown. The initial negative test exceeded the threshold after test ID reuse; the fresh AUTH-NEG-002 test reconciled three records and distinct attempts [1,2,3]. See scheduled-rule documentation for the remaining runtime verification. First scheduled alert and incident are now visible; attribution to an individual test and complete rule-evaluation evidence remain pending. Confirm the saved DCR facilities, connector status and cost controls separately.
