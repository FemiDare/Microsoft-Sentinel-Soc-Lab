# Validation log

Record observed results only. Expected results are not claims of successful execution. Phase 1 infrastructure observations are recorded separately from end-to-end tests.

## Phase 1 infrastructure checks

| Check | Observed result | UTC timestamp | Evidence |
| --- | --- | --- | --- |
| SETUP-001 | Resource group and workspace present; Sentinel solution visible | 2026-12-26 (capture date; exact UTC time not shown) | [E01-10](../evidence/phase-01/10-resource-inventory.webp) |
| SETUP-002 | Arc connected; error fields empty at capture | 2026-12-26 11:02:18 (last heartbeat) | [E01-05](../evidence/phase-01/05-arc-connected-status.webp) |
| SETUP-003 | Local AMA service active after scheduled restart; extension provisioning still unverified | 2026-12-26 11:02:28 (service active since) | [E01-06](../evidence/phase-01/06-azure-monitor-agent-service.webp) |
| SETUP-004 | Sentinel activation confirmed; initial overview displays error, N/A counts and 0 incidents | 2026-12-26 (capture date; exact UTC time not shown) | [E01-08](../evidence/phase-01/08-sentinel-activation.webp), [E01-09](../evidence/phase-01/09-sentinel-pre-ingestion-baseline.webp) |
| SETUP-005 | Syslog solution installed; connector initially Disconnected; no last-received log shown | 2026-12-26 (capture date; exact UTC time not shown) | [E01-11](../evidence/phase-01/11-syslog-solution-connector.webp) |
| SETUP-006 | DCR configuration validation passed; Arc VM and Linux Syslog selected. At this capture, deployment was not yet shown; later verified by SETUP-009. Facility/severity edit selections subsequently evidenced in SETUP-011; saved configuration confirmation pending. | 2026-12-26 (capture date; exact UTC time not shown) | [E01-12](../evidence/phase-01/12-dcr-review-validation.webp) |
| SETUP-007 | Forwarder download completed; `python` command not found. At this capture, script execution failed; later remediated in SETUP-008. | 2026-12-26 (terminal download at 11:41:40; time zone not shown) | [E01-13](../evidence/phase-01/13-forwarder-python-command-error.webp) |
| SETUP-008 | Python 3.12.3 verified; forwarder installer reported successful configuration, Rsyslog restart, and installation. | 2026-12-26 (capture date; exact UTC time not shown) | [E01-14](../evidence/phase-01/14-forwarder-python3-remediation.webp) |
| SETUP-009 | Deployed Linux Syslog DCR associated with Arc machine and correct Log Analytics destination; one associated resource. | 2026-12-26 (capture date; exact UTC time not shown) | [E01-15](../evidence/phase-01/15-dcr-association-destination.webp), [E01-17](../evidence/phase-01/17-dcr-deployed-inventory.webp) |
| SETUP-010 | Machine Activity log shows successful Arc extension install/update and DCR association-related operations; exact extension state confirmed later in SETUP-012. | 2026-12-26 (capture date; relative timestamps shown) | [E01-16](../evidence/phase-01/16-arc-activity-log-dcr-extension.webp) |
| SETUP-011 | DCR destination confirmed; initial AUTHPRIV None changed on edit screen to LOG_INFO, AUTH also LOG_INFO. Save/persistence not shown. | 2026-12-26 (capture date; exact UTC time not shown) | [E01-18](../evidence/phase-01/18-dcr-workspace-destination.webp), [E01-19](../evidence/phase-01/19-syslog-facilities-before.webp), [E01-20](../evidence/phase-01/20-syslog-auth-facilities-configured.webp) |
| SETUP-012 | AzureMonitorLinuxAgent extension Succeeded, version 1.46.0, automatic upgrade enabled. | 2026-12-26 (capture date; exact UTC time not shown) | [E01-21](../evidence/phase-01/21-ama-extension-succeeded.webp) |

## End-to-end tests

| Test | Expected result | Actual result | UTC timestamp | Evidence |
| --- | --- | --- | --- | --- |
| PIPELINE-001 | Marker ingested in Syslog in intended workspace | **PASS:** local marker generated; one matching record returned in Advanced Hunting with `sentinel-soc-lab` selected: UbuntuVM, authpriv, warning, `SOC_LAB event=heartbeat test=PIPELINE-001`. Prior scope discrepancy resolved for this test. | 2026-12-26; source displays 12:12:42; TimeGenerated displays 4:12:42 PM (display time zones not shown); UTC ingestion timestamp and latency not measured | [E01-22](../evidence/phase-01/22-pipeline-001-local-event.webp), [E01-23](../evidence/phase-01/23-pipeline-001-advanced-hunting-result.webp) (earlier scope), [E01-24](../evidence/phase-01/24-pipeline-001-intended-workspace-pass.webp) |
| BASELINE-001 | Retrieve and aggregate recent UbuntuVM Syslog telemetry by facility and severity | **PASS:** 11 events across two groups in `sentinel-soc-lab`: authpriv/info = 10, authpriv/warning = 1. One-hour lookback; query runtime 8.873 seconds. No long-term behavior or specific authentication outcomes inferred. | 2026-12-26 (capture date; exact query execution UTC time not shown) | [E02-01](../evidence/phase-02/01-kql-baseline-facility-severity.webp) |
| INSPECT-001 | Retrieve individual authpriv Syslog records and inspect a complete message | **PASS:** 15 matching records in `sentinel-soc-lab`; expanded event: UbuntuVM, CRON, info, `pam_unix(cron:session): session closed for user root`. Consistent with routine scheduled activity; no compromise inferred. | 2026-12-26; expanded TimeGenerated displays 4:55:01 PM (display time zone not shown) | [E02-02](../evidence/phase-02/02-kql-authpriv-event-inspection.webp) |
| AUTH-PRE-001 | Three synthetic failed-authentication messages generated locally and three matching records retrieved in the intended workspace | **PASS (count):** three local messages with attempts 1–3; three cloud results for UbuntuVM, soc-lab, authpriv, warning. Expanded cloud message shows marker, synthetic user and documentation IP; message truncated at this stage; distinct attempts subsequently verified by EXTRACT-001. No detection rule tested. | 2026-12-26; source displays 13:13:24; cloud grid displays 5:13 PM (display time zones and exact cloud timestamps not shown) | [E02-03](../evidence/phase-02/03-auth-pre-001-source-journal.webp), [E02-04](../evidence/phase-02/04-auth-pre-001-cloud-count.webp), [E02-05](../evidence/phase-02/05-auth-pre-001-cloud-expanded.webp) |
| EXTRACT-001 | Extract and aggregate account, source IP, test ID and attempt values from AUTH-PRE-001 | **PASS:** one group, UbuntuVM, lab-user, 192.0.2.23, AUTH-PRE-001, FailedAttempts=3, AttemptNumbers=[1,2,3]. FirstSeen and LastSeen both 5:13:24 PM as displayed; distinct cloud attempts reconcile with source journal. No analytics rule tested. | 2026-12-26; displayed event times 5:13:24 PM, display time zone not shown | [E02-06](../evidence/phase-02/06-auth-pre-001-entity-extraction-query.webp), [E02-07](../evidence/phase-02/07-auth-pre-001-distinct-attempts.webp) |
| RULE-SETUP-001 | Configure, validate and save the first scheduled analytics rule | **PASS (creation evidence):** wizard validation passed; subsequent inventory shows one enabled medium-severity scheduled rule with truncated matching name. Configuration captures show 5-min interval, 10-min lookback, >0 results, entity mappings, custom details and incident creation. Saved threshold, grouping and schedule subsequently confirmed in E02-18. Full saved query and exact rule workspace scope still unverified; first alert and incident subsequently observed in RULE-OUTPUT-001. | 2026-12-26 (capture date; exact UTC time not shown) | [E02-08–E02-17](phase-02-scheduled-detection.md) |
| RULE-SAVED-001 | Confirm threshold and schedule in saved rule | **PASS (visible settings):** saved Medium enabled rule shows grouping by Computer, AccountName, SourceIP, TestId; FailedAttempts >= 5; 5-min frequency and 10-min period. Full query and rule workspace not fully shown. | 2026-12-26 (capture date; time zone not shown) | [E02-18](../evidence/phase-02/18-scheduled-saved-threshold.webp) |
| AUTH-NEG-001 | Three ingested failures; no detection for this test | **INVALID / RETEST REQUIRED:** repeated test ID, two later three-message batches within 3 min 44 sec; cloud query returned 6 records, distinct attempts [1,2,3]. Count exceeded threshold; runtime alert/incident outcome unverified. | 2026-12-26; source displays 14:26:07–14:29:51 (time zone not shown); an earlier batch displays 13:49:51–13:49:53 | [E02-19](../evidence/phase-02/19-auth-neg-001-initial-source.webp), [E02-20](../evidence/phase-02/20-auth-neg-001-repeated-source.webp), [E02-21](../evidence/phase-02/21-auth-neg-001-cloud-count.webp) |
| AUTH-NEG-002 | Three ingested failures under a fresh test ID and successful rule evaluation with no matching alert | **PASS (ingestion count and distinct attempts); detection outcome PENDING:** local count 3; cloud count 3, attempts [1,2,3], UbuntuVM, intended workspace. Successful rule evaluation and no matching alert not yet documented. | 2026-12-26; local displays 14:36:40–14:36:42 (time zone not shown) | [E02-22](../evidence/phase-02/22-auth-neg-002-source.webp), [E02-23](../evidence/phase-02/23-auth-neg-002-cloud-count.webp) |
| RULE-OUTPUT-001 | Saved scheduled rule generates alert and incident; inspect mapped entities | **PASS (observed alert, incident and host/account):** one visible Medium New alert, linked to incident 8, service Microsoft Sentinel, detection Scheduled detection, category Credential Access; host UbuntuVM, account lab-user. Specific TestID, FailedAttempts, IP entity, exact timing and run history pending. | 2026-12-26 (capture date; exact alert timestamp not shown) | [E02-24](../evidence/phase-02/24-scheduled-first-incident.webp), [E02-25](../evidence/phase-02/25-scheduled-first-alert-details.webp), [E02-26](../evidence/phase-02/26-scheduled-first-alert-inventory.webp) |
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
