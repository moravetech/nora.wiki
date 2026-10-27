# API Reference

This page is intended to link to the actual public API as it stabilizes. Do not treat a roadmap idea or code sketch as a supported API.

## Current PHP foundation

The current repository has been reported to include classes or components for:

- Application bootstrap.
- Request and response handling.
- Router and middleware pipeline.
- Dependency injection.
- Configuration and environment loading.
- PDO connection, query builder, and migrations.
- Validation.
- Template rendering.
- Session/security primitives.
- Console commands.

Consult the actual source tree, tests, and generated application for exact signatures and behavior. This page deliberately avoids inventing complete method signatures for code that has not been inspected in this publication step.

## Proposed reactive APIs

Potential concepts under design include:

- PHP component class.
- Component props and state.
- Declarative event binding.
- Explicit server action registry.
- Reactive templates.
- Computed state.
- Component lifecycle hooks.
- Shared state coordination.

These are **proposed concepts, not stable public APIs**. Do not use them in production code until their implementation, documentation, and compatibility policy are complete.

## API stability policy

Before declaring an API stable:

1. Implement it.
2. Add unit and integration tests.
3. Add browser tests when it involves the reactive runtime.
4. Document the exact signature and lifecycle.
5. Include a complete working example.
6. Define error behavior and security assumptions.
7. Record breaking-change policy.