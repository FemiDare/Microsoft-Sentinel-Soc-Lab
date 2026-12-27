# SOC incident investigation — Incident 8

**Status:** In progress; evidence review only, not closed or classified.  
**Scope:** Personally owned Microsoft Sentinel lab; all supplied authentication records were simulated with logger, not actual password guesses.

## Executive summary

- Incident ID: 8 (local lab case number).
- Analytics rule: LAB - Repeated Failed Authentication.
- Date: 26 December 2026; displayed time zone not established.
- Severity: Medium, as configured by the rule.
- Portal state: Active, Unassigned, Unclassified; one active alert.
- Observed output: one aggregated result, six failed attempts, UbuntuVM, lab-user.
- Preliminary assessment: consistent with controlled lab telemetry, directly attributed to repeated AUTH-NEG-001 test generation by the expanded alert query result.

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
- The 24-hour raw Syslog timeline returned twelve matching records; first four visible rows are AUTH-NEG-001 (first three at displayed 17:49 and fourth at 18:26). A subsequent aggregation by TestId and fixed five-minute time bucket returned 3 groups: AUTH-NEG-001 at 17:45 (3), AUTH-NEG-001 at 18:25 (6), AUTH-NEG-002 at 18:35 (3); first event times 17:49:51, 18:26:07, 18:36:40 as displayed. Total 12 reconciles to the source journal and raw query. This is not scheduled rule-run evidence. Pending: check related activity and scope; execution and alert-inventory findings follow.
- Rule-health visibility: [E02-34](../evidence/phase-02/34-scheduled-rule-health-unavailable.webp) shows the selected rule enabled, but the Failed Executions and Top health issues cards report no Analytics health and audit data. This prevents confirming scheduled evaluation success via that view; the Rule runs (Preview) view [E02-35](../evidence/phase-02/35-scheduled-rule-runs-preview-delay.webp) initially showed no records and a stated 90-minute delay. The operator subsequently reported enabling monitoring; saved diagnostics not independently inspected. On 27 December, [E02-36](../evidence/phase-02/36-scheduled-rule-runs-success.webp) shows four successful system-triggered runs on 26 December, spaced five minutes. [E02-37–40](../evidence/phase-02/37-rule-run-detail-generated-query.webp) document a selected SentinelHealth record proving the rule name, successful execution without an alert, frequency 5m, period 10m, AlertPerRow. [E02-41–43](../evidence/phase-02/41-scheduled-health-history-query.webp) document a 48-hour history retrieval of 18 rows; first six visible show Success and zero query results. Latest expanded record's displayed query window 19:24:24–19:34:24 and zero results/alerts are later than the clean test. A subsequent retrospective KQL join [E02-44–46](../evidence/phase-02/44-auth-neg-002-window-correlation-query.webp) establishes two overlapping successful windows covering all three AUTH-NEG-002 event timestamps; first 18:29:24–18:39:24 (displayed) has zero query results and zero alerts. Second expanded result [E02-47](../evidence/phase-02/47-auth-neg-002-second-window-outcome.webp) resolves the window 18:34:24–18:44:24 and confirms QueryResults=0 and AlertsGenerated=0. Both show TestEvents=3 and CoversAll=true. This does not establish timely ingestion for the original evaluation; the subsequent alert-inventory check supports the observed negative outcome.
- The [observed SecurityAlert query](../queries/03c-security-alert-inventory-observed.kql) independently returned one matching-rule alert within 48 hours, Medium, string-based TestReference AUTH-NEG-001 (E02-48 and E02-49). Displayed SecurityAlert TimeGenerated=18:39:30, StartTime=EndTime=18:29:51 on 26 December; the separate Defender Generated on field is 18:39:51. No exact processing/ingestion latency is inferred. No matching AUTH-NEG-002 alert observed in this scope. Together with the two successful zero-result/zero-alert windows, this supports a pass for the observed negative outcome; original test record availability at execution time not independently established.
- Synthetic field values and suspicious product verdict alone do not demonstrate compromise. Real authentication was not attempted in the known test generation.

## Assessment and response

- Preliminary disposition: expected lab detection, exact test attribution confirmed; supporting related-activity investigation and formal disposition/closure pending.
- Actual actions: inspected incident graph, entity type menu, IP evidence and related query results. Expanded query result inspected and exact alert attribution verified; raw event timeline retrieved for both test IDs. No isolation, blocking, account reset, assignment, classification or closure has been performed or documented.
- If a genuine production event had been confirmed, validate authentication outcomes, user/asset context, source reputation and follow-on activity; escalate confirmed compromise under authorized procedure. These are hypothetical actions, not lab actions taken.
- Closure comment and classification: pending actual analyst review; do not claim completion prematurely.
- Lesson: use unique test identifiers for independent runs; inspect actual result count and distinguish simulated evidence from real security impact.

## Supporting artifacts

- [E02-24](../evidence/phase-02/24-scheduled-first-incident.webp), [E02-25](../evidence/phase-02/25-scheduled-first-alert-details.webp), [E02-26](../evidence/phase-02/26-scheduled-first-alert-inventory.webp)
- [E02-27](../evidence/phase-02/27-incident-008-attack-story.webp), [E02-28](../evidence/phase-02/28-incident-008-entity-types.webp), [E02-29](../evidence/phase-02/29-incident-008-ip-evidence.webp), [E02-30](../evidence/phase-02/30-incident-008-alert-query-results.webp)
- [Rule starter](../detections/01-repeated-failed-authentication.kql), [AUTH-NEG-001 aggregation](../queries/01f-auth-neg-001-observed.kql), [AUTH-NEG-002 aggregation](../queries/01g-auth-neg-002-observed.kql), [observed raw timeline](../queries/02a-incident-008-raw-syslog-timeline-observed.kql), [batch reconciliation](../queries/02b-incident-008-batch-reconciliation.kql)
- [Validation log](../docs/validation-log.md): RULE-OUTPUT-001, RULE-OUTPUT-002, RULE-ATTRIBUTION-001, RAW-TIMELINE-001, BATCH-RECON-001, RULE-HEALTH-001, RULE-RUNS-001, RULE-RUNS-002, RULE-RUN-DETAIL-001, RULE-HEALTH-HISTORY-001, AUTH-NEG-COVERAGE-001, AUTH-NEG-RUN-OUTCOME-001, ALERT-INVENTORY-001, CASE-001.
