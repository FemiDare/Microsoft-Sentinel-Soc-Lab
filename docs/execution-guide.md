# Implementation and documentation guide

**Environment:** personally owned Linux VirtualBox VM, existing Azure Arc/AMA configuration, Azure subscription and Microsoft Sentinel workspace.  
**Status:** technical validation completed; final evidence review and publication approval pending. Phase 1 foundational infrastructure is documented in [the environment setup record](phase-01-environment-setup.md). Every output below is an expected result unless recorded as observed in [the validation log](validation-log.md).

## 0. Define the scope and control costs

1. Reuse the existing VM, resource group, Log Analytics workspace and Sentinel deployment wherever possible. Do not create another VM or paid security product merely for this lab.
2. Use only your private lab tenant or a personally owned subscription and an isolated VM with outbound connectivity (VirtualBox NAT is suitable). Do not open SSH to the internet, connect employer machines, or collect employer logs.
3. In Azure Cost Management, review current charges and set a small budget and notification thresholds appropriate to your own spending limit. Budgets alert; they do not automatically halt all charges.
4. In the Log Analytics workspace, review **Usage and estimated costs** and set an appropriate daily cap if available. It is a safeguard, not an exact spending limit. It can be exceeded and resets daily; collection may be interrupted. Check the pricing for Sentinel, Log Analytics, retention, Arc-related services and optional Logic Apps before enabling them. Keep the Syslog table on the Analytics plan for scheduled/NRT rules.
5. Record your lab resource names using sanitized aliases, chosen region, VM OS and software version. Do not include secrets or real IDs in Git.
6. Save screenshots of the budget/cap with personal billing details masked. Set a time box for each lab session, and turn off collection when finished.

References: [Sentinel onboarding](https://learn.microsoft.com/en-us/azure/sentinel/quickstart-onboard), [Azure Monitor daily cap](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/daily-cap), [Azure Monitor cost optimization](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/best-practices-cost).

## 1. Confirm your existing lab

On the local Linux VM:

```bash
cat /etc/os-release
uname -m
sudo azcmagent show
sudo systemctl status azuremonitoragent --no-pager
```

The service name may vary by installation; if the command fails, inspect Azure Arc machine > Extensions and the AMA documentation before reinstalling anything. The Arc agent should be Connected, and the AzureMonitorLinuxAgent extension should have successfully provisioned. Check that the OS and architecture are supported; for new setup prefer supported Ubuntu LTS (e.g. Ubuntu 24.04). Do not assume Kali is supported; if your existing machine is Kali, check the supported list before rebuilding or troubleshooting.

Azure portal: **Azure Arc > Machines > your lab machine > Extensions**. Confirm the expected resource, region and workspace. Do not share machine IDs or agent enrollment details.

**Evidence E01:** local OS/agent status and Arc extension provisioning, masked.  
**Pass:** personally owned, supported machine, Arc connected, AMA present. If not, stop here and fix this first.

References: [AMA supported operating systems](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-supported-operating-systems), [AMA installation and management](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-manage).

## 2. Verify Sentinel and the Syslog data collection rule

1. In Azure portal, open **Log Analytics workspaces > existing workspace**. Confirm Sentinel is enabled and that you are in the correct subscription/directory. Check existing data collection rules before adding anything.
2. Prefer the [Microsoft Defender portal](https://security.microsoft.com/). If Sentinel is not already onboarded, review prerequisites and connect the existing workspace under **System > Settings > Microsoft Sentinel**. The exact navigation may differ by deployment. Use your lab roles, not a corporate account. Microsoft currently indicates the Azure portal Sentinel experience ends after March 31, 2027; Azure portal remains useful for Azure resource configuration.
3. In Sentinel **Content hub**, install/find the Syslog solution if not already installed. Navigate to **Configuration > Data connectors > Syslog via AMA > Open connector page** (or use the portal's search).
4. Inspect existing DCR associations. If one already collects auth logs to the correct workspace, reuse it. If not, create a dedicated lab DCR (suggestion: `dcr-soc-lab-syslog`) associated with the existing Azure Arc machine. Set the destination to your existing Log Analytics workspace. Choose Linux Syslog, facilities `auth` and `authpriv`, minimum severity **Warning** for this synthetic exercise. Warning includes more severe events; if you later need info/notice authentication records, change the level deliberately and monitor cost. Avoid broad collection of unrelated facilities.
5. Verify that the DCR exists, has the correct destination and association, and is not duplicated. Ensure the VM has an appropriate Syslog daemon, e.g. rsyslog, and outbound HTTPS connectivity. Follow the official Syslog via AMA instructions for daemon configuration; do not expose syslog or SSH publicly.
6. On the VM, send a benign test record:

```bash
logger -p authpriv.warning -t soc-lab 'SOC_LAB event=heartbeat test=PIPELINE-001'
journalctl -t soc-lab --since "10 minutes ago" --no-pager
```

If local journal access is unavailable, inspect the distro's logged output (e.g. auth.log if configured). Wait a few minutes for ingestion; open **Log Analytics workspace > Logs** and run [telemetry validation](../queries/01-telemetry-validation.kql). If using Defender Advanced Hunting, select the correct Sentinel workspace/table context. Use the exact table `Syslog` and expand the time picker if needed. First confirm raw telemetry; then filter the marker. If zero, check local log generation, VM power/network, Syslog daemon, AMA status, DCR association/facility/severity/destination, workspace/time range, and daily cap. Do not redeploy blindly.

**Evidence E02:** DCR configuration and Linux Syslog connector; **E03:** query result proving the marker reached Syslog.  
**Pass:** a real row with the expected `SOC_LAB` test ID and timestamp is visible.

References: [Syslog via AMA](https://learn.microsoft.com/azure/sentinel/cef-syslog-ama-overview), [Syslog schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/syslog), [Defender portal onboarding](https://learn.microsoft.com/en-us/azure/sentinel/microsoft-sentinel-onboard).

## 3. Practice KQL before creating detections

Run these independently in Logs:

```kusto
Syslog
| where TimeGenerated > ago(1h)
| take 10
```

```kusto
Syslog
| where TimeGenerated > ago(1h)
| summarize Events=count() by Computer, Facility, SeverityLevel
| order by Events desc
```

Observe the actual schema and timestamp fields, and explain `where`, `project`, `summarize`, `extract`, `count`, and `extend` in your own words. Use narrower query windows to limit scan costs. [The investigation query](../queries/02-investigation-timeline.kql) is a starter template, not a proven result.

**Evidence E04:** sanitized raw log and grouped query results.  
**Pass:** explain how the KQL filters and groups source records and confirm extracted fields.

## 4. Build and test scheduled analytics rule (repeated failed authentication)

This is a simulated credential-access scenario. No password guessing or SSH attack is needed; use clearly labeled synthetic messages. All test addresses come from the documentation-only 192.0.2.0/24 range.

1. In Logs, inspect [the scheduled rule query](../detections/01-repeated-failed-authentication.kql). It filters only the `SOC_LAB` marker and `event=failed_auth`, extracts user/source IP/test ID, counts events by host and test, and returns groups with at least five attempts. It uses a ten-minute lookback. Verify the syntax with actual Syslog data.
2. Before performing final validation, open **Investigation & response > Detection > Analytics** in the Defender portal (Azure portal: Sentinel > Configuration > Analytics). Select **Create > Scheduled query rule**.
3. Use these settings:
   - Name: `LAB - Repeated Failed Authentication`
   - Description: detects five or more simulated auth failures per host/user/source/test in ten minutes.
   - Severity: Medium; tactic Credential Access; MITRE ATT&CK T1110 (conceptual mapping for this simulated repeated authentication).
   - Query: paste file from detections folder; run every 5 minutes, look back 10 minutes, threshold greater than 0 results.
   - Entity mapping: Account > Name = AccountName; IP > Address = SourceIP; Host > HostName = Computer (verify identifier selector and actual data). Map only available, appropriate values.
   - Create incidents if available; use alert grouping if appropriate and note that overlapping lookback windows may yield repeat alerts. Keep enabled only while practicing. In the Defender portal, incident creation/correlation may be governed by the unified experience.
4. Run a **negative test first** on the VM:

```bash
for i in 1 2 3; do
  logger -p authpriv.warning -t soc-lab "SOC_LAB event=failed_auth user=lab-user src=192.0.2.23 test=AUTH-NEG-001 attempt=$i"
  sleep 1
done
```

Verify the three rows in Syslog with the investigation query (change test ID). The detection query should not return this group. Wait long enough for the rule schedule to evaluate before recording negative test results. A missing alert by itself is not sufficient; first prove ingestion.

5. Perform the positive test (different test ID):

```bash
for i in 1 2 3 4 5 6; do
  logger -p authpriv.warning -t soc-lab "SOC_LAB event=failed_auth user=lab-user src=192.0.2.23 test=AUTH-POS-001 attempt=$i"
  sleep 1
done
```

Confirm six source rows and the detection result. If records arrive late or duplicate, document actual count and adjust the configuration only with an explanation. Account for the built-in scheduling/ingestion delay. Check **Incidents** in the Defender portal; in the Azure portal use Sentinel > Threat management > Incidents. Query results alone do not prove an incident. Verify the alert and its actual incident relationship.

**Evidence E05:** scheduled query + rule settings; **E06:** negative and positive outcomes; **E07:** alert and incident (masked).  
**Pass:** positive group is detected; negative group does not trigger; mapped entities and incident are demonstrably correct. Repeat with new test IDs if needed.

References: [Scheduled rule creation](https://learn.microsoft.com/azure/sentinel/detect-threats-custom), [Entity mapping](https://learn.microsoft.com/en-us/azure/sentinel/map-data-fields-to-entities).

## 5. Build a near-real-time detection

1. Open the analytics page and select **Create > NRT query rule** if available.
2. Use [the NRT query](../detections/02-privileged-access-grant.kql), name `LAB - Simulated Privileged Access Grant`, severity High or Medium justified in your documentation, and Account/Host entity mapping. Conceptual tactic: Persistence; technique T1098 (account manipulation). This rule does NOT modify any real account.
3. NRT rules normally run at one-minute intervals and use a fixed lookback; do not configure a ten-minute filter. Confirm any current portal feature limitations. Enable incident creation where available.
4. Generate a distinct benign event after the rule is enabled:

```bash
logger -p authpriv.warning -t soc-lab 'SOC_LAB event=privileged_access action=grant role=admin user=lab-admin test=PRIV-POS-001'
```

5. Confirm the original record and the alert/incident. For a negative test, emit `action=review` instead of `action=grant` and a unique test ID (PRIV-NEG-001); confirm ingestion without a matching alert.
6. Record actual timestamps from the source log, ingestion if available, alert and incident. Calculate detection delay from actual UTC values, not guesses. NRT is not instantaneous; allow for ingestion and rule scheduling.

**Evidence E08:** NRT configuration and result; **E09:** positive and negative outcomes.  
**Pass:** prove the rule matched the grant scenario and not the review scenario. If NRT is unavailable, document why, use a clearly labeled scheduled alternative, and do not claim NRT validation.

**Observed Phase 3 result:** both controlled tests passed; exact rule/workspace identity, deduplicated alert and successful covering SentinelHealth windows verified. See [Phase 3 validation and query index](phase-03-nrt-detection.md). Use fresh IDs and run negative first, as in the recorded test. See [RBAC troubleshooting](defender-unified-rbac-troubleshooting.md) if the Defender incident or alert queues are unavailable.

Reference: [Near-real-time rules](https://learn.microsoft.com/en-us/azure/sentinel/create-nrt-rules).

## 6. Perform actual SOC triage and investigation

For each incident, use the following workflow and [case note template](../cases/incident-report-template.md):

1. Open incident; record incident title/ID (sanitize on publication), actual UTC times, severity and analytics rule. Assign yourself if appropriate.
2. Read the alert details and mapped entities. Determine which computer, account and test ID were involved.
3. Run the timeline query with the matching test ID, narrow the window, and reconstruct chronology. Distinguish the test event time, collection time and alert time. Check for related success or privilege events; do not assert compromise merely based on failures.
4. Validate the source IP is reserved for documentation, and the account/host are lab aliases. Confirm marker and test definition. Explain why this was a controlled simulation rather than a genuine compromise.
5. Assess severity and rationale, evidence, scope and limitations. Record potential remediation for a comparable real-world incident (e.g. verify account activity and MFA, escalate as policy requires) without changing real accounts or network settings.
6. Document a disposition such as authorized simulation and successful detection verification. Use the closest portal classification and clear closing comments; do not label it a genuine compromise.
7. Close the incident after completing the evidence and note. Create reports based solely on observed evidence. The completed authentication [CASE-001](../cases/incident-008-repeated-failed-authentication.md) documents AUTH-NEG-001 (reused test ID exceeded threshold); the completed [CASE-002](../cases/incident-011-privileged-access-grant.md) documents PRIV-POS-001. Separate AUTH-POS-001 incidents were New at capture; do not claim they were closed. Record any incident correlation/grouping or limitations.

**Evidence E10–E11:** sanitized incident timelines, entities, investigation logs and closing comments.  
**Pass:** two reproducible case reports that make clear what actually happened and what was simulated.

## 7. Configure incident automation

1. Sentinel > **Automation** (use search if needed) > **Create > Automation rule**.
2. Name `LAB - Tag New Detection Incidents`. Trigger: when incident is created. Scope/condition: only the lab analytics rule name(s); if that condition is unavailable in the portal, use an equally precise lab-only filter or test manually and document the limitation. Never apply to all enterprise incidents.
3. Action: add tag `SOC-LAB` or assign yourself as appropriate. Optional task list: review alert, validate entities, query supporting logs, document outcome. Choose a harmless supported action.
4. Save and run a fresh test with a new test ID. Verify the tag/task on the newly created incident and record rule execution evidence.
5. Optional: if the learning benefit justifies costs and permissions, create an incident-triggered Azure Logic Apps Consumption playbook using the Microsoft Sentinel incident trigger. Keep it non-destructive (e.g. create an investigation task). Grant only required permissions within your own lab resource group; use managed identity with appropriate scoped permissions where supported. Sentinel needs the Microsoft Sentinel Automation Contributor role on the playbook resource group to run it. Link via the incident automation rule, test one event, review run history and disable when done. Do not automatically block IPs or disable accounts.

**Evidence E12–E13:** automation settings, new incident showing automation action; optional actual run history.  
**Pass:** scoped automation visibly executed; optional playbook status clearly documented.

References: [Automation rules](https://learn.microsoft.com/en-us/azure/sentinel/create-manage-use-automation-rules), [Playbook permissions](https://learn.microsoft.com/en-us/azure/sentinel/automation/automate-responses-with-playbooks).

## 8. Manage spend and finish

1. Check Cost Management and Log Analytics Usage and estimated costs. Review billable Syslog volume:
```kusto
Syslog
| where TimeGenerated >= ago(24h) and _IsBillable == "true"
| summarize BillableMB=sum(_BilledSize)/1000000.0
```
This estimates this table's ingested billable volume, not your complete Azure bill. Record actual usage and costs if available; charges may lag.
2. Disable lab detection rules and automation/playbooks when done. Shut down the local VM or remove/pause only the dedicated lab DCR association if appropriate. Verify collection has ceased by checking subsequent log timestamps after pending ingestion clears. Do not remove unrelated shared rules or delete the workspace simply to stop a lab.
3. Complete the validation log with actual UTC times, counts and screenshots. Export sanitized rule configurations only after reviewing them for tenant/subscription IDs or secrets. Update README checkboxes based on evidence, not intent.
4. Review every file and screenshot for personal/tenant/employer data. Keep the repo private until safe. Once approved, publish the repo, pin it on GitHub, link it on the profile README and CV.
5. Possible CV bullet (only once validated): "Built a Microsoft Sentinel SOC lab integrating Linux telemetry via Azure Arc and AMA; developed and validated KQL-based detections, investigated simulated incidents, and implemented scoped incident automation." Replace with actual measured outcomes if documented.

## Suggested 5–7 study sessions

| Session | Deliverable |
| --- | --- |
| 1 | Cost controls, VM/agent checks, DCR and first Syslog proof |
| 2 | KQL practice, scheduled rule, positive/negative tests |
| 3 | NRT rule, testing and alert verification |
| 4 | Two incident investigations and case write-ups |
| 5 | Incident automation and optional playbook |
| 6–7 | Evidence review, reproducibility, cleanup, repository publication and CV update |

Do not rush ahead if a stage fails; diagnose and record it. Build the portfolio with real observations and sanitized evidence.
