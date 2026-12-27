# Microsoft Sentinel SOC Lab — archived Phase 1–3 history

> Historical snapshot of the main-branch README before Phase 4 and 5. Status and pending criteria below describe that earlier point; see [current README](../README.md) and [current checklist](publication-checklist.md) for the proposed final state.

**Status: In development — Phase 1 telemetry pipeline verified; Phase 2 scheduled detection validated; Phase 3 NRT detection and two documented SOC cases complete. 18 of 23 evidence-based completion criteria met (78.3%); scoped incident automation, saved facility verification, cost controls/cleanup and final review remain pending.**

A hands-on defensive security project covering Microsoft Sentinel telemetry onboarding, Kusto Query Language (KQL), detection engineering, incident triage, investigation, and response automation in a personally owned lab.

## Project objectives

- Ingest Linux Syslog through Azure Arc, the Azure Monitor Agent (AMA), and a data collection rule (DCR).
- Validate telemetry and develop scheduled and near-real-time analytics rules.
- Generate benign, clearly labeled synthetic authentication and privilege-related test events.
- Investigate Sentinel incidents, including entities, evidence, timelines, and closure.
- Configure an incident-scoped automation rule and evaluate an optional non-destructive Logic Apps playbook.
- Document actual results, limitations, and cost controls.

## Planned architecture

```mermaid
flowchart LR
  A["Local Linux VM (VirtualBox)"] --> B["Syslog daemon"]
  B --> C["Azure Monitor Agent"]
  D["Azure Arc"] -. "Management" .-> C
  E["Data Collection Rule"] -. "Facilities and severity" .-> C
  C --> F["Log Analytics workspace: Syslog"]
  F --> G["Microsoft Sentinel analytics rules"]
  G --> H["Alerts and incidents"]
  H --> I["SOC investigation and scoped automation"]
```

## Current implementation milestone — 27 December 2026

Configured the Central India resource group, onboarded the Ubuntu VirtualBox VM to Azure Arc, confirmed the local AMA service is running, deployed the Log Analytics workspace, and activated Microsoft Sentinel. Installed the Syslog solution, deployed `Ubuntu-VM-DCR` in Central India, and verified the Arc machine association and `sentinel-soc-lab` destination in Azure Monitor. The Python invocation error was resolved with Python 3.12.3, and the Rsyslog forwarder script reported a successful restart and installation. The AzureMonitorLinuxAgent extension shows Succeeded (version 1.46.0; automatic upgrades enabled). The DCR edit captures show AUTH and AUTHPRIV set to INFO after adjustment. A synthetic `PIPELINE-001` event was generated locally and one matching Syslog record was retrieved in Advanced Hunting with `sentinel-soc-lab` selected. The expanded result confirms UbuntuVM, authpriv, warning, and the complete synthetic marker. This resolves the earlier workspace-scope discrepancy for PIPELINE-001. Saved facility settings, connector-status refresh, and cost controls remain to be checked.

The initial one-hour KQL baseline returned 11 Syslog events for UbuntuVM in `sentinel-soc-lab`: 10 authpriv informational records and one authpriv warning. This confirms available authentication-facility telemetry, not a long-term baseline or detection result. A subsequent one-hour query restricted to authpriv returned 15 records, including an expanded informational CRON session-closure event for root. The sample illustrates routine scheduled activity and is not evidence of an attack. In preliminary test `AUTH-PRE-001`, three simulated failed-authentication events were generated and confirmed locally; Advanced Hunting returned three matching records with `sentinel-soc-lab` selected. Count reconciliation passed; a subsequent aggregation verified account `lab-user`, documentation IP `192.0.2.23`, test ID `AUTH-PRE-001`, and distinct attempts 1, 2 and 3. The cloud group contains three records, matching the three local attempt identifiers; full individual message equality was not independently checked. The `LAB - Repeated Failed Authentication` scheduled rule passed wizard validation and the inventory shows one enabled medium-severity rule. Configuration screenshots confirm the MITRE ATT&CK Credential Access/T1110 mapping, three entity mappings, custom details, 5-minute interval, 10-minute lookback, alert threshold > 0, per-result alert grouping, suppression off and incident creation enabled. A subsequent saved-rule view confirms the full rule name, enabled status, five-minute frequency, ten-minute period, grouping fields and `FailedAttempts >= 5`. At that stage the full persisted query and actual rule workspace scope were not confirmed; the subsequent E02-99–105 review verified both. Initial `AUTH-NEG-001` testing was contaminated by reusing the test ID: two three-event batches occurred within four minutes, and the intended workspace returned six events with distinct attempt values [1,2,3]. This was not a valid below-threshold negative test. Fresh `AUTH-NEG-002` generated three local records (attempts 1–3) and returned three matching cloud records in `sentinel-soc-lab` with the same distinct attempt values. The ingestion check passed; successful window correlation and alert inventory were subsequently verified as described below. The Defender portal subsequently shows one Medium alert and associated incident (local incident number 8) from the scheduled Sentinel rule, with host UbuntuVM and account lab-user visible. The incident graph and evidence tab subsequently confirm the mapped documentation IP 192.0.2.23, and the alert's related query result shows six failed attempts. Portal-displayed activity, alert and incident creation times are 18:29:51, 18:39:51 and 18:39:52, respectively (display time zone not shown). The expanded alert result directly confirms TestId=AUTH-NEG-001, FailedAttempts=6, FirstSeen=18:26:07, LastSeen=18:29:51 and SourceIP=192.0.2.23 (portal display time zone not shown). This confirms the repeated test generated incident 8; it does not establish absence of an alert for the clean AUTH-NEG-002 test. A 24-hour raw Syslog query for AUTH-NEG-001 and AUTH-NEG-002 returned 12 matching records in the intended workspace, consistent with the known source batches. A subsequent five-minute aggregation independently confirms the three observed groups: AUTH-NEG-001 initial 3 and later 6, AUTH-NEG-002 3 (12/12 total). This is count reconciliation for these specific test records, not a guarantee of global delivery reliability or proof of any scheduled evaluation. The selected rule's health summary initially reported no Analytics health and audit data; Rule runs preview initially showed no records and a stated 90-minute post-completion delay. The operator subsequently reported enabling health/audit monitoring (configuration not independently inspected). On 27 December, the preview showed four successful system-triggered runs five minutes apart, with displayed execution times 18:09:24 through 18:24:24 on 26 December. One selected run's SentinelHealth details confirmed rule identity, successful execution with no alert, five-minute frequency, ten-minute period and AlertPerRow. A separate 48-hour health-history KQL query returned 18 records; six visible rows show Success and zero query results. The latest expanded health record (TimeGenerated 21:04:25 as displayed) shows a 19:24:24–19:34:24 query window, zero results and zero alerts. This is a later window than the clean AUTH-NEG-002 event's displayed FirstSeen 18:36:40; neither this row nor the earlier four-run preview confirms that test's evaluation. A subsequent cross-table correlation of Syslog and SentinelHealth retrieved two successful evaluation windows covering all three AUTH-NEG-002 event timestamps (displayed 18:29:24–18:39:24 and 18:34:24–18:44:24 on 26 December). Both expanded rows show QueryResults=0 and AlertsGenerated=0. Availability of records at actual evaluation time is not proven by the historical join alone. The operator reported one alert visible in the Alerts page. Independent 48-hour SecurityAlert inventory returned exactly one matching row, Medium, TestReference=AUTH-NEG-001 (string presence in ExtendedProperties), displayed TimeGenerated 18:39:30 and StartTime/EndTime 18:29:51. No matching AUTH-NEG-002 alert was observed. AUTH-NEG-002 passed for observed negative behavior with the ingestion-timing limitation noted; do not claim proof of raw input count at historical execution. The formal separate positive test subsequently passed (see below).

[Read the Phase 1 implementation and evidence](../docs/phase-01-environment-setup.md) · [Phase 2 KQL baseline](../docs/phase-02-kql-baseline.md) · [Troubleshooting register](../docs/troubleshooting.md)

On 27 December the related-activity investigation used a 40-minute relative Syslog window centered on the last AUTH-NEG-001 event (10 minutes before, 30 minutes after). Five visible authentication candidates had CRON-session prefixes; one expanded root session was consistent with routine scheduled activity. The follow-on keyword query returned nine rows, and a separate aggregation including an optional process-name filter reconciled all nine into six AUTH-NEG-001 and three AUTH-NEG-002 records, with no Requires Review group. This is scoped to available telemetry and filters, not an exhaustive endpoint compromise assessment. Incident 8 was assigned, classified as informational expected activity/security testing, and verified as Resolved/Benign Positive with zero active alerts and the associated alert Resolved at displayed 27 Dec 11:34 AM. Its activity history records assignment, classification, determination, resolution comment and status changes plus the original alert link. No actual account compromise or containment action was established; the known source records were synthetic logger messages. At that milestone one written lab case was complete; the second case was subsequently completed in Phase 3.

On 27 December, separate test **AUTH-POS-001 passed**. A Defender Advanced Hunting Syslog semantic error was bypassed by querying the intended Azure Logs workspace (preflight found 115 host records, 19 lab records, zero existing test matches over seven days). Reopened rule settings corroborate the five-attempt threshold, five-minute frequency, ten-minute lookback, aggregate result threshold >0, alert per result, incident creation, custom details, mappings and T1110. Six local synthetic events reconciled with six cloud records and attempt values 1–6 (08:31:08.403293Z–08:31:13.458547Z). Two distinct Medium SecurityAlert IDs each have one record, six attempts, and three entities; exact AlertIds joins link Sentinel IncidentNumber 2 and 3 (both New at the Phase 2 capture; Phase 3 subsequently corroborated Defender display IDs 9 and 10). Two successful SentinelHealth windows cover all six events, each returning one aggregate result and one alert. This is consistent with the overlapping 5-minute/10-minute schedule, not twelve original failures. The individual health/alert ID association is not directly joined. The subsequent E02-99–105 review verified complete saved query logic and exact rule identity/workspace. No new incident closure is claimed. [Positive validation report](../docs/auth-pos-001-positive-detection-validation.md).

The subsequent read-only review of the scheduled rule confirmed the complete saved query matches the repository KQL after removing comments and normalizing whitespace. In Azure Logs, an identity query first compared the private rule identifier with a placeholder (WorkspaceMatch=true, RuleIdMatch=false); after inserting the exact saved rule ID locally, both matches returned true for the intended workspace, with 61 matching SentinelHealth records all Success in the rolling 48-hour query. These are record counts, not deduplicated executions or a guarantee of future health. The query and proof are sanitized; see [E02-99–105](../docs/phase-02-scheduled-detection.md#e02-99-through-e02-105--complete-saved-query-exact-rule-identity-and-workspace-verification). The clean negative test's original ingestion-timing limitation remains unchanged. Scheduled detection verification is complete; Phase 3 subsequently verified NRT detection as described below.

### Phase 3 — NRT detection and CASE-002 (27 December 2026)

Created and enabled `LAB - Simulated Privileged Access Grant` (High, NRT, Persistence/T1098), with host/account entities, TestID and GrantedRole custom details, per-event alerts, incident creation enabled and no automation. Seven-day baseline: 191 UbuntuVM events, 25 SOC_LAB, zero prior test matches. Negative `PRIV-NEG-001`: one local/cloud review event, no matching alert. Positive `PRIV-POS-001`: one local/cloud grant event, one distinct High alert, lab-admin and UbuntuVM, role admin. The exact alert-ID join linked Sentinel #4 / Microsoft XDR #11. Source-to-alert 174.18 seconds; source-to-incident 182.86 seconds (observed UTC field differences, not SLA).

Initial NRT health records were unavailable; subsequent identity verification confirmed intended workspace and exact saved rule, 36 health records all Success, zero Failure. Reported windows covered approximate ingestion times: negative Success/0 results/0 alerts; positive Success/1 result/1 alert. Health record timestamps were about 90 minutes after reported window ends; no direct per-run alert-ID join or guaranteed logging latency. The controlled tests passed in the observed scope; the synthetic logger messages never granted real privileges.

Investigated a Defender visibility/RBAC and session issue, configured a scoped custom SOC responder role, recovered access, and verified actual incident management. The existing operator retained broad privileges; least-privilege effective access has not been independently proven. CASE-002: assigned, investigated, commented, classified as expected security testing, resolved in Defender with associated alert resolved and six audit entries, independently confirmed as Closed / BenignPositive / SuspiciousButExpected in Sentinel at 2026-12-27T13:46:30.5054788Z. No containment or real privilege changes. Phase 3 inventory also reconciled earlier Sentinel #1 → XDR #8 (Closed), #2 → #9 and #3 → #10 (New at capture). No additional closure is claimed.

[Phase 3 validation and query index](../docs/phase-03-nrt-detection.md) · [CASE-002](../cases/incident-011-privileged-access-grant.md) · [Defender unified RBAC troubleshooting](../docs/defender-unified-rbac-troubleshooting.md) · [E03-01–88](../evidence/README.md#phase-3--nrt-detection-and-case-002).

## Documentation and starter artifacts

| Artifact | Purpose |
| --- | --- |
| [Execution guide](../docs/execution-guide.md) | Step-by-step implementation and documentation |
| [Validation log](../docs/validation-log.md) | Expected and actual test results |
| [Telemetry query](../queries/01-telemetry-validation.kql) | Confirm collection |
| [Observed PIPELINE-001 query](../queries/01a-pipeline-001-observed.kql) | Verified query returning one matching record in the intended workspace |
| [Observed KQL baseline](../queries/01b-kql-baseline-observed.kql) | Verified one-hour count by facility and severity |
| [Observed authpriv inspection](../queries/01c-authpriv-inspection-observed.kql) | Verified query for individual authentication-facility records |
| [Observed preliminary authentication query](../queries/01d-auth-pre-001-observed.kql) | Three matching synthetic records retrieved in the intended workspace |
| [Observed entity extraction and aggregation](../queries/01e-auth-pre-001-entity-extraction-observed.kql) | Validated host/account/IP/test ID extraction and attempt-number reconciliation |
| [Investigation timeline](../queries/02-investigation-timeline.kql) | Correlate evidence by test ID |
| [Scheduled detection](../detections/01-repeated-failed-authentication.kql) | Lab-only intended repeated failed-authentication query; initial runtime attribution and separate positive outcome verified; complete saved query and intended workspace verified |
| [Scheduled rule creation and testing](../docs/phase-02-scheduled-detection.md) | Observed wizard, saved threshold, repeated-test finding and retest plan |
| [Observed AUTH-NEG-001 aggregation](../queries/01f-auth-neg-001-observed.kql) | Six ingested records after test ID reuse; negative test invalidated |
| [Observed AUTH-NEG-002 aggregation](../queries/01g-auth-neg-002-observed.kql) | Three matching ingested events in clean retest; observed negative outcome passed |
| [NRT detection](../detections/02-privileged-access-grant.kql) | Saved NRT lab rule verified; positive and negative test outcomes passed |
| [Incident report template](../cases/incident-report-template.md) | Repeatable SOC case documentation |
| [Incident 8 investigation (resolved)](../cases/incident-008-repeated-failed-authentication.md) | Alert attribution, timelines, related activity, Benign Positive closure and audit trail verified |
| [Observed incident raw Syslog timeline](../queries/02a-incident-008-raw-syslog-timeline-observed.kql) | Twelve raw records across both test identifiers, 24-hour lookback |
| [Grouped incident timeline](../queries/02b-incident-008-batch-reconciliation.kql) | Five-minute groups reconcile 3 + 6 + 3 records |
| [Observed scheduled rule health history](../queries/03a-scheduled-rule-health-history-observed.kql) | Eighteen health records; query windows, result counts and alert counts for correlation |
| [Observed negative-test window correlation](../queries/03b-auth-neg-002-window-correlation-observed.kql) | Two successful overlapping windows; both expanded results confirm zero query results and alerts |
| [Observed SecurityAlert inventory](../queries/03c-security-alert-inventory-observed.kql) | One matching Medium AUTH-NEG-001 alert; no matching AUTH-NEG-002 alert in the queried scope |
| [Observed successful-authentication investigation](../queries/04a-incident-008-successful-authentication-observed.kql) | Five CRON-session-prefix results; one expanded root session |
| [Observed follow-on activity](../queries/04b-incident-008-follow-on-activity-observed.kql) | Nine matching records; visible synthetic events |
| [Observed final reconciliation](../queries/04c-incident-008-final-reconciliation-observed.kql) | Six plus three expected synthetic events; no Requires Review group in scope |
| [Controlled positive detection validation](../docs/auth-pos-001-positive-detection-validation.md) | Source/cloud count, rule configuration, alert and incident links, and actual execution-window correlation |
| [Scheduled rule identity and workspace query](../queries/05k-scheduled-rule-identity-workspace-observed.kql) | Sanitized observed identity comparison, workspace match and 61/61 successful health records |
| [Phase 3 NRT detection and KQL query index](../docs/phase-03-nrt-detection.md) | Rule settings, raw ingestion, distinct alerts, exact incident join, identity and runtime validation |
| [CASE-002 — Incident 11](../cases/incident-011-privileged-access-grant.md) | High alert investigated and closed as expected security testing; associated alert and independent Sentinel closure verified |
| [Defender unified RBAC troubleshooting](../docs/defender-unified-rbac-troubleshooting.md) | Documented access recovery and scoped custom responder role; limitations |
| [Evidence guide](../evidence/README.md) | Capture and sanitize screenshots and outputs |

## Completion criteria

- [x] Confirm local Linux VM, Azure Arc connectivity and local AMA service status.
- [x] Verify AzureMonitorLinuxAgent extension provisioning.
- [ ] Verify lab cost controls.
- [x] Verify DCR deployment, machine association and target workspace.
- [ ] Verify saved Syslog facilities/severity.
- [x] Generate a benign local marker and retrieve a matching Syslog record in a cloud query.
- [x] Verify the matching record with the intended workspace (`sentinel-soc-lab`) selected in Advanced Hunting.
- [x] Run an initial KQL baseline by facility and severity for UbuntuVM.
- [x] Inspect individual authentication-facility records and interpret a sampled CRON event.
- [x] Generate preliminary synthetic failed-authentication telemetry and verify matching count in Sentinel.
- [x] Extract account, source IP, test ID and distinct attempt numbers from synthetic Syslog messages.
- [x] Create a scheduled authentication analytics rule and confirm wizard validation and enabled rule inventory.
- [x] Confirm the saved five-event threshold and rule interval/lookback.
- [x] Verify the complete saved query and intended rule workspace; obtain an isolated negative retest and positive test with successful rule evaluation and matching alert/incident evidence.
- [x] Validate NRT detection with a separate synthetic test.
- [x] Observe the first scheduled alert and associated incident with host and account entities.
- [x] Verify source IP mapping and inspect the alert's own six-event result and incident timeline.
- [x] Confirm alert attribution to AUTH-NEG-001 in the expanded query result.
- [x] Complete the formal detection tests.
- [x] Complete at least two written lab case investigations.
- [ ] Demonstrate a scoped incident automation rule.
- [ ] Review costs, stop unnecessary collection, and sanitize evidence.
- [ ] Review all claims and publish the repository and links only after completion.

## Integrity and safety

All tests are confined to personally owned or explicitly authorized resources. Synthetic records use the marker `SOC_LAB` and do not represent a real attack, real compromise, or professional SOC employment. Never publish employer data, tokens, credentials, subscription or tenant identifiers, account details, or unsanitized logs.

Starter templates must be verified against lab telemetry before being described as validated. Queries labeled observed record the actual test logic (private rule IDs replaced with placeholders where applicable).

## Author

Oluwafemi Dare-Ode — [GitHub profile](https://github.com/FemiDare) | [LinkedIn](https://www.linkedin.com/in/oluwafemi-dare-ode-95168244/)
