# Changelog

All notable changes are recorded here. VCES uses Semantic Versioning for normative requirements.

## [Unreleased]
- Case 4 friction fixes: recorded mixed-language pattern passes when uniform (Section 12.7); helper actions (export/backup/import/print/bulk) carry the same authorization check as primary actions (Section 6.1); browser-local storage write failures must fail loudly with a quota path and defined cross-tab conflict behavior (Section 8).

### Added
- Validation-friction fixes: client-only security exception path (Section 6.1), hosted AI environment applicability by outcome (Section 10), whole-unit currency wording (Section 7), and health-score context plus rubric-version labeling (Engineering Health Check).
- Micro-fix churn prevention framework (Section 12.7): six root causes and six layers — surface inventory, single source, defect-class classification, same-class sweep and batching, evidence-based verification with test-state restoration, and closure criteria with owner-found-defect metrics. Generic across app types, scaled by assurance level.
- Third validation case in `docs/VALIDATION-SUMMARY.md`: browser-only POS app applied in a hosted AI coding environment (2 High / 5 Medium findings fixed, 47.5/100 provisional, Not Release Ready), including friction the applying agent reported with client-only security rules, Git/CI-centric sections, and strict health anchors.
- Second validation case in `docs/VALIDATION-SUMMARY.md`: a different project applied VCES v1.2.0 at Production level, producing a provisional 62.5/100 score, Not Release Ready status, named not-run checks, and an owner decision list for open dependency advisories.
- Engineering Health Check rating anchors (evidence-based 0–5 definitions, claim-without-evidence cap) and Not assessed treatment (provisional normalized score, capped classification, gaps listed).
- Reviewer independence definition in the automated loop (Section 12.2): non-author reviewer, diff-and-requirements review, blind first pass between lanes, same-model second session is not independent, disclose when independence is unavailable.
- Anonymized validation summary (`docs/VALIDATION-SUMMARY.md`) with real-project outcomes, recorded costs, and lessons; linked from README.
- Recommended example security tools table in the security-testing skill (OSV-Scanner/native audit, Gitleaks, Semgrep CE, Dependabot/Renovate; Production adds Trivy, OWASP ZAP, Syft + Cosign, CodeQL where licensing fits), with maintenance/license caveats. Examples only; the Standard remains tool-agnostic.
- Prevention-by-structure day-0 checklist (Section 12.6): shared UI components/tokens, DOM/UI tests from day 0, upfront use case/threat model, global-change rule with asset versioning, collect-first/freeze gates.
- Fix-without-new-defects rules (Section 12.2 steps 5–6): root-cause-scoped fixes, no unchecked global/shared changes, adjacent-area impact list and verification, measurement-based consistency checks, regression test per fixed defect.
- Streamlined loop (Section 12.5): eliminate relay/confirm steps (per-step approval, owner-fetched status, per-fix releases, parked findings, backlog re-listing, duplicate reports) while keeping quality gates.
- Multi-angle review (Sections 4.2, 12.2): state use case/threat model before deep finding; reviewer lanes take different angles (threat, use case, data, failure, platform, time) instead of both reviewing only the touched scope.
- Testing design and AI-generated test rules (Section 9.4): requirement-based design techniques, mandatory negative testing, verifying AI tests actually detect failure, contract testing; testing references (ISO/IEC/IEEE 29119, ISTQB, Pact) added to the engineering mapping.
- Testing standards (Section 9.1–9.3): test strategy by assurance level, must-test areas (money math, idempotency/duplicates, denied authorization, migration/backup/restore, offline sync, upgrade data preservation, regression test per defect), and test quality rules (deterministic, synthetic/anonymized data only, outcome assertions, flaky-test handling, honest not-run/skip reporting, realistic data volume). Testing skill and checklist updated to match.
- Engineering standards mapping (`docs/ENGINEERING-STANDARDS-MAPPING.md`): informative crosswalk to C4/ADR, Google Engineering Practices, Playwright, WCAG 2.2, Material/HIG/heuristics, Google SRE, OpenTelemetry, OpenAPI, DORA, SemVer, Keep a Changelog, Conventional Commits, Diátaxis, and Twelve-Factor, each mapped to VCES sections and applicability. References are guidance, not mandatory requirements.

## [1.2.0] - 2026-12-28

Includes the previously proposed 1.1.0 security refinement, which was never published separately, plus the standards and automated loop method added since. New backward-compatible requirements, so a MINOR release.

### Added
- Money/transaction integrity (Section 7): exact decimal/minor-unit arithmetic, one defined discount/tax/rounding order, and idempotency so retries or double-submits cannot create duplicate transactions.
- Offline behavior (Section 8): core flows work offline or degrade honestly, visible unsynced state, duplicate-safe sync retry, and conflict handling that cannot silently lose data.
- Device/mobile test gate (Section 3.5): for phone-targeted interfaces, 360/390/430px widths (or project-recorded supported widths) plus desktop regression, ≥44px touch targets, and no Stable claim before a real-device test; device-only checks reported as not run. Section 3.5/3.6 heading order corrected.
- Deep finding as an explicit batch step (Section 4.2): dead/duplicate/over-engineered code and bug hunt over the touched scope, findings verified against the code and batched into the same loop.
- Real-use flow test (Section 9): the target user's complete daily workflow exercised end to end before release/Stable.
- Assurance-level selection criteria and minimum profiles (Section 3.1, Adoption Guide): highest applicable factor decides Basic/Standard/Production, recorded with reason and re-evaluated on change; automated loop depth scales with level and the standing envelope is explicitly optional.
- Automated loop method (new Section 12; Documentation baseline and Engineering health renumbered to Sections 13–14): dedicated method section covering standing-envelope preconditions and approved backlog, the ten loop steps (batch → deep finding → implement → parallel review → fix → re-review/detail verify → full tests → smoke test → green-gate merge/release → report + owner device test), reviewer-lane routing/fallback/effort, owner gates (device test, Tier B new-feature/major-upgrade/schema/security decisions, delete/payment, exhausted backlog), and final-report/collaborator disclosure. Checklist and templates updated to match.

### Changed
- Reduce duplicated repository policy in agent instructions; retain repository-specific navigation, skill selection, and maintenance constraints.
- Refocus optional project-standard and security-review templates on project-specific decisions, control applicability, and evidence while retaining useful project testing, operational, and actionable security prompts.
- Remove obsolete historical implementation plans and automation design notes that conflict with the current Markdown-first repository direction.

- Strengthen Section 6.5 (from proposed 1.1.0 security refinement) with proportionate inventory and vendor-advisory assessment for externally reachable and security-critical production runtime components, including web servers, proxies, ingress, container/base images, operating systems, and kernels.
- Strengthen Section 6.6 with vulnerability ownership, remediation targets, documented risk disposition, and post-remediation verification that the intended fix is active in production.
- Clarify that host OS/kernel patch status must be assessed separately from application, proxy, and container updates.
- Extend the Infrastructure Security Skill with runtime inventory, advisory triage, patch verification, and independent host/kernel checks.

## [1.0.0] - 2026-11-20

Personal-use release. This release consolidates the initial baseline (first published 2026-11-11) and the refinements finalized for the VCES v1 standard.

### Added
- Initial technology-agnostic engineering standard and AI coding agent operating requirements, including approval boundaries.
- Project instructions and optional project-document templates, adoption guide, engineering health check, and manual release process.
- Focused skills for planning, architecture, secure development, testing/debugging, code review, UX, frontend design, design systems, accessibility, and UI quality review.
- Domain-specific security skills covering application, authentication, API, business logic, data, infrastructure, supply chain, AI, threat modeling, security testing, and incident response.
- Risk-based Secure Vibe Coding Checklist and informative mapping to OWASP, NIST SSDF, Microsoft SDL, and OpenSSF/SLSA.
- Optional guidance for GitHub security configuration and adopter-tailored application security scanning.

### Changed
- Make VCES Markdown-first and documentation-only: remove repository CI/CD, workflow examples, scripts, validators, and automated release requirements. Automation remains optional for adopting software projects.
- Define Minimum Sufficient Engineering and proportionate controls based on impact, exposure, data sensitivity, and operational dependency.
- Establish automatic Build, Audit, Fix, and Explain request-intent workflows and automatic selection of only relevant skills.
- Clarify that templates, separate project documents, scanners, CI, and branch-protection policies are optional unless justified by a concrete project need.
- Add lightweight design and post-implementation UI/UX verification gates; unavailable checks must be reported as not run or blocked.
- Strengthen security requirements for authorization, input validation, SSRF, uploads, secrets, dependencies, infrastructure exposure, threat modeling, and security verification.
- Align security-testing guidance with the canonical Critical/High severity and release-disposition policy.
- Standardize audit findings around severity, evidence, impact, remediation, and confidence/status.
- Clarify VCES requirement precedence, exception handling, evidence-based N/A scoring, and verification claims.
- Align README, adoption, security, and release guidance with VCES as a reusable engineering Standard rather than a mandatory toolchain.

### Initial baseline
- First baseline published 2026-11-11.
- Included the initial standard, agent requirements, adoption and health-check guidance, templates, starter CI workflows, repository validation, dependency review, and Dependabot configuration.

### Release note
- Designated for personal use. No open-source or other reuse license is granted by this designation.
- Application-specific validation reports and proof-project records are maintained with their respective projects, not in the VCES repository.
