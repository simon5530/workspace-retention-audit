# Release candidate acceptance

## Proposed final publication payload

- Destination/audience: ClawHub, public; publisher account to be verified before any upload.
- Slug: workspace-retention-audit (proposed; not reserved).
- Display name: Workspace Retention Audit.
- Version: 0.1.0.
- Summary: Read-only OpenClaw workspace inventory and evidence-based retention planning before cleanup or migration.
- License: MIT (draft; owner approval required).
- Files: SKILL.md, README.md, LICENSE, CHANGELOG.md, RELEASE-CHECKLIST.md, references/, scripts/workspace_inventory.py, tests/test_inventory.py, examples/REPORT.md and PUBLIC-MANIFEST.json. Final hashes are recorded in the manifest; private test logs and agent receipts are excluded.
- Excluded: real inventories, private reports, local paths/config, credentials, raw chats, test runtime outputs, package caches and Git history from the private workspace.

## Acceptance status

- Scope narrowed and portable documentation drafted: done.
- Helper and synthetic regression tests: 33/33 passed, 0 skipped, rerun by the coordinating agent on macOS with Python 3.9.6.
- Skill frontmatter: installed authoring validator passed. Source relative-resource check passed; packaging repeats this check.
- Main test execution and synthetic CLI smoke: passed; complete exit 0, partial depth bound exit 1, unsupported execute flag exit 2, target content/mtime/identity unchanged.
- Independent static review: initial hold for entry/depth ceiling, recognized-format coverage and example parity issues; fixes and four regression tests added. A fresh isolated verifier accepted the corrected snapshot for v0.1 read-only planning, with no remaining code blocker identified. This is not comprehensive security certification.
- Source privacy/link checks: no findings in the 11 source files under bounded pattern scanning plus manual review. This is not a universal secret detector.
- Packaging gate: exact-file allowlist, PUBLIC-MANIFEST.json hashes, ZIP path/type/CRC checks and rerun of packaged synthetic tests are required before delivery. Their execution result and archive digest belong in the delivery receipt, not an inference from this checklist.
- Linux execution: not_run.
- Windows: unsupported.
- Move/restore executor and live migration: not implemented / not_run.
- Public publication: not performed; final payload approval required.

## Local evidence boundary

This folder is an independent candidate, not an installed replacement for the private operating skill. Test fixtures are fabricated. A passed test demonstrates its encoded contract only; it does not prove lack of dependencies in a real workspace or safety of a future cleanup executor.
