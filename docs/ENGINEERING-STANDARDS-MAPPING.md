# VCES Engineering Standards Mapping

## Purpose and use

This document is an informative crosswalk to established engineering references outside security (security references live in [SECURITY-STANDARDS-MAPPING.md](SECURITY-STANDARDS-MAPPING.md)). It helps maintainers and adopters find deeper guidance without duplicating those references inside VCES.

**Standards define the required outcomes. References provide guidance. Tools provide implementation options. The project adopts only what is applicable to its risk, technology, and operational needs.** No reference here is a mandatory requirement: a mobile app does not need Playwright, a small offline app does not need OpenTelemetry, and WCAG is the usual reference where accessibility applies. The canonical requirements remain in [VIBE-CODING-STANDARD.md](../VIBE-CODING-STANDARD.md).

## Reference crosswalk

| Category | Reference | Relevant VCES areas | Practical use / applies when |
|---|---|---|---|
| Architecture | [C4 Model](https://c4model.com/) | Section 5 | System context/container/component diagrams when architecture needs communicating |
| Architecture decisions | [Architecture Decision Records](https://martinfowler.com/bliki/ArchitectureDecisionRecord.html) (see also [MADR](https://adr.github.io/madr/)) | Sections 5, 13 | Record consequential decisions, rationale, and consequences |
| Code review | [Google Engineering Practices](https://google.github.io/eng-practices/) | Sections 4, 11, 12 | Review for correctness, complexity, readability, and design; reviewer/author discipline |
| Testing | [ISO/IEC/IEEE 29119](https://www.iso.org/standard/81291.html) (paid), [ISTQB Foundation Level](https://www.istqb.org/certifications/certified-tester-foundation-level), [Playwright Best Practices](https://playwright.dev/docs/best-practices), [Pact](https://docs.pact.io/) | Sections 3.5, 9 | Test processes/techniques and principles (ISO/ISTQB); user-visible E2E behavior (Playwright, web contexts); API contract testing (Pact, where components evolve independently) |
| Accessibility | [WCAG 2.2](https://www.w3.org/TR/WCAG22/) | Section 3.5 | Keyboard, focus, contrast, target size; AA is the common target where adopters choose it |
| UX / UI | [Material Design 3](https://m3.material.io/), [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines), [Nielsen Norman usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) | Section 3.5 | Platform conventions and heuristic UI review |
| Reliability | [Google SRE](https://sre.google/books/) | Sections 8, 9 | SLOs, error budgets, monitoring, incident response, recovery; Production level |
| Observability | [OpenTelemetry](https://opentelemetry.io/docs/) | Section 8 | Vendor-neutral logs/metrics/traces; Production systems that need them |
| API design | [OpenAPI Specification](https://spec.openapis.org/oas/) | Sections 5, 6.1 | REST contracts: request/response/auth schemas |
| Delivery | [DORA](https://dora.dev/capabilities/) | Sections 10, 12 | Delivery performance and improvement practices |
| Versioning | [Semantic Versioning](https://semver.org/) | Sections 9, 10 | MAJOR.MINOR.PATCH meaning for releases |
| Changelog | [Keep a Changelog](https://keepachangelog.com/) | Sections 9, 13 | Human-readable release change records |
| Commits | [Conventional Commits](https://www.conventionalcommits.org/) | Section 10 | Commit message convention where a project adopts it |
| Documentation | [Diátaxis](https://diataxis.fr/) | Section 13 | Tutorial/how-to/reference/explanation separation |
| App config/deploy | [The Twelve-Factor App](https://12factor.net/) | Sections 8, 10 | Config, dependencies, and deployment principles for services |

## Applying the mapping

1. Start with VCES mandatory requirements and the project's assurance level (Standard Section 3.1).
2. Select only references relevant to the project's technology, exposure, and risk; do not adopt a reference wholesale by default.
3. Translate selected guidance into project-specific criteria and verification; record what was adopted and what was deliberately not.
4. Re-check sources for current versions when conducting a formal assessment; this crosswalk is not a version-pinned compliance claim.
