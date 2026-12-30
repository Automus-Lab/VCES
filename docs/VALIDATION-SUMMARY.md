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

**Lesson:** applying the Standard to a project it was not written for produced an honest provisional score, a blocked release claim, and a concrete owner decision list — in this run the evidence-honesty and not-run reporting rules were applied as written. The project remains not Stable at last record, with advisory disposition and the not-run checks still open.

## How to add a case

Keep it short and evidence-based: project type and assurance level, what the loop caught, recorded costs, what failed or surprised, and current status with unverified items named. Anonymize customer/personal data and private repository details; name cases by app type, not project name. Negative results and false positives belong here too; a summary with only successes is marketing, not validation.
