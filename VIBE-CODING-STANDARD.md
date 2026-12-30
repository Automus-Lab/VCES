# Vibe Coding Engineering Standard (VCES)

**Version:** 1.2.0 · **Status:** Released · **Release date:** 2026-12-28 · **Scope:** Human-led, AI-assisted, and hybrid software engineering

## 1. Purpose and authority

VCES defines minimum controls for planning, implementing, validating, securing, documenting, and releasing software. It is technology-agnostic. Each adopting repository MUST make applicable stack, architecture, domain constraints, and operational requirements discoverable. These MAY live in existing README/agent instructions/configuration or an optional PROJECT-STANDARD.md; a separate file is not mandatory. Project requirements may add stricter controls; project conventions MUST NOT silently weaken VCES mandatory requirements.

Apply this precedence: applicable law and binding organizational policy; approved project-specific security and operational requirements; VCES mandatory requirements; project conventions. Higher-level requirements may impose stricter controls but do not authorize weakening VCES. A deviation from a VCES requirement is permitted only through an explicitly authorized, documented exception where the requirement itself allows an exception or the accountable VCES owner approves it. Record scope, rationale, approver, compensating controls, and review/expiry date.

## 2. Normative language

**MUST / MUST NOT** are mandatory. **SHOULD / SHOULD NOT** are recommended unless a documented reason justifies deviation. **MAY** is optional. Claims of completion require evidence: test output, CI results, reviewed diffs, runtime checks, or documented inspection.

## 3. Core principles

1. Understand before changing.
2. Plan proportionately to risk.
3. Fix root causes, not symptoms.
4. Prefer the simplest maintainable solution.
5. Preserve existing behavior unless change is intentional.
6. Protect security, privacy, and data integrity.
7. Automate repeatable checks.
8. Keep documentation aligned with implementation.
9. Make changes reviewable and traceable.
10. Separate facts, assumptions, blockers, and risks.

### 3.1 Minimum sufficient engineering

VCES MUST be applied proportionately. Choose the simplest solution that satisfies the actual requirement and reduces a real risk.

- Start with the smallest maintainable design; add layers, abstractions, services, frameworks, dependencies, and infrastructure only when justified by a current requirement or evidenced risk.
- Do not design for hypothetical scale, speculative future features, or fashionable patterns.
- Select Basic, Standard, or Production controls using impact, exposure, data sensitivity, and operational dependency—not app size or developer preference. The highest applicable factor decides the level; when in doubt, choose the higher level. Record the chosen level and its reason in the project instructions, and re-evaluate it whenever exposure, data, or users change.
  - **Basic:** single user or small trusted team; no payment or sensitive personal data; not publicly exposed; failure means inconvenience and data is easily recoverable. Minimum profile: focused tests, self-review, essential security controls.
  - **Standard:** real users or customers; business data whose loss or corruption disrupts work; actively maintained; internet-connected, multi-device, or multi-user. Minimum profile: relevant automated tests, independent review of material changes, backup/restore and release gates in Sections 7 and 9.
  - **Production:** money movement, sensitive or regulated data, public exposure, or many dependent users; failure can cause financial, legal, or safety harm. Minimum profile: full security, testing, recovery, and release controls (Sections 6, 7, 9), and the full automated loop where a standing envelope is granted (Section 12).
- Small, low-risk work MAY use a short plan and focused tests. Material changes require explicit acceptance criteria and proportionate review. High-impact or externally exposed systems require stronger security, recovery, and release controls.
- Create ADRs only for consequential decisions. Do not create documents, tests, automation, or process steps that add no meaningful assurance.
- Reuse existing project capabilities before adding new dependencies or services. Prefer removing unnecessary complexity when doing so is safe.

**Decision test:** Does this addition satisfy an actual requirement or reduce a real risk? If not, do not add it.

## 3.2 User-first engineering

The user should focus on the outcome they want; VCES and the coding agent handle engineering decisions. The agent MUST make routine technical choices using repository conventions and the simplest suitable approach; ask only questions that materially affect correctness, safety, scope, or irreversible decisions. Explain material risks and trade-offs in plain language. Avoid unnecessary plans, documents, checklists, and progress narration.

## 3.3 Automatic request-intent workflow

Classify natural-language requests automatically; users do not need special commands or to manage engineering steps:
- **Build/change:** understand the desired outcome; inspect context; clarify only essentials; choose a proportionate design; implement; verify; review the diff.
- **Audit/review:** inspect the existing implementation and configuration against applicable VCES requirements; report evidence-based findings and gaps; do not modify audited code unless remediation is requested.
- **Fix/debug:** establish evidence, identify root cause, make a focused correction, add regression coverage where useful, and verify.
- **Explain/advise:** explain observed state, reason, impact, and recommendation without unrequested changes.

#### Practical use: Build or Audit

Users can simply state the outcome. The agent MUST select the applicable path:

- **Build a new project:** understand the goal and essential constraints; select a suitable stack and simple architecture; establish project instructions and structure only as needed; implement security and reliability controls applicable to the project; test important behavior; verify the build and report remaining risks.
- **Audit an existing project:** inspect the repository and running/deployment context available; assess applicable VCES requirements; identify what is satisfied, missing, unsafe, or unverified; prioritize findings by severity and impact; report evidence and recommended fixes. Do not rewrite or remediate the project unless asked.

The agent MUST NOT require users to provide a technical checklist, choose skills, create every template, or run every possible tool. Ask only for information that materially changes the solution or risk.

## 3.4 Automatic skill selection

Skills are optional focused references, not mandatory rituals. Read only relevant files. If the host does not auto-load Markdown skills, explicitly open the relevant repository file; never claim a skill was loaded unless read.

| Skill file | Trigger |
|---|---|
| `skills/project-planning-skill.md` | New project, substantial feature, unclear scope, material risk |
| `skills/architecture-review-skill.md` | Stack/data model, boundaries, major integration, structural decision |
| `skills/secure-development-skill.md` | Baseline implementation; deepen for trust boundaries, auth, sensitive data, uploads, integrations, deployment |
| `skills/testing-debugging-skill.md` | Defects, behavior changes, regression, verification |
| `skills/code-review-skill.md` | Meaningful changes, security-sensitive work, pre-merge/release review |
| `skills/ux-design-skill.md` | User journeys, navigation, information architecture, forms, onboarding |
| `skills/frontend-design-skill.md` | User-facing pages, visual direction, responsive layouts, UI interactions |
| `skills/design-system-skill.md` | Shared tokens, reusable components, themes, cross-page consistency |
| `skills/accessibility-skill.md` | User-facing UI, interactive components, accessibility audits |
| `skills/ui-quality-review-skill.md` | UI audits, meaningful frontend changes, pre-release UI verification |
| `security/application-security-skill.md` | Input/output, injection, uploads, SSRF |
| `security/authentication-security-skill.md` | Identity, sessions, passwords, MFA, recovery |
| `security/api-security-skill.md` | API authorization, tokens, rate limits, webhooks |
| `security/business-logic-security-skill.md` | Payments, pricing, workflows, entitlements |
| `security/data-security-skill.md` | Sensitive data, database access, exports, retention, backups |
| `security/infrastructure-security-skill.md` | Cloud, network, DNS, runtime, hosting, containers |
| `security/supply-chain-security-skill.md` | Dependencies, package scripts, CI/CD, build provenance |
| `security/ai-security-skill.md` | LLMs, agents, tools, RAG, prompt injection |
| `security/threat-modeling-security-skill.md` | New system/feature, trust boundaries, sensitive data, external integrations, material architecture changes |
| `security/security-testing-skill.md` | Security test design, vulnerability lifecycle, scanning, remediation verification |
| `security/incident-response-skill.md` | Suspected compromise, containment, recovery |

Load the smallest relevant set; do not load all skills by default. The canonical Standard takes precedence over skill guidance. Security severity and release decisions MUST follow Section 6.6; supporting skills MUST NOT introduce weaker or conflicting exception rules.

## 3.5 UI/UX quality gates

For material user-facing changes, agents MUST apply two lightweight gates. Scale the checks to the change; do not create separate documents or add tools unless they provide real value.

**Before implementation — design gate**
- Establish the target user/task, critical journey, content hierarchy, important interaction/error states, responsive expectations, and observable acceptance criteria.
- Inspect and reuse the existing UI architecture, design system, components, and conventions. Identify the intended visual direction and applicable accessibility requirements.
- Resolve material ambiguity or state assumptions explicitly. Keep the brief in the task or existing project notes; a standalone design document is not required.

**After implementation — verification gate**
- Inspect the actual rendered interface at representative narrow and wide viewports when a browser/rendering environment is available. For phone-targeted interfaces, check at least 360px, 390px, and 430px widths plus a desktop width for regression, unless the project records different supported widths.
- Touch targets SHOULD be at least 44×44px on touch interfaces; smaller targets require a recorded reason.
- Emulator, VM, and headless smoke tests do not replace a real-device test. An app MUST NOT be called Stable (or equivalent) until its critical journeys have passed on a real target device, including install/update and data preservation where applicable. Checks that only a real device can prove (native bridges, keystore/secure storage, sensors, printing, OS permission flows) MUST be listed as device-only and reported as not run until performed there.
- Exercise critical interactions and relevant states; check keyboard operation, visible focus, semantics, accessibility, overflow, visual consistency, and runtime/console errors as applicable.
- Run proportionate UI tests and review the complete diff for regressions.
- If rendering, assistive technology, or a required environment is unavailable, mark that check **not run** or **blocked**, explain why, and report the residual risk. Source review or successful compilation MUST NOT be described as visual verification.

Tiny cosmetic changes MAY use a proportionate self-check. Backend-only changes are out of scope. Use `skills/ux-design-skill.md`, `skills/frontend-design-skill.md`, `skills/design-system-skill.md`, `skills/accessibility-skill.md`, and `skills/ui-quality-review-skill.md` only when their triggers apply.

## 3.6 Audit finding format

Each audit finding MUST include **Severity** (Critical/High/Medium/Low/Informational), **Finding**, **Evidence** (file/line, configuration, test, or reproducible observation), **Impact**, **Recommended fix**, and **Confidence/status** (Confirmed/Suspected/Not verified). Order by severity and impact. State audit scope and checks not run; never present suspicion as confirmed fact.

## 4. Engineering lifecycle

**Discover → Assess → Plan → Implement → Validate → Secure → Document → Release → Maintain**

### 4.1 Discover

Before modifying an existing repository, inspect the Git branch and working tree, repository structure, project instructions, README and relevant architecture docs, stack and dependencies, build/test commands, CI/CD, deployment, data boundaries, and affected implementation/call sites. Do not assume the working tree is clean or documentation is current.

Before making changes, reconcile the requested outcome with the actual implementation, approved project decisions, constraints, and observed behavior. Treat documentation as evidence to verify against the code and runtime, not unquestionable truth. Identify conflicts, outdated information, assumptions, and unknowns; investigate material discrepancies before proceeding. Preserve established architecture and behavior unless a change is necessary and authorized.

### 4.2 Assess and plan

For material work, define the objective, scope, current behavior, root cause, affected interfaces/data, risks, acceptance criteria, verification commands, approval points, and rollback considerations. Routine low-risk changes may use a short plan; broad refactors, migrations, security-sensitive work, and production changes need explicit plans and review.

**Deep finding before a batch:** Before implementing a batch of changes in existing code, run a deep-finding pass over the touched scope for dead code, duplication, over-engineering, and bugs, stating the use case and threat model first so the pass does not silently assume one (for example single-user local when the product also runs multi-user on a LAN). An independent reviewer (a different model, tool, or person than the implementer) SHOULD perform or check this pass. Every finding MUST be verified against the actual code (for example, caller/reference search) before it is acted on; unverified findings are reported as suspected, not fixed blindly. Verified findings worth fixing SHOULD be batched into the same work loop instead of spawning separate minor-fix releases, unless the owner directs otherwise.

### 4.3 Implement

Code MUST follow project conventions, validate untrusted input at trust boundaries, handle errors intentionally, avoid leaking secrets, preserve compatibility or document breaking changes, and include/update tests for changed behavior. Avoid unnecessary dependencies, abstractions, duplication, unrelated rewrites, and committing credentials, personal data, runtime state, or generated artifacts unless explicitly required.

### 4.4 Validate

Run applicable formatting, lint, type/static checks, unit/integration/regression/acceptance tests, security/dependency scans, production build, migration/data-integrity checks, and runtime smoke tests. Mandatory release checks MUST pass. A check that did not run is **not run** or **blocked**, never passed. Do not weaken checks just to get a green result.

### 4.5 Document and report

Update docs when setup, behavior, configuration, architecture, security, operations, or release procedures change. Substantial work reports MUST distinguish completed, verified, pending, blocked, and residual risks, with branch/commit/CI/artifact evidence where available.

## 5. Architecture and code quality

Document material architecture and constraints. Maintain understandable module boundaries, dependency direction, cohesive responsibilities, and clear interfaces. Use ADRs for consequential decisions. Define applicable format, lint, static analysis, and test commands. Review warnings; narrow suppressions require a documented reason. Do not add abstractions or optimize for hypothetical needs without justification.

## 6. Security and privacy

Security MUST be considered throughout design, implementation, review, and operations. The following controls are mandatory where applicable; project-specific implementation details belong in PROJECT-STANDARD.md.

### 6.1 Identity, authorization, and API boundaries
- Authentication and authorization MUST be enforced server-side for every protected operation. Frontend visibility, route guards, hidden fields, and client-supplied roles are not security controls.
- Authorization MUST be checked for the requested object, tenant, action, and entitlement on every request. Tests MUST cover both permitted and denied access, including cross-user and cross-tenant access where applicable.
- Administrative functions and internal APIs MUST have explicit access controls, least privilege, and auditable security events.
- **Client-only exception path:** where an app genuinely has no server (single-device/browser-only, trusted local use), server-side enforcement is impossible and MUST be recorded as an explicit exception, not silently skipped: state the trust boundary (anyone with device/browser access can bypass client checks), keep client role checks as usability controls only, if password verifiers must be stored, use a suitable salted password-hashing scheme (client-side checks or hashing do not protect secrets or local data from someone with device/browser access), and record the trigger that ends the exception (adding sync, a backend, payment, or untrusted users requires server-side enforcement and assurance-level reassessment).
- **Helper actions are protected operations too:** export, backup, restore, auto-backup, import, print/share, and bulk actions MUST carry an explicit authorization check appropriate to their own data scope and permission — a guarded restore beside an unguarded export is a defect, and background actions such as auto-backup run under the same rule. Review checklists MUST enumerate helper actions explicitly, because they are the checks most often forgotten.

### 6.2 Input, output, and server-side requests
- Treat all client input, uploaded content, webhooks, imported files, third-party responses, and AI-generated code as untrusted.
- Validate input server-side at trust boundaries; use context-appropriate output encoding, parameterized queries, and safe process invocation.
- Server-side URL fetching MUST use an explicit destination policy. Block loopback, private, link-local, multicast, and cloud metadata destinations unless specifically required and isolated. Validate resolved IPs and every redirect; defend against DNS rebinding; apply egress restrictions and response size/time limits.
- Avoid exposing stack traces, environment values, filesystem paths, internal addresses, credentials, or sensitive records in client errors.

### 6.3 File upload and execution isolation
- Upload endpoints MUST enforce authentication/authorization where required, size limits, generated storage names, content inspection, and an explicit allowlist of supported formats.
- Do not trust filename extensions or client-supplied MIME types. Validate file content; re-encode images/documents where appropriate.
- Store untrusted uploads outside executable application/web roots or in isolated object storage. Script execution MUST be disabled in upload storage. Serve files with safe content types and download policies.
- Test that uploaded content cannot execute as server-side code and cannot overwrite application files.

### 6.4 Secrets, data, and dependencies
- Keep secrets out of source, prompts, browser bundles, logs, artifacts, fixtures, and issue reports. Use approved secret storage, narrowly scoped credentials, and rotation/revocation after suspected exposure.
- Apply least privilege to application identities, database users, cloud roles, service accounts, CI tokens, and third-party integrations.
- Minimize sensitive data collection, retention, and exposure. Encrypt sensitive data in transit and at rest where appropriate.
- Review dependency provenance, vulnerabilities, lockfiles, lifecycle/install scripts, and unnecessary packages before adoption and during maintenance.

### 6.5 Infrastructure, runtime, and operations
- Databases, caches, queues, control panels, debug interfaces, and internal services MUST NOT be exposed to public networks unless explicitly required, isolated, authenticated, monitored, and approved.
- Non-standard ports, hidden URLs, CORS restrictions, or obscurity MUST NOT substitute for network isolation and authentication.
- Production MUST disable debug mode and default credentials, restrict management access, apply supported security updates, and use secure transport and session settings.
- Production systems MUST maintain a proportionate inventory of externally reachable and security-critical runtime components, including applicable web servers, reverse proxies, ingress controllers, container/base images, operating systems, and kernels. Record enough identity and version information to determine whether a vendor advisory affects the deployed component; assign an owner where operationally appropriate.
- Teams MUST monitor relevant vendor security advisories and assess applicability to deployed components based on exact product/version, configuration, exposure, and available mitigations. Unsupported or end-of-life components MUST have an approved migration or risk-reduction plan.
- DNS records and external resources MUST be reviewed during decommissioning; remove stale records and release cloud/hosting resources safely to prevent dangling-resource takeover.
- Security logging MUST avoid credentials and sensitive payloads. Define alerting and incident response appropriate to exposure and impact.

### 6.6 Security verification and release disposition
- Security-sensitive changes MUST include focused negative tests for denied access, invalid input, unsafe uploads, prohibited network destinations, and secret leakage as applicable.
- Use suitable static analysis, dependency and secret scanning, configuration checks, and dynamic tests proportionate to project risk. A scan or checklist is evidence of a check, not proof of security.
- Every confirmed vulnerability MUST have a recorded severity, affected component/version, evidence, accountable owner, remediation target appropriate to risk, and status. Prioritize using exploitability, impact, exposure, and available mitigations. If remediation is deferred, document the rationale, compensating controls, authorized risk decision, and review date; do not silently leave findings unowned.
- After remediation or a security update, teams MUST verify that the intended fixed version/configuration is actually active in the deployed environment and that the affected exposure or behavior is corrected. Restart, reload, or redeploy components when required for the fix to take effect. Assess OS/kernel updates separately from application and proxy updates; a patched application does not establish that the host is patched.
- An unresolved critical vulnerability or active compromise blocks routine release. A critical vulnerability may proceed only under a formally approved incident/risk process with an accountable decision owner, documented impact, compensating controls, explicit scope, and review/expiry; active compromise requires incident response and is not eligible for an ordinary release exception. High-severity findings require documented assessment and authorized disposition. Threat modeling MUST be performed for material changes involving new trust boundaries, sensitive data flows, privileged operations, external integrations, or significant exposure changes; use a lightweight review for low-risk changes. Record assets, entry points, trust boundaries, key abuse cases, mitigations, and residual risks.
- The [Security Standards Mapping](docs/SECURITY-STANDARDS-MAPPING.md) is an informative crosswalk to established references, not a blanket requirement to implement every control in every project.
- The [Secure Vibe Coding Checklist](templates/SECURE-VIBE-CODING-CHECKLIST.md) provides a practical adoption aid; it does not replace project-specific threat analysis or verification.

### 6.7 Security evidence and control integrity

- Security audits MUST trace relevant untrusted inputs through validation, identity, authorization, transformations, state changes, and final effects, including alternate paths where material. Findings MUST demonstrate the affected trust boundary, attacker capability, security control, and concrete impact; suspicious code alone is insufficient.
- Findings MUST distinguish confirmed vulnerabilities, unresolved hypotheses or assumptions, and disproven claims. Severity MUST reflect demonstrated impact and realistic exploitability. Where practical, significant findings SHOULD undergo independent verification. Audit reports MUST identify material checks not performed and unavailable evidence; absence of findings is not proof of security.
- Agents MUST NOT assume a security control is effective based only on documentation, intended design, frontend behavior, successful builds, or the presence of a library/tool. Verify relevant implementation, configuration, and behavior where possible, and label unverifiable controls clearly.
- Agents MUST NOT silently weaken, bypass, remove, disable, or replace existing security controls, tests, access restrictions, validation, monitoring, or deployment protections to make a task succeed. Security-impacting changes MUST be identified, justified, assessed, and verified; unnecessary weakening MUST be rejected.
- Confirmed vulnerabilities MUST be remediated at the smallest effective root cause and verified against the original failure and relevant regression paths where practical. A fix is not verified solely because code changed, a scanner stopped reporting, or a test passed without checking the affected boundary.

## 7. Data integrity, backup, and recovery

Projects that store/process data MUST define data ownership/classification/retention, consistency rules, migration and rollback strategy, backup scope/frequency/access/retention, and recovery objectives proportionate to impact. Test migrations against representative data. Destructive data operations require explicit authorization and a verified recovery plan. A backup is not proven until restore has been tested.

**Money and transaction integrity:** Where an app computes money or other exact quantities, calculations MUST use exact decimal or integer minor-unit arithmetic, never binary floating point for stored or charged amounts. For whole-unit currencies with no minor unit in normal use, integer whole-unit arithmetic satisfies this rule; introducing fractional amounts re-activates the minor-unit requirement. Discount, tax, fee, and rounding order MUST be defined in one place, applied consistently, and covered by tests including boundary and rounding cases. State-changing operations that can be retried or double-submitted (form resubmit, double tap, network retry, queue redelivery) MUST be idempotent: use idempotency keys, unique constraints, or equivalent guards so a repeat cannot create a duplicate transaction, charge, or record. Client-side button disabling alone is not a duplicate-prevention control.

AI-assisted implementations MUST distinguish real, verified data from synthetic, demo, test, inferred, or unavailable data. MUST NOT fabricate business records, analytics, API results, transaction outcomes, or operational status and present them as real. Mock data and simulated integrations MUST be clearly identified. When data is unavailable or unverified, represent that state honestly rather than substituting invented values; handle loading, empty, error, and unavailable states appropriately.

## 8. Performance and reliability

Measure or establish a credible baseline where feasible. Review CPU, memory, resource lifetimes, database query plans/indexes/transactions, network and file I/O, latency, caching/invalidation, timeouts, retries, concurrency, and failure handling. Optimize evidenced bottlenecks; avoid speculative complexity and unbounded retries, queues, caches, or resource use.

**Offline behavior:** Where users work with unreliable connectivity, core flows MUST keep working offline or degrade honestly: show the offline/unsynced state, never present unsynced or stale data as confirmed, and queue changes for sync with retry that cannot create duplicates (see Section 7 idempotency). Sync conflicts MUST have a defined resolution that does not silently lose user data. If offline use is not supported, that limitation MUST be stated where users will see it before they depend on the app.
- **Browser-local storage:** where the only store is browser storage (for example localStorage), a failed write MUST fail loudly to the user — never confirm a save that did not persist — and when a write fails or quota exhaustion puts unsaved changes at risk, the user MUST be shown a defined recovery path (export, cleanup, or upgrade) at that moment. Concurrent tabs or windows writing the same store MUST have a defined conflict behavior (detect-and-warn at minimum); silent last-writer-wins overwrite of financial or operational records is a defect.

## 9. Testing and release gates

Tests MUST be repeatable and relevant to risk. Include unit, integration, regression, acceptance, security, and performance tests as appropriate. Coverage percentages are indicators, not proof. Before release, verify applicable acceptance criteria, required tests/build, critical defect and security disposition, migration/recovery checks, configuration, documentation, version/changelog, final diff, artifact, deployment, and rollback readiness. Controls that do not apply to the project MUST be recorded as not applicable only when there is a clear reason; do not create work for hypothetical components.

### 9.1 Test strategy by assurance level

- **Basic:** focused tests for core behavior and money/data calculations; manual run of the main user flow (the scaled real-use check).
- **Standard:** automated unit + integration tests for changed behavior, regression test for every fixed defect, negative security tests for authorization boundaries, and the real-use flow test below.
- **Production:** the Standard profile plus end-to-end tests of critical journeys, performance/load checks at realistic data volume, migration and restore tests against representative data, and device/platform matrix checks where applicable.

Prefer many fast, focused tests and few slow end-to-end tests. Test user-visible behavior and contracts, not trivial implementation details. A test that cannot fail when the behavior breaks is not evidence.

### 9.2 What must be tested

Where the capability exists and the risk is relevant, tests MUST cover the following; depth scales with assurance level (a Basic app with no offline mode or migration path records those as not applicable with a reason, per Section 9): money/exact-quantity calculations including discount/tax/rounding boundaries (Section 7); idempotency and double-submit/retry duplicates; permitted and denied authorization, including cross-user/cross-tenant access (Section 6.1); input validation and error states; data migration, backup, and restore; offline queue and sync-conflict behavior (Section 8); and upgrade/install preserving existing user data. Every fixed defect gets a regression test that fails before the fix and passes after, unless the defect cannot be reproduced in a test, in which case the reason is recorded.

### 9.3 Test quality rules

- Tests MUST be deterministic: no dependence on wall-clock time, uncontrolled external network/services, test order, or shared mutable state (local or controlled test services are fine). A flaky test is a defect — fix it, or quarantine it with an owner and expiry; never retry-until-green to hide it.
- Test data MUST be synthetic or anonymized; never use real customer/personal data, production secrets, or copied production databases in tests.
- Tests MUST assert outcomes (values, state, denied access), not merely that code ran without throwing.
- A check that did not run is reported **not run** or **blocked** with the reason, never passed. Skipped tests are listed with their reason; a growing skip list is a release risk, not a footnote.
- Performance tests use realistic data volume for the target user; empty-database timings do not prove real-use performance.

### 9.4 Test design and AI-generated tests

- Design tests from the requirement and acceptance criteria, not from the implementation: a test that merely mirrors the code passes even when the code is wrong. Use risk-based selection plus, where they fit, equivalence partitioning, boundary value analysis, decision tables, and state-transition testing.
- Negative testing MUST cover the applicable abuse/error cases for the project's risks (Section 9.2) — invalid/empty input, wrong credentials, expired session, rate limits — not only the happy path.
- AI-generated tests MUST be verified like AI-generated code: confirm each new test actually detects failure (it fails against the unfixed defect or a deliberately broken variant, and passes after), assertions check real outcomes, and no test is weakened, skipped, or deleted to make a suite green without a recorded reason.
- Contract tests SHOULD protect API consumer/provider agreements where separate components or teams evolve independently; they complement, not replace, integration and end-to-end tests.

**Real-use flow test:** Before release, and always before calling a version Stable, exercise the target user's complete daily workflow end to end in sequence (Basic level: the main user flow, manually, is the scaled form; Standard and Production: the complete daily workflow) (for example: create a record → process it → totals/reports reflect it → backup → restore), not only isolated features. A flow that breaks between features is a release-blocking defect even when each feature passes alone. Record the exact flow tested and its result; an untested flow is reported as not run.

A high health score never overrides a failed mandatory gate. Exceptions require an authorized decision, rationale, compensating controls, owner, and review/expiry. The critical-vulnerability exception process in Section 6 does not authorize release during active compromise.

## 10. Git, optional CI/CD, and supply chain

Keep changes scoped, reviewable, and attributable. Protect stable branches with appropriate checks and review. Do not rewrite shared history, force-push, or delete branches/tags without authorization. Review the complete diff.

**VCES repository implementation:** This repository is a Markdown-first documentation and standards library. It MUST NOT require GitHub Actions, CI/CD, scripts, validators, package manifests, build systems, or release automation to maintain or use the Standard. Use ordinary Git diffs and proportionate manual review. This repository-specific rule does not restrict adopting software projects from using automation when it provides meaningful assurance and can be maintained.

**Hosted AI environments:** where the workspace has no Git/CI (for example a hosted AI coding environment), Sections 10–12 apply by outcome, not verbatim: keep changes scoped and attributable in the environment's own history, run the available tests/lint/build, record what could not be verified (diff review, CI, independent reviewer lanes), and fall back to the Section 4 lifecycle when the Section 12 loop cannot run. Missing tooling is reported as a gap, never simulated.

CI and automated workflows are OPTIONAL for projects where their setup and maintenance provide meaningful repeatable assurance. When CI is used, it MUST run the checks the project relies on and report failures accurately. Workflows SHOULD use least-privilege permissions, reviewed immutable action SHAs for production-grade use, reproducible dependency installation, and safe handling of untrusted pull requests. Separate validation, release, and deployment permissions. Identify and retain release artifacts; use provenance/checksums where appropriate when risk warrants them. Production deployments and irreversible migrations require explicit authorization unless an approved automation policy says otherwise.

## 11. AI coding agent requirements

AI agents MUST read repository instructions, inspect actual code and Git state, distinguish facts from assumptions, identify risks, make the smallest coherent change, add/update tests and docs, run available verification, inspect the final diff, and report exact outcomes. They MUST NOT fabricate tests, files, commits, CI status, or deployment success.

Obtain approval before destructive data operations, production deployment, consequential security-policy changes, credential rotation, external-service changes, or merging/deleting important branches unless an explicit standing policy authorizes the action. Never expose secrets.

Where the owner has granted a standing envelope, batches run through the automated loop method in Section 12 without per-step approval inside that envelope's named scope.

## 12. Automated loop method (app auto loop)

The automated loop is the default execution method for app coding work under a standing envelope: approval is granted once for a named scope, not per step, so the owner is never a relay between agents, reviewers, and release steps. It applies to all coding work in the app, not only bug fixes. The envelope itself is optional: without one, the Section 4 lifecycle and normal approval gates apply, and no loop step authorizes an action the owner has not approved. Loop depth scales with the project's assurance level (Section 3.1): Basic projects MAY use one reviewer lane (or self-review with focused tests for minor batches) and a proportionate smoke test; Standard projects use two reviewer lanes for material batches and MAY use one for minor batches; Production projects under an envelope MUST run the full loop. Owner gates and stop conditions apply at every level.

### 12.1 Preconditions

- **Standing envelope:** The owner grants the envelope once, explicitly naming its scope, including whether branch push, merge, release publication, and production deployment are authorized. Any action the envelope does not name keeps its normal approval requirement (Section 11).
- **Approved backlog:** Batches are drawn only from owner-approved backlog items. The loop MUST NOT invent scope; unchosen backlog items stay unimplemented.
- **Owner gates:** The loop stops for the owner only at: real-device test (Section 3.5); Tier B decisions at the release gate — Tier B means new features, dependency major upgrades, database/schema changes, and security/crypto changes; delete and payment, which always need exact approval; and an exhausted backlog.
- **Data limits:** Reviewer/collaborator packets MUST be scanned before sending; credentials, secrets, and personal/customer data never go to a collaborator lane outside its approved data class.

### 12.2 Loop steps

Each batch runs end to end in this order:

1. **Batch** — select the next approved backlog items as one coherent batch. Batch fixes together; do not tag a release per minor fix.
2. **Deep finding** — dead/duplicate/over-engineered code and bug hunt over the touched scope (Section 4.2), findings verified against the code and batched into the same loop.
3. **Implement** — in an isolated clone/worktree, smallest coherent change, tests added or updated with the change.
4. **Parallel multi-angle review** — two independent reviewer lanes (different models, tools, or people where available; one lane where the assurance-level scaling above permits) review the same diff in parallel, each assigned a different angle (a single lane works the applicable angles as a checklist) so coverage does not collapse onto the touched scope. Before the pass, state the use case and threat model being reviewed against (for example single-user local, LAN multi-user, offline, or shared terminal — a review that assumes the wrong use case misses whole defect classes). Angles to cover across the lanes, as applicable: threat model (attacker, roles, trust boundaries); use case (single/multi-user, online/offline, shared device); data (money, backup, migration, large data); failure (crash, concurrent use, retry/duplicate, restore while active); platform (desktop, mobile, web, server/VM); time (first-run, update/upgrade, long-running soak). Independent means: the reviewer did not author the change; it reviews the actual diff and requirements, not only the implementer's summary; and lanes complete their first pass without seeing each other's findings, so agreement is evidence rather than echo. The same model in a second session is not an independent lane. Where true independence is unavailable, disclose that limitation in the report instead of claiming it. If a lane is unavailable, out of quota, or fails, switch to the designated fallback lane immediately instead of stalling or retrying against a provider limit.
5. **Fix without creating new defects** — fix all findings worth fixing; verify each finding against the code before acting, and record why any finding is not fixed. Each fix MUST be scoped to its root cause: prefer the narrowest change that resolves it, avoid global/shared changes (global styles, shared helpers, defaults) unless every consumer is checked, and list the adjacent areas the change can affect. A fix that changes behavior outside its scope is a new defect, even when the original finding is resolved.
6. **Re-review and detail verify** — fixed-scope re-review of the fixes plus per-scope detail verification (each changed area checked against its requirement, not only the diff as a whole), including the adjacent areas listed in step 5. Where consistency or layout is the requirement, verify by measurement (sizes, spacing, colors, alignment across modules/screens), not by visual impression alone. Each fixed defect gets a regression test per Section 9.2; a batch whose fixes introduce a new defect does not pass this step until it is fixed in the same batch or explicitly recorded and accepted by the owner as a known Low.
7. **Full tests** — the project's full test suite, not only touched-area tests.
8. **Smoke test** — headless/VM smoke test of the running app (server/API/UI as applicable, including supported widths per Section 3.5). Device-only checks stay listed as not run until the owner device test.
9. **Merge and release** — only if every applicable gate is green: tests pass; no unresolved High finding and no release-blocking security disposition (Section 6.6, including the critical-vulnerability block); the real-use flow test and release/rollback readiness checks pass (Section 9); no scope drift; and resource limits the owner set (for example, CI/Actions storage) are within threshold. Otherwise stop and report instead of releasing. A loop release is a testable build for the owner device test; it MUST NOT be called Stable until that test passes (Section 3.5).
10. **Report, then device test** — one final report (Section 12.4), then the owner real-device test before the next batch starts and before any Stable claim.

### 12.3 Reviewer lanes and effort

- Route each subtask to the lane whose measured performance fits it (hard coding/security review to the strongest available lane, routine or bulk work to cheaper lanes); do not stick to one lane when evidence or availability changes.
- Reviewer effort SHOULD match the work: hard security/architecture and release verdicts justify high effort; documentation and standard-text changes do not need maximum-effort review.
- A lane failure (timeout, quota, provider error) is disclosed in the report with the fallback used; a provider rate limit or lock stops that lane — never rotate accounts or connectors to evade it.

### 12.4 Reporting

Progress inside the envelope is silent; the owner receives one final report per batch, or an exception report when a stop condition or owner gate is hit. The report MUST distinguish Completed / Verified / Blocked / Pending, name the branch/commit/release evidence, state checks not run (including device-only checks), and disclose collaborator use: who or what reviewed, model or tool, requests/tokens/credits where known, and failures or fallbacks. Collaborator output is never presented as the implementer's own work.

### 12.5 Streamlining — eliminate relay, keep gates

Most workflow waste in agent-assisted development is not work steps but relay/confirm steps. The loop MUST absorb them instead of routing them through the owner:

- No per-step approval or owner relay between agents inside the envelope; agents sync directly and ask the owner only at owner gates.
- Status proof MUST be readable without owner sign-in or manual checking: where CI/automation exists it publishes its own status (Section 10); where it does not, the implementer records the evidence directly. Never ask the owner to fetch logs, screenshots, or confirmations the team can produce itself.
- Batch fixes into one release after the full review/testing pass; do not tag a release per fix. Device/owner acceptance gates sit at milestones, not on every patch.
- Deep-finding results are fixed in the same batch where worth fixing, not parked as a report that restarts the workflow later.
- One approved backlog is the single source of truth; do not re-list or re-approve the same items each batch.
- One final report per batch in the topic's own channel; no duplicate reports across channels or formats.

Streamlining never removes the quality gates: Tier B decisions, delete/payment approval, reviewer independence with finding verification, release-gate cross-review, and real-device acceptance before a Stable claim.

### 12.6 Prevention by structure (day-0 checklist)

Review catches defects; structure prevents them. A new app SHOULD set up the applicable items in its first batches, scaled to its assurance level (Section 3.1), not retrofit them after regressions appear:

- [ ] **Shared UI components and design tokens** — cards, buttons, tables, modals, spacing/color/size tokens defined once; screens compose them instead of restyling per module, so consistency is structural.
- [ ] **DOM/UI behavior tests from day 0** — navigation, modal open/close, form submit, empty/error/loading states automated alongside API/logic tests; manual browser checking is not the regression gate.
- [ ] **Use case and threat model declared upfront** — single/multi-user, online/offline, platforms, trust boundaries recorded in the app plan; architecture supports the declared cases instead of discovering them late.
- [ ] **Global-change rule and asset versioning** — global styles/helpers/defaults change only with every consumer checked (step 5); where static assets are served, they are versioned so stale caches cannot mask a release, with a visible version marker where the platform allows.
- [ ] **Collect-first and freeze gates** — findings are collected into one loop batch, device acceptance sits at milestones, and where a milestone acceptance gate is agreed, new features wait until that milestone passes it.

### 12.7 Micro-fix churn prevention framework

Micro-fix churn is the pattern where small defects are found one at a time — usually by the owner — each triggering its own fix, version, and regression risk. It is a process defect with identifiable causes, and the loop MUST address the causes, not only the instances. This framework applies to any app type and scales with assurance level (Section 3.1); applicable dimensions only.

**Root causes to close**
1. **Incomplete surface knowledge** — fixes target the reported spot because nobody inventoried the whole surface.
2. **Per-screen implementation** — repeated values and patterns are re-implemented per module instead of shared, so they drift apart.
3. **Partial same-class fixes** — one instance is fixed while identical instances elsewhere remain, guaranteeing the next report.
4. **Unasked changes** — refinement changes ride along with fixes and create new defects the owner never requested.
5. **Weak evidence** — consistency is claimed from code inspection, so visual/state defects survive to the owner.
6. **State drift from testing** — test side effects (settings, language, theme, data) are left behind and look like app changes.

**Framework — six layers, applied every batch.** Minimum for any batch: classify, sweep the class, check the diff against the ask, restore test state. Inventory audit depth and evidence sample expand with assurance level and batch risk — Basic: touched modules; Standard: every module in applicable themes/languages; Production: full applicable matrix including platforms.
1. **Inventory:** maintain a surface map of the app — modules/screens × applicable themes × states (expanded, modal, hover, empty, error, loading) × languages × platforms. Audit against the map before the batch, not against the single reported spot.
2. **Single source:** every repeated value or pattern (size, color, spacing, label format, language behavior, component behavior) has one definition (Section 12.6 tokens/components); overrides are defects unless recorded with a reason. Decisions such as dual- versus single-language labels are made once, recorded, and applied everywhere. A recorded mixed-language pattern (for example dual-language headings with single-language controls) passes when it is applied uniformly; unrecorded or uneven mixing — some modules following the pattern and others not — is the defect.
3. **Classify:** group findings into defect classes — instances sharing one root cause or pattern (layout, label/language, state handling, data display, interaction, consistency). The class, not the instance, is the unit of work.
4. **Sweep and batch:** fixing a class means searching the whole app for every instance and fixing or explicitly listing each one in the same batch (collect-first, Section 12.5). A batch leaving a known same-class instance behind is not complete. The diff is checked against the owner's ask; unasked changes are removed, not shipped.
5. **Verify by evidence:** consistency claims require measurement or screenshots of a representative sample (every module, each applicable theme/language/platform), plus the automated tests of Section 9. What was not checked is named. Testing restores any state it changed.
6. **Closure criteria and metrics:** a batch closes only when its classes are swept, evidence is recorded, and not-run items are named. Track owner-found defects per batch and same-class reopens with their context (batch size, testing depth); a rising trend prompts investigating which framework layer is weak, and fixing it joins the next batch.

## 13. Documentation baseline

Maintain documentation that the project actually needs. A concise README and useful agent instructions may be sufficient for a small project. Add PROJECT-STANDARD, PROJECT-STATUS, CONTRIBUTING, SECURITY, CHANGELOG, architecture, or development documents only when they solve a real coordination, security, operational, or maintenance need. Do not create empty documents or duplicate the standard just to satisfy a checklist. Keep maintained documentation accurate and relevant.

## 14. Engineering health and exceptions

Use [the Engineering Health Check](docs/ENGINEERING-HEALTH-CHECK.md). Scores summarize evidence and do not override mandatory gates. Exceptions MUST be scoped, approved by the appropriate owner, and time-bound where possible. Review the standard periodically and after significant incidents or changes.

**Core rule:** Software is not production-ready merely because it runs, builds, or passes one test. It must be fit for purpose, maintainable, secure, tested, documented, and verifiable.
