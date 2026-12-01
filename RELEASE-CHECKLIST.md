# 1.0 release acceptance

This is a development candidate, not a publication receipt. Published 0.1.0 and its tag remain immutable.

## Scope

Stable read-only metadata inventory and evidence-based retention review planning. No body reads, network, mutation executor, automatic scheduling, runtime configuration changes or migration execution. Host tool policy stays authoritative.

## Evidence as of 2026-12-01

- Original 33 regressions, four helper-generation error-path regressions and 22 contract cases: **59/59 PASS**, 0 skipped, coordinating agent execution on macOS/Python 3.9.6; fabricated private-temp fixtures only.
- Installed skill authoring validator: PASS after keeping runtime compatibility in body text for the installed validator.
- JSON Schema draft-2020-12: installed jsonschema 4.21.1 meta-schema check PASS; six synthetic empty/regular/partial/special/link/rejected-root reports validated. This optional development oracle is not a runtime dependency. Schema shape validation alone does not establish path, arithmetic or cross-record semantic acceptance; those are checked separately.
- CI: https://github.com/simon5530/workspace-retention-audit/actions/runs/46585731301 succeeded on Ubuntu24.04/macOS15-Intel x Python3.9/3.12 before the additional special-file oracle regression. The initial macOS14 configuration was rejected before execution; the supported runner and Node24 action pins fixed that configuration issue. A subsequent 55-test candidate CI run also succeeded: https://github.com/simon5530/workspace-retention-audit/actions/runs/46586322138. Four further helper-generation branches were added from the complete review feedback; the final 59-test CI receipt is still required.
- Independent 1.0 static review found two blockers: excluded subtrees could still be enumerated, and live partial totals were called lower bounds. Documentation now prohibits containing-root scans when any subtree is excluded, and states totals are observations without a guaranteed current-size bound. A special-file gap-oracle regression was also added, followed by direct helper mocks for allocation_unavailable, inode_changed, directory_stat_error and directory_repeated. Final fix acceptance remains pending.
- Supplemental Skillspector 0.1 findings: 12 reviewed; static-import/stat-mock simplification and clearer scope/prohibitions prepared. Credential/config protection remains intact. No local-folder scanner is supported by the registry; no new scanner-clean claim.
- Final package exact-file allowlist, hashes, links, privacy scan, extracted-package tests: pending.
- Windows: unsupported. Live consumer/holder/reconstruction checks, OS sandbox certification, restore/move/migration: not implemented or not_run.

## Publication gates

- Source currently MIT; registry platform requires MIT-0. Explicit owner license decision is pending. No silent relicensing.
- Candidate payload/version/destination, final independent review and platform receipts must be accepted before tagging/upload.
- Do not claim a candidate is a published 1.0; do not call a pending platform scan complete.
- Real inventories, private logs, home paths, credentials, raw chats, runtime fixtures/caches and private workspace Git history are excluded.

## Public destination

Existing GitHub repository: https://github.com/simon5530/workspace-retention-audit
Existing registry owner/slug: simon5530/workspace-retention-audit
Planned version: 1.0.0. Final license/package not yet approved.
