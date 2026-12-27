# Defender unified RBAC — access and incident-management troubleshooting

**Observed:** 27 December 2026, personal Sentinel lab; recovered incident visibility and demonstrated persisted incident management. This is a case-specific troubleshooting record, not a claim of independently isolated root cause or production least privilege.

## Symptoms and independent checks

- E03-39–40: Defender incident and alert queues showed zero results (incident lookback one week, alert range not fully visible). An empty queue alone is not evidence of absence of incident data.
- E03-41: Azure Logs `SecurityIncident` query in the intended workspace returned four latest incident records:

| Sentinel IncidentNumber | ProviderIncidentId (Microsoft XDR) | Severity | Status at capture |
| ---: | ---: | --- | --- |
| 4 | 11 | High | New |
| 3 | 10 | Medium | New |
| 2 | 9 | Medium | New |
| 1 | 8 | Medium | Closed |

- E03-42: `sentinel-soc-lab` connected, Primary, Central India.
- E03-43: Azure IAM showed two inherited Owner assignments at subscription scope, one inherited Security Admin at management group scope, and zero deny assignments. This Azure role is not the same as the Entra Security Administrator directory role.
- E03-44–45: query and Azure incident view corroborated Sentinel #4 / XDR #11 with one alert and two entities. Do not publish full IncidentUrl; identifiers and personal account details are masked.
- E03-46: direct link to Defender XDR produced explicit role-based access denial.
- E03-47–49: Entra displayed a direct Global Administrator assignment and User type Member; the external-format UPN by itself is not proof of Guest user type.
- E03-50: Defender unified RBAC for Microsoft Sentinel showed the lab workspace Active (1 of 1).

## Observed change sequence

1. In Defender Permissions and roles, create custom role `LAB - Sentinel SOC Responder`, with description for scoped alert investigation, incident management and response in the lab workspace.
2. Security operations / Security data: Security data basics (read, automatically checked), Alerts (manage), Response (manage). No Authorization and settings or Data Operations permissions selected. E03-51–57 capture the role review, initial all-available data-source assignment, and successful creation.
3. Assign one lab operator under `LAB - SOC Responder Assignment`. E03-58–59 show the operator (masked), future sources unchecked, Microsoft Sentinel data collection `sentinel-soc-lab`, and initially selected Cloud Security and Microsoft Threat Intelligence sources. Remove those unrelated sources; E03-60 shows successful update and a blank Data sources column. E03-69 later shows Microsoft Sentinel as the role's data source and one user. The final data-collection selection was not independently recaptured after removing the unrelated sources.
4. E03-61: sign-in encountered AADSTS900561 (endpoint expects POST, received GET) at 13:19:59Z. Avoid reloading or bookmarking a transient authentication endpoint; retry from the normal portal entry point in a fresh session, select the intended directory/account, and allow permissions to propagate. Specific browser-session reset method was not captured; do not disclose diagnostic request or correlation IDs.
5. E03-62: recovered Defender queue showed XDR incidents 11, 9, 10, 8, consistent with the Azure inventory. E03-63–68 show alert details, incident graph, alert list and automatic correlation. Manage controls were initially greyed at capture; the later role inventory and successful manual changes (E03-69–79) establish working access.

## Validation and limitations

The user successfully assigned incident 11, added a case comment, classified it as expected security testing, resolved it and verified the linked alert resolution and audit trail. Azure Logs independently showed Sentinel #4 Closed, BenignPositive, SuspiciousButExpected (E03-80–81). See [CASE-002](../cases/incident-011-privileged-access-grant.md).

Role assignment and session recovery occurred in sequence; the experiment did not isolate effects of permission propagation, sign-in/session state or other administrative permissions. The operator still had broad existing rights (Global Administrator / Azure Owner); this is **a scoped custom role configuration**, not a verified least-privilege identity or permission boundary. For a stronger follow-up, use a dedicated non-admin lab identity, grant only the approved Sentinel collection and necessary permissions, retest read/manage and non-authorized actions, and document effective access. Do not remove administrative access or change production roles merely to replicate the lab.

All 88 screenshot references are indexed by [Phase 3 evidence](../evidence/README.md#phase-3--nrt-detection-and-case-002).
