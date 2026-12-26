# Phase 2 — Scheduled authentication detection creation

**Captured:** 26 December 2026  
**Status:** RULE-SETUP-001 passed for rule creation evidence; saved five-event threshold and schedule confirmed. Initial AUTH-NEG-001 test is invalid for negative testing because of test ID reuse; clean retest ingestion passed; negative detection outcome and positive test pending. First scheduled Sentinel alert and associated incident observed; six failed attempts and all three mapped entities subsequently verified; exact TestId attribution pending. Complete saved query and exact rule workspace, run-level evidence, and controlled positive/negative outcomes remain to be verified.

## Objective

Create a Microsoft Sentinel scheduled analytics rule to identify groups of at least five synthetic failed-authentication messages for the same host, account, source IP and test ID in ten minutes. Scope: personally owned lab only; no real password guessing. The [lab-only intended KQL](../detections/01-repeated-failed-authentication.kql) is the repository starter; the screenshots expose only part of the actual rule query. Do not describe the full saved query as verified until it has been reopened or exported and checked.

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
| Selected workspace | Not displayed in rule screenshots; verify `sentinel-soc-lab` before testing |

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

The saved rule details show the full rule name, Medium severity, Enabled status, `by Computer, AccountName, SourceIP, TestId`, `where FailedAttempts >= 5`, and `extend TimeGenerated = LastSeen`. The rule runs every five minutes against the last ten minutes. This independently confirms the saved threshold and schedule; the complete saved query and exact workspace are still not fully visible.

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

**AUTH-NEG-002: PASS for ingestion count and distinct attempt reconciliation; negative detection outcome PENDING.** Three records are below the intended threshold of five; confirm successful scheduled evaluations covering the ingested events and no matching alert with the AUTH-NEG-002 test identifier. An alert for AUTH-NEG-001 does not invalidate AUTH-NEG-002. No evaluation covering this specific test or alert with its test identifier is shown yet. Two screenshots retained with original pixels and metadata stripped; no sensitive identifiers observed.

## E02-24 to E02-26 — First scheduled detection and associated incident

On 26 December 2026, the supplied Defender portal captures show an incident named `LAB - Repeated Failed Authentication` (incident number 8, Medium severity, one incident in the visible list) with an expanded alert of the same name. The alert detail view confirms the incident association, rule name, scheduled detection source, Microsoft Sentinel service source, Credential Access category, Medium severity, New status and visible host `UbuntuVM` and account `lab-user` entities. The separate Alerts page displays one matching Medium alert in New status. In these three initial screenshots, alert and incident timestamps, IP entity and custom details are not shown; see E02-27–30 for subsequent evidence.

![First scheduled incident with expanded alert](../evidence/phase-02/24-scheduled-first-incident.webp)

![First alert details and mapped host/account](../evidence/phase-02/25-scheduled-first-alert-details.webp)

![First alert inventory](../evidence/phase-02/26-scheduled-first-alert-inventory.webp)

**RULE-OUTPUT-001: PASS (alert and incident existence; visible host/account entities).** This confirms a live scheduled rule generated an alert and an associated incident, not merely a successful query validation. The preceding AUTH-NEG-001 six-record group is a plausible trigger. Subsequent evidence shows the actual count and IP mapping; test ID attribution still requires the expanded result. AUTH-NEG-002 remains pending for a valid negative detection test; AUTH-POS-001 remains pending. Do not classify, close, or infer a real attack from this synthetic-lab alert before identifying the underlying test.

Three screenshots retained. Unique alert identifier masked on the details screenshot; incident number retained as local case context. Other content preserved, metadata stripped.

## E02-27 to E02-30 — Incident 8 investigation and related result

Incident 8 is Active, Medium, Unassigned and Unclassified in the portal; the attack story shows one active alert. The graph contains UbuntuVM, lab-user and 192.0.2.23, with dashed associations, not proof of actual communication. The entity-types dropdown explicitly shows Device (1), IP (1) and User (1). The evidence tab separately lists IP 192.0.2.23 with a Suspicious verdict and no visible remediation status. This is an intentionally supplied RFC 5737 documentation address, not evidence of an external attack.

![Incident 8 attack story and timeline](../evidence/phase-02/27-incident-008-attack-story.webp)

![Entity type counts](../evidence/phase-02/28-incident-008-entity-types.webp)

![IP evidence and verdict](../evidence/phase-02/29-incident-008-ip-evidence.webp)

The alert's Related events > Query results shows one aggregated row: UbuntuVM, lab-user, FailedAttempts=6. The alert generation timestamp is displayed as 18:39:51. The incident graph displays activity time 18:29:51 and creation time 18:39:52, all on 26 Dec 2026. Display time zone is not visible. The activity-to-alert difference is 10 minutes and alert-to-incident difference one second; neither measures ingestion latency. The saved rule uses LastSeen as the output TimeGenerated, so equal first/last displayed incident activity times do not establish simultaneous raw events.

![Alert's actual query result and generation time](../evidence/phase-02/30-incident-008-alert-query-results.webp)

**RULE-OUTPUT-002: PASS (six-record alert result, entity mapping and displayed incident timeline).** Strong correlation with AUTH-NEG-001: identical entity values, six records, and 18:29:51 displayed activity matching the later source batch's 14:29:51 modulo a four-hour display offset. Exact time zones and TestId not shown; direct attribution, successful evaluations covering AUTH-NEG-002, and separate AUTH-POS-001 still pending. See the [in-progress case investigation](../cases/incident-008-repeated-failed-authentication.md). Four captures retained; partial unique alert ID masked in E02-30, other pixels preserved and metadata stripped.

## Remaining formal test plan

1. Confirm the full saved rule query and intended rule workspace; inspect the generated alert's expanded query result for TestId, FirstSeen and LastSeen. The six-attempt count and IP entity are now verified. Inspect successful scheduled evaluations and correlate with the correct test ID and window.
2. AUTH-NEG-002 has three verified ingested records and distinct attempts; do not regenerate this test ID. Confirm successful evaluations covering the ingested events and no matching alert/incident; record limitations if rule-run evidence is unavailable. If a rerun is required, use a new unique test ID.
3. Generate six synthetic `AUTH-POS-001` events under a separate test ID. Verify the six ingested records and a matching alert with expected entities, custom details and incident association.
4. Document actual outcomes, duplicate/overlap behavior, and timings without inferring them from configuration alone. Disable the rule when no longer needed.

References: [Microsoft Learn — Scheduled analytics rules](https://learn.microsoft.com/azure/sentinel/detect-threats-custom), [entity mapping](https://learn.microsoft.com/en-us/azure/sentinel/map-data-fields-to-entities), [MITRE ATT&CK T1110](https://attack.mitre.org/techniques/T1110/).
