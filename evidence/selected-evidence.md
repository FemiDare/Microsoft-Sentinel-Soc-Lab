# Selected evidence
A focused review path through 20 authentic, sanitized lab captures. These are links to existing register entries, not duplicate files or recreated screenshots. For the entire trail see the [full evidence register](README.md), [case reports](../cases/README.md), and [integrity verification](../docs/evidence-integrity.md).

## Telemetry onboarding
Verify that source telemetry arrived in the intended workspace.

- **E01-15** — [DCR association and workspace destination](phase-01/15-dcr-association-destination.webp)
- **E01-24** — [PIPELINE-001 pass in intended workspace](phase-01/24-pipeline-001-intended-workspace-pass.webp)

## Scheduled detection
Trace the invalid negative control, corrected control, alert attribution, positive detection and verified execution health.

- **E02-21** — [AUTH-NEG-001 cloud aggregation](phase-02/21-auth-neg-001-cloud-count.webp)
- **E02-31** — [Incident 8 expanded alert attribution](phase-02/31-incident-008-expanded-alert-attribution.webp)
- **E02-47** — [Second overlapping window outcome](phase-02/47-auth-neg-002-second-window-outcome.webp)
- **E02-62** — [Persisted Resolved/Benign Positive incident and resolved alert; zero active alerts](phase-02/62-incident-resolved-overview.webp)
- **E02-78** — [Cloud result: six rows, distinct attempts 1–6](phase-02/78-auth-pos-001-cloud-count.webp)
- **E02-87** — [Two distinct alert groups, one record per ID, three entities per group](phase-02/87-auth-pos-001-distinct-alert-results.webp)
- **E02-105** — [Corrected result: WorkspaceMatch=true, RuleIdMatch=true, 61/61 health records Success; rule ID masked](phase-02/105-scheduled-rule-identity-workspace-verified.webp)

## Near-real-time detection
Follow the controlled test, incident linkage, closure and execution health.

- **E03-23** — [Distinct counts: total 1, negative 0, positive 1](phase-03/E03-23-distinct-alert-result.webp)
- **E03-30** — [Linked High New Sentinel incident #4](phase-03/E03-30-incident-link-result.webp)
- **E03-81** — [Closed / BenignPositive / SuspiciousButExpected](phase-03/E03-81-closure-result.webp)
- **E03-83** — [36 Success, 0 Failure; both identity matches true](phase-03/E03-83-health-retest-result.webp)

## SOAR
Follow the incident link, successful playbook action, automation activity and closure. The recovered run history corroborates status and duration; its full run ID is clipped.

- **E04-R09** — [Exact alert join to incident 6 / 13 with expected tag](phase-04/E04-R09-incident-link.webp)
- **E04-R12** — [Successful Logic App trigger and comment action](phase-04/E04-R12-logic-app-run.webp)
- **E04-R15** — [Defender activity details: completed automated rule](phase-04/E04-R15-automation-activity.webp)
- **E04-R16** — [Independent final incident state and closure](phase-04/E04-R16-final-closure.webp)
- **E04-R17** — [Recovered Logic App run-history capture: Succeeded, 4.97 seconds](phase-04/E04-R17-logic-app-run-history.webp)

## Cost governance
Verify the saved budget and scoped post-stop telemetry result.

- **E05-11** — [Saved monthly budget $5 and evaluated spend](phase-05/E05-11-budget-saved.webp)
- **E05-16b** — [Final expanded observation result: 16.42 minutes, zero events/arrivals](phase-05/E05-16b-final-stop-result.webp)

