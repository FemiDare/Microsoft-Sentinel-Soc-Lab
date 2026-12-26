# Phase 2 — Scheduled authentication detection creation

**Captured:** 26 December 2026  
**Status:** RULE-SETUP-001 passed for rule creation evidence. Full persisted query/workspace verification, live rule evaluations, alert and incident validation remain pending.

## Objective

Create a Microsoft Sentinel scheduled analytics rule to identify groups of at least five synthetic failed-authentication messages for the same host, account, source IP and test ID in ten minutes. Scope: personally owned lab only; no real password guessing. The [lab-only intended KQL](../detections/01-repeated-failed-authentication.kql) is the repository starter; the screenshots expose only part of the actual rule query. Do not describe the full saved query as verified until it has been reopened or exported and checked.

## Observed configuration

| Setting | Observed value |
| --- | --- |
| Name | LAB - Repeated Failed Authentication (review screen) |
| Rule kind | Scheduled |
| Severity | Medium |
| MITRE ATT&CK | Credential Access; T1110 - Brute Force (conceptual mapping for synthetic scenario) |
| State | Enabled |
| Run interval | 5 minutes |
| Lookback | 10 minutes |
| Start running | Automatically |
| Alert threshold | Greater than 0 query results |
| Event grouping | Alert for each returned result |
| Suppression | Off |
| Incident creation | Enabled |
| Account entity | Name = AccountName |
| IP entity | Address = SourceIP |
| Host entity | HostName = Computer |
| Custom detail | TestID = TestId |
| Custom detail | FailedAttempts = FailedAttempts |
| Group related alerts | Toggle partially visible; final setting not established |
| Automated response | Configuration not shown |
| Selected workspace | Not displayed in rule screenshots; verify `sentinel-soc-lab` before testing |

The intended query groups by host/account/IP/test ID and applies `FailedAttempts >= 5`. The rule's >0 threshold operates on matching groups, not raw events. The editor and review show the beginning of the actual query but not all lines, so the intended five-event predicate is not independently verified as saved. The red editor underline in the early capture is not treated as a persistent validation error: the later review reports validation passed.

## Rule setup evidence

### E02-08 — General settings and MITRE mapping
The wizard shows Medium severity, Enabled status, Credential Access and selected T1110. The description specifies the intended five-event threshold and ten-minute window.

![MITRE selection and severity](../evidence/phase-02/08-scheduled-mitre-severity.webp)

### E02-09 — Rule query editor
The visible query begins with Syslog, ten-minute lookback, SOC_LAB and failed_auth filters, and the beginning of entity extraction; the bottom portion is not visible.

![Partial rule query](../evidence/phase-02/09-scheduled-query-editor.webp)

### E02-10 — Entity mapping
Three entity mappings are configured according to the table above.

![Entity mapping](../evidence/phase-02/10-scheduled-entity-mapping.webp)

### E02-11 — Custom details
The user-defined key is `TestID` (capital D), mapped to column `TestId`, and `FailedAttempts` maps to the corresponding column.

![Custom details](../evidence/phase-02/11-scheduled-custom-details.webp)

### E02-12 — Query scheduling
Automatic start, five-minute execution interval, ten-minute lookback.

![Query scheduling](../evidence/phase-02/12-scheduled-query-interval.webp)

### E02-13 — Alert threshold and grouping
Greater than zero query results; one alert per returned event/result. A single qualifying aggregated group is intended to produce an alert on a matching run.

![Alert threshold and event grouping](../evidence/phase-02/13-scheduled-alert-threshold-grouping.webp)

### E02-14 — Suppression
Suppression is off; the results simulation is not shown as executed. Overlapping lookback windows may result in repeat alerts and should be documented.

![Suppression](../evidence/phase-02/14-scheduled-suppression.webp)

### E02-15 — Incident creation
Incident creation is enabled in the wizard. The portal notes Defender correlation may link alerts or merge incidents regardless of the configured alert grouping. The lower grouping toggle is partly clipped; no final setting or actual incident correlation is established.

![Incident setting](../evidence/phase-02/15-scheduled-incident-settings.webp)

### E02-16 — Wizard review validation
Validation passed. The rule has the expected full name, description, Medium severity and Enabled state.

![Review validation passed](../evidence/phase-02/16-scheduled-review-validation.webp)

### E02-17 — Enabled rule inventory
Subsequent inventory shows one active medium-severity rule, a scheduled rule icon, truncated matching name and Enabled status. Together with the wizard review, this supports successful creation. No successful rule run is visible.

![Active rule inventory](../evidence/phase-02/17-scheduled-active-inventory.webp)

Ten distinct screenshots retained from thirteen supplied; the initial zero-rule view, redundant general screen and redundant severity dropdown omitted. No sensitive identifiers observed; screenshot pixels preserved, metadata stripped.

## Formal test plan (not yet executed)

1. Reopen the saved rule in the intended workspace and verify all query lines, especially `FailedAttempts >= 5`, and the configured settings. Document the actual persisted workspace/configuration.
2. Generate three synthetic `AUTH-NEG-001` events and verify ingestion and distinct attempts. Allow the rule to evaluate the relevant window; confirm successful evaluations and absence of matching alert for that test ID.
3. Generate six synthetic `AUTH-POS-001` events under a separate test ID. Verify the six ingested records and a matching alert with expected entities, custom details and incident association.
4. Document actual outcomes, duplicate/overlap behavior, and timings without inferring them from configuration alone. Disable the rule when no longer needed.

References: [Microsoft Learn — Scheduled analytics rules](https://learn.microsoft.com/azure/sentinel/detect-threats-custom), [entity mapping](https://learn.microsoft.com/en-us/azure/sentinel/map-data-fields-to-entities), [MITRE ATT&CK T1110](https://attack.mitre.org/techniques/T1110/).
