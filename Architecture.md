# Architecture

Nora is being developed as an independent, modular PHP framework. The intended direction is a modular monolith with clear component boundaries, rather than a microservice system by default.

## Design principles

- Separation of concerns.
- Explicit interfaces and dependency contracts.
- High cohesion and low coupling.
- Dependency injection where it improves clarity and testability.
- Composition over unnecessary inheritance.
- Security-aware defaults.
- Minimal mandatory dependencies.
- Documentation that reflects verified implementation.

## Main components

The latest implementation report identifies these components in the repository:

| Component | Responsibility |
|---|---|
| Application and bootstrap | Initialize the application and coordinate the request lifecycle. |
| HTTP request/response | Represent incoming requests and outgoing responses. |
| Router | Match a request to a configured route. |
| Middleware pipeline | Apply cross-cutting request/response processing in a defined order. |
| Dependency injection container | Resolve registered services, including transient and singleton bindings. |
| Configuration and environment loader | Read configuration and environment values. |
| Database layer | Provide PDO access, query-building support, and migration execution. |
| Validation | Validate application input and expose structured results. |
| Template renderer | Render view templates. |
| Security components | Provide session, password, authentication, authorization, and CSRF building blocks. |
| Console application | Expose supported framework commands and scaffolding. |
| Logging and exception handling | Centralize error and diagnostic behavior. |

The table summarizes the current reported component set. The exact public API must be taken from the source code in the relevant repository revision.

## Request lifecycle

The intended high-level flow is:

1. The web server forwards an HTTP request to the application entry point.
2. The application bootstraps configuration and registered services.
3. The request is represented by the HTTP request abstraction.
4. The middleware pipeline processes the request.
5. The router resolves the matching route and dispatches its handler.
6. The handler returns a response, which travels back through applicable middleware.
7. The application emits the HTTP response.
8. Exceptions are routed through centralized error handling where configured.

Refer to the implementation and architecture documents for actual behavior and any version-specific differences.

## Dependency direction

Core components should depend on stable contracts rather than concrete infrastructure wherever practical. The router should not directly execute database operations; database components should not depend on controllers or templates; and application business logic should not be embedded in the kernel.

Avoid circular dependencies and unrestricted global service access. Add automated architecture checks when these rules can be enforced reliably.

## Architecture documentation

The repository includes dedicated documents covering system overview, component responsibilities, dependency rules, request lifecycle, database architecture, security, logging and exceptions, extensibility, CLI, testing, deployment, and AI integration.

Architecture diagrams are useful only when they match the implementation. Update them whenever a meaningful design change is made, and record significant decisions with their trade-offs.

## Maturity note

The presence of architecture documents does not itself prove that all described components are fully implemented. Use the implementation status document and test results to distinguish implemented, verified, partially implemented, blocked, and planned behavior.