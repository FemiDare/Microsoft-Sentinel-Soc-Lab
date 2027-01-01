# Evidence integrity and verification

The [human-readable register](../evidence/README.md) maps evidence IDs to source screenshot descriptions, phase and review status. The [machine-readable register](../evidence/evidence-register.csv) additionally records the relative file path, size and SHA-256 digest of each packaged screenshot. Missing artifacts have no fabricated path, size or digest. The [SHA-256 manifest](../evidence/SHA256SUMS.txt) covers only packaged source screenshots; the architecture diagram is an explanatory artifact, not source evidence.

From the repository root:

```sh
cd evidence
sha256sum --check SHA256SUMS.txt
```

All listed screenshots must return OK. A hash authenticates the byte identity of a given public file version, not the event represented, the original acquisition or a signed chain of custody. Redaction or re-encoding changes that hash; regenerate both the manifest and register from the final sanitized bytes and document why the change occurred.

The original evidence paths and identifiers were preserved. Any recovered screenshot must be an actual original supplied by the lab operator, reviewed and sanitized, and described in the register. Illustrations and diagrams must never be represented as captured evidence.

See [public-release policy](public-release-policy.md), [selected evidence](../evidence/selected-evidence.md), and the [acceptance checklist](publication-checklist.md) for the review scope and remaining gaps.
