# Technical limitations and open verification items

This register separates observed results from interpretations and remaining work. The laboratory was technically validated on 27 December 2026; the portfolio review is not a new execution of the lab.

| Scope | Observed result / limitation | Interpretation or follow-up |
| --- | --- | --- |
| Telemetry | Single personally owned Ubuntu VM, synthetic SOC_LAB markers and some routine auth records | No enterprise-scale coverage or uptime/ingestion guarantee. Verify listener scope before resuming; see [environment](phase-01-environment-setup.md). |
| Detection | Scheduled threshold and NRT grant marker logic matched controlled tests | Not production-ready; does not demonstrate real brute force or privilege escalation. |
| Invalid test | AUTH-NEG-001 reused ID, grouping six events | Not a valid negative control. Fresh AUTH-NEG-002 corrected it; see [scheduled report](phase-02-scheduled-detection.md). |
| Overlap | Six positive events produced two distinct Medium alerts and linked incidents | Overlapping reported windows explain duplication; do not claim suppression or single alert. The positive incidents were New at capture. |
| Health telemetry | Delayed health records later returned successful covering windows | Reported windows do not prove precisely which source records were available at processing time; not a universal delay or SLA. |
| Identity and RBAC | Defender visibility recovered after scoped custom role changes and renewed session | Cause not isolated; broad existing privileges retained; effective least privilege not independently verified. See [RBAC investigation](defender-unified-rbac-troubleshooting.md). |
| SOAR | Tag and Logic App ran on an incident-created trigger; comment row labeled Manual | Separate health/activity evidence supports automation; no auto-containment/remediation. Recovered run-history capture corroborates the visible prefix, but full-ID equality is not established. Tag rule creation showed expiry on 28 Dec 2026; verify before reuse. |
| Cost | $5 budget and notification thresholds configured; evaluated spend $0.00 at capture | Delivery not tested; consolidated actual cost unavailable; neither budget nor power-off guarantees zero Azure charges. |
| Pause | Initial and recovered final 16.42-min results show zero events/arrivals | Final expanded screenshot recovered 1 Jan 2027. Only scoped VM Syslog pause, not permanent cessation of all collection. |
| Evidence | Five previously unavailable source captures recovered and reviewed; run-history ID clipped | Do not claim full run-ID equality; document any future missing artifacts and recover only authentic originals. |
| Reproducibility | Query files reflect recorded lab logic; timestamps and redacted identifiers may require adjustment | Documentation review does not re-execute queries or deploy Azure resources. Workflow documented rather than exported as a deployable template. |

[Full troubleshooting register](troubleshooting.md) · [Evidence integrity](evidence-integrity.md) · [Acceptance checklist](publication-checklist.md)
