# Secure Vibe Coding Checklist

> Optional, risk-based review aid for security-sensitive work. Complements the VCES Standard; it is not a certification or replacement for domain security skills. Skip irrelevant items with a reason, and record evidence.

## 1. Scope and trust boundaries
- [ ] Identify sensitive assets/data, users, trust boundaries, externally reachable components, and applicable abuse cases.
- [ ] Confirm project constraints, deployment context, and approval boundaries.

## 2. Implementation controls
- [ ] Verify server-side authentication and object/action/tenant authorization; test permitted and denied access.
- [ ] Validate untrusted input; check injection, unsafe output, database queries, and process invocation.
- [ ] Review uploads for authorization, size/type/content, storage isolation, and non-executable handling.
- [ ] Review URL fetching/SSRF restrictions, redirects, DNS resolution, and egress controls where applicable.
- [ ] Keep secrets out of source, prompts, logs, browser bundles, and artifacts; review dependency provenance and vulnerabilities.
- [ ] Verify public exposure, least privilege, TLS/session/debug settings, and isolation of databases, caches, queues, and admin interfaces.
- [ ] Review privacy, data minimization, retention, deletion, and audit requirements.
- [ ] Verify money/exact-quantity math uses decimal or minor-unit arithmetic with one defined discount/tax/rounding order; confirm retried or double-submitted operations are idempotent and cannot create duplicate transactions.
- [ ] Verify offline behavior where connectivity is unreliable: core flows work or degrade honestly, unsynced state is visible, sync retry cannot duplicate, and conflicts cannot silently lose data.

## 3. Verification and recovery
- [ ] Run relevant negative security tests, regression checks, scans, and build; clearly record checks not run.
- [ ] Verify data migrations, backup/restore, rollback, and recovery readiness where applicable.
- [ ] Review the complete diff and resolve release-blocking findings; document authorized disposition for remaining risks.
- [ ] Confirm the deep-finding pass (dead/duplicate/over-engineered code and bugs in touched scope) was run and each finding verified against the code before fixing.
- [ ] Verify phone widths (360/390/430px) plus desktop regression, touch targets ≥44px, and record device-only checks as not run until a real-device test passes; do not call the version Stable before that test.
- [ ] Run the target user's complete daily workflow end to end (not only isolated features) and record the exact flow and result.
- [ ] Confirm testing standards (Section 9): strategy matches assurance level, must-test areas covered (money, idempotency, denied access, migration/restore, offline), regression test per fixed defect, deterministic tests with synthetic data, skipped/not-run checks listed with reasons.
- [ ] For standing-envelope batches, confirm the automated loop ran in order (Section 12): deep finding, two independent reviewer lanes on different angles (threat/use-case/data/failure/platform/time), one lane where level scaling permits, or disclosed fallback, fix, fixed-scope re-review/detail verify, full tests, smoke test, green-gate merge/release, one final report with collaborator disclosure.

## 4. Evidence record

| Control / finding | Result (Pass / Fail / N/A / Not run / Blocked) | Evidence or reason | Owner / follow-up |
|---|---|---|---|
| | | | |

Do not claim security from a checklist or scan alone. Record actual scope, evidence, limitations, and residual risks.
