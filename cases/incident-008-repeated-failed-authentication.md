# CASE-001 — Repeated failed authentication

## Case at a glance

| Field | Result |
| --- | --- |
| Incident | Sentinel #1 / Defender #8 |
| Configured severity | Medium |
| Disposition | Expected authorized security testing; resolved / Benign Positive |

Reused AUTH-NEG-001 marker produced six aggregated failed-authentication records and a valid threshold match; no real password guesses occurred. Reconciled source/cloud batches, mapped account/host/IP, checked follow-on activity, and verified resolved Benign Positive classification.

**Key evidence:** [Alert attribution](../evidence/phase-02/31-incident-008-expanded-alert-attribution.webp) · [Closure](../evidence/phase-02/62-incident-resolved-overview.webp) · [Audit history](../evidence/phase-02/63-incident-resolution-audit-history.webp)

**Analyst lesson:** Use unique markers for tests; reconcile source and cloud counts before interpreting alerts.

## Detailed investigation record

**Status:** Resolved — Benign Positive (authorized security testing); associated alert resolved; activity history verified on 27 December 2026.  
**Scope:** Personally owned Microsoft Sentinel lab; all supplied authentication records were simulated with logger, not actual password guesses.

## Executive summary

- Incident ID: 8 (local lab case number).
- Analytics rule: LAB - Repeated Failed Authentication.
- Event date: 26 December 2026; investigation and resolution verified 27 December 2026; displayed time zone not established.
- Severity: Medium, as configured by the rule.
- Initial portal state: Active, Unassigned, Unclassified; one active alert. Final portal state: Resolved, assigned analyst (identity masked), Benign Positive; zero active alerts.
- Observed output: one aggregated result, six failed attempts, UbuntuVM, lab-user.
- Final assessment: authorized synthetic security testing; rule correctly matched the six-event repeated AUTH-NEG-001 group. No evidence of actual compromise was identified within the investigated scope.

## Entities and evidence

| Entity type | Lab value | Evidence and rationale |
| --- | --- | --- |
| Host/device | UbuntuVM | Incident graph and alert query result |
| Account/user | lab-user | Incident graph and alert query result |
| IP | 192.0.2.23 | Incident graph and Evidence and Response tab; Suspicious portal verdict; RFC 5737 TEST-NET-1 documentation IP, not a real malicious network connection |
| Test ID | AUTH-NEG-001 | Expanded alert query result (E02-31) directly confirms attribution |

## Timeline

| Displayed time on 26 Dec 2026 | Event | Source |
| --- | --- | --- |
| 14:26:07–14:26:09 and 14:29:49–14:29:51 | Repeated AUTH-NEG-001 three-event batches, same ID | Ubuntu journal, [E02-20](../evidence/phase-02/20-auth-neg-001-repeated-source.webp) |
| 14:36:40–14:36:42 | Three clean AUTH-NEG-002 test records generated | Ubuntu journal, [E02-22](../evidence/phase-02/22-auth-neg-002-source.webp) |
| 18:26:07–18:29:51 | FirstSeen and LastSeen of six triggering events | Alert expanded query result, [E02-31](../evidence/phase-02/31-incident-008-expanded-alert-attribution.webp), [E02-32](../evidence/phase-02/32-incident-008-raw-syslog-timeline.webp), [E02-33](../evidence/phase-02/33-incident-008-grouped-syslog-timeline.webp) |
| 18:29:51 | First and last incident activity displayed | Defender, [E02-27](../evidence/phase-02/27-incident-008-attack-story.webp) |
| 18:39:51 | Alert generated | Defender, [E02-30](../evidence/phase-02/30-incident-008-alert-query-results.webp), [E02-31](../evidence/phase-02/31-incident-008-expanded-alert-attribution.webp) |
| 18:39:52 | Incident created | Defender, [E02-27](../evidence/phase-02/27-incident-008-attack-story.webp) |

Time zones are not shown; the four-hour difference between displayed source and incident activity timestamps is not treated as proven ingestion latency or exact UTC conversion. Displayed activity-to-alert difference: 10 minutes; alert-to-incident difference: one second.

## Investigation

- The rule alert is Medium, New, Credential Access, Microsoft Sentinel, scheduled detection. Actual related result shows one group with FailedAttempts=6, above the configured five-event threshold; expanded fields directly confirm AUTH-NEG-001, FirstSeen 18:26:07, LastSeen/TimeGenerated 18:29:51, and source address 192.0.2.23.
- Entity mapping confirmed for all three configured types. The graph's dashed lines represent associations; there is no evidence of actual network communication. IP evidence verdict is Suspicious; no remediation action is shown. Reference: [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737.html).
- Previous test IDs: AUTH-NEG-001 was contaminated by repeated batches; AUTH-NEG-002 had three matching records, below threshold. Alert TestId confirms AUTH-NEG-001. The later two successful covering windows and SecurityAlert inventory corroborate AUTH-NEG-002's observed negative outcome; timely ingestion at execution remains unverified.
- The 24-hour raw Syslog timeline returned twelve matching records; first four visible rows are AUTH-NEG-001 (first three at displayed 17:49 and fourth at 18:26). A subsequent aggregation by TestId and fixed five-minute time bucket returned 3 groups: AUTH-NEG-001 at 17:45 (3), AUTH-NEG-001 at 18:25 (6), AUTH-NEG-002 at 18:35 (3); first event times 17:49:51, 18:26:07, 18:36:40 as displayed. Total 12 reconciles to the source journal and raw query. This is not scheduled rule-run evidence. Related-activity checking is documented below; execution and alert-inventory findings follow.
- Rule-health visibility: [E02-34](../evidence/phase-02/34-scheduled-rule-health-unavailable.webp) shows the selected rule enabled, but the Failed Executions and Top health issues cards report no Analytics health and audit data. This prevents confirming scheduled evaluation success via that view; the Rule runs (Preview) view [E02-35](../evidence/phase-02/35-scheduled-rule-runs-preview-delay.webp) initially showed no records and a stated 90-minute delay. The operator subsequently reported enabling monitoring; saved diagnostics not independently inspected. On 27 December, [E02-36](../evidence/phase-02/36-scheduled-rule-runs-success.webp) shows four successful system-triggered runs on 26 December, spaced five minutes. [E02-37–40](../evidence/phase-02/37-rule-run-detail-generated-query.webp) document a selected SentinelHealth record proving the rule name, successful execution without an alert, frequency 5m, period 10m, AlertPerRow. [E02-41–43](../evidence/phase-02/41-scheduled-health-history-query.webp) document a 48-hour history retrieval of 18 rows; first six visible show Success and zero query results. Latest expanded record's displayed query window 19:24:24–19:34:24 and zero results/alerts are later than the clean test. A subsequent retrospective KQL join [E02-44–46](../evidence/phase-02/44-auth-neg-002-window-correlation-query.webp) establishes two overlapping successful windows covering all three AUTH-NEG-002 event timestamps; first 18:29:24–18:39:24 (displayed) has zero query results and zero alerts. Second expanded result [E02-47](../evidence/phase-02/47-auth-neg-002-second-window-outcome.webp) resolves the window 18:34:24–18:44:24 and confirms QueryResults=0 and AlertsGenerated=0. Both show TestEvents=3 and CoversAll=true. This does not establish timely ingestion for the original evaluation; the subsequent alert-inventory check supports the observed negative outcome.
- The [observed SecurityAlert query](../queries/03c-security-alert-inventory-observed.kql) independently returned one matching-rule alert within 48 hours, Medium, string-based TestReference AUTH-NEG-001 (E02-48 and E02-49). Displayed SecurityAlert TimeGenerated=18:39:30, StartTime=EndTime=18:29:51 on 26 December; the separate Defender Generated on field is 18:39:51. No exact processing/ingestion latency is inferred. No matching AUTH-NEG-002 alert observed in this scope. Together with the two successful zero-result/zero-alert windows, this supports a pass for the observed negative outcome; original test record availability at execution time not independently established.
- Synthetic field values and suspicious product verdict alone do not demonstrate compromise. Real authentication was not attempted in the known test generation.

## Related activity investigation and final reconciliation

On 27 December, the [successful-authentication investigation](../queries/04a-incident-008-successful-authentication-observed.kql) used the latest AUTH-NEG-001 Syslog record as an incident anchor and searched authentication facilities in a relative window from ten minutes before to thirty minutes after. [E02-50](../evidence/phase-02/50-successful-auth-query.webp) shows the query with a one-item counter from an unestablished execution; [E02-51](../evidence/phase-02/51-successful-auth-results.webp) and [E02-52](../evidence/phase-02/52-expanded-cron-session.webp) show the five-item outcome, all five visible rows with `pam_unix(cron:session)` prefixes, and one expanded root session opened at displayed 18:55:01 on 26 December. The sample is consistent with routine scheduled-task activity. No successful interactive authentication of lab-user or from the documentation IP was identified in these displayed results; other rows were not individually expanded.

The [follow-on activity query](../queries/04b-incident-008-follow-on-activity-observed.kql) searched messages for the lab account, IP, SSH, privilege and account-management indicators in the same relative window. [E02-53](../evidence/phase-02/53-follow-on-activity-query.webp) shows upper query lines; [E02-54](../evidence/phase-02/54-follow-on-activity-results.webp) shows nine matches, the visible rows labelled Synthetic Lab Event, and [E02-55](../evidence/phase-02/55-expanded-synthetic-event.webp) expands a synthetic failed_auth record (UbuntuVM, authpriv, lab-user, 192.0.2.23, AUTH-NEG-001, displayed 18:26:07). A [final aggregation](../queries/04c-incident-008-final-reconciliation-observed.kql) included a process-name filter where that column exists; [E02-56](../evidence/phase-02/56-final-reconciliation-query.webp) shows upper lines and [E02-57](../evidence/phase-02/57-final-reconciliation-results.webp) independently shows two groups of expected synthetic events, six and three, no Requires Review group. The earlier 17:49 batch is outside this incident-centered window, so 9 here reconciles with 12 in the prior 24-hour query. The three query files retain the supplied investigation logic; some lower lines are not visible in screenshots, so do not imply full independent screenshot verification of those lines.

| Test ID | Count | FirstSeen (displayed 26 Dec) | LastSeen (displayed 26 Dec) |
| --- | ---: | --- | --- |
| AUTH-NEG-001 | 6 | 18:26:07 | 18:29:51 |
| AUTH-NEG-002 | 3 | 18:36:40 | 18:36:42 |

No unexpected matching events were identified by these bounded queries. The supplied test log messages are synthetic, not actual authentication attempts or evidence of compromise. Keyword and optional process-name filters are not exhaustive; no claim of endpoint-wide absence of compromise, full audit coverage, confirmed process telemetry availability, or timely original ingestion is made. The query anchor can shift if the same ID is reused; preserve unique IDs.

## Assessment and response

- Final disposition: Benign Positive / authorized security testing. The alert is a technically correct synthetic detection, not a confirmed real threat or a detection-logic false positive.
- Actual actions: inspected incident graph, entities, IP evidence, alert related query results, raw event timeline, rule execution health and alert inventory; examined successful-authentication and related-activity candidates, reconciled nine records, assigned, classified and resolved the incident.
- If a genuine production event had been confirmed, validate authentication outcomes, user/asset context, source reputation and follow-on activity; escalate confirmed compromise under authorized procedure. These are hypothetical actions, not lab actions taken.
- Closure rationale: known simulated activity exceeded the intended threshold; the separate negative test produced three events and no matching alert; no unexpected follow-on activity identified within reviewed telemetry. The portal recorded a resolution comment.
- Lesson: use unique test identifiers for independent runs; inspect actual result count and distinguish simulated evidence from real security impact.

## Classification, resolution and audit trail

On 27 December the operator opened Manage incident ([E02-58](../evidence/phase-02/58-incident-pre-resolution-overview.webp), [E02-59](../evidence/phase-02/59-incident-management-before-changes.webp)), selected their analyst account and Resolved status, entered an explanatory note, and selected `Informational, expected activity - Security testing` ([E02-60](../evidence/phase-02/60-incident-assignment-resolution-note.webp), [E02-61](../evidence/phase-02/61-incident-classification-selection.webp)). These are pre-save captures, not evidence of persistence. After saving, [E02-62](../evidence/phase-02/62-incident-resolved-overview.webp) shows Medium severity unchanged, Resolved status, assigned analyst (masked), Benign Positive classification, zero active alerts and the associated alert marked Resolved. The displayed last update is 27 Dec 2026 11:34 AM; time zone is not shown. [E02-63](../evidence/phase-02/63-incident-resolution-audit-history.webp) shows six audit entries: original alert link (26 Dec 18:39 displayed) plus assignment, classification, determination, resolution comment and status changes (27 Dec 11:34 displayed). Audit titles and note are truncated; the selected Security testing determination and comment entry are evidenced, but full persisted note text and complete before/after determination values are not visible. No containment or remediation action was required for the known simulated activity; no isolation, blocking or reset was performed. The analyst identity is masked in E02-60–63 (including visible performer entries and assignment title in E02-63). All new screenshots are original captures with metadata stripped; masks are opaque, not recreated images.

**CASE-001: PASS (investigation, documentation and persisted closure).** Separate AUTH-POS-001 remains pending. This is the first completed lab case, not professional incident-response experience.

## Supporting artifacts

- [E02-50](../evidence/phase-02/50-successful-auth-query.webp), [E02-51](../evidence/phase-02/51-successful-auth-results.webp), [E02-52](../evidence/phase-02/52-expanded-cron-session.webp), [E02-53](../evidence/phase-02/53-follow-on-activity-query.webp), [E02-54](../evidence/phase-02/54-follow-on-activity-results.webp), [E02-55](../evidence/phase-02/55-expanded-synthetic-event.webp), [E02-56](../evidence/phase-02/56-final-reconciliation-query.webp), [E02-57](../evidence/phase-02/57-final-reconciliation-results.webp) — authentication investigation, follow-on activity and reconciliation.
- [E02-58](../evidence/phase-02/58-incident-pre-resolution-overview.webp), [E02-59](../evidence/phase-02/59-incident-management-before-changes.webp), [E02-60](../evidence/phase-02/60-incident-assignment-resolution-note.webp), [E02-61](../evidence/phase-02/61-incident-classification-selection.webp), [E02-62](../evidence/phase-02/62-incident-resolved-overview.webp), [E02-63](../evidence/phase-02/63-incident-resolution-audit-history.webp) — incident management and audit history.
- [04a-incident-008-successful-authentication-observed.kql](../queries/04a-incident-008-successful-authentication-observed.kql), [04b-incident-008-follow-on-activity-observed.kql](../queries/04b-incident-008-follow-on-activity-observed.kql), [04c-incident-008-final-reconciliation-observed.kql](../queries/04c-incident-008-final-reconciliation-observed.kql) — investigation query logic.

- [E02-24](../evidence/phase-02/24-scheduled-first-incident.webp), [E02-25](../evidence/phase-02/25-scheduled-first-alert-details.webp), [E02-26](../evidence/phase-02/26-scheduled-first-alert-inventory.webp)
- [E02-27](../evidence/phase-02/27-incident-008-attack-story.webp), [E02-28](../evidence/phase-02/28-incident-008-entity-types.webp), [E02-29](../evidence/phase-02/29-incident-008-ip-evidence.webp), [E02-30](../evidence/phase-02/30-incident-008-alert-query-results.webp)
- [Rule starter](../detections/01-repeated-failed-authentication.kql), [AUTH-NEG-001 aggregation](../queries/01f-auth-neg-001-observed.kql), [AUTH-NEG-002 aggregation](../queries/01g-auth-neg-002-observed.kql), [observed raw timeline](../queries/02a-incident-008-raw-syslog-timeline-observed.kql), [batch reconciliation](../queries/02b-incident-008-batch-reconciliation.kql)
- [Validation log](../docs/validation-log.md): RULE-OUTPUT-001, RULE-OUTPUT-002, RULE-ATTRIBUTION-001, RAW-TIMELINE-001, BATCH-RECON-001, RULE-HEALTH-001, RULE-RUNS-001, RULE-RUNS-002, RULE-RUN-DETAIL-001, RULE-HEALTH-HISTORY-001, AUTH-NEG-COVERAGE-001, AUTH-NEG-RUN-OUTCOME-001, ALERT-INVENTORY-001, CASE-AUTH-001, CASE-FOLLOWON-001, CASE-RECON-001, CASE-CLOSURE-001, CASE-AUDIT-001, CASE-001.
