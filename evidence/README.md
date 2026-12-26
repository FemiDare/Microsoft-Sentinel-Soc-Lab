# Evidence collection

Add your own sanitized evidence here after executing each step. Do not create fake screenshots or fill in results before testing.

Suggested file names:

| ID | Artifact |
| --- | --- |
| E01 | 01-arc-ama-status.png |
| E02 | 02-dcr-configuration.png |
| E03 | 03-syslog-ingestion.png |
| E04 | 04-kql-baseline.png |
| E05 | 05-scheduled-rule.png |
| E06 | 06-scheduled-test-results.png |
| E07 | 07-authentication-incident.png |
| E08 | 08-nrt-rule.png |
| E09 | 09-nrt-test-results.png |
| E10 | 10-auth-incident-investigation.png |
| E11 | 11-privilege-incident-investigation.png |
| E12 | 12-automation-rule.png |
| E13 | 13-automation-result.png |
| E14 | 14-cost-and-teardown.png |

Before committing:
- Mask tenant/subscription/resource IDs, email addresses, tokens, credentials, private hostnames, actual IP addresses, billing and employer details. Never collect employer data.
- Keep timestamps, relevant query logic, test IDs, results, and synthetic marker visible. Explain redactions and use stable aliases across screenshots.
- Verify synthetic IPs use documentation addresses, and that no real client or employer data is in the images.
- Prefer sanitized small screenshots and short redacted text excerpts. Do not upload raw PCAPs, full log exports, credentials, VM images or billing records.
- Update the validation log with the actual observation and relative evidence path. Only promote the repository to public after review.
