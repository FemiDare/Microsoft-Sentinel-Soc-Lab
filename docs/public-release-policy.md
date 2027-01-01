# Confidentiality and public-release policy

## Scope

This repository is a public portfolio of personally owned, authorized lab activity. It must not contain employer, customer or third-party confidential data. The public project should demonstrate the workflow without exposing credentials or identifiers needed to access a real environment.

| Retain | Redact or exclude |
| --- | --- |
| Synthetic test markers/accounts, documentation-range addresses, rule queries, result counts, severity, relevant UTC times, case numbers, lab aliases, technical outcomes and author attribution | Credentials, tokens, keys, secrets, real account/tenant/subscription/object identifiers, private endpoints, unrelated network addresses, raw event exports, payment details, personal and employer information |
| Relevant source screens with only necessary context | Full-screen captures with unrelated desktop/browser content; raw originals and pre-redaction images |
| Redacted query logic and exact evidence references | Actual resource IDs, credential-bearing exports, unrestricted audit logs |

## Release checks

1. Save raw originals privately, separate from public Git; do not fabricate or reconstruct missing screens. Redact using irreversible opaque masks or cropping and remove metadata; keep relevant data visible and record the redaction in the evidence register.
2. Review screenshots at native resolution where sensitive fields may appear. Use OCR pattern checks and image metadata inspection as a supplementary safeguard, not proof of absence. Review text, filenames, configuration and historical reachable Git content before publication.
3. Generate SHA-256 manifests from the final public evidence bytes, validate all internal links and distinguish actual results from intended instructions.
4. Review changes and unresolved gaps with the owner. Verify current branch head before applying an approved commit. Publish only the sanitized version.
5. Recheck GitHub-rendered files and evidence paths after the commit. Do not change repository visibility, rewrite history or remove historical evidence without separate approval.
6. If sensitive material is found in public history, notify the owner, assess exposure, rotate/revoke any relevant credentials, and plan an authorized history-remediation or private-archive/public-edition workflow. Deleting a current file and adding .gitignore do not remove previous commits or copies.

The existing public repository is not a guarantee of clearance. The [review record](review-record.md) documents checks and their limits; only the owner can attest to the full context. See [review status](publication-checklist.md) and [integrity process](evidence-integrity.md).
