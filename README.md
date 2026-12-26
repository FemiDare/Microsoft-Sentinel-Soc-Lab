# Microsoft Sentinel SOC Lab

**Status: In development — Phase 1 infrastructure and AMA extension verified; PIPELINE-001 passed in the intended Sentinel workspace; initial KQL baseline, individual event inspection and preliminary synthetic authentication telemetry and entity extraction passed; first scheduled analytics rule created and enabled; formal detection tests pending.**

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

The initial one-hour KQL baseline returned 11 Syslog events for UbuntuVM in `sentinel-soc-lab`: 10 authpriv informational records and one authpriv warning. This confirms available authentication-facility telemetry, not a long-term baseline or detection result. A subsequent one-hour query restricted to authpriv returned 15 records, including an expanded informational CRON session-closure event for root. The sample illustrates routine scheduled activity and is not evidence of an attack. In preliminary test `AUTH-PRE-001`, three simulated failed-authentication events were generated and confirmed locally; Advanced Hunting returned three matching records with `sentinel-soc-lab` selected. Count reconciliation passed; a subsequent aggregation verified account `lab-user`, documentation IP `192.0.2.23`, test ID `AUTH-PRE-001`, and distinct attempts 1, 2 and 3. The cloud group contains three records, matching the three local attempt identifiers; full individual message equality was not independently checked. The `LAB - Repeated Failed Authentication` scheduled rule passed wizard validation and the inventory shows one enabled medium-severity rule. Configuration screenshots confirm the MITRE ATT&CK Credential Access/T1110 mapping, three entity mappings, custom details, 5-minute interval, 10-minute lookback, alert threshold > 0, per-result alert grouping, suppression off and incident creation enabled. Full persisted query and actual workspace scope still require confirmation; no alert or incident has been validated yet.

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
| [Scheduled detection](detections/01-repeated-failed-authentication.kql) | Lab-only intended repeated failed-authentication query; live testing pending |
| [Scheduled rule creation](docs/phase-02-scheduled-detection.md) | Observed wizard configuration and enabled-rule inventory; remaining verification |
| [NRT detection](detections/02-privileged-access-grant.kql) | Simulated privileged access grant |
| [Incident report template](cases/incident-report-template.md) | Repeatable SOC case documentation |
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
- [ ] Verify the complete saved query and intended workspace, then validate scheduled detection with positive and negative synthetic tests.
- [ ] Validate NRT detection with a separate synthetic test.
- [ ] Verify incidents and relevant mapped entities.
- [ ] Complete at least two written lab case investigations.
- [ ] Demonstrate a scoped incident automation rule.
- [ ] Review costs, stop unnecessary collection, and sanitize evidence.
- [ ] Review all claims and publish the repository and links only after completion.

## Integrity and safety

All tests are confined to personally owned or explicitly authorized resources. Synthetic records use the marker `SOC_LAB` and do not represent a real attack, real compromise, or professional SOC employment. Never publish employer data, tokens, credentials, subscription or tenant identifiers, account details, or unsanitized logs.

The starter queries are proposed templates. They must be verified against actual lab telemetry before being described as tested or validated.

## Author

Oluwafemi Dare-Ode — [GitHub profile](https://github.com/FemiDare) | [LinkedIn](https://www.linkedin.com/in/oluwafemi-dare-ode-95168244/)
