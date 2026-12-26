# Microsoft Sentinel SOC Lab

**Status: In development — Phase 1 infrastructure and AMA extension verified; PIPELINE-001 passed in the intended Sentinel workspace; initial KQL baseline, individual event inspection and preliminary synthetic authentication telemetry and entity extraction passed; first scheduled analytics rule created and enabled with saved threshold confirmed; initial negative test exceeded threshold due to test ID reuse; clean retest reconciled three records; first scheduled alert and incident verified with six failed attempts, all three entities mapped and AUTH-NEG-001 conclusively attributed; clean negative detection outcome pending.**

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

## Current implementation milestone — 26 December 2026

Configured the Central India resource group, onboarded the Ubuntu VirtualBox VM to Azure Arc, confirmed the local AMA service is running, deployed the Log Analytics workspace, and activated Microsoft Sentinel. Installed the Syslog solution, deployed `Ubuntu-VM-DCR` in Central India, and verified the Arc machine association and `sentinel-soc-lab` destination in Azure Monitor. The Python invocation error was resolved with Python 3.12.3, and the Rsyslog forwarder script reported a successful restart and installation. The AzureMonitorLinuxAgent extension shows Succeeded (version 1.46.0; automatic upgrades enabled). The DCR edit captures show AUTH and AUTHPRIV set to INFO after adjustment. A synthetic `PIPELINE-001` event was generated locally and one matching Syslog record was retrieved in Advanced Hunting with `sentinel-soc-lab` selected. The expanded result confirms UbuntuVM, authpriv, warning, and the complete synthetic marker. This resolves the earlier workspace-scope discrepancy for PIPELINE-001. Saved facility settings, connector-status refresh, and cost controls remain to be checked.

The initial one-hour KQL baseline returned 11 Syslog events for UbuntuVM in `sentinel-soc-lab`: 10 authpriv informational records and one authpriv warning. This confirms available authentication-facility telemetry, not a long-term baseline or detection result. A subsequent one-hour query restricted to authpriv returned 15 records, including an expanded informational CRON session-closure event for root. The sample illustrates routine scheduled activity and is not evidence of an attack. In preliminary test `AUTH-PRE-001`, three simulated failed-authentication events were generated and confirmed locally; Advanced Hunting returned three matching records with `sentinel-soc-lab` selected. Count reconciliation passed; a subsequent aggregation verified account `lab-user`, documentation IP `192.0.2.23`, test ID `AUTH-PRE-001`, and distinct attempts 1, 2 and 3. The cloud group contains three records, matching the three local attempt identifiers; full individual message equality was not independently checked. The `LAB - Repeated Failed Authentication` scheduled rule passed wizard validation and the inventory shows one enabled medium-severity rule. Configuration screenshots confirm the MITRE ATT&CK Credential Access/T1110 mapping, three entity mappings, custom details, 5-minute interval, 10-minute lookback, alert threshold > 0, per-result alert grouping, suppression off and incident creation enabled. A subsequent saved-rule view confirms the full rule name, enabled status, five-minute frequency, ten-minute period, grouping fields and `FailedAttempts >= 5`. Full persisted query and actual rule workspace scope remain to be confirmed. Initial `AUTH-NEG-001` testing was contaminated by reusing the test ID: two three-event batches occurred within four minutes, and the intended workspace returned six events with distinct attempt values [1,2,3]. This was not a valid below-threshold negative test. Fresh `AUTH-NEG-002` generated three local records (attempts 1–3) and returned three matching cloud records in `sentinel-soc-lab` with the same distinct attempt values. The ingestion check passed; a successful evaluation covering the clean test and absence of a matching alert still require verification. The Defender portal subsequently shows one Medium alert and associated incident (local incident number 8) from the scheduled Sentinel rule, with host UbuntuVM and account lab-user visible. The incident graph and evidence tab subsequently confirm the mapped documentation IP 192.0.2.23, and the alert's related query result shows six failed attempts. Portal-displayed activity, alert and incident creation times are 18:29:51, 18:39:51 and 18:39:52, respectively (display time zone not shown). The expanded alert result directly confirms TestId=AUTH-NEG-001, FailedAttempts=6, FirstSeen=18:26:07, LastSeen=18:29:51 and SourceIP=192.0.2.23 (portal display time zone not shown). This confirms the repeated test generated incident 8; it does not establish absence of an alert for the clean AUTH-NEG-002 test. A 24-hour raw Syslog query for AUTH-NEG-001 and AUTH-NEG-002 returned 12 matching records in the intended workspace, consistent with the known source batches. A subsequent five-minute aggregation independently confirms the three observed groups: AUTH-NEG-001 initial 3 and later 6, AUTH-NEG-002 3 (12/12 total). This is count reconciliation for these specific test records, not a guarantee of global delivery reliability or proof of any scheduled evaluation. The selected rule's health summary reports no Analytics health and audit data for the displayed 24-hour period; rule-run success for the clean retest cannot be inferred from that view. Formal negative and planned separate positive tests remain pending; no additional monitoring was enabled.

[Read the Phase 1 implementation and evidence](docs/phase-01-environment-setup.md) · [Phase 2 KQL baseline](docs/phase-02-kql-baseline.md) · [Troubleshooting register](docs/troubleshooting.md)

## Documentation and starter artifacts

| Artifact | Purpose |
| --- | --- |
| [Execution guide](docs/execution-guide.md) | Step-by-step implementation and documentation |
| [Validation log](docs/validation-log.md) | Expected and actual test results |
| [Telemetry query](queries/01-telemetry-validation.kql) | Confirm collection |
| [Observed PIPELINE-001 query](queries/01a-pipeline-001-observed.kql) | Verified query returning one matching record in the intended workspace |
| [Observed KQL baseline](queries/01b-kql-baseline-observed.kql) | Verified one-hour count by facility and severity |
| [Observed authpriv inspection](queries/01c-authpriv-inspection-observed.kql) | Verified query for individual authentication-facility records |
| [Observed preliminary authentication query](queries/01d-auth-pre-001-observed.kql) | Three matching synthetic records retrieved in the intended workspace |
| [Observed entity extraction and aggregation](queries/01e-auth-pre-001-entity-extraction-observed.kql) | Validated host/account/IP/test ID extraction and attempt-number reconciliation |
| [Investigation timeline](queries/02-investigation-timeline.kql) | Correlate evidence by test ID |
| [Scheduled detection](detections/01-repeated-failed-authentication.kql) | Lab-only intended repeated failed-authentication query; formal test attribution pending |
| [Scheduled rule creation and testing](docs/phase-02-scheduled-detection.md) | Observed wizard, saved threshold, repeated-test finding and retest plan |
| [Observed AUTH-NEG-001 aggregation](queries/01f-auth-neg-001-observed.kql) | Six ingested records after test ID reuse; negative test invalidated |
| [Observed AUTH-NEG-002 aggregation](queries/01g-auth-neg-002-observed.kql) | Three matching ingested events in clean retest; scheduled outcome pending |
| [NRT detection](detections/02-privileged-access-grant.kql) | Simulated privileged access grant |
| [Incident report template](cases/incident-report-template.md) | Repeatable SOC case documentation |
| [Incident 8 investigation (in progress)](cases/incident-008-repeated-failed-authentication.md) | Confirmed alert attribution, entities and timeline; final assessment and closure pending |
| [Observed incident raw Syslog timeline](queries/02a-incident-008-raw-syslog-timeline-observed.kql) | Twelve raw records across both test identifiers, 24-hour lookback |
| [Grouped incident timeline](queries/02b-incident-008-batch-reconciliation.kql) | Five-minute groups reconcile 3 + 6 + 3 records |
| [Evidence guide](evidence/README.md) | Capture and sanitize screenshots and outputs |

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
- [ ] Verify the complete saved query and intended rule workspace; obtain an isolated negative retest and positive test with successful rule evaluation and matching alert/incident evidence.
- [ ] Validate NRT detection with a separate synthetic test.
- [x] Observe the first scheduled alert and associated incident with host and account entities.
- [x] Verify source IP mapping and inspect the alert's own six-event result and incident timeline.
- [x] Confirm alert attribution to AUTH-NEG-001 in the expanded query result.
- [ ] Complete the formal detection tests.
- [ ] Complete at least two written lab case investigations.
- [ ] Demonstrate a scoped incident automation rule.
- [ ] Review costs, stop unnecessary collection, and sanitize evidence.
- [ ] Review all claims and publish the repository and links only after completion.

## Integrity and safety

All tests are confined to personally owned or explicitly authorized resources. Synthetic records use the marker `SOC_LAB` and do not represent a real attack, real compromise, or professional SOC employment. Never publish employer data, tokens, credentials, subscription or tenant identifiers, account details, or unsanitized logs.

The starter queries are proposed templates. They must be verified against actual lab telemetry before being described as tested or validated.

## Author

Oluwafemi Dare-Ode — [GitHub profile](https://github.com/FemiDare) | [LinkedIn](https://www.linkedin.com/in/oluwafemi-dare-ode-95168244/)
