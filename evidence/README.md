# Evidence collection

Add your own sanitized evidence here after executing each step. Do not create fake screenshots or fill in results before testing.

## Phase 1 — accepted evidence

Five evidence batches contain twenty-four selected, reviewed screenshots. Sensitive account details and unnecessary IP addresses were masked on applicable captures. The earlier excluded screenshots are not part of this register. These are source screenshots with opaque masks only, not AI-recreated images.

| ID | Evidence | Status |
| --- | --- | --- |
| E01-01 | [Resource group configuration](phase-01/01-resource-group-configuration.webp) | Reviewed / sanitized |
| E01-02 | [Azure Arc onboarding settings](phase-01/02-arc-connectivity-configuration.webp) | Reviewed / sanitized |
| E01-03 | [Azure Arc onboarding result](phase-01/03-arc-onboarding-success.webp) | Reviewed / sanitized |
| E01-04 | [Linux endpoint and Arc resource context](phase-01/04-linux-system-information.webp) | Reviewed / sanitized |
| E01-05 | [Connected Machine Agent verification](phase-01/05-arc-connected-status.webp) | Reviewed / sanitized |
| E01-06 | [Azure Monitor Agent service check](phase-01/06-azure-monitor-agent-service.webp) | Reviewed / sanitized |
| E01-07 | [Log Analytics workspace configuration](phase-01/07-workspace-validation.webp) | Reviewed / sanitized |
| E01-08 | [Microsoft Sentinel activation](phase-01/08-sentinel-activation.webp) | Reviewed / sanitized |
| E01-09 | [Initial Sentinel overview](phase-01/09-sentinel-pre-ingestion-baseline.webp) | Reviewed / sanitized |
| E01-10 | [Final resource inventory](phase-01/10-resource-inventory.webp) | Reviewed / sanitized |
| E01-11 | [Syslog solution and connector](phase-01/11-syslog-solution-connector.webp) | Reviewed / no sensitive details observed |
| E01-12 | [DCR review and validation](phase-01/12-dcr-review-validation.webp) | Reviewed / sanitized |
| E01-13 | [Forwarder Python command error](phase-01/13-forwarder-python-command-error.webp) | Reviewed / sanitized |
| E01-14 | [Successful Python 3 remediation](phase-01/14-forwarder-python3-remediation.webp) | Reviewed / no sensitive details observed |
| E01-15 | [DCR association and workspace destination](phase-01/15-dcr-association-destination.webp) | Reviewed / sanitized |
| E01-16 | [Scoped Arc activity log](phase-01/16-arc-activity-log-dcr-extension.webp) | Reviewed / sanitized |
| E01-17 | [Deployed DCR inventory](phase-01/17-dcr-deployed-inventory.webp) | Reviewed / sanitized |
| E01-18 | [DCR destination detail](phase-01/18-dcr-workspace-destination.webp) | Reviewed / no sensitive details observed |
| E01-19 | [Initial Syslog facility selections](phase-01/19-syslog-facilities-before.webp) | Reviewed / no sensitive details observed |
| E01-20 | [Focused authentication facility selections](phase-01/20-syslog-auth-facilities-configured.webp) | Reviewed / no sensitive details observed |
| E01-21 | [AMA extension provisioning](phase-01/21-ama-extension-succeeded.webp) | Reviewed / sanitized |
| E01-22 | [PIPELINE-001 local source event](phase-01/22-pipeline-001-local-event.webp) | Reviewed / no sensitive details observed |
| E01-23 | [PIPELINE-001 Advanced Hunting query result](phase-01/23-pipeline-001-advanced-hunting-result.webp) | Reviewed / earlier workspace scope discrepancy noted; see E01-24 |
| E01-24 | [PIPELINE-001 pass in intended workspace](phase-01/24-pipeline-001-intended-workspace-pass.webp) | Reviewed / no sensitive details observed; expanded result verifies full marker |

See [Phase 1 environment setup](../docs/phase-01-environment-setup.md) for the implementation narrative, actual observations, and remaining checks.

## Phase 2 — accepted evidence

| ID | Evidence | Status |
| --- | --- | --- |
| E02-01 | [Initial KQL facility/severity baseline](phase-02/01-kql-baseline-facility-severity.webp) | Reviewed / no sensitive details observed; 11 events in two groups |
| E02-02 | [Individual authpriv record inspection](phase-02/02-kql-authpriv-event-inspection.webp) | Reviewed / no sensitive identifiers observed; expanded CRON session event |
| E02-03 | [AUTH-PRE-001 source generation and journal](phase-02/03-auth-pre-001-source-journal.webp) | Reviewed / lab aliases and documentation IP only; attempts 1–3 |
| E02-04 | [AUTH-PRE-001 cloud count](phase-02/04-auth-pre-001-cloud-count.webp) | Reviewed / three matches in intended selected workspace |
| E02-05 | [AUTH-PRE-001 expanded cloud record](phase-02/05-auth-pre-001-cloud-expanded.webp) | Reviewed / synthetic payload fields partially visible; attempt number truncated |
| E02-06 | [AUTH-PRE-001 entity extraction query](phase-02/06-auth-pre-001-entity-extraction-query.webp) | Reviewed / grouped host, account, IP, test ID and count visible |
| E02-07 | [AUTH-PRE-001 distinct attempt values and timestamps](phase-02/07-auth-pre-001-distinct-attempts.webp) | Reviewed / count three, attempt set [1,2,3], FirstSeen/LastSeen visible |
| E02-08 | [MITRE tactic/technique and severity](phase-02/08-scheduled-mitre-severity.webp) | Reviewed / Credential Access T1110, Medium, Enabled in wizard |
| E02-09 | [Scheduled query editor](phase-02/09-scheduled-query-editor.webp) | Reviewed / partial query visible; final persisted query not shown |
| E02-10 | [Entity mapping](phase-02/10-scheduled-entity-mapping.webp) | Reviewed / Account, IP, Host mappings configured |
| E02-11 | [Custom alert details](phase-02/11-scheduled-custom-details.webp) | Reviewed / TestID and FailedAttempts configured |
| E02-12 | [Query scheduling](phase-02/12-scheduled-query-interval.webp) | Reviewed / 5-minute interval, 10-minute lookback, automatic start |
| E02-13 | [Alert threshold and event grouping](phase-02/13-scheduled-alert-threshold-grouping.webp) | Reviewed / threshold > 0, alert per result |
| E02-14 | [Suppression](phase-02/14-scheduled-suppression.webp) | Reviewed / off; simulation not run in capture |
| E02-15 | [Incident creation setting](phase-02/15-scheduled-incident-settings.webp) | Reviewed / enabled; correlation behavior not tested |
| E02-16 | [Review validation passed](phase-02/16-scheduled-review-validation.webp) | Reviewed / wizard validation passed, full name, enabled status |
| E02-17 | [Active rules inventory](phase-02/17-scheduled-active-inventory.webp) | Reviewed / one enabled medium rule with truncated matching name |
| E02-18 | [Saved threshold and interval](phase-02/18-scheduled-saved-threshold.webp) | Reviewed / persisted threshold >= 5, grouping and interval visible |
| E02-19 | [Initial AUTH-NEG-001 source events](phase-02/19-auth-neg-001-initial-source.webp) | Reviewed / three initial events, earlier AUTH-PRE batch visible |
| E02-20 | [Repeated AUTH-NEG-001 batches](phase-02/20-auth-neg-001-repeated-source.webp) | Reviewed / two later batches using same test ID, lab aliases and documentation IP |
| E02-21 | [AUTH-NEG-001 cloud aggregation](phase-02/21-auth-neg-001-cloud-count.webp) | Reviewed / six events, distinct attempt set [1,2,3]; not a clean negative test |
| E02-22 | [AUTH-NEG-002 source journal](phase-02/22-auth-neg-002-source.webp) | Reviewed / three clean retest events with unique test ID, lab aliases and documentation IP |
| E02-23 | [AUTH-NEG-002 cloud aggregation](phase-02/23-auth-neg-002-cloud-count.webp) | Reviewed / three events, distinct attempts [1,2,3]; observed detection outcome subsequently corroborated |
| E02-24 | [First scheduled incident and alert association](phase-02/24-scheduled-first-incident.webp) | Reviewed / one visible incident, local incident number 8, Medium |
| E02-25 | [First scheduled alert details](phase-02/25-scheduled-first-alert-details.webp) | Reviewed / unique alert ID masked; scheduled Sentinel source, host and account visible |
| E02-26 | [First scheduled alert inventory](phase-02/26-scheduled-first-alert-inventory.webp) | Reviewed / one visible Medium New alert, Credential Access |
| E02-27 | [Incident 8 attack story](phase-02/27-incident-008-attack-story.webp) | Reviewed / mapped entities, activity and creation timestamps |
| E02-28 | [Incident 8 entity types](phase-02/28-incident-008-entity-types.webp) | Reviewed / Device, IP and User counts = 1 each |
| E02-29 | [Incident 8 IP evidence](phase-02/29-incident-008-ip-evidence.webp) | Reviewed / documentation IP and Suspicious verdict, no remediation shown |
| E02-30 | [Incident 8 actual alert result](phase-02/30-incident-008-alert-query-results.webp) | Reviewed / six attempts, generation time; partial alert ID masked, TestId not visible |
| E02-31 | [Incident 8 expanded alert attribution](phase-02/31-incident-008-expanded-alert-attribution.webp) | Reviewed / AUTH-NEG-001, six attempts, first/last times and all entity values confirmed |
| E02-32 | [Incident 8 raw Syslog timeline](phase-02/32-incident-008-raw-syslog-timeline.webp) | Reviewed / twelve matching raw events; first four rows visible |
| E02-33 | [Incident 8 grouped Syslog timeline](phase-02/33-incident-008-grouped-syslog-timeline.webp) | Reviewed / independently reconciled counts 3+6+3; LastSeen clipped, first query predicates offscreen |
| E02-34 | [Selected rule health summary](phase-02/34-scheduled-rule-health-unavailable.webp) | Reviewed / enabled rule, Analytics health and audit data unavailable; successful evaluations not established |
| E02-35 | [scheduled rule runs preview delay](phase-02/35-scheduled-rule-runs-preview-delay.webp) | Reviewed / Rule run preview delay / no records initially |
| E02-36 | [scheduled rule runs success](phase-02/36-scheduled-rule-runs-success.webp) | Reviewed / Four successful system-triggered runs; five-minute spacing |
| E02-37 | [rule run detail generated query](phase-02/37-rule-run-detail-generated-query.webp) | Reviewed / Generated SentinelHealth query; masked rule and correlation IDs |
| E02-38 | [rule run detail success no alert](phase-02/38-rule-run-detail-success-no-alert.webp) | Reviewed / Selected run success and no-alert outcome; masked resource path and rule ID |
| E02-39 | [rule run detail reason and kind](phase-02/39-rule-run-detail-reason-and-kind.webp) | Reviewed / Reason and kind; masked workspace/record/rule IDs and clipped properties |
| E02-40 | [rule run detail runtime settings](phase-02/40-rule-run-detail-runtime-settings.webp) | Reviewed / Runtime configuration; masked record and rule IDs |
| E02-41 | [scheduled health history query](phase-02/41-scheduled-health-history-query.webp) | Reviewed / 48-hour health history query; 18 records |
| E02-42 | [scheduled health history results](phase-02/42-scheduled-health-history-results.webp) | Reviewed / Visible successful query windows; six rows with zero results |
| E02-43 | [scheduled health history expanded run](phase-02/43-scheduled-health-history-expanded-run.webp) | Reviewed / Expanded later run: zero results and alerts |
| E02-44 | [auth neg 002 window correlation query](phase-02/44-auth-neg-002-window-correlation-query.webp) | Reviewed / correlation query, lower lines offscreen |
| E02-45 | [auth neg 002 overlapping windows](phase-02/45-auth-neg-002-overlapping-windows.webp) | Reviewed / two successful overlapping windows and three test events |
| E02-46 | [auth neg 002 first window outcome](phase-02/46-auth-neg-002-first-window-outcome.webp) | Reviewed / first expanded window zero query results and alerts |
| E02-47 | [Second overlapping window outcome](phase-02/47-auth-neg-002-second-window-outcome.webp) | Reviewed / successful run, exact bounds, three retrospective events, zero results and alerts |
| E02-48 | [SecurityAlert inventory query](phase-02/48-security-alert-inventory-query.webp) | Reviewed / complete query while running, no identifiers projected |
| E02-49 | [SecurityAlert inventory result](phase-02/49-security-alert-inventory-result.webp) | Reviewed / one Medium AUTH-NEG-001 row; no AUTH-NEG-002 matching alert in scope |
| E02-50 | [Successful-authentication query (query reference only; prior counter visible)](phase-02/50-successful-auth-query.webp) | Reviewed / no sensitive identifiers visible; metadata stripped |
| E02-51 | [Successful-authentication results: five visible CRON-session-prefix records](phase-02/51-successful-auth-results.webp) | Reviewed / no sensitive identifiers visible; metadata stripped |
| E02-52 | [Expanded root CRON session at displayed 18:55:01](phase-02/52-expanded-cron-session.webp) | Reviewed / no sensitive identifiers visible; metadata stripped |
| E02-53 | [Follow-on query (upper lines; prior counter visible)](phase-02/53-follow-on-activity-query.webp) | Reviewed / no sensitive identifiers visible; metadata stripped |
| E02-54 | [Follow-on query results: nine matches, visible synthetic rows](phase-02/54-follow-on-activity-results.webp) | Reviewed / no sensitive identifiers visible; metadata stripped |
| E02-55 | [Expanded synthetic AUTH-NEG-001 row at displayed 18:26:07](phase-02/55-expanded-synthetic-event.webp) | Reviewed / no sensitive identifiers visible; metadata stripped |
| E02-56 | [Final reconciliation query (upper lines; prior counter visible)](phase-02/56-final-reconciliation-query.webp) | Reviewed / no sensitive identifiers visible; metadata stripped |
| E02-57 | [Final reconciliation: two groups, six and three records; no Requires Review group](phase-02/57-final-reconciliation-results.webp) | Reviewed / no sensitive identifiers visible; metadata stripped |
| E02-58 | [Incident 8 before resolution: Active, Unassigned, Unclassified, one active alert](phase-02/58-incident-pre-resolution-overview.webp) | Reviewed / no sensitive identifiers visible; metadata stripped |
| E02-59 | [Initial Manage incident form before changes](phase-02/59-incident-management-before-changes.webp) | Reviewed / no sensitive identifiers visible; metadata stripped |
| E02-60 | [Analyst selected, Resolved selected, resolution explanation entered; pre-save](phase-02/60-incident-assignment-resolution-note.webp) | Reviewed / analyst identifiers masked; metadata stripped |
| E02-61 | [Informational, expected activity - Security testing selected; pre-save](phase-02/61-incident-classification-selection.webp) | Reviewed / analyst identifiers masked; metadata stripped |
| E02-62 | [Persisted Resolved/Benign Positive incident and resolved alert; zero active alerts](phase-02/62-incident-resolved-overview.webp) | Reviewed / analyst identifiers masked; metadata stripped |
| E02-63 | [Six activity records including assignment, classification, determination, resolution comment, status change and original alert link](phase-02/63-incident-resolution-audit-history.webp) | Reviewed / analyst identifiers masked; metadata stripped |

See [Phase 2 KQL baseline](../docs/phase-02-kql-baseline.md) for the observed query, results and limits. The Phase 1 register retains 24 screenshots; Phase 2 contains 63 selected screenshots, for 87 selected screenshots in total. See [scheduled rule creation and testing](../docs/phase-02-scheduled-detection.md) for rule creation, saved threshold, repeated-test and clean retest evidence, the first scheduled alert and incident, and [completed Incident 8 investigation and closure](../cases/incident-008-repeated-failed-authentication.md).

## Suggested file names for later evidence:

| ID | Artifact |
| --- | --- |
| E01 | 01-arc-ama-status.png |
| E02 | 02-dcr-configuration.png |
| E03 | 03-syslog-ingestion.png |
| E04 | 04-kql-baseline.png |
| E05 | 05-scheduled-rule.png |
| E06 | 06-scheduled-test-results.png |
| E07 | 07-authentication-incident.png |
| E08 | 08-nrt-rule.png |
| E09 | 09-nrt-test-results.png |
| E10 | 10-auth-incident-investigation.png |
| E11 | 11-privilege-incident-investigation.png |
| E12 | 12-automation-rule.png |
| E13 | 13-automation-result.png |
| E14 | 14-cost-and-teardown.png |

Before committing:
- Mask tenant/subscription/resource IDs, email addresses, tokens, credentials, private hostnames, actual IP addresses, billing and employer details. Never collect employer data.
- Keep timestamps, relevant query logic, test IDs, results, and synthetic marker visible. Explain redactions and use stable aliases across screenshots.
- Verify synthetic IPs use documentation addresses, and that no real client or employer data is in the images.
- Prefer sanitized small screenshots and short redacted text excerpts. Do not upload raw PCAPs, full log exports, credentials, VM images or billing records.
- Update the validation log with the actual observation and relative evidence path. Only promote the repository to public after review.
