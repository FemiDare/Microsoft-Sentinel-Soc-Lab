# Project acceptance and publication checklist

Technical validation has been completed in the authorized lab. The proposed documentation and selected sanitized images must be reviewed before repository changes or public release. The following checkpoints preserve the original README's 23 criteria.

- [x] Confirm local Linux VM, Azure Arc connectivity and local AMA service status.
- [x] Verify AzureMonitorLinuxAgent extension provisioning.
- [x] Verify lab cost controls (saved $5 monthly budget / alert configuration; delivery not tested).
- [x] Verify DCR deployment, machine association and target workspace.
- [x] Verify saved Syslog facilities/severity (AUTH/AUTHPRIV INFO; other visible rows None).
- [x] Generate a benign local marker and retrieve a matching Syslog record in a cloud query.
- [x] Verify the matching record with the intended workspace selected in Advanced Hunting.
- [x] Run an initial KQL baseline by facility and severity for UbuntuVM.
- [x] Inspect individual authentication-facility records and interpret a sampled CRON event.
- [x] Generate preliminary synthetic failed-authentication telemetry and verify matching count in Sentinel.
- [x] Extract account, source IP, test ID and distinct attempt numbers from synthetic Syslog messages.
- [x] Create a scheduled authentication analytics rule and confirm wizard validation and enabled rule inventory.
- [x] Confirm the saved five-event threshold and rule interval/lookback.
- [x] Verify the complete saved query and intended rule workspace; obtain an isolated negative retest and positive test with successful rule evaluation and matching alert/incident evidence.
- [x] Validate NRT detection with a separate synthetic test.
- [x] Observe the first scheduled alert and associated incident with host and account entities.
- [x] Verify source IP mapping and inspect the alert's own six-event result and incident timeline.
- [x] Confirm alert attribution to AUTH-NEG-001 in the expanded query result.
- [x] Complete the formal detection tests.
- [x] Complete at least two written lab case investigations (three case reports now drafted).
- [x] Demonstrate a scoped incident automation rule.
- [ ] Review costs, stop unnecessary collection and sanitize evidence (cost / technical pause verified; sanitization, missing final shutdown-result image and owner review gated).
- [ ] Review all claims and publish the repository and links only after completion.

## Release process

1. Review updated README, docs, KQL and selected images. Verify any private identifiers or account information are absent; review historical images and entire Git history separately before public exposure.
2. Approve content explicitly. Recheck main for upstream changes before applying the overlay; open a PR or use the user's approved commit workflow.
3. Verify paths rendered by GitHub, no broken internal links, and no unintended claim of production/employer experience.
4. Keep repository private until the owner explicitly approves visibility change. A private repository link will not be visible to recruiters without access.
5. Only after publication approval, pin project and update GitHub profile README/CV with the visible project link.

No actual visibility change, merge or publication is implied by this document.
