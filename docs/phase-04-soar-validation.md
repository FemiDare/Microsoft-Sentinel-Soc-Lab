# Phase 4 — Scoped incident automation and Logic App validation

**Date:** 27 December 2026 · **Environment:** personal lab · **Outcome:** observed end-to-end positive test passed.

## Workflow

- `LAB - Tag New Detection Incidents` adds `SOC-LAB-AUTOMATED` to lab detection incidents.
- `LAB - Run Incident Triage Playbook` invokes `LAB-Add-Incident-Triage-Comment`.
- Logic App workflow: Microsoft Sentinel incident trigger → Add comment to incident (V3).
- The comment provides analyst guidance to validate the account and host, review original Syslog, correlate the alert/incident and check whether privileged access was authorized. It performs no containment or privilege modification.
- Both rules use the incident-created trigger, in the lab workspace, scoped by analytics rule name containing `LAB - Simulated Privileged Access Grant`. The tag rule has order 1 and the playbook rule order 2. The tag-rule creation view displayed an initial expiry of 28 December 2026 12:00 AM; verify the current expiry before resuming the lab. The playbook rule creation view showed no expiry.
- The underlying NRT rule is `LAB - Simulated Privileged Access Grant` (High).

## Controlled positive test

A preflight query returned zero matching `SOAR-POS-001` Syslog records over seven days. On UbuntuVM, the operator used the benign logger command below and confirmed the identical marker in the local journal.

```bash
logger -p authpriv.warning -t soc-lab 'SOC_LAB event=privileged_access action=grant role=admin user=lab-admin test=SOAR-POS-001'
journalctl --utc -t soc-lab --since "10 minutes ago" --no-pager | grep -F "test=SOAR-POS-001"
```

This writes a log message only. No privilege is actually granted.

| Evidence field | Value |
| --- | --- |
| TimeGenerated | 2026-12-27T17:11:04.669863Z |
| IngestedAt | 2026-12-27T17:12:28.3911402Z |
| Computer | UbuntuVM |
| Facility / severity | authpriv / warning |
| AlertTime | 2026-12-27T17:14:40.3850387Z |
| Alert name / severity | LAB - Simulated Privileged Access Grant / High |
| Custom details | TestID=["SOAR-POS-001"], GrantedRole=["admin"] |
| Incident | Sentinel IncidentNumber=6, ProviderIncidentId=13 |
| CreatedTime | 2026-12-27T17:14:53.1433333Z |
| Expected tag | SOC-LAB-AUTOMATED; HasExpectedTag=true |

An exact alert-ID join was used rather than title-only matching. The Defender incident graph shows UbuntuVM and lab-admin; the incident had one alert and two assets in the displayed view. The activity list also displayed a merged-incident notice; the specific test ID, exact join and health records support attribution to this case.

## Automation and execution proof

`SentinelHealth` filtered to the two automation rules and the test time returned two records for IncidentNumber 6:

| Rule | TimeGenerated UTC | Status | TriggeredWhen | SuccessfulActions / TotalActions |
| --- | --- | --- | --- | --- |
| LAB - Tag New Detection Incidents | 17:15:07.9170359 | Success | Created | 1 / 1 |
| LAB - Run Incident Triage Playbook | 17:15:23.9163463 | Success | Created | 1 / 1 |

The run identifier from the expanded health result matched the visible Logic App run identifier prefix. Full run ID is intentionally omitted. The separate [run-history capture](../evidence/phase-04/E04-R17-logic-app-run-history.webp), recovered on 1 January 2027, shows Succeeded and 4.97 seconds; its visible run-ID prefix matches the originally captured expanded health record (26 starting characters matched by OCR). The run-history identifier is clipped, so full-ID equality is not independently established. Tenant domain, workflow ID and visible run identifier are masked in the public derivative. Logic Apps run history shows Succeeded, start 21:15:12 portal-local (17:15:12 UTC if displayed in Dubai time), duration 4.97 seconds. Both the incident trigger and Add comment to incident (V3) carried green success marks. The incident's activity details show the triage comment performed by Playbook-LAB-Add-Incident-Triage-Comment. The comment row has Trigger=Manual, while the separate automation-rule row shows Trigger=Automated and Completed. Health records corroborate incident-created automation, so the comment's individual label is reported without interpreting it as proof of a manual launch.

## Observed measurements

- Source → ingestion: 83.72 seconds.
- Source → alert: 215.72 seconds.
- Source → incident: 228.47 seconds.
- Incident → tag health record: 14.77 seconds.
- Incident → playbook health record: 30.77 seconds.
- Logic App run duration: 4.97 seconds.

These are observed differences between timestamp fields and run duration, not SLAs or proof of exact internal processing latency.

## Closure

The operator assigned the incident, selected informational expected activity/security testing and resolved it with a written rationale. The Defender summary shows Resolved / Benign Positive and the tag. Independent SecurityIncident query confirms Closed, BenignPositive, SuspiciousButExpected, HasExpectedTag=true, CreatedTime above and ClosedTime=2026-12-27T17:34:12.4255173Z.

## Reproduction / query artifacts

- [Preflight and Syslog verification](../queries/07a-soar-syslog-observed.kql)
- [Alert custom details](../queries/07b-soar-alert-observed.kql)
- [Incident linkage and tag](../queries/07c-soar-incident-tag-observed.kql)
- [Automation rule health](../queries/07d-soar-automation-health-observed.kql)
- [Final incident state](../queries/07e-soar-closure-observed.kql)
- [CASE-003 investigation](../cases/incident-013-automated-triage.md)

All evidence is selected from source screenshots; retain the unique test ID, relevant timestamps and results while masking unrelated account and service identifiers. The configuration and workflow are documented, not an exported deployable Logic App template. No unsupported claim of permission minimization or automated remediation.
