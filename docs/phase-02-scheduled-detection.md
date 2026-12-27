# Phase 2 — Scheduled authentication detection creation

**Captured:** 26–27 December 2026  
**Status:** RULE-SETUP-001 passed for rule creation evidence; saved five-event threshold and schedule confirmed. Initial AUTH-NEG-001 test is invalid for negative testing because of test ID reuse; clean retest passed for observed negative outcome (two successful covering windows, zero alerts, independently corroborated alert inventory); original availability at runtime not established; separate positive test passed (E02-64–98). First scheduled Sentinel alert and associated incident observed; six failed attempts, all three mapped entities and exact TestId AUTH-NEG-001 verified. Incident 8 investigation and persisted closure verified (Benign Positive / authorized security testing); separate controlled positive outcome passed; complete saved query and exact rule identity/workspace verified in E02-99–105; 61/61 matching health records Success.

## Objective

Create a Microsoft Sentinel scheduled analytics rule to identify groups of at least five synthetic failed-authentication messages for the same host, account, source IP and test ID in ten minutes. Scope: personally owned lab only; no real password guessing. The [lab-only intended KQL](../detections/01-repeated-failed-authentication.kql) is the repository starter; initial screenshots exposed only part of the actual rule query; E02-99–101 and the supplied complete saved query subsequently verified matching detection logic.

## Observed configuration

| Setting | Observed value |
| --- | --- |
| Name | LAB - Repeated Failed Authentication (review screen) |
| Rule kind | Scheduled |
| Severity | Medium |
| MITRE ATT&CK | Credential Access; T1110 - Brute Force (conceptual mapping for synthetic scenario) |
| State | Enabled |
| Run interval | 5 minutes |
| Lookback | 10 minutes |
| Start running | Automatically |
| Alert threshold | Greater than 0 query results |
| Event grouping | Alert for each returned result |
| Suppression | Off |
| Incident creation | Enabled |
| Account entity | Name = AccountName |
| IP entity | Address = SourceIP |
| Host entity | HostName = Computer |
| Custom detail | TestID = TestId |
| Custom detail | FailedAttempts = FailedAttempts |
| Group related alerts | Toggle partially visible; final setting not established |
| Automated response | Configuration not shown |
| Selected workspace | Exact rule ID and workspace matched via SentinelResourceId (E02-105); editor alone does not display scope |

The intended query groups by host/account/IP/test ID and applies `FailedAttempts >= 5`. The rule's >0 threshold operates on matching groups, not raw events. The editor and review show the beginning of the actual query but not all lines. Subsequent saved-rule evidence (E02-18) confirms the grouping fields and the five-event predicate as persisted, though not every query line or the rule workspace. The red editor underline in the early capture is not treated as a persistent validation error: the later review reports validation passed.

## Rule setup evidence

### E02-08 — General settings and MITRE mapping
The wizard shows Medium severity, Enabled status, Credential Access and selected T1110. The description specifies the intended five-event threshold and ten-minute window.

![MITRE selection and severity](../evidence/phase-02/08-scheduled-mitre-severity.webp)

### E02-09 — Rule query editor
The visible query begins with Syslog, ten-minute lookback, SOC_LAB and failed_auth filters, and the beginning of entity extraction; the bottom portion is not visible.

![Partial rule query](../evidence/phase-02/09-scheduled-query-editor.webp)

### E02-10 — Entity mapping
Three entity mappings are configured according to the table above.

![Entity mapping](../evidence/phase-02/10-scheduled-entity-mapping.webp)

### E02-11 — Custom details
The user-defined key is `TestID` (capital D), mapped to column `TestId`, and `FailedAttempts` maps to the corresponding column.

![Custom details](../evidence/phase-02/11-scheduled-custom-details.webp)

### E02-12 — Query scheduling
Automatic start, five-minute execution interval, ten-minute lookback.

![Query scheduling](../evidence/phase-02/12-scheduled-query-interval.webp)

### E02-13 — Alert threshold and grouping
Greater than zero query results; one alert per returned event/result. A single qualifying aggregated group is intended to produce an alert on a matching run.

![Alert threshold and event grouping](../evidence/phase-02/13-scheduled-alert-threshold-grouping.webp)

### E02-14 — Suppression
Suppression is off; the results simulation is not shown as executed. Overlapping lookback windows may result in repeat alerts and should be documented.

![Suppression](../evidence/phase-02/14-scheduled-suppression.webp)

### E02-15 — Incident creation
Incident creation is enabled in the wizard. The portal notes Defender correlation may link alerts or merge incidents regardless of the configured alert grouping. The lower grouping toggle is partly clipped; no final setting or actual incident correlation is established.

![Incident setting](../evidence/phase-02/15-scheduled-incident-settings.webp)

### E02-16 — Wizard review validation
Validation passed. The rule has the expected full name, description, Medium severity and Enabled state.

![Review validation passed](../evidence/phase-02/16-scheduled-review-validation.webp)

### E02-17 — Enabled rule inventory
Subsequent inventory shows one active medium-severity rule, a scheduled rule icon, truncated matching name and Enabled status. Together with the wizard review, this supports successful creation. No successful rule run is visible.

![Active rule inventory](../evidence/phase-02/17-scheduled-active-inventory.webp)

Ten distinct screenshots retained from thirteen supplied; the initial zero-rule view, redundant general screen and redundant severity dropdown omitted. No sensitive identifiers observed; screenshot pixels preserved, metadata stripped.

## E02-18 — Persisted threshold verification

The saved rule details show the full rule name, Medium severity, Enabled status, `by Computer, AccountName, SourceIP, TestId`, `where FailedAttempts >= 5`, and `extend TimeGenerated = LastSeen`. The rule runs every five minutes against the last ten minutes. This independently confirms the saved threshold and schedule; the complete saved query and exact workspace were not fully visible in this earlier capture; see E02-99–105.

![Saved rule threshold and schedule](../evidence/phase-02/18-scheduled-saved-threshold.webp)

## E02-19 to E02-21 — AUTH-NEG-001 initial test and repeated test finding

The terminal shows an initial three-message AUTH-NEG-001 batch at 13:49:51–13:49:53, with another AUTH-PRE-001 batch visible earlier in the journal (13:48:35). The later terminal capture shows two more batches with identical host, account, source IP and test ID, each using attempt numbers 1–3.

![Initial negative-test source journal](../evidence/phase-02/19-auth-neg-001-initial-source.webp)

| Later source batch (26 Dec 2026; display zone not shown) | Test ID | Attempts | Records |
| --- | --- | --- | ---: |
| 14:26:07–14:26:09 | AUTH-NEG-001 | 1, 2, 3 | 3 |
| 14:29:49–14:29:51 | AUTH-NEG-001 | 1, 2, 3 | 3 |
| **Combined span: 3 min 44 sec** | **Same test ID** | **1, 2, 3 repeated** | **6** |

![Repeated source batches and journal](../evidence/phase-02/20-auth-neg-001-repeated-source.webp)

The [observed cloud aggregation](../queries/01f-auth-neg-001-observed.kql) uses a 30-minute lookback, UbuntuVM and the AUTH-NEG-001 marker; the selected workspace is `sentinel-soc-lab`. Its result is one group with six records and distinct attempt set [1,2,3] in 2.632 seconds (query runtime, not ingestion latency). Cloud event timestamps and individual messages are not shown. The count is consistent with the two later source batches, not proof of individual record equality.

![Six matching ingested records](../evidence/phase-02/21-auth-neg-001-cloud-count.webp)

**AUTH-NEG-001: INVALID FOR NEGATIVE TEST / RETEST REQUIRED.** Counting records via `count()` yields six while `make_set(Attempt)` deduplicates attempt labels. Two batches sharing the same grouping fields within ten minutes can cross the five-record threshold. If the six records are available to a successful rule execution within the matching window, the expected query result is one qualifying group. The 30-minute exploratory aggregation does not prove that any scheduled execution saw all six records or generated an alert. Do not interpret absence or presence of an alert for this contaminated test as a clean negative result, and do not change the rule threshold to compensate. No live evaluation or specific alert/incident attribution for this batch has been supplied.

Four supplied screenshots retained; no sensitive identifiers observed; pixels preserved and metadata stripped.

## E02-22 to E02-23 — AUTH-NEG-002 clean retest ingestion

The local journal shows three `AUTH-NEG-002` messages from UbuntuVM, with attempt numbers 1, 2 and 3, lab account `lab-user` and documentation IP `192.0.2.23`. Displayed source timestamps are 14:36:40–14:36:42 on 26 December 2026 (display time zone not established). The journal also includes three earlier AUTH-NEG-001 messages; the fresh test identifier separates these from the new batch under the intended grouping.

![Three clean retest source records](../evidence/phase-02/22-auth-neg-002-source.webp)

The [observed Advanced Hunting query](../queries/01g-auth-neg-002-observed.kql), using a 30-minute lookback with `sentinel-soc-lab` selected, returned one row: UbuntuVM, FailedAttempts=3, AttemptNumbers=[1,2,3]. Query duration: 9.322 seconds (runtime, not ingestion latency). The result does not independently establish all individual cloud record fields or exact event/ingestion timestamps.

![Clean retest cloud aggregation](../evidence/phase-02/23-auth-neg-002-cloud-count.webp)

**AUTH-NEG-002: PASS for ingestion count and distinct attempt reconciliation.** Three records are below the intended threshold of five. At this capture, execution and alert inventory were not yet verified; E02-44–49 subsequently support the observed negative outcome. An alert for AUTH-NEG-001 does not invalidate AUTH-NEG-002. Two screenshots retained with original pixels and metadata stripped; no sensitive identifiers observed.

## E02-24 to E02-26 — First scheduled detection and associated incident

On 26 December 2026, the supplied Defender portal captures show an incident named `LAB - Repeated Failed Authentication` (incident number 8, Medium severity, one incident in the visible list) with an expanded alert of the same name. The alert detail view confirms the incident association, rule name, scheduled detection source, Microsoft Sentinel service source, Credential Access category, Medium severity, New status and visible host `UbuntuVM` and account `lab-user` entities. The separate Alerts page displays one matching Medium alert in New status. In these three initial screenshots, alert and incident timestamps, IP entity and custom details are not shown; see E02-27–30 for subsequent evidence.

![First scheduled incident with expanded alert](../evidence/phase-02/24-scheduled-first-incident.webp)

![First alert details and mapped host/account](../evidence/phase-02/25-scheduled-first-alert-details.webp)

![First alert inventory](../evidence/phase-02/26-scheduled-first-alert-inventory.webp)

**RULE-OUTPUT-001: PASS (alert and incident existence; visible host/account entities).** This confirms a live scheduled rule generated an alert and an associated incident, not merely a successful query validation. The preceding AUTH-NEG-001 six-record group is a plausible trigger. Subsequent evidence confirms the actual count, IP mapping and exact test ID (E02-31). AUTH-NEG-002 outcome was unverified at this capture and subsequently validated (E02-44–49); AUTH-POS-001 remains pending. Do not classify, close, or infer a real attack from this synthetic-lab alert before identifying the underlying test.

Three screenshots retained. Unique alert identifier masked on the details screenshot; incident number retained as local case context. Other content preserved, metadata stripped.

## E02-27 to E02-30 — Incident 8 investigation and related result

At the time of these captures, incident 8 was Active, Medium, Unassigned and Unclassified in the portal; the attack story shows one active alert. The graph contains UbuntuVM, lab-user and 192.0.2.23, with dashed associations, not proof of actual communication. The entity-types dropdown explicitly shows Device (1), IP (1) and User (1). The evidence tab separately lists IP 192.0.2.23 with a Suspicious verdict and no visible remediation status. This is an intentionally supplied RFC 5737 documentation address, not evidence of an external attack.

![Incident 8 attack story and timeline](../evidence/phase-02/27-incident-008-attack-story.webp)

![Entity type counts](../evidence/phase-02/28-incident-008-entity-types.webp)

![IP evidence and verdict](../evidence/phase-02/29-incident-008-ip-evidence.webp)

The alert's Related events > Query results shows one aggregated row: UbuntuVM, lab-user, FailedAttempts=6. The alert generation timestamp is displayed as 18:39:51. The incident graph displays activity time 18:29:51 and creation time 18:39:52, all on 26 Dec 2026. Display time zone is not visible. The activity-to-alert difference is 10 minutes and alert-to-incident difference one second; neither measures ingestion latency. The saved rule uses LastSeen as the output TimeGenerated, so equal first/last displayed incident activity times do not establish simultaneous raw events.

![Alert's actual query result and generation time](../evidence/phase-02/30-incident-008-alert-query-results.webp)

**RULE-OUTPUT-002: PASS (six-record alert result, entity mapping and displayed incident timeline).** Strong correlation with AUTH-NEG-001: identical entity values, six records, and 18:29:51 displayed activity matching the later source batch's 14:29:51 modulo a four-hour display offset. Exact time zones not shown; E02-31 subsequently directly confirms TestId. Successful windows covering AUTH-NEG-002 were subsequently verified (E02-44–47); separate AUTH-POS-001 remains pending. See the [case investigation](../cases/incident-008-repeated-failed-authentication.md). Four captures retained; partial unique alert ID masked in E02-30, other pixels preserved and metadata stripped.

## E02-31 — Exact alert attribution

The expanded Related events query result of the alert confirms Computer=UbuntuVM, AccountName=lab-user, FailedAttempts=6, TestId=AUTH-NEG-001 and SourceIP=192.0.2.23. The FirstSeen and LastSeen are displayed as 18:26:07 and 18:29:51 on 26 December 2026, respectively; TimeGenerated is 18:29:51. The observed event span is 3 minutes 44 seconds, below the ten-minute lookback, and count six exceeds the threshold of five. The timestamp zone is not displayed. Source batch times from E02-20 correlate modulo four hours; no ingestion latency or exact UTC conversion is inferred.

![Expanded query result confirms alert TestId and source IP](../evidence/phase-02/31-incident-008-expanded-alert-attribution.webp)

**RULE-ATTRIBUTION-001: PASS.** The scheduled detection generated the alert and incident 8 for the repeated AUTH-NEG-001 test, an unintended above-threshold condition, not for AUTH-NEG-002. This supports positive threshold behavior on actual lab telemetry; it does not replace the planned controlled AUTH-POS-001 test, nor establish that no other alert matched AUTH-NEG-002. Subsequent E02-44–49 support the clean negative outcome. Screenshot pixels preserved and metadata stripped; no sensitive identifiers observed.

## E02-32 — Raw event reconstruction

The [observed raw event timeline query](../queries/02a-incident-008-raw-syslog-timeline-observed.kql) returned 12 records in Advanced Hunting with `sentinel-soc-lab` selected, using a 24-hour lookback and extracting TestId from the explicitly labeled synthetic failed-authentication messages for UbuntuVM. Query duration shown: 1.934 seconds (query runtime, not ingestion latency). The first three visible rows show AUTH-NEG-001 at 17:49 (displayed minute); the fourth shows AUTH-NEG-001 at 18:26 (displayed minute). The remaining rows and full message payloads are not visible in this capture.

![Raw Syslog timeline query and twelve matching records](../evidence/phase-02/32-incident-008-raw-syslog-timeline.webp)

**RAW-TIMELINE-001: PASS (raw query retrieval and overall count).** The 12 records are consistent with the source journal's initial 3 plus repeated 6 AUTH-NEG-001 records and 3 AUTH-NEG-002 records; per-test/per-batch distribution and individual raw record equality were not independently verified by the visible rows. Subsequent five-minute aggregation verifies the batch distribution (E02-33). This 24-hour query is exploratory, not a scheduled evaluation or evidence of the absence of a matching alert. Screenshot pixels preserved, metadata stripped, no sensitive identifiers observed.

## E02-33 — Batch-level event reconciliation

Advanced Hunting with `sentinel-soc-lab` selected returned three grouped rows in 3.284 seconds (query duration). The [supplied five-minute grouping query](../queries/02b-incident-008-batch-reconciliation.kql) groups extracted TestId and `bin(TimeGenerated, 5m)`, counts records, and computes first and last times. The screenshot shows lines 4–12; first two predicates (24-hour lookback and UbuntuVM) are from the supplied query, not visible in this capture. LastSeen values are clipped at the right edge; Window and FirstSeen are visible.

| Test ID | Window start (displayed) | FirstSeen (displayed) | Count |
| --- | --- | --- | ---: |
| AUTH-NEG-001 | 17:45:00 | 17:49:51 | 3 |
| AUTH-NEG-001 | 18:25:00 | 18:26:07 | 6 |
| AUTH-NEG-002 | 18:35:00 | 18:36:40 | 3 |
| **Total** | | | **12** |

![Grouped timeline of both test identifiers](../evidence/phase-02/33-incident-008-grouped-syslog-timeline.webp)

**BATCH-RECON-001: PASS.** Batch-level counts independently agree with source journals (3+6+3) and the raw-query total of 12. This is test-specific count reconciliation, not full message equality, a measure of ingestion latency or overall delivery reliability. Fixed five-minute buckets are for investigation; they are not a reconstruction of the scheduled rule's actual ten-minute evaluation windows. AUTH-NEG-002 was below threshold; at this capture, rule evaluation and alert absence were not yet verified (see subsequent E02-44–49). Screenshot pixels preserved and metadata stripped.

## E02-34 — Analytics health and audit visibility limitation

The selected custom scheduled rule remains Enabled and Medium severity. Its health summary displays a period of 25 December 2026 19:17:46 to 26 December 2026 19:17:46 (display zone not shown). Both Failed Executions and Top health issues report "No health and audit data in this workspace for Analytics"; an Enable button and Configure diagnostic settings link are visible. The Incident classification card reports no incidents closed in that period.

![Selected rule health summary showing unavailable Analytics health and audit data](../evidence/phase-02/34-scheduled-rule-health-unavailable.webp)

**RULE-HEALTH-001: BLOCKED (health visibility).** The screenshot establishes missing health/audit data, not zero failed executions or successful runs. The Rule runs (Preview) control is visible; its results have not been inspected in this evidence. At this capture no new diagnostics had been enabled; the operator later reported enabling monitoring. At this stage scheduled evaluation and absence of a matching alert were unverified (see subsequent E02-44–49). Preserve the monitoring limitation and inspect available rule runs or alert records without changing diagnostic settings. Screenshot pixels preserved and metadata stripped.

## E02-35 and E02-36 — Rule runs preview

On 26 December the selected rule's Rule runs (Preview) pane showed no records and indicated a 90-minute display delay after a run completes. No individual outcomes were visible. The operator later reported enabling health and audit monitoring; the saved diagnostic configuration was not independently inspected. On 27 December the Rule runs panel (Last 7 days) showed four system-triggered, System-created Success rows on 26 December at displayed execution times 18:09:24, 18:14:24, 18:19:24 and 18:24:24, exactly five minutes apart. The rule name is not repeated in the pane; the association is based on the preceding selected-rule workflow. Query bounds and counts were not visible. The latest displayed execution precedes the clean test's displayed FirstSeen 18:36:40; no clean-negative evaluation is established.

![Initial preview and display delay](../evidence/phase-02/35-scheduled-rule-runs-preview-delay.webp)

![Four successful system-triggered records](../evidence/phase-02/36-scheduled-rule-runs-success.webp)

**RULE-RUNS-001: initially unavailable. RULE-RUNS-002: PASS (visible success and cadence).** No claim is made about all runs or absence of other alerts.

## E02-37 through E02-40 — Selected run health details

View full details for the displayed 18:24:24 run opened an Advanced Hunting query against SentinelHealth in the intended workspace. It filters resource type Analytics Rule, kind Scheduled, RuleId and CorrelationId and orders TimeGenerated ascending. The query returned one record in 1.726 seconds (query duration). The record confirms operation Scheduled analytics rule run, name LAB - Repeated Failed Authentication, status Success, description/reason indicating no alert because the alert generation threshold was not met, five-minute QueryFrequency, ten-minute QueryPeriod and AlertPerRow. The alert-generation result threshold (0 with greater-than comparison configured) is distinct from the detection's five-event group threshold. Actual query window, result count and alert count were not visible.

![Generated detail query (identifiers masked)](../evidence/phase-02/37-rule-run-detail-generated-query.webp)

![Selected run success and no-alert outcome (identifiers masked)](../evidence/phase-02/38-rule-run-detail-success-no-alert.webp)

![Reason and kind (identifiers masked)](../evidence/phase-02/39-rule-run-detail-reason-and-kind.webp)

![Runtime settings (identifiers masked)](../evidence/phase-02/40-rule-run-detail-runtime-settings.webp)

**RULE-RUN-DETAIL-001: PASS (selected rule identity, no-alert outcome and runtime settings).** Unique rule/correlation/record/workspace IDs, subscription/resource path and clipped identifier-containing fields masked with opaque redactions. Remaining evidence pixels retained and metadata stripped. This run has not been correlated to AUTH-NEG-002.

## E02-41 through E02-43 — All-run health history

The [observed health history query](../queries/03a-scheduled-rule-health-history-observed.kql) ran in Advanced Hunting with the intended workspace selected, retrieving 18 matching SentinelHealth records (48-hour lookback, runtime 6.793 seconds). The editor shows a schema loading error, but the results are present. The cause of the editor warning is not independently established. The six visible rows are Success with QueryResults=0 and displayed query windows ending 19:34:24, 19:29:24, 19:24:24, 19:19:24, 19:14:24 and 19:09:24 on 26 December; each has a ten-minute window. Remaining twelve rows are not visible. Expanded latest row: TimeGenerated 21:04:25, QueryStartUTC 19:24:24, QueryEndUTC 19:34:24, Status Success, QueryResults=0, AlertsGenerated=0 (as displayed). Displayed TimeGenerated is 90 min 1 sec after QueryEndUTC; this is a health-record timestamp difference, not measured execution or ingestion latency. The portal time zone is not shown even though the field names contain UTC.

![Health history query and eighteen results](../evidence/phase-02/41-scheduled-health-history-query.webp)

![Visible recent successful query windows](../evidence/phase-02/42-scheduled-health-history-results.webp)

![Expanded latest zero-result and zero-alert record](../evidence/phase-02/43-scheduled-health-history-expanded-run.webp)

**RULE-HEALTH-HISTORY-001: PASS (retrieval and visible outcomes).** The expanded window is later than the clean test's displayed FirstSeen 18:36:40, so it does not establish that test's negative outcome. Do not infer the remaining twelve rows' statuses from the visible six. Correlate actual Syslog datetime values to query bounds in KQL, inspect the result and alert counts of the overlapping windows, and check matching alerts. Screenshots E02-35/36/41/42/43 had no visible sensitive identifiers; original pixels retained and metadata stripped.

## E02-44 through E02-46 — Negative-test window correlation

The [observed cross-table KQL query](../queries/03b-auth-neg-002-window-correlation-observed.kql) correlated the retrospective three-event AUTH-NEG-002 Syslog group against SentinelHealth query-window datetime bounds in the intended workspace using a 48-hour lookback. E02-44 shows the first 21 query lines (remaining lines offscreen; full query is the supplied text). The editor schema-loading warning persists, but the result grid contains two matching rows; query runtime 4.184 seconds.

![Correlation query (lower lines offscreen)](../evidence/phase-02/44-auth-neg-002-window-correlation-query.webp)

![Two overlapping successful windows](../evidence/phase-02/45-auth-neg-002-overlapping-windows.webp)

![Expanded first window counts](../evidence/phase-02/46-auth-neg-002-first-window-outcome.webp)

| Displayed window on 26 Dec 2026 | Status | TestEvents | CoversAll | QueryResults | AlertsGenerated |
| --- | --- | ---: | --- | ---: | ---: |
| 18:29:24–18:39:24 | Success | 3 | true | 0 | 0 |
| 18:34:24–18:44:24 | Success | 3 | true | 0 | 0 |

**AUTH-NEG-COVERAGE-001: PASS (retrospective event-timestamp coverage and successful execution).** The health rows establish two successful runs with windows containing all three raw event timestamps. Both windows returned no qualifying results and generated no alerts; the second expanded result (E02-47) confirms its exact start time and counts. TestEvents is the retrospective Syslog count joined to each health row, not the actual evaluation's raw input count. The join cannot prove the records had arrived at execution time; verify ingestion timing if available and inspect the matching alert inventory. E02-48–49 subsequently corroborate the observed negative outcome; original record availability is not established. No sensitive unique identifiers observed; screenshots preserved with metadata stripped.

## E02-47 — Confirm second overlapping window outcome

The second expanded correlation row shows displayed 26 December window 18:34:24–18:44:24, Status=Success, TestEvents=3, CoversAll=true, QueryResults=0, AlertsGenerated=0. This independently resolves the previously clipped start time and counts in E02-45.

![Second successful overlapping window, zero results and alerts](../evidence/phase-02/47-auth-neg-002-second-window-outcome.webp)

**AUTH-NEG-RUN-OUTCOME-001: PASS (both correlated executions zero results and alerts).** The negative test is supported by two success records and both zero-alert outcomes. Availability of all three records when the original queries ran remains unverified; the independent SecurityAlert inventory subsequently corroborated the outcome (E02-48–49). Original pixels retained; metadata stripped.

## E02-48 and E02-49 — Independent SecurityAlert inventory and negative test result

The operator reported one alert visible in the Alerts page. The [observed SecurityAlert query](../queries/03c-security-alert-inventory-observed.kql) independently retrieved exactly one matching record in Advanced Hunting, intended workspace, 48-hour lookback and exact rule name, with query runtime 23.849 seconds. The TestReference expression checks for the two test-ID strings in ExtendedProperties without projecting the full property bag. It is a scoped string-match check, not raw field equality.

![SecurityAlert inventory query while running](../evidence/phase-02/48-security-alert-inventory-query.webp)

![Expanded matching SecurityAlert result](../evidence/phase-02/49-security-alert-inventory-result.webp)

| Field | Observed |
| --- | --- |
| Count | 1 |
| AlertName | LAB - Repeated Failed Authentication |
| AlertSeverity | Medium |
| TestReference | AUTH-NEG-001 |
| TimeGenerated (displayed) | 26 Dec 2026 18:39:30 |
| StartTime / EndTime (displayed) | 26 Dec 2026 18:29:51 / 18:29:51 |

The SecurityAlert TimeGenerated differs from the Defender alert's displayed Generated on field (18:39:51); they are distinct recorded fields, not a basis for inferred processing delay or exact UTC conversion. The single alert attribution is consistent with E02-31. StartTime/EndTime match the aggregated detection result's TimeGenerated=LastSeen; they do not represent the complete six-event span.

**AUTH-NEG-002: PASS (observed negative outcome, with limitation).** Three matching records and distinct attempts; two successful health-query windows encompassing the three retrospective event timestamps, each zero qualifying results and zero alerts; independent rule-scoped SecurityAlert inventory found only the known AUTH-NEG-001 alert. No AUTH-NEG-002 alert was observed in this queried scope. The join does not independently prove original raw input count or timely availability of all events at execution time. Do not claim an exhaustive tenant-wide absence or perfect detection reliability. No need to repeat AUTH-NEG-002. Both screenshots preserved with metadata stripped; no sensitive unique identifiers observed.

## E02-50 through E02-57 — Authentication and follow-on investigation

On 27 December, the [successful-authentication investigation](../queries/04a-incident-008-successful-authentication-observed.kql) used the latest AUTH-NEG-001 Syslog record as an incident anchor and searched authentication facilities in a relative window from ten minutes before to thirty minutes after. [E02-50](../evidence/phase-02/50-successful-auth-query.webp) shows the query with a one-item counter from an unestablished execution; [E02-51](../evidence/phase-02/51-successful-auth-results.webp) and [E02-52](../evidence/phase-02/52-expanded-cron-session.webp) show the five-item outcome, all five visible rows with `pam_unix(cron:session)` prefixes, and one expanded root session opened at displayed 18:55:01 on 26 December. The sample is consistent with routine scheduled-task activity. No successful interactive authentication of lab-user or from the documentation IP was identified in these displayed results; other rows were not individually expanded.

The [follow-on activity query](../queries/04b-incident-008-follow-on-activity-observed.kql) searched messages for the lab account, IP, SSH, privilege and account-management indicators in the same relative window. [E02-53](../evidence/phase-02/53-follow-on-activity-query.webp) shows upper query lines; [E02-54](../evidence/phase-02/54-follow-on-activity-results.webp) shows nine matches, the visible rows labelled Synthetic Lab Event, and [E02-55](../evidence/phase-02/55-expanded-synthetic-event.webp) expands a synthetic failed_auth record (UbuntuVM, authpriv, lab-user, 192.0.2.23, AUTH-NEG-001, displayed 18:26:07). A [final aggregation](../queries/04c-incident-008-final-reconciliation-observed.kql) included a process-name filter where that column exists; [E02-56](../evidence/phase-02/56-final-reconciliation-query.webp) shows upper lines and [E02-57](../evidence/phase-02/57-final-reconciliation-results.webp) independently shows two groups of expected synthetic events, six and three, no Requires Review group. The earlier 17:49 batch is outside this incident-centered window, so 9 here reconciles with 12 in the prior 24-hour query. The three query files retain the supplied investigation logic; some lower lines are not visible in screenshots, so do not imply full independent screenshot verification of those lines.

| Test ID | Count | FirstSeen (displayed 26 Dec) | LastSeen (displayed 26 Dec) |
| --- | ---: | --- | --- |
| AUTH-NEG-001 | 6 | 18:26:07 | 18:29:51 |
| AUTH-NEG-002 | 3 | 18:36:40 | 18:36:42 |

No unexpected matching events were identified by these bounded queries. The supplied test log messages are synthetic, not actual authentication attempts or evidence of compromise. Keyword and optional process-name filters are not exhaustive; no claim of endpoint-wide absence of compromise, full audit coverage, confirmed process telemetry availability, or timely original ingestion is made. The query anchor can shift if the same ID is reused; preserve unique IDs.

![Successful-authentication query (query reference only; prior counter visible)](../evidence/phase-02/50-successful-auth-query.webp)

![Successful-authentication results: five visible CRON-session-prefix records](../evidence/phase-02/51-successful-auth-results.webp)

![Expanded root CRON session at displayed 18:55:01](../evidence/phase-02/52-expanded-cron-session.webp)

![Follow-on query (upper lines; prior counter visible)](../evidence/phase-02/53-follow-on-activity-query.webp)

![Follow-on query results: nine matches, visible synthetic rows](../evidence/phase-02/54-follow-on-activity-results.webp)

![Expanded synthetic AUTH-NEG-001 row at displayed 18:26:07](../evidence/phase-02/55-expanded-synthetic-event.webp)

![Final reconciliation query (upper lines; prior counter visible)](../evidence/phase-02/56-final-reconciliation-query.webp)

![Final reconciliation: two groups, six and three records; no Requires Review group](../evidence/phase-02/57-final-reconciliation-results.webp)

**CASE-AUTH-001 / CASE-FOLLOWON-001 / CASE-RECON-001: PASS (scoped investigation and event count reconciliation).**

## E02-58 through E02-63 — Incident classification, resolution and audit history

On 27 December the operator opened Manage incident ([E02-58](../evidence/phase-02/58-incident-pre-resolution-overview.webp), [E02-59](../evidence/phase-02/59-incident-management-before-changes.webp)), selected their analyst account and Resolved status, entered an explanatory note, and selected `Informational, expected activity - Security testing` ([E02-60](../evidence/phase-02/60-incident-assignment-resolution-note.webp), [E02-61](../evidence/phase-02/61-incident-classification-selection.webp)). These are pre-save captures, not evidence of persistence. After saving, [E02-62](../evidence/phase-02/62-incident-resolved-overview.webp) shows Medium severity unchanged, Resolved status, assigned analyst (masked), Benign Positive classification, zero active alerts and the associated alert marked Resolved. The displayed last update is 27 Dec 2026 11:34 AM; time zone is not shown. [E02-63](../evidence/phase-02/63-incident-resolution-audit-history.webp) shows six audit entries: original alert link (26 Dec 18:39 displayed) plus assignment, classification, determination, resolution comment and status changes (27 Dec 11:34 displayed). Audit titles and note are truncated; the selected Security testing determination and comment entry are evidenced, but full persisted note text and complete before/after determination values are not visible. No containment or remediation action was required for the known simulated activity; no isolation, blocking or reset was performed. The analyst identity is masked in E02-60–63 (including visible performer entries and assignment title in E02-63). All new screenshots are original captures with metadata stripped; masks are opaque, not recreated images.

![Incident 8 before resolution: Active, Unassigned, Unclassified, one active alert](../evidence/phase-02/58-incident-pre-resolution-overview.webp)

![Initial Manage incident form before changes](../evidence/phase-02/59-incident-management-before-changes.webp)

![Analyst selected, Resolved selected, resolution explanation entered; pre-save](../evidence/phase-02/60-incident-assignment-resolution-note.webp)

![Informational, expected activity - Security testing selected; pre-save](../evidence/phase-02/61-incident-classification-selection.webp)

![Persisted Resolved/Benign Positive incident and resolved alert; zero active alerts](../evidence/phase-02/62-incident-resolved-overview.webp)

![Six activity records including assignment, classification, determination, resolution comment, status change and original alert link](../evidence/phase-02/63-incident-resolution-audit-history.webp)

**CASE-CLOSURE-001 / CASE-AUDIT-001 / CASE-001: PASS.** See the completed [Incident 8 case report](../cases/incident-008-repeated-failed-authentication.md).

## E02-64 through E02-98 — Independent positive test

See the [controlled positive detection validation report](auth-pos-001-positive-detection-validation.md) for the full UTC source, alert, incident and SentinelHealth reconciliation, configuration review, troubleshooting and evidence links. AUTH-POS-001 passed: six source/cloud events, two distinct Medium alerts with mapped entities and six attempts each, two linked Sentinel incidents (IncidentNumber 2 and 3, New at capture), and two successful overlapping windows each producing one aggregate query result and one alert. The individual health-to-alert ID association was not directly joined. The later E02-99–105 read-only review verified complete saved query logic and exact rule identity/workspace. No closure of these new incidents is claimed.

## E02-99 through E02-105 — Complete saved query, exact rule identity and workspace verification

On 27 December 2026 the operator reopened the existing scheduled rule in read-only review and supplied the full query copied from the editor. [E02-99](../evidence/phase-02/99-saved-scheduled-query-upper.webp) shows the upper logic, including the ten-minute filter, synthetic markers, account/IP/test extraction and all three nonempty-field checks; [E02-100](../evidence/phase-02/100-saved-scheduled-rule-identity.webp) confirms the saved rule name, description and ID (masked); [E02-101](../evidence/phase-02/101-saved-scheduled-query-projection.webp) shows the complete lower projection with the grouping and threshold. Compared the supplied query to the [repository detection KQL](../detections/01-repeated-failed-authentication.kql) at the prior main commit: identical after removing explanatory comment lines and normalizing whitespace. No detection logic change was needed or performed. In particular, the eight projected output fields are TimeGenerated, FirstSeen, LastSeen, Computer, AccountName, SourceIP, TestId and FailedAttempts. The red Syslog editor underline is not proof of a runtime failure; existing successful executions and outputs were independently documented. These captures and the operator-provided text establish the saved query logic; they are not a full ARM export.

To verify the actual rule identity and workspace rather than rely on its name alone, the operator ran the [sanitized identity and workspace query](../queries/05k-scheduled-rule-identity-workspace-observed.kql) in Azure Logs. It extracts workspace name and rule GUID from SentinelResourceId and compares them against the intended workspace and the exact saved rule ID. The first query ([E02-102](../evidence/phase-02/102-scheduled-rule-identity-query-template.webp)) retained the placeholder for the private ID, so [E02-103](../evidence/phase-02/103-scheduled-rule-workspace-placeholder-result.webp) returned WorkspaceMatch=true, RuleIdMatch=false, TotalRuns=61, SuccessfulRuns=61; LastHealthRecord=2026-12-27T10:49:56.8671408Z. False was expected from the placeholder, not evidence that the true ID differed. The operator then replaced only the placeholder with the rule ID from the saved settings ([E02-104](../evidence/phase-02/104-scheduled-rule-identity-query-corrected.webp), identifier masked). The corrected query ([E02-105](../evidence/phase-02/105-scheduled-rule-identity-workspace-verified.webp)) returned one displayed group:

| Field | Observed result |
| --- | --- |
| SentinelResourceName | LAB - Repeated Failed Authentication |
| WorkspaceName | sentinel-soc-lab |
| WorkspaceMatch | true |
| RuleIdMatch | true |
| TotalRuns (count of matching health records) | 61 |
| SuccessfulRuns (matching records with Success status) | 61 |
| Observed success fraction | 61/61 (100%) |

The query uses a rolling 48-hour scope and counts records, not deduplicated unique runs. LastHealthRecord was visible in the initial placeholder result but not in the corrected expanded capture; do not assign its precise timestamp to that corrected result without evidence. The successful boolean comparison establishes that the health records in the returned group relate to the exact saved rule ID in the intended workspace. This is not a general guarantee of future rule or service health, complete historical run coverage, or original AUTH-NEG-002 ingestion timing. The query file deliberately retains the placeholder for local replacement instead of disclosing the actual rule GUID. Query-only captures may contain prior results, not treated as new outcomes. No new source test or rule modification was performed.

**RULE-SAVED-002 / RULE-IDENTITY-001: PASS.** Together with AUTH-POS-001 (observed positive) and AUTH-NEG-002 (observed negative with original ingestion timing unverified), the scheduled-detection checklist criterion is satisfied. The independent formal NRT tests, second case, automation, cost and publication checks remain open.

All seven screenshots use source pixels with metadata removed; opaque masks cover the rule ID in E02-100, E02-104 and E02-105 and the subscription hover URL in E02-103. The incidental bottom-left hover strip of E02-104 is also masked. No unsanitized source screenshots or unique rule/subscription IDs are included.

## Remaining formal test plan

1. Complete saved query and exact intended rule identity/workspace verification passed. Preserve the read-only configuration, output and SentinelHealth observations.
2. AUTH-NEG-002 observed outcome passed with original ingestion-timing limitation; AUTH-POS-001 passed. Do not reuse test IDs. Assess overlapping-window behavior for possible future tuning only with fresh identifiers.
3. If additional incident handling is performed, document actual dispositions; do not confuse Sentinel IncidentNumbers 2/3 with the previously resolved Defender Incident 8.
4. Execute the separate NRT tests, second case, automation and cost checks. Disable unnecessary collection/rules when no longer needed.

References: [Microsoft Learn — Scheduled analytics rules](https://learn.microsoft.com/azure/sentinel/detect-threats-custom), [entity mapping](https://learn.microsoft.com/en-us/azure/sentinel/map-data-fields-to-entities), [MITRE ATT&CK T1110](https://attack.mitre.org/techniques/T1110/).
