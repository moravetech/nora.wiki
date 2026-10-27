# Nora Framework

**An independent, open-source PHP framework built in Morocco by Morave Technologies.**

Nora aims to give developers a clear, modular foundation for building web applications and HTTP APIs, with an architecture that can grow over time. The project is being developed in Morocco and welcomes thoughtful contributions from developers around the world.

> **Project status: Early development.** Nora has a working foundation and automated tests, but it is not yet represented as production-ready. Some integration, deployment, and AI capabilities remain unverified or planned.

## What is Nora?

Nora is an independent PHP framework project focused on explicit architecture, maintainable code, security-conscious defaults, practical developer tooling, and extensibility. It is intended to remain useful for ordinary PHP applications while offering an optional path toward AI-powered applications and agents.

Nora is not a Laravel or Symfony wrapper. Its implementation and public APIs are developed for Nora, while established PHP standards and compatible libraries may be used where they make engineering sense.

## Current capabilities

The current implementation report describes the following components:

- **Application foundation:** application bootstrap and lifecycle handling.
- **HTTP:** request and response abstractions, route dispatch, and middleware pipeline.
- **Dependency injection:** transient and singleton bindings, constructor injection, and circular-dependency detection.
- **Configuration:** configuration and environment-loading components.
- **Database:** PDO connection support, a query builder, and migration runner; real MySQL/MariaDB integration still requires verification in a configured test environment.
- **Validation and presentation:** validation components and template rendering.
- **Security building blocks:** password hashing, session handling, authentication interfaces, authorization gates, CSRF token management, and CSRF middleware.
- **CLI:** a project command-line tool and application scaffolding.
- **Engineering documents:** architecture specifications, security guidance, tests, and a CI workflow definition.

These are implementation-level capabilities, not a guarantee that every production scenario has been independently reviewed.

## Verification snapshot

According to the latest project report:

- `composer test -- --display-warnings` — 61 tests and 190 assertions passed.
- PHP syntax checks — 50 files passed.
- `composer validate --strict` — passed.
- `composer audit` — no known advisories reported by the audit at that time.
- Generated application smoke test — the scaffolded app returned HTTP `200` with `Hello from Nora`.
- One MySQL integration test was skipped because `NORA_TEST_DSN` was not configured.

Hosted CI execution, real MySQL/MariaDB integration, production deployment, and live AI-provider integration remain unverified or planned. See [Roadmap](Roadmap) and [Development](Development).

## Explore the wiki

- [Getting Started](Getting-Started) — local setup and first verification steps.
- [Architecture](Architecture) — design principles and core components.
- [Security](Security) — security model and verification boundaries.
- [Development and Testing](Development) — quality checks and test workflow.
- [AI Agent Integration](AI-Agent-Integration) — planned modular AI integration direction.
- [Roadmap](Roadmap) — current state and next priorities.
- [Contributing](Contributing) — how to help improve Nora.

## Project principles

1. **Independence:** develop Nora's own core and public APIs.
2. **Clarity:** favor understandable components and explicit dependency boundaries.
3. **Security:** treat security as an engineering process, supported by review and regression tests.
4. **Verification:** distinguish implemented, tested, blocked, and planned work.
5. **Pragmatism:** avoid unnecessary abstractions and complexity.
6. **Community:** make the project understandable and approachable for contributors.

## Moroccan roots, global community

Nora is being developed in Morocco by Morave Technologies. The aim is to contribute a useful, credible project to the international PHP ecosystem, while making it easy for Moroccan developers to learn from, use, and contribute to open-source software.

The project does not make an unverified claim to be the first Moroccan PHP framework. Its identity should be earned through the quality of the code, documentation, community, and long-term maintenance.

## License and project maturity

The project license has not yet been finalized. Until an approved license is added to the repository, do not assume that the code is available for unrestricted reuse. See the repository's `LICENSE` file and release notes for the current legal status.

Nora should not be considered production-ready until the project has completed its database integration, deployment, security, compatibility, and operational verification work.

---

**Nora Framework** · An open-source project by **Morave Technologies** · Built in Morocco, open to the world.