# Microsoft Sentinel SOC Lab

**Security Operations · Detection Engineering · Incident Investigation · SOAR**

An end-to-end defensive security lab built in a personally owned environment to demonstrate the SOC workflow: onboard Linux telemetry into Microsoft Sentinel, engineer and validate KQL detections, investigate incidents, automate analyst enrichment, and manage cloud collection costs. Technical validation was completed on 27 December 2026.

All security tests used authorized, labeled synthetic log messages; no real compromise, password attack or privilege grant occurred. This is independent practical lab work, not professional SOC employment.

[Architecture](#architecture) · [Detection engineering](#detection-engineering) · [SOC investigations](#soc-investigations) · [Selected evidence](evidence/selected-evidence.md) · [Technical documentation](#technical-documentation)

## Key achievements

| Capability | Verified lab outcome |
| --- | --- |
| Hybrid telemetry | Azure Arc-connected Ubuntu VM with Azure Monitor Agent → Log Analytics; collection configured through a scoped Syslog DCR |
| Detection engineering | Two custom KQL rules: scheduled failed-authentication and near-real-time (NRT) simulated privileged grant |
| Controlled validation | Fresh negative controls produced no matching alerts; positive controls produced two Medium scheduled alerts and one High NRT alert |
| SOC investigation | Three documented, resolved lab cases with entity mapping, event correlation, classification and closure evidence |
| SOAR | Two incident-created automation rules succeeded; Logic App added triage guidance, tag applied; analyst closure verified |
| Governance | USD 5 monthly budget configured; endpoint powered off and scoped post-stop collection check documented |

The repository includes **51 KQL files, 3 investigation reports, 5 technical phases and 252 registered source screenshots**. These numbers describe the evidence package, not a production deployment.

## Architecture

![Microsoft Sentinel SOC lab architecture showing telemetry, control, detection, incident and SOAR flows](architecture/sentinel-soc-architecture.png)

[Architecture notes and editable diagram source](architecture/README.md)

**Stack:** Microsoft Sentinel, Defender portal, Azure Arc, Azure Monitor Agent, Log Analytics, KQL, Ubuntu, VirtualBox, Azure Logic Apps and Azure Cost Management.

## Detection engineering

| Detection | Logic / mapping | Test results |
| --- | --- | --- |
| [Scheduled failed authentication](detections/01-repeated-failed-authentication.kql) | ≥5 matching events in 10 minutes; evaluated every 5 minutes; Medium; T1110 lab mapping | AUTH-NEG-002: 3 events, 0 matching alerts observed. AUTH-POS-001: 6 events, 2 distinct alerts across overlapping windows. |
| [NRT simulated privileged grant](detections/02-privileged-access-grant.kql) | Matches synthetic grant action; High; T1098 lab mapping | PRIV-NEG-001: 1 review event, 0 matching alerts observed. PRIV-POS-001: 1 grant event, 1 High alert. |

An earlier negative test (AUTH-NEG-001) was invalidated by a reused test identifier; six matching events legitimately met the threshold. The test was corrected and independently revalidated. Duplicate scheduled alerts were retained and explained rather than hidden.

[Rule and validation overview](detections/README.md) · [Full validation log](docs/validation-log.md) · [KQL query index](docs/query-index.md)

## SOC investigations

| Case | Investigation focus | Disposition |
| --- | --- | --- |
| [CASE-001](cases/incident-008-repeated-failed-authentication.md) | Failed authentication; source batches, mapped account/host/IP, alert and timeline | Medium; Sentinel #1 / Defender #8; resolved, Benign Positive |
| [CASE-002](cases/incident-011-privileged-access-grant.md) | Simulated privileged grant; exact alert linkage, account/host, RBAC recovery | High; Sentinel #4 / Defender #11; closed as expected security testing |
| [CASE-003](cases/incident-013-automated-triage.md) | Automated triage; tag, playbook, health records and closure | High; Sentinel #6 / Defender #13; closed as expected security testing |

Two other scheduled-positive incidents were New in the observed inventory; no subsequent closure is claimed. [Case study index](cases/README.md)

## SOAR and cost governance

For SOAR-POS-001, two scoped incident-created rules reported successful actions. The Logic App trigger and comment action succeeded in 4.97 seconds. The incident was tagged and the analyst verified closure. This demonstrates **automated triage enrichment, not automated containment or remediation**. The recorded time is from one observed run, not an SLA.

A USD 5 monthly budget and three email notification thresholds were configured. The VM was powered off; the recorded post-stop check showed zero new events/arrivals over 16.42 minutes ([recovered original result](evidence/phase-05/E05-16b-final-stop-result.webp)). Budget notification delivery and consolidated actual charges were not established.

[SOAR validation](docs/phase-04-soar-validation.md) · [Cost governance](docs/phase-05-cost-governance.md)

## Technical documentation

| Review path | Documentation |
| --- | --- |
| Recruiter / hiring manager | [Selected evidence gallery](evidence/selected-evidence.md) · [Case summaries](cases/README.md) |
| Reproduce the lab | [Execution guide](docs/execution-guide.md) · [Phase 1 environment](docs/phase-01-environment-setup.md) |
| Detection and testing | [KQL baseline](docs/phase-02-kql-baseline.md) · [Scheduled detection](docs/phase-02-scheduled-detection.md) · [Positive validation](docs/auth-pos-001-positive-detection-validation.md) · [NRT detection](docs/phase-03-nrt-detection.md) |
| Troubleshooting and limitations | [Troubleshooting register](docs/troubleshooting.md) · [RBAC investigation](docs/defender-unified-rbac-troubleshooting.md) · [Technical limitations](docs/technical-limitations.md) |
| Evidence & governance | [Full register](evidence/README.md) · [Integrity verification](docs/evidence-integrity.md) · [Public-release policy](docs/public-release-policy.md) · [Publication status](docs/publication-checklist.md) |
| Historical record | [Implementation history through Phase 3](docs/implementation-history-through-phase-03.md) · [Previous portfolio summary](docs/portfolio-history.md) |

**Scope:** single-host synthetic tests, not production threat coverage, a service SLA, or a proof of least-privilege access. Recovered captures are original source screenshots; remaining limitations are disclosed rather than filled in.

**Author:** Oluwafemi Dare-Ode · [GitHub](https://github.com/FemiDare) · [LinkedIn](https://www.linkedin.com/in/oluwafemi-dare-ode-95168244/)
