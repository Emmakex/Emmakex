# Documentation standard / Estándar de documentación

**Owner / Responsable:** Eduardo Yauri · **Version:** 1.0 · 2026-12-04

This standard is a proposed common baseline for Emmakex public repositories. Product-specific engineering rules and existing licenses remain authoritative. / Este estándar es una base común para los repositorios públicos Emmakex. Las reglas de ingeniería y las licencias de cada producto conservan su autoridad.

## 1. Public README

Use the [README template](README_TEMPLATE.md) for new products. For existing repositories, preserve validated instructions and migrate incrementally.

- One H1 with the canonical commercial or technical product name.
- A plain-language summary in English and Spanish, target users, scope and limitations.
- Explicit maturity: research, prototype, alpha, beta, release candidate or stable. Only claim deployment, certification or production readiness with evidence.
- Quick start with actual prerequisites, supported versions, commands and sample data. Never invent commands.
- Architecture and integration boundaries; distinguish public website, internal runtime and third-party services.
- Installation, upgrade, tests, release links and known limitations where applicable.
- Security, privacy, licensing and support routes, with links only to files or endpoints that exist.
- No secrets, personal customer data, private infrastructure details or links to private repositories in portfolio-facing material.

## 2. Visual identity and accessibility

Use simple Markdown, sentence-case headings, descriptive links, consistent tables and code fences. Prefer concise, accessible text over decorative banners. Optional product artwork must use approved branding and meaningful alt text. Badges must point to real releases or CI workflows; do not imply certification or license permissions. Do not mix Emmake, Kairoseth and individual product brands without a documented relationship.

## 3. Supporting documents

| Document | Purpose |
| --- | --- |
| README.md | Product overview and reliable entry point |
| LICENSE / NOTICE | Authoritative rights, copyright and third-party notices |
| SECURITY.md | Supported versions, private vulnerability reporting and disclosure policy |
| CHANGELOG.md or releases | Evidence-based release history |
| docs/architecture.md | Boundaries, domain model, data flow and adapters |
| docs/roadmap.md | Explicit maturity, planned features and acceptance criteria |
| CONTRIBUTING.md | Contribution policy, development setup and checks; only when applicable |

Use existing canonical filenames and avoid duplicates. Public visibility is not an open-source license. Do not change licensing or authorship to satisfy a template.

## 4. Release and security evidence

Document verifiable build/test commands, release artifacts and operational limitations. Keep release version evidence in the owning repository. Human approval, least privilege, audit, rollback and data handling are explicit when supported; do not claim these features when absent.

## 5. Repository metadata

Use a one-sentence product description, a canonical website only if verified, and 5–10 specific topics (lowercase, hyphenated). See the [portfolio catalogue](PORTFOLIO.md). Avoid unsupported claims such as production-ready, compliant or certified.

## 6. Review before publishing

Check actual file paths, supported versions, maturity, license, privacy, link destinations and consistency with the owning product. Confirm that documentation-only changes preserve operational contracts. Use small reversible commits. The portfolio profile is an index, not a substitute for product documentation.

Review when releases, licensing, branding or product scope changes.
