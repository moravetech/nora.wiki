# Roadmap

Nora is under active development. This roadmap separates the current reported baseline from items that still need verification or implementation. It is not a promise of release dates.

## Current foundation

The latest implementation report says the repository includes:

- Composer and PSR-4 setup.
- Application bootstrap and HTTP request/response abstractions.
- Routing and middleware.
- Dependency injection with transient/singleton bindings, constructor injection, and circular-dependency detection.
- Configuration and environment components.
- PDO access, query builder, and migration runner.
- Validation and template rendering.
- Password hashing, session management, authentication and authorization building blocks, and CSRF components.
- CLI tooling and project scaffolding.
- Architecture and security documentation, tests, and a CI workflow definition.

The report records 61 passing tests and 190 assertions. One MySQL integration test was skipped because the test DSN was not configured.

## Priority 1 — Verify the foundation

- Run MySQL/MariaDB integration tests against a dedicated test database.
- Verify transactions, migrations, rollback behavior, and failure handling.
- Verify the real hosted CI workflow.
- Review HTTP lifecycle, middleware ordering, and exception handling.
- Review authentication, session, authorization, and CSRF behavior.
- Confirm supported PHP versions and required extensions.

## Priority 2 — Production readiness

- Complete security review and regression coverage.
- Validate Apache/Nginx deployment instructions in a representative environment.
- Document environment configuration, secret handling, logging, backup, and rollback procedures.
- Establish compatibility and backward-compatibility policies.
- Measure performance with reproducible benchmarks before making performance claims.

## Priority 3 — Open-source project readiness

- Confirm the official public repository URL.
- Select and approve an open-source license before public release.
- Keep contribution guidelines, code of conduct, vulnerability reporting, issue templates, and pull request templates aligned with project practices.
- Publish a changelog and a clear versioning policy.
- Build English documentation first, with a roadmap for French and Arabic translations.

## Priority 4 — Optional AI Agent integration

- Define stable agent and provider contracts.
- Implement explicit tool registration and schema validation.
- Enforce permissions, rate limits, timeouts, and audit logging.
- Implement conversation storage with ownership and retention controls.
- Add deterministic tests and, when authorized credentials are available, live provider tests.

## Release principles

A feature is not complete simply because its files exist. Mark work as implemented, tested, partially implemented, blocked, or planned. Do not announce production readiness until critical integration, security, and deployment checks have been completed and documented.