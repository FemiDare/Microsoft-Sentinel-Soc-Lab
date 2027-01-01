# Evidence register

This register preserves the original source evidence, review status and chronology. Start with the [selected evidence gallery](selected-evidence.md); the [CSV register](evidence-register.csv) and [SHA-256 manifest](SHA256SUMS.txt) provide file-level verification. Missing artifacts remain explicitly documented. Do not fabricate evidence.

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

| E02-64 | [Defender Advanced Hunting Syslog semantic error; failed query is not an ingestion test](phase-02/64-defender-syslog-semantic-error.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-65 | [Azure Log Analytics preflight: 115 host events, 19 SOC_LAB events, zero existing AUTH-POS-001 records in 7 days](phase-02/65-auth-pos-001-preflight-baseline.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-66 | [Enabled Medium scheduled rule overview; rule GUID masked](phase-02/66-scheduled-rule-enabled-overview.webp) | Reviewed / opaque identifier mask; metadata stripped |
| E02-67 | [Saved editor: ten-minute lookback, SOC_LAB and failed_auth filters; partial query](phase-02/67-saved-query-filters.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-68 | [Saved grouping by Computer, AccountName, SourceIP, TestId and FailedAttempts >= 5](phase-02/68-saved-query-grouping-threshold.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-69 | [Saved scheduling: every 5 minutes, 10-minute lookback, automatic start](phase-02/69-saved-query-schedule.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-70 | [Saved alert threshold > 0 and alert per returned result](phase-02/70-saved-alert-threshold-grouping.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-71 | [Incident creation enabled; grouping toggle lower portion clipped](phase-02/71-saved-incident-creation.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-72 | [Account, IP and Host entity mappings](phase-02/72-saved-entity-mapping.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-73 | [Custom details TestID and FailedAttempts](phase-02/73-saved-custom-details.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-74 | [Enabled rule inventory, Credential Access and T1110](phase-02/74-saved-rule-inventory-t1110.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-75 | [Controlled source generation: UTC time and six logger invocations](phase-02/75-auth-pos-001-source-generation.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-76 | [Local journal: six attempt values 1–6](phase-02/76-auth-pos-001-source-journal.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-77 | [Cloud count and attempt-extraction query only](phase-02/77-auth-pos-001-cloud-query.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-78 | [Cloud result: six rows, distinct attempts 1–6](phase-02/78-auth-pos-001-cloud-count.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-79 | [Expanded cloud result with precise FirstSeen and LastSeen UTC](phase-02/79-auth-pos-001-cloud-utc-detail.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-80 | [SecurityAlert inventory query only; prior results remain in grid](phase-02/80-auth-pos-001-alert-inventory-query.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-81 | [First Medium AUTH-POS-001 alert, timestamps and custom test reference](phase-02/81-auth-pos-001-first-alert.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-82 | [Initial alert-to-incident inner join query only](phase-02/82-auth-pos-001-first-incident-query.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-83 | [Sentinel IncidentNumber 2: Medium, New; creation timestamp](phase-02/83-auth-pos-001-first-incident.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-84 | [Entity/custom-details parsing query only](phase-02/84-auth-pos-001-entity-detail-query.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-85 | [Two triplets of mapped account/IP/host rows; both custom detail arrays; subscription URL masked](phase-02/85-auth-pos-001-entity-detail-results.webp) | Reviewed / opaque identifier mask; metadata stripped |
| E02-86 | [Alert deduplication query by SystemAlertId only](phase-02/86-auth-pos-001-alert-dedup-query.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-87 | [Two distinct alert groups, one record per ID, three entities per group](phase-02/87-auth-pos-001-distinct-alert-results.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-88 | [First alert expanded: exact timestamp, one record, three entities](phase-02/88-auth-pos-001-first-alert-expanded.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-89 | [Both alert-to-incident left-outer join query only](phase-02/89-auth-pos-001-alert-incident-link-query.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-90 | [Two alert IDs linked to distinct Sentinel IncidentNumbers 2 and 3; both Medium/New](phase-02/90-auth-pos-001-alert-incident-links.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-91 | [Second alert time and incident link expanded](phase-02/91-auth-pos-001-second-incident-expanded.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-92 | [SentinelHealth coverage query only; prior results remain in grid](phase-02/92-auth-pos-001-health-window-query.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-93 | [Initial coverage query no matching records in specified range](phase-02/93-auth-pos-001-health-no-match-initial.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-94 | [Broader SentinelHealth query only](phase-02/94-auth-pos-001-broader-health-query.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-95 | [Eight visible successful older runs; zero results/alerts; latest window predates test](phase-02/95-auth-pos-001-broader-health-results.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-96 | [Coverage query rerun; subscription/resource URL masked](phase-02/96-auth-pos-001-health-window-rerun.webp) | Reviewed / opaque identifier mask; metadata stripped |
| E02-97 | [First expanded successful covering window: one result, one alert; partial subscription URL masked](phase-02/97-auth-pos-001-first-health-window-success.webp) | Reviewed / opaque identifier mask; metadata stripped |
| E02-98 | [Second expanded successful covering window: one result, one alert](phase-02/98-auth-pos-001-second-health-window-success.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |

| E02-99 | [Saved KQL upper section: filters, all extraction fields and nonempty checks, aggregation and threshold](phase-02/99-saved-scheduled-query-upper.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-100 | [Saved rule name and description; rule identifier masked](phase-02/100-saved-scheduled-rule-identity.webp) | Reviewed / opaque identifier/hover mask; metadata stripped |
| E02-101 | [Saved KQL lower section: aggregation, >=5 threshold, LastSeen and complete projection](phase-02/101-saved-scheduled-query-projection.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-102 | [Rule identity/workspace query using placeholder (query reference only)](phase-02/102-scheduled-rule-identity-query-template.webp) | Reviewed / no sensitive identifiers observed; metadata stripped |
| E02-103 | [WorkspaceMatch=true; RuleIdMatch=false with placeholder; 61 matching records all Success; subscription URL masked](phase-02/103-scheduled-rule-workspace-placeholder-result.webp) | Reviewed / opaque identifier/hover mask; metadata stripped |
| E02-104 | [Corrected query with expected saved rule ID; identifier and incidental hover strip masked (query only)](phase-02/104-scheduled-rule-identity-query-corrected.webp) | Reviewed / opaque identifier/hover mask; metadata stripped |
| E02-105 | [Corrected result: WorkspaceMatch=true, RuleIdMatch=true, 61/61 health records Success; rule ID masked](phase-02/105-scheduled-rule-identity-workspace-verified.webp) | Reviewed / opaque identifier/hover mask; metadata stripped |

See [Phase 2 KQL baseline](../docs/phase-02-kql-baseline.md) for the observed query, results and limits. The Phase 1 register retains 24 screenshots; Phase 2 contains 105 selected screenshots, for 129 selected screenshots before Phase 3. See [complete rule query and identity verification](../docs/phase-02-scheduled-detection.md#e02-99-through-e02-105--complete-saved-query-exact-rule-identity-and-workspace-verification) for E02-99–105. See [controlled positive detection validation](../docs/auth-pos-001-positive-detection-validation.md) for E02-64–98. See [scheduled rule creation and testing](../docs/phase-02-scheduled-detection.md) for rule creation, saved threshold, repeated-test and clean retest evidence, the first scheduled alert and incident, and [completed Incident 8 investigation and closure](../cases/incident-008-repeated-failed-authentication.md).


## Phase 3 — NRT detection and CASE-002

88 approved source screenshots (E03-01 through E03-88) were individually reviewed; 37 contain irreversible opaque masks for personal identities, private identifiers, diagnostic IDs or incidental account details. No screenshot was recreated. Private ICC/metadata container chunks were removed; unmasked VP8 image payloads were preserved, and masked copies were checked against their source plus mask. Synthetic lab aliases, test IDs, relevant UTC times, results and local incident numbers are retained. The register now contains 217 screenshots: 24 Phase 1, 105 Phase 2 and 88 Phase 3. These are scoped records, not proof of continuous availability or production activity.

| ID | Evidence | Status |
| --- | --- | --- |
| E03-01 | [Seven-day freshness baseline query](phase-03/E03-01-baseline-query.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-02 | [191 host events, 25 lab markers, zero existing IDs](phase-03/E03-02-baseline-result.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-03 | [Create NRT rule](phase-03/E03-03-nrt-create.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-04 | [General rule configuration](phase-03/E03-04-general.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-05 | [High severity, Persistence / T1098 mapping](phase-03/E03-05-mitre-severity.webp) | Reviewed / opaque mask; metadata stripped |
| E03-06 | [NRT KQL logic](phase-03/E03-06-rule-query.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-07 | [Host and Account entity mappings](phase-03/E03-07-entity-mapping.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-08 | [TestID and GrantedRole custom details](phase-03/E03-08-custom-details.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-09 | [Per-event alert settings, suppression off](phase-03/E03-09-alert-settings.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-10 | [Incident creation enabled / grouping disabled](phase-03/E03-10-incident-settings.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-11 | [No automation configured](phase-03/E03-11-automation-none.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-12 | [Wizard validation](phase-03/E03-12-validation.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-13 | [Two enabled analytics rules](phase-03/E03-13-rule-inventory.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-14 | [Negative local journal event](phase-03/E03-14-negative-local.webp) | Reviewed / opaque mask; metadata stripped |
| E03-15 | [Editor selection error; no query run](phase-03/E03-15-negative-query-ui.webp) | Reviewed / opaque mask; metadata stripped |
| E03-16 | [One negative cloud record and approximate ingestion](phase-03/E03-16-negative-ingested.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-17 | [Pre-positive raw alert inventory query](phase-03/E03-17-negative-alert-query.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-18 | [Zero matching-rule alerts](phase-03/E03-18-negative-alert-result.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-19 | [Positive local journal event](phase-03/E03-19-positive-local.webp) | Reviewed / opaque mask; metadata stripped |
| E03-20 | [Positive cloud query](phase-03/E03-20-cloud-test-query.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-21 | [One positive cloud record and approximate ingestion](phase-03/E03-21-cloud-test-result.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-22 | [Distinct alert inventory query](phase-03/E03-22-distinct-alert-query.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-23 | [Distinct counts: total 1, negative 0, positive 1](phase-03/E03-23-distinct-alert-result.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-24 | [Alert details query](phase-03/E03-24-alert-details-query.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-25 | [High alert, expected custom details, two entities](phase-03/E03-25-alert-details-result.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-26 | [Expanded entity query](phase-03/E03-26-entity-query.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-27 | [Account and Host results](phase-03/E03-27-entity-result.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-28 | [Expanded entity details](phase-03/E03-28-entity-expanded.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-29 | [Alert-to-incident join query](phase-03/E03-29-incident-link-query.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-30 | [Linked High New Sentinel incident #4](phase-03/E03-30-incident-link-result.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-31 | [Primary workspace selection](phase-03/E03-31-scope-selection.webp) | Reviewed / opaque mask; metadata stripped |
| E03-32 | [NRT and scheduled rule types in selected workspace](phase-03/E03-32-scope-rule-type.webp) | Reviewed / opaque mask; metadata stripped |
| E03-33 | [Saved NRT query](phase-03/E03-33-saved-rule.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-34 | [Saved rule identity (masked)](phase-03/E03-34-rule-id.webp) | Reviewed / opaque mask; metadata stripped |
| E03-35 | [Initial exact-rule health query](phase-03/E03-35-health-initial-query.webp) | Reviewed / opaque mask; metadata stripped |
| E03-36 | [No initial matching health records](phase-03/E03-36-health-initial-empty.webp) | Reviewed / opaque mask; metadata stripped |
| E03-37 | [Broader health inventory query](phase-03/E03-37-broad-health-query.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-38 | [Scheduled health records only at initial check](phase-03/E03-38-broad-health-result.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-39 | [Empty Defender incident queue](phase-03/E03-39-defender-incidents-empty.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-40 | [Empty Defender alert queue](phase-03/E03-40-defender-alerts-empty.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-41 | [Four latest Sentinel / XDR incident ID mappings](phase-03/E03-41-incident-inventory.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-42 | [Connected Primary workspace](phase-03/E03-42-workspace-connected.webp) | Reviewed / opaque mask; metadata stripped |
| E03-43 | [Azure IAM inherited roles and zero denies](phase-03/E03-43-azure-iam.webp) | Reviewed / opaque mask; metadata stripped |
| E03-44 | [Provider incident link query](phase-03/E03-44-incident-provider-query.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-45 | [Azure incident details](phase-03/E03-45-azure-incident.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-46 | [Explicit Defender access denial](phase-03/E03-46-xdr-access-denied.webp) | Reviewed / opaque mask; metadata stripped |
| E03-47 | [Direct Entra directory role](phase-03/E03-47-entra-role.webp) | Reviewed / opaque mask; metadata stripped |
| E03-48 | [Entra Member user type](phase-03/E03-48-entra-member.webp) | Reviewed / opaque mask; metadata stripped |
| E03-49 | [Entra Member account details (masked)](phase-03/E03-49-entra-user-details.webp) | Reviewed / opaque mask; metadata stripped |
| E03-50 | [Unified RBAC workspace active](phase-03/E03-50-urbac-active.webp) | Reviewed / opaque mask; metadata stripped |
| E03-51 | [Custom responder role review](phase-03/E03-51-role-review.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-52 | [Permission and assignment review](phase-03/E03-52-role-review-assignment.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-53 | [Initial assignment: all available data sources](phase-03/E03-53-assignment-initial.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-54 | [Permission groups](phase-03/E03-54-permission-groups.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-55 | [Role name and description](phase-03/E03-55-role-basics.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-56 | [Security data read, Alerts manage, Response manage](phase-03/E03-56-permissions-selected.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-57 | [Role creation success](phase-03/E03-57-role-created.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-58 | [Collection and source scope refinement](phase-03/E03-58-assignment-collection.webp) | Reviewed / opaque mask; metadata stripped |
| E03-59 | [Assignment updated with unrelated sources](phase-03/E03-59-assignment-updated.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-60 | [Assignment updated after removing unrelated sources](phase-03/E03-60-assignment-sources-removed.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-61 | [AADSTS900561 sign-in error (diagnostic IDs masked)](phase-03/E03-61-sign-in-error.webp) | Reviewed / opaque mask; metadata stripped |
| E03-62 | [Recovered incident queue](phase-03/E03-62-recovered-incidents.webp) | Reviewed / opaque mask; metadata stripped |
| E03-63 | [High alert details, initial manage disabled](phase-03/E03-63-alert-details.webp) | Reviewed / opaque mask; metadata stripped |
| E03-64 | [Alert-to-rule link and alert details](phase-03/E03-64-alert-rule-link.webp) | Reviewed / opaque mask; metadata stripped |
| E03-65 | [Incident #11 graph: host and account](phase-03/E03-65-incident-graph.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-66 | [Filtered alert queue: one visible New alert](phase-03/E03-66-alert-queue.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-67 | [Incident alert list](phase-03/E03-67-incident-alerts.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-68 | [Automatic alert correlation](phase-03/E03-68-automatic-correlation.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-69 | [Custom role inventory, Microsoft Sentinel source](phase-03/E03-69-responder-role-inventory.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-70 | [Ownership selection before save](phase-03/E03-70-assign-incident.webp) | Reviewed / opaque mask; metadata stripped |
| E03-71 | [Persisted incident ownership](phase-03/E03-71-ownership-persisted.webp) | Reviewed / opaque mask; metadata stripped |
| E03-72 | [Saved alert-level triage comment (partially visible)](phase-03/E03-72-alert-triage-comment.webp) | Reviewed / opaque mask; metadata stripped |
| E03-73 | [Completed manual ownership audit](phase-03/E03-73-ownership-audit.webp) | Reviewed / opaque mask; metadata stripped |
| E03-74 | [Incident conclusion draft](phase-03/E03-74-conclusion-draft.webp) | Reviewed / opaque mask; metadata stripped |
| E03-75 | [Security testing classification selection](phase-03/E03-75-classification.webp) | Reviewed / opaque mask; metadata stripped |
| E03-76 | [Resolved selected; Benign Positive persisted](phase-03/E03-76-resolve-selection.webp) | Reviewed / opaque mask; metadata stripped |
| E03-77 | [High Resolved Benign Positive persisted](phase-03/E03-77-resolution-persisted.webp) | Reviewed / opaque mask; metadata stripped |
| E03-78 | [Associated alert Resolved](phase-03/E03-78-alert-resolved.webp) | Reviewed / opaque mask; metadata stripped |
| E03-79 | [Six refreshed incident activity entries](phase-03/E03-79-closure-audit.webp) | Reviewed / opaque mask; metadata stripped |
| E03-80 | [Independent Sentinel closure query](phase-03/E03-80-closure-query.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-81 | [Closed / BenignPositive / SuspiciousButExpected](phase-03/E03-81-closure-result.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-82 | [Exact-rule health verification query](phase-03/E03-82-health-retest-query.webp) | Reviewed / opaque mask; metadata stripped |
| E03-83 | [36 Success, 0 Failure; both identity matches true](phase-03/E03-83-health-retest-result.webp) | Reviewed / opaque mask; metadata stripped |
| E03-84 | [Window correlation query, first portion](phase-03/E03-84-window-query-part1.webp) | Reviewed / opaque mask; metadata stripped |
| E03-85 | [Window correlation query, second portion](phase-03/E03-85-window-query-part2.webp) | Reviewed / no visible sensitive values; metadata stripped |
| E03-86 | [Negative covering window, 0 results / 0 alerts](phase-03/E03-86-negative-window.webp) | Reviewed / opaque mask; metadata stripped |
| E03-87 | [Positive covering window, 1 result / 1 alert](phase-03/E03-87-positive-window.webp) | Reviewed / opaque mask; metadata stripped |
| E03-88 | [Combined successful window outcomes](phase-03/E03-88-combined-windows.webp) | Reviewed / opaque mask; metadata stripped |

See [NRT detection and runtime validation](../docs/phase-03-nrt-detection.md), [Defender unified RBAC troubleshooting](../docs/defender-unified-rbac-troubleshooting.md), and [CASE-002 investigation and closure](../cases/incident-011-privileged-access-grant.md).


## Phase 4 — SOAR (curated final review set)

| ID | Artifact | Review preparation |
| --- | --- | --- |
| E04-R01 | [Tag rule incident-created trigger and scope](phase-04/E04-R01-tag-trigger.webp) | Selected; metadata stripped |
| E04-R02 | [Tag rule action and order 1 (creation view)](phase-04/E04-R02-tag-action.webp) | Selected; metadata stripped |
| E04-R03 | [Playbook rule incident-created trigger and scope](phase-04/E04-R03-playbook-trigger.webp) | Selected; metadata stripped |
| E04-R04 | [Playbook action and order 2](phase-04/E04-R04-playbook-action.webp) | Selected; opaque mask; metadata stripped |
| E04-R05 | [Both automation rules in enabled inventory](phase-04/E04-R05-rule-inventory.webp) | Selected; metadata stripped |
| E04-R06 | [Unique test marker preflight: zero results](phase-04/E04-R06-preflight-zero.webp) | Selected; metadata stripped |
| E04-R07 | [Matching synthetic Syslog event and ingestion time](phase-04/E04-R07-syslog-marker.webp) | Selected; metadata stripped |
| E04-R08 | [High alert and unique test ID custom details](phase-04/E04-R08-alert-details.webp) | Selected; opaque mask; metadata stripped |
| E04-R09 | [Exact alert join to incident 6 / 13 with expected tag](phase-04/E04-R09-incident-link.webp) | Selected; metadata stripped |
| E04-R10 | [Defender incident graph showing lab entities](phase-04/E04-R10-incident-graph.webp) | Selected; metadata stripped |
| E04-R11 | [Triage comment attributed to the playbook](phase-04/E04-R11-triage-comment.webp) | Selected; metadata stripped |
| E04-R12 | [Successful Logic App trigger and comment action](phase-04/E04-R12-logic-app-run.webp) | Selected; metadata stripped |
| E04-R13 | [Playbook rule health: successful action](phase-04/E04-R13-playbook-health.webp) | Selected; opaque mask; metadata stripped |
| E04-R14 | [Tag rule health: successful action](phase-04/E04-R14-tag-health.webp) | Selected; metadata stripped |
| E04-R15 | [Defender activity details: completed automated rule](phase-04/E04-R15-automation-activity.webp) | Selected; metadata stripped |
| E04-R16 | [Independent final incident state and closure](phase-04/E04-R16-final-closure.webp) | Selected; metadata stripped |
| E04-R17 | [Recovered Logic App run-history capture: Succeeded, 4.97 seconds](phase-04/E04-R17-logic-app-run-history.webp) | Original recovered 1 Jan 2027; tenant domain, workflow ID, run identifier masked; visible run-ID prefix privately compared, full value clipped; metadata stripped |

## Phase 5 — Cost governance and telemetry pause

| ID | Artifact | Review preparation |
| --- | --- | --- |
| E05-01 | [DCR inventory](phase-05/E05-01-dcr-inventory.webp) | Selected; opaque mask; metadata stripped |
| E05-02 | [Linux Syslog source and workspace destination](phase-05/E05-02-dcr-source.webp) | Selected; metadata stripped |
| E05-03 | [AUTH and AUTHPRIV configured at INFO](phase-05/E05-03-saved-facilities.webp) | Selected; metadata stripped |
| E05-04 | [Other visible facilities configured at None](phase-05/E05-04-other-facilities.webp) | Selected; metadata stripped |
| E05-05 | [DCR destination workspace and region](phase-05/E05-05-dcr-destination.webp) | Selected; metadata stripped |
| E05-10 | [Budget thresholds 50%, 80%, 100%](phase-05/E05-10-budget-thresholds.webp) | Selected; metadata stripped |
| E05-11 | [Saved monthly budget $5 and evaluated spend](phase-05/E05-11-budget-saved.webp) | Selected; metadata stripped |
| E05-11b | [Saved budget alert configuration](phase-05/E05-11b-saved-alerts.webp) | Selected; opaque mask; metadata stripped |
| E05-09 | [Cost analysis and monthly budget display](phase-05/E05-09-cost-analysis.webp) | Selected; metadata stripped |
| E05-12 | [Five latest UbuntuVM records before shutdown](phase-05/E05-12-telemetry-baseline.webp) | Selected; metadata stripped |
| E05-13 | [UbuntuVM Powered Off](phase-05/E05-13-vm-off.webp) | Selected; metadata stripped |
| E05-14 | [Host UTC checkpoint after shutdown](phase-05/E05-14-utc-checkpoint.webp) | Selected; metadata stripped |
| E05-15 | [Initial check: zero events and arrivals after checkpoint](phase-05/E05-15-initial-stop-result.webp) | Selected; metadata stripped |
| E05-16a | [Final observation query including verification time](phase-05/E05-16a-final-stop-query.webp) | Selected; metadata stripped |
| E05-16b | [Final expanded observation result: 16.42 minutes, zero events/arrivals](phase-05/E05-16b-final-stop-result.webp) | Original recovered 1 Jan 2027; verified exact recorded result; metadata stripped |
| E05-08 | [DCR resource association view](phase-05/E05-08-dcr-resource-association.webp) | Original recovered 1 Jan 2027; subscription label masked; metadata stripped |
| E05-07 | [Workspace usage chart](phase-05/E05-07-workspace-usage.webp) | Original recovered 1 Jan 2027; metadata stripped |
| E05-06 | [Initial cost review](phase-05/E05-06-initial-cost-review.webp) | Original recovered 1 Jan 2027; actual cost unavailable, budget not yet configured; metadata stripped |

The evidence is a curated selection, not every source image. On 1 January 2027 the five previously untransferred supporting source captures listed above were recovered and reviewed; the run-history ID is clipped in the original, so only the visible prefix could be independently compared. Opaque masks were applied where indicated; metadata was removed. See [SOAR validation](../docs/phase-04-soar-validation.md) and [cost governance](../docs/phase-05-cost-governance.md).

## Historical suggested file names (planning only)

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
- Update the validation log with the actual observation and relative evidence path. Review all future public changes against the [public-release policy](../docs/public-release-policy.md).
