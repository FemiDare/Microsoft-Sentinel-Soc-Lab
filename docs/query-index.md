# KQL query index

Queries marked observed record the actual lab logic, except private identifiers replaced by placeholders. Relative lookbacks and captured UTC timestamps may require adjustment to reproduce a historical search. Where a file contains multiple queries, select and run one query at a time. The original observed evidence is in the validation log and phase reports. The new artifacts below were transcribed from user-provided screenshots and were not rerun by the documentation assistant.

| Use | Artifact |
| --- | --- |
| Telemetry collection | [General validation](../queries/01-telemetry-validation.kql), [PIPELINE-001](../queries/01a-pipeline-001-observed.kql) |
| Initial baseline | [Facility/severity](../queries/01b-kql-baseline-observed.kql), [authpriv inspection](../queries/01c-authpriv-inspection-observed.kql) |
| Scheduled detection | [Rule](../detections/01-repeated-failed-authentication.kql), [rule identity / workspace](../queries/05k-scheduled-rule-identity-workspace-observed.kql) |
| Negative testing | [AUTH-NEG-001](../queries/01f-auth-neg-001-observed.kql), [AUTH-NEG-002](../queries/01g-auth-neg-002-observed.kql), [health window correlation](../queries/03b-auth-neg-002-window-correlation-observed.kql) |
| Positive testing | [AUTH-POS-001 validation report and query index](auth-pos-001-positive-detection-validation.md) |
| Investigation | [Timeline](../queries/02-investigation-timeline.kql), [batch reconciliation](../queries/02b-incident-008-batch-reconciliation.kql), [follow-on check](../queries/04b-incident-008-follow-on-activity-observed.kql) |
| NRT detection | [Rule](../detections/02-privileged-access-grant.kql), [Phase 3 query index](phase-03-nrt-detection.md) |
| SOAR preflight / collection | [07a](../queries/07a-soar-syslog-observed.kql) |
| Alert custom details | [07b](../queries/07b-soar-alert-observed.kql) |
| Exact alert–incident correlation and tag | [07c](../queries/07c-soar-incident-tag-observed.kql) |
| Automation health | [07d](../queries/07d-soar-automation-health-observed.kql) |
| Closure | [07e](../queries/07e-soar-closure-observed.kql) |
| Final telemetry | [08a](../queries/08a-final-telemetry-baseline-observed.kql) |
| Post-shutdown verification | [08b](../queries/08b-post-shutdown-verification-observed.kql) |
