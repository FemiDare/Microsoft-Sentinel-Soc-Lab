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
- Preliminary assessment: consistent with controlled lab telemetry, strongly correlated with repeated AUTH-NEG-001 test generation; the exact alert TestId must still be confirmed.

## Entities and evidence

| Entity type | Lab value | Evidence and rationale |
| --- | --- | --- |
| Host/device | UbuntuVM | Incident graph and alert query result |
| Account/user | lab-user | Incident graph and alert query result |
| IP | 192.0.2.23 | Incident graph and Evidence and Response tab; Suspicious portal verdict; RFC 5737 TEST-NET-1 documentation IP, not a real malicious network connection |
| Test ID | Not yet directly verified | Six-record group and activity timestamp strongly correlate with AUTH-NEG-001; confirm expanded query row |

## Timeline

| Displayed time on 26 Dec 2026 | Event | Source |
| --- | --- | --- |
| 14:26:07–14:26:09 and 14:29:49–14:29:51 | Repeated AUTH-NEG-001 three-event batches, same ID | Ubuntu journal, [E02-20](../evidence/phase-02/20-auth-neg-001-repeated-source.webp) |
| 14:36:40–14:36:42 | Three clean AUTH-NEG-002 test records generated | Ubuntu journal, [E02-22](../evidence/phase-02/22-auth-neg-002-source.webp) |
| 18:29:51 | First and last incident activity displayed | Defender, [E02-27](../evidence/phase-02/27-incident-008-attack-story.webp) |
| 18:39:51 | Alert generated | Defender, [E02-30](../evidence/phase-02/30-incident-008-alert-query-results.webp) |
| 18:39:52 | Incident created | Defender, [E02-27](../evidence/phase-02/27-incident-008-attack-story.webp) |

Time zones are not shown; the four-hour difference between displayed source and incident activity timestamps is not treated as proven ingestion latency or exact UTC conversion. Displayed activity-to-alert difference: 10 minutes; alert-to-incident difference: one second.

## Investigation

- The rule alert is Medium, New, Credential Access, Microsoft Sentinel, scheduled detection. Actual related result shows one group with FailedAttempts=6, above the configured five-event threshold.
- Entity mapping confirmed for all three configured types. The graph's dashed lines represent associations; there is no evidence of actual network communication. IP evidence verdict is Suspicious; no remediation action is shown. Reference: [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737.html).
- Previous test IDs: AUTH-NEG-001 was contaminated by repeated batches; AUTH-NEG-002 had three matching records, below threshold. Confirm alert TestId and successful evaluations covering the clean retest before concluding its negative outcome.
- Pending: expand the related query result for TestId, FirstSeen, LastSeen, SourceIP; retrieve matching raw Syslog timeline, check any related activity and scope; determine whether any additional alert matches AUTH-NEG-002.
- Synthetic field values and suspicious product verdict alone do not demonstrate compromise. Real authentication was not attempted in the known test generation.

## Assessment and response

- Preliminary disposition: suspected expected lab detection; exact test attribution and supporting investigation pending.
- Actual actions: inspected incident graph, entity type menu, IP evidence and related query results. No isolation, blocking, account reset, assignment, classification or closure has been performed or documented.
- If a genuine production event had been confirmed, validate authentication outcomes, user/asset context, source reputation and follow-on activity; escalate confirmed compromise under authorized procedure. These are hypothetical actions, not lab actions taken.
- Closure comment and classification: pending actual analyst review; do not claim completion prematurely.
- Lesson: use unique test identifiers for independent runs; inspect actual result count and distinguish simulated evidence from real security impact.

## Supporting artifacts

- [E02-24](../evidence/phase-02/24-scheduled-first-incident.webp), [E02-25](../evidence/phase-02/25-scheduled-first-alert-details.webp), [E02-26](../evidence/phase-02/26-scheduled-first-alert-inventory.webp)
- [E02-27](../evidence/phase-02/27-incident-008-attack-story.webp), [E02-28](../evidence/phase-02/28-incident-008-entity-types.webp), [E02-29](../evidence/phase-02/29-incident-008-ip-evidence.webp), [E02-30](../evidence/phase-02/30-incident-008-alert-query-results.webp)
- [Rule starter](../detections/01-repeated-failed-authentication.kql), [AUTH-NEG-001 aggregation](../queries/01f-auth-neg-001-observed.kql), [AUTH-NEG-002 aggregation](../queries/01g-auth-neg-002-observed.kql)
- [Validation log](../docs/validation-log.md): RULE-OUTPUT-001, RULE-OUTPUT-002, CASE-001.
