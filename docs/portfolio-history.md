# Previous portfolio summary (archived)

Snapshot of the README at commit `9ca4915`, retained for historical context. Its publication-gate wording reflects the earlier state; see [current checklist](publication-checklist.md).

# Microsoft Sentinel SOC Lab

**Personal defensive security lab · Microsoft Sentinel SIEM/SOAR · Completed technical validation: 27 December 2026**

A reproducible, evidence-led SOC workflow built on a personally owned Ubuntu virtual machine. This project demonstrates Linux log onboarding, KQL investigation, detection engineering, incident triage, benign security-testing classification, automated enrichment and cost governance. All attacks are simulated as labeled log messages; no real compromise or privilege grant was performed.

## Results at a glance

| Capability | Observed outcome |
| --- | --- |
| Telemetry onboarding | UbuntuVM → Azure Arc / AMA → scoped Linux Syslog DCR → Log Analytics |
| Scheduled detection | Repeated failed authentication; clean 3-event negative test produced no observed alert; 6-event positive test produced 2 distinct Medium alerts across overlapping evaluation windows |
| Near-real-time detection | Simulated privileged access grant; 1 review event → no matching alert; 1 grant event → 1 High alert |
| Incident investigation | CASE-001 and CASE-002 investigated and closed as expected security testing; CASE-003 validates SOAR and analyst closure |
| SOAR | Fresh SOAR-POS-001 event linked to Sentinel incident #6 / Defender #13; both incident-created automation rules succeeded, tag applied and Logic App added triage comment |
| Cost governance | USD 5 monthly budget, actual-cost email thresholds at 50%, 80%, 100%; VM powered off, 0 new Syslog events and 0 new arrivals during 16.42-minute verification |

**Scope:** one personal lab, observed test results only. Timing is measured from recorded UTC fields, not a guaranteed service SLA. Duplicate alerts from overlapping scheduled windows are disclosed rather than suppressed in the reported results.

## Architecture

```mermaid
flowchart TD
  subgraph HOME["Personal VirtualBox lab"]
    VM["UbuntuVM: synthetic logger + routine auth logs"] --> SYS["Syslog / rsyslog"]
    SYS --> AMA["Azure Monitor Agent"]
  end
  ARC["Azure Arc: identity / management"] -.-> AMA
  DCR["Ubuntu-VM-DCR: auth + authpriv at INFO"] -.-> AMA
  AMA --> LAW["Log Analytics: sentinel-soc-lab / Syslog"]
  LAW --> SCHED["Scheduled KQL: failed authentication"]
  LAW --> NRT["NRT KQL: simulated privileged grant"]
  SCHED --> INC["Microsoft Sentinel alert + incident"]
  NRT --> INC
  INC --> TAG["Scoped automation: add lab tag"]
  INC --> PB["Scoped automation: run triage playbook"]
  PB --> COMMENT["Azure Logic App: add analyst triage guidance"]
  TAG --> TRIAGE["Defender portal: investigate, classify, resolve"]
  COMMENT --> TRIAGE
  INC --> HEALTH["SecurityAlert / SecurityIncident / SentinelHealth"]
  LAW -.-> COST["Azure Cost Management: budget / usage review"]
  VM -.-> PAUSE["Powered off: verified no new VM telemetry"]
```

## Implementation and validation

| Phase | Documentation | Outcome |
| --- | --- | --- |
| 1 | [Environment setup](../docs/phase-01-environment-setup.md) | Arc, AMA, Syslog, DCR, workspace verification |
| 2 | [KQL baseline](../docs/phase-02-kql-baseline.md) · [Scheduled rule](../docs/phase-02-scheduled-detection.md) · [Positive validation](../docs/auth-pos-001-positive-detection-validation.md) | Detection logic, source/cloud count reconciliation and rule runtime checks |
| 3 | [NRT detection](../docs/phase-03-nrt-detection.md) · [Defender RBAC troubleshooting](../docs/defender-unified-rbac-troubleshooting.md) | Separate controlled positive/negative cases; portal access recovery |
| 4 | [SOAR implementation and validation](../docs/phase-04-soar-validation.md) | Tag and Logic App workflow verified against the same fresh incident |
| 5 | [Cost governance and cleanup](../docs/phase-05-cost-governance.md) | Saved cost controls and documented shutdown verification |

## Detection engineering

- [Scheduled rule KQL](../detections/01-repeated-failed-authentication.kql): threshold ≥5 in a ten-minute lookback, five-minute evaluation interval, Medium severity, account/host/IP entities and T1110 lab mapping.
- [NRT rule KQL](../detections/02-privileged-access-grant.kql): simulated grant action, High severity, account and host entities, TestID/GrantedRole custom details and T1098 lab mapping.
- [Query index and observed results](../docs/query-index.md): telemetry, validation, timeline, health, automation and cleanup.
- [Full validation log](../docs/validation-log.md): expected vs. actual results, limitations and evidence.

| Test | Input | Observed decision |
| --- | --- | --- |
| PIPELINE-001 | 1 synthetic marker | 1 matching Syslog record |
| AUTH-PRE-001 | 3 labeled failed-auth events | 3 matching records; attempts 1–3 |
| AUTH-NEG-001 | Reused ID across batches | Invalid negative test; 6-event group triggered the expected threshold |
| AUTH-NEG-002 | Fresh 3-event batch | No matching alert observed; two covering health windows returned 0 results / 0 alerts |
| AUTH-POS-001 | 6 labeled failed-auth events | 2 distinct Medium alerts, each linked to an incident; overlapping windows explain duplication |
| PRIV-NEG-001 | 1 review event | No matching alert observed |
| PRIV-POS-001 | 1 grant event | 1 High alert; exact alert–incident link |
| SOAR-POS-001 | 1 grant event, unique test ID | 1 High alert; native tag, playbook invocation, successful Logic App run and comment verified |

Historical health-window joins cannot establish precisely which records were available at the actual evaluation time. No global ingestion reliability claim is made.

## SOC case investigations

| Case | Incident | Disposition |
| --- | --- | --- |
| [CASE-001: repeated failed authentication](../cases/incident-008-repeated-failed-authentication.md) | Sentinel #1 / Defender #8 | Benign Positive — expected synthetic test |
| [CASE-002: simulated privileged grant](../cases/incident-011-privileged-access-grant.md) | Sentinel #4 / Defender #11 | Closed / BenignPositive / SuspiciousButExpected |
| [CASE-003: automated triage](../cases/incident-013-automated-triage.md) | Sentinel #6 / Defender #13 | Closed / BenignPositive / SuspiciousButExpected |

Two additional scheduled-positive incidents were New at the documented capture; there is no assertion they were subsequently closed. No account disablement, IP blocking, or real privilege change was performed.

## SOAR performance (SOAR-POS-001)

| Milestone | UTC (27 Dec 2026) | Observed elapsed time from source |
| --- | --- | ---: |
| Syslog source event | 17:11:04.669 | — |
| Ingested | 17:12:28.391 | 83.72 s |
| High alert | 17:14:40.385 | 215.72 s |
| Incident created | 17:14:53.143 | 228.47 s |
| Tag automation health Success | 17:15:07.917 | 243.25 s |
| Playbook automation health Success | 17:15:23.916 | 259.25 s |
| Analyst closure | 17:34:12.425 | 1,387.76 s |

Logic App run history: **Succeeded, 4.97 seconds**. The two automation health records each report 1/1 successful actions and TriggeredWhen=Created. The portal's comment details label the comment trigger Manual; the separate automation activity and run ID corroborate automatic playbook invocation, not a manual-only process.

## Evidence and reproducibility

- [Selected screenshot index](../evidence/README.md) — selected source screenshots, opaque masks where appropriate, metadata removed on newly prepared images.
- [Implementation guide](../docs/execution-guide.md) — reusable steps; distinguish expected outcomes from recorded ones.
- [Troubleshooting register](../docs/troubleshooting.md) — notable issues and resolutions.
- [Detailed implementation history through Phase 3](../docs/implementation-history-through-phase-03.md) — preserves the previous README's substantive evidence trail.

## Status and acceptance

Technical validation completed. The final two housekeeping criteria are gated by owner review of selected sanitized evidence, restoration of the missing final shutdown-result screenshot, and publication approval. See [publication checklist](../docs/publication-checklist.md).

## Integrity and limitations

- All testing used personally owned, authorized resources with clearly labeled synthetic messages (`SOC_LAB`). These are lab projects, not professional SOC employment or evidence of actual compromise.
- This is a single-host, small-scale environment, not a production deployment or enterprise threat-detection benchmark.
- A custom SOC responder role was configured in troubleshooting, but effective least-privilege access was not independently demonstrated.
- Cost Analysis did not report a consolidated actual cost. Budget evaluated spend was $0.00 at capture, not proof that all charges were zero. The budget alerts do not automatically stop charges.
- Preserve credentials, personal accounts, tenant/subscription IDs, private endpoints and raw logs outside public Git. Keep only selected sanitized evidence.

## Author

Oluwafemi Dare-Ode — [GitHub profile](https://github.com/FemiDare) · [LinkedIn](https://www.linkedin.com/in/oluwafemi-dare-ode-95168244/)
