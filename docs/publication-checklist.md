# Project acceptance and publication checklist

**Technical validation:** completed 27 December 2026. **Repository visibility at review (1 January 2027):** public. The 23 original acceptance criteria are preserved below; publication status is distinct from evidence completeness. The refined portfolio is a documentation review, not a new lab execution.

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
- [x] Review costs, stop unnecessary collection and sanitize evidence (cost / scoped technical pause verified, final shutdown-result screenshot recovered; targeted confidentiality review completed, subject to stated limitations).
- [x] Obtain owner approval of the refined public edition with documented gaps and confidentiality review limitations (1 January 2027).

## Publication review and release process

The repository was already public at the time of this review. The initial release-gate wording is retained in the [previous portfolio summary](portfolio-history.md) and Git history. No new visibility change is requested.

- Owner approved the proposed public-edition refinements on 1 January 2027 before committing.
- Confirm no upstream changes and verify GitHub paths after publication.
- Preserve the open verification items as limitations until independently verified. Five previously missing source captures have been recovered; full run identifier equality remains unverified. Do not imply every historical artifact is safe.
- Keep actual credentials and raw data outside Git, following the [public-release policy](public-release-policy.md).

See the [review record](review-record.md) for checks performed. See the [technical limitations](technical-limitations.md) for open evidence and technical items; [evidence integrity](evidence-integrity.md) explains the verification method.
