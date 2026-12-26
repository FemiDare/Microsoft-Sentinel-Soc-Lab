# Microsoft Sentinel SOC Lab

**Status: In development — Phase 1 infrastructure and AMA extension verified; first synthetic Syslog event retrieved in Advanced Hunting; intended-workspace verification pending.**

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

Configured the Central India resource group, onboarded the Ubuntu VirtualBox VM to Azure Arc, confirmed the local AMA service is running, deployed the Log Analytics workspace, and activated Microsoft Sentinel. Installed the Syslog solution, deployed `Ubuntu-VM-DCR` in Central India, and verified the Arc machine association and `sentinel-soc-lab` destination in Azure Monitor. The Python invocation error was resolved with Python 3.12.3, and the Rsyslog forwarder script reported a successful restart and installation. The AzureMonitorLinuxAgent extension shows Succeeded (version 1.46.0; automatic upgrades enabled). The DCR edit captures show AUTH and AUTHPRIV set to INFO after adjustment. A synthetic `PIPELINE-001` event was generated locally and one matching Syslog record was returned in Advanced Hunting. The displayed selected workspace is `soc-log-analytics`, different from the DCR destination; direct verification in `sentinel-soc-lab` and confirmation of saved facility settings remain pending.

[Read the Phase 1 implementation and evidence](docs/phase-01-environment-setup.md) · [Troubleshooting register](docs/troubleshooting.md)

## Documentation and starter artifacts

| Artifact | Purpose |
| --- | --- |
| [Execution guide](docs/execution-guide.md) | Step-by-step implementation and documentation |
| [Validation log](docs/validation-log.md) | Expected and actual test results |
| [Telemetry query](queries/01-telemetry-validation.kql) | Confirm collection |
| [Observed PIPELINE-001 query](queries/01a-pipeline-001-observed.kql) | Query that returned one matching record; workspace scope follow-up pending |
| [Investigation timeline](queries/02-investigation-timeline.kql) | Correlate evidence by test ID |
| [Scheduled detection](detections/01-repeated-failed-authentication.kql) | Repeated failed-authentication simulation |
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
- [ ] Verify the matching record directly in the intended Log Analytics workspace (`sentinel-soc-lab`).
- [ ] Validate scheduled detection with positive and negative synthetic tests.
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
