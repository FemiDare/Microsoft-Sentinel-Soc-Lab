# Phase 5 — Cost governance, DCR verification and safe shutdown

**Date:** 27 December 2026 · **Technical outcome:** passed observed collection-pause check.

## DCR verification

Reopened the saved `Ubuntu-VM-DCR` Linux Syslog source. Both LOG_AUTH and LOG_AUTHPRIV display LOG_INFO; the other facility rows visible in the captures display None. Not every lower facility was independently visible. Destination: `sentinel-soc-lab` Log Analytics workspace, Central India; Resources view shows UbuntuVM (Machine — Azure Arc) with one DCR and the workspace with zero direct DCR associations. Previous deployment and source telemetry corroborate the DCR path.

## Spend controls and cost review

| Control | Observed setting |
| --- | --- |
| Name | SOC-LAB-Monthly-Budget |
| Scope | Microsoft-Sentinel-RG |
| Period | Monthly reset |
| Amount | USD 5 |
| Dates | 1 Dec 2026 – 30 Nov 2027 (as configured) |
| Actual-cost alerts | 50% ($2.50), 80% ($4.00), 100% ($5.00) |
| Notification | Email recipient configured (redacted); no action group; delivery not tested |
| Evaluated spend | $0.00 at saved-budget capture |
| Cost Analysis | Actual cost unavailable; Azure Arc tile $0.00; $5 monthly budget displayed |
| Workspace pricing | Pay-as-you-go; visible billable-ingestion chart contains small Syslog and SentinelAudit bars |

The saved budget's details round the 50% display to $3 although the creation form shows 2.5. The percentage is authoritative here. Budget warnings do not impose automatic spending shutdown; no daily cap was verified. Consolidated actual charges are not established and may lag.

## Reversible pause

1. Review the latest five UbuntuVM Syslog rows and record the final source and ingestion timestamps.
2. Gracefully shut down the personal VirtualBox VM, preserving the configured Azure Arc, workspace, NRT and scheduled analytics, automation and Logic App resources.
3. Confirm VirtualBox shows Powered Off. Record a UTC checkpoint from the Windows host after shutdown.
4. Perform the following post-stop query after at least 15 minutes (the specific checkpoint is preserved in the query artifact).

| Field | Observed result |
| --- | --- |
| LatestEvent | 2026-12-27T18:05:01.221093Z |
| LatestIngestion | 2026-12-27T18:06:23.2276932Z |
| ShutdownTime | 2026-12-27T18:13:01Z |
| VerifiedAt | 2026-12-27T18:29:26.1319214Z |
| ObservationMinutes | 16.42 |
| EventsAfterStop | 0 |
| ArrivalsAfterStop | 0 |

The most recent pre-shutdown event's source-to-ingestion duration was 82.01 seconds. Initial check also showed zero events/arrivals; the final 16.42-minute check was observed in the supplied conversation screenshot. The expanded final-result image was unavailable in the initial package. The original was recovered on 1 January 2027, reviewed, stripped of metadata and added as [E05-16b](../evidence/phase-05/E05-16b-final-stop-result.webp); it corroborates the transcribed values above. The [initial cost review](../evidence/phase-05/E05-06-initial-cost-review.webp), [workspace usage chart](../evidence/phase-05/E05-07-workspace-usage.webp) and [DCR association view](../evidence/phase-05/E05-08-dcr-resource-association.webp) were also recovered. This means no additional UbuntuVM Syslog events or arrivals were observed within the scoped query period; it is neither proof of permanent cessation nor proof all Azure charges stopped. Other workspace telemetry or Azure services may continue to incur costs.

For longer idle periods, review whether to disable only the lab-specific analytics rules / automation workflows, or pause the dedicated DCR association, if appropriate; such additional changes are not claimed as performed. Restore the intended configuration before testing again.

- [Pre-shutdown baseline](../queries/08a-final-telemetry-baseline-observed.kql)
- [Post-shutdown check](../queries/08b-post-shutdown-verification-observed.kql)
- [Evidence index](../evidence/README.md)
