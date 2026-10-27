# Roadmap

This roadmap distinguishes the existing foundation from the intended product. Feature labels must be updated only when code and tests support the change.

## Milestone 1 — Reliable PHP foundation

**Reported as implemented; continue verification**
- Composer setup and PSR-4.
- HTTP request/response abstractions.
- Routing and middleware.
- Dependency injection container.
- Configuration and environment loading.
- Database-related components and migration runner.
- Validation, template rendering, session/security primitives.
- CLI project scaffolding and development server.
- Unit tests and local smoke testing.

**Still requires verification or completion**
- Live MySQL/MariaDB integration.
- Hosted CI execution.
- Production deployment validation.
- Final licensing and repository security settings.

## Milestone 2 — Reactive UI specification

**Design and validate**
- Public PHP component model.
- State ownership and lifecycle.
- Server-side initial rendering.
- Explicit action registry.
- Event request/response protocol.
- Local-vs-server interaction model.
- DOM update and reconciliation strategy.
- Security threat model for reactive actions.

## Milestone 3 — First reactive vertical slice

**First major product proof**
- Render a PHP component to HTML.
- Load Nora's runtime automatically.
- Bind a UI event declaratively.
- Execute an allowlisted PHP action securely.
- Update the relevant DOM without a full page reload.
- Preserve focus and form state.
- Verify with browser end-to-end tests.

## Milestone 4 — Core component experience

- Nested reusable components.
- Props, local state, computed values, and lifecycle hooks.
- Reactive forms and validation feedback.
- Loading, error, and connection states.
- Lists, stable keys, and targeted updates.
- Shared state coordination.
- Navigation and history behavior where justified.

## Milestone 5 — Developer experience

- Component generators.
- Debugging tools and readable errors.
- Documentation and tutorials.
- Browser support matrix.
- Stable public API and compatibility policy.

## Milestone 6 — Release readiness

- Live integration testing.
- CI passing on supported PHP versions.
- Security review.
- Performance benchmarks.
- Production deployment guidance.
- License selection and publication.
- Release notes and semantic versioning.

## Optional future directions

- Realtime collaboration and persistent connections.
- Background jobs and streaming UI.
- Optional AI Agent integrations.
- Additional database adapters.

Do not prioritize advanced features over proving the core reactive experience.