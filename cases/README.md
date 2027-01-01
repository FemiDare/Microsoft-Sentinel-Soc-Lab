# SOC case studies

Three controlled security-testing incidents were investigated using source telemetry, alert records, incident details and audit evidence. All were classified as expected activity, not compromise. Incident numbers differ between Sentinel and Defender; the paired IDs are explicit.

| Case | Sentinel / Defender | Severity | Investigation and outcome |
| --- | --- | --- | --- |
| [CASE-001 — Repeated failed authentication](incident-008-repeated-failed-authentication.md) | 1 / 8 | Medium | Reconciled reused test ID, six attempts and three mapped entities. Resolved as Benign Positive; activity history verified. |
| [CASE-002 — Simulated privileged access grant](incident-011-privileged-access-grant.md) | 4 / 11 | High | Correlated one positive and one negative test, exact alert linkage, entity fields and recovered portal access. Closed / BenignPositive / SuspiciousButExpected. |
| [CASE-003 — Automated triage](incident-013-automated-triage.md) | 6 / 13 | High | Verified source, matching alert and incident, tag, automatic playbook activity, successful Logic App action and analyst closure. Closed / BenignPositive / SuspiciousButExpected. |

Each report preserves the original investigation, observations and chronology. Two additional scheduled-positive incidents were still New at capture and are not included in the three resolved cases.

[Reusable report template](incident-report-template.md) · [Evidence gallery](../evidence/selected-evidence.md) · [KQL index](../docs/query-index.md)
