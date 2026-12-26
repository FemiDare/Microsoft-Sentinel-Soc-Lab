# Troubleshooting register

Observed issues and limitations from the current lab evidence only. Record new findings and verified remediation as they occur.

| ID | Observation | Evidence | Status / next action |
| --- | --- | --- | --- |
| OBS-001 | Arc onboarding reported no TPM; filesystem identity key store selected. | [E01-03](../evidence/phase-01/03-arc-onboarding-success.webp) | Onboarding successful; document lab limitation. No TPM remediation claimed. |
| OBS-002 | AMA previously exited with failure, systemd scheduled a restart, and the service became active. | [E01-06](../evidence/phase-01/06-azure-monitor-agent-service.webp) | Recovered at capture; verify extension provisioning and fresh telemetry. Cause of the earlier failure unknown. |
| OBS-003 | Initial Sentinel overview shows Error, N/A event/alert counts and zero incidents. | [E01-09](../evidence/phase-01/09-sentinel-pre-ingestion-baseline.webp) | Open / baseline only. Validate the DCR and Syslog ingestion, then recheck the overview. Cause not established. |
