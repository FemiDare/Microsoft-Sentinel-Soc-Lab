# CASE-002 — Simulated privileged access grant

## Case at a glance

| Field | Result |
| --- | --- |
| Incident | Sentinel #4 / Defender #11 |
| Configured severity | High |
| Disposition | Expected authorized security testing; resolved / Benign Positive |

One positive synthetic grant record and one negative review record were correlated with the rule. One positive High alert and no negative alert were observed. Exact alert linkage, recovered Defender access, entity review, and persisted closure supported expected security testing.

**Key evidence:** [Distinct alerts](../evidence/phase-03/E03-23-distinct-alert-result.webp) · [Incident link](../evidence/phase-03/E03-30-incident-link-result.webp) · [Closure](../evidence/phase-03/E03-81-closure-result.webp)

**Analyst lesson:** Verify rule identity and workspace, deduplicate alert IDs, and confirm closure separately from the UI.

## Detailed investigation record

**Classification:** Benign Positive — informational, expected activity / security testing. **Status:** Resolved in Defender XDR; Closed in Sentinel. **Severity:** High (unchanged). **Date:** 27 December 2026. **Environment:** authorized personal lab, `sentinel-soc-lab`.

## Incident summary

| Field | Verified value |
| --- | --- |
| Sentinel IncidentNumber | 4 |
| Microsoft XDR ProviderIncidentId / display ID | 11 |
| Rule and alert | LAB - Simulated Privileged Access Grant |
| Detection | NRT analytics rule |
| Category | Persistence (T1098 concept) |
| Associated alerts | One distinct High alert |
| Host entity | UbuntuVM |
| Account entity | lab-admin (synthetic test value) |
| GrantedRole / TestID | admin / PRIV-POS-001 |
| Analyst | Lab operator (personal account masked) |
| Disposition | Authorized controlled security test; no containment/remediation required for this simulated event |

## Triage and investigation

The NRT rule matched a single explicitly labeled synthetic `action=grant` log. The separate `PRIV-NEG-001` review event was ingested without a matching grant alert. Raw Syslog and local journal confirmed one message for each test. Independent deduplication of matching SecurityAlert records returned one distinct positive alert, zero negative alerts. Expanded custom details confirmed the expected test and role; expanded entities and the incident graph show lab-admin and UbuntuVM. Exact AlertIds linkage tied the alert to Sentinel incident #4; ProviderIncidentId=11 corroborated the Defender identifier (E03-14–30, E03-41, E03-44–45, E03-63–68).

The alert's rule description explicitly identifies controlled synthetic telemetry; the source logger command did not modify account privileges. This is an expected true detection of the lab marker, not an actual privilege escalation or verified compromise. No actual privilege grant, endpoint containment, account isolation, or remediation was performed. The review was bounded to the controlled test and available telemetry; it is not an exhaustive host-compromise assessment.

## Timeline

All UTC times are fields from Azure Logs; portal action times below are displayed Dubai time (UTC+4 inferred from matching UTC incident timestamps). Minute-only activity times are not assigned false seconds.

| Time | Source / event |
| --- | --- |
| 12:08:51.207848Z | Positive Syslog event |
| 12:09:26.5756593Z | Approximate ingestion |
| 12:11:45.3832541Z | Earliest distinct positive SecurityAlert record |
| 12:11:54.0633333Z | Sentinel incident created; automated correlation to XDR #11 at displayed 4:11 PM |
| 5:39 PM displayed | Manual assignment completed, persisted ownership and activity record |
| After assignment | Alert-level initial triage comment observed (partially visible) |
| 5:44 PM displayed | Incident-level investigation conclusion comment recorded |
| 5:45 PM displayed | Classification and determination changed |
| 13:46:30.5054788Z / 5:46 PM displayed | Incident resolved/closed; linked alert resolved |
| 13:46:30.5056697Z | Sentinel LastModifiedTime |

## Response and closure verification

After recovering Defender access (see [RBAC troubleshooting](../docs/defender-unified-rbac-troubleshooting.md)), the operator assigned the incident to self (E03-70–71), recorded initial triage (E03-72), and verified the completed manual assignment in Activity Details (E03-73). E03-74 shows the incident conclusion before saving; E03-75 and E03-79 show the persisted comment entry. The conclusion documents expected positive and negative test behavior, verified entities/role and absence of real privilege modification; SentinelHealth verification was deferred to a separate task at that point.

E03-75 shows Security testing selected; E03-76 shows classification persisted as Benign Positive and Resolved selected (the separate resolution-explanation field was blank in this capture; no claim it was filled). E03-77 confirms persisted High/Resolved/Benign Positive. E03-78 shows the associated alert Resolved, with the New/In progress filter removed. The refreshed E03-79 audit contains six entries: original automatic alert link, manual assignment, investigation comment, classification change, determination change and status change. E03-80–81 independently retrieve the latest Sentinel record, #4 / #11, showing High, Closed, BenignPositive, SuspiciousButExpected and exact UTC closure time.

## Subsequent detection-engineering verification

E03-82–88 subsequently establish the exact saved rule/workspace identity, 36 successful health records / 0 failed, and successful reported windows covering the two approximate ingestion timestamps (negative 0 results/0 alerts; positive 1 result/1 alert). This resolves the outstanding execution-verification task within the observed scope. It is not a direct join between a health execution and an alert ID or an ongoing availability guarantee. See [Phase 3 NRT validation](../docs/phase-03-nrt-detection.md).

## Evidence and queries

- E03-14–30: local/cloud test evidence, alert inventory, custom details, entities and exact incident linkage.
- E03-39–69: visibility/access troubleshooting, ID mapping and recovered incident investigation.
- E03-70–81: ownership, comments, classification, persisted closure, associated alert and audit activity, independent Sentinel record.
- E03-82–88: identity and runtime window evidence.
- [Complete screenshot register](../evidence/README.md#phase-3--nrt-detection-and-case-002) · [Phase 3 KQL index](../docs/phase-03-nrt-detection.md#6-reproducible-query-index).

**Final assessment:** CASE-002 closed as expected authorized security testing; severity remained High as configured. No real incident response action was necessary. This case is separate from the two Medium AUTH-POS-001 incidents, which were New at the observed inventory and are not represented as closed.
