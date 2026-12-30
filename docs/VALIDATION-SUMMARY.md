# VCES Validation Summary

Anonymized evidence from applying VCES to real projects. Project-specific records stay with their projects (see README); this page summarizes outcomes, costs, and lessons so adopters can judge whether the Standard works in practice, not only on paper. Entries are maintainer-reported from private project records and are not independently auditable from this page; figures are as recorded at the time, with dates, and unverified items are named as such.

## Case 1 — Small-shop POS app (Android + Windows, Myanmar market), Dec 2026

A vibe-coded point-of-sale/inventory app for small shops, built and maintained by AI agents under VCES with a standing envelope and the Section 12 automated loop. Assurance level: Standard.

**What the loop caught (project-record findings, verified against the code before fixing, 2026-12-26 to 2026-12-28)**
- Review lanes (different models reviewing the same diff in parallel; blind-first-pass separation was not recorded for these early batches, so independence is partial by the current Section 12.2 definition) repeatedly found defects the implementer missed, including a cached-export data leak after admin logout (High), XSS and audit-log gaps, and a mobile alerts panel clipped off-screen.
- A deep-finding pass on 2026-12-28 reported no High issues and roughly 400 lines safe to remove plus ~366 lines to remove after checking — a cleanup backlog instead of guesswork. Cleanup decision was still pending at last record.
- Test count grew with each batch (144 → 163 tests across three consecutive batches on 2026-12-26/27) while the loop required tests with the change and a full-suite run before release.

**Costs (recorded per batch)**
- Review lanes were cheap relative to the defects caught: typical documentation/standard reviews cost 0.5–1.1 AI credits or ~10k–30k tokens per lane; code reviews were higher but still small against a release cycle.
- One lane exhausted its weekly quota mid-batch; the designated fallback lane took over without stalling the batch (Section 12.3). Provider rate limits stopped that lane; no account rotation was used.

**What did not work / lessons**
- Release churn: several patch versions shipped in single days before device proof existed. Lesson recorded in the Standard: batch findings into one loop, check with the owner before minor-fix releases, and never call a version Stable before the real-device test (Sections 3.5, 12.2).
- Emulator/VM smoke tests passed while real-device issues (native startup crash on one phone model, touch-target and width problems) only appeared on hardware. Lesson: device-only checks are listed as not run until performed on a real device.
- Money, offline, and real-use flow gaps were found by use, not by the original standard text; they became Sections 7, 8, and 9 requirements in v1.2.0.

**Status at last record:** latest batch released for owner device test; not yet Stable. Device-test outcome pending — this summary will be updated when it is recorded, not assumed.

## Case 2 — Web shop app with offline sync, Dec 2026

A second, different project applied VCES from this repository through an AI coding environment (owner-directed, 2026-12-30), updating its governance documents from VCES v1.0.0 to v1.2.0 at the Production assurance level. Only documentation was changed; no dependencies or application source were modified in that pass.

**What the application produced (owner-reported run summary, 2026-12-30)**
- Anchored health score 62.5/100 — Needs improvement (provisional), explicitly marked Not Release Ready instead of claiming Stable.
- Dependency audit findings surfaced with severity and scope: 5 open advisories, including a critical dev-server-only issue, a high runtime issue, and a high runtime spreadsheet-library issue with no upstream npm fix available — left for an owner decision rather than silently accepted.
- Not-run checks named explicitly: real-browser storage/multi-tab tests, physical device/printer checks at 360/390/430px, load benchmarks, and host OS/kernel patch checks.
- Existing evidence kept visible: 43/43 tests passing, lint, production build, and runtime smoke checks passing at the time of the run.

A follow-up evidence prompt (2026-12-30) added detail: earlier sync-integrity stages were fixed and test-verified under the Standard (server sync journal/backup, authoritative local baseline with idempotent reconciliation, a sync race — Critical/High, Sections 6.2–6.3, 7, 8), while open items include floating-point money math (Medium, Section 7), a missing double-tap idempotency key, and a legacy password-hash cost (Low). Per-area health ratings: Architecture 4, Code quality 4, Functionality 3, Security 2, Testing 3, Documentation 4, with Performance and DevOps Not Assessed. Friction reported: the Section 7 minor-unit rule against a whole-unit currency, host patch assessment impossible from inside a container (Sections 6.5–6.6), the device gate guaranteeing an agent alone cannot declare Stable, and the released-version versus unreleased-rubric split.

**Lesson:** applying the Standard to a project it was not written for produced an honest provisional score, a blocked release claim, and a concrete owner decision list — in this run the evidence-honesty and not-run reporting rules were applied as written. The project remains not Stable at last record, with advisory disposition and the not-run checks still open.

## Case 3 — Browser-only POS app in an AI coding environment, Dec 2026

The Standard was applied from this repository inside a hosted AI coding environment with no Git/CI access (owner-directed, 2026-12-30), at the Standard assurance level with the Section 3.1 reasoning recorded in the project. A follow-up evidence prompt produced a detailed self-report; figures below are that report's claims, not independently re-verified.

**What the application produced**
- Findings fixed with severity (Standard mapping shown for the High items): 2 High (statement-of-account balances including voided-invoice payments, Sections 7/9.2; backup-restore validation gaps and an unpersisted restore audit log, Sections 6.2/6.3/7), 5 Medium (spreadsheet-import NaN/size caps, demo-login gate ignored, local auto-backup silencing the off-device reminder, checkout/edit validation and idempotency gaps, cash-on-delivery collection on returned deliveries), 1 Low, and 1 Informational item documented rather than refactored (client-only role checks and a non-cryptographic password-hash fallback on plain HTTP).
- Money/validation rules centralized into one domain module; automated tests added (12/12 passing), lint and production build passing, no dependencies added.
- Anchored health score 47.5/100 — Critical, provisional (two areas Not Assessed, 20% weight excluded), explicitly Not Release Ready. Not-run checks named: visual/responsive widths, end-to-end daily workflow, real-device acceptance, integration tests, dependency audit, independent second-lane review.

**Friction reported by the applying agent**
- Server-side security rules (Sections 6.1–6.3) have no explicit proportionate exception path for a client-only multi-role app.
- Git/CI-centric sections (10, 12) cannot be followed verbatim in a hosted AI workspace; the automated loop and independent reviewer lanes are not possible for a single agent, so it fell back to the Section 4 lifecycle.
- Strict health anchors scored the project Critical immediately after fixing High findings, which can mislead without the not-run context.
- The Standard's breadth forced a minimal subset choice to avoid over-documenting.

**Status at last record:** not Stable; real-device acceptance and the not-run checks remain open.

## Case 4 — Offline-first browser POS app in an AI coding environment, Dec 2026

A second hosted-AI-environment application (owner-directed deep evidence prompt, 2026-12-30), Standard assurance level, read-only pass — no code modified. Figures are the applying agent's self-report, not independently re-verified.

**What the application produced**
- Anchored health score **60.0/100 provisional** (DevOps Not Assessed), explicitly Not Release Ready. The deep pass *lowered* the score from an earlier 73.3 provisional after uncovering open defects the first pass missed — the conservative-anchor rule working as written.
- 3 open High findings with Standard mapping: storage writes silently swallowed on quota failure, confirming unsaved state (Sections 7/8); editing received/cancelled purchase orders without stock adjustment (Section 7); backup export actions missing the permission check the restore action has (Section 6.1). Mediums included stale-closure races, referential-integrity gaps on delete, missing SKU uniqueness, seeded demo accounts staying active after setup, partial bilingual UI with no language toggle (Sections 3.5/12.7), and a 14×14px touch target against the 44px guideline.
- Evidence kept visible: 17/17 tests, type check clean, production build, dependency audit 0 Critical/High, live browser smoke across 8 modules in light/dark, checkout persistence across reload, and dashboard/report figures reconciling exactly. Not-run list named: mobile navigation for most modules, real devices, printer/scanner, storage-quota exhaustion, multi-tab conflicts, offline service-worker reload, keyboard/screen-reader audit, independent review.

**Friction reported:** permission checks on helper actions are easy to forget under the client-only exception; no Git/CI/reviewer keeps DevOps Not Assessed; audit examples assume one package manager; the 44px guideline trades off against dense data toolbars; intentionally mixed-language labels leave pass/fail unclear under the language-consistency rule; released-version versus unreleased-rubric ambiguity when fetching the Standard.

**Lesson:** a deeper second pass on the same project found High defects the first pass scored past, and the rubric forced the score down instead of letting the earlier figure stand. **Status at last record:** not Stable; High/Medium fixes and real-device sign-off open.

## How to add a case

Keep it short and evidence-based: project type and assurance level, what the loop caught, recorded costs, what failed or surprised, and current status with unverified items named. Anonymize customer/personal data and private repository details; name cases by app type, not project name. Negative results and false positives belong here too; a summary with only successes is marketing, not validation.
