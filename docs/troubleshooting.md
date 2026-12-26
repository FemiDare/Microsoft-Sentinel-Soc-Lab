# Troubleshooting register

Observed issues and limitations from the current lab evidence only. Record new findings and verified remediation as they occur.

| ID | Observation | Evidence | Status / next action |
| --- | --- | --- | --- |
| OBS-001 | Arc onboarding reported no TPM; filesystem identity key store selected. | [E01-03](../evidence/phase-01/03-arc-onboarding-success.webp) | Onboarding successful; document lab limitation. No TPM remediation claimed. |
| OBS-002 | AMA previously exited with failure, systemd scheduled a restart, and the service became active. | [E01-06](../evidence/phase-01/06-azure-monitor-agent-service.webp) | Recovered at capture; verify extension provisioning and fresh telemetry. Cause of the earlier failure unknown. |
| OBS-003 | Initial Sentinel overview shows Error, N/A event/alert counts and zero incidents. | [E01-09](../evidence/phase-01/09-sentinel-pre-ingestion-baseline.webp) | Open / baseline only. Validate the DCR and Syslog ingestion, then recheck the overview. Cause not established. |
| OBS-004 | Syslog forwarder script downloaded successfully; invoking it with `sudo python` returned command not found. | [E01-13](../evidence/phase-01/13-forwarder-python-command-error.webp) | Resolved: Python 3.12.3 verified; invoking `sudo python3 Forwarder_AMA_installer.py` reported successful Rsyslog configuration/restart and installation. [E01-14](../evidence/phase-01/14-forwarder-python3-remediation.webp). This does not prove ingestion. |
| OBS-005 | Scoped Arc activity log has an earlier failed `auditIfNotExists` policy action, and successful DCR association and extension install/update operations. | [E01-16](../evidence/phase-01/16-arc-activity-log-dcr-extension.webp) | Observed; specific policy and cause unverified. No link to ingestion failure established. Inspect event details if relevant. |
| OBS-006 | Forwarder installer reports TCP/UDP 514 opened and warns of excessive stored logs. | [E01-14](../evidence/phase-01/14-forwarder-python3-remediation.webp) | Verify listener/firewall scope and disk usage; external inbound Syslog is not required for local synthetic events. Do not expose port 514 publicly. |
