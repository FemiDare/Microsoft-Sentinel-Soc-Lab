# Validation log

Record observed results only. Expected results are not claims of successful execution. Phase 1 infrastructure observations are recorded separately from pending end-to-end tests.

## Phase 1 infrastructure checks

| Check | Observed result | UTC timestamp | Evidence |
| --- | --- | --- | --- |
| SETUP-001 | Resource group and workspace present; Sentinel solution visible | 2026-12-26 (capture date; exact UTC time not shown) | [E01-10](../evidence/phase-01/10-resource-inventory.webp) |
| SETUP-002 | Arc connected; error fields empty at capture | 2026-12-26 11:02:18 (last heartbeat) | [E01-05](../evidence/phase-01/05-arc-connected-status.webp) |
| SETUP-003 | Local AMA service active after scheduled restart; extension provisioning still unverified | 2026-12-26 11:02:28 (service active since) | [E01-06](../evidence/phase-01/06-azure-monitor-agent-service.webp) |
| SETUP-004 | Sentinel activation confirmed; initial overview displays error, N/A counts and 0 incidents | 2026-12-26 (capture date; exact UTC time not shown) | [E01-08](../evidence/phase-01/08-sentinel-activation.webp), [E01-09](../evidence/phase-01/09-sentinel-pre-ingestion-baseline.webp) |
| SETUP-005 | Syslog solution installed; connector initially Disconnected; no last-received log shown | 2026-12-26 (capture date; exact UTC time not shown) | [E01-11](../evidence/phase-01/11-syslog-solution-connector.webp) |
| SETUP-006 | DCR configuration validation passed; Arc VM and Linux Syslog selected. At this capture, deployment was not yet shown; later verified by SETUP-009. Facility/severity remains unverified. | 2026-12-26 (capture date; exact UTC time not shown) | [E01-12](../evidence/phase-01/12-dcr-review-validation.webp) |
| SETUP-007 | Forwarder download completed; `python` command not found. At this capture, script execution failed; later remediated in SETUP-008. | 2026-12-26 (terminal download at 11:41:40; time zone not shown) | [E01-13](../evidence/phase-01/13-forwarder-python-command-error.webp) |
| SETUP-008 | Python 3.12.3 verified; forwarder installer reported successful configuration, Rsyslog restart, and installation. | 2026-12-26 (capture date; exact UTC time not shown) | [E01-14](../evidence/phase-01/14-forwarder-python3-remediation.webp) |
| SETUP-009 | Deployed Linux Syslog DCR associated with Arc machine and correct Log Analytics destination; one associated resource. | 2026-12-26 (capture date; exact UTC time not shown) | [E01-15](../evidence/phase-01/15-dcr-association-destination.webp), [E01-17](../evidence/phase-01/17-dcr-deployed-inventory.webp) |
| SETUP-010 | Machine Activity log shows successful Arc extension install/update and DCR association-related operations; exact extension state pending. | 2026-12-26 (capture date; relative timestamps shown) | [E01-16](../evidence/phase-01/16-arc-activity-log-dcr-extension.webp) |

## End-to-end tests

| Test | Expected result | Actual result | UTC timestamp | Evidence |
| --- | --- | --- | --- | --- |
| PIPELINE-001 | Marker ingested in Syslog | Pending | — | E03 |
| AUTH-NEG-001 | Three ingested failures; no detection for this test | Pending | — | E06 |
| AUTH-POS-001 | At least five matching records; scheduled rule fires | Pending | — | E06–E07 |
| PRIV-NEG-001 | Review event ingested, no grant alert | Pending | — | E09 |
| PRIV-POS-001 | Grant event ingested; NRT rule fires | Pending | — | E08–E09 |
| CASE-001 | Auth incident investigated, documented and closed | Pending | — | E10 |
| CASE-002 | Privileged access incident investigated, documented and closed | Pending | — | E11 |
| AUTO-001 | Fresh lab incident receives scoped automation action | Pending | — | E12–E13 |
| COST-001 | Usage reviewed; unnecessary collection stopped | Pending | — | E14 |

## Test execution notes (duplicate for each run)

- Test ID and rule version:
- UTC source time:
- UTC ingestion time (if observable):
- UTC alert / incident time:
- Expected:
- Observed (actual count / entity / disposition):
- Pass / fail / blocked:
- Evidence path:
- Limitations, false positives, duplicates, or adjustments:
