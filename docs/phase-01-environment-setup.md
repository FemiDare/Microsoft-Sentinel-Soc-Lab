# Phase 1 — Environment preparation and validation

**Captured:** 26 December 2026  
**Status:** Infrastructure, DCR association/destination and AMA extension verified. End-to-end synthetic Syslog test PIPELINE-001 passed with the intended workspace selected.  
**Scope:** Personally owned lab; no production or employer infrastructure.

## Objective

Prepare a hybrid Linux security monitoring environment for Microsoft Sentinel. Establish the VM identity and management connection, confirm the local Azure Monitor Agent (AMA) service, deploy the Log Analytics workspace and enable Sentinel. End-to-end telemetry is validated below with a benign synthetic marker.

## Observed configuration

| Component | Observed value / status |
| --- | --- |
| Lab resource group | `Microsoft-Sentinel-RG` |
| Azure region | Central India |
| Workspace | `sentinel-soc-lab` |
| Workspace pricing tier | Pay-as-you-go, as shown in the workspace review |
| Endpoint | `UbuntuVM` |
| OS | Ubuntu 24.04.4 LTS (Noble Numbat), x86_64 |
| Hypervisor | VirtualBox |
| Azure Arc | Connected; public endpoint selected; automatic upgrades enabled |
| Arc agent version | 1.71.03627.1777 |
| Arc identity | System-assigned, filesystem key store selected after no TPM was detected |
| Azure Monitor Agent | Local service enabled and running at capture; prior restart visible |
| Microsoft Sentinel | Activated on the intended workspace |
| Syslog solution | Installed, version 3.2.3; Syslog via AMA initially disconnected |
| DCR | `Ubuntu-VM-DCR` deployed in Central India; Linux Syslog, one resource association, destination `sentinel-soc-lab` |
| Rsyslog forwarder configuration | Python 3.12.3; installer reported successful configuration and restart; TCP/UDP 514 listener warning noted |
| AzureMonitorLinuxAgent extension | Succeeded; version 1.46.0; automatic upgrade enabled; status message Enable succeeded |
| Syslog facilities and severity | Edit screen shows LOG_AUTH and LOG_AUTHPRIV set to LOG_INFO after adjustment; saved settings require confirmation |
| Security telemetry ingestion | PIPELINE-001 passed; one matching record retrieved from UbuntuVM in Advanced Hunting with `sentinel-soc-lab` selected; full marker confirmed |

## Implementation and evidence

The source screenshots below were selected from five evidence batches (18, 5, 7, 7 and 2 uploads); redundant screens were omitted. Sensitive identifiers, account information, and device sign-in details were masked with opaque pixel-level redaction. The technical results and lab resource names remain visible. No generated or reconstructed evidence is used.

### E01-01 — Resource group configuration

The Basics page shows `Microsoft-Sentinel-RG` in Central India. Creation is corroborated by the final resource inventory (E01-10).

![Resource group configuration](../evidence/phase-01/01-resource-group-configuration.webp)

### E01-02 — Azure Arc onboarding settings

Automatic agent upgrades are selected and the public endpoint connectivity option is selected. This is a configuration screen, not proof of successful connectivity. No private endpoint or proxy configuration is shown.

![Azure Arc onboarding settings](../evidence/phase-01/02-arc-connectivity-configuration.webp)

### E01-03 — Azure Arc onboarding result

The terminal reaches 100% and reports `Connected machine to Azure`. A warning indicates no TPM was detected; filesystem identity key storage was selected. Device sign-in information and resource identifiers are masked.

![Azure Arc onboarding result](../evidence/phase-01/03-arc-onboarding-success.webp)

### E01-04 — Linux endpoint and Arc resource context

`cat /etc/os-release` identifies Ubuntu 24.04.4 LTS (Noble Numbat); `uname -m` returns `x86_64`. The visible portion of `azcmagent show` associates the lab host with the intended resource group and Central India, using a system-assigned identity.

![Linux endpoint and Arc resource context](../evidence/phase-01/04-linux-system-information.webp)

### E01-05 — Connected Machine Agent verification

`azcmagent show` reports Connected, a last heartbeat of 2026-12-26 11:02:18 UTC, agent version 1.71.03627.1777, VirtualBox and active dependent services. Agent error fields are empty at capture.

![Connected Machine Agent verification](../evidence/phase-01/05-arc-connected-status.webp)

### E01-06 — Azure Monitor Agent service check

`systemctl status azuremonitoragent --no-pager` shows the local service enabled and active (running) since 2026-12-26 11:02:28 UTC. The journal also shows a preceding failed exit and a scheduled restart that succeeded. This verifies local service status, not extension provisioning or ingestion.

![Azure Monitor Agent service check](../evidence/phase-01/06-azure-monitor-agent-service.webp)

### E01-07 — Log Analytics workspace configuration

The workspace review screen reports validation passed for `sentinel-soc-lab` in `Microsoft-Sentinel-RG`, Central India, on the pay-as-you-go tier. Actual deployment is corroborated by E01-10.

![Log Analytics workspace configuration](../evidence/phase-01/07-workspace-validation.webp)

### E01-08 — Microsoft Sentinel activation

The portal confirms Microsoft Sentinel free trial activation for the selected workspace, with displayed dates 26 December 2026 to 26 January 2027 (23:59:59 UTC). This is the portal's observed notice; actual billing and usage still require monitoring.

![Microsoft Sentinel activation](../evidence/phase-01/08-sentinel-activation.webp)

### E01-09 — Initial Sentinel overview

The newly enabled workspace shows 0 incidents, N/A event and alert counts and an Error banner. It is a pre-validation baseline and does not establish working telemetry or diagnose the dashboard error.

![Initial Sentinel overview](../evidence/phase-01/09-sentinel-pre-ingestion-baseline.webp)

### E01-10 — Final resource inventory

Resource Manager shows the expected Arc machine `UbuntuVM`, Log Analytics workspace `sentinel-soc-lab`, and `SecurityInsights(sentinel-soc-lab)` solution in the intended resource group and region. No DCR is shown in this inventory.

![Final resource inventory](../evidence/phase-01/10-resource-inventory.webp)

### E01-11 — Installed Syslog solution and AMA connector

The Syslog solution management page shows version 3.2.3 and the Syslog via AMA data connector among the solution's installed content. The connector shows Disconnected with no last-received data. This is an initial configuration baseline, not proof of a connector defect. The legacy connector is also listed as bundled content; it is not used by this lab.

![Syslog solution and connector](../evidence/phase-01/11-syslog-solution-connector.webp)

### E01-12 — Data Collection Rule configuration validation

The DCR review screen reports Validation passed for `Ubuntu-VM-DCR` in `Microsoft-Sentinel-RG`. The selected resource is `ubuntuvm` (Azure Arc hybrid machine) and the selected event type is Linux Syslog. The Create button is still visible; this evidence does not prove successful deployment, active association, destination workspace, or the exact facility/severity selections.

![DCR review and validation](../evidence/phase-01/12-dcr-review-validation.webp)

### E01-13 — Forwarder script execution error

The terminal shows that the Microsoft-provided `Forwarder_AMA_installer.py` file downloaded successfully (HTTP 200, 13,604 bytes), followed by `sudo: python: command not found`. The download and error are observed; script execution had not succeeded at this capture; later remediation is evidenced in E01-14. The likely resolution is to check `python3 --version` and, only if the forwarder is required, execute `sudo python3 Forwarder_AMA_installer.py` after reviewing the official script. For local-only Linux Syslog, first verify the DCR and locally generated log ingestion. Do not open inbound Syslog access when external forwarding is not needed.

![Forwarder Python command error](../evidence/phase-01/13-forwarder-python-command-error.webp)

Reference: [Microsoft Learn — Configure the Linux Syslog daemon](https://learn.microsoft.com/en-us/azure/sentinel/forward-syslog-monitor-agent), [Ingest Syslog and CEF with AMA](https://learn.microsoft.com/en-us/azure/sentinel/connect-cef-syslog-ama).

### E01-14 — Forwarder script remediation using Python 3

The earlier command-not-found issue was remediated by verifying Python 3.12.3 and invoking the already-downloaded script with `sudo python3 Forwarder_AMA_installer.py`. The terminal reports an existing Rsyslog daemon, an updated `/etc/rsyslog.conf`, a successful service restart, and installation completed successfully. The installer warns that it opens TCP/UDP port 514 for inbound messages and warns against unnecessary local log storage. These are installer-reported results; the actual listener binding, firewall exposure, and ongoing service health have not been independently tested. For this local lab, keep external Syslog access isolated and avoid unnecessary exposure.

![Successful Python 3 remediation](../evidence/phase-01/14-forwarder-python3-remediation.webp)

### E01-15 — Verified DCR association and destination

Azure Monitor's DCR overview graph shows the Arc-connected Linux machine `ubuntuvm` linked to the Linux Syslog DCR `ubuntu-vm-dcr`, with Log Analytics workspace `sentinel-soc-lab` as the destination. There is one DCR and one destination. This confirms the control-plane configuration; the workspace displayed in the resources summary as not collecting is not evidence of a failed Linux ingestion pipeline. A successful Syslog query is required to verify delivery.

![DCR association and workspace destination](../evidence/phase-01/15-dcr-association-destination.webp)

### E01-16 — Scoped Azure Arc activity log

The activity log filtered to `UbuntuVM` shows successful Azure Arc extension install/update and data collection rule association-related operations. It also shows a separate failed `auditIfNotExists` policy action; no specific policy or cause is established. The activity log does not show the specific extension name or current provisioning state; the later extension-specific view is recorded in E01-21.

![Scoped Arc activity log](../evidence/phase-01/16-arc-activity-log-dcr-extension.webp)

### E01-17 — Deployed Data Collection Rule inventory

The Azure Monitor DCR inventory lists a Linux rule in Central India, one associated resource, Linux Syslog data source and Azure Monitor Logs destination, corroborating the deployment and graph in E01-15. The subscription label and immutable ID are masked.

![Deployed DCR inventory](../evidence/phase-01/17-dcr-deployed-inventory.webp)

### E01-18 — DCR data-source destination

The Linux Syslog data source's Destination tab shows one Log Analytics destination: `sentinel-soc-lab` in `microsoft-sentinel-rg`, Central India. This corroborates the deployed DCR graph and is important for workspace-scope validation.

![DCR destination detail](../evidence/phase-01/18-dcr-workspace-destination.webp)

### E01-19 — Initial Syslog facility selections

The edit screen shows LOG_ALERT, LOG_AUDIT and LOG_AUTH at LOG_DEBUG, with LOG_AUTHPRIV and several other visible facilities set to None. This is the before snapshot; it does not establish the status of facilities below the visible portion.

![Initial facility selections](../evidence/phase-01/19-syslog-facilities-before.webp)

### E01-20 — Focused authentication facility selections

The subsequent edit screen shows LOG_AUTH and LOG_AUTHPRIV at LOG_INFO, and the visible LOG_ALERT, LOG_AUDIT, LOG_CLOCK and LOG_CRON at None. The Save button is still visible, so the capture records the configured selections but not proof of persistence. Reopen the saved rule to confirm these settings. This adjustment is intended to collect useful authentication events with a more focused log scope.

![Focused authentication facility selections](../evidence/phase-01/20-syslog-auth-facilities-configured.webp)

### E01-21 — Azure Monitor Linux Agent extension provisioning

The specific extension `Microsoft.Azure.Monitor.AzureMonitorLinuxAgent` on UbuntuVM shows Succeeded, version 1.46.0, automatic upgrade Enabled and status message Enable succeeded. The full resource ID is masked. This confirms the extension provisioning status at capture.

![AzureMonitorLinuxAgent provisioning status](../evidence/phase-01/21-ama-extension-succeeded.webp)

### E01-22 — Local PIPELINE-001 event generation

A harmless marker was generated via `logger -p authpriv.warning -t soc-lab 'SOC_LAB event=heartbeat test=PIPELINE-001'`. The subsequent journal query shows the matching marker on UbuntuVM at the displayed terminal time 26 December 12:12:42 (time zone not established). This confirms source-side event generation; it is synthetic telemetry, not an actual attack.

![PIPELINE-001 source event](../evidence/phase-01/22-pipeline-001-local-event.webp)

### E01-23 — First matching Syslog event in Advanced Hunting

The [observed KQL query](../queries/01a-pipeline-001-observed.kql) searched the last hour of the Syslog table for PIPELINE-001 and returned one row. The visible computer is UbuntuVM, facility is authpriv, and severity is warning. The query took 9.86 seconds; this is query runtime, not ingestion latency. The SyslogMessage cell and TimeGenerated are truncated in the screenshot, but the query predicate establishes that the returned record contains the marker.

The Advanced Hunting header shows selected workspace `soc-log-analytics`, while the DCR destination is `sentinel-soc-lab` (E01-18). This first capture established a matching cloud record, with intended-workspace scope still pending at that point. E01-24 subsequently verifies that the marker is queryable with `sentinel-soc-lab` selected. No exact ingestion latency or equivalence between workspace names is asserted.

![Advanced Hunting PIPELINE-001 result](../evidence/phase-01/23-pipeline-001-advanced-hunting-result.webp)

### E01-24 — PIPELINE-001 pass in intended workspace

The repeated [observed KQL query](../queries/01a-pipeline-001-observed.kql) returns one item in Advanced Hunting with selected workspace `sentinel-soc-lab`, matching the intended DCR destination in E01-18. The expanded result shows:

| Field | Observed value |
| --- | --- |
| TimeGenerated | 26 December 2026, 4:12:42 PM (display time zone not shown) |
| Computer | UbuntuVM |
| Facility | authpriv |
| SeverityLevel | warning |
| SyslogMessage | `SOC_LAB event=heartbeat test=PIPELINE-001` |

The result establishes end-to-end retrieval of the local synthetic marker (E01-22) in the intended selected workspace. **PIPELINE-001: PASS.** The query runtime of 4.140 seconds is not ingestion latency; no ingestion timestamp is shown. The prior workspace-name discrepancy is resolved for this test, without asserting that the two workspace names identify the same resource. The duplicate collapsed result was omitted in favor of this expanded evidence.

![PIPELINE-001 successful validation in the intended Sentinel workspace](../evidence/phase-01/24-pipeline-001-intended-workspace-pass.webp)

## Verification commands

The following commands are visible in the captured terminal evidence:

```bash
cat /etc/os-release
uname -m
sudo azcmagent show
sudo systemctl status azuremonitoragent --no-pager
python3 --version
sudo python3 Forwarder_AMA_installer.py
logger -p authpriv.warning -t soc-lab 'SOC_LAB event=heartbeat test=PIPELINE-001'
journalctl -t soc-lab --since "10 minutes ago" --no-pager
```

These checks establish the endpoint OS and architecture, Arc status, and local AMA service state. A connected machine and running agent do not, by themselves, prove that logs reach the workspace.

## Troubleshooting observations

- Arc onboarding reported a TPM warning and selected filesystem identity key storage; the connection subsequently succeeded.
- AMA reported an earlier failed service exit and succeeded after a scheduled restart; its long-term stability and the cause of the earlier exit are not established.
- Sentinel's initial overview displayed an error and N/A event/alert counts before ingestion was validated.

- The forwarder failed when invoked as `python`; use of `python3` remediated the execution issue (E01-14). The installer reports an opened listener and configuration changes; verify the lab remains isolated.
- The VM activity log shows a failed `auditIfNotExists` policy action alongside successful DCR association and Arc extension operations; investigate separately if needed. No causal relationship is inferred.

- The first Advanced Hunting query returned a match with a different selected workspace label. E01-24 confirms retrieval with the intended workspace selected and resolves this test-scope follow-up.

See [the troubleshooting register](troubleshooting.md) for the follow-up.

## Remaining evidence and next milestone

- AzureMonitorLinuxAgent extension provisioning is now verified (E01-21).
- Record the lab budget/cost-control configuration as applicable, without personal billing details.
- Reopen the saved DCR and confirm LOG_AUTH/LOG_AUTHPRIV at LOG_INFO; verify any other enabled facilities needed for the lab.
- PIPELINE-001 intended-workspace retrieval and full message are now verified (E01-24).
- Recheck the connector status and record the final result in the [validation log](validation-log.md).

End-to-end telemetry validation has passed for PIPELINE-001. Proceed to KQL baseline exploration and detection engineering while closing the remaining configuration and cost checks. No analytics detections, alerts, investigations or automation are claimed as completed.
