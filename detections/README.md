# Detection engineering

Both rules are intentionally scoped to labeled synthetic lab telemetry. They demonstrate KQL rule logic, thresholding, entity mapping, test isolation and validation. They are not production-ready detection rules.

| Rule | Configuration | Positive control | Negative control |
| --- | --- | --- | --- |
| [Repeated failed authentication](01-repeated-failed-authentication.kql) | Every 5 min; 10-min lookback; count ≥5 by Computer/Account/SourceIP/TestId; Medium; T1110 lab mapping | AUTH-POS-001: six source and cloud records; two distinct alerts across overlapping windows | AUTH-NEG-002: three matching records; zero matching alerts observed; both covering health windows yielded zero results/alerts |
| [Simulated privileged access grant](02-privileged-access-grant.kql) | NRT; source marker and grant action; High; T1098 lab mapping | PRIV-POS-001: one source and cloud record; one High alert with exact incident linkage | PRIV-NEG-001: one review record; zero matching alerts observed |

## Test quality and limitations

The first negative test, AUTH-NEG-001, reused a test ID; six events grouped together and the rule correctly matched. The isolated retest was AUTH-NEG-002. Positive scheduled overlapping windows created two distinct alerts, each linked to an incident, not a duplicate record of one alert. Historical health window coverage cannot establish exactly which records were available at execution time.

The NRT rule's positive control validates marker-based detection, not a real privilege grant. A separate SOAR-POS-001 positive case validates the tag and playbook on a fresh incident. Detection severity is configured severity, not evidence of a real compromise.

- [Scheduled rule and investigation](../docs/phase-02-scheduled-detection.md)
- [Positive scheduled validation and KQL](../docs/auth-pos-001-positive-detection-validation.md)
- [NRT rule and health verification](../docs/phase-03-nrt-detection.md)
- [SOAR validation](../docs/phase-04-soar-validation.md)
- [Query index](../docs/query-index.md)
- [Validation log](../docs/validation-log.md)
