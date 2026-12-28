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

## How to add a case

Keep it short and evidence-based: project type and assurance level, what the loop caught, recorded costs, what failed or surprised, and current status with unverified items named. Anonymize customer/personal data and private repository details. Negative results and false positives belong here too; a summary with only successes is marketing, not validation.
