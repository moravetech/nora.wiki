# Nora Framework

**A PHP-first reactive full-stack framework — built in Morocco by Morave Technologies.**

Nora's vision is to make building interactive web applications feel natural to PHP developers. The long-term goal is a declarative, component-based experience with a framework-managed browser runtime, so developers do not have to manually assemble JavaScript applications or manage UI islands.

> **Project status:** Nora has a working PHP foundation and a passing local test suite as reported by the maintainer. The full reactive UI runtime is a product direction under development, not a completed feature. See [Implementation Status](Implementation-Status) and the [Roadmap](Roadmap).

## The idea

With Nora, developers should eventually be able to:

- Build pages and reusable UI components primarily with PHP and Nora templates.
- Keep server-side business logic in PHP.
- Add interactivity through declarative events and state.
- Let Nora manage the browser runtime, state synchronization, and targeted DOM updates.
- Avoid manually configuring separate UI islands for ordinary interactions.
- Use server-side rendering for initial page loads and progressive enhancement.

Nora is not intended to be a wrapper around Laravel, Symfony, React, or another framework. Its architecture and public APIs are being developed independently, while established PHP standards and suitable open-source libraries may be used where appropriate.

## Documentation

- [Getting Started](Getting-Started)
- [Reactive UI Vision](Reactive-UI)
- [Architecture](Architecture)
- [Security](Security)
- [Testing](Testing)
- [Roadmap](Roadmap)
- [API Reference](API-Reference)
- [AI Agent Integration](AI-Agent-Integration)
- [Contributing](Contributing)
- [Implementation Status](Implementation-Status)

## Current foundation

The current codebase has been reported to include:

- Composer package setup and PSR-4 autoloading.
- HTTP request and response abstractions.
- Routing and middleware pipeline.
- Dependency injection with singleton/transient bindings and circular-dependency detection.
- Configuration and environment loading.
- PDO-oriented database components and a migration runner.
- Validation, template rendering, session and security primitives.
- A `nora` CLI with project scaffolding and a development server.

The maintainer has reported 61 tests and 190 assertions passing, with one MySQL integration test skipped because `NORA_TEST_DSN` was not configured. A generated application returned `HTTP 200` and `Hello from Nora` in a local smoke test. These checks are useful early signals, not a claim of production readiness.

## Product principles

1. **PHP-first:** PHP is the main language developers use for application and component logic.
2. **Built-in reactivity:** Common UI interactions should not require custom JavaScript.
3. **No manually managed islands:** The framework should coordinate the page's reactive runtime rather than require developers to wire islands one by one.
4. **Server-authoritative security:** Authorization, validation, and protected mutations are enforced on the server.
5. **Honest status:** Planned capabilities must never be described as implemented until working code and tests demonstrate them.
6. **Open development:** The project aims to welcome Moroccan and international contributors under a clearly selected open-source license.

## Project identity

Nora is developed in Morocco by Morave Technologies. The project does not claim to be the first or only Moroccan framework unless that claim can be supported by an explicit and sufficiently broad comparison.

## Contributing

Issues, documentation improvements, bug reports, and pull requests are welcome. Read [Contributing](Contributing) and check the current [Roadmap](Roadmap) before starting a substantial change.

**Important:** The repository maintainer must choose and publish an actual open-source license before describing the code as licensed open source. Until then, check the repository's `LICENSE` and package metadata for the current legal status.